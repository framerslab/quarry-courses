---
id: "09989de7-47a8-5516-bf2b-a63255020110"
slug: pass-an-argument
title: Pass an argument
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/functions/pass-an-argument
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-glossary-parameter
    publisher: Python Software Foundation
    title: 'Python 3.13 Glossary: parameter'
    url: https://docs.python.org/3.13/glossary.html#term-parameter
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-glossary-argument
    publisher: Python Software Foundation
    title: 'Python 3.13 Glossary: argument'
    url: https://docs.python.org/3.13/glossary.html#term-argument
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-calls
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.3.4 Calls
    url: https://docs.python.org/3.13/reference/expressions.html#calls
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Pass an argument

## In plain words

A printed invitation leaves a blank after the word Dear. The printer makes one design, and each copy gets a different name written into the blank.

A function can have blanks of its own. A **parameter** is a name written inside the parentheses of the `def` line. [src:psf-glossary-parameter] An **argument** is a value passed to a function in a call. It is written, or worked out from what is written, inside the call's parentheses. [src:psf-glossary-argument]

At a call, Python ties each parameter to an argument. With the calls in this unit the order decides: the first argument goes to the first parameter, the second to the second. [src:psf-calls] Inside the body, a parameter is used like any other name.

Remember one sentence: the parameter is the blank, and the argument is what fills it. To look them up, find parameter and argument in the glossary of the Python 3.13 documentation. [src:psf-glossary-parameter]

## Picture

```quarry-visual
caption: How the call label("pens", 3) fills the two parameters
alt: A table for the call label("pens", 3). The first position ties the parameter item to the argument "pens". The second position ties the parameter count to the argument 3. The first row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Position
    - Parameter
    - Argument
    rows:
    - - first
      - item
      - '"pens"'
    - - second
      - count
      - "3"
    focus:
    - 1
  alt: A table for the call label("pens", 3). The first position ties the parameter item to the argument "pens". The second position ties the parameter count to the argument 3. The first row is marked.
```

![A table for the call label("pens", 3). The first position ties the parameter item to the argument "pens". The second position ties the parameter count to the argument 3. The first row is marked.](./assets/diagrams/pass-an-argument-picture-1.svg)

## Why it works

One function can serve many values because the body is written with names, and each call says what the names hold this time. The line `greet("Ada")` runs the body with `name` holding `"Ada"`, and `greet("Sam")` runs the same body with `name` holding `"Sam"`. [src:psf-calls]

Python works out each argument before the call begins. In `label("cups", 2 + 2)` the addition is done first, and the parameter `count` receives `4`. [src:psf-calls]

A call has to supply an argument for each parameter of the functions in this unit. A call with too few stops the program with a TypeError. [src:psf-calls]

## The rule

A parameter is a name in the parentheses of a `def` line, and an argument is a value in the parentheses of a call. For the calls in this unit, Python works out the arguments, ties them to the parameters in order and then runs the body. For the functions defined in this unit, a call with fewer arguments than parameters stops with a TypeError. [src:psf-glossary-parameter] [src:psf-glossary-argument] [src:psf-calls]

## How to do it

1. Find the value in the body that should change from call to call.
2. Give that value a name and write the name inside the parentheses of the `def` line. For two values, write two names with a comma between them. [src:psf-glossary-parameter]
3. Use the names in the body where the values were.
4. In each call, write the values inside the parentheses in the same order as the names. [src:psf-calls]
5. Trace a call by writing each parameter with the argument it received, then running the body with those values.

## Worked example

```quarry-example
- id: programming-in-python/functions/pass-an-argument/welcome-two-guests
  title: Greet two guests with one function
  code: |
    def greet(name):
        print(f"Welcome, {name}")

    greet("Ada")
    greet("Sam")
  stdin: ""
  output: |
    Welcome, Ada
    Welcome, Sam
  text: Predict the two output lines first. Then save the code as `greet.py` and run the file. Each call ties the parameter `name` to its own argument. [src:psf-calls]
- id: programming-in-python/functions/pass-an-argument/label-in-order
  title: Pass two arguments in order
  code: |
    def label(item, count):
        print(f"{count} x {item}")

    label("pens", 3)
    label(3, "pens")
  stdin: ""
  output: "3 x pens\npens x 3\n"
  text: Predict the two output lines first. Then save the code as `label.py` and run the file. The second call gives the arguments in the other order, so `item` holds 3 and `count` holds the text. Python reports no error, and the label comes out the wrong way around. [src:psf-calls]
- id: programming-in-python/functions/pass-an-argument/missing-argument
  title: Leave an argument out
  code: |
    def greet(name):
        print(f"Welcome, {name}")

    greet()
  stdin: ""
  output: ""
  exception: TypeError
  text: Save the four lines as `missing.py` and run the file. The call supplies no argument for `name`, so Python stops with a TypeError before the body runs. [src:psf-calls]
```

## Trace

```quarry-trace
caption: Trace the call label("pens", 3) of the label program
columns:
- Instruction
- item
- count
- Output
rows:
- cells:
  - '`def label(item, count):`'
  - unset
  - unset
  - —
  text: 'The def line stores the body. The parameters hold nothing yet: they get values at a call. [src:psf-calls]'
- cells:
  - '`label("pens", 3)`'
  - '"pens"'
  - "3"
  - —
  text: The first argument goes to item and the second to count.
- cells:
  - '`print(f"{count} x {item}")`'
  - '"pens"'
  - "3"
  - "3 x pens"
  text: The body runs with those two values.
```

## The trap

Arguments in the wrong order are the quiet mistake. `label(3, "pens")` is a legal call, and the program displays `pens x 3`. Check each call against the order of the names in the `def` line. [src:psf-calls]

A second slip is to put quotation marks around a parameter's name in the body. Quotation marks make text, so `print("name")` displays the word name for every guest. [src:psf-text] Write the name without quotation marks, or inside the braces of an f-string, to use the value it holds.

## Quick checks

```quarry-quick
- id: programming-in-python/functions/pass-an-argument/cups-by-addition
  q: |-
    The label program defines `label(item, count)` as in the worked example. What does this call display?

    ~~~python
    label("cups", 2 + 2)
    ~~~
  a: It displays 4 x cups.
  why: Python works out 2 + 2 before the call, so count receives 4, and item receives the text cups.
  cite: psf-calls
- id: programming-in-python/functions/pass-an-argument/seat-and-row
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    def seat(row, number):
        print(f"Row {row}, seat {number}")

    seat(7, 2)
    seat(2, 7)
    ~~~
  a: It displays Row 7, seat 2 and then Row 2, seat 7.
  why: The first argument of each call goes to row and the second to number. The two calls give the same numbers in different orders.
  cite: psf-calls
```
