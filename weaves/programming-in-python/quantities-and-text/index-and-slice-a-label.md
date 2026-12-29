---
id: fe37a6f2-3f08-5380-8739-60d1b9433e01
slug: index-and-slice-a-label
title: Index and slice a label
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/quantities-and-text/index-and-slice-a-label
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: python-313-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2. Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
---

# Index and slice a label

## In plain words

A shelf label reads `RACK27`. To copy it onto a stock card, write from left to right and fit each letter or digit into its own box. Use the box numbers to read back one letter or digit, or several in a row.

Each letter or digit on the label is a **character**. Python calls a piece of text a **string**. Write `"RACK27"` with double quotes to tell Python 3.13 that it is text. [src:python-313-text]

The marks `[` and `]` are **square brackets**. They go after the name for the text and hold the numbers that tell Python what to pick. The `:` mark is a **colon**. Between two numbers in the brackets, read it as “start at the first number and stop before the second.” [src:python-313-text]

An **index** is a position number. Remember that Python starts at 0 on the left. Look up where to put the numbers and the colon in The rule. [src:python-313-text]

## Picture

```quarry-visual
caption: Read the shelf tag from index 2 up to the stop at index 5.
alt: Six tiles read R, A, C, K, 2, 7. Their indexes are 0 through 5. The shaded slice covers C, K and 2. A stop line sits before the 7, at index 5.
drawing:
  kind: indexed_tiles
  params:
    letters: RACK27
    start: 2
    stop: 5
  alt: Six tiles read R, A, C, K, 2, 7. Their indexes are 0 through 5. The shaded slice covers C, K and 2. A stop line sits before the 7, at index 5.
```

![Six tiles read R, A, C, K, 2, 7. Their indexes are 0 through 5. The shaded slice covers C, K and 2. A stop line sits before the 7, at index 5.](./assets/diagrams/index-and-slice-a-label-picture-1.svg)

## Why it works

One number inside square brackets picks the character in that box as a string with one character. Two numbers separated by a colon pick a **slice**, a piece of the string. For the slices here, start at the box named by the first number. If the second number names a box, stop immediately before it. If it equals the character count, stop at the right edge of the last box. The slice is text, even if it contains only digits. [src:python-313-text]

## The rule

With `label` as the name of the string, `label[1]` picks the character at index 1. In `label[2:5]`, 2 is the **start** and 5 is the **stop**. That takes positions 2, 3, and 4. When the start is smaller than the stop and both numbers are in the range from zero through the total number of characters, subtract the start from the stop to get the slice’s character count. [src:python-313-text]

## How to do it

1. Number the boxes from left to right, starting at 0.
2. Give the text the name `label` on the first line. The equals sign `=` tells Python to use the name on the left for the text on the right.
3. After `label`, put the position in square brackets for one character. For a slice, put the start and stop in the brackets with a colon between them.
4. To display the result, put your selection inside the parentheses of `print()`. The text `print()` displays is the **output**. For these labels, `print()` displays the text without the surrounding quotes.
5. In a text editor, type the three nonblank lines under **Code** in the worked example. Keep the blank line and start each line at the left edge. Run the file with Python 3.13. If you use the Python shell, where you can run one line at a time, type each nonblank source line after the `>>>` shown on screen and press Enter. [src:python-313-text]

## Worked example

```quarry-example
- id: programming-in-python/quantities-and-text/index-and-slice-a-label/rack27-index-and-slice
  title: Read the shelf tag
  code: |
    label = "RACK27"

    print(label[1])
    print(label[2:5])
  stdin: ""
  output: |
    A
    CK2
  text: Type the program in an editor and keep the blank line. Run the file. To check the slice on paper, cover RA before the start and 7 after the stop. The uncovered characters read CK2.
```

## Trace

```quarry-trace
caption: Trace the two printed readings
columns:
- Instruction
- Output
rows:
- cells:
  - '`label = "RACK27"`'
  - —
  text: Give the whole tag the name label.
- cells:
  - '`print(label[1])`'
  - A
  text: Index 1 is the second character when the first is at 0.
- cells:
  - '`print(label[2:5])`'
  - CK2
  text: Take positions 2, 3 and 4. Subtract 2 from 5 to check the three-character length.
```

## The trap

If you start numbering at 1, you’ll pick `R` for index 1. Label that first box 0 and the next box 1 to find `A`. If you include box 5 in the slice, you’ll get `CK27`. Place your pencil on the line before box 5 and leave the `7` on the far side. [src:python-313-text]

## Quick checks

```quarry-quick
- id: programming-in-python/quantities-and-text/index-and-slice-a-label/rack27-first-pair
  q: With label holding "RACK27", what text does label[0:2] pick?
  a: '"RA"'
  why: Read R at position 0 and A at position 1. Stop before box 2.
  cite: python-313-text
- id: programming-in-python/quantities-and-text/index-and-slice-a-label/mug84-transfer
  q: When label holds "MUG84", what do print(label[0]) and print(label[3:5]) display? Which positions does the slice use?
  a: The first line is `M`. The second is `84`. The slice uses positions 3 and 4.
  why: Give the label MUG84 five boxes. The first print line reads M from box 0. The second reads 8 and 4 from boxes 3 and 4, then stops at the right edge. A slice of a string gives a string.
  cite: python-313-text
```
