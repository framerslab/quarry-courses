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
    title: 'Understanding JSON Schema: object'
    url: https://json-schema.org/understanding-json-schema/reference/object
    accessed: "2026-12-24"
    license: All rights reserved
  - id: json-schema-type
    publisher: JSON Schema Organization
    title: 'Understanding JSON Schema: Type-specific Keywords'
    url: https://json-schema.org/understanding-json-schema/reference/type
    accessed: "2026-12-24"
    license: All rights reserved
  - id: json-schema-enum
    publisher: JSON Schema Organization
    title: 'Understanding JSON Schema: Enumerated values'
    url: https://json-schema.org/understanding-json-schema/reference/enum
    accessed: "2026-12-24"
    license: All rights reserved
  - id: json-schema-about
    publisher: JSON Schema Organization
    title: 'Understanding JSON Schema: What is a schema?'
    url: https://json-schema.org/understanding-json-schema/about
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Structured model outputs'
    url: https://developers.openai.com/api/docs/guides/structured-outputs
    accessed: "2026-12-24"
    license: All rights reserved
  - id: anthropic-pe
    publisher: Anthropic
    title: 'Claude Platform Docs: Structured outputs'
    url: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
    accessed: "2026-12-24"
    license: All rights reserved
  - id: anthropic-schema-help
    publisher: Anthropic
    title: 'Claude Platform Docs: Troubleshooting structured outputs'
    url: https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting
    accessed: "2026-12-24"
    license: All rights reserved
  - id: tgi-guidance
    publisher: Hugging Face
    title: 'Text Generation Inference documentation: Guidance'
    url: https://huggingface.co/docs/text-generation-inference/conceptual/guidance
    accessed: "2026-12-24"
    license: All rights reserved
  - id: python-json
    publisher: Python Software Foundation
    title: 'Python documentation: json, JSON encoder and decoder'
    url: https://docs.python.org/3/library/json.html
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: instructor-reask
    publisher: Instructor
    title: 'Instructor documentation: Validation and Reasking'
    url: https://python.useinstructor.com/concepts/reask_validation/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: instructor-enums
    publisher: Instructor
    title: 'Instructor documentation: Enums'
    url: https://python.useinstructor.com/concepts/enums/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-agents-guide
    publisher: OpenAI
    title: A practical guide to building agents
    url: https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Plan for human intervention
  - id: anthropic-evals
    publisher: Anthropic
    title: Demystifying evals for AI agents
    url: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-fallback
    publisher: Amazon Web Services
    title: 'AWS Well-Architected, Generative AI Lens: GENSEC02-BP01 Implement guardrails to mitigate harmful or incorrect model responses'
    url: https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/gensec02-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: nova-structured
    publisher: Amazon Web Services
    title: 'Amazon Nova User Guide: Require structured output'
    url: https://docs.aws.amazon.com/nova/latest/userguide/prompting-structured-output.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Structured outputs and JSON schemas

## In plain words

**Structured outputs** enforce a machine-readable **JSON Schema** on a foundation model's response so downstream code receives typed fields instead of free-form prose. Pairing schema-constrained decoding with client-side validation and bounded error-feedback retries separates syntax enforcement, domain checks, and fallback routing into explicit steps. [src:openai-pe] [src:instructor-reask] [src:openai-agents-guide]

A JSON Schema acts as an agreed message contract between the model and downstream application code, specifying required keys and allowed types before any request runs. [src:json-schema-about] [src:json-schema] At serving time, **constrained decoding** compiles the schema into a grammar and masks the tokens it does not allow before sampling. [src:tgi-guidance] With `additionalProperties` set to `false`, a completed reply has no unrequested keys. [src:json-schema] A refusal, or a reply that hits `max_tokens`, may not match the schema. [src:openai-pe] [src:anthropic-schema-help]

Syntax validity alone does not prove semantic truth: a model can emit valid JSON containing a fabricated date or an out-of-range amount. [src:openai-pe] [src:anthropic-schema-help] The application therefore checks values, dates, and totals itself after parsing. Its error message can go back to the model for a small number of retries. [src:instructor-reask]

## Picture

