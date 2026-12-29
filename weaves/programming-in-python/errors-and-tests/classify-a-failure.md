---
id: cd9dbe2c-9bbd-53e8-ac61-787a816a81e1
slug: classify-a-failure
title: Classify a failure
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/errors-and-tests/classify-a-failure
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-syntax-errors
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.1 Syntax Errors
    url: https://docs.python.org/3.13/tutorial/errors.html#syntax-errors
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-exceptions-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.2 Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-value-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: ValueError'
    url: https://docs.python.org/3.13/library/exceptions.html#ValueError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-operator-precedence
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.17 Operator precedence
    url: https://docs.python.org/3.13/reference/expressions.html#operator-precedence
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-indentation-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: IndentationError'
    url: https://docs.python.org/3.13/library/exceptions.html#IndentationError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-program-structure
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 4.1 Structure of a program
    url: https://docs.python.org/3.13/reference/executionmodel.html#structure-of-a-program
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-syntax-error-class
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: SyntaxError'
    url: https://docs.python.org/3.13/library/exceptions.html#SyntaxError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Classify a failure

## In plain words

A car that will not start, a car that stalls on the road and a car that drives to the wrong town have different faults, and each is looked for in a different place.

This lesson sorts a program's failures into three kinds. A **syntax error** is code Python cannot read, such as a missing comma or an `if` line with no indented block under it, and the program stops before any line runs; an IndentationError is one kind of syntax error. [src:psf-syntax-errors] [src:psf-program-structure] [src:psf-indentation-error] A SyntaxError is an exception too, raised when the parser meets code it cannot read. [src:psf-syntax-error-class] A **runtime error** is an exception raised while the program runs; one that nothing handles stops the program at one line, and after the traceback, the message gives its type, such as `ValueError`, then any detail. [src:psf-exceptions-tutorial] A **wrong result** is a run that ends with no error message but prints a wrong answer.

Remember one sentence: no line ran, one line stopped it, or the answer is wrong with no message. To look it up, see sections 8.1 and 8.2 of the Python 3.13 tutorial, on errors and exceptions. [src:psf-syntax-errors] [src:psf-exceptions-tutorial]

## Picture

```quarry-visual
caption: This lesson's three kinds of failure, with the clue for each [src:psf-syntax-errors] [src:psf-exceptions-tutorial]
alt: A table of three kinds of failure. A syntax error shows before the first line runs, and its clue is SyntaxError or a kind of it, such as IndentationError. A runtime error that nothing handles shows at one line while the program runs, and after the traceback the message gives its type. A wrong result shows in the output, with no message. The exception row is marked. [src:psf-syntax-errors] [src:psf-indentation-error] [src:psf-exceptions-tutorial]
drawing:
  kind: value_rows
  params:
    headings:
    - Kind
    - Shows
    - Clue
    rows:
    - - syntax error
      - before line 1
      - SyntaxError etc
    - - runtime error
      - at one line
      - its type named
    - - wrong result
      - in the output
      - no message
    focus:
    - 2
  alt: A table of three kinds of failure. A syntax error shows before the first line runs, and its clue is SyntaxError or a kind of it, such as IndentationError. A runtime error that nothing handles shows at one line while the program runs, and after the traceback the message gives its type. A wrong result shows in the output, with no message. The exception row is marked. [src:psf-syntax-errors] [src:psf-indentation-error] [src:psf-exceptions-tutorial]
```

![A table of three kinds of failure. A syntax error shows before the first line runs, and its clue is SyntaxError or a kind of it, such as IndentationError. A runtime error that nothing handles shows at one line while the program runs, and after the traceback the message gives its type. A wrong result shows in the output, with no message. The exception row is marked.](./assets/diagrams/classify-a-failure-picture-1.svg)

## Why it works

A script file is one code block, executed as a unit, so a part Python cannot read stops all of it: even a `print` above the bad line prints nothing. [src:psf-program-structure] [src:psf-syntax-errors] The message gives the line's number, and often repeats the line with arrows where the error was found, which is not always the place to fix. [src:psf-syntax-errors]

A runtime error comes from a line that reads correctly but cannot be carried out, such as `int("ten")`. The output of the lines that ran before it stays in the output. Once an exception that nothing handles stops the program, no later line runs. [src:psf-handling-exceptions] `int("ten")` raises a ValueError: the argument is text, the right type, but not a whole number. [src:psf-value-error]

