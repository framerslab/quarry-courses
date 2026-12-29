---
id: "26a17032-498b-5b78-bd68-c3599ee55bf3"
slug: built-in-utility-types-and-mapped-types
title: Utility types and custom mapped types
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/mapped-conditional-and-utility-types/built-in-utility-types-and-mapped-types
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-utility
    publisher: Microsoft
    title: 'TypeScript Documentation: Utility Types'
    url: https://www.typescriptlang.org/docs/handbook/utility-types.html
    accessed: "2026-12-10"
  - id: ts-mapped
    publisher: Microsoft
    title: 'The TypeScript Handbook: Mapped Types'
    url: https://www.typescriptlang.org/docs/handbook/2/mapped-types.html
    accessed: "2026-12-10"
---

# Utility types and custom mapped types

## In plain words

TypeScript includes a standard library of utility types that transform existing shapes: `Partial<T>`, `Required<T>`, and `Readonly<T>` adjust top-level property modifiers; `Pick<T, K>` and `Omit<T, K>` select or drop keys; `Record<K, V>` maps a key union to a value type; and `Parameters<F>` and `ReturnType<F>` inspect function signatures. [src:ts-utility]

Under the hood, object-transforming utilities are built from mapped types (`{ [K in keyof T]: NewValue }`). Mapped types iterate over every key `K` in a key union and can add or strip modifiers explicitly using `+readonly`, `-readonly`, `+?`, or `-?` (for instance, `Mutable<T>` removes `readonly` with `-readonly`). [src:ts-mapped]

With an `as` clause (`[K in keyof T as NewKey]`), a mapped type can also rename or filter keys while preserving each property's original value type `T[K]`. Pairing `as` with template literals generates derived APIs such as getter maps (`getTitle`, `getDone`), and remapping a key to `never` omits that key from the resulting type. [src:ts-mapped]

## Picture

```quarry-visual
caption: A mapped type iterates over keys of T, adjusts optional or readonly modifiers, optionally remaps keys with as, and builds a new object type. [src:ts-mapped]
alt: Flowchart from Source type T to Iterate K in keyof T, then Optional or readonly modifier adjustment, then Remap key with as, producing Derived type.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[Source type T] --> I[Iterate K in keyof T]
        I --> M[Optional or readonly]
        M --> R[Remap key with as]
        R --> O[Derived type]
    title: Mapped type transformation
  alt: Horizontal pipeline showing a mapped type iterating keys of T, updating modifiers, remapping keys with as, and outputting a derived type.
```

![Horizontal pipeline showing a mapped type iterating keys of T, updating modifiers, remapping keys with as, and outputting a derived type.](./assets/diagrams/built-in-utility-types-and-mapped-types-picture-1.svg)

## Why it works

Utility and mapped types compute patch shapes, property subsets, and renamed key maps directly from a single source type so changes to that source type propagate into every derived type at compile time. [src:ts-utility] [src:ts-mapped]

## The rule

Reach for built-in utilities (`Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Parameters`, `ReturnType`) before writing custom mapped types, and use `-readonly`, `-?`, or `as` key remapping when you need a tailored transformation. [src:ts-utility] [src:ts-mapped]

## How to do it

1. Compose `Partial<Pick<Model, ...>>` for update payloads so only editable fields can be patched. [src:ts-utility]
2. Use `Parameters<typeof fn>` and `ReturnType<typeof fn>` when wrapping an existing function without duplicating its signature. [src:ts-utility]
3. Write `{ -readonly [K in keyof T]: T[K] }` or `{ [K in keyof T]-?: T[K] }` to strip `readonly` or optional modifiers. [src:ts-mapped]
4. Remap keys with `[K in keyof T as ...]` (or remap unwanted keys to `never`) to derive renamed or filtered object types. [src:ts-mapped]

## Worked example

