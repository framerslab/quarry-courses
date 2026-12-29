---
id: "4bf3c304-001a-5208-8171-8cfa203b139f"
slug: overview
title: Mapped, conditional, and utility types
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/mapped-conditional-and-utility-types
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - keyof-indexed-access-and-typeof-operators
  - built-in-utility-types-and-mapped-types
  - conditional-types-infer-and-distributivity
  - template-literal-types-and-recursive-shapes
---

# Mapped, conditional, and utility types

## The story

Derive new types directly from existing values and object shapes with keyof, typeof, and indexed access, transform structures using built-in utilities and custom mapped types, branch and extract inner types with conditional types and infer, and compose string patterns and recursive shapes.

## Vocabulary

```quarry-vocab
- id: typescript/mapped-conditional-and-utility-types/vocab/keyof-operator
  term: keyof operator
  plain: A type operator that produces the union of all known public property keys of an object type.
- id: typescript/mapped-conditional-and-utility-types/vocab/indexed-access-type
  term: Indexed access type
  plain: A lookup expression (T[K]) that extracts the property type at key K from type T, or the union of property types when K is a union of keys.
- id: typescript/mapped-conditional-and-utility-types/vocab/mapped-type
  term: Mapped type
  plain: A type built by iterating over a union of keys ([K in keyof T]) to transform each property's value type, optionality, readonly modifier, or remapped key name.
- id: typescript/mapped-conditional-and-utility-types/vocab/distributive-conditional-type
  term: Distributive conditional type
  plain: 'A conditional type (T extends U ? X : Y) where a naked type parameter T distributes across each member of a union independently and unions the results.'
- id: typescript/mapped-conditional-and-utility-types/vocab/template-literal-type
  term: Template literal type
  plain: A backtick type expression that interpolates string literal unions into every matching string pattern, often paired with intrinsic helpers like Uppercase or Capitalize.
```
