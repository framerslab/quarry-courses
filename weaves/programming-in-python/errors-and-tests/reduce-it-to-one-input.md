---
id: "5aaf230b-56c5-5d42-953c-189da877b5a8"
slug: reduce-it-to-one-input
title: Reduce it to one input
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/errors-and-tests/reduce-it-to-one-input
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-exceptions-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.2 Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-zero-division-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Exceptions: ZeroDivisionError'
    url: https://docs.python.org/3.13/builtins/exceptions.html#ZeroDivisionError
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-value-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Exceptions: ValueError'
    url: https://docs.python.org/3.13/builtins/exceptions.html#ValueError
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: debugging-book-reducing
    publisher: Andreas Zeller
    title: The Debugging Book, Reducing Failure-Inducing Inputs
    url: https://www.debuggingbook.org/html/DeltaDebugger.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: uw-common-errors
    publisher: University of Washington, CSE 163
    title: Common Python Errors, Reading Errors
    url: https://courses.cs.washington.edu/courses/cse163/20sp/resources/common_errors.html#readingerrors
    accessed: "2026-12-25"
    license: All rights reserved
---

# Reduce it to one input

## In plain words

A mechanic who hears a rattle on a long drive tries one road at a time until one short stretch makes it every time.

This lesson studies a failing program the same way: find a **small input that still fails the same way**, one that no single removal can shrink without losing the failure, with the same exception at the same operation, or the same wrong answer. [src:debugging-book-reducing] In a program where each step prints one line when it finishes and nothing else prints, the lines before the stop show how many steps finished. [src:uw-common-errors] For a runtime error that nothing handles, the message after the traceback gives the exception's type and any detail, and the traceback shows where it happened. [src:psf-exceptions-tutorial]

Remember one sentence: keep the input that fails, drop the rest, and check that it still fails. The reduction steps are this course's own practice; how Python reports an exception is in section 8.2 of the Python 3.13 tutorial. [src:psf-exceptions-tutorial]

## Picture

```quarry-visual
caption: The calls of the loop, in order, until the program stops
alt: A table of the calls the loop makes. share(12, 4) gives 3. share(12, 2) gives 6. share(12, 0) stops the program with a ZeroDivisionError, a division by zero. share(12, 3) never runs. The row for share(12, 0) is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Result
    rows:
    - - share(12, 4)
      - "3"
    - - share(12, 2)
      - "6"
    - - share(12, 0)
      - division by 0
    - - share(12, 3)
      - never runs
    focus:
    - 3
  alt: A table of the calls the loop makes. share(12, 4) gives 3. share(12, 2) gives 6. share(12, 0) stops the program with a ZeroDivisionError, a division by zero. share(12, 3) never runs. The row for share(12, 0) is marked.
```

![A table of the calls the loop makes. share(12, 4) gives 3. share(12, 2) gives 6. share(12, 0) stops the program with a ZeroDivisionError, a division by zero. share(12, 3) never runs. The row for share(12, 0) is marked.](./assets/diagrams/reduce-it-to-one-input-picture-1.svg)

## Why it works

In this loop `print` writes each call's result, so each line of output belongs to a call that returned, and the call after the last line printed is the one that failed. `share(12, 4)` and `share(12, 2)` return 3 and 6, which `print` writes, and the next call, `share(12, 0)`, divides by zero.

`12 // 0` asks for a division by zero, and Python raises a ZeroDivisionError. [src:psf-zero-division-error] The traceback lists the source lines active at the stop: the call inside the loop and the division inside the function. [src:psf-exceptions-tutorial] [src:uw-common-errors]

A single call that fails is short enough to read in full, to show to someone else and, once the fault is fixed, to keep as a check.

## The rule

In this lesson, to reduce a failure is to find a small input that fails the same way and that no single removal of an input or a line can shrink: the same exception at the same operation, or the same wrong answer. [src:debugging-book-reducing] For a runtime error that nothing handles, the message after the traceback names the exception, and the traceback shows where it happened. [src:psf-exceptions-tutorial]

## How to do it

