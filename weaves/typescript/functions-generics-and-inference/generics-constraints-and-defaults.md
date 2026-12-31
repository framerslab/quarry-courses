---
id: "3ac219b8-02e7-547b-a571-c9cbdbe38986"
slug: generics-constraints-and-defaults
title: Generics, constraints, and defaults
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/functions-generics-and-inference/generics-constraints-and-defaults
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-generics
    publisher: Microsoft
    title: 'The TypeScript Handbook: Generics'
    url: https://www.typescriptlang.org/docs/handbook/2/generics.html
    accessed: "2026-12-10"
  - id: ts-functions
    publisher: Microsoft
    title: 'The TypeScript Handbook: More on Functions'
    url: https://www.typescriptlang.org/docs/handbook/2/functions.html
    accessed: "2026-12-10"
  - id: ts-objects
    publisher: Microsoft
    title: 'TypeScript Documentation: Object Types'
    url: https://www.typescriptlang.org/docs/handbook/2/objects.html
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: tt-generic-types
    publisher: Total TypeScript
    title: 'Total TypeScript Essentials, chapter 15: Designing Your Types'
    url: https://www.totaltypescript.com/books/total-typescript-essentials/designing-your-types-in-typescript
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: tt-utility-functions
    publisher: Total TypeScript
    title: 'Total TypeScript Essentials, chapter 16: Utility Folder Development'
    url: https://www.totaltypescript.com/books/total-typescript-essentials/utility-folder-development-in-typescript#generic-functions
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Generic Functions
---

# Generics, constraints, and defaults

## In plain words

Generics parameterize functions, interfaces, and type aliases with type variables (`<T>`, `<A, B>`) so one implementation preserves the exact relationship between inputs and outputs across many types. [src:ts-generics] [src:ts-functions] [src:ts-objects] Unlike `any` or `unknown`, a generic type parameter remembers the caller's concrete type and carries it through to the return value. [src:ts-generics] [src:ts-objects]

Because an unconstrained `T` could be any type, TypeScript refuses property access like `a.length` inside a generic function unless you constrain `T` with `extends` (`<T extends HasLength>`) or first narrow the value with a check such as `typeof a === "string"`. Constraints state the minimum structure the function needs while still returning the caller's full subtype `T`. [src:ts-generics] [src:ts-functions]

Generic types can take multiple type parameters (`pair<A, B>`) and supply default type arguments (`interface Envelope<T = string, M = { source: string }>`). [src:ts-functions] [src:tt-generic-types] When callers omit an explicit type argument on `Envelope`, TypeScript fills in the default automatically while still allowing overrides such as `Envelope<number>`. [src:ts-generics] [src:tt-utility-functions]

## Picture

```quarry-visual
caption: TypeScript checks that the inferred or explicitly supplied type argument satisfies the extends constraint; a return type of T uses that type argument, which can be broader than the argument expression's type. [src:ts-generics] [src:ts-functions] [src:tt-utility-functions]
alt: 'Flowchart showing an inferred or explicitly supplied type argument T tested against T extends HasLen: if satisfied, the call resolves with that type argument and a return type of T uses that type argument (which can be broader than the argument expression''s type); if not, TypeScript reports a compile error.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Inferred or explicit type arg T] --> C{T extends HasLen?}
        C -->|Yes| B[Resolve call with T]
        B --> R[Return type uses T]
        C -->|No| E((Compile error))
    title: Generic constraint flow
  alt: Horizontal flowchart showing an inferred or explicitly supplied type argument T checked against HasLen, using T in the return type or reporting a compile error.
```

![Horizontal flowchart showing an inferred or explicitly supplied type argument T checked against HasLen, using T in the return type or reporting a compile error.](./assets/diagrams/generics-constraints-and-defaults-picture-1.svg)

## Why it works

Constrained generics check that callers supply the required properties while preserving the caller's argument type in the return type of one shared declaration. [src:ts-generics]

## The rule

Introduce a type parameter when callers need a type relationship across parts of a signature or an explicit type choice (such as `empty<T>(): T[]`), constrain it with `extends` to the smallest shape needed, and provide default type arguments on generic containers with a common default. [src:ts-functions] [src:ts-generics] [src:tt-utility-functions]

## How to do it

1. Let TypeScript infer generic type arguments from function arguments instead of writing redundant `<string>` calls. [src:ts-generics]
2. Add `extends SomeShape` when the generic body reads the same property or calls the same method on every value of type `T`. [src:ts-generics]
3. Use multiple type parameters (`<A, B>`) when two inputs are independent types that should stay distinct in the return value. [src:ts-functions] [src:ts-generics]
4. Attach `= DefaultType` to optional type parameters on generic interfaces and type aliases to keep common call sites concise. [src:ts-generics] [src:tt-generic-types]

