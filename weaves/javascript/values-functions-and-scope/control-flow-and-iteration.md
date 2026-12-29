---
id: "9104f477-1766-5521-aed0-46bd7a19f6a6"
slug: control-flow-and-iteration
title: Control flow and loops
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/values-functions-and-scope/control-flow-and-iteration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-control-flow
    publisher: Mozilla
    title: 'MDN Web Docs: Control flow and error handling'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling
    accessed: "2026-12-09"
  - id: mdn-loops
    publisher: Mozilla
    title: 'MDN Web Docs: Loops and iteration'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration
    accessed: "2026-12-09"
  - id: mdn-expressions
    publisher: Mozilla
    title: 'MDN Web Docs: Expressions and operators'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators
    accessed: "2026-12-09"
---

# Control flow and loops

## In plain words

Control flow directs which statements run and how many times they repeat. JavaScript branches with `if`/`else`, `switch`, and the conditional operator (`?:`), combines boolean tests with short-circuiting `&&`, `||`, and nullish coalescing (`??`), and repeats work with `for`, `while`, and `for...of` loops controlled by `break` and `continue`. [src:mdn-control-flow] [src:mdn-loops]

Logical operators short-circuit: `a && b` evaluates `b` only if `a` is truthy, and `a || b` evaluates `b` only if `a` is falsy. Because `||` treats `0`, `""`, and `false` as missing, use `??` when you want a fallback only for `null` or `undefined`. [src:mdn-expressions]

Use `for...of` to visit every element of an iterable such as an array or string in order, a classic `for (let i = 0; i < n; i += 1)` loop when you need the numeric index, and `while` when the stopping condition depends on work inside the loop. [src:mdn-loops]

## Picture

```quarry-visual
caption: A for loop runs its initializer once if present, checks its condition before each iteration if present, and runs its update if present after normal completion of the body or a continue targeting that loop (whereas a break targeting the loop, a return, or an exception leaving the loop skips the update). [src:mdn-loops]
alt: Flowchart of a for loop showing an Init node leading to a Condition decision diamond, with a True branch through Body and Update looping back to Condition and a False branch leading to Exit.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        I[Init] --> C{Cond?}
        C -->|True| B[Body]
        B --> U[Update]
        U --> C
        C -->|False| E((Exit))
    title: For-loop execution cycle
  alt: Horizontal flowchart showing Init leading to Cond decision diamond; True goes to Body then Update and back to Cond; False goes to Exit.
```

![Horizontal flowchart showing Init leading to Cond decision diamond; True goes to Body then Update and back to Cond; False goes to Exit.](./assets/diagrams/control-flow-and-iteration-picture-1.svg)

## Why it works

The `??` operator checks only `null` and `undefined` rather than falsy values like `0` or `""`, while `for...of` visits iterable elements directly without a manual index counter. [src:mdn-loops] [src:mdn-expressions]

## The rule

Use `??` for defaults when `0`, `false`, or `""` are valid inputs; end every non-empty `switch` case with `break` or `return`; and state what stops every loop before writing its body. [src:mdn-control-flow] [src:mdn-expressions]

## How to do it

1. Place `if` guard clauses at the top of a block to return or break on edge cases before the main body.
2. Pick `??` rather than `||` whenever `0`, `""`, or `false` should be preserved instead of replaced by a default. [src:mdn-expressions]
3. Choose `for...of` when iterating over values in an array or string, and `for` or `while` when you control the counter.
4. Use `continue` to skip the rest of the current iteration and `break` to exit the innermost loop immediately.

## Worked example

```quarry-example
- id: javascript/values-functions-and-scope/control-flow-and-iteration/loop-break-continue
  title: Sum scores until a sentinel and preserve zero with ??
  code: |
    const scores = [12, 0, 18, -1, 25];
    let sum = 0;
    for (const score of scores) {
      if (score < 0) break;
      if (score === 0) continue;
      sum += score;
    }
    const fallback = 0 ?? 10;
    console.log(sum, fallback);
  stdin: ""
  output: "30 0\n"
  text: The `for...of` loop adds `12`, skips `0` with `continue`, adds `18` to reach `30`, and halts at `-1` with `break` so `25` is never processed. `0 ?? 10` evaluates to `0` because `0` is neither `null` nor `undefined`. [src:mdn-loops] [src:mdn-expressions]
```

## Trace

```quarry-trace
caption: Step through each score visited by the for...of loop
columns:
- Iteration
- score
- Action
- sum
rows:
- cells:
  - "1"
  - "12"
  - Add 12
  - "12"
  text: "12 is positive, so both guard checks are false and sum becomes 12. [src:mdn-loops]"
- cells:
  - "2"
  - "0"
  - continue
  - "12"
  text: score === 0 triggers continue, jumping to the next item while sum remains 12. [src:mdn-loops]
- cells:
  - "3"
  - "18"
  - Add 18
  - "30"
  text: "18 is added to 12, making sum 30. [src:mdn-loops]"
- cells:
  - "4"
  - "-1"
  - break
  - "30"
  text: score < 0 triggers break, leaving the loop before 25 is read. [src:mdn-loops]
```

## The trap

Omitting `break` inside a `switch` causes fall-through into the next `case` even when its label does not match. Similarly, writing `const count = input || 10` replaces a legitimate `0` with `10`; use `input ?? 10` instead. [src:mdn-control-flow] [src:mdn-expressions]

## Quick checks

```quarry-quick
- id: javascript/values-functions-and-scope/control-flow-and-iteration/qc-nullish-vs-or
  q: What does `console.log(0 || 5, 0 ?? 5, null ?? 5)` print?
  a: "5 0 5"
  why: '|| treats 0 as falsy and returns 5, whereas ?? falls back only on null or undefined, so 0 ?? 5 stays 0 while null ?? 5 becomes 5.'
  cite: mdn-expressions
- id: javascript/values-functions-and-scope/control-flow-and-iteration/qc-switch-fallthrough
  q: In a `switch (x)` statement where `x` is `1`, if `case 1:` sets `out = "a"` with no `break` and `case 2:` sets `out = "b"; break;`, what is `out`?
  a: '"b"'
  why: Without break, control falls straight from case 1 into case 2 and overwrites out with "b".
  cite: mdn-control-flow
```
