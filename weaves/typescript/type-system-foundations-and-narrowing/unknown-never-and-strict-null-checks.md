---
id: "455101f4-edf6-5523-a076-1cf5a6019033"
slug: unknown-never-and-strict-null-checks
title: unknown, never, and strictNullChecks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/type-system-foundations-and-narrowing/unknown-never-and-strict-null-checks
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
  - id: ts-strict-null
    publisher: Microsoft
    title: 'TypeScript TSConfig Reference: strictNullChecks'
    url: https://www.typescriptlang.org/tsconfig/strictNullChecks.html
    accessed: "2026-12-10"
  - id: ts-everyday
    publisher: Microsoft
    title: 'The TypeScript Handbook: Everyday Types'
    url: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
    accessed: "2026-12-10"
---

# unknown, never, and strictNullChecks

## In plain words

TypeScript's type hierarchy has a top type (`unknown`) and a bottom type (`never`). Any value can be assigned to `unknown`, and TypeScript forbids calling methods or reading properties on `unknown` until you narrow it. By contrast, `never` represents a set with zero values: functions that always throw or loop forever return `never`, and `never` is assignable to every type. [src:ts-narrowing] [src:ts-everyday]

The `any` type is an escape hatch that turns off type checking for a value and propagates through expressions, permitting property accesses and argument types without compiler checks. Replacing `any` with `unknown` at boundaries (such as `JSON.parse` or `catch` clauses) causes the compiler to reject direct property reads, method calls, and arithmetic on the value until it is narrowed. [src:ts-everyday] [src:ts-narrowing]

With `strictNullChecks` enabled (part of `strict: true`), `null` and `undefined` are not assignable to `string`, `number`, or object types. Whenever a value can be absent, its type explicitly includes `null` or `undefined`, and you handle `null` or `undefined` with narrowing, optional chaining (`?.`), and nullish coalescing (`??`). [src:ts-strict-null] [src:ts-everyday]

## Picture

```quarry-visual
caption: unknown sits at the top and requires narrowing to concrete types, never sits at the bottom for impossible branches, and any bypasses checking. [src:ts-narrowing] [src:ts-everyday]
alt: Hierarchy flowchart showing unknown at the top leading via narrow first to concrete types string or number, which narrow to never at the bottom on impossible branches, while any sits off to the side bypassing checks.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        U[unknown: top type] -->|narrow first| C[string or number]
        C -->|impossible branch| N[never: bottom type]
        A[any: disables checks] -.->|bypasses| C
    title: Top, concrete, and bottom types
  alt: Diagram showing unknown at the top requiring narrowing, never at the bottom for impossible states, and any bypassing type checks.
```

![Diagram showing unknown at the top requiring narrowing, never at the bottom for impossible states, and any bypassing type checks.](./assets/diagrams/unknown-never-and-strict-null-checks-picture-1.svg)

## Why it works

Enabling `strictNullChecks` causes the compiler to report unguarded property accesses and calls on `null` or `undefined`, and typing external values as `unknown` causes the compiler to reject operations on them until narrowed. [src:ts-strict-null] [src:ts-everyday]

## The rule

Keep `strictNullChecks` enabled, type unverified inputs as `unknown` instead of `any`, handle missing values with `?.` and `??`, and avoid the non-null assertion operator (`!`) except where a runtime invariant is already proven. [src:ts-strict-null] [src:ts-everyday] [src:ts-narrowing]

## How to do it

1. Annotate unvalidated external inputs as `unknown` and narrow them with `typeof`, `in`, or schema guards before reading fields. [src:ts-narrowing]
2. Include `| null` or `| undefined` explicitly in return types when a lookup may find nothing. [src:ts-strict-null]
3. Chain nullable property reads with `?.` and provide fallback values for `null` or `undefined` with `??` rather than using the `!` assertion. [src:ts-everyday]
4. Use `never` for functions that always throw and for exhaustive branch verification. [src:ts-narrowing]

## Worked example