```quarry-example
- id: typescript/mapped-conditional-and-utility-types/built-in-utility-types-and-mapped-types/utility-and-key-remapping
  title: Combine built-in utilities with a custom key-remapping mapped type
  code: |
    interface Task {
      readonly id: number;
      title: string;
      done: boolean;
    }

    type TaskPatch = Partial<Pick<Task, "title" | "done">>;
    type Mutable<T> = { -readonly [K in keyof T]: T[K] };
    type GetterMap<T> = {
      [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
    };

    function makeSummary(id: number, title: string): string {
      return `#${id}:${title}`;
    }

    type SummaryArgs = Parameters<typeof makeSummary>;
    type SummaryOut = ReturnType<typeof makeSummary>;

    function applyPatch(task: Task, patch: TaskPatch): Mutable<Task> {
      return {
        id: task.id,
        title: patch.title ?? task.title,
        done: patch.done ?? task.done,
      };
    }

    const updated = applyPatch({ id: 1, title: "Draft", done: false }, { done: true });
    const getters: GetterMap<Pick<Task, "title" | "done">> = {
      getTitle: () => updated.title,
      getDone: () => updated.done,
    };
    const args: SummaryArgs = [updated.id, getters.getTitle()];
    const out: SummaryOut = makeSummary(...args);
    console.log(out, getters.getDone());
  stdin: ""
  output: |
    #1:Draft true
  text: '`TaskPatch` allows updating only `title` or `done`, `Mutable<Task>` removes `readonly` from `id`, and `GetterMap` remaps keys into `getTitle` and `getDone` methods. `Parameters` and `ReturnType` mirror `makeSummary`''s tuple arguments and string return value, printing `#1:Draft true`. [src:ts-utility] [src:ts-mapped]'
```

## Trace

```quarry-trace
caption: Trace utility and mapped type expansions in the task example
columns:
- Type alias
- Expanded shape
- Role in program
rows:
- cells:
  - TaskPatch
  - '{ title?: string; done?: boolean }'
  - Omits id from the declared patch shape
  text: Combines Pick and Partial to omit id from the declared patch shape; applyPatch copies only title and done at runtime because structural typing permits passing a variable with an extra id property. [src:ts-utility]
- cells:
  - Mutable<Task>
  - '{ id: number; title: string; done: boolean }'
  - Strips readonly modifier via -readonly
  text: Demonstrates modifier removal in a custom homomorphic mapped type. [src:ts-mapped]
- cells:
  - GetterMap<Pick<Task, "title" | "done">>
  - '{ getTitle: () => string; getDone: () => boolean }'
  - Remaps keys with as and Capitalize
  text: Builds typed getter signatures from the picked properties automatically. [src:ts-mapped]
- cells:
  - SummaryArgs / SummaryOut
  - '[id: number, title: string] / string'
  - Captures makeSummary signature for spread call
  text: Extracts the parameter tuple and return type from makeSummary. [src:ts-utility]
```

## The trap

`Pick<Task, "titel">` catches the misspelled key immediately because `Pick` constrains `K extends keyof T`, whereas `Omit<Task, "titel">` compiles silently without removing anything because `Omit` accepts any property key. `Readonly<T>` and `Partial<T>` are shallow: they modify only top-level properties and leave nested object properties unchanged. [src:ts-utility]

## Quick checks

```quarry-quick
- id: typescript/mapped-conditional-and-utility-types/built-in-utility-types-and-mapped-types/qc-omit-typo-trap
  q: Why does `Pick<Task, "titel">` report a compile error while `Omit<Task, "titel">` compiles silently?
  a: Pick constrains its second type parameter to keyof Task, whereas Omit allows any key type (keyof any).
  why: Because Omit is defined with K extends keyof any, a misspelled key is silently ignored and all original properties remain.
  cite: ts-utility
- id: typescript/mapped-conditional-and-utility-types/built-in-utility-types-and-mapped-types/qc-mapping-modifiers
  q: 'What does `{ -readonly [K in keyof T]-?: T[K] }` produce for any object type `T`?'
  a: An object type with all properties of T made both mutable (not readonly) and required (not optional).
  why: The -readonly prefix strips readonly modifiers and the -? suffix strips optionality from every mapped property.
  cite: ts-mapped
- id: typescript/mapped-conditional-and-utility-types/built-in-utility-types-and-mapped-types/qc-filter-keys-never
  q: Inside a mapped type `[K in keyof T as ...]`, how do you drop a key `K` from the output object type?
  a: Remap that key to never in the as clause.
  why: When an as key-remapping expression evaluates to never for a property, TypeScript omits that property from the mapped type.
  cite: ts-mapped
```
