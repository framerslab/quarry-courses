---
id: "6be89395-5c5c-5f36-97af-fceed9dadec7"
slug: find-a-value-by-its-address
title: Find a value by its address
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/memory-from-gates/find-a-value-by-its-address
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-memory-address
    publisher: Wikipedia contributors
    title: 'Wikipedia: Memory address'
    url: https://en.wikipedia.org/wiki/Memory_address
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-ram
    publisher: Wikipedia contributors
    title: 'Wikipedia: Random-access memory'
    url: https://en.wikipedia.org/wiki/Random-access_memory
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-memory-cell
    publisher: Wikipedia contributors
    title: 'Wikipedia: Memory cell (computing)'
    url: https://en.wikipedia.org/wiki/Memory_cell_(computing)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: uvm-memory-interface
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 2210 Computer Organization: Memory interface'
    url: https://www.uvm.edu/~cbcafier/cs2210/content/07_memory_hierarchy/memory_interface.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: wp-little-man-computer
    publisher: Wikipedia contributors
    title: 'Wikipedia: Little Man Computer'
    url: https://en.wikipedia.org/wiki/Little_man_computer
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
    section: Instructions
---

# Find a value by its address

## In plain words

Numbered lockers let you go straight to locker 10 without opening the others first.

A computer's main memory is many **memory locations**, each with its own **address**, a number that names it. [src:wp-memory-address] **Writing** puts a value into the location at an address, and **reading** gives back the value stored there. [src:uvm-memory-interface] **Random-access memory**, RAM, can be read and changed in any order, and reading any location takes almost the same time wherever the data sits. [src:wp-ram]

Remember one sentence: the address says where, and reading or writing says what to do there. To look it up, see the opening of Wikipedia's article Memory address. [src:wp-memory-address] [src:uvm-memory-interface]

## Picture

```quarry-visual
caption: A memory of four locations with 2-bit addresses
alt: A table of a memory of four locations, each with a 2-bit address. Address 00 holds 5, address 01 holds 0, address 10 holds 7, and address 11 holds 2. The third row, address 10, is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Address
    - Holds
    rows:
    - - "00"
      - "5"
    - - "01"
      - "0"
    - - "10"
      - "7"
    - - "11"
      - "2"
    focus:
    - 3
  alt: A table of a memory of four locations, each with a 2-bit address. Address 00 holds 5, address 01 holds 0, address 10 holds 7, and address 11 holds 2. The third row, address 10, is marked.
```

![A table of a memory of four locations, each with a 2-bit address. Address 00 holds 5, address 01 holds 0, address 10 holds 7, and address 11 holds 2. The third row, address 10, is marked.](./assets/diagrams/find-a-value-by-its-address-picture-1.svg)

## Why it works

Addresses are fixed-length sequences of digits, handled as whole numbers, and a program uses them to store and fetch its data. [src:wp-memory-address] With addresses of n bits there are 2 to the power n different addresses, as the unit Information in bits showed for any n bits, so 2-bit addresses name four locations and 3-bit addresses eight.

RAM is normally volatile: what it stores is lost when the power is removed. [src:wp-ram] In static RAM, each memory cell is a kind of flip-flop. [src:wp-memory-cell]

## The rule

Writing a value at an address replaces what that location held; reading an address gives the value last written there and changes nothing. [src:wp-little-man-computer] [src:wp-memory-cell] With n address bits, a memory can name 2 to the power n locations.

## How to do it

1. Find the location whose address matches.
2. To write, replace that location's value with the new one.
3. To read, copy that location's value and leave it as it is.
4. Leave every other location unchanged.

## Trace

```quarry-trace
caption: Trace a write and two reads; the picture shows the memory after the write
columns:
- Operation
- Address
- Result
rows:
- cells:
  - write 7
  - "10"
  - "10 holds 7"
  text: Writing replaces what address 10 held with 7.
- cells:
  - read
  - "10"
  - "7"
  text: Reading address 10 gives the 7 written in the row before.
- cells:
  - read
  - "01"
  - "0"
  text: Address 01 was not written, so it still holds 0.
```

## The trap

An address is not the value stored there: address 10 is the binary number 2, and in the picture it holds 7. [src:wp-memory-address]

Reading does not remove a value: after address 10 is read it still holds 7, and only a write changes it. [src:wp-little-man-computer] [src:wp-memory-cell]

## Quick checks

```quarry-quick
- id: computer-science-foundations/memory-from-gates/find-a-value-by-its-address/three-bit-addresses
  q: A memory uses 3-bit addresses. How many locations can it name?
  a: "8."
  why: "3 bits have 2 to the power 3, which is 8, patterns, and each pattern is one address."
  cite: wp-memory-address
- id: computer-science-foundations/memory-from-gates/find-a-value-by-its-address/power-off
  q: A computer's RAM holds a document that was not saved, and the power is cut. What happens to the document in RAM?
  a: It is lost.
  why: RAM is normally volatile, so what it stores is lost when the power is removed.
  cite: wp-ram
```
