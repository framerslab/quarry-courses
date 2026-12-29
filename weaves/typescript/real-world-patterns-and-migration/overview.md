---
id: "5cd6a70b-dc2a-5b1d-a7d1-673b52d36952"
slug: overview
title: Real-world patterns and migration
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/real-world-patterns-and-migration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - typed-async-promises-and-error-results
  - classes-interfaces-and-variance
  - migrating-javascript-codebases-incrementally
---

# Real-world patterns and migration

## The story

Type asynchronous Promises and Result unions with Awaited<T> and unknown catch variables, model class contracts and generic variance, and migrate JavaScript repositories to strict TypeScript incrementally with allowJs, checkJs, and JSDoc.

## Vocabulary

```quarry-vocab
- id: typescript/real-world-patterns-and-migration/vocab/awaited-type
  term: Awaited<T>
  plain: A built-in utility type that recursively unwraps Promise-like types to produce the resolved value type of an await expression.
- id: typescript/real-world-patterns-and-migration/vocab/result-union
  term: Result union
  plain: 'A discriminated union such as { ok: true; value: T } | { ok: false; error: E } that makes expected failure cases explicit in a function''s return type.'
- id: typescript/real-world-patterns-and-migration/vocab/variance
  term: Variance
  plain: 'How subtyping between generic types relates to subtyping between their type arguments: covariant (out), contravariant (in), or invariant.'
- id: typescript/real-world-patterns-and-migration/vocab/parameter-property
  term: Parameter property
  plain: TypeScript constructor shorthand that declares and initializes a class field in one step using an access or readonly modifier on a constructor parameter.
- id: typescript/real-world-patterns-and-migration/vocab/jsdoc-type-checking
  term: JSDoc type checking
  plain: Using structured JSDoc comments such as @param, @returns, and @typedef inside plain .js files so the TypeScript compiler checks them under checkJs or // @ts-check.
```
