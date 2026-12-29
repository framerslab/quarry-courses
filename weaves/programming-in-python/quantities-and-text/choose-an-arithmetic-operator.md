---
id: fe4f1a50-1821-5753-aa4c-f564f3c27e2f
slug: choose-an-arithmetic-operator
title: Choose an arithmetic operator
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/quantities-and-text/choose-an-arithmetic-operator
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-python-313-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.1. Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
---

# Choose an arithmetic operator

## In plain words

A volunteer is measuring ribbon for four display frames. Each roll holds 6 meters. Here, `m` stands for meters. The volunteer lays out four rolls, adds a spare piece, cuts off some ribbon and shares what is left equally. Each frame needs the same length.

Read `4 * 6` as “four times six.” The `*` is an **operator**, a symbol that tells Python what calculation to do. Remember to name the action first. Look up its symbol in The rule below. [src:psf-python-313-numbers]

## Picture

```quarry-visual
caption: Follow the ribbon from four rolls to four equal pieces.
alt: Four 6 m rolls give 24 m. The spare 5 m brings it to 29 m. Cutting 9 m leaves 20 m. Dividing that among four frames gives 5 m per frame.
drawing:
  kind: stage_tiles
  params:
    stages:
    - - Four rolls
      - "4 × 6 → 24 m"
    - - Add the spare
      - + 5 m → 29 m
    - - Cut a piece
      - − 9 m → 20 m
    - - Share equally
      - ÷ 4 → 5 m
  alt: Four 6 m rolls give 24 m. The spare 5 m brings it to 29 m. Cutting 9 m leaves 20 m. Dividing that among four frames gives 5 m per frame.
```

![Four 6 m rolls give 24 m. The spare 5 m brings it to 29 m. Cutting 9 m leaves 20 m. Dividing that among four frames gives 5 m per frame.](./assets/diagrams/choose-an-arithmetic-operator-picture-1.svg)

## Why it works

Four rolls of the same length give you four groups of 6 m. Multiplication finds their total in one calculation. Adding the spare makes the total longer. Taking away the cut piece is subtraction, and it tells you how much ribbon is left.

Dividing the ribbon into equal shares gives you the length for one frame. Put all four shares end to end to check that they add up to the length you divided.

## The rule

Use `+` to add an amount, `-` to take an amount away, `*` to find the total of equal groups and `/` to share an amount equally. In `4 * 6`, the **operands** are `4` and `6`, the numbers that `*` works on. [src:psf-python-313-numbers]

Start with whole numbers such as `4` and `20`. To subtract, put the starting amount first and the amount you remove second. To divide, put the amount to share first and the number of shares second. The number to the right of `/` is the **divisor**. In this example, it counts the frames, so it must be at least one. [src:psf-python-313-numbers]

Python calls numbers such as `2.5` and `5.0` **floats**. In these examples, `/` gives a float even when the share is a whole number of meters. [src:psf-python-313-numbers]

## How to do it

1. Say what is happening. Are you adding a piece, taking one away, finding the total of equal groups or sharing equally?
2. Choose the operator for that action. Put it between the two numbers in the order described above.
3. To show the result, type `print` and put the calculation inside the parentheses `(` and `)`. Type the source lines below in a file in your editor. Save it as `ribbon.py` and run it with Python 3.13. You can also follow along on paper with the printed trace, which shows the results in order. [src:psf-python-313-numbers]

## Worked example

```quarry-example
- id: programming-in-python/quantities-and-text/choose-an-arithmetic-operator/display-ribbon
  title: Ribbon for four display frames
  code: |
    print(4 * 6)
    print(24 + 5)
    print(29 - 9)
    print(20 / 4)
  stdin: ""
  output: "24\n29\n20\n5.0\n"
  text: Save the code as `ribbon.py` and run the file in Python 3.13. The first three lines show whole meter counts. The last line shows the share as a float. Four shares of 5 m give the 20 m you divided.
```

## Trace

```quarry-trace
caption: Follow the ribbon lengths
columns:
- Action
- Calculation
- Output
rows:
- cells:
  - Count equal rolls
  - '`4 * 6`'
  - "24"
  text: Four groups of 6 m make 24 m.
- cells:
  - Add the spare
  - '`24 + 5`'
  - "29"
  text: The extra piece adds 5 m.
- cells:
  - Cut a piece
  - '`29 - 9`'
  - "20"
  text: The cut removes 9 m.
- cells:
  - Share equally
  - '`20 / 4`'
  - "5.0"
  text: Four pieces of 5 m recover the 20 m you divided.
```

## The trap

If you reach for the letter `x` when you mean “times,” type the asterisk `*`. That is Python’s multiplication sign. [src:psf-python-313-numbers]

Both numbers in `20 / 4` are whole numbers. The length per frame is exactly 5 m, and Python displays that result as `5.0`. The `.0` is part of how Python writes this float. [src:psf-python-313-numbers]

## Quick checks

```quarry-quick
- id: programming-in-python/quantities-and-text/choose-an-arithmetic-operator/ribbon-left-after-cut
  q: You have 18 m of ribbon and cut off 7 m. Which calculation gives the length left, and what is the result?
  a: Use `18 - 7`. There are 11 m left.
  why: Cutting takes part of the ribbon away, so use `-`.
  cite: psf-python-313-numbers
- id: programming-in-python/quantities-and-text/choose-an-arithmetic-operator/ribbon-for-six-signs
  q: Share 15 m of ribbon equally across six signs. What calculation would you put inside `print` in a new editor file? What would the program display?
  a: Type `print(15 / 6)`. The program uses no keyboard input and prints `2.5` on one line.
  why: Use `/` to share the total equally. Six lengths of 2.5 m give 15 m, the full length you started with.
  cite: psf-python-313-numbers
```
