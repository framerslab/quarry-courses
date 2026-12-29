---
id: "875bf46c-00c4-5881-b24e-050ae7c1cf32"
slug: template-literal-types-and-recursive-shapes
title: Template literal types and recursive shapes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/mapped-conditional-and-utility-types/template-literal-types-and-recursive-shapes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-template-literal
    publisher: Microsoft
    title: 'The TypeScript Handbook: Template Literal Types'
    url: https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html
    accessed: "2026-12-10"
  - id: ts-objects
    publisher: Microsoft
    title: 'The TypeScript Handbook: Object Types'
    url: https://www.typescriptlang.org/docs/handbook/2/objects.html
    accessed: "2026-12-10"
  - id: ts-conditional
    publisher: Microsoft
    title: 'The TypeScript Handbook: Conditional Types'
    url: https://www.typescriptlang.org/docs/handbook/2/conditional-types.html
    accessed: "2026-12-10"
---

# Template literal types and recursive shapes

## In plain words

Template literal types use JavaScript's backtick syntax at the type level (`` `on${Capitalize<EventVerb>}` ``) to construct string literal patterns from other string, number, or boolean literal types. Whenever an interpolated slot holds a union, TypeScript expands every combination automatically and offers four intrinsic string helpers: `Uppercase`, `Lowercase`, `Capitalize`, and `Uncapitalize`. [src:ts-template-literal]

Recursive types reference themselves inside an array, tuple, object, or conditional branch to model arbitrarily nested structures such as JSON payloads, AST nodes, or file trees. For example, `JsonValue` combines primitive leaves (`string | number | boolean | null`) with recursive containers (`JsonValue[]` and `{ [key: string]: JsonValue }`). [src:ts-objects] [src:ts-conditional]

Combining template literal types with `infer` or key remapping enforces structured string formats (like event handler names, environment variable keys, or route prefixes), while recursive types pair with recursive narrowing functions that branch on primitives, arrays, and plain objects. [src:ts-template-literal] [src:ts-conditional]

## Picture

```quarry-visual
caption: Interpolating a union into a template literal type expands every combination and applies intrinsic helpers such as Capitalize. [src:ts-template-literal]
alt: Flowchart showing union click or focus entering Template on plus Cap, expanding into two literal types onClick and onFocus.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[click or focus] --> T[Template: on + Cap]
        T --> R1[onClick]
        T --> R2[onFocus]
    title: Template literal expansion
  alt: Horizontal diagram showing a string union expanding through a Capitalize template literal type into onClick and onFocus.
```

![Horizontal diagram showing a string union expanding through a Capitalize template literal type into onClick and onFocus.](./assets/diagrams/template-literal-types-and-recursive-shapes-picture-1.svg)

## Why it works

Template literal types check structured string identifiers (event handlers, CSS tokens, environment keys) at compile time, and recursive types describe tree-shaped data such as JSON. [src:ts-template-literal] [src:ts-objects]

## The rule

Use template literal types with intrinsic casing helpers for bounded string patterns, keep interpolated unions small to avoid combinatorial explosion, and place self-references in recursive type aliases inside deferred positions such as object properties, arrays, tuples, or conditional branches. [src:ts-template-literal] [src:ts-objects]

## How to do it

1. Build prefixed or suffixed string unions with backticks (`` `on${Capitalize<EventVerb>}` ``) instead of hand-maintaining duplicate string lists. [src:ts-template-literal]
2. Transform casing with the built-in intrinsic helpers `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, and `Uncapitalize<S>`. [src:ts-template-literal]
3. Model recursive tree or JSON values by unioning primitive base cases with array and object containers that reference the alias. [src:ts-objects]
4. Write recursive runtime traversals that narrow primitives (`value === null || typeof value !== "object"`), then `Array.isArray(value)`, then object values (`Object.values(value)`). [src:ts-objects]

## Worked example

```quarry-example
- id: typescript/mapped-conditional-and-utility-types/template-literal-types-and-recursive-shapes/event-names-and-json-tree
  title: Generate typed string identifiers and walk a recursive JsonValue tree
  code: |
    type EventVerb = "click" | "focus";
    type HandlerName = `on${Capitalize<EventVerb>}`;
    type EnvKey = Uppercase<`app_${"host" | "port"}`>;

    type JsonPrimitive = string | number | boolean | null;
    type JsonValue = JsonPrimitive | JsonValue[] | { [key: string]: JsonValue };

    function countJsonLeaves(value: JsonValue): number {
      if (value === null || typeof value !== "object") {
        return 1;
      }
      if (Array.isArray(value)) {
        return value.reduce<number>((sum, item) => sum + countJsonLeaves(item), 0);
      }
      return Object.values(value).reduce<number>((sum, item) => sum + countJsonLeaves(item), 0);
    }

    const handler: HandlerName = "onClick";
    const envVar: EnvKey = "APP_PORT";
    const payload: JsonValue = { ok: true, tags: ["ts", "json"], nested: { count: 2 } };
    console.log(handler, envVar, countJsonLeaves(payload));
  stdin: ""
  output: |
    onClick APP_PORT 4
  text: '`HandlerName` expands to `"onClick" | "onFocus"` and `EnvKey` expands to `"APP_HOST" | "APP_PORT"`. `countJsonLeaves` narrows `JsonValue` recursively across primitive leaves (`true`, `"ts"`, `"json"`, `2`), counting `4` leaves and printing `onClick APP_PORT 4`. [src:ts-template-literal] [src:ts-objects]'
