---
id: "4795c286-9809-5d0a-967f-218649134c91"
slug: contextual-typing-const-assertions-and-satisfies
title: Contextual typing, as const, and satisfies
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/functions-generics-and-inference/contextual-typing-const-assertions-and-satisfies
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-everyday
    publisher: Microsoft
    title: 'The TypeScript Handbook: Everyday Types'
    url: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
    accessed: "2026-12-10"
  - id: ts-34-const
    publisher: Microsoft
    title: 'TypeScript 3.4 Release Notes: const assertions'
    url: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html
    accessed: "2026-12-10"
  - id: ts-49-satisfies
    publisher: Microsoft
    title: 'TypeScript 4.9 Release Notes: The satisfies Operator'
    url: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html
    accessed: "2026-12-10"
---

# Contextual typing, as const, and satisfies

## In plain words

TypeScript infers types in two directions: bottom-up from values (often widening mutable object properties like `{ method: "GET" }` from `"GET"` to `string`) and top-down through contextual typing when a callback or literal appears where a known type is expected. Widening, `as const`, and `satisfies` control whether inferred types stay at literal values or widen to general types. [src:ts-everyday] [src:ts-34-const] [src:ts-49-satisfies]

Appending `as const` to a literal expression preserves literal types at compile time: string and number properties keep their exact literal types instead of widening, literal object properties become `readonly` at compile time, and array literals become `readonly` tuples, with no runtime freezing effect. [src:ts-34-const]

The `satisfies` operator (`expr satisfies TargetType`) checks compatibility with `TargetType` and can influence inference through contextual typing while keeping the expression's narrower inferred type; literal types may widen depending on the contextual type (for example, `({ path: "/health" } satisfies { path: string }).path` has type `string`). Unlike a `: TargetType` annotation (which supplies the declared `TargetType`) or an `as TargetType` assertion (which overrides the inferred type), `as const satisfies TargetType` checks compatibility with `TargetType` while keeping literal keys and compile-time `readonly` literal properties. [src:ts-49-satisfies]

## Picture

```quarry-visual
caption: An annotation supplies the declared type, as const preserves literal types and gives literal properties and tuples compile-time readonly types without freezing at runtime, and satisfies checks compatibility and can influence inference through contextual typing (literal types may widen depending on the contextual type). [src:ts-34-const] [src:ts-49-satisfies]
alt: 'Flowchart branching from Object literal into three paths: Colon annotation supplies the declared Type, as const preserves literal types with compile-time readonly properties, and satisfies Type checks compatibility and can influence inference through contextual typing, where literal types may widen depending on the contextual type.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        O[Object literal] --> A[Colon annotation]
        O --> C[as const]
        O --> S[satisfies Type]
        A --> AW[Supplies declared Type]
        C --> CR[Compile-time readonly literals]
        S --> SK[Checks compatibility, contextual inference]
    title: Annotate vs as const vs satisfies
  alt: Top-down flowchart comparing colon type annotation supplying the declared type, as const preserving compile-time readonly literals, and satisfies checking compatibility and influencing inference through contextual typing (where literal types may widen depending on the contextual type).
```

![Top-down flowchart comparing colon type annotation supplying the declared type, as const preserving compile-time readonly literals, and satisfies checking compatibility and influencing inference through contextual typing (where literal types may widen depending on the contextual type).](./assets/diagrams/contextual-typing-const-assertions-and-satisfies-picture-1.svg)

## Why it works

`as const` preserves literal property types and tuple elements at compile time, and `satisfies` reports values that do not match the target type while retaining exact keys for indexing. [src:ts-34-const] [src:ts-49-satisfies]

## The rule

Rely on contextual typing for inline callbacks, add `as const` when literals and tuples must not widen at compile time, and use `satisfies` to check compatibility without replacing the expression's inferred type with the target type (the target can still influence inference through contextual typing, including whether literals widen). [src:ts-everyday] [src:ts-34-const] [src:ts-49-satisfies]

## How to do it

1. Omit parameter annotations on inline callbacks such as `names.map((name) => ...)` when TypeScript already knows the array's element type contextually. [src:ts-everyday]
2. Append `as const` to lookup tables and constant arrays so their literal properties and elements retain exact literal and compile-time readonly tuple types. [src:ts-34-const]
3. Chain `as const satisfies TargetType` on config maps to check compatibility against `TargetType` while keeping specific property keys. [src:ts-49-satisfies]
4. Use `satisfies TargetType` instead of `as TargetType` to check compatibility against `TargetType` without replacing the expression's inferred type with `TargetType` (the target can still influence inference through contextual typing, including whether literals widen). [src:ts-49-satisfies]

