---
id: "32e7371a-d46b-5910-b704-7bee4e9db601"
slug: conditional-types-infer-and-distributivity
title: Conditional types, infer, and distributivity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/mapped-conditional-and-utility-types/conditional-types-infer-and-distributivity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-conditional
    publisher: Microsoft
    title: 'The TypeScript Handbook: Conditional Types'
    url: https://www.typescriptlang.org/docs/handbook/2/conditional-types.html
    accessed: "2026-12-10"
  - id: ts-utility
    publisher: Microsoft
    title: 'TypeScript Documentation: Utility Types'
    url: https://www.typescriptlang.org/docs/handbook/utility-types.html
    accessed: "2026-12-10"
---

# Conditional types, infer, and distributivity

## In plain words

Conditional types (`T extends U ? X : Y`) act like type-level `if`/`else` expressions: if `T` is assignable to `U`, the type evaluates to `X`; otherwise it evaluates to `Y`. Combined with the `infer` keyword inside the type pattern on the right of `extends` (`T extends readonly (infer U)[] ? U : T`), conditional types unwrap inner types from arrays, promises, and functions. [src:ts-conditional]

When a conditional type checks a naked type parameter `T` (`T extends U ? X : Y`) and `T` is instantiated with a union `A | B`, TypeScript distributes the condition across each union member separately: `(A extends U ? X : Y) | (B extends U ? X : Y)`. This distributivity is how built-in utilities filter union members: `Exclude<T, U>` is `T extends U ? never : T` (removing members assignable to `U`), `Extract<T, U>` keeps matching members, `NonNullable<T>` removes `null` and `undefined`, and `ReturnType<T>` uses `T extends (...args: any) => infer R ? R : any` to extract a function's return type. [src:ts-conditional] [src:ts-utility]

When you want to test the entire union as one unit instead of distributing across its members, wrap both sides of `extends` in single-element tuples (`[T] extends [U] ? X : Y`). That disables distribution so `WholeBox<string | number>` becomes `readonly (string | number)[]` instead of `readonly string[] | readonly number[]`. [src:ts-conditional]

## Picture

```quarry-visual
caption: Naked type parameters distribute across union members, whereas tuple-wrapped parameters evaluate the union as one whole type. [src:ts-conditional]
alt: 'Flowchart starting at union T = string or number, deciding whether T is naked in T extends U: if naked, it evaluates each member and unions the results; if tuple-wrapped, it evaluates the whole union once.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        U[T = string or number] --> N{Naked T extends U?}
        N -->|Yes: distributes| D[Eval each member, union]
        N -->|Wrapped tuple| W[Eval whole union once]
    title: Distributive vs tuple-wrapped
  alt: Decision flowchart comparing distributive conditional evaluation of naked T against non-distributive tuple-wrapped evaluation.
```

![Decision flowchart comparing distributive conditional evaluation of naked T against non-distributive tuple-wrapped evaluation.](./assets/diagrams/conditional-types-infer-and-distributivity-picture-1.svg)

## Why it works

Conditional types and `infer` unwrap nested types, filter union members by distributivity, and express derived utilities like `ElementOf<T>` or `ReturnType<T>` in terms of existing types. [src:ts-conditional] [src:ts-utility]

## The rule

Declare `infer U` in the type pattern on the right of `extends` and use `U` in the true branch to extract inner types, use naked `T extends U` when you want union filtering via distribution, and wrap both sides as `[T] extends [U]` to disable distribution. [src:ts-conditional]

## How to do it

1. Match wrapper types with `infer` (for example `T extends readonly (infer U)[] ? U : T`) to unwrap elements while passing non-arrays through unchanged. [src:ts-conditional]
2. Filter union members using distributive conditionals such as `type OnlyStrings<T> = T extends string ? T : never`. [src:ts-conditional]
3. Disable distribution by wrapping both sides in 1-tuples (`[T] extends [unknown] ? readonly T[] : never`) when the union should stay intact. [src:ts-conditional]
4. Reuse built-in conditional utilities (`Exclude`, `Extract`, `NonNullable`, `ReturnType`, `Parameters`) whenever they already express your logic. [src:ts-utility]

## Worked example

