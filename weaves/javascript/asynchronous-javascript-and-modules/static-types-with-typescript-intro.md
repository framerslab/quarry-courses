---
id: "7a96e606-f397-5c61-b3ac-b0653bb54bc6"
slug: static-types-with-typescript-intro
title: Static types with TypeScript
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/asynchronous-javascript-and-modules/static-types-with-typescript-intro
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-handbook
    publisher: Microsoft
    title: 'TypeScript Handbook: The Basics'
    url: https://www.typescriptlang.org/docs/handbook/2/basic-types.html
    accessed: "2026-12-09"
  - id: ts-everyday
    publisher: Microsoft
    title: 'TypeScript Handbook: Everyday Types'
    url: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: ts-new-programmer
    publisher: Microsoft
    title: 'TypeScript Handbook: TypeScript for the New Programmer'
    url: https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ts-narrowing
    publisher: Microsoft
    title: 'TypeScript Handbook: Narrowing'
    url: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: ts-functions
    publisher: Microsoft
    title: 'TypeScript Handbook: More on Functions'
    url: https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown
    accessed: "2026-12-23"
    license: All rights reserved
    section: unknown
  - id: ts-dom
    publisher: Microsoft
    title: 'TypeScript Handbook: DOM Manipulation'
    url: https://www.typescriptlang.org/docs/handbook/dom-manipulation.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ts-modules-theory
    publisher: Microsoft
    title: 'TypeScript Handbook: Modules - Theory'
    url: https://www.typescriptlang.org/docs/handbook/modules/theory.html
    accessed: "2026-12-23"
    license: All rights reserved
---

# Static types with TypeScript

## In plain words

TypeScript adds static type annotations (primitive types, interfaces, unions, and typed function signatures) on top of standard JavaScript syntax. A type checker verifies values against those annotations before code runs, reporting mismatched property names, nullable accesses, or incompatible argument types, and then erases the annotations to emit plain JavaScript. [src:ts-new-programmer] [src:ts-everyday]

Annotate function parameters and return values with colons, for example `function total(price: number, qty: number): number`, and describe object shapes with `interface` or `type` aliases. [src:ts-everyday] Union types such as `string | null` or discriminated unions like `{ ok: true; value: number } | { ok: false; error: string }` require narrowing each branch before accessing branch-specific fields. [src:ts-everyday] [src:ts-narrowing] Under strict null checking (`strictNullChecks`, included in `strict`), accessing a method on `value: string | null` fails at compile time until you guard against `null` with `if (value !== null)` (or return early on `if (value === null)`), narrowing `value` to `string`. [src:ts-handbook] [src:ts-everyday] [src:ts-narrowing]

Because TypeScript performs structural type checking at compile time and erases types from the emitted JavaScript, type annotations do not perform runtime validation on external JSON or user input. [src:ts-everyday] [src:ts-new-programmer] By default, TypeScript emits JavaScript even when type errors are reported; `noEmitOnError` stops that. [src:ts-handbook]

## Picture

```quarry-visual
caption: TypeScript reports compile-time diagnostics and erases type annotations to emit plain JavaScript; failed type checks block emission when noEmitOnError is enabled. [src:ts-handbook]
alt: 'Flowchart from app.ts into Type check: Pass goes through Erase types to emit plain app.js for the JavaScript runtime; Errors report diagnostics, stopping emission when noEmitOnError is enabled or continuing through Erase types by default.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[app.ts] --> C{Type check}
        C -->|Errors| R[Report diagnostics]
        R -->|noEmitOnError| X[Stop emit]
        R -->|Default| T[Erase types]
        C -->|Pass| T
        T --> J[app.js runtime]
    title: TypeScript check and type erasure
  alt: 'Left-to-right pipeline: app.ts enters Type check; Pass erases types to emit app.js; Errors report diagnostics and either stop emission under noEmitOnError or continue through Erase types to emit app.js by default.'
```

![Left-to-right pipeline: app.ts enters Type check; Pass erases types to emit app.js; Errors report diagnostics and either stop emission under noEmitOnError or continue through Erase types to emit app.js by default.](./assets/diagrams/static-types-with-typescript-intro-picture-1.svg)

## Why it works

TypeScript checks annotated property names, function arguments, and nullable unions (such as `Element | null` from `querySelector`) across files before execution, reporting type mismatches as compiler diagnostics. [src:ts-handbook] [src:ts-dom] [src:ts-modules-theory]

