---
id: e1e75754-d65a-5737-8f3a-dd7c483dc184
slug: say-what-an-operating-system-does
title: Say what an operating system does
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/operating-systems/say-what-an-operating-system-does
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-operating-system
    publisher: Wikipedia contributors
    title: 'Wikipedia: Operating system'
    url: https://en.wikipedia.org/wiki/Operating_system
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-application-software
    publisher: Wikipedia contributors
    title: 'Wikipedia: Application software'
    url: https://en.wikipedia.org/wiki/Application_software
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
---

# Say what an operating system does

## In plain words

A library's staff decide who uses which room and when, so that many readers can share one building.

An **operating system**, or OS, is system software that manages a computer's hardware and software resources and provides common services for programs. [src:wp-operating-system] It decides when each program gets time on the processor and space in memory, and it gives each one a share so that no program can take over the computer. [src:wp-operating-system] The part of the operating system that is always running is the **kernel**. [src:wp-operating-system]

Remember one sentence: the operating system shares out the computer and serves the programs. To look it up, see the opening of Wikipedia's article Operating system. [src:wp-operating-system]

## Picture

```quarry-visual
caption: Three resources an operating system shares among programs
alt: A table of three resources and what the operating system gives each program of them. Of the processor, it gives turns of time. Of memory, it gives each program a space of its own. Of the disk and the network, it gives a common way to use them. The first row is marked. [src:wp-operating-system]
drawing:
  kind: value_rows
  params:
    headings:
    - Resource
    - The OS gives
    rows:
    - - processor
      - turns of time
    - - memory
      - a space each
    - - disk, network
      - a common way
    focus:
    - 1
  alt: A table of three resources and what the operating system gives each program of them. Of the processor, it gives turns of time. Of memory, it gives each program a space of its own. Of the disk and the network, it gives a common way to use them. The first row is marked. [src:wp-operating-system]
```

![A table of three resources and what the operating system gives each program of them. Of the processor, it gives turns of time. Of memory, it gives each program a space of its own. Of the disk and the network, it gives a common way to use them. The first row is marked.](./assets/diagrams/say-what-an-operating-system-does-picture-1.svg)

## Why it works

People often want several programs to run at once, while the computer's hardware is limited, so the operating system gives each program a share of each resource. [src:wp-operating-system] For input, output and memory, it acts as an intermediary between programs and the hardware: a program asks the operating system for such a service with a **system call**. [src:wp-operating-system]

Because the operating system offers the same services on different machines, such as one way of reaching disks and networks, a program can run on different hardware without being rewritten. [src:wp-operating-system]

## The rule

An operating system manages the computer's resources, deciding which program gets processor time and memory and when, and it provides common services that programs ask for with system calls. [src:wp-operating-system]

## How to do it

1. Name the resource a program needs: processor time, memory, or a device such as a disk.
2. Say what the operating system decides about it: who gets it, how much and when.
3. For a device, say that the program asks the operating system with a system call, and the operating system does the work.

## Trace

```quarry-trace
caption: Trace a program that saves a file
columns:
- Who
- Does
- Resource
rows:
- cells:
  - program
  - makes a system call to save
  - —
  text: The program asks the operating system for the service. [src:wp-operating-system]
- cells:
  - operating system
  - writes the data to the disk
  - disk
  text: The operating system stands between the program and the hardware. [src:wp-operating-system]
- cells:
  - operating system
  - hands the processor to a waiting program
  - processor
  text: It decides which program gets processor time next. [src:wp-operating-system]
```

## The trap

The operating system is not the programs a person opens, such as a browser or a game: those are applications, and the operating system is the software that manages the computer for them. [src:wp-operating-system] [src:wp-application-software]

A program does not reach the disk or the network directly: it asks the operating system, which acts as the intermediary. [src:wp-operating-system]

## Quick checks

```quarry-quick
- id: computer-science-foundations/operating-systems/say-what-an-operating-system-does/two-programs
  q: Two programs want the processor at the same moment. What decides which one runs?
  a: The operating system.
  why: The operating system decides when each program receives processor time.
  cite: wp-operating-system
- id: computer-science-foundations/operating-systems/say-what-an-operating-system-does/system-call
  q: A program wants to read a file from the disk. What does it use to ask the operating system?
  a: A system call.
  why: A program asks the operating system for a service such as input or output with a system call.
  cite: wp-operating-system
```