1. Write down how it fails. For a runtime error, that is its type, from the summary after the traceback. [src:psf-exceptions-tutorial] For a wrong answer, it is the wrong answer beside the right one. This lesson reduces runtime errors and wrong answers; for a SyntaxError, use the last lesson's steps.
2. Find the step that fails. For a runtime error, in a program where each step prints one line only after it finishes and nothing else prints, as the loop here does, and the traceback points inside those steps, it is the step after the last line of output, or the first step if nothing printed. Otherwise, the traceback shows the line where the runtime error happened. [src:psf-exceptions-tutorial] [src:uw-common-errors] For a wrong answer, start from the first value that differs from the hand answer and look at the steps that produced it.
3. Remove inputs or lines of code one at a time, keeping that step, and run the program after each removal.
4. If a removal makes the failure go away or change, put that input or line of code back and remove another. After each removal that keeps the failure, try the ones you put back again: in the smaller program one of them may not be needed.
5. When a loop is left running over one value, replace the loop with one call on that value, and run the program again to check that it fails the same way.
6. Stop when what is left still fails the same way, the same exception at the same operation or the same wrong answer, and removing any further input or line of code makes the failure go away or change; blank lines do not count. [src:debugging-book-reducing] Often that is one call; when the failure needs several steps, it is the shortest run of steps you found. That is the failing case to keep. In this lesson the case is `share(12, 0)`: 12 is kept from the program's own run, and a smaller total such as 0 fails the same way and would do as well. [src:psf-zero-division-error]

## Worked example

```quarry-example
- id: programming-in-python/errors-and-tests/reduce-it-to-one-input/stops-in-a-loop
  title: A loop that stops partway
  code: |
    def share(total, people):
        return total // people

    for people in [4, 2, 0, 3]:
        print(share(12, people))
  stdin: ""
  output: "3\n6\n"
  exception: ZeroDivisionError
  text: Predict the output first, then run the file. Two shares print, and the third call, with 0 people, stops the program before the value 3 is reached.
- id: programming-in-python/errors-and-tests/reduce-it-to-one-input/the-one-call
  title: The same failure from one call
  code: |
    def share(total, people):
        return total // people

    print(share(12, 0))
  stdin: ""
  output: ""
  exception: ZeroDivisionError
  text: Save the reduced program as `one.py` and run it. It fails with the same type, at the same division in `share`, as the loop, so this one call holds the fault.
```

## Trace

```quarry-trace
caption: Trace the loop until it stops
columns:
- people
- share(12, people)
- Output
rows:
- cells:
  - "4"
  - "12 // 4 = 3"
  - "3"
  text: The first call finishes.
- cells:
  - "2"
  - "12 // 2 = 6"
  - "6"
  text: The second call finishes.
- cells:
  - "0"
  - "12 // 0"
  - —
  text: Division by zero raises a ZeroDivisionError, which stops the program; this call prints nothing, after the 3 and 6 already printed. [src:psf-zero-division-error] [src:psf-handling-exceptions]
```

## The trap

Changing several things at once loses track of the cause. Remove one input or one line at a time, and run again after each change.

A smaller program that fails with a different type, or at a different line, may not be showing the same failure. [src:debugging-book-reducing] A SyntaxError after a removal means the removal broke the program itself, so put that line back. Keep the version that stops at the same operation as the original, here the division in `share`.

## Quick checks

```quarry-quick
- id: programming-in-python/errors-and-tests/reduce-it-to-one-input/how-far
  q: |-
    Predict what this program displays and how it ends. The program reads no input.

    ~~~python
    def share(total, people):
        return total // people

    for people in [3, 1, 0, 2]:
        print(share(9, people))
    ~~~
  a: It displays 3 and 9, each on its own line, then stops with a ZeroDivisionError.
  why: "9 // 3 is 3 and 9 // 1 is 9. 9 // 0 divides by zero, so the program stops and the value 2 is never used."
  cite: psf-zero-division-error
- id: programming-in-python/errors-and-tests/reduce-it-to-one-input/keep-the-short-one
  q: A program reads 200 prices and stops with a ValueError at the line `cents = int(text)`, while converting the text `4.50`. Does `int("4.50")` on its own fail the same way?
  a: 'Yes: it raises a ValueError at the same conversion, so this one line can stand in for the 200 prices.'
  why: '`"4.50"` is text, the right type for int(), but not a whole number, and int() raises a ValueError for such a value.'
  cite: psf-value-error
```
