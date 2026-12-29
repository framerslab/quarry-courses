---
id: "1302179c-cdc0-517a-b967-68996ee6e62e"
slug: keyof-indexed-access-and-typeof-operators
title: keyof, indexed access, and typeof
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/mapped-conditional-and-utility-types/keyof-indexed-access-and-typeof-operators
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-keyof
    publisher: Microsoft
    title: 'The TypeScript Handbook: Keyof Type Operator'
    url: https://www.typescriptlang.org/docs/handbook/2/keyof-types.html
    accessed: "2026-12-10"
  - id: ts-typeof
    publisher: Microsoft
    title: 'The TypeScript Handbook: Typeof Type Operator'
    url: https://www.typescriptlang.org/docs/handbook/2/typeof-types.html
    accessed: "2026-12-10"
  - id: ts-indexed
    publisher: Microsoft
    title: 'The TypeScript Handbook: Indexed Access Types'
    url: https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html
    accessed: "2026-12-10"
---

# keyof, indexed access, and typeof

## In plain words

TypeScript derives new types directly from existing values and object shapes through three type operators. In type position, `typeof value` extracts the static type of a variable or function, `keyof T` produces the union of all property keys of `T`, and indexed access (`T[K]`) reads the property type at key `K`. On a string index signature `{ [k: string]: V }`, `keyof` yields `string | number` because JavaScript coerces numeric keys to strings (`obj[0]` accesses `obj["0"]`). [src:ts-typeof] [src:ts-keyof] [src:ts-indexed]

Chaining these three operators creates a single source of truth: given a constant lookup table declared `as const`, `keyof typeof TABLE` gives the exact union of key literals and `(typeof TABLE)[keyof typeof TABLE]` gives the exact union of value literals. Adding or renaming one entry in the runtime object updates every derived type automatically. [src:ts-typeof] [src:ts-keyof] [src:ts-indexed]

Pairing `keyof` and `T[K]` with generics types generic property readers such as `pluck<T, K extends keyof T>(obj: T, key: K): T[K]`. Because `K` is constrained to keys that exist on `T`, undeclared key names fail at compile time and the return type matches the exact field selected. [src:ts-keyof] [src:ts-indexed]

## Picture

```quarry-visual
caption: Chaining typeof, keyof, and indexed access derives both key unions and value unions from one runtime constant. [src:ts-typeof] [src:ts-keyof] [src:ts-indexed]
alt: Flowchart showing the runtime value HTTP_CODES passing through typeof to an Object type, which branches via keyof to a Key union and via indexed access to a Value union.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        V[Value: HTTP_CODES] -->|typeof| T[Object type]
        T -->|keyof| K[Key union]
        T -->|indexed access| E[Value union]
    title: Type query operator chain
  alt: Horizontal diagram showing typeof producing an object type from the runtime value HTTP_CODES, then keyof and indexed access deriving key and value unions.
```

![Horizontal diagram showing typeof producing an object type from the runtime value HTTP_CODES, then keyof and indexed access deriving key and value unions.](./assets/diagrams/keyof-indexed-access-and-typeof-operators-picture-1.svg)

## Why it works

Chaining `typeof`, `keyof`, and indexed access derives key and value literal unions directly from one `as const` runtime object, and constraining `K extends keyof T` causes the compiler to accept only keys declared on `T` and return `T[K]`. [src:ts-keyof] [src:ts-indexed]

## The rule

Use `typeof` in type position to query an identifier's static type, `keyof` to obtain valid property keys, and `T[K]` (or `Arr[number]` for arrays and tuples) to look up property or element types. [src:ts-typeof] [src:ts-keyof] [src:ts-indexed]

## How to do it

1. Define constant tables with `as const` so `typeof TABLE` preserves exact literal values instead of widening to `string` or `number`. [src:ts-typeof]
2. Derive key unions with `type Key = keyof typeof TABLE` and value unions with `type Val = (typeof TABLE)[Key]`. [src:ts-keyof] [src:ts-indexed]
3. Constrain generic property helpers with `<T, K extends keyof T>` and return `T[K]` so callers get the specific field type. [src:ts-keyof] [src:ts-indexed]
4. Extract an array or tuple's element union with `type Elem = (typeof list)[number]`. [src:ts-indexed]

## Worked example

