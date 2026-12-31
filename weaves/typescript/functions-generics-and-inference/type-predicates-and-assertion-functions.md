---
id: "930198af-41f2-596b-84f6-bdd34d2c3537"
slug: type-predicates-and-assertion-functions
title: Type predicates and assertion functions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/functions-generics-and-inference/type-predicates-and-assertion-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-narrowing
    publisher: Microsoft
    title: 'The TypeScript Handbook: Narrowing'
    url: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
    accessed: "2026-12-10"
  - id: ts-37-asserts
    publisher: Microsoft
    title: 'TypeScript 3.7 Release Notes: Assertion Functions'
    url: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html
    accessed: "2026-12-10"
  - id: ts-55-predicates
    publisher: Microsoft
    title: 'TypeScript 5.5 Release Notes: Inferred Type Predicates'
    url: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
    accessed: "2026-12-10"
  - id: tt-utility-functions
    publisher: Total TypeScript
    title: 'Total TypeScript Essentials, chapter 16: Utility Folder Development'
    url: https://www.totaltypescript.com/books/total-typescript-essentials/utility-folder-development-in-typescript#type-predicates
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Type Predicates
  - id: ts-predicate-inference
    publisher: Microsoft
    title: 'TypeScript pull request 57465: Infer type predicates from function bodies using control flow analysis'
    url: https://github.com/microsoft/TypeScript/pull/57465
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ts-assertion-calls
    publisher: Microsoft
    title: 'TypeScript pull request 32695: Assertions in control flow analysis'
    url: https://github.com/microsoft/TypeScript/pull/32695
    accessed: "2026-12-24"
    license: All rights reserved
---

# Type predicates and assertion functions

## In plain words

When built-in checks like `typeof` or `in` are repeated across a codebase, you can extract them into reusable user-defined type guards. [src:ts-narrowing] [src:tt-utility-functions] A type predicate annotates a boolean function's return type as `value is Target`, telling TypeScript to narrow `value` to `Target` inside the `true` branch and exclude `Target` in the `false` branch where the original type allows that narrowing (for example, a value of type `unknown` remains `unknown` in the `false` branch). [src:ts-narrowing] [src:ts-predicate-inference]

An assertion function uses the return annotation `asserts value is Target` (or `asserts condition`) and throws an error whenever the runtime check fails. [src:ts-37-asserts] Because normal execution only continues when the assertion returns normally, TypeScript narrows `value` to `Target` along the continuing control-flow path for as long as the narrowing remains valid. [src:ts-37-asserts] [src:ts-narrowing]

Type predicates also power `Array.prototype.filter`: passing `isUser` to `raw.filter(isUser)` narrows `unknown[]` directly to `User[]`. [src:ts-narrowing] [src:ts-55-predicates] Starting in TypeScript 5.5, TypeScript can infer type predicates automatically for many simple inline functions like `(x) => x !== null`, though a validator that checks several fields of an object takes an explicit `value is Target` annotation so that TypeScript narrows the value to the named type. [src:ts-55-predicates] [src:tt-utility-functions]

## Picture

```quarry-visual
caption: Type predicates split control flow by boolean return value, while a successful assertion narrows the value along the continuing control-flow path for as long as the narrowing remains valid. [src:ts-narrowing] [src:ts-37-asserts]
alt: Flowchart comparing isUser (x is User) returning boolean (true branch narrows x to User, false branch excludes User where the original type allows that narrowing; for example, a value of type unknown remains unknown in the false branch) with assertUser (asserts x is User), where returning normally narrows x along the continuing control-flow path and failing throws Error.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        P[isUser: x is User] -->|true| U1[Narrow x to User]
        P -->|false| O1[Exclude User if narrowable]
        A[assertUser: asserts x is User] -->|returns| U2[Narrow x on path]
        A -->|fails| E((Throws Error))
    title: Predicate vs assertion guard
  alt: Horizontal diagram contrasting boolean type predicate branching (narrowing to User on true and excluding User on false where the original type allows narrowing) with throwing assertion function narrowing.
```

![Horizontal diagram contrasting boolean type predicate branching (narrowing to User on true and excluding User on false where the original type allows narrowing) with throwing assertion function narrowing.](./assets/diagrams/type-predicates-and-assertion-functions-picture-1.svg)

## Why it works

Type predicates and assertion functions let the compiler narrow values across helper call boundaries, narrowing `Array.prototype.filter` results to concrete element types and narrowing asserted values along continuing paths when the check returns normally. [src:ts-narrowing] [src:ts-37-asserts]

## The rule

Verify every required runtime property inside a type predicate (`value is T`) so the runtime check matches the annotated type, [src:tt-utility-functions] and use explicit type annotations on assertion functions (`asserts value is T`) so control-flow analysis narrows the value along the continuing path. [src:ts-assertion-calls] [src:ts-37-asserts]

## How to do it

