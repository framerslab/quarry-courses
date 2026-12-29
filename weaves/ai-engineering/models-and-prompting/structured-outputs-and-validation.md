---
id: ab36f0ee-f5ef-552a-a220-e47ad41f3db1
slug: structured-outputs-and-validation
title: Structured outputs and JSON schemas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/models-and-prompting/structured-outputs-and-validation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: json-schema
    publisher: JSON Schema Organization
    title: JSON Schema Specification (Draft 2020-12)
    url: https://json-schema.org/specification
    accessed: "2026-12-09"
    license: AFL-2.1 / BSD-3-Clause
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Prompt Engineering & Structured Outputs'
    url: https://developers.openai.com/api/docs/guides/prompt-engineering
    accessed: "2026-12-09"
    license: All rights reserved
  - id: anthropic-pe
    publisher: Anthropic
    title: 'Anthropic Documentation: Prompt Engineering Overview'
    url: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
    accessed: "2026-12-09"
    license: All rights reserved
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Structured outputs and JSON schemas

## In plain words

**Structured outputs** enforce a machine-readable **JSON Schema** on a foundation model's response so downstream code receives typed fields instead of free-form prose. Pairing schema-constrained decoding with client-side validation and bounded error-feedback retries separates syntax enforcement, domain checks, and fallback routing into explicit steps. [src:openai-pe] [src:json-schema]

A JSON Schema acts as an agreed message contract between the model and downstream application code, specifying required keys and allowed types before any request runs. At serving time, **constrained decoding** compiles the schema into a finite-state grammar and masks invalid tokens before sampling, blocking missing braces, trailing commas, and unrequested keys when `additionalProperties` is set to `false` unless generation hits `max_tokens`. [src:huyen-ai-eng] [src:json-schema]

Syntax validity alone does not prove semantic truth: a model can emit valid JSON containing a fabricated date or an out-of-range amount. Catch `json.JSONDecodeError` specifically when parsing model output so malformed replies enter a bounded repair retry instead of raising an unhandled exception, then run domain validators (enums, date checks, cross-field rules) and pass any concise error message back for at most one or two targeted retries before routing to a deterministic fallback or human review queue. [src:anthropic-pe] [src:huyen-ai-eng]

## Picture

```quarry-visual
caption: Validation failures feed targeted diagnostics back into a bounded retry. [src:huyen-ai-eng]
alt: 'Sequence diagram between App, LLM, and SchemaVal. App sends Prompt plus JSON schema to LLM, receives a JSON candidate, asks SchemaVal to validate fields, receives Error: bad date, sends Retry with error back to LLM, receives Revised JSON, asks SchemaVal to validate the revised fields, and receives Valid payload.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant App
        participant LLM
        participant Val as SchemaVal
        App->>LLM: Prompt + JSON schema
        LLM-->>App: JSON candidate
        App->>Val: Validate fields
        Val-->>App: Error: bad date
        App->>LLM: Retry with error
        LLM-->>App: Revised JSON
        App->>Val: Validate revised fields
        Val-->>App: Valid payload
    title: Schema validation and retry loop
  alt: 'Sequence diagram between App, LLM, and SchemaVal. App sends Prompt plus JSON schema to LLM, receives a JSON candidate, asks SchemaVal to validate fields, receives Error: bad date, sends Retry with error back to LLM, receives Revised JSON, asks SchemaVal to validate the revised fields, and receives Valid payload.'
```

![Sequence diagram between App, LLM, and SchemaVal. App sends Prompt plus JSON schema to LLM, receives a JSON candidate, asks SchemaVal to validate fields, receives Error: bad date, sends Retry with error back to LLM, receives Revised JSON, asks SchemaVal to validate the revised fields, and receives Valid payload.](./assets/diagrams/structured-outputs-and-validation-picture-1.svg)

## Why it works

Regex scraping over markdown prose breaks the moment a model adds a polite lead-in sentence or renames a bullet heading. [src:huyen-ai-eng] Declaring explicit `enum`, `required`, and nullable (`["string", "null"]`) fields permits `null` as a schema-valid value when an attribute is absent, whereas a non-nullable required string schema rejects `null` and accepts only a string value. [src:openai-pe] [src:anthropic-pe]

## The rule

Enforce strict JSON Schema decoding (`additionalProperties: false`), make uncertain extracted fields nullable, catch parse and domain validation errors separately, and cap repair retries to a small fixed count. [src:json-schema] [src:huyen-ai-eng]

## How to do it

