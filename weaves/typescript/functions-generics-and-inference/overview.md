---
id: "45b01bc1-df64-5839-9a28-e5280fa0db5e"
slug: overview
title: Functions, generics, and inference
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/functions-generics-and-inference
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - typed-functions-overloads-and-callbacks
  - generics-constraints-and-defaults
  - contextual-typing-const-assertions-and-satisfies
  - type-predicates-and-assertion-functions
---

# Functions, generics, and inference

## The story

Write typed function signatures, callbacks, and overloads, parameterize reusable code with constrained generics, steer type inference with const assertions and satisfies, and narrow values across boundaries with type predicates and assertion functions.

## Vocabulary

```quarry-vocab
- id: typescript/functions-generics-and-inference/vocab/function-overload
  term: Function overload
  plain: One or more public call signatures listed above a single implementation signature so TypeScript resolves the return type from the caller's exact argument types.
- id: typescript/functions-generics-and-inference/vocab/type-parameter
  term: Type parameter
  plain: A placeholder type variable (such as T or K) declared in angle brackets that binds a function's or type's input and output types together.
- id: typescript/functions-generics-and-inference/vocab/type-widening
  term: Type widening
  plain: TypeScript's default inference of mutable let bindings and object properties to general types like string or number instead of exact literal values.
- id: typescript/functions-generics-and-inference/vocab/satisfies-operator
  term: satisfies operator
  plain: A compile-time check (expr satisfies Type) that verifies an expression conforms to a target type and can influence inference through contextual typing without replacing the expression's narrower inferred type.
- id: typescript/functions-generics-and-inference/vocab/type-predicate
  term: Type predicate
  plain: A special boolean return annotation (x is T) that tells TypeScript to narrow the argument x to type T when the function returns true.
```
