---
id: fe4a2e02-c59b-576d-b2db-1d1d7996595b
slug: group-a-calculation
title: Group a calculation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/quantities-and-text/group-a-calculation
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
    title: An Informal Introduction to Python, 3.1.1. Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
---

# Group a calculation

## In plain words

Four supply kits sit on a table. Each kit needs six clips and three rings. How many pieces do you need for all four kits?

When you calculate with numbers in Python, `+` means add and `*` means multiply. The curved marks `(` and `)` are called parentheses. Read `(6 + 3) * 4` as “six clips plus three rings for one kit, four times.” Remember to put parentheses around the counts that go together. [src:psf-python-313-numbers]

## Picture

```quarry-visual
caption: The parentheses group the contents of one kit.
alt: Four kit trays each contain six filled marks for clips and three open marks for rings. That is nine marks per kit and 36 marks in all.
drawing:
  kind: grouped_marks
  params:
    groups: 4
    solid: 6
    open: 3
    loose: 0
    label: Kits
  alt: Four kit trays each contain six filled marks for clips and three open marks for rings. That is nine marks per kit and 36 marks in all.
```

![Four kit trays each contain six filled marks for clips and three open marks for rings. That is nine marks per kit and 36 marks in all.](./assets/diagrams/group-a-calculation-picture-1.svg)

## Why it works

You need the same set of pieces for each kit. Add six clips and three rings to get nine pieces for one kit. Multiplying that nine by four counts one set of pieces for each of the four kits.

## The rule

When parentheses group an addition, do the addition inside them before multiplying by the number outside. In a calculation with addition and multiplication and no grouping parentheses, Python does the multiplication first. [src:psf-python-313-numbers]

## How to do it

1. Write `6 + 3` to count the pieces for one kit.
2. Put parentheses around that addition to get `(6 + 3)`.
3. Put `* 4` after the group to count four kits. [src:psf-python-313-numbers]

## Worked example

```quarry-example
- id: programming-in-python/quantities-and-text/group-a-calculation/supply-kit-total
  title: Count the pieces in four kits
  code: |
    print((6 + 3) * 4)
    print(6 + 3 * 4)
  stdin: ""
  output: "36\n18\n"
  text: Type both lines into an editor and run the file with Python 3.13. The first line counts all parts of all four kits. The second counts the clips once and the rings four times.
```

## Trace

```quarry-trace
caption: Compare how the two expressions group the supplies
columns:
- Expression
- First value
- Output
rows:
- cells:
  - '`(6 + 3) * 4`'
  - '`6 + 3 = 9`'
  - "36"
  text: Make a kit, then count four kits. Separately, 24 clips plus 12 rings also give 36.
- cells:
  - '`6 + 3 * 4`'
  - '`3 * 4 = 12`'
  - "18"
  text: Without the parentheses, multiply the rings first and count the clips once.
```

## The trap

Reading `6 + 3 * 4` strictly from left to right would give 36. Python does `3 * 4` first, which counts 12 rings, then adds six clips once, for 18 pieces. To count six clips in every kit, group the two counts as `(6 + 3) * 4`. [src:psf-python-313-numbers]

## Quick checks

```quarry-quick
- id: programming-in-python/quantities-and-text/group-a-calculation/supply-kit-ungrouped
  q: In 6 + 3 * 4, how many clips and how many rings does Python count?
  a: "6 clips and 12 rings, for 18 pieces."
  why: Python multiplies 3 * 4 first, then adds the six clips once.
  cite: psf-python-313-numbers
- id: programming-in-python/quantities-and-text/group-a-calculation/party-bag-transfer
  q: Three party bags each get seven cards and two stickers. Write a calculation with 3 first and parentheses around the two counts for one bag. How many pieces go in all three bags?
  a: "3 * (7 + 2) gives 27 pieces."
  why: Each bag gets nine pieces. Counting separately also gives 21 cards and 6 stickers, which add up to 27.
  cite: psf-python-313-numbers
```
