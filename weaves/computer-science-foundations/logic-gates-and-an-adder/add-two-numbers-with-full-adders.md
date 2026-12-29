---
id: "826ae2ce-e753-5c9c-b8df-7fc68689f897"
slug: add-two-numbers-with-full-adders
title: Add two numbers with full adders
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/logic-gates-and-an-adder/add-two-numbers-with-full-adders
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-adder
    publisher: Wikipedia contributors
    title: 'Wikipedia: Adder (electronics)'
    url: https://en.wikipedia.org/wiki/Adder_(electronics)
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: cornell-adder-lab
    publisher: Christopher Batten, Cornell University
    title: 'CURIE Academy, Summer 2021, Lab 1 Notes: Computer Engineering – Hardware Perspective'
    url: https://www.csl.cornell.edu/curie2021/handouts/curie2021-lab1-notes.pdf
    accessed: "2026-12-25"
    license: All rights reserved
---

# Add two numbers with full adders

## In plain words

In column addition, each column adds its two digits and anything carried from the column to its right.

A **full adder** adds three bits: A, B and a **carry in**, Cin, from the place to its right. [src:wp-adder] It outputs a sum bit S and a **carry out**, Cout, and the sum equals 2 Cout + S. [src:wp-adder] It can be built from two half adders and an OR gate that combines their carry outputs. [src:wp-adder] Joining full adders so that each one's carry in is the carry out of the adder before it makes a **ripple-carry adder**, which adds numbers of several bits. [src:wp-adder] In processors, adders are used in the arithmetic logic unit, the ALU. [src:wp-adder]

Remember one sentence: each place adds its two bits and the carry from the right. To look it up, see Wikipedia's article Adder (electronics), sections Full adder and Ripple-carry adder. [src:wp-adder]

## Picture

```quarry-visual
caption: Adding 11 and 01 with two full adders
alt: A table of two places of the sum 11 plus 01 and the answer. In the 1s place, A is 1, B is 1 and the carry in is 0, so the carry out is 1 and the sum bit is 0. In the 2s place, A is 1, B is 0 and the carry in is 1, so the carry out is 1 and the sum bit is 0. The answer row gives 11 plus 01 as 100, four. The second row is marked. [src:cornell-adder-lab]
drawing:
  kind: value_rows
  params:
    headings:
    - Place
    - A, B, Cin
    - Cout, S
    rows:
    - - "1s"
      - "1, 1, 0"
      - "1, 0"
    - - "2s"
      - "1, 0, 1"
      - "1, 0"
    - - answer
      - "11 + 01"
      - "100"
    focus:
    - 2
  alt: A table of two places of the sum 11 plus 01 and the answer. In the 1s place, A is 1, B is 1 and the carry in is 0, so the carry out is 1 and the sum bit is 0. In the 2s place, A is 1, B is 0 and the carry in is 1, so the carry out is 1 and the sum bit is 0. The answer row gives 11 plus 01 as 100, four. The second row is marked. [src:cornell-adder-lab]
```

![A table of two places of the sum 11 plus 01 and the answer. In the 1s place, A is 1, B is 1 and the carry in is 0, so the carry out is 1 and the sum bit is 0. In the 2s place, A is 1, B is 0 and the carry in is 1, so the carry out is 1 and the sum bit is 0. The answer row gives 11 plus 01 as 100, four. The second row is marked.](./assets/diagrams/add-two-numbers-with-full-adders-picture-1.svg)

## Why it works

The first adder, in the 1s place, has no place to its right, so its carry in is 0; it may be a half adder instead. [src:cornell-adder-lab] [src:wp-adder] Each next full adder must wait for the carry from the adder before it, so a ripple-carry adder is relatively slow. [src:wp-adder]

The last carry out becomes the top bit of the answer. In the table, 11 is three and 01 is one, and the answer reads Cout, then the 2s sum bit, then the 1s sum bit: 100, which is four. [src:cornell-adder-lab] Two numbers of two bits can need three bits for their sum, because the last carry is an overflow into a third place. [src:cornell-adder-lab]

## The rule

A full adder's two outputs count how many of A, B and Cin are 1: Cout is the 2s bit of that count and S its 1s bit, since the sum equals 2 Cout + S. [src:wp-adder] In a ripple-carry adder each Cin is the Cout of the adder before it, and the first Cin is 0. [src:wp-adder] [src:cornell-adder-lab]

## How to do it

1. Line up the two numbers by place, and start at the 1s place with a carry in of 0.
2. Count how many of A, B and the carry in are 1; write S as the 1s bit of the count and Cout as its 2s bit.
3. Move one place left, use that Cout as the new carry in, and count again to write that place's S and Cout; repeat for every place that remains.
4. After the last place, write its Cout as the answer's top bit.

## Trace

```quarry-trace
caption: Trace 10 + 11 with two full adders
columns:
- Place
- A, B, Cin
- Count
- Cout
- S
rows:
- cells:
  - "1s"
  - "0, 1, 0"
  - "1"
  - "0"
  - "1"
  text: One input is 1, so S is 1 and nothing is carried. [src:wp-adder]
- cells:
  - "2s"
  - "1, 1, 0"
  - "2"
  - "1"
  - "0"
  text: 'Two inputs are 1: 2 is 10, so S is 0 and Cout is 1. [src:wp-adder]'
- cells:
  - answer
  - —
  - —
  - —
  - "101"
  text: 'The last Cout, then the 2s and 1s sum bits: 101, five, which is two plus three. [src:cornell-adder-lab]'
```

## The trap

Dropping the last carry out loses the top of the answer: two places alone show 00 for 11 + 01, but the answer is 100, four. [src:cornell-adder-lab]

Carries move left, to the next place up, never right: the 1s place is worked out first because every other place needs the carry from the one before it.

## Quick checks

```quarry-quick
- id: computer-science-foundations/logic-gates-and-an-adder/add-two-numbers-with-full-adders/three-ones
  q: A full adder gets A = 1, B = 1 and Cin = 1. What are S and Cout?
  a: S = 1 and Cout = 1.
  why: 'Three inputs are 1, and three is 11 in binary: 2 × 1 + 1.'
  cite: wp-adder
- id: computer-science-foundations/logic-gates-and-an-adder/add-two-numbers-with-full-adders/one-plus-one
  q: Two full adders add 01 and 01. What are the two sum bits, and what is the last carry out?
  a: The sum bits are 10, two, and the last carry out is 0.
  why: The 1s place adds 1 and 1, giving S = 0 and a carry of 1; the 2s place adds 0, 0 and that carry, giving S = 1 and Cout = 0.
  cite: wp-adder
```