```

## Trace

```quarry-trace
caption: Trace template literal expansion and recursive JSON leaf counting
columns:
- Item
- Expanded type / branch
- Result
rows:
- cells:
  - HandlerName
  - '"onClick" | "onFocus"'
  - Accepts "onClick"
  text: Interpolates EventVerb and applies Capitalize to each union member. [src:ts-template-literal]
- cells:
  - EnvKey
  - '"APP_HOST" | "APP_PORT"'
  - Accepts "APP_PORT"
  text: Applies intrinsic Uppercase to the expanded template literal union. [src:ts-template-literal]
- cells:
  - countJsonLeaves(payload.tags)
  - Array.isArray branch on ["ts", "json"]
  - "1 + 1 = 2"
  text: Recurses over both primitive string elements in the array. [src:ts-objects]
- cells:
  - countJsonLeaves(payload)
  - 'Object branch: ok (1) + tags (2) + nested.count (1)'
  - "4"
  text: Sums all four primitive leaves across nested array and object nodes. [src:ts-objects]
```

## The trap

Interpolating multiple large unions into one template literal multiplies their sizes together (three 50-item unions produce 125,000 members), hitting TypeScript's union-complexity limit and slowing down the editor. Similarly, direct self-reference without an array, object, or deferred conditional wrapper (`type Bad = Bad | string`) triggers a circular type error, and unbounded recursive conditional types hit TypeScript's recursion depth limit. [src:ts-template-literal] [src:ts-conditional]

## Quick checks

```quarry-quick
- id: typescript/mapped-conditional-and-utility-types/template-literal-types-and-recursive-shapes/qc-cartesian-expansion
  q: How many distinct string literal types are in `` type Code = `${"a" | "b"}-${1 | 2 | 3}`; ``?
  a: "6 (\"a-1\" | \"a-2\" | \"a-3\" | \"b-1\" | \"b-2\" | \"b-3\")"
  why: 'Template literal types take the Cartesian product of every union interpolated inside the template: 2 x 3 = 6 combinations.'
  cite: ts-template-literal
- id: typescript/mapped-conditional-and-utility-types/template-literal-types-and-recursive-shapes/qc-intrinsic-string-helpers
  q: What are the four intrinsic string manipulation types built into TypeScript?
  a: Uppercase, Lowercase, Capitalize, and Uncapitalize
  why: TypeScript builds these four intrinsic string manipulation types directly into the compiler for use with template literal types.
  cite: ts-template-literal
- id: typescript/mapped-conditional-and-utility-types/template-literal-types-and-recursive-shapes/qc-recursive-alias-rule
  q: 'Why is `type JsonValue = string | number | boolean | null | JsonValue[] | { [k: string]: JsonValue };` valid in TypeScript while `type Loop = Loop;` is rejected?'
  a: JsonValue recurses inside deferred positions (an array element type and an object property type), whereas Loop directly aliases itself without indirection and creates a circular alias that TypeScript rejects.
  why: 'TypeScript permits recursive type aliases when self-references appear inside deferred positions such as object properties, arrays, tuples, or conditional branches (even without a non-recursive branch, as in type Tree = { children: Tree[] }); the primitive members in JsonValue allow primitive JSON values.'
  cite: ts-objects
```
