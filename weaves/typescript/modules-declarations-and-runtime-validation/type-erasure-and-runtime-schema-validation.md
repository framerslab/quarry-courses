---
id: d0532825-6bb0-5fa8-9c39-6cbcce5255df
slug: type-erasure-and-runtime-schema-validation
title: Type erasure and runtime schema validation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/modules-declarations-and-runtime-validation/type-erasure-and-runtime-schema-validation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-basics
    publisher: Microsoft
    title: 'TypeScript Handbook: The Basics'
    url: https://www.typescriptlang.org/docs/handbook/2/basic-types.html
    accessed: "2026-12-10"
  - id: ts-everyday
    publisher: Microsoft
    title: 'TypeScript Handbook: Everyday Types'
    url: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
    accessed: "2026-12-10"
  - id: ts-narrowing
    publisher: Microsoft
    title: 'TypeScript Handbook: Narrowing'
    url: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
    accessed: "2026-12-10"
---

# Type erasure and runtime schema validation

## In plain words

TypeScript checks types during compilation and erases every type annotation, `interface`, `type` alias, and `as` assertion before emitting JavaScript. Because none of those types exist when the JavaScript engine executes your code, static typing checks calls inside your compiled codebase and cannot verify untrusted bytes arriving from `JSON.parse`, HTTP responses, environment variables, or form inputs. [src:ts-basics]

A type assertion such as `JSON.parse(raw) as Order` overrides the compiler's inferred type without generating any runtime check. If an API sends a string where a number is expected or omits a required field, the assertion compiles without error and passes the unchecked value into later code, where arithmetic can produce `NaN` or property access can throw a `TypeError`. [src:ts-everyday] [src:ts-basics]

By default, `JSON.parse` has return type `any` (similarly, `response.json()` returns `Promise<any>`), and `any` permits unchecked property reads, method calls, and assignments on that value without compiler errors. At every external boundary, assign decoded data to `unknown` (which requires narrowing or an explicit assertion before ordinary property access) and pass it through a runtime validator or schema parser (either a focused parser function using `typeof` / type guards or a schema validation library). The boundary parser checks every required field at runtime and returns a value typed as the domain interface when checks pass, or throws an error when a check fails. [src:ts-everyday] [src:ts-narrowing]

## Picture

```quarry-visual
caption: Untrusted JSON enters as unknown and passes through a runtime boundary parser before domain logic runs; an `as` assertion skips runtime checks completely. [src:ts-basics] [src:ts-narrowing]
alt: 'Flowchart comparing two paths for untrusted JSON: the validated path types parsed data as unknown, runs a runtime boundary validator that checks fields, rejects malformed input when a check fails, and passes parsed Order values to domain code; the assertion path uses `as Order`, skipping runtime checks and allowing invalid data into domain code.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Raw[Untrusted JSON] --> Unk[unknown]
        Unk --> Guard{Runtime validator}
        Guard -->|Valid| Valid[Typed Order domain]
        Guard -->|Invalid| Err[Reject at boundary]
        Raw -.->|as Order skips checks| Invalid[Unchecked runtime value]
    title: Boundary validation vs type assertion
  alt: Flowchart contrasting runtime boundary validation of unknown JSON (which checks fields and rejects invalid input) against an `as Order` assertion that skips runtime checks.
```

![Flowchart contrasting runtime boundary validation of unknown JSON (which checks fields and rejects invalid input) against an `as Order` assertion that skips runtime checks.](./assets/diagrams/type-erasure-and-runtime-schema-validation-picture-1.svg)

## Why it works

Because TypeScript erases all static types at compile time, runtime boundary checks inspect external payloads before domain functions operate on their properties and throw when required fields or types do not match. [src:ts-basics] [src:ts-narrowing]

## The rule

Treat every decoded external payload as `unknown`, never trust `JSON.parse(...) as T`, and parse untrusted input with a runtime validator or schema at the boundary before passing it to typed domain code. [src:ts-basics] [src:ts-narrowing]

## How to do it

1. Annotate the result of `JSON.parse(...)` or `await res.json()` as `unknown` so TypeScript rejects property reads until narrowed. [src:ts-narrowing]
2. Write a runtime type guard (such as `isRecord`) and a boundary parser that checks every required key, primitive type, and numeric range. [src:ts-narrowing]
3. Return a fresh object matching the domain type when all checks pass, and throw an error at the boundary when any check fails. [src:ts-narrowing]
4. For large API surfaces, use a runtime schema library that infers the TypeScript type directly from the runtime schema. [src:ts-basics]

