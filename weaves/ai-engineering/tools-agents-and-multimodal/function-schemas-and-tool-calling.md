---
id: "957b5026-769e-58eb-b223-164a0b8cdbc9"
slug: function-schemas-and-tool-calling
title: Function schemas and tool calling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Function Calling and Tool Use'
    url: https://developers.openai.com/api/docs/guides/prompt-engineering
    accessed: "2026-12-09"
    license: All rights reserved
  - id: owasp-llm
    publisher: OWASP Foundation
    title: OWASP Top 10 for Large Language Model Applications
    url: https://genai.owasp.org/llm-top-10/
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: berkeley-agents
    publisher: University of California, Berkeley
    title: 'UC Berkeley: Large Language Model Agents MOOC'
    url: https://llmagents-learning.org/f24
    accessed: "2026-12-09"
    license: All rights reserved
---

# Function schemas and tool calling

## In plain words

**Tool calling** lets a foundation model ask your application to run a specific function (such as querying an order database or running a calculator) by emitting a structured tool name and JSON argument object. The model never executes code directly; your runtime validates the arguments, enforces permissions, runs the function, and returns the observation. [src:openai-pe] [src:huyen-ai-eng]

Each tool definition publishes a strict JSON Schema for its parameter object so the model emits typed arguments validated before any backend function runs. Every tool schema attached to a request is serialized into the prompt input tokens and included in the candidate list the model scores; limiting the attached catalog per turn (typically under 10 to 20 well-separated tools with clear parameter descriptions and tight enums) sends fewer tool schema tokens and exposes fewer candidate tool names on that turn. [src:openai-pe] [src:berkeley-agents] [src:huyen-ai-eng]

Application code dispatches a requested tool call by looking up the function name in an explicit allowlisted dictionary rather than evaluating arbitrary names. Returning concise, structured error payloads (such as `{"ok": false, "error": "order_id not found"}`) supplies diagnostic fields the model can use to retry with corrected arguments or ask the user a clarifying question. [src:owasp-llm] [src:huyen-ai-eng]

## Picture

```quarry-visual
caption: Application code sits between model tool requests and every backend system. [src:openai-pe]
alt: Sequence diagram between App, LLM, and Tool. App sends Prompt plus tool defs to LLM; LLM replies call get_order(id); App validates and executes Tool; Tool returns JSON result; App sends Tool observation to LLM; LLM returns Grounded answer.
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant App
        participant LLM
        participant Tool
        App->>LLM: Prompt + tool defs
        LLM-->>App: call get_order(id)
        App->>Tool: Validate + execute
        Tool-->>App: JSON result
        App->>LLM: Tool observation
        LLM-->>App: Grounded answer
    title: Tool-calling execution flow
  alt: Sequence diagram between App, LLM, and Tool. App sends Prompt plus tool defs to LLM; LLM replies call get_order(id); App validates and executes Tool; Tool returns JSON result; App sends Tool observation to LLM; LLM returns Grounded answer.
```

![Sequence diagram between App, LLM, and Tool. App sends Prompt plus tool defs to LLM; LLM replies call get_order(id); App validates and executes Tool; Tool returns JSON result; App sends Tool observation to LLM; LLM returns Grounded answer.](./assets/diagrams/function-schemas-and-tool-calling-picture-1.svg)

## Why it works

Language models choose *which* query to run and summarize results, while deterministic code handles exact arithmetic, live database reads, and authenticated API writes. [src:huyen-ai-eng] Separating tool proposal (model) from tool execution (your validated allowlist) keeps authorization checks, timeouts, and idempotency keys in deterministic application code rather than delegating execution to model output, matching the boundary pattern discussed under OWASP Excessive Agency. [src:owasp-llm] [src:berkeley-agents]

## The rule

Expose only narrow, least-privilege tools with strict JSON Schemas, dispatch via an explicit allowlist dictionary, validate types and caller permissions before execution, and return compact structured JSON observations. [src:owasp-llm] [src:openai-pe]

## How to do it

