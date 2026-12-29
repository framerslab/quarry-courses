---
id: e86560f8-c8cf-5428-b0a3-434c2c93c0e9
slug: build-other-gates-from-nand
title: Build other gates from NAND
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/logic-gates-and-an-adder/build-other-gates-from-nand
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-logic-gate
    publisher: Wikipedia contributors
    title: 'Wikipedia: Logic gate'
    url: https://en.wikipedia.org/wiki/Logic_gate
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-nand-logic
    publisher: Wikipedia contributors
    title: 'Wikipedia: NAND logic'
    url: https://en.wikipedia.org/wiki/NAND_logic
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-truth-table
    publisher: Wikipedia contributors
    title: 'Wikipedia: Truth table'
    url: https://en.wikipedia.org/wiki/Truth_table
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: molloy-one-gate
    publisher: Derek Molloy, Dublin City University
    title: 'Digital and Analogue Electronics, Demo 4.2: One Gate to Rule Them All'
    url: https://book.derekmolloy.ie/digital-analogue-electronics/04-logic-boolean/demo-gate-universality/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: wp-boolean-algebra
    publisher: Wikipedia contributors
    title: 'Wikipedia: Boolean algebra'
    url: https://en.wikipedia.org/wiki/Boolean_algebra#Monotone_laws
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
    section: Monotone laws
---

# Build other gates from NAND

## In plain words

A box of identical bricks can build a wall, a step or an arch.

NAND gates alone can reproduce the functions of all the other logic gates, so NAND is called a **universal** gate. [src:wp-logic-gate] [src:wp-nand-logic] A NOT gate is made by joining the two inputs of a NAND gate, so that A goes into both: A NAND A is NOT A. [src:wp-nand-logic] An AND gate is made by inverting a NAND gate's output with a second NAND gate of that kind. [src:wp-nand-logic]

Remember one sentence: join a NAND gate's inputs to make NOT, and put that NOT after a NAND to make AND. To look it up, see Wikipedia's article NAND logic, section Making other gates by using NAND gates. [src:wp-nand-logic]

## Picture

```quarry-visual
caption: A NAND gate with its inputs joined gives NOT [src:wp-nand-logic]
alt: A table of the input A, the output of a NAND gate with A on both inputs, and NOT A. For A = 0, both give 1. For A = 1, both give 0. The second row is marked. [src:wp-nand-logic]
drawing:
  kind: value_rows
  params:
    headings:
    - A
    - A NAND A
    - NOT A
    rows:
    - - "0"
      - "1"
      - "1"
    - - "1"
      - "0"
      - "0"
    focus:
    - 2
  alt: A table of the input A, the output of a NAND gate with A on both inputs, and NOT A. For A = 0, both give 1. For A = 1, both give 0. The second row is marked. [src:wp-nand-logic]
```

![A table of the input A, the output of a NAND gate with A on both inputs, and NOT A. For A = 0, both give 1. For A = 1, both give 0. The second row is marked.](./assets/diagrams/build-other-gates-from-nand-picture-1.svg)

## Why it works

A NAND gate outputs 0 only when both of its inputs are 1. [src:wp-truth-table] With its inputs joined, the two inputs are always equal, so only the rows 00 and 11 can occur: 00 gives 1 and 11 gives 0, which is NOT. [src:molloy-one-gate] For AND, a first NAND gate gives N = A NAND B, and N NAND N is NOT N, which turns NAND back into AND. [src:wp-nand-logic]

De Morgan's theorem is most often used to make logic gates out of NAND gates alone, or NOR gates alone, for economic reasons. [src:wp-logic-gate]

## The rule

NOT A = A NAND A, and A AND B = N NAND N, where N = A NAND B. [src:wp-nand-logic]

## How to do it

1. For NOT, wire the input to both inputs of one NAND gate.
2. For AND, send A and B into a NAND gate and call its output N.
3. Send N into both inputs of a second NAND gate; its output is A AND B.
4. Check the result row by row against the truth table of the gate it should make.

## Trace

```quarry-trace
caption: Trace AND built from two NAND gates for every input pair
columns:
- A
- B
- N = A NAND B
- N NAND N
rows:
- cells:
  - "0"
  - "0"
  - "1"
  - "0"
  text: N is 1, and 1 NAND 1 is 0, the AND of 0 and 0. [src:wp-nand-logic]
- cells:
  - "0"
  - "1"
  - "1"
  - "0"
  text: N is 1 again, so the output is 0. [src:wp-nand-logic]
- cells:
  - "1"
  - "0"
  - "1"
  - "0"
  text: N is 1, so the output is 0. [src:wp-nand-logic]
- cells:
  - "1"
  - "1"
  - "0"
  - "1"
  text: Both inputs are 1, so N is 0, and 0 NAND 0 is 1, the AND of 1 and 1. [src:wp-nand-logic]
```

## The trap

Joining the inputs of an AND gate does not make NOT: A AND A is A again. [src:molloy-one-gate] [src:wp-boolean-algebra] The inverting comes from the NOT inside NAND. [src:wp-nand-logic]

NAND is not a NOT on each input: (NOT A) AND (NOT B) outputs 1 only for 00, while A NAND B outputs 1 for 00, 01 and 10. [src:wp-truth-table]

## Quick checks

```quarry-quick
- id: computer-science-foundations/logic-gates-and-an-adder/build-other-gates-from-nand/nand-pairs
  q: What does a NAND gate output for the inputs 1 and 1, and for the inputs 0 and 0?
  a: "0 for 1 and 1, and 1 for 0 and 0."
  why: NAND outputs 0 only when both inputs are 1.
  cite: wp-truth-table
- id: computer-science-foundations/logic-gates-and-an-adder/build-other-gates-from-nand/and-from-nand
  q: In the lesson's AND made of NAND gates, how many NAND gates are there, and what are the second gate's inputs?
  a: Two; the second gate gets the first gate's output on both of its inputs.
  why: The second gate is a NOT made from NAND, and it inverts the first gate's output.
  cite: wp-nand-logic
```