```quarry-example
- id: typescript/mapped-conditional-and-utility-types/keyof-indexed-access-and-typeof-operators/type-safe-property-lookup
  title: Derive key and value unions from an object and check property keys at compile time
  code: |
    const HTTP_CODES = {
      ok: 200,
      created: 201,
      notFound: 404,
    } as const;

    type CodeName = keyof typeof HTTP_CODES;
    type CodeValue = (typeof HTTP_CODES)[CodeName];

    function pluck<T, K extends keyof T>(obj: T, key: K): T[K] {
      return obj[key];
    }

    const codeName: CodeName = "notFound";
    const code: CodeValue = pluck(HTTP_CODES, codeName);
    const label = pluck({ host: "api.local", port: 8443 }, "host");
    console.log(`${codeName}=${code} host=${label}`);
  stdin: ""
  output: |
    notFound=404 host=api.local
  text: '`keyof typeof HTTP_CODES` produces `"ok" | "created" | "notFound"`, and indexing `(typeof HTTP_CODES)[CodeName]` produces `200 | 201 | 404`. `pluck` verifies that each key exists on its target object and returns `T[K]` directly, printing `notFound=404 host=api.local`. [src:ts-typeof] [src:ts-keyof] [src:ts-indexed]'
```

## Trace

```quarry-trace
caption: Trace type derivation and generic indexed-access lookups
columns:
- Type or call
- Resolved type
- Runtime value
rows:
- cells:
  - CodeName = keyof typeof HTTP_CODES
  - '"ok" | "created" | "notFound"'
  - type only
  text: Extracts the exact property names of HTTP_CODES as a literal union. [src:ts-keyof]
- cells:
  - CodeValue = (typeof HTTP_CODES)[CodeName]
  - "200 | 201 | 404"
  - type only
  text: Indexes the object type with the key union to collect every literal numeric code. [src:ts-indexed]
- cells:
  - 'pluck(HTTP_CODES, codeName) (after const codeName: CodeName = "notFound")'
  - "404 if codeName is narrowed to \"notFound\"; 200 | 201 | 404 if unnarrowed CodeName"
  - "404"
  text: 'The resolved return type depends on the static type of codeName at the call: because const codeName: CodeName = "notFound" narrows codeName to "notFound", pluck returns 404 (assignable to CodeValue); if codeName has the full unnarrowed CodeName type, pluck returns 200 | 201 | 404. [src:ts-indexed]'
- cells:
  - 'pluck({ host: "api.local", port: 8443 }, "host")'
  - string
  - '"api.local"'
  text: Infers K = "host" and returns T["host"], which is string. [src:ts-keyof]
```

## The trap

In type position, `typeof` only works on identifiers and property paths, never on call expressions: writing `type Out = typeof getUser()` is invalid; write `ReturnType<typeof getUser>` instead. Similarly, `T[key]` inside a type expression requires a *type* between brackets; indexing with a runtime `const key = "host"` fails unless you write `T[typeof key]`. [src:ts-typeof] [src:ts-indexed]

## Quick checks

```quarry-quick
- id: typescript/mapped-conditional-and-utility-types/keyof-indexed-access-and-typeof-operators/qc-array-number-index
  q: Given `const roles = ["viewer", "editor"] as const;`, what type does `type Role = (typeof roles)[number];` produce?
  a: '"viewer" | "editor"'
  why: Indexing a readonly tuple or array type with [number] extracts the union of all its element types.
  cite: ts-indexed
- id: typescript/mapped-conditional-and-utility-types/keyof-indexed-access-and-typeof-operators/qc-keyof-string-index
  q: 'Why does `keyof { [k: string]: boolean }` evaluate to `string | number` instead of `string` alone?'
  a: In JavaScript objects, numeric keys are coerced to strings (obj[0] accesses obj["0"]), so TypeScript includes both string and number in string index signature keys.
  why: Because obj[0] and obj["0"] refer to the same property at runtime, a string index signature accepts both string and number keys.
  cite: ts-keyof
- id: typescript/mapped-conditional-and-utility-types/keyof-indexed-access-and-typeof-operators/qc-typeof-call-trap
  q: Why does `type Result = typeof fetchUser();` fail to compile, and how do you extract a function's return type instead?
  a: Type-level typeof only accepts identifiers or property chains, not call expressions; use ReturnType<typeof fetchUser>.
  why: TypeScript restricts type-position typeof to value names to keep type queries free of side-effecting expressions.
  cite: ts-typeof
```
