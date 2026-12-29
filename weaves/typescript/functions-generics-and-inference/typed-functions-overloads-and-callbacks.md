---
id: e2c73d23-9efc-51ed-adfa-1ccc4b9c1569
slug: typed-functions-overloads-and-callbacks
title: Typed functions, overloads, and callbacks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/functions-generics-and-inference/typed-functions-overloads-and-callbacks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-functions
    publisher: Microsoft
    title: 'The TypeScript Handbook: More on Functions'
    url: https://www.typescriptlang.org/docs/handbook/2/functions.html
    accessed: "2026-12-10"
  - id: ts-everyday
    publisher: Microsoft
    title: 'The TypeScript Handbook: Everyday Types'
    url: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
    accessed: "2026-12-10"
---

# Typed functions, overloads, and callbacks

## In plain words

TypeScript describes function values with function type expressions such as `(value: number, index: number) => number`, supports optional (`?`), default, and rest (`...bonus: number[]`) parameters, and distinguishes a `void` return type from `undefined`. When a function's return type depends on which input shape a caller passes, function overloads declare specific call signatures above a single shared implementation. [src:ts-functions] [src:ts-everyday]

In callback typing, a function with fewer parameters is assignable to a callback type expecting more parameters, because JavaScript callers ignore unused arguments (for example, `[1, 2].map((n) => n * 2)` ignores `index` and `array`). Similarly, a callback type returning `void` means the caller ignores the return value, so functions returning a value such as `arr.push(x)` satisfy `() => void`. [src:ts-functions]

With function overloads, TypeScript checks overload candidates in its resolution order (which can prioritize specialized literal signatures) and hides the implementation signature from callers. Use a union parameter whenever it preserves the accepted calls and their return types; use overloads when distinct input combinations map to distinct output types or reject mixed argument pairs. [src:ts-functions]

## Picture

```quarry-visual
caption: TypeScript checks overload candidates in its resolution order, which can prioritize specialized literal signatures, and hides the implementation signature from callers. [src:ts-functions]
alt: Flowchart showing a call to formatVal(arg) tested against Overload 1 (number -> string), then Overload 2 (number array -> string array), and producing a compile error if no overload matches.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        C[Call formatVal] --> O1{Overload 1: number?}
        O1 -->|Match| R1[Return string]
        O1 -->|No| O2{Overload 2: num array?}
        O2 -->|Match| R2[Return string array]
        O2 -->|No| E((Compile error))
    title: Overload signature resolution
  alt: Top-down decision flowchart showing overload resolution checking signature 1, then signature 2, or failing to compile.
```

![Top-down decision flowchart showing overload resolution checking signature 1, then signature 2, or failing to compile.](./assets/diagrams/typed-functions-overloads-and-callbacks-picture-1.svg)

## Why it works

Explicit callback signatures, rest parameter types, and overloads specify exact parameter contracts and per-call return types (such as `string` versus `string[]`) directly in the function's type signature. [src:ts-functions]

## The rule

Annotate function parameters when their types cannot be inferred or when an explicit type is part of the API contract, use `() => void` for callbacks whose return value is ignored, omit `?` on callback parameters unless the caller may omit that argument, and use overloads only when a union signature cannot preserve the accepted calls and their return types. [src:ts-functions] [src:ts-everyday]

## How to do it

1. Define reusable callback shapes with a type alias such as `type NumberMapper = (value: number, index: number) => number`. [src:ts-functions]
2. Type rest parameters as arrays (`...bonus: number[]`) and keep optional parameters after required ones. [src:ts-functions]
3. When overloading a function, list the most specific overload signatures first and write one compatible implementation signature below them. [src:ts-functions]
4. Use `void` (not `undefined`) on callback types whose return values are discarded by the higher-order function. [src:ts-functions]

## Worked example

