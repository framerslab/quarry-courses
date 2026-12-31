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
  - id: mdn-import
    publisher: Mozilla
    title: 'MDN Web Docs: import'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-var
    publisher: Mozilla
    title: 'MDN Web Docs: var'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: google-ts-style
    publisher: Google
    title: Google TypeScript Style Guide
    url: https://google.github.io/styleguide/tsguide.html#exports
    accessed: "2026-12-24"
    license: CC BY 3.0
    section: Exports
  - id: mostly-adequate-pure
    publisher: MostlyAdequate
    title: 'mostly-adequate-guide, Chapter 03: Pure Happiness with Pure Functions'
    url: https://mostly-adequate.gitbook.io/mostly-adequate-guide/ch03
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: redux-reducers
    publisher: Redux
    title: 'Redux Fundamentals, Part 3: State, Actions, and Reducers'
    url: https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers#rules-of-reducers
    accessed: "2026-12-24"
    license: All rights reserved
    section: Rules of Reducers
  - id: webdev-what-testing-is
    publisher: Google
    title: 'web.dev: What testing is'
    url: https://web.dev/learn/testing/get-started/what-testing-is
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: webdev-test-cases
    publisher: Google
    title: 'web.dev: Defining test cases and priorities'
    url: https://web.dev/articles/ta-test-cases
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: node-assert
    publisher: OpenJS Foundation
    title: 'Node.js Documentation: Assert'
    url: https://nodejs.org/api/assert.html#assertthrowsfn-error-message
    accessed: "2026-12-24"
    license: All rights reserved
    section: assert.throws()
---

# ES modules and testing basics

## In plain words

ECMAScript modules (ESM) organize JavaScript into isolated files that share values explicitly through static `export` and `import` declarations and always run in strict mode. [src:mdn-modules] [src:mdn-import] Separating pure calculation modules from browser or I/O code allows unit tests to invoke each exported function directly with fixed inputs and check its return values or thrown errors. [src:mostly-adequate-pure] [src:node-assert]

Named exports (`export function applyDiscount(...) {}` imported as `import { applyDiscount } from "./pricing.js"`) declare explicit bindings across files, while a module may also expose at most one default export (`export default ...`). [src:mdn-modules] Top-level variables never attach to the global object; they stay private to their module and are shared across modules only when explicitly exported. [src:mdn-modules] [src:mdn-var]

The simplest unit test calls one function with a known input and asserts that the actual return value equals the expected result (or throws the expected error on invalid input). [src:webdev-what-testing-is] [src:node-assert] A pure function maps given inputs to outputs without changing or depending on outside state such as the DOM, the clock, or the network. [src:mostly-adequate-pure] [src:redux-reducers]

## Picture

```quarry-visual
caption: Both the application entry and unit tests import the same pure exported module.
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

Two files can each declare a `total` at the top level without a clash, because modules do not share one scope. When the logic sits in pure functions, a test can check it without a page or a real server. [src:mdn-modules] [src:mostly-adequate-pure]

## The rule

Prefer named exports (`export function ...`) [src:google-ts-style], keep core logic in pure functions separate from DOM or network calls [src:mostly-adequate-pure], and cover normal cases, boundaries, and invalid inputs in unit tests. [src:webdev-test-cases]

## How to do it

1. Place pure calculation helpers in their own module file (for example `pricing.js`) and expose them with `export function ...`.
2. Import them by relative path with the file extension, as in `import { applyDiscount } from "./pricing.js";`. In a page that a web server sends, load the importing file with `<script type="module">`; a page opened straight from disk cannot load it. In Node.js, set `"type": "module"` in `package.json`, or name both files `.mjs` and import `"./pricing.mjs"`. [src:mdn-modules]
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
  text: This single-file runnable snippet defines `applyDiscount` and its assertions together so it runs standalone; in a multi-file ES module project, `pricing.js` declares `export function applyDiscount` and `pricing.test.js` loads it with `import { applyDiscount } from "./pricing.js"`. [src:mdn-modules] `applyDiscount` touches no global state, DOM, or clock. Testing `0%` checks a lower boundary, testing `333` cents at `50%` checks half-cent rounding (`166.5 -> 167`), and `assertThrows` checks that an out-of-range percentage (`150`) throws `RangeError`.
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
  text: 'Standard discount case: 1000 * 85 / 100 = 850.'
- cells:
  - "0% keeps price"
  - (1000, 0)
  - "1000"
  - "1000 (PASS)"
  text: 'Lower boundary check: 0% discount returns 1000 unchanged.'
- cells:
  - rounds half-cent
  - (333, 50)
  - "167"
  - "167 (PASS)"
  text: Checks that Math.round(166.5) produces 167 integer cents.
- cells:
  - rejects >100%
  - (1000, 150)
  - throws RangeError
  - RangeError (PASS)
  text: Invalid percentage above 100 triggers the RangeError guard.
```

## The trap

Without a bundler, omitting the `.js` extension (`import { applyDiscount } from "./pricing"`) fails in native Node.js ESM, and in browsers too unless the server is set up to answer the extensionless address. [src:mdn-import] In addition, ES module imports are live read-only bindings, so reassigning an imported name throws a `TypeError`. [src:mdn-import]

## Quick checks

```quarry-quick
- id: javascript/asynchronous-javascript-and-modules/es-modules-and-testing-basics/qc-named-vs-default
  q: 'If `math.js` contains `export function add(a, b) { return a + b; }`, which import line is valid: `import add from "./math.js"` or `import { add } from "./math.js"`?'
  a: import { add } from "./math.js"
  why: add is a named export, so importing it by that name needs curly braces, with as if you want to rename it. Default import syntax needs a default export.
  cite: mdn-modules
- id: javascript/asynchronous-javascript-and-modules/es-modules-and-testing-basics/qc-esm-strict
  q: Do top-level `const` bindings inside an ES module become properties on `window` or `globalThis`?
  a: No; each ES module has its own private module scope and runs in strict mode automatically.
  why: In a classic script, a top-level `var` becomes a property of the global object. In a module, even `var` does not.
  cite: mdn-modules
```
