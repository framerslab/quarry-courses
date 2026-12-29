---
id: "5557abce-a7d2-569f-9771-489b628cd205"
slug: choose-the-bounds-of-range
title: Choose the bounds of range
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/repeated-work/choose-the-bounds-of-range
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-range-function
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.3 The range() Function
    url: https://docs.python.org/3.13/tutorial/controlflow.html#the-range-function
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-ranges
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Ranges'
    url: https://docs.python.org/3.13/library/stdtypes.html#ranges
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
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
---

# Choose the bounds of range

## In plain words

A row of seats is numbered from a first seat up to a sign that says where the row ends. The sign itself is not a seat.

`range` makes a sequence of whole numbers for a for loop. `range(stop)` counts 0, 1, 2 and so on, and ends before `stop`. `range(start, stop)` counts up from `start` instead, when `start` is below `stop`. A third number, the **step**, sets how far each number is from the one before, and a negative step counts down. [src:psf-range-function]

The number given as `stop` is never in the sequence. `range(5)` gives 0, 1, 2, 3 and 4: five numbers, and 5 is not one of them. [src:psf-range-function] [src:psf-ranges]

Remember one sentence: range counts from its start and stops before its stop. To look it up, see section 4.3 of the Python 3.13 tutorial, on the range() function. [src:psf-range-function]

## Picture

```quarry-visual
caption: Three calls of range and the numbers each gives [src:psf-ranges]
alt: A table of three calls of range. range(5) gives 0 1 2 3 4. range(1, 6) gives 1 2 3 4 5. range(5, 0, -1) gives 5 4 3 2 1. Each list starts at the start and moves by the step up to, but not including, the stop, as the rule of this lesson says. The row for range(1, 6) is marked. [src:psf-ranges]
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Numbers
    rows:
    - - range(5)
      - "0 1 2 3 4"
    - - range(1, 6)
      - "1 2 3 4 5"
    - - range(5, 0, -1)
      - "5 4 3 2 1"
    focus:
    - 2
  alt: A table of three calls of range. range(5) gives 0 1 2 3 4. range(1, 6) gives 1 2 3 4 5. range(5, 0, -1) gives 5 4 3 2 1. Each list starts at the start and moves by the step up to, but not including, the stop, as the rule of this lesson says. The row for range(1, 6) is marked. [src:psf-ranges]
```

![A table of three calls of range. range(5) gives 0 1 2 3 4. range(1, 6) gives 1 2 3 4 5. range(5, 0, -1) gives 5 4 3 2 1. Each list starts at the start and moves by the step up to, but not including, the stop, as the rule of this lesson says. The row for range(1, 6) is marked.](./assets/diagrams/choose-the-bounds-of-range-picture-1.svg)

## Why it works

A range's first number is `start`, which is 0 when only one number is given, as long as it meets the bound below. Each next number is the one before plus the step, which is 1 when no step is given. [src:psf-ranges]

With a positive step, the sequence holds the numbers below `stop`. With a negative step, it holds the numbers above `stop`. So `range(1, 6)` ends at 5, and `range(10, 0, -3)` gives 10, 7, 4 and 1: the next number, -2, is not above 0. When the first number already fails that test, as in `range(5, 1)`, the range is empty and the loop makes no passes. [src:psf-ranges]

A step of zero would never move. `range` refuses it: a step of 0 stops the program with a ValueError. [src:psf-ranges]

## The rule

`range(stop)` gives the whole numbers from 0 up to but not including `stop`. `range(start, stop)` starts at `start` when `start` is below `stop`, and is empty otherwise. `range(start, stop, step)` moves by `step` each time and holds the numbers below `stop` for a positive step, or above `stop` for a negative one. `stop` is never included, and a step of 0 raises a ValueError. [src:psf-range-function] [src:psf-ranges]

## How to do it