1. Give each tool one crisp purpose, a descriptive snake_case name, and a JSON Schema specifying required keys, types, enums, and `additionalProperties: false`. [src:openai-pe]
2. Register callable tools in an explicit `TOOLS = {"get_order": get_order}` allowlist dictionary so unknown names are rejected cleanly. [src:owasp-llm]
3. Validate argument types, ranges, and authenticated user permissions in code before touching any database or external API. [src:owasp-llm]
4. Attach idempotency keys and explicit request timeouts to write and external network tools so retried requests carry a deduplication key and stalled calls abort after a fixed deadline. [src:huyen-ai-eng] [src:owasp-llm]
5. Return compact, relevant JSON fields (not raw 50 KB API dumps) so tool observations do not flood the context window. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/allowlisted-tool-dispatch
  title: Validate arguments, check caller ownership, and dispatch through an allowlist
  code: |-
    import json

    ORDERS = {"ORD-104": {"owner": "u42", "status": "shipped", "eta_days": 2}}
    ORDER_SCHEMA = {
        "type": "object",
        "required": ["order_id"],
        "additionalProperties": False,
        "properties": {"order_id": {"type": "string", "minLength": 1}},
    }

    def validate_schema(args: dict, schema: dict) -> str | None:
        if not isinstance(args, dict):
            return "arguments must be an object"
        missing = [k for k in schema["required"] if k not in args]
        if missing:
            return f"missing keys: {missing}"
        if not schema.get("additionalProperties", True):
            extra = sorted(set(args) - set(schema["properties"]))
            if extra:
                return f"unexpected keys: {extra}"
        for key, rule in schema["properties"].items():
            val = args.get(key)
            if rule["type"] == "string" and (not isinstance(val, str) or len(val) < rule.get("minLength", 0)):
                return f"{key} must be a non-empty string"
        return None

    def authorize_order(args: dict, caller_id: str) -> str | None:
        record = ORDERS.get(args["order_id"])
        if record is None or record["owner"] != caller_id:
            return "order not available"
        return None

    def get_order(args: dict) -> dict:
        record = ORDERS[args["order_id"]]
        return {"ok": True, "data": {"status": record["status"], "eta_days": record["eta_days"]}}

    TOOLS = {"get_order": (ORDER_SCHEMA, authorize_order, get_order)}

    def dispatch(name: str, args: dict, caller_id: str) -> str:
        entry = TOOLS.get(name)
        if entry is None:
            return json.dumps({"ok": False, "error": f"unknown tool: {name}"})
        schema, auth_fn, fn = entry
        err = validate_schema(args, schema) or auth_fn(args, caller_id)
        if err is not None:
            return json.dumps({"ok": False, "error": err})
        return json.dumps(fn(args))

    print(dispatch("get_order", {"order_id": "ORD-104"}, "u42"))
    print(dispatch("delete_db", {}, "u42"))
    print(dispatch("get_order", {"order_id": 104}, "u42"))
    print(dispatch("get_order", {"order_id": "ORD-104"}, "u99"))
  stdin: ""
  output: |
    {"ok": true, "data": {"status": "shipped", "eta_days": 2}}
    {"ok": false, "error": "unknown tool: delete_db"}
    {"ok": false, "error": "order_id must be a non-empty string"}
    {"ok": false, "error": "order not available"}
  text: 'The dispatcher checks the allowlist, enforces `ORDER_SCHEMA` (`required`, `additionalProperties: False`, and string typing), and verifies caller ownership before invoking `get_order`, returning a single uniform error for missing or unauthorized orders and compact JSON payloads for valid calls. [src:owasp-llm] [src:openai-pe]'
```

## Trace

```quarry-trace
caption: Trace three tool dispatch requests through runtime validation [src:owasp-llm]
columns:
- Requested tool
- Arguments
- Runtime check
- Returned payload
rows:
- cells:
  - '`get_order`'
  - '`{"order_id": "ORD-104"}`'
  - In allowlist + string ID + caller owns order
  - '`ok: True` + status'
  text: Valid, authorized request passes schema and caller ownership checks and returns minimal fields for synthesis.
- cells:
  - '`delete_db`'
  - '`{}`'
  - Not in `TOOLS` map
  - '`ok: False` unknown tool'
  text: Unregistered or hallucinated names never execute. [src:owasp-llm]
- cells:
  - '`get_order`'
  - '`{"order_id": 104}`'
  - Type mismatch (`int`)
  - '`ok: False` type error'
  text: The structured error returns the schema validation failure with the field name and expected type in the tool response payload.
```

## The trap

Exposing overly broad tools (such as `run_sql(query)` or `http_fetch(any_url)`) expands the blast radius of prompt injection or model mistakes into arbitrary data exfiltration or unintended writes. Replace generic admin tools with narrow, parameterized read/write actions scoped to the signed-in user's permissions. [src:owasp-llm] [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/qc-who-executes
  q: When a model emits a tool call, does the model server execute your database query directly?
  a: No. The model emits a structured JSON call request; your application code validates and executes the function locally.
  why: Keeping execution in application code lets you enforce authorization, schemas, rate limits, and logging deterministically.
  cite: openai-pe
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/qc-tool-bloat
  q: Why should you attach a small, task-specific set of tool definitions on each turn instead of passing 80 overlapping tools at once?
  a: Every attached schema is serialized into prompt input tokens and added to the candidate list the model scores, so a large overlapping catalog adds schema token overhead and exposes unnecessary competing tool names.
  why: Routing a smaller, task-specific subset of well-separated tool definitions per turn sends fewer schema tokens into that request and limits candidate tool names to the active step.
  cite: huyen-ai-eng
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/qc-excessive-agency
  q: How does replacing `run_sql(sql_string)` with `get_user_orders(user_id)` mitigate OWASP Excessive Agency?
  a: It restricts the model to one fixed read query scoped to a single user rather than arbitrary table reads, joins, or drops.
  why: A parameterized handler accepts only fixed query inputs and executes one coded query scoped to the caller, rejecting arbitrary statements regardless of prompt content.
  cite: owasp-llm
```
