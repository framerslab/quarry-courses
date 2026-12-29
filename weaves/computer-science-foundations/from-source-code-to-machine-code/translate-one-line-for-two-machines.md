---
id: "4f80d638-5d5a-5e57-b3bc-fab500af8914"
slug: translate-one-line-for-two-machines
title: Translate one line for two machines
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/from-source-code-to-machine-code/translate-one-line-for-two-machines
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fg-machine-code
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Programming Languages, 3.2 Machine code (low level languages)'
    url: https://github.com/uccser/cs-field-guide/blob/develop/csfieldguide/chapters/content/en/programming-languages/sections/machine-code.md
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-high-level-language
    publisher: Wikipedia contributors
    title: 'Wikipedia: High-level programming language'
    url: https://en.wikipedia.org/wiki/High-level_programming_language
    accessed: "2026-12-05"
    license: CC BY-SA 4.0
  - id: wp-compiler
    publisher: Wikipedia contributors
    title: 'Wikipedia: Compiler'
    url: https://en.wikipedia.org/wiki/Compiler
    accessed: "2026-12-05"
    license: CC BY-SA 4.0
  - id: wp-machine-code
    publisher: Wikipedia contributors
    title: 'Wikipedia: Machine code'
    url: https://en.wikipedia.org/wiki/Machine_code
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: think-java-compiling
    publisher: Allen Downey and Chris Mayfield
    title: 'Think Java, 2nd edition: 1.4 Compiling Java Programs'
    url: https://chrismayfield.github.io/ThinkJava2/ch01.html#compiling-java-programs
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Translate one line for two machines

## In plain words

A recipe written in words can be followed in any kitchen; the knob settings that carry it out differ from one oven to the next.

Every computer has its own machine code, its **instruction set**. [src:fg-machine-code] Machine code is tied to the instruction set of one kind of machine, and high-level languages let the same program be written without those details. [src:wp-high-level-language] The cell numbers and codes in this lesson follow rules this unit and the previous one made up for practice, so no source is cited for them. This unit invents a second machine, Pocket B, whose rules are the unit's own: it has the five instructions the line programs use, but other operation codes: LOAD is 1000, ADD 1001, SUB 1010, STORE 1011 and HALT 1111. The Pocket computer's codes are LOAD 0001, ADD 0010, SUB 0011, STORE 0100 and HALT 0000. The line `c = a + b` is the same for both machines; its bits are not.

Remember one sentence: one source line, one translation for each machine. To look it up, see section 1.4 of Think Java, by Allen Downey and Chris Mayfield. [src:think-java-compiling]

## Picture

```quarry-visual
caption: The bits of c = a + b on the Pocket computer and on the invented Pocket B
alt: A table of the three instructions of c = a + b and their bits on two machines. LOAD 14 is 0001 1110 on the Pocket computer and 1000 1110 on Pocket B. ADD 15 is 0010 1111 and 1001 1111. STORE 13 is 0100 1101 and 1011 1101. The address bits are the same; the operation codes differ. The first row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Instruction
    - Pocket
    - Pocket B
    rows:
    - - LOAD 14
      - "0001 1110"
      - "1000 1110"
    - - ADD 15
      - "0010 1111"
      - "1001 1111"
    - - STORE 13
      - "0100 1101"
      - "1011 1101"
    focus:
    - 1
  alt: A table of the three instructions of c = a + b and their bits on two machines. LOAD 14 is 0001 1110 on the Pocket computer and 1000 1110 on Pocket B. ADD 15 is 0010 1111 and 1001 1111. STORE 13 is 0100 1101 and 1011 1101. The address bits are the same; the operation codes differ. The first row is marked.
```

![A table of the three instructions of c = a + b and their bits on two machines. LOAD 14 is 0001 1110 on the Pocket computer and 1000 1110 on Pocket B. ADD 15 is 0010 1111 and 1001 1111. STORE 13 is 0100 1101 and 1011 1101. The address bits are the same; the operation codes differ. The first row is marked.](./assets/diagrams/translate-one-line-for-two-machines-picture-1.svg)

## Why it works

By this unit's rules, both machines read the first 4 bits of an instruction as its operation code, but they give the codes different meanings: 0001 is LOAD on the Pocket computer, while Pocket B has no instruction with that code. Machine code written for one machine does the wrong thing, or nothing, on the other.

So machine code has to be produced for each kind of processor a program runs on; [src:think-java-compiling] a **cross-compiler** produces code for a different processor or operating system from the one it runs on. [src:wp-compiler] In this unit, the line `c = a - b` is written once and translated for each machine.

## The rule

Each kind of processor has its own instruction set, so the same high-level line becomes different machine code on different machines. [src:wp-machine-code] [src:think-java-compiling] In this unit, Pocket B's codes are LOAD 1000, ADD 1001, SUB 1010, STORE 1011 and HALT 1111, and its address bits are read as on the Pocket computer.

## How to do it

1. Translate the line into instructions with names replaced by cells, as in the first lesson.
2. Add HALT at the end of the program.
3. For each machine, write each instruction's operation code from that machine's list.
4. Write the cell number in the last 4 bits, read as a binary number; for HALT, which names no cell, write 0000.
5. Keep the two translations apart: each runs only on its own machine.

## Trace

```quarry-trace
caption: Trace the one-line program c = a - b, with its HALT, into bits for both machines
columns:
- Instruction
- Pocket
- Pocket B
rows:
- cells:
  - LOAD 14
  - "0001 1110"
  - "1000 1110"
  text: The codes for LOAD differ; 14 is 1110 on both.
- cells:
  - SUB 15
  - "0011 1111"
  - "1010 1111"
  text: SUB is 0011 on the Pocket computer and 1010 on Pocket B.
- cells:
  - STORE 13
  - "0100 1101"
  - "1011 1101"
  text: STORE differs; 13 is 1101 on both.
- cells:
  - HALT
  - "0000 0000"
  - "1111 0000"
  text: Each machine has its own stop code.
```

## The trap

Copying the Pocket computer's bits to Pocket B does not run the program there: Pocket B reads 0001 as no instruction at all.

The source line does not change between machines; only its translation does. [src:wp-high-level-language] [src:think-java-compiling] A programmer who writes `c = a - b` writes it once.

## Quick checks

```quarry-quick
- id: computer-science-foundations/from-source-code-to-machine-code/translate-one-line-for-two-machines/store-twelve-b
  q: Pocket B's STORE code is 1011. Write the 8 bits of STORE 12 on Pocket B.
  a: "1011 1100."
  why: The first 4 bits are STORE's code on Pocket B, and 12 is 1100 in binary.
  cite: fg-machine-code
- id: computer-science-foundations/from-source-code-to-machine-code/translate-one-line-for-two-machines/same-source
  q: A program in the line language runs on the Pocket computer and on Pocket B. Is its source text the same for both, or is its machine code the same?
  a: Its source text is the same; its machine code differs.
  why: Each machine has its own instruction set, so the same line is translated into different bits for each.
  cite: think-java-compiling
```
