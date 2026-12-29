---
id: "2c530f42-7bc3-554b-9ca5-76b170a31ae8"
slug: group-flip-flops-into-a-register
title: Group flip-flops into a register
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/memory-from-gates/group-flip-flops-into-a-register
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-processor-register
    publisher: Wikipedia contributors
    title: 'Wikipedia: Processor register'
    url: https://en.wikipedia.org/wiki/Processor_register
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-flip-flop
    publisher: Wikipedia contributors
    title: 'Wikipedia: Flip-flop (electronics)'
    url: https://en.wikipedia.org/wiki/Flip-flop_(electronics)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-clock-signal
    publisher: Wikipedia contributors
    title: 'Wikipedia: Clock signal'
    url: https://en.wikipedia.org/wiki/Clock_signal
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
---

# Group flip-flops into a register

## In plain words

A row of light switches can show a number in binary, one switch for each bit.

A **register** is a set of flip-flops that stores several bits, and it is named by the number of bits it holds, such as an 8-bit or a 32-bit register. [src:wp-processor-register] The flip-flops of a register share one clock, so at a rising edge every one of them takes its own D input at the same moment. [src:wp-flip-flop] [src:wp-clock-signal] A **processor register** is a register in the processor, its fastest storage. [src:wp-processor-register]

Remember one sentence: an n-bit register is n flip-flops on one clock. To look it up, see the opening of Wikipedia's article Processor register. [src:wp-processor-register]

## Picture

```quarry-visual
caption: A 4-bit register loading 1011 at a rising edge [src:wp-processor-register]
alt: A table of the four flip-flops of a 4-bit register at a rising edge of the clock. Bit 3 takes 1, bit 2 takes 0, bit 1 takes 1, and bit 0 takes 1, so the register holds 1011, which is 11. All four rows are marked. [src:wp-processor-register]
drawing:
  kind: value_rows
  params:
    headings:
    - Flip-flop
    - D at the edge
    - Q after
    rows:
    - - bit 3
      - "1"
      - "1"
    - - bit 2
      - "0"
      - "0"
    - - bit 1
      - "1"
      - "1"
    - - bit 0
      - "1"
      - "1"
    focus:
    - 1
    - 2
    - 3
    - 4
  alt: A table of the four flip-flops of a 4-bit register at a rising edge of the clock. Bit 3 takes 1, bit 2 takes 0, bit 1 takes 1, and bit 0 takes 1, so the register holds 1011, which is 11. All four rows are marked. [src:wp-processor-register]
```

![A table of the four flip-flops of a 4-bit register at a rising edge of the clock. Bit 3 takes 1, bit 2 takes 0, bit 1 takes 1, and bit 0 takes 1, so the register holds 1011, which is 11. All four rows are marked.](./assets/diagrams/group-flip-flops-into-a-register-picture-1.svg)

## Why it works

Almost all computers load data from the larger main memory, the many numbered locations of the next lesson, into registers, work on it there with instructions such as arithmetic, and store the results in registers or back in memory. [src:wp-processor-register] Registers are at the top of the memory hierarchy, the fastest way to reach data, so keeping values that are used often in registers can matter to how fast a program runs. [src:wp-processor-register]

Because the flip-flops share the clock, the bits of a register always change together, so the register never holds half of an old value and half of a new one after an edge. [src:wp-flip-flop] An n-bit register holds one of 2 to the power n values, as the unit Information in bits showed for any n bits, so an 8-bit register holds one of 256.

## The rule

A register of n bits is n flip-flops sharing one clock; at each rising edge it takes all n of its D inputs at once and holds them until the next rising edge. [src:wp-processor-register] [src:wp-flip-flop]

## How to do it

1. Write the bits on the register's D inputs, one for each flip-flop.
2. At a rising edge, copy all of them to the register's outputs at once.
3. Between edges, keep the register's value as it is.
4. Read the outputs as one binary number.

## Trace

```quarry-trace
caption: Trace a 4-bit register over two rising edges [src:wp-flip-flop]
columns:
- Moment
- D inputs
- Register holds
rows:
- cells:
  - "1st rising edge"
  - "0110"
  - "0110"
  text: At a rising edge every flip-flop takes its D input, so the register holds 0110, which is 6. [src:wp-flip-flop]
- cells:
  - between edges
  - "1011"
  - "0110"
  text: D changes to 1011 but there is no edge, so the register still holds 0110. [src:wp-flip-flop]
- cells:
  - "2nd rising edge"
  - "1011"
  - "1011"
  text: At the next edge all four bits change together, to 1011, which is 11. [src:wp-flip-flop]
```

## The trap

A register does not take a new value bit by bit as its inputs change: between edges its inputs can change many times and it keeps its old value until the next rising edge. [src:wp-flip-flop]

A register is not the computer's main memory: a processor has only a small amount of register storage, and data comes into registers from the larger main memory. [src:wp-processor-register]

## Quick checks

```quarry-quick
- id: computer-science-foundations/memory-from-gates/group-flip-flops-into-a-register/how-many-flip-flops
  q: How many flip-flops does an 8-bit register need, and how many different values can it hold?
  a: "8 flip-flops, and 256 values."
  why: Each flip-flop holds one bit, and 8 bits have 2 to the power 8, which is 256, patterns.
  cite: wp-processor-register
- id: computer-science-foundations/memory-from-gates/group-flip-flops-into-a-register/read-the-register
  q: A 4-bit register holds 1001. Which number is that?
  a: "9."
  why: "1001 in binary is 8 + 1, which is 9."
  cite: wp-processor-register
```
