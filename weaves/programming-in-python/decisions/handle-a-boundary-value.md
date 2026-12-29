---
id: "5531d1bd-40d3-549f-aaa8-aa00f54e660a"
slug: handle-a-boundary-value
title: Handle a boundary value
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/decisions/handle-a-boundary-value
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-if-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.1 if Statements
    url: https://docs.python.org/3.13/tutorial/controlflow.html#if-statements
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8 Compound statements and 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-comparisons
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Comparisons'
    url: https://docs.python.org/3.13/library/stdtypes.html#comparisons
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Handle a boundary value

## In plain words

Imagine a courier whose price depends on a parcel's weight. The rule is invented for this lesson, and the parcel program below follows it. A weight of `2` or less costs `4` coins. A weight above `2` and up to `10` costs `9` coins. Any heavier parcel costs `15` coins. Most weights sit well inside one price band. A weight of exactly `2` or exactly `10` sits where one price ends and the next begins. Python picks one of the three outcomes by asking conditions in order. [src:psf-if-reference]

A value where a rule changes is a **boundary value**. `<` and `<=` give different answers only when the two sides are equal, so a wrong choice between them shows only at the boundary value. [src:psf-comparisons]

A rule with three outcomes can be written with three branches. Python adds a branch with `elif`, which is short for "else if". An `elif` line comes after the `if` block, lined up with `if`, and carries its own condition and colon. An `if` statement can have several `elif` lines, and the `else` part stays optional. [src:psf-if-tutorial]

Python asks the conditions from the top down and runs the block of the first one that is true. It skips every branch after that one, even if a later condition would also be true. If none is true, the `else` block runs, when there is one. [src:psf-if-reference]

Remember one sentence: test each boundary value and the whole number on the other side of it. That advice is this lesson's own, and the lesson keeps to whole-number weights. To look up `if`, `elif` and `else`, see section 4.1 of the Python 3.13 tutorial. [src:psf-if-tutorial]

## Picture

```quarry-visual
caption: Four test weights around the two boundaries
alt: A table of four test weights. A weight of 2 passes the test weight <= 2 and costs 4. A weight of 3 first passes weight <= 10 and costs 9. A weight of 10 also first passes weight <= 10 and costs 9. A weight of 11 passes neither test and costs 15. The rows for the boundary values 2 and 10 are marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Weight
    - First True
    - Price
    rows:
    - - "2"
      - <= 2
      - "4"
    - - "3"
      - <= 10
      - "9"
    - - "10"
      - <= 10
      - "9"
    - - "11"
      - none
      - "15"
    focus:
    - 1
    - 3
  alt: A table of four test weights. A weight of 2 passes the test weight <= 2 and costs 4. A weight of 3 first passes weight <= 10 and costs 9. A weight of 10 also first passes weight <= 10 and costs 9. A weight of 11 passes neither test and costs 15. The rows for the boundary values 2 and 10 are marked.
```

![A table of four test weights. A weight of 2 passes the test weight <= 2 and costs 4. A weight of 3 first passes weight <= 10 and costs 9. A weight of 10 also first passes weight <= 10 and costs 9. A weight of 11 passes neither test and costs 15. The rows for the boundary values 2 and 10 are marked.](./assets/diagrams/handle-a-boundary-value-picture-1.svg)

## Why it works

Because the first true condition wins, each later condition is asked only about values the earlier ones turned away. In the parcel program, `weight <= 10` is reached only when `weight <= 2` was false. So on that line it means "more than 2 and at most 10" without saying the first half. [src:psf-if-reference]

That shorter condition depends on the order. Put `weight <= 10` first and every parcel with a weight of `2` or less passes it and is priced at `9` coins. Python reports no error, because both orders are legal programs. A test with a weight of `2` shows the wrong price. [src:psf-if-reference]

The words of the rule choose the operator. "Up to `2`" includes 2, so the test is `<=`. "Under `2`" would leave 2 out, and the test would be `<`. [src:psf-comparisons]

## The rule

In an `if`, `elif`, `else` chain Python works out the conditions in order and runs the block of the first one that is true. No later branch is tested or run. If every condition is false, the `else` block runs, and if there is no `else`, no block of the chain runs. [src:psf-if-reference] [src:psf-if-tutorial]

`<=` and `>=` include the value they are compared with. `<` and `>` leave it out. [src:psf-comparisons]

## How to do it

