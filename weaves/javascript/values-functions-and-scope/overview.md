---
id: "3b239f6b-3480-55e8-9796-b75c2a56cc9f"
slug: overview
title: Values, functions, and scope
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/values-functions-and-scope
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - bindings-primitives-and-strict-equality
  - control-flow-and-iteration
  - strings-numbers-math-and-dates
  - functions-arrow-syntax-and-higher-order-calls
  - lexical-scope-closures-and-recursion
---

# Values, functions, and scope

## The story

Bind primitive values with const and let, trace control flow and text formatting, pass callbacks to higher-order functions, and follow lexical scope, closures, and recursion.

## Vocabulary

```quarry-vocab
- id: javascript/values-functions-and-scope/vocab/primitive
  term: Primitive value
  plain: 'An immutable basic value that is not an object: string, number, bigint, boolean, undefined, symbol, or null.'
- id: javascript/values-functions-and-scope/vocab/strict-equality
  term: Strict equality (===)
  plain: A comparison operator that checks whether two values have both the same type and the same value without converting either operand.
- id: javascript/values-functions-and-scope/vocab/closure
  term: Closure
  plain: A function bundled with a live reference to the bindings of the lexical scope in which it was created.
- id: javascript/values-functions-and-scope/vocab/higher-order-function
  term: Higher-order function
  plain: A function that accepts another function as an argument, returns a new function, or does both.
- id: javascript/values-functions-and-scope/vocab/temporal-dead-zone
  term: Temporal dead zone
  plain: The span from the start of a block until a let or const declaration is evaluated, during which reading that name throws a ReferenceError.
```