1. Write a boolean guard returning `value is Target` that verifies `typeof`, `!== null`, and every required field's runtime type. [src:ts-narrowing] [src:tt-utility-functions]
2. Pass your type predicate directly to `array.filter(isTarget)` to narrow mixed arrays into `Target[]`. [src:ts-narrowing]
3. Write an `asserts value is T` helper that throws an `Error` on failure when missing data should abort the current flow. [src:ts-37-asserts]
4. Let TypeScript 5.5+ infer simple predicates on concise checks like `(x) => x !== undefined`, and write explicit `value is T` signatures on structural object guards. [src:ts-55-predicates] [src:tt-utility-functions]

## Worked example

```quarry-example
- id: typescript/functions-generics-and-inference/type-predicates-and-assertion-functions/predicate-filter-and-assert
  title: Filter unknown records with a type predicate and narrow with an assertion function
  code: |
    interface User {
      id: number;
      name: string;
    }

    function isUser(value: unknown): value is User {
      return (
        typeof value === "object" &&
        value !== null &&
        "id" in value &&
        "name" in value &&
        typeof value.id === "number" &&
        typeof value.name === "string"
      );
    }

    function assertDefined<T>(value: T | null | undefined, label: string): asserts value is T {
      if (value === null || value === undefined) {
        throw new Error(`Missing ${label}`);
      }
    }

    const raw: unknown[] = [{ id: 1, name: "Ada" }, "skip", null, { id: 2, name: "Grace" }];
    const users: User[] = raw.filter(isUser);
    const lead = users.find((user) => user.id === 1);
    assertDefined(lead, "lead user");
    console.log(users.length, lead.name.toUpperCase());
  stdin: ""
  output: "2 ADA\n"
  text: '`raw.filter(isUser)` drops `"skip"` and `null`, narrowing `unknown[]` to `User[]` with length `2`. `users.find(...)` returns `User | undefined`, because no user might match. `assertDefined(lead, "lead user")` verifies `lead` is neither `null` nor `undefined` and narrows `lead` from `User | undefined` to `User`, allowing `lead.name.toUpperCase()` to print `2 ADA`. [src:ts-narrowing] [src:ts-37-asserts]'
```

## Trace

```quarry-trace
caption: Trace predicate filtering and assertion narrowing line by line
columns:
- Line
- Static type
- Runtime state
rows:
- cells:
  - 'const raw: unknown[] = [...];'
  - unknown[]
  - "4 mixed elements"
  text: Holds two valid user objects, a string, and null.
- cells:
  - 'const users: User[] = raw.filter(isUser);'
  - User[]
  - "2 User objects (Ada, Grace)"
  text: Array.prototype.filter uses the value is User predicate overload to narrow the result to User[]. [src:ts-narrowing] [src:ts-55-predicates]
- cells:
  - const lead = users.find((user) => user.id === 1);
  - User | undefined
  - '{ id: 1, name: "Ada" }'
  text: find might match no element, so its static type includes undefined.
- cells:
  - assertDefined(lead, "lead user");
  - 'lead narrows: User | undefined -> User'
  - Does not throw (lead is Ada)
  text: Returning normally narrows lead to User along the continuing control-flow path. [src:ts-37-asserts]
- cells:
  - console.log(users.length, lead.name.toUpperCase());
  - void
  - Prints 2 ADA
  text: Accesses lead.name directly because lead has narrowed to User at this line. [src:ts-37-asserts]
```

## The trap

TypeScript trusts the runtime body of a manually written `value is T` function without verifying that every property of `T` was actually checked; a sloppy predicate that forgets `typeof value.id === "number"` can let malformed objects pass as `User` and crash later. [src:tt-utility-functions] [src:ts-55-predicates] Also, assertion functions require an explicit type annotation (such as a `function` declaration or explicitly typed arrow variable) or TypeScript will refuse to narrow callers. [src:ts-assertion-calls]

## Quick checks

```quarry-quick
- id: typescript/functions-generics-and-inference/type-predicates-and-assertion-functions/qc-filter-predicate
  q: Why does `raw.filter(isUser)` return `User[]` when `isUser` has return type `value is User`?
  a: Array.prototype.filter has an overload for type predicate callbacks that narrows the output array element type to the predicate's target type.
  why: Without a type predicate (explicit or inferred), filter returns the original wider array element type.
  cite: ts-narrowing
- id: typescript/functions-generics-and-inference/type-predicates-and-assertion-functions/qc-asserts-vs-predicate
  q: 'How does control-flow narrowing differ between `isUser(x): x is User` and `assertUser(x): asserts x is User`?'
  a: A type predicate returns a boolean and narrows x according to the result; an assertion function throws on failure and narrows x to User on paths where the call returns normally.
  why: Because an assertion function only returns normally when the check succeeds, TypeScript narrows x along the continuing control-flow path for as long as the narrowing remains valid (until a reassignment or control-flow merge changes it).
  cite: ts-37-asserts
- id: typescript/functions-generics-and-inference/type-predicates-and-assertion-functions/qc-inferred-predicates
  q: Starting in TypeScript 5.5, what type does `[1, null, 2].filter((x) => x !== null)` infer automatically?
  a: number[]
  why: TypeScript 5.5 infers the type predicate `x is number` here, because the check is true for every number and false for `null`.
  cite: ts-55-predicates
```