A wrong result gives Python nothing to stop for. Comparing the output with an answer worked out by hand, or with a check that states it as the last two lessons of this unit do, is the plain way to find it.

## The rule

A syntax error stops a program before any line runs and is reported as SyntaxError or one of its kinds, such as IndentationError. [src:psf-syntax-errors] [src:psf-indentation-error] [src:psf-program-structure] A runtime error that nothing handles stops the program at the line where it happens, and after the traceback the message gives the exception's type. [src:psf-exceptions-tutorial] [src:psf-handling-exceptions] A run that ends with no error message but prints a wrong answer has a fault Python does not report.

## How to do it

1. Run the program and note whether it ended with a message, and whether any output came before it.
2. If the message names SyntaxError or one of its kinds, such as IndentationError, no line of the file ran: look at the line it shows and the line before it. [src:psf-syntax-errors] [src:psf-indentation-error] [src:psf-program-structure]
3. If the message names another type, it is a runtime error, even when it stops the first line before any output: read the summary after the traceback, the type and then any detail. [src:psf-exceptions-tutorial]
4. If the program ended with no message, work out the answer by hand and compare it with the output.
5. Write down the kind of failure before changing any code.

## Worked example

```quarry-example
- id: programming-in-python/errors-and-tests/classify-a-failure/no-line-runs
  title: A line Python cannot read
  code: |
    print("Start")
    print("Total:" 5)
  stdin: ""
  output: ""
  exception: SyntaxError
  text: 'Save the two lines as `start.py` and run the file. Nothing prints, not even `Start`: the second line lacks a comma between its two values, so Python stops before running any line of the file. [src:psf-syntax-errors] [src:psf-program-structure]'
- id: programming-in-python/errors-and-tests/classify-a-failure/one-line-stops-it
  title: A line that cannot be carried out
  code: |
    print("Start")
    count = int("ten")
    print(count)
  stdin: ""
  output: |
    Start
  exception: ValueError
  text: Predict the output first, then run the file. `Start` prints, then `int("ten")` stops the program with a ValueError, and the last line never runs. [src:psf-exceptions-tutorial] [src:psf-value-error]
- id: programming-in-python/errors-and-tests/classify-a-failure/every-line-runs
  title: A wrong answer with no message
  code: |
    a = 4
    b = 6
    print(a + b / 2)
  stdin: ""
  output: "7.0\n"
  text: 'The program should print the average of 4 and 6, which is 5.0. Run the file: it prints 7.0 and ends with no message, because `/` binds more tightly than `+`, so the division happens before the addition. `(a + b) / 2` gives 5.0. [src:psf-operator-precedence]'
```

## Trace

```quarry-trace
caption: Trace the program that stops at one line [src:psf-exceptions-tutorial]
columns:
- Line
- What happens
- Output
rows:
- cells:
  - '`print("Start")`'
  - runs
  - Start
  text: The first line runs as usual.
- cells:
  - '`count = int("ten")`'
  - ValueError
  - —
  text: The text is not a whole number, so the program stops here. [src:psf-value-error]
- cells:
  - '`print(count)`'
  - never runs
  - —
  text: Lines after the exception do not run. [src:psf-exceptions-tutorial]
```

## The trap

The arrows of a syntax error point where Python noticed the problem, which is not always the place to fix: in the tutorial's example they point at `print()`, and the missing colon comes right before it. Check the text before the arrows, and the line above. [src:psf-syntax-errors]

A program that ends with no message is not shown to be right. Check one answer by hand before trusting it.

## Quick checks

```quarry-quick
- id: programming-in-python/errors-and-tests/classify-a-failure/name-the-kind
  q: 'A program prints three lines and then stops with the message `NameError: name ''totl'' is not defined`. Which kind of failure is it?'
  a: 'A runtime error: an exception raised while the program runs.'
  why: 'The program printed three lines before it stopped, so it had started running, and the message gives the type, NameError, after the traceback: an exception raised while the program runs.'
  cite: psf-exceptions-tutorial
- id: programming-in-python/errors-and-tests/classify-a-failure/silent-fault
  q: A program should print the area of a rectangle 3 wide and 4 long. It prints 7 and ends with no message. Which kind of failure is it?
  a: 'A wrong result: there is no error message, and the answer is not 12.'
  why: An exception that nothing handles ends the run with an error message; this run printed none, and its answer, 7, is not 12. 7 is what 3 + 4 gives, so a likely cause is that the sides were added instead of multiplied.
  cite: psf-handling-exceptions
```
