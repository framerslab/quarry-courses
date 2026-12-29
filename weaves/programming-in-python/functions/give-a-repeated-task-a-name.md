---
id: "1c85993f-7ba6-5ae9-9703-36d02850cc20"
slug: give-a-repeated-task-a-name
title: Give a repeated task a name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/functions/give-a-repeated-task-a-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-function-definitions
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.7 Function definitions
    url: https://docs.python.org/3.13/reference/compound_stmts.html#function-definitions
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-calls
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.3.4 Calls
    url: https://docs.python.org/3.13/reference/expressions.html#calls
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-name-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: NameError'
    url: https://docs.python.org/3.13/library/exceptions.html#NameError
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-coding-style
    publisher: Python Software Foundation
    title: 'Python 3.13 Tutorial, 4.10 Intermezzo: Coding Style'
    url: https://docs.python.org/3.13/tutorial/controlflow.html#intermezzo-coding-style
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-expression-statements
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.1 Expression statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#expression-statements
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Give a repeated task a name

## In plain words

A recipe card titled Tea sits in a kitchen drawer. Writing the card makes no tea. When someone says to make tea, the cook takes out the card and follows its steps, and the card is there again the next time.

A **function** is a block of lines with a name. A `def` line starts it: the word `def`, the function's name, a pair of parentheses and a colon. The indented lines under it are the function's **body**. [src:psf-defining-functions]

Defining a function does not run its body. The body runs when the defined function is **called**, and it runs again at every such call. [src:psf-function-definitions] In this lesson a call to one of your own functions is its name followed by an empty pair of parentheses, such as `show_banner()`. [src:psf-calls]

Remember one sentence: `def` writes the card, and a call follows it. To look it up, see section 4.8 of the Python 3.13 tutorial, on defining functions. [src:psf-defining-functions]

## Picture

```quarry-visual
caption: What each part of the banner program does
alt: A table of three parts of a program and what each does. The def line names the body. The body waits to be run. A call runs the body. The row for the call is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - What it does
    rows:
    - - def line
      - names the body
    - - body
      - waits to be run
    - - call
      - runs the body
    focus:
    - 3
  alt: A table of three parts of a program and what each does. The def line names the body. The body waits to be run. A call runs the body. The row for the call is marked.
```

![A table of three parts of a program and what each does. The def line names the body. The body waits to be run. A call runs the body. The row for the call is marked.](./assets/diagrams/give-a-repeated-task-a-name-picture-1.svg)

## Why it works

Python reads a file from the top. When it reaches a `def` line it stores the body under the function's name and moves on to the first line after the body. Nothing is displayed, because the body has not run. [src:psf-function-definitions]

At a call of a function that has been defined, Python goes to the stored body, runs its lines in order and then carries on from the place of the call. The banner program calls `show_banner` twice, so the three lines of its body run twice. [src:psf-function-definitions]

A name has to have a value before it is used. In a file where nothing else has defined `show_banner`, a call that runs before the `def` line stops the program with a NameError. [src:psf-name-error]

## The rule

A `def` line and its indented body define a function without running the body. The functions of this lesson have no parameters. Once such a function has been defined, a call, written as its name followed by an empty pair of parentheses, runs the body from its first line. When the body finishes, the program carries on from the place of the call. Each such call runs the body once. [src:psf-function-definitions] [src:psf-calls]

## How to do it

1. Find the lines that the program needs in more than one place.
2. Write `def`, a name that says what the lines do, an empty pair of parentheses and a colon. [src:psf-defining-functions]
3. Put the lines under the `def` line and indent them one more level, four spaces, keeping any deeper indentation they already have. [src:psf-coding-style]
4. Leave the indented block, and write the function's name with parentheses at each place where the lines should run. [src:psf-calls]
5. Trace the program: skip the body at the `def` line, and run the body at each call.

## Worked example

```quarry-example
- id: programming-in-python/functions/give-a-repeated-task-a-name/banner-twice
  title: Call one function twice
  code: |
    def show_banner():
        print("============")
        print("LOST AND FOUND")
        print("============")

    show_banner()
    print("Blue scarf")
    show_banner()
  stdin: ""
  output: |
    ============
    LOST AND FOUND
    ============
    Blue scarf
    ============
    LOST AND FOUND
    ============
  text: Predict the seven output lines first. Then save the code as `banner.py` and run the file, or follow the trace below. The body runs once for each call. [src:psf-function-definitions]
- id: programming-in-python/functions/give-a-repeated-task-a-name/call-before-def
  title: Call the function too early
  code: |
    show_banner()

    def show_banner():
        print("LOST AND FOUND")
  stdin: ""
  output: ""
  exception: NameError
  text: Save the four lines as `early.py` and run the file. The call is on line 1, above the def line, so Python does not know the name yet and stops with a NameError. [src:psf-name-error] Move the call below the function to repair the program.
```

## Trace

```quarry-trace
caption: Trace the banner program
columns:
- Instruction
- What Python does
- Output
rows:
- cells:
  - '`def show_banner():`'
  - Stores the three body lines under the name
  - —
  text: Nothing is displayed. Python moves to the first line after the body. [src:psf-function-definitions]
- cells:
  - '`show_banner()`'
  - Runs the body
  - the three banner lines
  text: The first call. The body's three print lines run in order.
- cells:
  - '`print("Blue scarf")`'
  - Runs
  - Blue scarf
  text: Python has come back from the call and carries on.
- cells:
  - '`show_banner()`'
  - Runs the body again
  - the three banner lines
  text: The second call runs the same three lines.
```

## The trap

The parentheses make the call. [src:psf-calls] On a line below the function's definition, the name alone, `show_banner` with no parentheses, does not call it. The file displays no banner and reports no error. [src:psf-expression-statements] Check for the parentheses when a function seems to do nothing.

The body belongs to the function only while it is indented. A print line at the margin, after the body, is not part of the function. It runs once, when Python reaches it, and not at each call. [src:psf-defining-functions]

## Quick checks

```quarry-quick
- id: programming-in-python/functions/give-a-repeated-task-a-name/chime-three-times
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    def chime():
        print("ding")

    print("start")
    chime()
    chime()
    print("end")
    ~~~
  a: It displays start, ding, ding and end, each on its own line.
  why: The def line displays nothing. The first print runs, then each call runs the body once, then the last print runs.
  cite: psf-function-definitions
- id: programming-in-python/functions/give-a-repeated-task-a-name/defined-never-called
  q: |-
    A file holds only these two lines. What does it display when it is run?

    ~~~python
    def hello():
        print("hello")
    ~~~
  a: It displays nothing.
  why: The file defines the function and never calls it. The body runs only at a call.
  cite: psf-function-definitions
```