1. List the values where the rule changes. In the parcel rule they are 2 and 10.
2. For each one, read the words of the rule and decide which side the value itself belongs to. The rule says up to 2, so 2 stays with the lighter parcels.
3. Use `if` for the first band, `elif` for each middle band and `else` for what is left. [src:psf-if-tutorial] Put the conditions in order from one end of the range. The parcel program starts from the lowest cutoff.
4. Pick test values: each boundary value and the whole number on the other side of the change. The rule keeps 2 in the lower band, so the other side starts at 3. It keeps 10 in the middle band, so the other side starts at 11. The test values are 2, 3, 10 and 11.
5. Work out the expected price for each test value by hand, from the words of the rule.
6. Run or trace the program with each test value and compare. A mismatch at a boundary points to `<` against `<=` or to the order of the conditions.

## Worked example

```quarry-example
- id: programming-in-python/decisions/handle-a-boundary-value/parcel-of-two
  title: Type 2, the first boundary value
  code: |
    reply = input()
    weight = int(reply)
    if weight <= 2:
        price = 4
    elif weight <= 10:
        price = 9
    else:
        price = 15
    print(price)
  stdin: "2\n"
  output: "4\n"
  text: Save the code as `parcel.py`, run it and type `2`. The first condition, `2 <= 2`, is True, so the price is 4 and Python skips the other two branches. [src:psf-if-reference]
- id: programming-in-python/decisions/handle-a-boundary-value/parcel-of-ten
  title: Type 10, the second boundary value
  code: |
    reply = input()
    weight = int(reply)
    if weight <= 2:
        price = 4
    elif weight <= 10:
        price = 9
    else:
        price = 15
    print(price)
  stdin: "10\n"
  output: "9\n"
  text: Run the file again and type `10`. `10 <= 2` is False, so Python asks the elif condition. `10 <= 10` is True and the price is 9. [src:psf-if-reference]
- id: programming-in-python/decisions/handle-a-boundary-value/parcel-of-eleven
  title: Type 11, the other side of the second boundary
  code: |
    reply = input()
    weight = int(reply)
    if weight <= 2:
        price = 4
    elif weight <= 10:
        price = 9
    else:
        price = 15
    print(price)
  stdin: "11\n"
  output: "15\n"
  text: Run the file once more and type `11`. Both conditions are False, so the else block sets the price to 15. [src:psf-if-reference]
```

## Trace

```quarry-trace
caption: Trace the parcel program for four test weights
columns:
- weight
- weight <= 2
- weight <= 10
- price
rows:
- cells:
  - "2"
  - "True"
  - not asked
  - "4"
  text: The first condition is True, so Python never asks the second.
- cells:
  - "3"
  - "False"
  - "True"
  - "9"
  text: The other side of the first boundary. The elif branch runs.
- cells:
  - "10"
  - "False"
  - "True"
  - "9"
  text: The second boundary. `<=` keeps 10 in the middle band.
- cells:
  - "11"
  - "False"
  - "False"
  - "15"
  text: The other side of the second boundary. No condition is True, so else runs.
```

## The trap

Writing `<` where the rule needs `<=` moves one value to the wrong side. With `weight < 2`, a parcel with a weight of `2` costs `9` coins. Every other whole-number weight is still priced correctly, so the mistake shows only in a test with 2. [src:psf-comparisons]

Using a second `if` where the rule needs `elif` is the other common slip. Two separate `if` statements are two separate decisions, and Python tests each one it reaches. With `if weight <= 2:` followed by `if weight <= 10:`, a parcel with a weight of `2` passes both, and the second block replaces the price of `4` with `9`. An `elif` is tested only when every condition above it in the same chain was false. [src:psf-if-reference]

## Quick checks

```quarry-quick
- id: programming-in-python/decisions/handle-a-boundary-value/score-bands
  q: |-
    In a grading rule invented for this question, a score of 80 or more earns a merit, and a score of 50 or more earns a pass. What does this program display? Then name the two boundary values of the rule and, for each, the whole number on the other side of the change.

    ~~~python
    score = 50
    if score >= 80:
        print("merit")
    elif score >= 50:
        print("pass")
    else:
        print("retake")
    ~~~
  a: It displays pass. The boundary values are 50 and 80. The whole numbers on the other side are 49 and 79.
  why: "50 >= 80 is False and 50 >= 50 is True, so the elif block runs. The rule changes at 50 and at 80. \"50 or more\" keeps 50 with the passes, so the other side of that change is 49. \"80 or more\" keeps 80 with the merits, so the other side is 79."
  cite: psf-if-reference
- id: programming-in-python/decisions/handle-a-boundary-value/under-five-free
  q: A sign invented for this question says "Children under 5 ride free." A program uses the condition `age <= 5` for the free ride. Which single age shows the mistake, and what should the condition be?
  a: Age 5 shows the mistake. The condition should be `age < 5`.
  why: '"Under 5" leaves 5 out, but `<=` includes it, so a five-year-old rides free when the sign says to pay. `age <= 5` and `age < 5` agree for every other whole-number age.'
  cite: psf-comparisons
```
