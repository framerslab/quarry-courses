---
id: b02eb49d-e13b-5441-8044-27d5d2b728da
slug: give-each-process-its-own-memory
title: Give each process its own memory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/operating-systems/give-each-process-its-own-memory
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-virtual-memory
    publisher: Wikipedia contributors
    title: 'Wikipedia: Virtual memory'
    url: https://en.wikipedia.org/wiki/Virtual_memory
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-process-state
    publisher: Wikipedia contributors
    title: 'Wikipedia: Process state'
    url: https://en.wikipedia.org/wiki/Process_state
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-operating-system
    publisher: Wikipedia contributors
    title: 'Wikipedia: Operating system'
    url: https://en.wikipedia.org/wiki/Operating_system
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
---

# Give each process its own memory

## In plain words

Two letters can both be addressed to Flat 1 if they go to different buildings, and the post office knows which building is meant.

With **virtual memory**, the operating system maps the memory addresses a program uses, called **virtual addresses**, to **physical addresses** in the computer's memory. [src:wp-virtual-memory] Each process can then have its own address space, and the operating system decides which part of real memory stands behind it. [src:wp-virtual-memory]

Remember one sentence: the program names a virtual address, and the operating system finds the physical one. To look it up, see the opening of Wikipedia's article Virtual memory. [src:wp-virtual-memory]

## Picture

```quarry-visual
caption: Two processes using the same virtual address [src:wp-virtual-memory]
alt: A table of two processes that both use virtual address 100. In this lesson's invented map, process A's addresses start at physical address 1000, so its address 100 is physical address 1100; process B's start at 2000, so its address 100 is physical address 2100. The second row is marked. [src:wp-virtual-memory]
drawing:
  kind: value_rows
  params:
    headings:
    - Process
    - Virtual
    - Physical
    rows:
    - - A
      - "100"
      - "1100"
    - - B
      - "100"
      - "2100"
    focus:
    - 2
  alt: A table of two processes that both use virtual address 100. In this lesson's invented map, process A's addresses start at physical address 1000, so its address 100 is physical address 1100; process B's start at 2000, so its address 100 is physical address 2100. The second row is marked. [src:wp-virtual-memory]
```

![A table of two processes that both use virtual address 100. In this lesson's invented map, process A's addresses start at physical address 1000, so its address 100 is physical address 1100; process B's start at 2000, so its address 100 is physical address 2100. The second row is marked.](./assets/diagrams/give-each-process-its-own-memory-picture-1.svg)

## Why it works

Because each process has its own address space, one process cannot reach the memory of another, which makes the computer more secure and keeps a fault in one program from damaging another. [src:wp-virtual-memory] [src:wp-process-state] Programs are easier to write, since each one can use addresses as if it had the memory to itself. [src:wp-virtual-memory]

Virtual memory can also give a program the use of more memory than the computer has, by keeping parts that are not in use on the disk. [src:wp-virtual-memory] [src:wp-operating-system] The map in this lesson, a starting physical address for each process, is the lesson's own invented one; real systems map memory in pieces.

## The rule

The operating system maps each virtual address a process uses to a physical address; the same virtual address in two processes maps to two different physical addresses, so each process has its own memory. [src:wp-virtual-memory]

## How to do it

1. Find the process that names the address.
2. Look up where that process's addresses start in physical memory, in this lesson's map.
3. Add the virtual address to that start to get the physical address.

## Trace

```quarry-trace
caption: 'Trace three memory accesses with this lesson''s map: A starts at 1000 and B at 2000 [src:wp-virtual-memory]'
columns:
- Process
- Virtual address
- Physical address
rows:
- cells:
  - A
  - "100"
  - "1100"
  text: A's addresses start at 1000, and 1000 + 100 is 1100. [src:wp-virtual-memory]
- cells:
  - B
  - "100"
  - "2100"
  text: B's start at 2000, so the same virtual address gives 2100. [src:wp-virtual-memory]
- cells:
  - A
  - "250"
  - "1250"
  text: "1000 + 250 is 1250, still inside A's own memory. [src:wp-virtual-memory]"
```

## The trap

In this lesson's map, two processes that use the same virtual address do not share memory: A's address 100 and B's address 100 are different physical places, and a write to one leaves the other unchanged. [src:wp-virtual-memory]

A program does not choose its physical addresses: it uses virtual ones, and the operating system, with the hardware, does the mapping. [src:wp-virtual-memory]

## Quick checks

```quarry-quick
- id: computer-science-foundations/operating-systems/give-each-process-its-own-memory/b-at-40
  q: In this lesson's map, B's addresses start at 2000. Which physical address is B's virtual address 40?
  a: "2040."
  why: The physical address is the start of B's memory plus the virtual address, 2000 + 40.
  cite: wp-virtual-memory
- id: computer-science-foundations/operating-systems/give-each-process-its-own-memory/same-address
  q: Process A writes 9 at its virtual address 100. Does that change what process B finds at its virtual address 100?
  a: No.
  why: The two virtual addresses map to different physical addresses, so each process has its own memory.
  cite: wp-virtual-memory
```
