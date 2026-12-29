---
id: "1a82b61f-09e7-5686-a14d-19c79d3fc5f1"
slug: negate-a-condition
title: Negate a condition
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/reason-with-true-and-false/negate-a-condition
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: python-313-boolean-ops
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-in Types: Boolean Operations'
    url: https://docs.python.org/3.13/library/stdtypes.html#boolean-operations-and-or-not
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
---

# Negate a condition

## In plain words

Imagine a shop sign that always shows exactly one of its two faces, OPEN or CLOSED. At noon it shows CLOSED. Keep that moment fixed as you work.

Let A stand for the condition “the sign shows OPEN.” Here a condition is a statement you can mark true if it fits what you see or false if it doesn’t. A is false. Read NOT A as “the sign does not show OPEN.” That statement is true. [src:python-313-boolean-ops]

True and false are called truth values. To negate a condition, take its known truth value and write the other one. Use the table to look up the two cases. [src:python-313-boolean-ops]

## Picture

```quarry-visual
caption: Read A for each sign face, then reverse its truth value.
alt: The CLOSED sign gives false for A and true for NOT A. The OPEN sign gives true for A and false for NOT A.
drawing:
  kind: value_rows
  params:
    headings:
    - Sign
    - A
    - NOT A
    rows:
    - - CLOSED
      - "false"
      - "true"
    - - OPEN
      - "true"
      - "false"
    focus: []
  alt: The CLOSED sign gives false for A and true for NOT A. The OPEN sign gives true for A and false for NOT A.
```

![The CLOSED sign gives false for A and true for NOT A. The OPEN sign gives true for A and false for NOT A.](./assets/diagrams/negate-a-condition-picture-1.svg)

## Why it works

Each row shows one possible view of the sign at noon. Read both statements against the face in that row. The OPEN face fits “the sign shows OPEN,” and the CLOSED face fits “the sign does not show OPEN.” Exactly one statement fits the face in each row. [src:python-313-boolean-ops]

## The rule

The input to NOT is the known value you start with, here the value of A. In this paper model it can be either of the two Boolean values, false or true. Write those values in lowercase and use uppercase NOT to show that you’re reversing a value. The output is the value you get from the rule. For false, write true. For true, write false. [src:python-313-boolean-ops]

## How to do it

1. Draw a table on paper with rows for CLOSED and OPEN. Add columns for A and NOT A and leave their cells blank.
2. Start with CLOSED. Check whether that row’s face shows OPEN to fill in A. Then use NOT to write the other value beside it.
3. Repeat that process for OPEN. Once both rows have a NOT A value, stop filling the table.
4. Check by using each value in the NOT A column as the input to the rule one more time. From top to bottom, true gives false and false gives true. Compare false, then true, with the original A column. Both rows match. [src:python-313-boolean-ops]

## Trace

```quarry-trace
caption: Read the shop sign
columns:
- Face at noon
- A
- NOT A
rows:
- cells:
  - CLOSED
  - "false"
  - "true"
  text: The sign does not show OPEN. Reading the sentence directly confirms true.
- cells:
  - OPEN
  - "true"
  - "false"
  text: The sign shows OPEN, so its negation is false.
```

## The trap

Leave the sign alone and work with the value on your paper. Turning the sign would give you a different observation. If the face is covered, stop before writing either value. Find out which face was showing at noon before you choose a row.

## Quick checks

```quarry-quick
- id: computer-science-foundations/reason-with-true-and-false/negate-a-condition/recover-open-value
  q: At noon the sign shows OPEN. What are A and NOT A? Reverse the output once more. What do you get?
  a: A is true, NOT A is false, and reversing false gives true again.
  why: OPEN makes A true. The first reversal gives false and the second gives back the starting value.
  cite: python-313-boolean-ops
- id: computer-science-foundations/reason-with-true-and-false/negate-a-condition/lamp-on-negation
  q: A desk lamp is known to be on. Let L mean ‘the lamp is on’. What are L and NOT L?
  a: L is true and NOT L is false.
  why: The given on state makes L true. Reversing true gives false.
  cite: python-313-boolean-ops
```