## Worked example

```quarry-example
- id: typescript/functions-generics-and-inference/contextual-typing-const-assertions-and-satisfies/as-const-and-satisfies
  title: Preserve exact route keys and literals with as const satisfies
  code: |
    type RouteMap = Record<string, { readonly path: string; readonly method: "GET" | "POST" }>;

    const routes = {
      health: { path: "/health", method: "GET" },
      login: { path: "/login", method: "POST" },
    } as const satisfies RouteMap;

    const names = ["health", "login"] as const;
    const summaries = names.map((name) => `${routes[name].method} ${routes[name].path}`);
    console.log(summaries.join(" | "));
  stdin: ""
  output: |
    GET /health | POST /login
  text: '`as const` keeps the exact keys `"health"` and `"login"` plus literal `method` values, while `satisfies RouteMap` checks every entry against the allowed HTTP methods. Because `names` is `readonly ["health", "login"]`, contextual typing infers `name` as `"health" | "login"`, which TypeScript accepts as an index into `routes`. [src:ts-34-const] [src:ts-49-satisfies] [src:ts-everyday]'
```

## Trace

```quarry-trace
caption: Trace literal preservation, satisfies checking, and contextual callback inference
columns:
- Binding / expression
- Inferred static type
- Why it compiles
rows:
- cells:
  - routes
  - '{ readonly health: ...; readonly login: ... }'
  - as const preserves literal types and compile-time readonly properties; satisfies RouteMap checks compatibility
  text: Preserves literal types and makes literal properties readonly at compile time (the object remains mutable at runtime unless separately frozen), while satisfies RouteMap checks compatibility without widening keys to string. [src:ts-34-const] [src:ts-49-satisfies]
- cells:
  - names
  - readonly ["health", "login"]
  - as const turns the array into a readonly tuple of exact keys
  text: Keeps exact literal tuple elements instead of widening to string[]. [src:ts-34-const]
- cells:
  - (name) => ...
  - 'name: "health" | "login"'
  - Contextual typing from names.map infers the literal union
  text: Allows routes[name] without casts or undefined checks. [src:ts-everyday]
- cells:
  - console.log(summaries.join(" | "))
  - void
  - Prints GET /health | POST /login
  text: Joins both formatted route summaries into one output line. [src:ts-everyday]
```

## The trap

Annotating `const routes: RouteMap = { health: ... }` supplies `Record<string, ...>` as the declared type, dropping the known keys `"health"` and `"login"` so `routes.health` loses its literal precision and `routes.typo` might not error under index signatures. Conversely, `as RouteMap` is a type assertion that can override missing fields; use `satisfies` to check compatibility against `RouteMap`. [src:ts-49-satisfies]

## Quick checks

```quarry-quick
- id: typescript/functions-generics-and-inference/contextual-typing-const-assertions-and-satisfies/qc-satisfies-vs-annotation
  q: 'How does `const cfg = { port: 8080 } satisfies Record<string, number>` differ from `const cfg: Record<string, number> = { port: 8080 }`?'
  a: With satisfies, TypeScript checks that all values are numbers while keeping the exact key `port`; with the colon annotation, cfg has the declared type Record<string, number> and loses knowledge of the specific key.
  why: satisfies checks compatibility without replacing the expression's narrower inferred type.
  cite: ts-49-satisfies
- id: typescript/functions-generics-and-inference/contextual-typing-const-assertions-and-satisfies/qc-as-const-widening
  q: 'In `const req = { method: "GET" } as const;`, what is the inferred type of `req.method`?'
  a: '"GET"'
  why: Without as const, req.method widens to string because object properties are mutable by default; as const marks the method property readonly at compile time and keeps its value type as the string literal "GET".
  cite: ts-34-const
- id: typescript/functions-generics-and-inference/contextual-typing-const-assertions-and-satisfies/qc-contextual-callback
  q: 'Why does `["a", "b"].map((s) => s.toUpperCase())` type-check without annotating `(s: string)`?'
  a: Contextual typing infers s as string from the signature of Array.prototype.map on string[].
  why: When a function expression appears in a typed position, TypeScript pushes parameter types down from the expected function signature.
  cite: ts-everyday
```
