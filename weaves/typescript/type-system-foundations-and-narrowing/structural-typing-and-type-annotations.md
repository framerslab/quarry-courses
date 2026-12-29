---
id: "75529b92-25f7-5a4f-b26a-34758690005b"
slug: structural-typing-and-type-annotations
title: Structural typing and type annotations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/type-system-foundations-and-narrowing/structural-typing-and-type-annotations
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
  - id: ts-compat
    publisher: Microsoft
    title: 'TypeScript Documentation: Type Compatibility'
    url: https://www.typescriptlang.org/docs/handbook/type-compatibility.html
    accessed: "2026-12-10"
---

# Structural typing and type annotations

## In plain words

TypeScript checks type compatibility structurally: an object type is assignable to another whenever it provides all required properties with compatible types, compatible types for any present optional properties, and (for weak target types that have at least one property, all optional, and no index, call, or construct signatures) at least one property in common when the source is nonempty, regardless of their declared names. Primitive annotations (`string`, `number`, `boolean`) type scalar values, object shapes can be named with either `interface` or `type`, and `readonly` disallows property reassignment through that typed view. [src:ts-compat] [src:ts-everyday] [src:ts-objects]

TypeScript infers most local variable types from their initializers, so explicit annotations specify types on function parameters, return contracts, and public object shapes. Both `interface` and `type` describe object structures; `interface` supports declaration merging and `extends` hierarchies, whereas `type` can name any type including unions, tuples, and primitives. [src:ts-everyday] [src:ts-objects]

When you pass a fresh object literal directly to a typed variable or parameter, TypeScript applies excess property checking and rejects keys not listed on the target type, and weak-type detection can also apply when the target is a weak type (at least one property, all optional, and no index, call, or construct signatures). Passing an existing variable whose type carries extra properties succeeds under structural typing as long as every required property is present with a compatible type, any present optional properties have compatible types, and (when the target is a weak type) a nonempty source shares at least one property with the target. [src:ts-objects] [src:ts-compat]

## Picture

```quarry-visual
caption: Both paths check required properties, compatible types for required and present optional properties, required call and construct signatures, applicable index signatures, and weak-type detection where applicable (for a weak target with at least one property, all optional, and no index, call, or construct signatures, skipping {}, index-signature-only sources, and the global Object type); fresh object literals also undergo excess property checking when the target type is eligible (for example, {} accepts extra keys without an excess property check). [src:ts-objects] [src:ts-compat]
alt: Flowchart deciding assignability of an object value. Both paths check required properties, compatible types for required and present optional properties, required call and construct signatures, applicable index signatures, and weak-type overlap where applicable (skipping {}, index-signature-only sources, and the global Object type), reporting a compile error on any failure. For a fresh literal assigned to an eligible target type, TypeScript also checks for disallowed extra keys and reports a compile error on any disallowed extra key.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        V[Object value] --> L{Fresh literal?}
        L -->|Yes| E[Check required props present with compatible types, present optional prop types, required call/construct signatures, applicable index signatures, weak-type overlap if applicable, and extra keys if target is eligible]
        L -->|No| S[Check required props present with compatible types, present optional prop types, required call/construct signatures, applicable index signatures, and weak-type overlap if applicable]
        E -->|Any structural check fails or disallowed extra key| R((Compile error))
        E -->|All applicable structural checks pass and no disallowed extra keys| P((Assignable))
        S -->|Any structural check fails| R
        S -->|All applicable structural checks pass| P
    title: Structural vs excess checks
  alt: Decision flowchart showing fresh object literals checked for required properties, compatible types on required and present optional properties, required call and construct signatures, applicable index signatures, weak-type overlap where applicable (skipping empty object, index-signature-only sources, and global Object), and disallowed extra keys when the target type is eligible, while existing variables undergo the same structural checks without the fresh-literal excess-key check, reporting a compile error on mismatches.
```

![Decision flowchart showing fresh object literals checked for required properties, compatible types on required and present optional properties, required call and construct signatures, applicable index signatures, weak-type overlap where applicable (skipping empty object, index-signature-only sources, and global Object), and disallowed extra keys when the target type is eligible, while existing variables undergo the same structural checks without the fresh-literal excess-key check, reporting a compile error on mismatches.](./assets/diagrams/structural-typing-and-type-annotations-picture-1.svg)

## Why it works

Structural typing checks JavaScript objects by their properties rather than by nominal class inheritance, while excess property checks report undeclared keys on fresh object literals at compile time. [src:ts-compat] [src:ts-objects]

## The rule

Let TypeScript infer obvious local variables, annotate function boundaries and shared object shapes, mark non-mutated fields `readonly`, and remember that excess property checks apply specifically to fresh object literals. [src:ts-everyday] [src:ts-objects]

