---
id: afa80111-d41c-5ebf-825c-e03c9dce06f5
slug: trace-registers-and-a-memory-address
title: Trace registers and a memory address
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/instructions-and-running-programs/trace-registers-and-a-memory-address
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
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-program-counter
    publisher: Wikipedia contributors
    title: 'Wikipedia: Program counter'
    url: https://en.wikipedia.org/wiki/Program_counter
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-instruction-cycle
    publisher: Wikipedia contributors
    title: 'Wikipedia: Instruction cycle'
    url: https://en.wikipedia.org/wiki/Instruction_cycle
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-computer-data-storage
    publisher: Wikipedia contributors
    title: 'Wikipedia: Computer data storage'
    url: https://en.wikipedia.org/wiki/Computer_data_storage
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: toy-machine
    publisher: Robert Sedgewick and Kevin Wayne, Princeton University
    title: 'Computer Science: An Interdisciplinary Approach, booksite, 6.2 TOY Machine'
    url: https://introcs.cs.princeton.edu/java/62toy/
    accessed: "2026-12-25"
    license: All rights reserved
---

# Trace registers and a memory address

## In plain words

A cook keeps a finger on the current line of a recipe and one small bowl for whatever is being mixed.

A **register** is a small, fast storage place inside the processor. Values are loaded into registers from memory, worked on there, and the results are stored in registers or back in memory. [src:wp-processor-register] [src:wp-computer-data-storage] The **program counter**, PC, is the register that holds the memory address the processor uses to find its instructions; on many processors, and on the Pocket computer, it holds the address of the next instruction to run. [src:wp-program-counter] The processor repeats one cycle: it **fetches** the instruction at the address in the PC, **decodes** it and **executes** it. [src:wp-instruction-cycle]

The Pocket computer has two registers, PC and A. It starts with PC 0 and A 0, this unit's own starting values, so the first fetch is from cell 0. During each fetch it adds 1 to the PC, so while the instruction runs the PC names the next cell, unless the instruction is a jump that writes a new address into it; the instruction cycle on many processors moves the PC on in the same way. [src:wp-instruction-cycle]

Remember one sentence: fetch at the PC, add one to the PC, decode, execute. To look it up, see the Wikipedia article Instruction cycle. [src:wp-instruction-cycle]

## Picture

```quarry-visual
caption: The add-two-numbers program in cells 0 to 3; cell 13 holds 0, cell 14 holds 5 and cell 15 holds 3
alt: A table of the first four cells of the Pocket computer's memory, with their bits. Cell 0 holds LOAD 14, cell 1 holds ADD 15, cell 2 holds STORE 13 and cell 3 holds HALT. Elsewhere, cell 13 holds 0, cell 14 holds the number 5 and cell 15 holds 3. The STORE row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Cell
    - Bits
    - Means
    rows:
    - - "0"
      - "00011110"
      - LOAD 14
    - - "1"
      - "00101111"
      - ADD 15
    - - "2"
      - "01001101"
      - STORE 13
    - - "3"
      - "00000000"
      - HALT
    focus:
    - 3
  alt: A table of the first four cells of the Pocket computer's memory, with their bits. Cell 0 holds LOAD 14, cell 1 holds ADD 15, cell 2 holds STORE 13 and cell 3 holds HALT. Elsewhere, cell 13 holds 0, cell 14 holds the number 5 and cell 15 holds 3. The STORE row is marked.
```

![A table of the first four cells of the Pocket computer's memory, with their bits. Cell 0 holds LOAD 14, cell 1 holds ADD 15, cell 2 holds STORE 13 and cell 3 holds HALT. Elsewhere, cell 13 holds 0, cell 14 holds the number 5 and cell 15 holds 3. The STORE row is marked.](./assets/diagrams/trace-registers-and-a-memory-address-picture-1.svg)

## Why it works

Registers are the fastest storage a computer has, and a processor works on values there rather than in main memory. [src:wp-computer-data-storage] [src:wp-processor-register] Every instruction of this program but HALT names its cell by address, so the same program adds other numbers put in cells 14 and 15: LOAD 14 and ADD 15 read the cells they name, and STORE 13 writes A into the cell it names.

Processors store results from registers back in main memory. [src:wp-processor-register] On the Pocket computer STORE copies, so after STORE 13, A still holds 8 and cell 13 holds 8 as well.

A processor fetches instructions one after another from memory unless an instruction changes the PC, so moving the PC on at each fetch is what walks the machine through the program in order. [src:wp-program-counter]

## The rule

Each cycle of the Pocket computer fetches the instruction in the cell the PC names, adds 1 to the PC, decodes the instruction and executes it, until HALT. LOAD, ADD and SUB write a new value into A; STORE writes a cell and leaves A as it was. [src:toy-machine]

## How to do it

1. Write the starting state: PC 0, A 0, and every cell the program reads or writes; here cell 13 holds 0 at the start.
2. Fetch the instruction in the cell the PC names, and add 1 to the PC.
3. Decode it and carry it out, writing down A and any cell that changes.
4. Repeat until a HALT has been fetched and carried out.

## Trace

```quarry-trace
caption: Trace the add-two-numbers program on the Pocket computer
columns:
- Fetch at
- Instruction
- PC after
- A
- Cell 13
rows:
- cells:
  - "0"
  - LOAD 14
  - "1"
  - "5"
  - "0"
  text: The fetch moves the PC to 1. A gets the 5 in cell 14.
- cells:
  - "1"
  - ADD 15
  - "2"
  - "8"
  - "0"
  text: "5 + 3 is 8."
- cells:
  - "2"
  - STORE 13
  - "3"
  - "8"
  - "8"
  text: Cell 13 gets a copy of A; A keeps 8.
- cells:
  - "3"
  - HALT
  - "4"
  - "8"
  - "8"
  text: The fetch still moves the PC on, then the machine stops.
```

## The trap

In this program, which has no jump, forgetting to add 1 to the PC makes a trace fetch LOAD 14 again and again.

LOAD 14 copies the number in cell 14; it does not put the number 14 into A. An address names a place, and the place holds the value. [src:toy-machine]

## Quick checks

```quarry-quick
- id: computer-science-foundations/instructions-and-running-programs/trace-registers-and-a-memory-address/other-numbers
  q: Cell 14 holds 7 and cell 15 holds 2, and the same four-instruction Pocket computer program runs. What is in cell 13 when it halts?
  a: "9."
  why: LOAD 14 puts 7 in A, ADD 15 makes it 9, and STORE 13 copies 9 into cell 13.
  cite: wp-instruction-cycle
- id: computer-science-foundations/instructions-and-running-programs/trace-registers-and-a-memory-address/pc-during-add
  q: On the Pocket computer the PC holds 6, and cell 6 holds ADD 12. What does the PC hold while the ADD is carried out?
  a: "7."
  why: The fetch adds 1 to the PC, so it already names the next cell.
  cite: wp-program-counter
```