1. Write the first number you want. That is `start`. It can be left out when it is 0 and no step is given, because a step needs a start before it. [src:psf-ranges]
2. Choose the step. Leave it out to count up by 1, write a bigger number as the third number to skip, or a negative one to count down. [src:psf-range-function]
3. Write the last number you want, and check that counting from `start` by the step lands on it; if it does not, change the start or the step. Then set `stop` past it, no more than one step beyond it: above it when counting up, below it when counting down. For a count up by 1, `stop` is the last number plus 1. In `range(10, 0, -3)` the last number is 1, and the stop 0 lies below it, within one step of 3. [src:psf-ranges]
4. Check the count: for a step of 1 and a `stop` above `start`, `range(start, stop)` gives `stop` minus `start` numbers. [src:psf-ranges]
5. Write out the numbers the range gives, or note that it gives none, and compare them with what you wanted.

## Worked example

```quarry-example
- id: programming-in-python/repeated-work/choose-the-bounds-of-range/one-to-five
  title: Count from 1 to 5
  code: |
    for n in range(1, 6):
        print(n)
  stdin: ""
  output: "1\n2\n3\n4\n5\n"
  text: The last number wanted is 5, so `stop` is 6. Save the code as `count.py` and run the file. [src:psf-range-function]
- id: programming-in-python/repeated-work/choose-the-bounds-of-range/down-by-three
  title: Count down by 3
  code: |
    for n in range(10, 0, -3):
        print(n)
  stdin: ""
  output: "10\n7\n4\n1\n"
  text: The step is -3, so each number is 3 less than the one before. The trace below shows why the loop ends after 1. [src:psf-ranges]
- id: programming-in-python/repeated-work/choose-the-bounds-of-range/three-laps
  title: Number three laps from 1
  code: |
    for lap in range(1, 4):
        print(f"Lap {lap}")
  stdin: ""
  output: |
    Lap 1
    Lap 2
    Lap 3
  text: '`range(1, 4)` gives 1, 2 and 3: three numbers, starting at 1 and stopping before 4. [src:psf-range-function]'
- id: programming-in-python/repeated-work/choose-the-bounds-of-range/zero-step
  title: Give range a step of zero
  code: |
    for n in range(0, 10, 0):
        print(n)
  stdin: ""
  output: ""
  exception: ValueError
  text: Save the two lines as `zero.py` and run the file. The program stops with a ValueError at the `for` line, before the body runs once. [src:psf-ranges]
```

## Trace

```quarry-trace
caption: Trace the loop over range(10, 0, -3) [src:psf-ranges]
columns:
- Step
- "n"
- Above 0?
rows:
- cells:
  - Pass 1
  - "10"
  - "yes"
  text: The start is 10, and the body displays 10. [src:psf-ranges]
- cells:
  - Pass 2
  - "7"
  - "yes"
  text: "10 plus the step of -3 is 7. [src:psf-ranges]"
- cells:
  - Pass 3
  - "4"
  - "yes"
  text: "7 minus 3 is 4. [src:psf-ranges]"
- cells:
  - Pass 4
  - "1"
  - "yes"
  text: "4 minus 3 is 1, which is still above the stop of 0. [src:psf-ranges]"
- cells:
  - 'Next: -2'
  - "1"
  - "no"
  text: The next number would be -2, which is not above 0. It is not in the range, so the loop ends and n still holds 1. [src:psf-ranges] [src:psf-for-reference]
```

## The trap

The usual slip is a stop one short. `range(1, 5)` ends at 4, so a loop meant to count to 5 needs `range(1, 6)`. Write out the last number of the range before you run the program. [src:psf-range-function]

Counting down needs a negative step. `range(5, 1)` holds no numbers, because its step is 1 and 5 is not below 1. The loop makes no passes and nothing is displayed. Write `range(5, 1, -1)` for 5, 4, 3 and 2. [src:psf-ranges]

## Quick checks

```quarry-quick
- id: programming-in-python/repeated-work/choose-the-bounds-of-range/two-to-nine
  q: Which numbers does `range(2, 9, 3)` give?
  a: It gives 2, 5 and 8.
  why: It starts at 2 and adds 3 each time. The next number, 11, is not below 9, so the range ends at 8.
  cite: psf-ranges
- id: programming-in-python/repeated-work/choose-the-bounds-of-range/one-to-ten
  q: Write a call of range that gives the whole numbers from 1 to 10, with both 1 and 10 included.
  a: range(1, 11)
  why: The start is 1. The stop is never included, so it is one more than the last number wanted, 10.
  cite: psf-range-function
```