## How to do it

1. Declare shared object contracts with `interface` or `type` and mark properties that callers must not overwrite as `readonly`. [src:ts-objects]
2. Annotate function parameters explicitly so TypeScript checks every caller structurally against the expected shape. [src:ts-everyday]
3. Mark optional object fields with `?` (for example `label?: string`) when callers may omit them. [src:ts-objects]
4. Pass fresh object literals directly to typed targets so the compiler reports undeclared keys at compile time. [src:ts-objects]

## Worked example

```quarry-example
- id: typescript/type-system-foundations-and-narrowing/structural-typing-and-type-annotations/structural-shape-and-readonly
  title: Pass a wider structural object to a readonly interface parameter
  code: |
    interface Point2D {
      readonly x: number;
      readonly y: number;
    }

    type LabeledPoint = {
      x: number;
      y: number;
      label: string;
    };

    function distanceFromOrigin(p: Point2D): number {
      return Math.hypot(p.x, p.y);
    }

    const beacon: LabeledPoint = { x: 3, y: 4, label: "north" };
    console.log(distanceFromOrigin(beacon), beacon.label);
  stdin: ""
  output: "5 north\n"
  text: '`beacon` has type `LabeledPoint`, which contains the required `x` and `y` numbers plus an extra `label` field. Because `beacon` is an existing variable rather than a fresh literal, `distanceFromOrigin(beacon)` satisfies `Point2D` structurally and returns `5`, while `readonly` blocks `distanceFromOrigin` from mutating `p.x` or `p.y`. [src:ts-compat] [src:ts-objects]'
```

## Trace

```quarry-trace
caption: Trace structural compatibility and runtime output step by step
columns:
- Statement
- Static type
- Check
- Output
rows:
- cells:
  - 'interface Point2D { readonly x: number; readonly y: number; }'
  - Point2D
  - Declares required numeric x, y
  - '-'
  text: Defines the structural contract expected by distanceFromOrigin. [src:ts-objects]
- cells:
  - 'const beacon: LabeledPoint = { x: 3, y: 4, label: "north" };'
  - LabeledPoint
  - Fresh literal matches LabeledPoint
  - '-'
  text: All three keys match LabeledPoint with no excess properties. [src:ts-objects]
- cells:
  - distanceFromOrigin(beacon)
  - number
  - LabeledPoint has x, y -> assignable
  - '-'
  text: Structural check verifies required x and y properties and ignores extra label on the variable. [src:ts-compat]
- cells:
  - console.log(distanceFromOrigin(beacon), beacon.label);
  - void
  - Math.hypot(3, 4) = 5
  - "5 north"
  text: Prints the computed distance 5 and the label north. [src:ts-everyday]
```

## The trap

Passing a fresh literal `distanceFromOrigin({ x: 3, y: 4, label: "north" })` triggers an excess property error even though passing `beacon` succeeds. Also, `readonly` is a compile-time shallow constraint: it stops `p.x = 0` but does not freeze nested objects at runtime or block mutation through a separate mutable alias. [src:ts-objects]

## Quick checks

```quarry-quick
- id: typescript/type-system-foundations-and-narrowing/structural-typing-and-type-annotations/qc-excess-property
  q: 'Why does `distanceFromOrigin(beacon)` compile when `beacon` has an extra `label` property, whereas `distanceFromOrigin({ x: 3, y: 4, label: "north" })` fails?'
  a: Fresh object literals undergo excess property checking for undeclared keys, while existing variables use structural assignability (checking required properties, compatible types for any present optional properties, and weak-type overlap when applicable) and allow extra keys like label.
  why: 'TypeScript flags undeclared keys on fresh object literals, whereas passing a typed variable uses structural assignability: it checks required properties, compatible types on present optional properties, and weak-type overlap, without rejecting extra keys.'
  cite: ts-objects
- id: typescript/type-system-foundations-and-narrowing/structural-typing-and-type-annotations/qc-interface-vs-type
  q: Name one capability unique to `interface` and one capability unique to `type` aliases.
  a: Interfaces support declaration merging; type aliases can directly name primitive types and unions.
  why: Reopening an interface with the same name merges its members, while a type alias cannot be reopened but can alias any type expression.
  cite: ts-everyday
- id: typescript/type-system-foundations-and-narrowing/structural-typing-and-type-annotations/qc-readonly-runtime
  q: Does marking a property `readonly` in a TypeScript interface block runtime mutation with `Object.freeze` semantics?
  a: No; readonly is erased at compile time and only blocks assignment through that typed reference.
  why: TypeScript enforces readonly purely during type checking; the emitted JavaScript object remains mutable if aliased as a non-readonly type.
  cite: ts-objects
```
