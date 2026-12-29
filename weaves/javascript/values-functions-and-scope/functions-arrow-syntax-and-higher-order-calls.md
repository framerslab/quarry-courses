---
id: be3af828-c8b0-56e2-9180-45eddac82848
slug: functions-arrow-syntax-and-higher-order-calls
title: Functions, arrows, and callbacks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/values-functions-and-scope/functions-arrow-syntax-and-higher-order-calls
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-functions
    publisher: Mozilla
    title: 'MDN Web Docs: Functions'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions
    accessed: "2026-12-09"
  - id: ecma-functions
    publisher: Ecma International TC39
    title: 'ECMAScript Language Specification: Arrow Function Definitions'
    url: https://tc39.es/ecma262/#sec-arrow-function-definitions
    accessed: "2026-12-09"
---

# Functions, arrows, and callbacks

## In plain words

Functions in JavaScript are first-class values that you can declare with `function`, assign as expressions, or write concisely with arrow syntax (`=>`). Because functions can be passed as arguments and returned as results, higher-order functions separate reusable control patterns from the specific callback operation run on each input. [src:mdn-functions] [src:ecma-functions]

A function declaration (`function f(x) { ... }`) is hoisted to the top of its scope, whereas a `const f = (x) => ...` arrow expression is usable only after its declaration runs. Arrow functions with a single expression return its value implicitly; once you add `{ ... }` braces, you must write an explicit `return`. [src:mdn-functions]

Default parameter values (`(rate = 0.1) => ...`) apply only when an argument is omitted or `undefined`, and rest parameters (`...items`) collect remaining arguments into a real array. Passing `fn` without parentheses hands over the function value itself; adding `()` invokes it immediately. [src:mdn-functions]

## Picture

```quarry-visual
caption: A higher-order function receives a callback value and invokes it inside its own control flow; here `applyTwice` calls an add-three callback in sequence to map 4 to 7 and then 10. [src:mdn-functions]
alt: Flowchart showing a callback function node and an input value node entering an applyTwice node, followed by chained call nodes leading to the final result.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        F[Callback fn] --> H[applyTwice]
        V[Value 4] --> H
        H -->|1st call| M["fn(4) = 7"]
        M -->|2nd call| O["fn(7) = 10"]
    title: Higher-order callback flow
  alt: Horizontal flowchart showing callback and input nodes entering applyTwice, followed by sequential call nodes leading to the output.
```

![Horizontal flowchart showing callback and input nodes entering applyTwice, followed by sequential call nodes leading to the output.](./assets/diagrams/functions-arrow-syntax-and-higher-order-calls-picture-1.svg)

## Why it works

Because functions are values in JavaScript, one function can accept another function as a parameter and call it inside shared control structures such as collection transforms, timers, retries, or event handlers. [src:mdn-functions]

## The rule

Pass a callback by name (`fn`), not as a call (`fn()`); write explicit `return` inside braced arrow bodies; and wrap object-literal implicit returns in parentheses (`() => ({ ok: true })`). [src:mdn-functions] [src:ecma-functions]

## How to do it

1. Define small pure helper functions with clear parameter names and default values where sensible.
2. Use expression-body arrows `(x) => x * 2` for one-liners and block-body arrows with `return` for multi-step logic.
3. Pass the function reference itself (`applyTwice(addThree, 4)`) to a higher-order function so the receiver decides when and how many times to call it. [src:mdn-functions]
4. Check that every braced function path returns a value when callers expect one (otherwise JavaScript returns `undefined`). [src:mdn-functions]

## Worked example

```quarry-example
- id: javascript/values-functions-and-scope/functions-arrow-syntax-and-higher-order-calls/apply-twice-callbacks
  title: Pass arrow callbacks into a higher-order function
  code: |
    function applyTwice(fn, value) {
      return fn(fn(value));
    }
    const addThree = (n) => n + 3;
    const doubleIt = (n) => n * 2;
    console.log(applyTwice(addThree, 4));
    console.log(applyTwice(doubleIt, 4));
  stdin: ""
  output: "10\n16\n"
  text: '`applyTwice` accepts any single-argument function `fn` and feeds the first return value directly into the second call. Passing `addThree` computes `(4 + 3) + 3 = 10`, and passing `doubleIt` computes `(4 * 2) * 2 = 16`. [src:mdn-functions]'
```

## Trace

```quarry-trace
caption: Trace both higher-order calls through applyTwice
columns:
- Call
- Inner fn(value)
- Outer fn(result)
- Returned
rows:
- cells:
  - applyTwice(addThree, 4)
  - addThree(4) -> 7
  - addThree(7) -> 10
  - "10"
  text: The inner call evaluates addThree(4) to 7 and passes 7 to the outer call, returning 10. [src:mdn-functions]
- cells:
  - applyTwice(doubleIt, 4)
  - doubleIt(4) -> 8
  - doubleIt(8) -> 16
  - "16"
  text: The same higher-order function evaluates doubleIt(4) to 8 and passes 8 to the outer call, returning 16. [src:mdn-functions]
```

## The trap

Writing `const makeUser = (name) => { name };` returns `undefined` because JavaScript parses `{ ... }` as a function block, not an object literal. Wrap the object in parentheses: `(name) => ({ name })`. Calling a callback prematurely as `applyTwice(addThree(4), 4)` passes `7` instead of a function and throws a `TypeError`. [src:mdn-functions]

## Quick checks

```quarry-quick
- id: javascript/values-functions-and-scope/functions-arrow-syntax-and-higher-order-calls/qc-braced-arrow
  q: What does `const f = (x) => { x + 1 }; console.log(f(5));` print?
  a: undefined
  why: Adding curly braces creates a block body where return is not implicit; without a return statement, the function returns undefined.
  cite: mdn-functions
- id: javascript/values-functions-and-scope/functions-arrow-syntax-and-higher-order-calls/qc-default-param
  q: With `const greet = (name = "guest") => name;`, what does `console.log(greet(undefined), greet(null))` print?
  a: guest null
  why: Default parameters trigger only when an argument is omitted or undefined; null is passed through unchanged.
  cite: mdn-functions
```