```quarry-example
- id: typescript/mapped-conditional-and-utility-types/conditional-types-infer-and-distributivity/infer-and-distributive-conditional
  title: Unwrap element types with infer and contrast distributive vs tuple-wrapped conditionals
  code: |
    type ElementOf<T> = T extends readonly (infer U)[] ? U : T;
    type DistributiveBox<T> = T extends unknown ? readonly T[] : never;
    type WholeBox<T> = [T] extends [unknown] ? readonly T[] : never;
    type OnlyStrings<T> = T extends string ? T : never;

    const single: ElementOf<readonly number[]> = 42;
    const passthrough: ElementOf<string> = "ok";
    const tag: OnlyStrings<"a" | 1 | "b" | false> = "b";
    const split: DistributiveBox<string | number> = ["x", "y"];
    const mixed: WholeBox<string | number> = ["x", 1];
    console.log(single, passthrough, tag, split.join("-"), mixed.join("-"));
  stdin: ""
  output: "42 ok b x-y x-1\n"
  text: '`ElementOf` extracts `number` from `readonly number[]` via `infer U` and leaves `string` unchanged. `OnlyStrings` distributes across the 4-member union to leave `"a" | "b"`. `DistributiveBox<string | number>` distributes into `readonly string[] | readonly number[]` (homogeneous arrays), whereas tuple-wrapped `WholeBox<string | number>` yields `readonly (string | number)[]` (allowing mixed `["x", 1]`). [src:ts-conditional]'
```

## Trace

```quarry-trace
caption: Trace each conditional type evaluation step by step
columns:
- Type expression
- Distribution
- Evaluated result
- Sample value
rows:
- cells:
  - ElementOf<readonly number[]>
  - Single type
  - number (U = number)
  - "42"
  text: Matches readonly (infer U)[] and binds U to number. [src:ts-conditional]
- cells:
  - ElementOf<string>
  - Single type
  - string (false branch)
  - '"ok"'
  text: Does not extend an array, so the false branch returns T unchanged. [src:ts-conditional]
- cells:
  - OnlyStrings<"a" | 1 | "b" | false>
  - Distributes over 4 members
  - '"a" | "b"'
  - '"b"'
  text: Non-string members evaluate to never and disappear from the union. [src:ts-conditional]
- cells:
  - DistributiveBox<string | number>
  - Distributes (naked T)
  - readonly string[] | readonly number[]
  - '["x", "y"]'
  text: Each union member is boxed separately, disallowing mixed arrays. [src:ts-conditional]
- cells:
  - WholeBox<string | number>
  - Disabled via [T] extends [unknown]
  - readonly (string | number)[]
  - '["x", 1]'
  text: Tuple wrapping checks the union once, permitting mixed string and number elements. [src:ts-conditional]
```

## The trap

Passing `never` into a distributive conditional type like `type IsNever<T> = T extends never ? true : false;` returns `never`, not `true`, because `never` is the empty union with zero members to distribute over. To test for `never`, disable distribution with tuple wrapping: `type IsNever<T> = [T] extends [never] ? true : false`. [src:ts-conditional]

## Quick checks

```quarry-quick
- id: typescript/mapped-conditional-and-utility-types/conditional-types-infer-and-distributivity/qc-distributive-vs-wrapped
  q: 'Given `type DistributiveBox<T> = T extends unknown ? readonly T[] : never;` and `type WholeBox<T> = [T] extends [unknown] ? readonly T[] : never;`, how do `DistributiveBox<string | number>` and `WholeBox<string | number>` differ?'
  a: DistributiveBox<string | number> produces readonly string[] | readonly number[] (elements must all match one type), whereas WholeBox<string | number> produces readonly (string | number)[] (elements can be mixed).
  why: Naked T distributes over string | number independently, while [T] extends [unknown] disables distribution.
  cite: ts-conditional
- id: typescript/mapped-conditional-and-utility-types/conditional-types-infer-and-distributivity/qc-is-never-trap
  q: 'Why does `type IsNever<T> = T extends never ? true : false;` evaluate `IsNever<never>` to `never`, and how do you fix it?'
  a: 'never is an empty union, so a distributive conditional runs zero times and returns never; wrap both sides as [T] extends [never] ? true : false.'
  why: Wrapping T in a 1-tuple disables distribution so TypeScript checks [never] extends [never], yielding true.
  cite: ts-conditional
- id: typescript/mapped-conditional-and-utility-types/conditional-types-infer-and-distributivity/qc-exclude-and-returntype
  q: How do TypeScript's built-in `Exclude<T, U>` and `ReturnType<T>` use conditional types?
  a: 'Exclude<T, U> is T extends U ? never : T (distributing over T), and ReturnType<T> uses T extends (...args: any) => infer R ? R : any.'
  why: Both built-in utilities are concise conditional type aliases in TypeScript's standard library.
  cite: ts-utility
```
