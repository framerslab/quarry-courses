---
id: "3f602e49-8812-5ee1-ac1d-e2a2f7203142"
slug: type-narrowing-and-discriminated-unions
title: Type narrowing and discriminated unions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/type-system-foundations-and-narrowing/type-narrowing-and-discriminated-unions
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
  - id: mdn-typeof
    publisher: Mozilla
    title: 'MDN Web Docs: typeof operator'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof
    accessed: "2026-12-10"
---

# Type narrowing and discriminated unions

## In plain words

Type narrowing is TypeScript's control-flow analysis refining a broad union type into a more specific type after runtime checks. Built-in type guards include `typeof` for primitives, `instanceof` for class instances, the `in` operator for object properties, and equality checks such as `===` or `!== null`. [src:ts-narrowing] [src:mdn-typeof]

A discriminated union pairs each object variant in a union with a shared literal-typed discriminant property such as `kind`. Branching on `shape.kind` inside an `if` or `switch` statement lets TypeScript narrow the entire object to the matching variant so variant-specific properties become directly accessible without casts. [src:ts-narrowing]

Adding a `default` branch that passes the remaining variable to a helper expecting `never` creates an exhaustive check. As long as every variant is handled, the variable narrows to `never` in `default`; if a future edit adds a new union member and forgets a `case`, the compiler immediately reports a type error. [src:ts-narrowing]

## Picture

```quarry-visual
caption: Switching on a shared literal discriminant narrows each branch to one variant and leaves never in the default branch. [src:ts-narrowing]
alt: 'Flowchart of a discriminated union switch: Shape union enters switch on s.kind; circle branch accesses radius, rect branch accesses width and height, and default passes the remaining never type to assertNever.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        S[Shape union] --> K{switch s.kind}
        K -->|circle| C[Circle: use radius]
        K -->|rect| R[Rect: use w and h]
        K -->|default| N((assertNever))
    title: Discriminated union narrowing
  alt: Top-down flowchart showing switch on s.kind narrowing to Circle, Rect, or an exhaustive assertNever default branch.
```

![Top-down flowchart showing switch on s.kind narrowing to Circle, Rect, or an exhaustive assertNever default branch.](./assets/diagrams/type-narrowing-and-discriminated-unions-picture-1.svg)

## Why it works

Discriminated unions narrow each branch of a `switch` statement to one variant without type assertions, and an exhaustive `never` check in `default` causes the compiler to report an error in that `switch` when a new variant is added without a matching `case`. [src:ts-narrowing]

## The rule

Give every variant in an object union a common literal tag (`kind` or `status`), narrow with `switch`, `typeof`, `in`, or `instanceof`, and guard the `default` branch with an `assertNever(value: never)` helper. [src:ts-narrowing]

## How to do it

1. Add a shared literal property such as `kind` to every member of an object union. [src:ts-narrowing]
2. Use `typeof x === "string"` for primitives, `"prop" in obj` for distinguishing object shapes, and `err instanceof Error` for class instances. [src:ts-narrowing] [src:mdn-typeof]
3. Switch on `value.kind` so each `case` narrows `value` to the matching variant and permits access to its variant-specific properties. [src:ts-narrowing]
4. Place `return assertNever(value)` in the `default` branch so adding a new variant triggers a compile-time error until handled. [src:ts-narrowing]

## Worked example

```quarry-example
- id: typescript/type-system-foundations-and-narrowing/type-narrowing-and-discriminated-unions/exhaustive-shape-area
  title: Narrow a discriminated union with exhaustive never checking
  code: |
    type Shape =
      | { kind: "circle"; radius: number }
      | { kind: "rect"; width: number; height: number };

    function assertNever(value: never): never {
      throw new Error(`Unhandled case: ${String(value)}`);
    }

    function area(shape: Shape): number {
      switch (shape.kind) {
        case "circle":
          return Math.round(Math.PI * shape.radius * shape.radius);
        case "rect":
          return shape.width * shape.height;
        default:
          return assertNever(shape);
      }
    }

    console.log(area({ kind: "circle", radius: 10 }), area({ kind: "rect", width: 4, height: 6 }));
  stdin: ""
  output: "314 24\n"
  text: 'Inside `case "circle"`, `shape` narrows to `{ kind: "circle"; radius: number }` and computes `Math.round(Math.PI * 100) = 314`. Inside `case "rect"`, `shape` narrows to the rectangle branch and returns `4 * 6 = 24`. In `default`, `shape` is `never`, proving exhaustiveness. [src:ts-narrowing]'
```

## Trace

```quarry-trace
caption: Trace control-flow narrowing across both variants and default
columns:
- Branch
- Narrowed type of shape
- Computation
- Result
rows:
- cells:
  - case "circle"
  - '{ kind: "circle"; radius: number }'
  - Math.round(Math.PI * 10 * 10)
  - "314"
  text: Matching kind === "circle" unlocks shape.radius without a cast. [src:ts-narrowing]
- cells:
  - case "rect"
  - '{ kind: "rect"; width: number; height: number }'
  - "4 * 6"
  - "24"
  text: Matching kind === "rect" unlocks shape.width and shape.height. [src:ts-narrowing]
- cells:
  - default
  - never
  - assertNever(shape)
  - compile-time check
  text: 'All union members are already handled, so shape narrows to never and satisfies assertNever(value: never). [src:ts-narrowing]'
```

## The trap

In JavaScript, `typeof null` returns `"object"`, so checking `if (typeof x === "object")` leaves `null` inside the narrowed type; always combine it with `x !== null`. Similarly, truthiness checks (`if (val)`) drop valid falsy values such as `0` and `""`. [src:ts-narrowing] [src:mdn-typeof]

## Quick checks

```quarry-quick
- id: typescript/type-system-foundations-and-narrowing/type-narrowing-and-discriminated-unions/qc-typeof-null
  q: If `x` has type `string[] | null`, what is its narrowed type inside `if (typeof x === "object")`?
  a: string[] | null
  why: Because typeof null evaluates to "object" in JavaScript, TypeScript cannot exclude null from typeof x === "object" alone; you must also check x !== null.
  cite: ts-narrowing
- id: typescript/type-system-foundations-and-narrowing/type-narrowing-and-discriminated-unions/qc-exhaustive-never
  q: 'If `area(shape: Shape)` switches on `shape.kind` and calls `assertNever(shape)` (expecting `never`) in its `default` branch, what happens at compile time when `{ kind: "square"; size: number }` is added to `Shape` without a `case "square"` branch?'
  a: TypeScript reports a compile error at assertNever(shape) because the unhandled square variant is not assignable to never.
  why: 'In the default branch, shape narrows to the unhandled variant instead of never, failing the parameter check of assertNever(value: never).'
  cite: ts-narrowing
- id: typescript/type-system-foundations-and-narrowing/type-narrowing-and-discriminated-unions/qc-typeof-runtime
  q: What string does JavaScript's `typeof null` return at runtime?
  a: '"object"'
  why: By long-standing JavaScript specification rules, typeof null returns "object", which is why TypeScript preserves null when narrowing with typeof === "object".
  cite: mdn-typeof
```