## Worked example

```quarry-example
- id: typescript/functions-generics-and-inference/generics-constraints-and-defaults/constrained-generic-and-defaults
  title: Combine extends constraints, multiple type parameters, and type defaults
  code: |
    interface HasLength {
      readonly length: number;
    }

    interface Envelope<T = string, M = { source: string }> {
      readonly data: T;
      readonly meta: M;
    }

    function longer<T extends HasLength>(a: T, b: T): T {
      return a.length >= b.length ? a : b;
    }

    function pair<A, B>(first: A, second: B): readonly [A, B] {
      return [first, second];
    }

    const bestWord = longer("oak", "cedar");
    const msg: Envelope = { data: bestWord, meta: { source: "cli" } };
    const tagged = pair(msg.data, msg.data.length);
    console.log(`${tagged[0]} (${tagged[1]}) via ${msg.meta.source}`);
  stdin: ""
  output: |
    cedar (5) via cli
  text: '`longer` constrains `T` to `HasLength` so `a.length` and `b.length` type-check; calling `longer("oak", "cedar")` infers `T` as `"oak" | "cedar"` and returns `"cedar"` at runtime. [src:ts-functions] `Envelope` applies its default type arguments (`T = string`, `M = { source: string }`), giving `msg.data` the type `string`, and `pair` infers `A = string` and `B = number` to build `readonly [string, number]`. [src:ts-generics] [src:ts-functions] [src:ts-objects]'
```

## Trace

```quarry-trace
caption: 'Trace generic inference for longer<T extends HasLength>(a: T, b: T): T, default type arguments on Envelope, and pair<A, B>'
columns:
- Expression
- Inferred / resolved type args
- Result type
- Runtime value
rows:
- cells:
  - longer("oak", "cedar")
  - T = "oak" | "cedar" (satisfies HasLength)
  - '"oak" | "cedar"'
  - '"cedar"'
  text: 'With longer<T extends HasLength>(a: T, b: T): T, TypeScript infers T as "oak" | "cedar", and checks that both literals have a numeric length. At runtime JavaScript compares 3 >= 5 (false) and returns "cedar". [src:ts-functions]'
- cells:
  - 'const msg: Envelope = ...'
  - 'T = string, M = { source: string }'
  - 'Envelope<string, { source: string }>'
  - '{ data: "cedar", meta: { source: "cli" } }'
  text: Applies both default type arguments when no angle brackets are provided, typing msg.data as string. [src:ts-generics]
- cells:
  - pair(msg.data, msg.data.length)
  - A = string, B = number
  - readonly [string, number]
  - '["cedar", 5]'
  text: Preserves the two independent element types in a readonly tuple. [src:ts-objects]
- cells:
  - console.log(...)
  - '-'
  - void
  - 'undefined (console output: cedar (5) via cli)'
  text: Returns undefined as its runtime value and writes cedar (5) via cli to console output.
```

## The trap

Writing a generic function like `function minLen<T extends HasLength>(obj: T): T { return { length: 0 }; }` fails to compile: even though `{ length: 0 }` matches `HasLength`, it does not satisfy every type a caller may choose for `T` (such as `string` or `{ length: number; id: string }`). Also avoid pointless single-use type parameters like `function log<T>(x: T): void` when `unknown` works directly. [src:ts-functions]

## Quick checks

```quarry-quick
- id: typescript/functions-generics-and-inference/generics-constraints-and-defaults/qc-generic-vs-unknown
  q: 'How does the return type of `function first<T>(items: readonly T[]): T | undefined` differ from `function first(items: readonly unknown[]): unknown`?'
  a: The generic version preserves the caller's element type T in the return type instead of erasing it to unknown.
  why: Passing number[] to first<T> returns number | undefined, whereas unknown requires narrowing before member access.
  cite: ts-generics
- id: typescript/functions-generics-and-inference/generics-constraints-and-defaults/qc-return-constraint-trap
  q: 'Inside `function pad<T extends { length: number }>(x: T): T`, why does `return { length: 10 };` produce a compile error?'
  a: 'The return type must be the caller''s specific subtype T, not an arbitrary object matching the constraint { length: number }.'
  why: 'A caller might pass a string or an object with extra required properties; returning a plain { length: 10 } object would violate T.'
  cite: ts-functions
- id: typescript/functions-generics-and-inference/generics-constraints-and-defaults/qc-default-type-args
  q: 'Given `interface Box<T = number> { value: T }`, what type does `const b: Box = { value: 42 };` have?'
  a: Box<number>
  why: When a generic type declares a default type parameter and the caller omits type arguments, TypeScript substitutes the default type.
  cite: ts-generics
```
