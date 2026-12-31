---
id: ff463040-9cf1-5148-98df-a1203cb1c0f8
slug: decode-an-invented-instruction
title: Decode an invented instruction
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/instructions-and-running-programs/decode-an-invented-instruction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: toy-machine
    publisher: Robert Sedgewick and Kevin Wayne, Princeton University
    title: 'Computer Science: An Interdisciplinary Approach, booksite, 6.2 TOY Machine'
    url: https://introcs.cs.princeton.edu/java/62toy/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: uvm-fetch-decode-execute
    publisher: Surya Malik and Clayton Cafiero, University of Vermont
    title: 'CS 2210 Computer Organization: Fetch, decode, execute (repeat!)'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/02_basics_of_architecture/fetch_decode_execute.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: wp-mips
    publisher: Wikipedia contributors
    title: 'Wikipedia: MIPS architecture'
    url: https://en.wikipedia.org/wiki/MIPS_architecture
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-instruction-cycle
    publisher: Wikipedia contributors
    title: 'Wikipedia: Instruction cycle'
    url: https://en.wikipedia.org/wiki/Instruction_cycle
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-program-counter
    publisher: Wikipedia contributors
    title: 'Wikipedia: Program counter'
    url: https://en.wikipedia.org/wiki/Program_counter
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-processor-register
    publisher: Wikipedia contributors
    title: 'Wikipedia: Processor register'
    url: https://en.wikipedia.org/wiki/Processor_register
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-computer-data-storage
    publisher: Wikipedia contributors
    title: 'Wikipedia: Computer data storage'
    url: https://en.wikipedia.org/wiki/Computer_data_storage
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-random-access-memory
    publisher: Wikipedia contributors
    title: 'Wikipedia: Random-access memory'
    url: https://en.wikipedia.org/wiki/Random-access_memory
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
---

# Decode an invented instruction

## In plain words

A note in a club's own shorthand makes sense only to members who know the shorthand.

A processor carries out only the instructions of its own **instruction set**: a list of operations, such as putting values into registers, adding them, saving them to memory and jumping to another instruction. [src:toy-machine] Each instruction is stored as bits. Decoding it means working out from those bits what operation it asks for, its **operation code**, and what that operation works on. [src:uvm-fetch-decode-execute]

This unit uses an invented machine, the **Pocket computer**, whose rules are the unit's own. Its memory has 16 cells, numbered 0 to 15; a cell's number is its **address**, the number a processor sends to memory to say which place it means. [src:wp-computer-data-storage] Each cell holds 8 bits. An instruction's first 4 bits are its operation code and its last 4 bits are an address, read as a binary number: like a real instruction, it holds a code for the operation and what the operation works on. [src:wp-instruction-cycle] The codes are the unit's own: 0001 LOAD, 0010 ADD, 0011 SUB, 0100 STORE, 0101 JUMP, 0110 JUMPZERO and 0000 HALT; each binary code names one operation, as the operation code of a real instruction does. [src:uvm-fetch-decode-execute] The processor holds the number it is working on in A, a **register**: a small, fast storage place inside the processor. [src:wp-processor-register] [src:wp-computer-data-storage] Below, n stands for the address in an instruction's last 4 bits. LOAD n copies the number in cell n into A, ADD n adds it to A, SUB n subtracts it from A and STORE n copies A into cell n. JUMP n makes cell n the next instruction to run, and JUMPZERO n does so only when A is 0: a jump writes a new address into the program counter, the register that holds the address of the next instruction, and a conditional jump does so only when its condition holds. [src:wp-program-counter] HALT stops the machine and does not use its address bits. Real instruction sets, such as MIPS, also have instructions that load values into registers, add them, save them to memory and jump. [src:wp-mips]

Remember one sentence: the first four bits say what to do, the last four give the address it uses, a cell to read or write or a cell to jump to; HALT ignores them. To look up decoding, see the decode stage in the Wikipedia article Instruction cycle.

## Picture

