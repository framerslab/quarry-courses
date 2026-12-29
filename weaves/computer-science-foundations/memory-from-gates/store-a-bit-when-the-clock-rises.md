---
id: "39902868-d4b4-5311-985f-78c8929807fa"
slug: store-a-bit-when-the-clock-rises
title: Store a bit when the clock rises
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/memory-from-gates/store-a-bit-when-the-clock-rises
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-clock-signal
    publisher: Wikipedia contributors
    title: 'Wikipedia: Clock signal'
    url: https://en.wikipedia.org/wiki/Clock_signal
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-flip-flop
    publisher: Wikipedia contributors
    title: 'Wikipedia: Flip-flop (electronics)'
    url: https://en.wikipedia.org/wiki/Flip-flop_(electronics)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: uvm-clock
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 2210 Computer Organization: Clock'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/05_cpu_alu/clock.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: wp-synchronous-circuit
    publisher: Wikipedia contributors
    title: 'Wikipedia: Synchronous circuit'
    url: https://en.wikipedia.org/wiki/Synchronous_circuit
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
---

# Store a bit when the clock rises

## In plain words

A photograph keeps what was in front of the camera at the moment the shutter clicked, whatever moves after.

A **clock signal** goes between a high and a low state at a steady rate and is used like a metronome to keep the parts of a digital circuit in step. [src:wp-clock-signal] Its **rising edge** is the moment it goes from low to high. [src:uvm-clock] A **D flip-flop** captures the value of its input D at the rising edge of the clock, and that value becomes its output Q; at other times Q does not change. [src:wp-flip-flop]

Remember one sentence: Q takes D's value at each rising edge and keeps it until the next one. To look it up, see Wikipedia's article Flip-flop (electronics), section D flip-flop. [src:wp-flip-flop]

## Picture

```quarry-visual
caption: A D flip-flop over four moments of the clock
alt: A table of four moments of a D flip-flop, starting with Q = 0. The clock rises with D = 1, and Q becomes 1. The clock is high and D changes to 0, and Q stays 1. The clock falls with D = 0, and Q stays 1. The clock rises with D = 0, and Q becomes 0. The fourth row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Clock
    - D
    - Q
    rows:
    - - rises
      - "1"
      - "1"
    - - high
      - "0"
      - "1"
    - - falls
      - "0"
      - "1"
    - - rises
      - "0"
      - "0"
    focus:
    - 4
  alt: A table of four moments of a D flip-flop, starting with Q = 0. The clock rises with D = 1, and Q becomes 1. The clock is high and D changes to 0, and Q stays 1. The clock falls with D = 0, and Q stays 1. The clock rises with D = 0, and Q becomes 0. The fourth row is marked.
```

![A table of four moments of a D flip-flop, starting with Q = 0. The clock rises with D = 1, and Q becomes 1. The clock is high and D changes to 0, and Q stays 1. The clock falls with D = 0, and Q stays 1. The clock rises with D = 0, and Q becomes 0. The fourth row is marked.](./assets/diagrams/store-a-bit-when-the-clock-rises-picture-1.svg)

## Why it works

A flip-flop ignores its inputs except when the clock changes, so every flip-flop on one clock changes at the same moment, and a circuit's gates have the time between edges to settle. [src:wp-flip-flop] [src:wp-synchronous-circuit]

A latch with an enable input is different: while it is enabled it is transparent, and its output follows its input the whole time. [src:wp-flip-flop] A D flip-flop can be built from two such latches in a row, enabled on opposite halves of the clock. [src:wp-flip-flop]

## The rule

At each rising edge of the clock, a D flip-flop's Q becomes the value of D; between rising edges, Q stays as it is, whatever D does. [src:wp-flip-flop]

## How to do it

1. Write the starting value of Q.
2. Go through the moments in order, and at each rising edge set Q to the value of D at that moment.
3. At every other moment, copy Q from the row before.

## Trace

```quarry-trace
caption: Trace a D flip-flop that starts with Q = 0
columns:
- Clock, D
- Q before
- Q after
rows:
- cells:
  - rises, 1
  - "0"
  - "1"
  text: At a rising edge Q takes D's 1. [src:wp-flip-flop]
- cells:
  - low, 0
  - "1"
  - "1"
  text: There is no rising edge, so Q keeps its 1 though D is 0. [src:wp-flip-flop]
- cells:
  - rises, 0
  - "1"
  - "0"
  text: At the next rising edge Q takes D's 0. [src:wp-flip-flop]
- cells:
  - high, 1
  - "0"
  - "0"
  text: The clock is high but not rising, so Q keeps its 0. [src:wp-flip-flop]
```

## The trap

A D flip-flop does not follow D while the clock is high: in the fourth row of the trace D is 1 and the clock is high, and Q stays 0 until the next rising edge. [src:wp-flip-flop] A transparent latch, by contrast, would follow D while enabled. [src:wp-flip-flop]

Some flip-flops change on the falling edge, from high to low, instead; this unit's flip-flops change on the rising edge. [src:wp-flip-flop] [src:uvm-clock]

## Quick checks

```quarry-quick
- id: computer-science-foundations/memory-from-gates/store-a-bit-when-the-clock-rises/between-edges
  q: A D flip-flop has Q = 1. Before the next rising edge, D changes from 1 to 0. What is Q before that edge, and after it?
  a: "1 before the edge, and 0 after it."
  why: Q changes only at a rising edge, and at that edge it takes D's 0.
  cite: wp-flip-flop
- id: computer-science-foundations/memory-from-gates/store-a-bit-when-the-clock-rises/what-is-an-edge
  q: What is the rising edge of a clock signal?
  a: The moment the clock goes from low to high.
  why: A clock goes between a low and a high state, and the rising edge is the change from low to high.
  cite: uvm-clock
```