1. Define a tight JSON Schema with `required` keys, `enum` lists for closed categories, and `additionalProperties: false`. [src:json-schema]
2. Allow `null` (or an explicit `"unknown"` enum value) on any field that may be absent from the source text so the schema provides an explicit representation for missing values. [src:openai-pe]
3. Enable the provider's native structured-output or grammar-constrained mode alongside low temperature. [src:anthropic-pe]
4. Parse the raw response inside `try ... except json.JSONDecodeError`, then validate domain invariants such as date bounds or sum totals in application code. [src:huyen-ai-eng]
5. On failure, append the exact validator error and retry up to 2 times; if retries exhaust, route to a deterministic fallback or human queue. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/validate-and-retry-json
  title: Parse and validate an invoice extraction payload
  code: |-
    import json

    ALLOWED = {"USD", "EUR", "GBP"}
    REQUIRED = {"currency", "total_cents", "due_date"}

    def validate_invoice(raw: str) -> tuple[dict | None, str | None]:
        try:
            data = json.loads(raw)
        except json.JSONDecodeError as exc:
            return None, f"Invalid JSON: {exc.msg}"
        if not isinstance(data, dict):
            return None, "payload must be a JSON object"
        missing = REQUIRED - set(data)
        if missing:
            return None, f"missing keys: {sorted(missing)}"
        extra = set(data) - REQUIRED
        if extra:
            return None, f"unexpected keys: {sorted(extra)}"
        currency = data.get("currency")
        if not isinstance(currency, str) or currency not in ALLOWED:
            return None, f"currency must be one of {sorted(ALLOWED)}"
        total = data.get("total_cents")
        if isinstance(total, bool) or not isinstance(total, int) or total < 0:
            return None, "total_cents must be a non-negative integer"
        due = data.get("due_date")
        if due is not None and not isinstance(due, str):
            return None, "due_date must be a string or null"
        return data, None

    for sample in [
        '{"currency": "BTC", "total_cents": 500, "due_date": null}',
        '{"currency": "USD", "total_cents": 500, "due_date": null}',
    ]:
        print(validate_invoice(sample))
  stdin: ""
  output: |
    (None, "currency must be one of ['EUR', 'GBP', 'USD']")
    ({'currency': 'USD', 'total_cents': 500, 'due_date': None}, None)
  text: This client-side validator separates JSON syntax errors from missing or extra keys, currency type and enum mismatches, boolean-vs-integer type bugs, and nullable `due_date` checks, returning a short diagnostic string for a caller-managed bounded retry loop alongside provider-side schema decoding. [src:json-schema] [src:huyen-ai-eng]
```

## Trace

```quarry-trace
caption: Trace two failure classes caught by strict validation [src:huyen-ai-eng]
columns:
- Model output
- Layer caught
- Feedback to retry
- Outcome
rows:
- cells:
  - Truncated JSON string
  - '`json.JSONDecodeError`'
  - Raise `max_tokens` or retry
  - Caught as parse error
  text: Hitting `max_tokens` mid-object leaves unclosed braces even under constrained decoding. [src:openai-pe]
- cells:
  - '`{"currency": "BTC", "total_cents": 500, "due_date": null}` (without decoding-time enum enforcement)'
  - Domain enum check
  - 'Allowed currencies: EUR, GBP, USD'
  - Rejected; sent to retry 1
  text: When a response arrives without decoding-time currency enum enforcement (for example from a schema typing `currency` as an unconstrained string), the client validator rejects `BTC` and lists the allowed codes (`EUR`, `GBP`, `USD`); any replacement on retry still requires verification against the source document because an enum-valid code can misrepresent the source. [src:huyen-ai-eng]
- cells:
  - '`{"currency": "USD", "total_cents": 500, "due_date": null}`'
  - Passes nullable schema
  - None needed
  - Schema-valid null value
  text: The nullable schema accepts `null` for `due_date` alongside the required `currency` and `total_cents` fields. [src:anthropic-pe]
```

## The trap

Assuming constrained JSON decoding makes outputs factually accurate or immune to truncation. Constrained decoding enforces syntax against the grammar only until `max_tokens` cuts the stream off, and it cannot verify that a valid-looking date or number actually came from the input document. Always check finish reason (`stop` vs `length`) and verify grounding. [src:openai-pe] [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/qc-nullable-fields
  q: Why should optional extracted attributes like `cancel_date` allow `null` in your JSON Schema?
  a: Allowing `null` makes `null` a schema-valid value for absent attributes; a non-nullable required string rejects `null` and requires a string value.
  why: A nullable type (`["string", "null"]`) permits emitting `null` under constrained decoding instead of rejecting every non-string token, though verifying whether the attribute is truly absent still requires checking the source.
  cite: openai-pe
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/qc-finish-reason
  q: Even with constrained decoding enabled, why can `json.loads()` raise `JSONDecodeError`?
  a: 'The generation can hit `max_tokens` (`finish_reason: length`) before emitting the closing braces.'
  why: Token masking enforces valid prefixes at each step, but stopping early due to an output token cap truncates the JSON object.
  cite: huyen-ai-eng
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/qc-retry-bound
  q: Why must validation-feedback retries be capped at a small fixed number (such as 2) instead of looping until valid?
  a: Unbounded retries can spin indefinitely on impossible inputs, multiplying latency and API spend.
  why: Capping retries limits the total number of model calls per request (bounding total cost and latency relative to each call's timeout and token ceiling) and routes persistent failures to a fallback or review queue.
  cite: huyen-ai-eng
```
