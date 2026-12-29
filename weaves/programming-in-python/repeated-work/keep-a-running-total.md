---
id: "31287af3-15d3-5b5f-87cc-b95fe6c137ec"
slug: keep-a-running-total
title: Keep a running total
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/repeated-work/keep-a-running-total
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-first-steps
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-for-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.3 The for statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-for-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-augmented-assignment
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.2.1 Augmented assignment statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#augmented-assignment-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-int
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: int'
    url: https://docs.python.org/3.13/library/functions.html#int
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.1 Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-ranges
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Ranges'
    url: https://docs.python.org/3.13/library/stdtypes.html#ranges
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Keep a running total

## In plain words

Picture a cashier starting a sale at 0. Each item adds its price, and the screen shows the total so far.

A loop can keep a **running total** in the same way. A name is set to 0 before the loop, and each pass adds one value to it. After the loop, the name holds the sum of every value. [src:psf-first-steps]

The same plan keeps a **count**: start at 0 and add 1 on each pass that matches. It also keeps the **biggest value so far**: start with the first value, and replace it on any pass that finds a bigger one. [src:psf-if-reference]

Remember one sentence: set the total before the loop and add to it inside. To look up the short form `count += 1`, see section 7.2.1 of the Python 3.13 language reference, on augmented assignment. [src:psf-augmented-assignment]

## Picture

```quarry-visual
caption: The running total of four days of steps [src:psf-for-reference]
alt: A table of the four passes of the step-count program. The total starts at 0. After the first pass it is 4000, after the second 10500, after the third 16000 and after the fourth 20000. The values are the input of the first worked example. The last row is marked. [src:psf-for-reference]
drawing:
  kind: value_rows
  params:
    headings:
    - Pass
    - steps read
    - total so far
    rows:
    - - "1"
      - "4000"
      - "4000"
    - - "2"
      - "6500"
      - "10500"
    - - "3"
      - "5500"
      - "16000"
    - - "4"
      - "4000"
      - "20000"
    focus:
    - 4
  alt: A table of the four passes of the step-count program. The total starts at 0. After the first pass it is 4000, after the second 10500, after the third 16000 and after the fourth 20000. The values are the input of the first worked example. The last row is marked. [src:psf-for-reference]
```

![A table of the four passes of the step-count program. The total starts at 0. After the first pass it is 4000, after the second 10500, after the third 16000 and after the fourth 20000. The values are the input of the first worked example. The last row is marked.](./assets/diagrams/keep-a-running-total-picture-1.svg)

## Why it works

The line `total = total + steps` works out the right side first, with the total so far, and then gives the name `total` the new value. Each pass builds on the value the last pass left. [src:psf-first-steps]

The total needs a value before the first line that reads it, so the programs here set it above the loop. A line `total = 0` at the top of the body would wipe out the total at the start of each pass, and only the last value would be left at the end. [src:psf-for-reference]

An average is the total divided by the number of values. Dividing with `/` gives a float, so 20000 / 4 displays as 5000.0, with a decimal point. [src:psf-numbers] The short form `count += 1` adds 1 to `count` and gives it the new value, much like `count = count + 1`. [src:psf-augmented-assignment]

## The rule

A running total or a count is set to its starting value before the loop and changed inside the body, so each pass builds on the last. The biggest value so far starts with the first value and is replaced inside the loop when an `if` finds a bigger one. `x += 1` adds 1 to `x`. [src:psf-first-steps] [src:psf-if-reference] [src:psf-augmented-assignment]

## How to do it

1. Decide what to keep: a total, a count or the biggest value.
2. Before the loop, give it a starting value: 0 for a total or a count, the first value for the biggest. A line such as `total = total + steps` reads the name before it changes it, so the name needs a value first. [src:psf-first-steps]
3. Inside the body, change it on the passes that need it: add each value to a total, add 1 when a pass matches, or replace the biggest when an `if` finds a bigger value. [src:psf-if-reference]
4. After the loop, use the result: display it, or, when the count is above 0, divide the total by the count for an average. [src:psf-numbers]
5. Trace two passes by hand and check that the value after each pass builds on the one before.