```quarry-visual
caption: Validation failures feed targeted diagnostics back into a bounded retry. [src:instructor-reask]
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

When downstream code scrapes fields out of a free-form answer, a single missing field can break the next step. [src:anthropic-pe] A nullable type (`["string", "null"]`) gives the model a clear way to say that a value is absent. With a plain required string the model may invent a value, which passes the schema like a real one. A nullable field that also has an `enum` needs `null` in the enum list too. [src:json-schema-type] [src:json-schema-enum] [src:openai-pe]

## The rule

Decode against a strict JSON Schema (`additionalProperties: false`) and make uncertain fields nullable. [src:openai-pe] [src:anthropic-schema-help] Check for refusals and truncation, catch parse and domain errors separately, and cap repair retries at a small number. [src:openai-pe] [src:instructor-reask]

## How to do it

1. Define a tight JSON Schema with `required` keys, `enum` lists for closed categories, and `additionalProperties: false`. [src:json-schema] [src:json-schema-enum]
2. Allow `null` on any field that may be absent from the source text, and list `null` in its `enum` if it has one. An explicit `"unknown"` enum value also works. [src:anthropic-schema-help] [src:json-schema-enum] [src:instructor-enums] [src:anthropic-evals]
3. Turn on the provider's native structured-output or grammar-constrained mode, [src:anthropic-pe] with a low temperature where the model accepts one. [src:nova-structured]
4. Check for a refusal or a cut-off reply first. Then parse the raw response inside `try ... except json.JSONDecodeError`, and validate domain rules such as date bounds or sum totals in application code. [src:python-json] [src:openai-pe]
5. On a validation failure, append the exact validator error and retry up to 2 times; if retries exhaust, route to a fallback action or human queue. [src:instructor-reask] [src:openai-agents-guide] [src:aws-fallback]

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
  text: The validator reports JSON syntax errors, missing or extra keys, and wrong values as short messages that a caller can send back in a bounded retry. It rejects `true` as an amount, because a Python `bool` is also an `int`. For `due_date` it checks only the type, so a string that is not a date would pass.
```

## Trace

```quarry-trace
caption: Trace two failures and one valid payload through the checks
columns:
- Model output
- Layer caught
- Feedback to retry
- Outcome
rows:
- cells:
  - Truncated JSON string, parsed without a look at the stop reason
  - '`json.JSONDecodeError`'
  - Raise `max_tokens`, then retry
  - Caught as parse error
  text: 'The stop reason that the API returns would have shown the cut before parsing. Constrained decoding does not prevent it: each token was allowed, but the reply ended before its closing brace. [src:openai-pe] [src:anthropic-schema-help]'
- cells:
  - '`{"currency": "BTC", "total_cents": 500, "due_date": null}` (without decoding-time enum enforcement)'
  - Domain enum check
  - 'Allowed currencies: EUR, GBP, USD'
  - Rejected; sent to retry 1
  text: The client check matters when the schema types `currency` as a plain string. An allowed code on the retry can still be wrong for this invoice, so compare it with the source document.
- cells:
  - '`{"currency": "USD", "total_cents": 500, "due_date": null}`'
  - Passes nullable schema
  - None needed
  - Schema-valid null value
  text: The `null` says that the model reported no due date. It does not prove that the invoice has none.
```

## The trap

Assuming constrained JSON decoding makes outputs factually accurate or immune to truncation. The grammar does not add the closing braces after `max_tokens` cuts the stream off, and it cannot verify that a valid-looking date or number came from the input document. Check for a refusal and for the API's stop reason (`finish_reason` in OpenAI's Chat Completions, `stop_reason` in Anthropic's Messages), then compare the values with the source. [src:openai-pe] [src:anthropic-pe]

## Quick checks

```quarry-quick
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/qc-nullable-fields
  q: Why should optional extracted attributes like `cancel_date` allow `null` in your JSON Schema?
  a: With `null` allowed, the model has a valid way to report an absent value; a required string field would force it to write some string.
  why: A forced string can be an invented date that passes the schema. A `null` can be wrong too, so compare it with the source.
  cite: openai-pe
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/qc-finish-reason
  q: Even with constrained decoding enabled, why can `json.loads()` raise `JSONDecodeError`?
  a: The generation can hit its output token limit before it emits the closing braces.
  why: Token masking keeps each step valid, but a reply cut off partway is an incomplete JSON object.
  cite: openai-pe
- id: ai-engineering/models-and-prompting/structured-outputs-and-validation/qc-retry-bound
  q: Why must validation-feedback retries be capped at a small fixed number (such as 2) instead of looping until valid?
  a: Unbounded retries can spin indefinitely on impossible inputs, multiplying latency and API spend.
  why: The cap sets the largest number of calls that one request can make, and a failure that persists goes to a fallback or a review queue.
  cite: instructor-reask
```
