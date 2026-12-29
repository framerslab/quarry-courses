---
id: "9187d5b7-6267-5cf8-8a81-0e7fd6a27639"
slug: unions-intersections-and-literal-types
title: Unions, intersections, and literal types
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/type-system-foundations-and-narrowing/unions-intersections-and-literal-types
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
  - id: ts-objects
    publisher: Microsoft
    title: 'The TypeScript Handbook: Object Types'
    url: https://www.typescriptlang.org/docs/handbook/2/objects.html
    accessed: "2026-12-10"
  - id: ts-enums
    publisher: Microsoft
    title: 'TypeScript Documentation: Enums'
    url: https://www.typescriptlang.org/docs/handbook/enums.html
    accessed: "2026-12-10"
---

# Unions, intersections, and literal types

## In plain words

Union types (`A | B`) represent a value that can be one of several types, while intersection types (`A & B`) combine multiple types into a single type that has every required member of each part. Literal types (`"open"`, `200`, `true`) pin a type down to one exact value, and tuples (`readonly [string, number]`) fix both array length and the type at each index. [src:ts-everyday] [src:ts-objects]

On a union `A | B`, TypeScript allows only operations valid on every member of the union until you narrow the value. For example, on `string | number`, calling `toString()` compiles because both `string` and `number` implement `toString()`, whereas calling `toUpperCase()` fails before narrowing because only `string` implements `toUpperCase()`. On an intersection `A & B`, a value must satisfy both `A` and `B` at once, combining multiple object shapes into one contract. [src:ts-everyday] [src:ts-objects]

String literal unions such as `type Role = "viewer" | "editor" | "admin"` erase completely at compile time and integrate directly with JavaScript strings. By contrast, TypeScript `enum` declarations emit runtime JavaScript objects (with reverse mappings for numeric enums), so modern TypeScript codebases frequently use string literal unions or `as const` objects unless runtime enum features are specifically needed. [src:ts-enums] [src:ts-everyday]

## Picture

```quarry-visual
caption: Unions expose only members shared by every branch, intersections require members of all parts, and literal unions emit zero runtime code. [src:ts-everyday] [src:ts-objects] [src:ts-enums]
alt: Three-row horizontal comparison diagram showing Union A or B leading to Common members only, Intersection A and B leading to All members of both, and Literal union leading to Zero runtime code.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        U[Union A or B] --> UC[Common members only]
        I[Intersection A and B] --> IC[All members of both]
        L[Literal union] --> LE[Zero runtime code]
    title: Union vs intersection types
  alt: Diagram contrasting union common-member access, intersection combined members, and zero-cost literal unions.
```

![Diagram contrasting union common-member access, intersection combined members, and zero-cost literal unions.](./assets/diagrams/unions-intersections-and-literal-types-picture-1.svg)

## Why it works

Literal unions, tuples, and intersections express allowed literal values, fixed positional types, and combined object shapes in the type system so the compiler rejects values outside those declarations without emitting runtime type objects. [src:ts-everyday] [src:ts-objects]

## The rule

Use unions (`|`) for mutually exclusive variants, intersections (`&`) to combine compatible object shapes, `readonly` tuples for fixed positional pairs, and string literal unions instead of `enum` when you do not need emitted runtime objects. [src:ts-everyday] [src:ts-objects] [src:ts-enums]

## How to do it

1. List every allowed string or number value in a literal union (for example `type Role = "viewer" | "editor" | "admin"`). [src:ts-everyday]
2. Compose orthogonal object traits with `&` (for example `Identifiable & Named`) while checking that shared keys have compatible types. [src:ts-objects]
3. Declare fixed-position arrays as `readonly [T0, T1]` tuples so the compiler rejects `.push()` or index reassignment. [src:ts-objects]
4. Use a string literal union instead of `enum` for tag sets when you want type-only declarations that emit no runtime JavaScript object. [src:ts-enums]

## Worked example

```quarry-example
- id: typescript/type-system-foundations-and-narrowing/unions-intersections-and-literal-types/literals-tuples-and-intersections
  title: Combine a literal union, an object intersection, and a readonly tuple
  code: |
    type Role = "viewer" | "editor" | "admin";
    type Identifiable = { readonly id: string };
    type Named = { name: string; role: Role };
    type Account = Identifiable & Named;
    type ScorePair = readonly [string, number];

    const user: Account = { id: "u-1", name: "Ada", role: "editor" };
    const entry: ScorePair = [user.name, 95];
    console.log(`${user.id}:${user.role}`, `${entry[0]}=${entry[1]}`);
  stdin: ""
  output: |
    u-1:editor Ada=95
  text: '`Account` intersects `Identifiable` and `Named`, so `user` must provide `id`, `name`, and a valid `Role` literal. `ScorePair` locks index `0` to `string` and index `1` to `number`, producing `u-1:editor Ada=95`. [src:ts-everyday] [src:ts-objects]'
```

## Trace

```quarry-trace
caption: Trace intersection composition and tuple indexing
columns:
- Binding
- Resolved type
- Constraint checked
- Value
rows:
- cells:
  - Role
  - '"viewer" | "editor" | "admin"'
  - Only three exact strings allowed
  - type only
  text: Restricts role strings to the three named literals with no runtime object emitted. [src:ts-everyday]
- cells:
  - user
  - Identifiable & Named
  - Must include id, name, and valid role
  - '{ id: "u-1", name: "Ada", role: "editor" }'
  text: Satisfies every property from both intersected object types. [src:ts-objects]
- cells:
  - entry
  - readonly [string, number]
  - Exact length 2; compiler rejects push or reassignment
  - '["Ada", 95]'
  text: Types entry[0] as string and entry[1] as number while the compiler rejects push or index reassignment at compile time. [src:ts-objects]
- cells:
  - console.log(...)
  - void
  - Interpolates typed fields
  - u-1:editor Ada=95
  text: Prints the composed account summary and score pair. [src:ts-everyday]
```

## The trap

Intersecting incompatible types such as `string & number` (or two object types whose shared property has conflicting primitive types) produces `never` for the conflicting slot, making it impossible to construct a valid value. Also remember that TypeScript allows `.push()` on a mutable tuple `[string, number]` at compile time; marking the tuple `readonly` makes the compiler reject `.push()` and index reassignment, though `readonly` is erased at runtime. [src:ts-objects]

## Quick checks

```quarry-quick
- id: typescript/type-system-foundations-and-narrowing/unions-intersections-and-literal-types/qc-union-common-members
  q: 'Given `value: string | number`, why does `value.toString()` compile while `value.toUpperCase()` fails without narrowing?'
  a: Both string and number implement toString(), whereas only string implements toUpperCase().
  why: TypeScript allows unnarrowed member access on a union only when that member exists on every constituent type.
  cite: ts-everyday
- id: typescript/type-system-foundations-and-narrowing/unions-intersections-and-literal-types/qc-impossible-intersection
  q: What type does `type Impossible = string & number;` reduce to?
  a: never
  why: No value can simultaneously be both a string and a number, so the intersection collapses to the empty type never.
  cite: ts-objects
- id: typescript/type-system-foundations-and-narrowing/unions-intersections-and-literal-types/qc-enum-vs-literal-union
  q: How does the JavaScript output of a string literal union differ from a TypeScript `enum`?
  a: A string literal union is completely erased at compile time, whereas an enum emits a runtime JavaScript object.
  why: Type aliases and literal unions exist only during type checking, while enums generate runtime code and reverse mappings for numeric members.
  cite: ts-enums
```
