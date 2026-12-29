---
id: "64da3002-5f71-5515-b903-039ce6015fc2"
slug: overview
title: Modules, declarations, and runtime validation
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/modules-declarations-and-runtime-validation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - tsconfig-strictness-and-module-resolution
  - declaration-files-ambient-types-and-module-augmentation
  - type-erasure-and-runtime-schema-validation
---

# Modules, declarations, and runtime validation

## The story

Configure strict tsconfig.json flags and modern module resolution, author and augment .d.ts declaration files for untyped libraries, and validate untrusted data at runtime boundaries after compile-time type erasure.

## Vocabulary

```quarry-vocab
- id: typescript/modules-declarations-and-runtime-validation/vocab/tsconfig
  term: tsconfig.json
  plain: The project configuration file that tells the TypeScript compiler which files belong to a program, how strictly to check types, and how to resolve and emit modules.
- id: typescript/modules-declarations-and-runtime-validation/vocab/type-only-import
  term: Type-only import
  plain: An import marked with import type (or inline type specifiers) that brings in symbols for compile-time checking only and is always erased from emitted JavaScript.
- id: typescript/modules-declarations-and-runtime-validation/vocab/declaration-file
  term: Declaration file (.d.ts)
  plain: A type-only file that describes the shapes of JavaScript values, modules, or globals using declare statements without emitting executable JavaScript.
- id: typescript/modules-declarations-and-runtime-validation/vocab/module-augmentation
  term: Module augmentation
  plain: Extending an existing module's exported interfaces or types inside a declare module block from a file that itself contains a top-level import or export.
- id: typescript/modules-declarations-and-runtime-validation/vocab/type-erasure
  term: Type erasure
  plain: The removal of all TypeScript type annotations, interfaces, and type aliases during compilation so only plain JavaScript runs at runtime.
```
