---
id: e7cb6961-140a-58df-8be2-a47c5d2e99fe
slug: read-a-for-loop
title: Read a for loop
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/repeated-work/read-a-for-loop
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-for-statements
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.2 for Statements
    url: https://docs.python.org/3.13/tutorial/controlflow.html#for-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-for-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.3 The for statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-for-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-first-steps
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Read a for loop

## In plain words

A ticket checker at a gate takes the tickets of the people in line one at a time, from the front, and does the same check on each. When the line is empty, the checker stops.

A **for loop** works through the items of a sequence in the same way. It runs its indented **body** once for each item, in the order the items appear. A string is a sequence of characters, so a for loop over a string runs its body once for each character. [src:psf-for-statements]

Before each pass, the name after `for`, the **loop name**, is given the next item. The body can use that name to work with the current item. [src:psf-for-reference]

A `break`, taught in the last lesson of this unit, can end a loop sooner. [src:psf-for-reference]

Remember one sentence: a for loop gives its name each item in turn and runs the body once for each, unless a `break` ends it sooner. To look it up, see section 4.2 of the Python 3.13 tutorial, on for statements. [src:psf-for-statements]

## Picture

```quarry-visual
caption: The three passes of the loop over the string MAP [src:psf-for-reference]
alt: A table of the three passes of a for loop over the string MAP. On pass 1 the name letter holds M and the body displays M. On pass 2 it holds A and the body displays A. On pass 3 it holds P and the body displays P. These are the passes of the first worked example. The first row is marked. [src:psf-for-reference]
drawing:
  kind: value_rows
  params:
    headings:
    - Pass
    - letter holds
    - Displayed
    rows:
    - - "1"
      - M
      - M
    - - "2"
      - A
      - A
    - - "3"
      - P
      - P
    focus:
    - 1
  alt: A table of the three passes of a for loop over the string MAP. On pass 1 the name letter holds M and the body displays M. On pass 2 it holds A and the body displays A. On pass 3 it holds P and the body displays P. These are the passes of the first worked example. The first row is marked. [src:psf-for-reference]
```

![A table of the three passes of a for loop over the string MAP. On pass 1 the name letter holds M and the body displays M. On pass 2 it holds A and the body displays A. On pass 3 it holds P and the body displays P. These are the passes of the first worked example. The first row is marked.](./assets/diagrams/read-a-for-loop-picture-1.svg)

## Why it works

Python works out the sequence once, at the `for` line. It then gives the loop name the first item and runs the body. When the body reaches its end, the loop name gets the next item and the body runs again. When there is no next item, the loop ends and Python carries on with the first line after the body. [src:psf-for-reference]

The body is the block of lines indented under the `for` line. The lines directly in it share one indentation; a block inside it, such as an `if` block, is indented further. The first line after the body, indented no further than the `for` line, is not part of the loop. In the programs of this unit it runs once, when the loop has ended. [src:psf-first-steps]

A sequence with no items gives no passes. A for loop over the empty string `""` never runs its body, and the loop name is not given a value by the loop. [src:psf-for-reference]

## The rule

A for loop over a sequence runs its indented body once for each item, in order, unless a `break` ends it sooner. Before each pass, the name after `for` is given the next item. When the items run out, the program carries on with the first line after the body. An empty sequence gives no passes. [src:psf-for-statements] [src:psf-for-reference]

## How to do it

1. Find the sequence after `in` and write its items in order. A string gives one item for each character. [src:psf-for-statements]
2. Find the body: the lines indented under the `for` line. [src:psf-first-steps]
3. For each item, write the loop name's value, then run the body's lines in order with that value. [src:psf-for-reference]
4. After the last pass, move to the first line after the body. In this unit's programs that is the next line indented no further than the `for` line. [src:psf-for-reference]
5. Count the passes: one for each item, unless a `break` ends the loop sooner. Check that the output holds what the body displays once for each pass. [src:psf-for-statements]

## Worked example

```quarry-example
- id: programming-in-python/repeated-work/read-a-for-loop/letters-of-map
  title: Display each character of a string
  code: |
    for letter in "MAP":
        print(letter)
    print("done")
  stdin: ""
  output: |
    M
    A
    P
    done
  text: Predict the four output lines first. Then save the code as `letters.py` and run the file, or follow the trace below. The body runs once for each of the three characters, and `done` is displayed once, after the loop. [src:psf-for-statements]
- id: programming-in-python/repeated-work/read-a-for-loop/two-line-body
  title: A body of two lines
  code: |
    for letter in "ab":
        print(letter)
        print("-")
    print("end")
  stdin: ""
  output: |
    a
    -
    b
    -
    end
  text: Both print lines are indented, so both belong to the body and both run on each pass. The last line is at the margin, so it runs once. [src:psf-first-steps]
```

## Trace

```quarry-trace
caption: Trace the loop over the string MAP [src:psf-for-reference]
columns:
- Step
- letter
- Output
rows:
- cells:
  - Pass 1
  - M
  - M
  text: The loop name gets the first character, and the body displays it. [src:psf-for-reference]
- cells:
  - Pass 2
  - A
  - A
  text: The loop name gets the next character, and the body runs again. [src:psf-for-reference]
- cells:
  - Pass 3
  - P
  - P
  text: The last character. After this pass there is no next item. [src:psf-for-reference]
- cells:
  - '`print("done")`'
  - P
  - done
  text: The loop has ended. The line at the margin runs once. [src:psf-for-reference]
```

## The trap

A line meant to run once can slip into the body. If `print("done")` were indented under the `for` line, it would run on every pass and the output would hold done three times. Check the indentation of each line below a `for` line. [src:psf-first-steps]

The loop name keeps its last value after the loop ends. After the loop over `"MAP"`, `letter` still holds `P`. [src:psf-for-reference] Use the loop name inside the body, where it holds the current item.

## Quick checks

```quarry-quick
- id: programming-in-python/repeated-work/read-a-for-loop/print-each-twice
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    for c in "hi":
        print(c)
        print(c)
    ~~~
  a: It displays h, h, i and i, each on its own line.
  why: The string has two characters, so the body runs twice. Both print lines are in the body, so each pass displays its character twice.
  cite: psf-for-statements
- id: programming-in-python/repeated-work/read-a-for-loop/empty-string
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    word = ""
    for ch in word:
        print("x")
    print("after")
    ~~~
  a: It displays only after.
  why: The empty string has no characters, so the loop makes no passes and its body never runs. The last line is at the margin and runs once.
  cite: psf-for-reference
```
