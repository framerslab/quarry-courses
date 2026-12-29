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
    title: 'OpenAI Developer Docs: Function calling'
    url: https://developers.openai.com/api/docs/guides/function-calling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-llm
    publisher: OWASP Foundation
    title: OWASP Top 10 for LLM Applications, LLM06:2025 Excessive Agency
    url: https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: huyen-ai-eng
    publisher: Chip Huyen
    title: Agents (adapted from the Agents section of AI Engineering, 2025)
    url: https://huyenchip.com/2025/01/07/agents.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: claude-tool-use
    publisher: Anthropic
    title: 'Claude Platform Docs: How tool use works'
    url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works
    accessed: "2026-12-24"
    license: All rights reserved
  - id: claude-strict-tools
    publisher: Anthropic
    title: 'Claude Platform Docs: Strict tool use'
    url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use
    accessed: "2026-12-24"
    license: All rights reserved
  - id: claude-tool-definitions
    publisher: Anthropic
    title: 'Claude Platform Docs: Define tools'
    url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
    accessed: "2026-12-24"
    license: All rights reserved
  - id: claude-tool-results
    publisher: Anthropic
    title: 'Claude Platform Docs: Handle tool calls'
    url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-agent-security
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: AI Agent Security Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: langgraph-agents
    publisher: LangChain
    title: 'LangGraph documentation: Workflows and agents'
    url: https://docs.langchain.com/oss/python/langgraph/workflows-agents
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-function-calling
    publisher: Microsoft
    title: 'Microsoft Foundry documentation: How to use function calling with Microsoft Foundry Models'
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-input-validation
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: Input Validation Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-idempotency
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL04-BP04 Make mutating operations idempotent'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel04-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Function schemas and tool calling

## In plain words

**Tool calling** lets a foundation model ask your application to run a specific function (such as querying an order database or running a calculator) by emitting a structured tool name and JSON argument object. The model never executes code directly; your runtime validates the arguments, enforces permissions, runs the function, and returns the observation. [src:claude-tool-use] [src:owasp-agent-security]

Each tool definition carries a JSON Schema for its parameters. In strict mode the provider holds the model's arguments to that schema, and your code checks the values and the caller's permissions before any backend function runs. [src:openai-pe] [src:claude-strict-tools] Every tool schema attached to a request is serialized into the prompt input tokens and gives the model one more tool to choose between; limiting the attached catalog per turn (OpenAI suggests aiming for fewer than 20 functions, with clear parameter descriptions and tight enums) sends fewer tokens and leaves the model fewer tools to confuse. [src:openai-pe] [src:claude-tool-definitions]

Application code dispatches a requested tool call by looking up the function name in an explicit allowlisted dictionary rather than evaluating arbitrary names. [src:langgraph-agents] [src:owasp-agent-security] Returning concise, structured error payloads (such as `{"ok": false, "error": "order_id not found"}`) supplies diagnostic fields the model can use to retry with corrected arguments or tell the user what happened. [src:claude-tool-results]

## Picture

```quarry-visual
caption: Application code sits between model tool requests and every backend system. [src:claude-tool-use]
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

The model chooses which query to run and puts the result into words, while deterministic code does the exact arithmetic, the live database reads, and the authenticated API writes. [src:claude-tool-use] [src:huyen-ai-eng] A prompt injection can change what the model asks for. The checks still run, because they are in your code. [src:owasp-llm] [src:owasp-agent-security]

## The rule

Expose narrow, least-privilege tools with strict JSON Schemas. [src:owasp-llm] [src:openai-pe] Dispatch through an explicit allowlist, and validate arguments and caller permissions before execution. [src:owasp-agent-security] [src:azure-function-calling] Return compact, structured JSON observations. [src:claude-tool-definitions]

## How to do it

1. Give each tool one crisp purpose, a descriptive snake_case name, and a JSON Schema specifying required keys, types, enums, and `additionalProperties: false`. [src:openai-pe]
2. Register callable tools in an explicit `TOOLS = {"get_order": get_order}` allowlist dictionary so unknown names are rejected. [src:langgraph-agents] [src:owasp-agent-security]
3. Validate argument types, ranges, and authenticated user permissions in code before touching any database or external API. [src:azure-function-calling] [src:owasp-input-validation] [src:owasp-llm]
4. Give each call to a write or network tool an overall deadline. Make one idempotency key for each write and send the same key with every retry of it, so the receiving system can recognize the retry. A read timeout alone is not a deadline: it can start again each time data arrives. [src:aws-idempotency] [src:openai-pe]
5. Return compact, relevant JSON fields (not raw 50 KB API dumps) so tool observations do not flood the context window. [src:claude-tool-definitions]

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
  text: The dispatcher checks the allowlist, the schema, and the caller's ownership before it runs `get_order`. A missing order and another user's order give the same error, so a caller cannot find out which order IDs exist.
```

## Trace

```quarry-trace
caption: Trace three tool dispatch requests through runtime validation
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
  text: The payload leaves out the owner field, which the answer does not need.
- cells:
  - '`delete_db`'
  - '`{}`'
  - Not in `TOOLS` map
  - '`ok: False` unknown tool'
  text: The model may invent a tool name or be talked into one. A name outside the map has nothing to run.
- cells:
  - '`get_order`'
  - '`{"order_id": 104}`'
  - Type mismatch (`int`)
  - '`ok: False` type error'
  text: The error names the field and what it must be, so the model can correct the call.
```

## The trap

Exposing overly broad tools (such as `run_sql(query)` or `http_fetch(any_url)`) lets a prompt injection or a model mistake reach data and writes that the task never needed. Replace generic admin tools with narrow, parameterized read/write actions scoped to the signed-in user's permissions. [src:owasp-llm]

## Quick checks

```quarry-quick
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/qc-who-executes
  q: When a model emits a tool call, does the model server execute your database query directly?
  a: No. The model emits a structured JSON call request; your application code validates and executes the function locally.
  why: Keeping execution in application code lets you enforce authorization, schemas, rate limits, and logging deterministically.
  cite: openai-pe
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/qc-tool-bloat
  q: Why should you attach a small, task-specific set of tool definitions on each turn instead of passing 80 overlapping tools at once?
  a: Every attached schema adds input tokens, and overlapping tools give the model more ways to pick the wrong one.
  why: OpenAI's soft suggestion is fewer than 20 functions at the start of a turn. A larger catalog can be split, so that each step sees the tools it needs.
  cite: openai-pe
- id: ai-engineering/tools-agents-and-multimodal/function-schemas-and-tool-calling/qc-excessive-agency
  q: How does replacing `run_sql(sql_string)` with `get_my_orders()`, which takes the user from the signed-in session, reduce OWASP Excessive Agency?
  a: The model can trigger one fixed read of the caller's own orders, and no other table, join, or write.
  why: The statement is written in code and the user comes from the session, so nothing in the prompt can change either of them.
  cite: owasp-llm
```
