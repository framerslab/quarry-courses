---
id: "21240331-630a-53c7-8821-73f2d134e3cf"
slug: trace-a-circuit-of-two-gates
title: Trace a circuit of two gates
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/logic-gates-and-an-adder/trace-a-circuit-of-two-gates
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
  - id: tarnoff-logic-gates
    publisher: David Tarnoff, East Tennessee State University
    title: 'Computer Organization and Design Fundamentals, chapter 4: Logic Functions and Gates'
    url: https://faculty.etsu.edu/tarnoff/ntes2150/Ch4_v02.pdf
    accessed: "2026-12-25"
    license: All rights reserved
  - id: wp-circuit
    publisher: Wikipedia contributors
    title: 'Wikipedia: Circuit (computer science)'
    url: https://en.wikipedia.org/wiki/Circuit_(computer_science)
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-adder
    publisher: Wikipedia contributors
    title: 'Wikipedia: Adder (electronics)'
    url: https://en.wikipedia.org/wiki/Adder_(electronics)
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
---

# Trace a circuit of two gates

## In plain words

Like a baton handed from one runner to the next, one gate's output is handed to the next gate.

Logic gates can be cascaded, with the output of one gate used as an input of another, in the same way that Boolean functions can be composed. [src:wp-logic-gate] [src:tarnoff-logic-gates] Gates joined this way make a **circuit**. [src:wp-logic-gate] The circuit in this lesson sends A and B into an AND gate and that gate's output into a NOT gate, so the circuit's output is NOT (A AND B). An AND gate followed by a NOT gate is a **NAND gate**. [src:wp-nand-logic]

Remember one sentence: work out each gate's output before the gate it feeds. To look it up, see David Tarnoff's book Computer Organization and Design Fundamentals, section 4.5. [src:tarnoff-logic-gates]

## Picture

```quarry-visual
caption: Each gate's output in the circuit NOT (A AND B)
alt: A table of the four input pairs of A and B with the output of the AND gate and the output of the NOT gate after it. For 0 and 0, AND gives 0 and NOT gives 1. For 0 and 1, AND gives 0 and NOT gives 1. For 1 and 0, AND gives 0 and NOT gives 1. For 1 and 1, AND gives 1 and NOT gives 0. The fourth row is marked. [src:wp-nand-logic]
drawing:
  kind: value_rows
  params:
    headings:
    - A, B
    - A AND B
    - NOT (A AND B)
    rows:
    - - "0, 0"
      - "0"
      - "1"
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
  alt: A table of the four input pairs of A and B with the output of the AND gate and the output of the NOT gate after it. For 0 and 0, AND gives 0 and NOT gives 1. For 0 and 1, AND gives 0 and NOT gives 1. For 1 and 0, AND gives 0 and NOT gives 1. For 1 and 1, AND gives 1 and NOT gives 0. The fourth row is marked. [src:wp-nand-logic]
```

![A table of the four input pairs of A and B with the output of the AND gate and the output of the NOT gate after it. For 0 and 0, AND gives 0 and NOT gives 1. For 0 and 1, AND gives 0 and NOT gives 1. For 1 and 0, AND gives 0 and NOT gives 1. For 1 and 1, AND gives 1 and NOT gives 0. The fourth row is marked.](./assets/diagrams/trace-a-circuit-of-two-gates-picture-1.svg)

## Why it works

The NOT gate cannot be worked out first, because its input is the AND gate's output, which is known only once A and B have gone through the AND gate. A column for each gate, filled from left to right, keeps that order.

The finished last column, paired with the input combinations, is the truth table of the whole circuit, and here it is the truth table of NAND: 0 when both inputs are 1, and 1 otherwise. [src:tarnoff-logic-gates] [src:wp-truth-table]

## The rule

To trace a circuit, give each gate's output a column and fill the columns in the order the wires run, from the circuit's inputs to its last gate. [src:tarnoff-logic-gates] A gate whose output feeds no other gate gives an output of the circuit; this circuit has one, and the half adder of the fourth lesson has two. [src:wp-circuit] [src:wp-adder]

## How to do it

1. Write the input combinations in order: 00, 01, 10 and 11.
2. Find a gate whose inputs are all inputs of the circuit, and fill its column.
3. Fill a gate's column only once every column it takes as an input is filled.
4. Read the column of each gate that feeds no other gate as an output of the circuit.

## Trace

```quarry-trace
caption: Trace the circuit NOT (A AND B) with A = 1 and B = 1
columns:
- Gate
- Inputs
- Output
rows:
- cells:
  - AND
  - "1, 1"
  - "1"
  text: Both inputs are 1, so the AND gate outputs 1. [src:wp-truth-table]
- cells:
  - NOT
  - "1"
  - "0"
  text: The NOT gate takes the AND gate's 1 and outputs 0. [src:wp-truth-table]
- cells:
  - circuit
  - "1, 1"
  - "0"
  text: The NOT gate is the last gate, so the circuit outputs 0.
```

## The trap

The NOT acts on the AND gate's output, not on each input. NOT (A AND B) differs from (NOT A) AND (NOT B): with A = 1 and B = 0, NOT (A AND B) is NOT 0, which is 1, while (NOT A) AND (NOT B) is 0 AND 1, which is 0. [src:wp-truth-table]

A gate in the middle of a circuit still follows its own truth table: the NOT gate does not know that its input came from another gate.

## Quick checks

```quarry-quick
- id: computer-science-foundations/logic-gates-and-an-adder/trace-a-circuit-of-two-gates/not-a-and-b
  q: A circuit sends A through a NOT gate and then into an AND gate with B, so it outputs (NOT A) AND B. What does it output for A = 0 and B = 1?
  a: "1."
  why: NOT A is NOT 0, which is 1, and 1 AND 1 is 1.
  cite: wp-truth-table
- id: computer-science-foundations/logic-gates-and-an-adder/trace-a-circuit-of-two-gates/not-a-and-b-rows
  q: For which input pair does the circuit (NOT A) AND B output 1?
  a: Only A = 0 and B = 1.
  why: The AND gate needs NOT A to be 1, so A is 0, and B to be 1.
  cite: wp-truth-table
```
