---
id: "1b78398a-ced5-539d-a924-00cd42eaccd9"
slug: error-handling-and-debugging
title: Error handling and debugging
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes/error-handling-and-debugging
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-errors
    publisher: Mozilla
    title: 'MDN Web Docs: Error'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
    accessed: "2026-12-09"
  - id: mdn-control-flow
    publisher: Mozilla
    title: 'MDN Web Docs: Control flow and error handling'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling
    accessed: "2026-12-09"
---

# Error handling and debugging

## In plain words

Error handling separates expected failures from uncaught exceptions by throwing `Error` instances and catching them in `try`/`catch`/`finally` blocks. Every built-in error (`TypeError`, `RangeError`, `SyntaxError`, `ReferenceError`) carries a `name`, `message`, and stack trace so code can inspect the failing line, handle expected failures, or rethrow unexpected faults. [src:mdn-errors] [src:mdn-control-flow]

Throw an `Error` subclass (never a bare string) so callers receive a stack trace and can distinguish error categories using `instanceof` or `err.name`. When wrapping a lower-level failure, attach the original error via `{ cause: err }` so root-cause details stay intact. [src:mdn-errors]

A `finally` block runs whether `try` finishes normally or throws into `catch`, making it the place for cleanup such as clearing a loading flag or releasing a lock. For debugging, read the top frame of the stack trace first, reproduce with the smallest input, and inspect state with breakpoints or focused `console.log` labels. [src:mdn-control-flow]

## Picture

```quarry-visual
caption: Control enters catch only when try throws, while finally runs before normal continuation or before a rethrown error propagates (unless finally overrides completion). [src:mdn-control-flow]
alt: 'Flowchart of try, catch, and finally: Run try block branches at Throws?. On No, control runs finally and continues. On Yes, control runs catch(err) and checks whether catch rethrows; handled errors run finally and continue, while rethrown errors run finally and propagate outward.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        T[Run try block] --> Q{Throws?}
        Q -->|No| F1[Run finally]
        F1 --> D((Continue))
        Q -->|Yes| C[Run catch err]
        C --> R{Rethrows?}
        R -->|No| F1
        R -->|Yes| F2[Run finally]
        F2 --> P((Propagate error))
    title: try / catch / finally flow
  alt: Top-down flowchart showing try branching on Throws? to catch on Yes or finally on No, with catch either running finally then continuing when handled or running finally then propagating when rethrown.
```

![Top-down flowchart showing try branching on Throws? to catch on Yes or finally on No, with catch either running finally then continuing when handled or running finally then propagating when rethrown.](./assets/diagrams/error-handling-and-debugging-picture-1.svg)

## Why it works

An empty or unfiltered `catch` block suppresses unexpected exceptions such as `TypeError` or `ReferenceError` alongside expected validation failures. Checking the error type inside `catch` handles anticipated failures locally while propagating unexpected errors to callers. [src:mdn-control-flow]

## The rule

Throw real `Error` objects (never bare strings), catch only errors you know how to handle, rethrow unexpected ones, and place cleanup that runs on both normal and error exits inside `finally`. [src:mdn-errors] [src:mdn-control-flow]

## How to do it

1. Validate untrusted inputs at function boundaries and throw `TypeError` or `RangeError` with a clear message.
2. Wrap only the specific operations that can legitimately fail (such as `JSON.parse` or input parsing) inside `try`.
3. Check `err instanceof RangeError` (or `err.name`) inside `catch` and rethrow (`throw err`) if the error is an unexpected bug.
4. Put cleanup that must always run inside `finally`, and read the first line and top stack frame of any uncaught error before editing code.

## Worked example

```quarry-example
- id: javascript/objects-arrays-and-prototypes/error-handling-and-debugging/try-catch-finally
  title: Throw a RangeError, catch it, and run finally cleanup
  code: |
    function parsePositive(text) {
      const value = Number(text);
      if (!Number.isFinite(value) || value <= 0) {
        throw new RangeError("Must be a positive number");
      }
      return value;
    }
    for (const input of ["12", "-3"]) {
      try {
        console.log("ok:", parsePositive(input));
      } catch (err) {
        if (!(err instanceof RangeError)) throw err;
        console.log(err.name, err.message);
      } finally {
        console.log("checked:", input);
      }
    }
  stdin: ""
  output: |
    ok: 12
    checked: 12
    RangeError Must be a positive number
    checked: -3
  text: 'For `"12"`, `try` logs `ok: 12`, skips `catch`, and runs `finally`. For `"-3"`, `parsePositive` throws a `RangeError`; `catch` verifies `err instanceof RangeError` (rethrowing any other error type), logs the name and message, and `finally` logs `checked: -3`. [src:mdn-errors] [src:mdn-control-flow]'
```

## Trace

```quarry-trace
caption: 'Trace inputs "12" and "-3" through a loop where parsePositive(text) returns Number(text) if finite and > 0 or throws RangeError, catch handles RangeError (rethrowing others), and finally logs checked: <input>. [src:mdn-errors] [src:mdn-control-flow]'
columns:
- input
- parsePositive
- catch runs?
- finally output
rows:
- cells:
  - '"12"'
  - returns 12
  - "No"
  - 'checked: 12'
  text: 'Number("12") is finite and greater than 0, so try logs ok: 12, skips catch, and runs finally. [src:mdn-control-flow]'
- cells:
  - '"-3"'
  - throws RangeError
  - Yes (matches instanceof RangeError; logs name and message)
  - 'checked: -3'
  text: 'Number("-3") is not > 0, so parsePositive throws RangeError; catch handles it and finally logs checked: -3. [src:mdn-errors] [src:mdn-control-flow]'
```

## The trap

Writing an empty `catch {}` block suppresses `TypeError` or `ReferenceError` exceptions and conceals the failing stack trace. Another trap is putting `return` inside `finally`: a `return` in `finally` overrides any `return` value or thrown exception from `try` or `catch`. [src:mdn-control-flow]

## Quick checks

```quarry-quick
- id: javascript/objects-arrays-and-prototypes/error-handling-and-debugging/qc-finally-runs
  q: If a `try` block executes `return 1;` and has a `finally` block that logs `"done"` (with no `return`), does `"done"` log?
  a: Yes, finally runs before the function returns 1.
  why: JavaScript always executes the finally block when leaving try, including before a return completes.
  cite: mdn-control-flow
- id: javascript/objects-arrays-and-prototypes/error-handling-and-debugging/qc-throw-error-object
  q: Why should you write `throw new Error("Bad input")` instead of `throw "Bad input"`?
  a: An Error object captures a stack trace and standard name/message fields, whereas a string has none.
  why: Built-in Error instances record where the failure occurred and work reliably with instanceof Error checks.
  cite: mdn-errors
```