## Worked example

```quarry-example
- id: typescript/modules-declarations-and-runtime-validation/type-erasure-and-runtime-schema-validation/boundary-order-parser
  title: Parse untrusted JSON from unknown at the system boundary
  code: |
    interface Order {
      id: string;
      totalCents: number;
    }

    function isRecord(value: unknown): value is Record<string, unknown> {
      return typeof value === "object" && value !== null && !Array.isArray(value);
    }

    function parseOrder(input: unknown): Order {
      if (!isRecord(input)) throw new Error("expected object");
      const id = input["id"];
      const totalCents = input["totalCents"];
      if (typeof id !== "string" || id.length === 0) {
        throw new Error("invalid id");
      }
      if (typeof totalCents !== "number" || !Number.isInteger(totalCents) || totalCents < 0) {
        throw new Error("invalid totalCents");
      }
      return { id, totalCents };
    }

    const payloads = [
      '{"id":"ord-7","totalCents":1250}',
      '{"id":"ord-8","totalCents":"1250"}'
    ];

    for (const raw of payloads) {
      try {
        const decoded: unknown = JSON.parse(raw);
        const order = parseOrder(decoded);
        console.log(`OK ${order.id}:${order.totalCents}`);
      } catch (err: unknown) {
        const msg = err instanceof Error ? err.message : "unknown error";
        console.log(`ERR ${msg}`);
      }
    }
  stdin: ""
  output: |
    OK ord-7:1250
    ERR invalid totalCents
  text: The first payload satisfies every runtime check and returns a verified `Order`. The second payload sends `totalCents` as a string (`"1250"`); an `as Order` assertion would have let it through, whereas `parseOrder` rejects it immediately at the boundary with `ERR invalid totalCents`. [src:ts-basics] [src:ts-narrowing]
```

## Trace

```quarry-trace
caption: Trace runtime boundary checks on valid, mistyped, and non-object inputs
columns:
- Decoded input
- Check triggered
- Outcome
rows:
- cells:
  - '{ id: "ord-7", totalCents: 1250 }'
  - isRecord, non-empty string id, non-negative integer totalCents
  - 'Returns Order { id: "ord-7", totalCents: 1250 }'
  text: Every invariant holds at runtime, so domain code receives a valid Order. [src:ts-narrowing]
- cells:
  - '{ id: "ord-8", totalCents: "1250" }'
  - typeof totalCents !== "number"
  - Throws Error("invalid totalCents")
  text: Catches the string-instead-of-number mismatch before arithmetic runs. [src:ts-narrowing]
- cells:
  - null or []
  - '!isRecord(input)'
  - Throws Error("expected object")
  text: isRecord must explicitly exclude null and arrays because both return "object" from typeof, so a typeof === "object" check alone would accept them. [src:ts-narrowing]
```

## The trap

Writing `const order = JSON.parse(raw) as Order` or trusting `await response.json()` (whose built-in return type is `Promise<any>`) bypasses compile-time narrowing checks without adding any runtime validation. Remember also that in JavaScript `typeof null === "object"` and `typeof [] === "object"`, so plain-object guards must check `value !== null && !Array.isArray(value)`. [src:ts-basics] [src:ts-narrowing]

## Quick checks

```quarry-quick
- id: typescript/modules-declarations-and-runtime-validation/type-erasure-and-runtime-schema-validation/qc-as-no-runtime-check
  q: Does `const user = JSON.parse(raw) as User` emit runtime code that verifies `raw` matches `User`?
  a: No; type assertions are erased at compile time and emit zero runtime checks.
  why: TypeScript erases `as User` during compilation, leaving only `const user = JSON.parse(raw)` in the emitted JavaScript.
  cite: ts-basics
- id: typescript/modules-declarations-and-runtime-validation/type-erasure-and-runtime-schema-validation/qc-unknown-boundary
  q: How does assigning `JSON.parse(raw)` to `unknown` differ from leaving its default `any` return type?
  a: unknown requires narrowing or an explicit assertion before ordinary property access (allowing runtime validation to narrow the value), whereas any permits unchecked operations on that value.
  why: unknown is TypeScript's top type and rejects direct property reads or method calls before narrowing, while any allows unchecked operations on that value.
  cite: ts-narrowing
```
