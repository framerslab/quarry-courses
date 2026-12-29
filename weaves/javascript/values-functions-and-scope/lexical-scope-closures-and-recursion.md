---
id: "26092a4c-3356-5b42-b917-f400a06cf160"
slug: lexical-scope-closures-and-recursion
title: Scope, closures, and recursion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/values-functions-and-scope/lexical-scope-closures-and-recursion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-closures
    publisher: Mozilla
    title: 'MDN Web Docs: Closures'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
    accessed: "2026-12-09"
  - id: ecma-env
    publisher: Ecma International TC39
    title: 'ECMAScript Language Specification: Environment Records'
    url: https://tc39.es/ecma262/#sec-environment-records
    accessed: "2026-12-09"
  - id: mdn-functions-recursion
    publisher: Mozilla
    title: 'MDN Web Docs: Functions (Recursion)'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#recursion
    accessed: "2026-12-09"
---

# Scope, closures, and recursion

## In plain words

Lexical scope determines where a binding is visible from the structure of the source code, not from where a function is called. A closure pairs a function with its surrounding lexical environment so it retains access to outer bindings after the outer call returns, while recursion solves a problem by calling itself toward a stopping condition. [src:mdn-closures] [src:ecma-env]

When code reads a name, JavaScript checks the innermost block or function scope first, then walks outward through enclosing lexical environments to module or global scope. Function declarations are hoisted with their body, while `let` and `const` bindings sit in the temporal dead zone until their line executes, so reading them before initialization throws a `ReferenceError`. [src:ecma-env]

Every call to a function creates a fresh local environment and a new frame on the call stack. In a closure factory like `makeCounter`, each call returns an inner function bound to its own private `count` variable. In recursion, each frame waits for its subcall until a stopping condition returns and unwinds the stack. [src:mdn-closures]

## Picture

```quarry-visual
caption: An inner function resolves bindings upward through its enclosing lexical environments. [src:ecma-env]
alt: 'Vertical scope chain diagram: Inner arrow function looks up count in makeCounter''s lexical environment (where count is captured), then falls back to Module/Global scope if not found locally.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        I["Inner arrow()"] -->|lookup count| O[makeCounter env: count]
        O -->|if missing| G[Module / Global scope]
        C["Call nextA()"] --> I
    title: Closure lexical scope chain
  alt: Top-down flowchart showing that calling nextA invokes the inner arrow function, which finds count in makeCounter's lexical environment. Lookup continues outward to Module or Global scope only if that environment lacks the binding.
```

![Top-down flowchart showing that calling nextA invokes the inner arrow function, which finds count in makeCounter's lexical environment. Lookup continues outward to Module or Global scope only if that environment lacks the binding.](./assets/diagrams/lexical-scope-closures-and-recursion-picture-1.svg)

## Why it works

Closures retain access to outer bindings after the enclosing function returns, as in private state factories, memoization, and event callbacks. Recursive calls push a frame onto the call stack for each nested invocation and unwind those frames when a stopping condition returns. [src:mdn-closures] [src:mdn-functions-recursion]

## The rule

Every inner function closes over the live bindings of its outer lexical scope, not a frozen snapshot. A terminating recursive function requires a reachable stopping condition and well-founded progress toward it across recursive calls. [src:mdn-closures] [src:ecma-env] [src:mdn-functions-recursion]

## How to do it

1. Trace a name lookup from the innermost block outward by where the function is written, never by where it is invoked.
2. Return an inner function from a factory when you need isolated private state per instance.
3. Declare `let` and `const` bindings before reading them in the same block, because reading a binding in its temporal dead zone throws a `ReferenceError`. [src:ecma-env]
4. For a terminating recursive function, write the stopping base case first and verify that recursive calls make well-founded progress toward that base case.

## Worked example

```quarry-example
- id: javascript/values-functions-and-scope/lexical-scope-closures-and-recursion/independent-closures
  title: Create independent counters with closures
  code: |
    function makeCounter(start) {
      let count = start;
      return () => {
        count += 1;
        return count;
      };
    }
    const nextA = makeCounter(10);
    const nextB = makeCounter(0);
    console.log(nextA(), nextA(), nextB());
  stdin: ""
  output: "11 12 1\n"
  text: Calling `makeCounter(10)` and `makeCounter(0)` creates two separate lexical environments. `nextA` updates its own `count` from `10` to `11` and `12`, while `nextB` starts independently at `0` and returns `1`. [src:mdn-closures]
- id: javascript/values-functions-and-scope/lexical-scope-closures-and-recursion/recursive-sum
  title: Sum integers down to a base case with recursion
  code: |
    function sumUpTo(n) {
      if (n <= 0) return 0;
      return n + sumUpTo(n - 1);
    }
    console.log(sumUpTo(4));
  stdin: ""
  output: "10\n"
  text: Each call pushes a frame with a smaller `n` until `sumUpTo(0)` hits the base case and returns `0`. The waiting frames then add `1 + 2 + 3 + 4` on the way back up to produce `10`. [src:mdn-functions-recursion]
```

## Trace

```quarry-trace
caption: Trace the two closure environments across three calls
columns:
- Step
- nextA count
- nextB count
- Returned
rows:
- cells:
  - const nextA = makeCounter(10);
  - "10"
  - unset
  - fn A
  text: Allocates environment A with count = 10 and returns closure nextA. [src:mdn-closures]
- cells:
  - const nextB = makeCounter(0);
  - "10"
  - "0"
  - fn B
  text: Allocates separate environment B with count = 0 and returns closure nextB. [src:mdn-closures]
- cells:
  - nextA()
  - "11"
  - "0"
  - "11"
  text: Increments environment A's count to 11; environment B remains at 0. [src:mdn-closures]
- cells:
  - nextA()
  - "12"
  - "0"
  - "12"
  text: Increments environment A's count again to 12. [src:mdn-closures]
- cells:
  - nextB()
  - "12"
  - "1"
  - "1"
  text: Increments environment B's count to 1. [src:mdn-closures]
```

## The trap

Using `var` in a `for (var i = 0; i < 3; i++)` loop shares one function-scoped `i` across every closure created inside the loop, so all callbacks read `3` later. Always use `let` in loop headers so each iteration gets its own fresh lexical binding. In recursion, forgetting the base case throws a `RangeError: Maximum call stack size exceeded`. [src:mdn-closures]

## Quick checks

```quarry-quick
- id: javascript/values-functions-and-scope/lexical-scope-closures-and-recursion/qc-let-vs-var-loop
  q: |-
    What does this loop print?

    ~~~javascript
    const fns = [];
    for (let i = 0; i < 3; i += 1) {
      fns.push(() => i);
    }
    console.log(fns[0](), fns[1](), fns[2]());
    ~~~
  a: "0 1 2"
  why: Because let creates a fresh block-scoped binding for each iteration of the for loop, each arrow function closes over its own value of i.
  cite: mdn-closures
- id: javascript/values-functions-and-scope/lexical-scope-closures-and-recursion/qc-tdz
  q: What happens if you read a `let` variable inside its block on a line before its `let` declaration runs?
  a: It throws a ReferenceError.
  why: let and const declarations are in the temporal dead zone from the start of the block until their declaration line is evaluated.
  cite: ecma-env
```