## The rule

Turn on `strict`, narrow a union before you read a field that only some members have, and avoid `any`. Validate untrusted data at runtime, because types disappear after compilation. [src:ts-handbook] [src:ts-everyday]

## How to do it

1. Annotate function parameters and public object shapes (`interface Item { name: string; price: number }`) while letting TypeScript infer local variables.
2. Model fallible operations with a discriminated union such as `type Result = { ok: true; value: number } | { ok: false; error: string }`.
3. Narrow a discriminated union with `if (result.ok)` so TypeScript knows `result.value` exists in the true branch and `result.error` exists in the else branch, and narrow a nullable union like `string | null` with `if (value !== null)` (or an early return on `if (value === null)`) before calling string methods. [src:ts-narrowing] [src:ts-everyday]
4. Treat decoded JSON from `fetch` or `localStorage` as `unknown` and validate its shape at runtime before reading its fields.

## Worked example

```quarry-example
- id: javascript/asynchronous-javascript-and-modules/static-types-with-typescript-intro/discriminated-union-erasure
  title: Run the emitted JavaScript of a narrowed discriminated union
  code: |
    // Emitted JS after TypeScript checks and erases:
    // type Result = { ok: true; value: number } | { ok: false; error: string };
    function formatResult(result) {
      if (result.ok) {
        return `total=${result.value}`;
      }
      return `error=${result.error}`;
    }
    console.log(formatResult({ ok: true, value: 42 }));
    console.log(formatResult({ ok: false, error: "empty cart" }));
  stdin: ""
  output: |
    total=42
    error=empty cart
  text: 'In TypeScript source, annotating `result: Result` checks at compile time that `result.value` is read only when `result.ok` is `true` and `result.error` only when `result.ok` is `false`. [src:ts-narrowing] After type erasure, only the runtime JavaScript above executes. [src:ts-handbook]'
```

## Trace

```quarry-trace
caption: Trace compile-time narrowing alongside emitted runtime execution for both branches of formatResult
columns:
- Input / Branch
- Narrowed TS type
- Runtime expression
- Output
rows:
- cells:
  - '{ ok: true, value: 42 } (result.ok === true)'
  - '{ ok: true; value: number }'
  - '`total=${result.value}`'
  - '"total=42"'
  text: TypeScript permits result.value here and forbids result.error; with result.value equal to 42, the expression produces "total=42". [src:ts-narrowing]
- cells:
  - '{ ok: false, error: "empty cart" } (result.ok === false)'
  - '{ ok: false; error: string }'
  - '`error=${result.error}`'
  - '"error=empty cart"'
  text: TypeScript narrows to the error branch and permits result.error; with result.error equal to "empty cart", the expression produces "error=empty cart". [src:ts-narrowing]
```

## The trap

Writing `const data = (await res.json()) as User;` asserts a type without checking any field at runtime: if the server returns `{}` instead of a `User`, the code compiles without type errors, the wrong assertion raises no exception at runtime, and each missing field reads as `undefined`. [src:ts-everyday] [src:ts-handbook] Prefer `unknown` plus a runtime type guard, and avoid silencing diagnostics with `any`. [src:ts-functions] [src:ts-narrowing] [src:ts-everyday]

## Quick checks

```quarry-quick
- id: javascript/asynchronous-javascript-and-modules/static-types-with-typescript-intro/qc-type-erasure
  q: 'If a TypeScript function has signature `function double(n: number): number`, does TypeScript automatically throw a `TypeError` at runtime when untrusted JSON passes a string?'
  a: No; TypeScript erases type annotations before JavaScript runs, so runtime checks must validate untrusted data.
  why: The string reaches the function unchecked. With a body of `n * 2`, the string `"4"` quietly gives 8 and `"tea"` gives `NaN`.
  cite: ts-handbook
- id: javascript/asynchronous-javascript-and-modules/static-types-with-typescript-intro/qc-narrowing
  q: 'Given `value: string | null`, why does `value.toUpperCase()` produce a compile error in strict TypeScript, and how do you fix it?'
  a: value might be null; narrow it first with an `if (value !== null)` check before calling `value.toUpperCase()` inside that branch (or return early on `if (value === null)` and call `value.toUpperCase()` afterward).
  why: With strictNullChecks enabled, TypeScript requires handling null and undefined explicitly before calling methods on a nullable union.
  cite: ts-everyday
```
