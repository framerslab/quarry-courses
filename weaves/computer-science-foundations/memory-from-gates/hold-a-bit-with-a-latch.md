---
id: "379f0c4c-07f1-5292-979f-ed6f0c907b2f"
slug: hold-a-bit-with-a-latch
title: Hold a bit with a latch
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/memory-from-gates/hold-a-bit-with-a-latch
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-memory-cell
    publisher: Wikipedia contributors
    title: 'Wikipedia: Memory cell (computing)'
    url: https://en.wikipedia.org/wiki/Memory_cell_(computing)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-nor-gate
    publisher: Wikipedia contributors
    title: 'Wikipedia: NOR gate'
    url: https://en.wikipedia.org/wiki/NOR_gate
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-flip-flop
    publisher: Wikipedia contributors
    title: 'Wikipedia: Flip-flop (electronics)'
    url: https://en.wikipedia.org/wiki/Flip-flop_(electronics)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: uvm-latch-and-flip-flop
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 2210 Computer Organization: Latch and flip flop'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/04_logic_gates/latch_and_flip_flop.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Hold a bit with a latch

## In plain words

A light switch stays where you left it after your hand moves away, and that is the whole idea of memory.

The gates of the unit Logic gates and an adder are **combinational**: their output depends only on the present input. [src:wp-memory-cell] A circuit with memory is **sequential**: its output also depends on past inputs. [src:wp-memory-cell] A **NOR gate** is an OR gate followed by a NOT: it outputs 1 only when both of its inputs are 0. [src:wp-nor-gate] An **SR latch** joins two NOR gates so that each one's output is an input of the other; it stores one bit, shown on its output Q, and the other gate outputs the opposite of Q, written NOT Q. [src:wp-flip-flop] Its input **S**, set, makes Q 1, and its input **R**, reset, makes Q 0. [src:wp-flip-flop]

Remember one sentence: S = 1 sets, R = 1 resets, and both 0 holds the bit. To look it up, see Wikipedia's article Flip-flop (electronics), section SR NOR latch. [src:wp-flip-flop]

## Picture

```quarry-visual
caption: What an SR latch does for each pair of inputs
alt: A table of the inputs S and R of an SR latch with its output Q after them. S = 1 and R = 0 make Q 1. S = 0 and R = 0 leave Q as it was. S = 0 and R = 1 make Q 0. S = 1 and R = 1 is not allowed. The second row, where the latch holds its bit, is marked. [src:wp-flip-flop]
drawing:
  kind: value_rows
  params:
    headings:
    - S
    - R
    - Q after
    rows:
    - - "1"
      - "0"
      - "1"
    - - "0"
      - "0"
      - holds
    - - "0"
      - "1"
      - "0"
    - - "1"
      - "1"
      - not allowed
    focus:
    - 2
  alt: A table of the inputs S and R of an SR latch with its output Q after them. S = 1 and R = 0 make Q 1. S = 0 and R = 0 leave Q as it was. S = 0 and R = 1 make Q 0. S = 1 and R = 1 is not allowed. The second row, where the latch holds its bit, is marked. [src:wp-flip-flop]
```

![A table of the inputs S and R of an SR latch with its output Q after them. S = 1 and R = 0 make Q 1. S = 0 and R = 0 leave Q as it was. S = 0 and R = 1 make Q 0. S = 1 and R = 1 is not allowed. The second row, where the latch holds its bit, is marked.](./assets/diagrams/hold-a-bit-with-a-latch-picture-1.svg)

## Why it works

Each NOR gate takes one input from outside and the other from the other gate's output: Q is R NOR (NOT Q), and NOT Q is S NOR Q. [src:wp-flip-flop] When S and R are both 0, each gate passes on the opposite of the other's output, so the pair keeps whichever value it had, 1 or 0. [src:wp-flip-flop] A 1 on S forces NOT Q to 0, and R NOR 0 with R = 0 makes Q 1; the bit stays 1 after S goes back to 0. [src:wp-flip-flop] [src:wp-nor-gate]

S = 1 and R = 1 together make both gates output 0, which is not a valid stored bit, so that combination is not used. [src:wp-flip-flop]

## The rule

In an SR latch, S = 1 with R = 0 sets Q to 1, R = 1 with S = 0 resets Q to 0, S = R = 0 keeps Q as it was, and S = R = 1 is not allowed. [src:wp-flip-flop]

## How to do it

1. Write the value of Q before the inputs change.
2. If S is 1 and R is 0, Q becomes 1; if R is 1 and S is 0, Q becomes 0.
3. If S and R are both 0, Q keeps the value it had.
4. Never give S and R both 1.

## Trace

```quarry-trace
caption: Trace an SR latch through four pairs of inputs, starting with Q = 0
columns:
- S, R
- Q before
- Q after
rows:
- cells:
  - "1, 0"
  - "0"
  - "1"
  text: S = 1 sets the bit, so Q becomes 1. [src:wp-flip-flop]
- cells:
  - "0, 0"
  - "1"
  - "1"
  text: Both inputs are 0, so the latch holds its 1. [src:wp-flip-flop]
- cells:
  - "0, 1"
  - "1"
  - "0"
  text: R = 1 resets the bit, so Q becomes 0. [src:wp-flip-flop]
- cells:
  - "0, 0"
  - "0"
  - "0"
  text: Both inputs are 0 again, so the latch holds its 0. [src:wp-flip-flop]
```

## The trap

The same inputs can give different outputs: S = 0 and R = 0 give Q = 1 in the second row of the trace and Q = 0 in the fourth, because the latch remembers what came before. [src:uvm-latch-and-flip-flop] A truth table of the inputs alone cannot describe it; the table needs Q before as well. [src:uvm-latch-and-flip-flop]

A NOR gate is not an OR gate: given 0 and 0 it outputs 1, and given a 1 on either input it outputs 0. [src:wp-nor-gate]

## Quick checks

```quarry-quick
- id: computer-science-foundations/memory-from-gates/hold-a-bit-with-a-latch/after-set
  q: An SR latch holds Q = 0. It gets S = 1 and R = 0, and then S = 0 and R = 0. What is Q at the end?
  a: "1."
  why: S = 1 sets Q to 1, and S = R = 0 then holds that 1.
  cite: wp-flip-flop
- id: computer-science-foundations/memory-from-gates/hold-a-bit-with-a-latch/nor-of-zero-zero
  q: What does a NOR gate output for the inputs 0 and 0, and for 1 and 0?
  a: "1 for 0 and 0, and 0 for 1 and 0."
  why: NOR outputs 1 only when both inputs are 0.
  cite: wp-nor-gate
```