## Worked example

```quarry-example
- id: programming-in-python/repeated-work/keep-a-running-total/four-days-of-steps
  title: Add up four days of steps
  code: |
    total = 0
    for day in range(4):
        steps = int(input())
        total = total + steps
    average = total / 4
    print(f"Total: {total}")
    print(f"Average: {average}")
  stdin: "4000\n6500\n5500\n4000\n"
  output: |
    Total: 20000
    Average: 5000.0
  text: Type the four numbers one a line, or follow the table above. Each pass reads one number and adds it to the total. [src:psf-int] [src:psf-input] [src:psf-first-steps] The average is worked out in a name of its own before it is displayed. [src:psf-numbers]
- id: programming-in-python/repeated-work/keep-a-running-total/best-score
  title: Keep the biggest score so far
  code: |
    biggest = int(input())
    for turn in range(3):
        score = int(input())
        if score > biggest:
            biggest = score
    print(biggest)
  stdin: "12\n40\n33\n40\n"
  output: "40\n"
  text: The first score, 12, is the biggest so far. 40 replaces it. 33 and the second 40 are not bigger than 40, so biggest does not change, though score does. [src:psf-if-reference]
- id: programming-in-python/repeated-work/keep-a-running-total/count-the-a
  title: Count the letter a
  code: |
    count = 0
    for ch in "banana":
        if ch == "a":
            count += 1
    print(count)
  stdin: ""
  output: "3\n"
  text: The count goes up by 1 only on the passes where the character is a, because the `if` runs its block only then. banana has three of them. [src:psf-if-reference] [src:psf-augmented-assignment]
```

## Trace

```quarry-trace
caption: Trace the biggest-score program with the input 12, 40, 33 and 40 [src:psf-if-reference]
columns:
- Step
- score
- biggest
rows:
- cells:
  - Before the loop
  - —
  - "12"
  text: The first number read is the biggest so far. [src:psf-input]
- cells:
  - Pass 1
  - "40"
  - "40"
  text: "40 > 12 is True, so biggest becomes 40. [src:psf-if-reference]"
- cells:
  - Pass 2
  - "33"
  - "40"
  text: "33 > 40 is False, so biggest stays 40. [src:psf-if-reference]"
- cells:
  - Pass 3
  - "40"
  - "40"
  text: "40 > 40 is False, so biggest stays 40. [src:psf-if-reference]"
- cells:
  - '`print(biggest)`'
  - "40"
  - "40"
  text: After the loop, the line at the margin displays 40. [src:psf-for-reference]
```

## The trap

A total set to 0 at the top of the body starts again on every pass. With `total = 0` as the body's first line, the step program would display `Total: 4000`, the last day's steps alone, and `Average: 1000.0`, that one day divided by 4. Put the starting value above the `for` line. [src:psf-for-reference]

Starting the biggest value at 0 goes wrong when every value is below 0: no value is bigger than 0, so the program would display 0, a number that was never read. Start with the first value instead, as the worked example does. [src:psf-if-reference]

## Quick checks

```quarry-quick
- id: programming-in-python/repeated-work/keep-a-running-total/even-total
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    total = 0
    for n in range(2, 11, 2):
        total = total + n
    print(total)
    ~~~
  a: It displays 30.
  why: The range gives 2, 4, 6, 8 and 10. Adding them one a pass gives 2, 6, 12, 20 and then 30.
  cite: psf-ranges
- id: programming-in-python/repeated-work/keep-a-running-total/reset-inside
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    for n in range(1, 5):
        total = 0
        total = total + n
    print(total)
    ~~~
  a: It displays 4.
  why: Each pass sets total to 0 and then adds that pass's number. After the last pass, with n holding 4, total is 4.
  cite: psf-for-reference
```
