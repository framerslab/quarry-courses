---
id: "9ca4fc58-7759-58f2-ab32-d35dbc50a21d"
slug: es-modules-and-testing-basics
title: ES modules and testing basics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/asynchronous-javascript-and-modules/es-modules-and-testing-basics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-modules
    publisher: Mozilla
    title: 'MDN Web Docs: JavaScript modules'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules
    accessed: "2026-12-09"
  - id: ecma-modules
    publisher: Ecma International TC39
    title: 'ECMAScript Language Specification: Modules'
    url: https://tc39.es/ecma262/#sec-modules
    accessed: "2026-12-09"
---

# ES modules and testing basics

## In plain words

ECMAScript modules (ESM) organize JavaScript into isolated files that share values explicitly through static `export` and `import` declarations while running in strict mode by default. Separating pure calculation modules from browser or I/O code allows unit tests to invoke each exported function directly with fixed inputs and check its return values or thrown errors. [src:mdn-modules] [src:ecma-modules]

Named exports (`export function applyDiscount(...) {}` imported as `import { applyDiscount } from "./pricing.js"`) declare explicit bindings across files, while a module may also expose at most one default export (`export default ...`). Top-level variables never attach to the global object; they stay private to their module and are shared across modules only when explicitly exported. [src:mdn-modules]

A unit test calls one exported pure function with a known input and asserts that the actual return value equals the expected result (or throws the expected error on invalid input). A pure function maps given inputs to outputs without reading or mutating DOM, clock, or network state. [src:mdn-modules]

## Picture

```quarry-visual
caption: Both the application entry and unit tests import the same pure exported module. [src:mdn-modules]
alt: 'Dependency graph: pricing.js exports applyDiscount to both app.js (the application entry) and pricing.test.js (automated unit tests).'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        M[pricing.js] -->|export fn| A[app.js]
        M -->|export fn| T[pricing.test.js]
        T --> R((PASS / FAIL))
    title: ES module and unit test graph
  alt: Flowchart showing pricing.js exporting its function to both app.js and pricing.test.js, with pricing.test.js producing PASS or FAIL.
```

![Flowchart showing pricing.js exporting its function to both app.js and pricing.test.js, with pricing.test.js producing PASS or FAIL.](./assets/diagrams/es-modules-and-testing-basics-picture-1.svg)

## Why it works

ES modules keep top-level bindings isolated per file instead of sharing one global scope, and unit assertions execute exported functions directly against expected outputs, boundary values, and invalid inputs. [src:mdn-modules] [src:ecma-modules]

## The rule

Prefer named exports (`export function ...`), keep core logic in pure functions separate from DOM or network calls, and cover normal cases, boundaries, and invalid inputs in unit tests. [src:mdn-modules] [src:ecma-modules]

## How to do it

1. Place pure calculation helpers in their own module file (for example `pricing.js`) and expose them with `export function ...`.
2. Import them with explicit relative extensions (`import { applyDiscount } from "./pricing.js";`) in both browser module script tags (`type="module"`) and Node.js.
3. Write focused assertions covering a typical input, boundary and rounding edge cases (such as the lower percentage boundary and half-cent rounding in the `applyDiscount` example below), and invalid inputs (such as a percentage above the upper limit) that should throw.
4. Re-run the test file after editing the module to check every assertion against the updated code.

## Worked example

```quarry-example
- id: javascript/asynchronous-javascript-and-modules/es-modules-and-testing-basics/pure-function-unit-tests
  title: Test a pure pricing function in a single-file demo of module unit assertions
  code: |
    // In pricing.js: export function applyDiscount(priceCents, percentOff) { ... }
    function applyDiscount(priceCents, percentOff) {
      if (priceCents < 0 || percentOff < 0 || percentOff > 100) {
        throw new RangeError("Invalid discount input");
      }
      return Math.round(priceCents * (100 - percentOff) / 100);
    }
    // In pricing.test.js: import { applyDiscount } from "./pricing.js";
    function assertEqual(actual, expected, label) {
      if (actual !== expected) {
        throw new Error(`${label}: got ${actual}, expected ${expected}`);
      }
      console.log(`PASS ${label}`);
    }
    function assertThrows(fn, errorType, label) {
      try {
        fn();
      } catch (err) {
        if (err instanceof errorType) {
          console.log(`PASS ${label}`);
          return;
        }
        throw err;
      }
      throw new Error(`${label}: did not throw ${errorType.name}`);
    }
    assertEqual(applyDiscount(1000, 15), 850, "15% off $10.00");
    assertEqual(applyDiscount(1000, 0), 1000, "0% keeps price");
    assertEqual(applyDiscount(333, 50), 167, "rounds half-cent");
    assertThrows(() => applyDiscount(1000, 150), RangeError, "rejects >100%");
  stdin: ""
  output: |
    PASS 15% off $10.00
    PASS 0% keeps price
    PASS rounds half-cent
    PASS rejects >100%
  text: This single-file runnable snippet defines `applyDiscount` and its assertions together so it runs standalone; in a multi-file ES module project, `pricing.js` declares `export function applyDiscount` and `pricing.test.js` loads it with `import { applyDiscount } from "./pricing.js"`. `applyDiscount` touches no global state, DOM, or clock. Testing `0%` checks a lower boundary, testing `333` cents at `50%` checks half-cent rounding (`166.5 -> 167`), and `assertThrows` checks that an out-of-range percentage (`150`) throws `RangeError`. [src:mdn-modules]
```

## Trace

```quarry-trace
caption: Trace each unit test case against applyDiscount
columns:
- Test case
- Inputs
- Computed
- Expected
rows:
- cells:
  - "15% off $10.00"
  - (1000, 15)
  - "850"
  - "850 (PASS)"
  text: 'Standard discount case: 1000 * 85 / 100 = 850. [src:mdn-modules]'
- cells:
  - "0% keeps price"
  - (1000, 0)
  - "1000"
  - "1000 (PASS)"
  text: 'Lower boundary check: 0% discount returns 1000 unchanged. [src:mdn-modules]'
- cells:
  - rounds half-cent
  - (333, 50)
  - "167"
  - "167 (PASS)"
  text: Checks that Math.round(166.5) produces 167 integer cents. [src:mdn-modules]
- cells:
  - rejects >100%
  - (1000, 150)
  - throws RangeError
  - RangeError (PASS)
  text: Invalid percentage above 100 triggers the RangeError guard. [src:mdn-modules]
```

## The trap

Omitting the `.js` extension (`import { x } from "./pricing"`) fails in browsers and native Node.js ESM without a bundler. In addition, ES module imports are live read-only bindings, so reassigning an imported name throws a `TypeError`. [src:mdn-modules] [src:ecma-modules]

## Quick checks

```quarry-quick
- id: javascript/asynchronous-javascript-and-modules/es-modules-and-testing-basics/qc-named-vs-default
  q: 'If `math.js` contains `export function add(a, b) { return a + b; }`, which import line is valid: `import add from "./math.js"` or `import { add } from "./math.js"`?'
  a: import { add } from "./math.js"
  why: add is a named export, so importers must wrap its name in curly braces (optionally renaming with as); default import syntax requires export default.
  cite: mdn-modules
- id: javascript/asynchronous-javascript-and-modules/es-modules-and-testing-basics/qc-esm-strict
  q: Do top-level `const` bindings inside an ES module become properties on `window` or `globalThis`?
  a: No; each ES module has its own private module scope and runs in strict mode automatically.
  why: Top-level bindings do not attach to globalThis; they stay private to the module and are shared with other modules only when explicitly exported.
  cite: ecma-modules
```
