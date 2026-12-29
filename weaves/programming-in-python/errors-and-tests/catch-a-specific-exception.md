---
id: "2d26ba4f-f3dc-52c8-bffc-5a41587c7a4b"
slug: catch-a-specific-exception
title: Catch a specific exception
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/errors-and-tests/catch-a-specific-exception
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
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
  - id: psf-zero-division-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: ZeroDivisionError'
    url: https://docs.python.org/3.13/library/exceptions.html#ZeroDivisionError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: print'
    url: https://docs.python.org/3.13/library/functions.html#print
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Catch a specific exception

## In plain words

A ticket machine that gets a bent coin gives it back and asks again; it does not shut down.

A **try statement** lets a program answer an exception it expects. The lines under `try:` run first. If one of them raises the type named after `except`, the rest of the try lines are skipped, the lines under `except` run, and when they finish normally, the program goes on after the statement. If nothing is raised, the except lines are skipped. [src:psf-handling-exceptions]

Remember one sentence: name the exception you expect, and let an exception that does not match go on, to stop the program if nothing else handles it. To look it up, see section 8.3 of the Python 3.13 tutorial, on handling exceptions. [src:psf-handling-exceptions]

## Picture

```quarry-visual
caption: What the program prints for each reply [src:psf-handling-exceptions]
alt: 'A table of two replies. For 21, int(reply) gives 21, and the program prints 42, then Done. For ten, int(reply) raises a ValueError, and the program prints the message Not a whole number: ten, then Done once the except clause finishes normally. The row for ten is marked. [src:psf-handling-exceptions]'
drawing:
  kind: value_rows
  params:
    headings:
    - Reply
    - int(reply)
    - Prints
    rows:
    - - "21"
      - "21"
      - "42, Done"
    - - ten
      - ValueError
      - message, Done
    focus:
    - 2
  alt: 'A table of two replies. For 21, int(reply) gives 21, and the program prints 42, then Done. For ten, int(reply) raises a ValueError, and the program prints the message Not a whole number: ten, then Done once the except clause finishes normally. The row for ten is marked. [src:psf-handling-exceptions]'
```

![A table of two replies. For 21, int(reply) gives 21, and the program prints 42, then Done. For ten, int(reply) raises a ValueError, and the program prints the message Not a whole number: ten, then Done once the except clause finishes normally. The row for ten is marked.](./assets/diagrams/catch-a-specific-exception-picture-1.svg)

## Why it works

`int(reply)` raises a ValueError when the reply is not written as a whole number, such as `ten` or `7.5`. [src:psf-value-error] The except clause names ValueError, so it handles that case, and the line after the try statement still runs. [src:psf-handling-exceptions]

An exception that does not match the type the except clause names is not handled there. With no other handler, it stops the program with its message, as if there were no try statement. [src:psf-handling-exceptions]

A clause matches the type it names and any type derived from it, so a clause that names ValueError passes on an unrelated type such as ZeroDivisionError, while `Exception`, the base of the exceptions a program normally handles, matches almost all of them. The tutorial advises being as specific as possible with the types a program handles and letting unexpected exceptions propagate. [src:psf-handling-exceptions]

## The rule

In `try:` … `except T:`, the try clause runs first. If it raises an exception of type T, or of a type derived from T, the rest of the try clause is skipped, the except clause runs, and when it finishes normally, execution continues after the statement. If it raises no exception, the except clause is skipped. An exception that is neither a T nor of a type derived from T is not handled by that clause and stops the program if nothing else handles it. [src:psf-handling-exceptions]

## How to do it

1. Find the line that can fail, and the type it raises, by running it once with a bad input. [src:psf-exceptions-tutorial]
2. Put that line under `try:`. [src:psf-handling-exceptions] In this lesson the lines that need its result go there too; the tutorial also offers an else clause for such lines, which this unit does not use. [src:psf-handling-exceptions]
3. Write `except` with that type, and under it what the program does instead. [src:psf-handling-exceptions]
4. Keep the lines the try clause needs, such as reading the reply, before it, and put the lines that run in both cases after the try statement, back at the outer indentation.
5. Run it with a good input and with a bad one, and check both outputs.

## Worked example