```quarry-example
- id: typescript/type-system-foundations-and-narrowing/unknown-never-and-strict-null-checks/safe-unknown-and-nullish
  title: Narrow unknown with typeof and resolve nullable fields with ?. and ??
  code: |
    type Profile = { name: string; nickname?: string | null };

    function readLabel(input: unknown): string {
      if (typeof input === "string") {
        return input.trim().toUpperCase();
      }
      return "UNKNOWN";
    }

    function displayName(profile: Profile | null): string {
      return profile?.nickname ?? profile?.name ?? "Guest";
    }

    console.log(readLabel("  ts  "), readLabel(42));
    console.log(displayName({ name: "Lin", nickname: null }), displayName(null));
  stdin: ""
  output: |
    TS UNKNOWN
    Lin Guest
  text: '`readLabel` accepts `unknown`, so calling `.trim()` is only permitted inside the `typeof input === "string"` branch; passing `42` skips the string branch and returns `"UNKNOWN"`. `displayName` uses optional chaining and `??` so a `null` nickname falls back to `name` (`"Lin"`) and a `null` profile falls back to `"Guest"`. [src:ts-narrowing] [src:ts-strict-null]'
```

## Trace

```quarry-trace
caption: Trace unknown narrowing and nullish fallbacks
columns:
- Call
- Narrowing / operator path
- Returned
rows:
- cells:
  - readLabel("  ts  ")
  - typeof === "string" -> trim().toUpperCase()
  - '"TS"'
  text: Narrows unknown to string and returns normalized uppercase text. [src:ts-narrowing]
- cells:
  - readLabel(42)
  - typeof === "string" is false -> fallback
  - '"UNKNOWN"'
  text: Takes the fallback branch because typeof 42 === "string" is false. [src:ts-narrowing]
- cells:
  - 'displayName({ name: "Lin", nickname: null })'
  - nickname is null -> ?? reads profile.name
  - '"Lin"'
  text: Nullish coalescing skips null nickname and resolves to name. [src:ts-strict-null]
- cells:
  - displayName(null)
  - profile?.nickname and profile?.name are undefined -> ?? "Guest"
  - '"Guest"'
  text: Optional chaining evaluates to undefined when profile is null, and ?? selects "Guest". [src:ts-strict-null]
```

## The trap

The postfix non-null assertion `profile!.name` tells TypeScript to drop `null` and `undefined` from the static type without emitting any runtime guard, so a `null` value throws `TypeError` at runtime. Likewise, writing `x: any` disables compiler errors on operations using `x` instead of requiring narrowing before use. [src:ts-everyday] [src:ts-strict-null]

## Quick checks

```quarry-quick
- id: typescript/type-system-foundations-and-narrowing/unknown-never-and-strict-null-checks/qc-unknown-vs-any
  q: What happens if you call `input.toUpperCase()` directly when `input` is typed as `unknown` versus when it is typed as `any`?
  a: With unknown, TypeScript reports a compile error until you narrow it; with any, TypeScript allows the call without checking.
  why: unknown forbids member access before narrowing, whereas any permits unchecked operations on that value.
  cite: ts-everyday
- id: typescript/type-system-foundations-and-narrowing/unknown-never-and-strict-null-checks/qc-strict-null-checks
  q: With `strictNullChecks` turned on, is `null` assignable to a variable of type `string`?
  a: No; to assign null, the variable's type must explicitly include null (for example, string | null).
  why: With strictNullChecks enabled, null and undefined are distinct types rather than subtypes of every type, so a variable that can hold null must include null in its type.
  cite: ts-strict-null
- id: typescript/type-system-foundations-and-narrowing/unknown-never-and-strict-null-checks/qc-non-null-assertion
  q: Does writing `profile!.name` add a runtime null check to the emitted JavaScript?
  a: No; the `!` operator is erased at compile time and crashes at runtime if profile is null or undefined.
  why: Non-null assertions only tell the compiler to assume non-nullability and emit no JavaScript guard.
  cite: ts-everyday
```
