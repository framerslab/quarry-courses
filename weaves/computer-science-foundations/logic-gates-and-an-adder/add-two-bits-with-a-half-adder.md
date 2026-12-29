---
id: "7d6b427d-feba-5fcd-aeac-cab9d7197978"
slug: add-two-bits-with-a-half-adder
title: Add two bits with a half adder
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/logic-gates-and-an-adder/add-two-bits-with-a-half-adder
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
  - id: wp-xor-gate
    publisher: Wikipedia contributors
    title: 'Wikipedia: XOR gate'
    url: https://en.wikipedia.org/wiki/XOR_gate
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-truth-table
    publisher: Wikipedia contributors
    title: 'Wikipedia: Truth table'
    url: https://en.wikipedia.org/wiki/Truth_table
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-binary-number
    publisher: Wikipedia contributors
    title: 'Wikipedia: Binary number'
    url: https://en.wikipedia.org/wiki/Binary_number#Addition
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
    section: Addition
---

# Add two bits with a half adder

## In plain words

Adding 5 and 7 in columns writes 2 and carries 1 into the next column.

Adding two bits gives 0, 1 or 2, and 2 in binary is 10: a 0 in this place and 1 carried to the next. [src:wp-binary-number] A **half adder** adds two bits, A and B, and has two outputs: a **sum** bit S and a **carry** bit C, where the value of the sum is 2C + S. [src:wp-adder] Its simplest design uses an **XOR gate** for S and an AND gate for C. [src:wp-adder] An XOR gate outputs 1 when one of its inputs is 1 but not both. [src:wp-xor-gate]

Remember one sentence: the sum bit is A XOR B and the carry bit is A AND B. To look it up, see Wikipedia's article Adder (electronics), section Half adder. [src:wp-adder]

## Picture

```quarry-visual
caption: The two outputs of a half adder for every input pair [src:wp-adder]
alt: A table of the four input pairs of A and B with the half adder's carry C and sum S. For 0 and 0, C is 0 and S is 0. For 0 and 1, C is 0 and S is 1. For 1 and 0, C is 0 and S is 1. For 1 and 1, C is 1 and S is 0, which reads 10, two. The fourth row is marked. [src:wp-adder]
drawing:
  kind: value_rows
  params:
    headings:
    - A, B
    - C = A AND B
    - S = A XOR B
    rows:
    - - "0, 0"
      - "0"
      - "0"
    - - "0, 1"
      - "0"
      - "1"
    - - "1, 0"
      - "0"
      - "1"
    - - "1, 1"
      - "1"
      - "0"
    focus:
    - 4
  alt: A table of the four input pairs of A and B with the half adder's carry C and sum S. For 0 and 0, C is 0 and S is 0. For 0 and 1, C is 0 and S is 1. For 1 and 0, C is 0 and S is 1. For 1 and 1, C is 1 and S is 0, which reads 10, two. The fourth row is marked. [src:wp-adder]
```

![A table of the four input pairs of A and B with the half adder's carry C and sum S. For 0 and 0, C is 0 and S is 0. For 0 and 1, C is 0 and S is 1. For 1 and 0, C is 0 and S is 1. For 1 and 1, C is 1 and S is 0, which reads 10, two. The fourth row is marked.](./assets/diagrams/add-two-bits-with-a-half-adder-picture-1.svg)

## Why it works

S is the bit for this place, and C stands for an overflow into the next place, worth twice as much, so the pair is worth 2C + S. [src:wp-adder] [src:wp-binary-number] For 1 + 1 the two outputs read C = 1 and S = 0, which is 10, two. [src:wp-adder]

XOR gives the right S because one 1 makes 1 in this place, while two 1s make 0 here [src:wp-xor-gate] and a carry. [src:wp-adder] AND gives the right C because only two 1s make a carry. [src:wp-truth-table] [src:wp-adder]

## The rule

A half adder's sum is S = A XOR B and its carry is C = A AND B; the two outputs are worth 2C + S, which equals A + B. [src:wp-adder]

## How to do it

1. Write the two bits A and B.
2. Write S = 1 when exactly one of them is 1, and S = 0 otherwise.
3. Write C = 1 when both are 1, and C = 0 otherwise.
4. Check that 2 × C + S equals A + B.

## Trace

```quarry-trace
caption: Trace a half adder with A = 1 and B = 1
columns:
- Gate
- Inputs
- Output
rows:
- cells:
  - XOR
  - "1, 1"
  - S = 0
  text: Both inputs are 1, not exactly one, so XOR gives 0. [src:wp-xor-gate]
- cells:
  - AND
  - "1, 1"
  - C = 1
  text: Both inputs are 1, so AND gives the carry 1. [src:wp-adder]
- cells:
  - check
  - "2 × 1 + 0"
  - "2"
  text: "2C + S is 2, which is 1 + 1."
```

## The trap

An OR gate in place of XOR gives a wrong sum bit for 1 + 1: OR outputs 1, but the sum bit of 10 is 0. [src:wp-truth-table] [src:wp-xor-gate]

The carry is not part of this place's bit. It goes to the place on the left, as the 1 carried in column addition does.

## Quick checks

```quarry-quick
- id: computer-science-foundations/logic-gates-and-an-adder/add-two-bits-with-a-half-adder/zero-one
  q: A half adder gets A = 0 and B = 1. What are S and C?
  a: S = 1 and C = 0.
  why: Exactly one input is 1, so XOR gives 1, and the inputs are not both 1, so AND gives 0.
  cite: wp-adder
- id: computer-science-foundations/logic-gates-and-an-adder/add-two-bits-with-a-half-adder/no-carry-in
  q: Why is one half adder not enough for the left place of two numbers of two bits each?
  a: It has no input for the carry from the place on its right.
  why: A half adder takes only A and B; the left place must also add the carry the right place may send.
  cite: wp-adder
```
