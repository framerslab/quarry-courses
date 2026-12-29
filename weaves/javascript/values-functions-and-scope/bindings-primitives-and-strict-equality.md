---
id: e2507173-9baf-53c5-b073-02789d300501
slug: bindings-primitives-and-strict-equality
title: Bindings, primitives, and equality
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/values-functions-and-scope/bindings-primitives-and-strict-equality
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ecma-equality
    publisher: Ecma International TC39
    title: 'ECMAScript Language Specification: IsStrictlyEqual and IsLooselyEqual'
    url: https://tc39.es/ecma262/#sec-isstrictlyequal
    accessed: "2026-12-09"
  - id: mdn-grammar
    publisher: Mozilla
    title: 'MDN Web Docs: Grammar and types'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types
    accessed: "2026-12-09"
  - id: mdn-equality
    publisher: Mozilla
    title: 'MDN Web Docs: Equality comparisons and sameness'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness
    accessed: "2026-12-09"
---

# Bindings, primitives, and equality

## In plain words

JavaScript stores data in seven primitive types (string, number, bigint, boolean, undefined, symbol, and null) plus objects, accessed through block-scoped `const` and `let` bindings. Strict equality (`===`) compares both type and value without conversion, whereas loose equality (`==`) applies type-specific rules that handle special cases such as `null == undefined` without coercion and coerce other mismatched operands before comparing them. [src:ecma-equality] [src:mdn-grammar]

Default to `const` for any binding you do not reassign, and use `let` only when a later line gives the name a new value. Both `const` and `let` live inside the nearest `{ ... }` block. A binding declared without an initializer holds `undefined`, while `null` is an explicit empty value you assign on purpose. [src:mdn-grammar]

In a condition, JavaScript converts any value to a boolean by its truthiness. Exactly eight values are falsy (`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`); every other value, including `"0"`, `[]`, and `{}`, is truthy. [src:mdn-equality]

## Picture

```quarry-visual
caption: Strict equality returns false on mismatched types, while loose equality applies type-specific rules that return a special case or coerce operands before comparing. [src:ecma-equality]
alt: Flowchart comparing two values a and b. Under strict equality (===), mismatched types return false immediately; matching types compare values directly. Under loose equality (==), mismatched types follow type-specific rules that return a special-case result or coerce operands before comparing.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Compare a, b] --> B{Same type?}
        B -->|Yes| C[Compare values]
        B -->|No and ===| D((false))
        B -->|No and ==| E[Apply == rules]
        E --> F[Special case or coerce and compare]
    title: Strict === vs loose ==
  alt: Decision flowchart showing that strict equality returns false on mismatched types while loose equality applies type-specific rules for special cases or coercion.
```

![Decision flowchart showing that strict equality returns false on mismatched types while loose equality applies type-specific rules for special cases or coercion.](./assets/diagrams/bindings-primitives-and-strict-equality-picture-1.svg)

## Why it works

With mixed types, `"5" + 1` concatenates to `"51"` while `"5" == 5` converts `"5"` to `5` and evaluates to `true`. Strict equality (`===`) compares operand types first without coercion, and `Number()` converts strings to numeric values explicitly. [src:ecma-equality] [src:mdn-equality]

## The rule

Use `const` by default, `let` when a binding must be reassigned, and prefer `===` / `!==` over `==` in application checks (use `==` only when contrasting coercion rules or matching `null == undefined`). Convert strings to numbers explicitly with `Number()` before arithmetic or numeric checks. [src:mdn-grammar] [src:mdn-equality]

## How to do it

1. Choose `const` for a binding whose reference stays fixed, or `let` if a later line reassigns it.
2. Inspect a value's runtime type with `typeof` (`typeof null` returns the historic string `"object"`, so test `value === null` directly). [src:mdn-grammar]
3. Convert text input deliberately with `Number(text)` and check `Number.isNaN(n)` before computing.
4. Compare values with `===` and `!==` to check both type and value without coercion.

## Worked example

```quarry-example
- id: javascript/values-functions-and-scope/bindings-primitives-and-strict-equality/strict-vs-loose
  title: Compare strict equality, coercion, and truthiness
  code: |
    const rawCount = "5";
    let total = Number(rawCount);
    total = total + 3;
    console.log(rawCount === 5, rawCount == 5);
    console.log(total, typeof total, Boolean(""));
  stdin: ""
  output: |
    false true
    8 number false
  text: '`rawCount` stays the string `"5"`, so `rawCount === 5` is `false` while `rawCount == 5` coerces `"5"` to `5` and evaluates to `true`. Converting `rawCount` with `Number()` produces the number `5`, the next line adds `3` to give `8`, and `Boolean("")` confirms that the empty string is falsy. [src:ecma-equality] [src:mdn-equality]'
```

## Trace

```quarry-trace
caption: Trace bindings, types, and comparisons line by line
columns:
- Line
- rawCount
- total
- Output
rows:
- cells:
  - const rawCount = "5";
  - '"5" (string)'
  - unset
  - '-'
  text: Binds rawCount to the primitive string "5". [src:mdn-grammar]
- cells:
  - let total = Number(rawCount);
  - '"5" (string)'
  - "5 (number)"
  - '-'
  text: Converts "5" explicitly to the number 5 and binds total. [src:mdn-grammar]
- cells:
  - total = total + 3;
  - '"5" (string)'
  - "8 (number)"
  - '-'
  text: Computes 5 + 3 on the right and rebinds total to 8. [src:mdn-grammar]
- cells:
  - console.log(rawCount === 5, rawCount == 5);
  - '"5" (string)'
  - "8 (number)"
  - false true
  text: Strict equality returns false for string vs number; loose equality coerces "5" to 5 and returns true. [src:ecma-equality]
- cells:
  - console.log(total, typeof total, Boolean(""));
  - '"5" (string)'
  - "8 (number)"
  - "8 number false"
  text: Logs 8, its typeof "number", and false for the falsy empty string. [src:mdn-equality]
```

## The trap

Two classic equality traps catch learners: `NaN === NaN` is `false` (use `Number.isNaN(x)` instead), and `"" == 0` is `true` under loose equality because `==` converts both to numbers. Also watch `typeof null === "object"` and the truthiness of `"0"` (non-empty strings are truthy). [src:mdn-equality]

## Quick checks

```quarry-quick
- id: javascript/values-functions-and-scope/bindings-primitives-and-strict-equality/qc-strict-vs-loose
  q: |-
    What does the following snippet print?

    ~~~javascript
    console.log("0" === 0, "0" == 0, Boolean("0"));
    ~~~
  a: false true true
  why: '"0" === 0 is false because string and number differ; "0" == 0 is true because loose equality converts "0" to 0; Boolean("0") is true because every non-empty string is truthy.'
  cite: mdn-equality
- id: javascript/values-functions-and-scope/bindings-primitives-and-strict-equality/qc-nan-check
  q: Why does `val === NaN` fail to detect a `NaN` result, and what should you call instead?
  a: NaN is not equal to itself under ===; use Number.isNaN(val).
  why: By IEEE 754 and ECMA-262 rules, NaN === NaN always returns false. Number.isNaN(val) returns true only when val is the number NaN.
  cite: ecma-equality
```
