---
id: "3a2be78b-bd6e-5ec9-bed7-3a550b312dae"
slug: overview
title: Type system foundations and narrowing
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/type-system-foundations-and-narrowing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - structural-typing-and-type-annotations
  - unions-intersections-and-literal-types
  - type-narrowing-and-discriminated-unions
  - unknown-never-and-strict-null-checks
---

# Type system foundations and narrowing

## The story

Model object shapes with structural typing, combine values with unions, intersections, and literals, narrow union types with control-flow checks, and handle unknown, never, and strict null checks.

## Vocabulary

```quarry-vocab
- id: typescript/type-system-foundations-and-narrowing/vocab/structural-typing
  term: Structural typing
  plain: A type system rule where compatibility is determined by the properties and methods a value actually has, rather than by the declared name of its type or class.
- id: typescript/type-system-foundations-and-narrowing/vocab/excess-property-check
  term: Excess property check
  plain: A compiler check on fresh object literals that flags properties not declared on the target type.
- id: typescript/type-system-foundations-and-narrowing/vocab/discriminated-union
  term: Discriminated union
  plain: A union of object types that share a common literal-typed tag property so control flow can narrow to a single variant by checking that tag.
- id: typescript/type-system-foundations-and-narrowing/vocab/top-and-bottom-types
  term: Top and bottom types
  plain: In TypeScript, unknown is the top type that accepts any value and requires narrowing before property access or calls, while never is the bottom type with no values.
- id: typescript/type-system-foundations-and-narrowing/vocab/strict-null-checks
  term: strictNullChecks
  plain: A compiler mode in which null and undefined are distinct types rather than assignable to every type, requiring explicit handling before property access.
```