```quarry-example
- id: typescript/functions-generics-and-inference/typed-functions-overloads-and-callbacks/overloads-and-callbacks
  title: Combine function overloads, typed callbacks, and rest parameters
  code: |
    type NumberMapper = (value: number, index: number) => number;

    function formatValue(input: number): string;
    function formatValue(input: readonly number[]): string[];
    function formatValue(input: number | readonly number[]): string | string[] {
      if (typeof input === "number") {
        return `$${input.toFixed(2)}`;
      }
      return input.map((n) => `$${n.toFixed(2)}`);
    }

    function applyScores(scores: readonly number[], fn: NumberMapper, ...bonus: number[]): number[] {
      const extra = bonus.reduce((acc, n) => acc + n, 0);
      return scores.map((score, i) => fn(score, i) + extra);
    }

    const adjusted = applyScores([10, 20], (n) => n * 2, 1, 2);
    console.log(formatValue(7), formatValue(adjusted).join(", "));
  stdin: ""
  output: |
    $7.00 $23.00, $43.00
  text: '`applyScores` sums the rest arguments `1` and `2` into `extra = 3`, runs the one-parameter callback `(n) => n * 2` (leaving `index` unused, with `n` contextually typed as `number`), and produces `[23, 43]`. Calling `formatValue(7)` resolves to overload 1 (`string`) and `formatValue(adjusted)` resolves to overload 2 (`string[]`), allowing `.join(", ")` without narrowing. [src:ts-functions]'
```

## Trace

```quarry-trace
caption: Trace callback invocation, rest parameters, and overload dispatch
columns:
- Call
- Matched signature
- Static return type
- Runtime result
rows:
- cells:
  - applyScores([10, 20], (n) => n * 2, 1, 2)
  - applyScores(scores, fn, ...bonus)
  - number[]
  - '[23, 43]'
  text: Collects bonus = [1, 2] (extra = 3) and maps 10 -> 23 and 20 -> 43. [src:ts-functions]
- cells:
  - formatValue(7)
  - 'Overload 1: (input: number) => string'
  - string
  - '"$7.00"'
  text: Matches the numeric overload and formats 7 as "$7.00". [src:ts-functions]
- cells:
  - formatValue(adjusted)
  - 'Overload 2: (input: readonly number[]) => string[]'
  - string[]
  - '["$23.00", "$43.00"]'
  text: Matches the array overload so .join(", ") is immediately valid on the result. [src:ts-functions]
- cells:
  - console.log(...)
  - console.log
  - void
  - $7.00 $23.00, $43.00
  text: Prints the formatted scalar and joined array values. [src:ts-everyday]
```

## The trap

Because the overload implementation signature is hidden from callers, passing a union value `x: number | number[]` to `formatValue(x)` fails unless an overload accepts the union directly. Also avoid marking a callback parameter optional (`(n: number, i?: number) => void`) unless the caller may omit that argument: callbacks can already omit trailing parameters, while `?` requires the callback body to handle `i` being `undefined`. [src:ts-functions]

## Quick checks

```quarry-quick
- id: typescript/functions-generics-and-inference/typed-functions-overloads-and-callbacks/qc-void-vs-undefined
  q: 'Why does `const cb: () => void = () => items.push(1);` compile, whereas `const cb: () => undefined = () => items.push(1);` fails?'
  a: A void callback type ignores any returned value, while an undefined return type requires the function to return undefined specifically.
  why: TypeScript treats void on function types as 'return value is unused', so a function returning a number or boolean is assignable to () => void.
  cite: ts-functions
- id: typescript/functions-generics-and-inference/typed-functions-overloads-and-callbacks/qc-implementation-hidden
  q: Can external callers invoke a function using its overload implementation signature directly?
  a: No; callers can only match one of the declared overload signatures above the implementation.
  why: The implementation signature exists solely to type-check the function body across all overloads and is not part of the public call signature list.
  cite: ts-functions
- id: typescript/functions-generics-and-inference/typed-functions-overloads-and-callbacks/qc-union-over-overload
  q: When can you replace function overloads with a single union parameter signature?
  a: When a union parameter preserves the accepted calls and their return types.
  why: A union signature accepts union-typed arguments directly at call sites when it matches the same accepted argument combinations and return types as the overloads.
  cite: ts-functions
```