```quarry-visual
caption: The Pocket computer instruction 0010 1101 split into its operation code and its address
alt: A table of one instruction of the Pocket computer split in two. The first four bits, 0010, are the operation code, ADD. The last four bits, 1101, are the address 13. Together, 0010 1101 is the instruction ADD 13. The last row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Bits
    - Part
    - Reads as
    rows:
    - - "0010"
      - operation code
      - ADD
    - - "1101"
      - address
      - "13"
    - - "0010 1101"
      - instruction
      - ADD 13
    focus:
    - 3
  alt: A table of one instruction of the Pocket computer split in two. The first four bits, 0010, are the operation code, ADD. The last four bits, 1101, are the address 13. Together, 0010 1101 is the instruction ADD 13. The last row is marked.
```

![A table of one instruction of the Pocket computer split in two. The first four bits, 0010, are the operation code, ADD. The last four bits, 1101, are the address 13. Together, 0010 1101 is the instruction ADD 13. The last row is marked.](./assets/diagrams/decode-an-invented-instruction-picture-1.svg)

## Why it works

Splitting the 8 bits at a fixed place makes decoding mechanical: the code picks the operation, and for every operation but HALT the address bits pick the cell. Four address bits give 2 × 2 × 2 × 2 = 16 different addresses, as the unit Information in bits showed for any 4 bits, which is why the Pocket computer has 16 cells: in a memory, each combination of address bits selects its own cells, so 4 address bits can name 16 places. [src:wp-random-access-memory]

Instructions and numbers sit side by side in one memory, both as bits: in a stored-program computer a single memory holds both the instructions and ordinary data. [src:toy-machine] So the cell 0010 1110 is the instruction ADD 14 when the processor fetches it as an instruction, and the number 46 when a LOAD reads it as data. [src:toy-machine]

## The rule

On the Pocket computer an instruction is 8 bits: the first 4 are the operation code, read in the unit's list of codes, and the last 4 are an address from 0 to 15, read as a binary number, which HALT ignores. Instructions and numbers share one memory. [src:wp-program-counter]

## How to do it

1. Split the 8 bits into the first 4 and the last 4.
2. Look up the first 4 in the unit's list of operation codes.
3. Unless the code is HALT, read the last 4 as a binary number with place values 8, 4, 2 and 1: that is the address.
4. Say the instruction in words, such as ADD 13: add the number in cell 13 to A.

## Trace

```quarry-trace
caption: Decode the Pocket computer instruction 0010 1101
columns:
- Step
- Result
rows:
- cells:
  - split
  - "0010 | 1101"
  text: The first 4 bits are the code and the last 4 the address.
- cells:
  - code
  - "0010 = ADD"
  text: The unit's list of codes gives ADD for 0010.
- cells:
  - address
  - "8 + 4 + 1 = 13"
  text: "1101 has 1s at the places worth 8, 4 and 1."
- cells:
  - meaning
  - ADD 13
  text: Add the number in cell 13 to A.
```

## The trap

Reading all 8 bits as one number gives 45 for 0010 1101: a value, not an instruction. Split the bits first. The same bits act as an instruction only when the processor fetches them as one. [src:toy-machine]

Reading the address bits from the wrong end turns 1101 into 1011, which is 11 instead of 13, so the ADD would read cell 11 instead of cell 13.

## Quick checks

```quarry-quick
- id: computer-science-foundations/instructions-and-running-programs/decode-an-invented-instruction/store-three
  q: On this unit's Pocket computer, what does the instruction 0100 0011 tell the machine to do?
  a: 'STORE 3: copy the number in A into cell 3.'
  why: "0100 is STORE in the unit's list of codes, and 0011 is 2 + 1 = 3."
  cite: toy-machine
- id: computer-science-foundations/instructions-and-running-programs/decode-an-invented-instruction/jump-nine
  q: Write the 8 bits of the Pocket computer instruction JUMP 9.
  a: "0101 1001."
  why: JUMP is 0101 in the unit's list of codes, and 9 is 8 + 1, which is 1001 in four bits.
  cite: toy-machine
```