```quarry-example
- id: programming-in-python/errors-and-tests/catch-a-specific-exception/a-bad-reply
  title: Handle a reply that is not a whole number
  code: |
    reply = input()
    try:
        count = int(reply)
        print(count * 2)
    except ValueError:
        print("Not a whole number:", reply)
    print("Done")
  stdin: |
    ten
  output: |
    Not a whole number: ten
    Done
  text: 'Save the code as `double.py`, run the file and type `ten`. The ValueError from `int` is handled: the `print` call in the except clause runs, and `Done` still prints. [src:psf-handling-exceptions] [src:psf-value-error] `print` with two arguments writes them with one space between and ends the line. [src:psf-print]'
- id: programming-in-python/errors-and-tests/catch-a-specific-exception/a-good-reply
  title: The same program with a whole number
  code: |
    reply = input()
    try:
        count = int(reply)
        print(count * 2)
    except ValueError:
        print("Not a whole number:", reply)
    print("Done")
  stdin: "21\n"
  output: "42\nDone\n"
  text: Run the file again and type `21`. Nothing is raised, so the except clause is skipped. [src:psf-handling-exceptions]
- id: programming-in-python/errors-and-tests/catch-a-specific-exception/another-type
  title: An exception the clause does not name
  code: |
    try:
        print(10 // 0)
    except ValueError:
        print("caught")
  stdin: ""
  output: ""
  exception: ZeroDivisionError
  text: Predict what happens first, then run the file. `10 // 0` raises a ZeroDivisionError, which the clause for ValueError does not handle, so the program stops. [src:psf-handling-exceptions] [src:psf-zero-division-error]
```

## Trace

```quarry-trace
caption: Trace the program when the reply is ten [src:psf-handling-exceptions]
columns:
- Line
- What happens
- Output
rows:
- cells:
  - '`reply = input()`'
  - reply is "ten"
  - —
  text: input() returns the reply as text. [src:psf-input]
- cells:
  - '`count = int(reply)`'
  - ValueError
  - —
  text: The text is not a whole number. [src:psf-value-error]
- cells:
  - '`print(count * 2)`'
  - skipped
  - —
  text: The rest of the try clause is skipped. [src:psf-handling-exceptions]
- cells:
  - '`print("Not a whole number:", reply)`'
  - runs
  - 'Not a whole number: ten'
  text: The except clause names ValueError, so it runs. [src:psf-handling-exceptions]
- cells:
  - '`print("Done")`'
  - runs
  - Done
  text: The program goes on after the try statement. [src:psf-handling-exceptions]
```

## The trap

An except clause that names `Exception` catches almost every exception, including a NameError from a misspelled name. A handler that prints a fixed message then prints it for a fault it was never meant to handle. Name the type you expect. [src:psf-handling-exceptions]

An exception of the named type raised in any line of the try clause, or in a function those lines call, reaches the handler unless something inside has already handled it, so with many lines under `try:`, a handler like the one here, whose message says the reply is not a whole number, prints that message whichever line raised the ValueError, including a line you did not expect to fail. [src:psf-handling-exceptions] Keep the try clause short: the line that can fail and the few lines that need its result.

## Quick checks

```quarry-quick
- id: programming-in-python/errors-and-tests/catch-a-specific-exception/predict-the-reply
  q: |-
    Predict what this program displays when the reply typed is `7.5`.

    ~~~python
    reply = input()
    try:
        count = int(reply)
        print(count * 2)
    except ValueError:
        print("Not a whole number:", reply)
    print("Done")
    ~~~
  a: 'It displays Not a whole number: 7.5, then Done, each on its own line.'
  why: int("7.5") raises a ValueError, because 7.5 is not written as a whole number. The except clause runs, then the line after the try statement.
  cite: psf-handling-exceptions
- id: programming-in-python/errors-and-tests/catch-a-specific-exception/which-clause
  q: 'Which clause handles the error from `int("ten")`: `except ZeroDivisionError:` or `except ValueError:`?'
  a: '`except ValueError:`.'
  why: int() given text that is not a whole number raises a ValueError. A clause handles the type it names and types derived from it, and ValueError is not derived from ZeroDivisionError.
  cite: psf-handling-exceptions
```
