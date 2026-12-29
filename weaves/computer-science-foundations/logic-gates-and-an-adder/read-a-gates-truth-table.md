---
id: "2110fdca-5c46-5f44-b353-992dc2820e25"
slug: read-a-gates-truth-table
title: Read a gate's truth table
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/logic-gates-and-an-adder/read-a-gates-truth-table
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
  - id: wp-truth-table
    publisher: Wikipedia contributors
    title: 'Wikipedia: Truth table'
    url: https://en.wikipedia.org/wiki/Truth_table
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-xor-gate
    publisher: Wikipedia contributors
    title: 'Wikipedia: XOR gate'
    url: https://en.wikipedia.org/wiki/XOR_gate
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-adder
    publisher: Wikipedia contributors
    title: 'Wikipedia: Adder (electronics)'
    url: https://en.wikipedia.org/wiki/Adder_(electronics)
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: uvm-logic-gates
    publisher: Surya Malik and Clayton Cafiero, University of Vermont
    title: 'CS 2210 Computer Organization: Logic Gates'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/04_logic_gates/logic_gates_2.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: wp-or-gate
    publisher: Wikipedia contributors
    title: 'Wikipedia: OR gate'
    url: https://en.wikipedia.org/wiki/OR_gate
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
---

# Read a gate's truth table

## In plain words

A light that turns on only when two switches are both up behaves like a rule about true and false.

A **logic gate** is a device that performs a Boolean function: it takes one or more binary inputs and produces a single binary output. [src:wp-logic-gate] A gate works on bits, with 1 for true and 0 for false. [src:uvm-logic-gates] An **AND gate** outputs 1 only when both of its inputs are 1, an **OR gate** outputs 1 when at least one input is 1, and a **NOT gate**, also called an inverter, outputs the opposite of its one input. [src:wp-truth-table] [src:wp-logic-gate] These are the AND, OR and NOT of the unit Reason with true and false, written with 1 and 0.

Remember one sentence: a gate's truth table gives one output for every combination of its inputs. [src:uvm-logic-gates] To look it up, see Wikipedia's article Logic gate, section Truth tables. [src:wp-logic-gate]

## Picture

```quarry-visual
caption: The truth table of an AND gate [src:wp-truth-table]
alt: A table of the four input pairs of two bits A and B with the output of an AND gate. For 0 and 0, the output is 0. For 0 and 1, it is 0. For 1 and 0, it is 0. For 1 and 1, it is 1. The fourth row is marked. [src:wp-truth-table]
drawing:
  kind: value_rows
  params:
    headings:
    - A
    - B
    - A AND B
    rows:
    - - "0"
      - "0"
      - "0"
    - - "0"
      - "1"
      - "0"
    - - "1"
      - "0"
      - "0"
    - - "1"
      - "1"
      - "1"
    focus:
    - 4
  alt: A table of the four input pairs of two bits A and B with the output of an AND gate. For 0 and 0, the output is 0. For 0 and 1, it is 0. For 1 and 0, it is 0. For 1 and 1, it is 1. The fourth row is marked. [src:wp-truth-table]
```

![A table of the four input pairs of two bits A and B with the output of an AND gate. For 0 and 0, the output is 0. For 0 and 1, it is 0. For 1 and 0, it is 0. For 1 and 1, it is 1. The fourth row is marked.](./assets/diagrams/read-a-gates-truth-table-picture-1.svg)

## Why it works

A truth table sets out the value of a logical expression for each combination of values of its variables. [src:wp-truth-table] Two inputs that are each 0 or 1 give four combinations, 00, 01, 10 and 11, so a gate with two inputs has a truth table of four rows, and a NOT gate, with one input, has two. [src:wp-truth-table]

A physical gate is a device, and transistors called MOSFETs are the most common way to make one. [src:wp-logic-gate] The truth table describes the Boolean function a gate performs, whatever the gate is made of. [src:uvm-logic-gates] [src:wp-logic-gate]

## The rule

AND outputs 1 only when both inputs are 1; OR outputs 1 when at least one input is 1; NOT outputs 1 when its input is 0 and 0 when its input is 1. [src:wp-truth-table]

## How to do it

1. For AND and OR, write the input pairs in order: 00, 01, 10 and 11.
2. For AND, write 1 only in the row where both inputs are 1, and 0 in the others.
3. For OR, write 0 only in the row where both inputs are 0, and 1 in the others.
4. For NOT, which has one input, write the inputs 0 and 1, and then 1 for 0 and 0 for 1.

## Trace

```quarry-trace
caption: Trace an OR gate through its four input pairs
columns:
- A
- B
- A OR B
rows:
- cells:
  - "0"
  - "0"
  - "0"
  text: Neither input is 1, so the output is 0. [src:wp-truth-table]
- cells:
  - "0"
  - "1"
  - "1"
  text: B is 1, so the output is 1. [src:wp-truth-table]
- cells:
  - "1"
  - "0"
  - "1"
  text: A is 1, so the output is 1. [src:wp-truth-table]
- cells:
  - "1"
  - "1"
  - "1"
  text: Both inputs are 1, and at least one is enough, so the output is 1. [src:wp-truth-table]
```

## The trap

An OR gate given 1 and 1 outputs 1. [src:wp-truth-table] It is the inclusive OR, true when at least one input is true. [src:wp-or-gate] XOR, a different gate that the fourth lesson uses, outputs 0 for two 1s where OR outputs 1. [src:wp-xor-gate]

A gate does not count its inputs: 1 and 1 into an OR gate give 1, not 2. [src:wp-logic-gate] A circuit that adds bits joins several gates, as the half adder and the full adder of the last two lessons do. [src:wp-adder]

## Quick checks

```quarry-quick
- id: computer-science-foundations/logic-gates-and-an-adder/read-a-gates-truth-table/and-one-zero
  q: An AND gate gets A = 1 and B = 0. What does it output?
  a: "0."
  why: AND outputs 1 only when both inputs are 1, and B is 0.
  cite: wp-truth-table
- id: computer-science-foundations/logic-gates-and-an-adder/read-a-gates-truth-table/two-nots
  q: A NOT gate gets 0, and a second NOT gate takes the first one's output. What does each gate output?
  a: The first outputs 1, and the second outputs 0.
  why: Each NOT gate outputs the opposite of its input, so two in a row give back the starting bit.
  cite: wp-truth-table
```
