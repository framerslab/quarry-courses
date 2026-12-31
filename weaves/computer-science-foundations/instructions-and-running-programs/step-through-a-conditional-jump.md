---
id: "246291d8-986d-5986-9c06-b5cab27700f9"
slug: step-through-a-conditional-jump
title: Step through a conditional jump
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/instructions-and-running-programs/step-through-a-conditional-jump
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: kjell-jump-and-branch
    publisher: Bradley Kjell, Central Connecticut State University
    title: 'Programmed Introduction to MIPS Assembly Language, Chapter 17: Jump and Branch Instructions'
    url: https://chortle.ccsu.edu/AssemblyTutorial/Chapter-17/ass17_01.html
    accessed: "2026-12-25"
    license: CC BY-NC 4.0
  - id: toy-programming
    publisher: Robert Sedgewick and Kevin Wayne, Princeton University
    title: 'Computer Science: An Interdisciplinary Approach, booksite, 6.3 Machine-Language Programming'
    url: https://introcs.cs.princeton.edu/java/63programming/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: stanford-software
    publisher: Stanford University
    title: 'CS101 Introduction to Computing Principles, Software: Running Programs'
    url: https://web.stanford.edu/class/cs101/software-1.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: wp-program-counter
    publisher: Wikipedia contributors
    title: 'Wikipedia: Program counter'
    url: https://en.wikipedia.org/wiki/Program_counter
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
---

# Step through a conditional jump

## In plain words

A board game square says: if you have no tokens left, go to the finish; otherwise take one and move on.

A machine language such as MIPS has no loop instruction. A loop is built from a **jump**, which goes to another line of the program, and a **conditional jump**, which goes there only when a condition is met. [src:kjell-jump-and-branch] [src:wp-program-counter] A jump works by writing a new address into the PC, so the next fetch comes from elsewhere in memory. [src:wp-program-counter]

On the Pocket computer, JUMP n always sets the PC to n. JUMPZERO n sets the PC to n when A is 0; otherwise it leaves the PC alone, and the next cell runs. That is the Pocket computer's conditional jump, a transfer that depends on a condition. [src:wp-program-counter]

Remember one sentence: a jump writes a new address into the PC. To look it up, see the Wikipedia article Program counter. [src:wp-program-counter]

## Picture

```quarry-visual
caption: 'The countdown program on the Pocket computer: cells 0 to 3, with HALT in cell 4, 2 in cell 13 and 1 in cell 14'
alt: A table of the countdown program. Cell 0 holds LOAD 13, which puts the counter in A. Cell 1 holds JUMPZERO 4, which sends the program to the HALT in cell 4 when A is 0. Cell 2 holds SUB 14, which takes 1 away. Cell 3 holds JUMP 1, which goes back to the test. The table shows cells 0 to 3 only. The JUMPZERO row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Cell
    - Instruction
    - Job
    rows:
    - - "0"
      - LOAD 13
      - A = counter
    - - "1"
      - JUMPZERO 4
      - if A=0 go to 4
    - - "2"
      - SUB 14
      - take 1 away
    - - "3"
      - JUMP 1
      - back to test
    focus:
    - 2
  alt: A table of the countdown program. Cell 0 holds LOAD 13, which puts the counter in A. Cell 1 holds JUMPZERO 4, which sends the program to the HALT in cell 4 when A is 0. Cell 2 holds SUB 14, which takes 1 away. Cell 3 holds JUMP 1, which goes back to the test. The table shows cells 0 to 3 only. The JUMPZERO row is marked.
```

![A table of the countdown program. Cell 0 holds LOAD 13, which puts the counter in A. Cell 1 holds JUMPZERO 4, which sends the program to the HALT in cell 4 when A is 0. Cell 2 holds SUB 14, which takes 1 away. Cell 3 holds JUMP 1, which goes back to the test. The table shows cells 0 to 3 only. The JUMPZERO row is marked.](./assets/diagrams/step-through-a-conditional-jump-picture-1.svg)

## Why it works

The test comes before the work. JUMPZERO in cell 1 looks at A before each SUB, so a counter that starts at 0 sends the PC straight to HALT and the SUB never runs. The JUMP in cell 3 sends the PC back to the test, and that jump back is what makes the loop. [src:stanford-software]

The SUB runs as many times as the starting counter says: twice here. A conditional jump lets the computer follow a different sequence of instructions under different conditions. [src:wp-program-counter]

## The rule

JUMP n sets the PC to n. JUMPZERO n sets the PC to n when A is 0 and leaves it unchanged otherwise. The countdown is a loop built as a test with JUMPZERO, then the work, then a JUMP back to the test. [src:toy-programming]

## How to do it

1. Trace as before: fetch at the PC and add 1 to it.
2. At a JUMP, write the new PC in place of the one the fetch gave.
3. At a JUMPZERO, look at A: if it is 0, write the new PC; if not, keep the PC the fetch gave.
4. Stop at HALT, and count how many times each instruction ran.

## Trace

```quarry-trace
caption: Trace the countdown program with cell 13 holding 2
columns:
- Fetch at
- Instruction
- A
- PC after
rows:
- cells:
  - "0"
  - LOAD 13
  - "2"
  - "1"
  text: A gets the counter, 2.
- cells:
  - "1"
  - JUMPZERO 4
  - "2"
  - "2"
  text: A is not 0, so the PC stays at 2.
- cells:
  - "2"
  - SUB 14
  - "1"
  - "3"
  text: "2 - 1 is 1."
- cells:
  - "3"
  - JUMP 1
  - "1"
  - "1"
  text: The jump writes 1 into the PC.
- cells:
  - "1"
  - JUMPZERO 4
  - "1"
  - "2"
  text: A is 1, not 0, so the PC stays at 2.
- cells:
  - "2"
  - SUB 14
  - "0"
  - "3"
  text: "1 - 1 is 0."
- cells:
  - "3"
  - JUMP 1
  - "0"
  - "1"
  text: Back to the test.
- cells:
  - "1"
  - JUMPZERO 4
  - "0"
  - "4"
  text: A is 0, so the PC becomes 4.
- cells:
  - "4"
  - HALT
  - "0"
  - "5"
  text: The machine stops after nine instructions.
```

## The trap

JUMPZERO tests A, not a cell. Cell 13 still holds 2 when the program halts, because the program never stores A back; a trace that tests cell 13 instead of A never reaches HALT.

Moving the test after the SUB makes a counter that starts at 0 lose 1 before it is ever tested. Instructions run in the order of their cells, except where a jump writes a new address into the PC. [src:wp-program-counter]

## Quick checks

```quarry-quick
- id: computer-science-foundations/instructions-and-running-programs/step-through-a-conditional-jump/start-at-three
  q: In the countdown program, cell 13 holds 3 and cell 14 holds 1. How many times does SUB 14 run before the Pocket computer halts?
  a: "3 times."
  why: Each pass takes 1 from A, and JUMPZERO sends the PC to HALT once A reaches 0 after the third SUB.
  cite: toy-programming
- id: computer-science-foundations/instructions-and-running-programs/step-through-a-conditional-jump/start-at-zero
  q: In the countdown program, cell 13 holds 0. Which instructions run, in order?
  a: LOAD 13, JUMPZERO 4 and HALT.
  why: A is 0 at the first test, so the jump goes straight to cell 4.
  cite: toy-programming
```
