---
id: b7bc8bf8-4508-551f-baf5-fae9306efaa7
slug: distinguish-working-memory-and-persistent-files
title: Distinguish working memory and persistent files
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/instructions-and-running-programs/distinguish-working-memory-and-persistent-files
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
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
  - id: stanford-hardware
    publisher: Stanford University
    title: CS101 Introduction to Computing Principles, Computer Hardware
    url: https://web.stanford.edu/class/cs101/hardware-1.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: waterloo-primary-memory
    publisher: University of Waterloo, School of Computer Science
    title: 'CS 100, Module 02: Primary Memory'
    url: https://student.cs.uwaterloo.ca/~cs100/content/02-04-memory.html
    accessed: "2026-12-25"
    license: All rights reserved
---

# Distinguish working memory and persistent files

## In plain words

A whiteboard is quick to write on and is wiped at night; a notebook in the drawer keeps what is written in it.

A computer's main memory, RAM, holds the programs and data in use, and the processor reads its instructions from there. RAM used as main memory is **volatile**: it loses what it holds when it is not powered. [src:wp-computer-data-storage] [src:wp-random-access-memory] Storage devices such as hard disk drives are **non-volatile**: they keep their contents when the computer is powered down, which is why files are kept there. [src:wp-computer-data-storage] [src:stanford-hardware]

A program kept on a disk is read from storage into RAM, and the processor fetches its instructions from there and executes them. [src:wp-computer-data-storage]

Remember one sentence: memory is for working, storage is for keeping. To look it up, see the Wikipedia article Computer data storage. [src:wp-computer-data-storage]

## Picture

```quarry-visual
caption: Where a computer holds data, and what is left after the power goes
alt: A table of two places a computer holds data. RAM is fast, and a hard disk is slower. What RAM holds is lost when the power goes; a hard disk keeps it. The hard disk row is marked. [src:wp-computer-data-storage]
drawing:
  kind: value_rows
  params:
    headings:
    - Kind
    - Speed
    - Power off
    rows:
    - - RAM
      - fast
      - lost
    - - hard disk
      - slower
      - kept
    focus:
    - 2
  alt: A table of two places a computer holds data. RAM is fast, and a hard disk is slower. What RAM holds is lost when the power goes; a hard disk keeps it. The hard disk row is marked. [src:wp-computer-data-storage]
```

![A table of two places a computer holds data. RAM is fast, and a hard disk is slower. What RAM holds is lost when the power goes; a hard disk keeps it. The hard disk row is marked.](./assets/diagrams/distinguish-working-memory-and-persistent-files-picture-1.svg)

## Why it works

Registers are the fastest storage of all, and RAM is much faster than a disk, so a program runs from memory and keeps its files on storage. [src:wp-computer-data-storage] [src:stanford-hardware]

Saving a file copies what is in memory onto storage. Anything typed after the last save exists only in memory, so it is lost if the power goes before the next save. [src:waterloo-primary-memory] [src:stanford-hardware]

## The rule

Main memory holds the running program and its data and loses them without power; storage keeps files when the computer is off. Work survives a power cut only once it has been saved to storage. [src:stanford-hardware]

## How to do it

1. For each piece of data, ask where it is held: in memory or in a file on storage.
2. Mark whatever is held only in memory as lost after a power cut.
3. Mark whatever was saved to a file as kept, in the version that was last saved.

## Trace

```quarry-trace
caption: Trace a short note through typing, saving and a power cut
columns:
- Event
- In memory
- In the file
rows:
- cells:
  - type milk
  - milk
  - no file
  text: The typing is held in memory only.
- cells:
  - save
  - milk
  - milk
  text: Saving copies the note into a file on storage. [src:waterloo-primary-memory]
- cells:
  - type , eggs
  - milk, eggs
  - milk
  text: The new words are in memory; the file still holds the saved version.
- cells:
  - power cut
  - nothing
  - milk
  text: Memory loses its contents; the file is kept. [src:wp-computer-data-storage]
- cells:
  - restart, open
  - milk
  - milk
  text: Opening the file reads the saved version back into memory.
```

## The trap

Seeing a document on the screen does not mean it is in a file: until it is saved, it is held in memory and is lost when the power goes. [src:waterloo-primary-memory] [src:stanford-hardware]

Some memory chips keep their contents without power, such as the read-only memory that holds a computer's start-up program. [src:wp-computer-data-storage] The main memory a program works in is the kind that loses them. [src:wp-random-access-memory]

## Quick checks

```quarry-quick
- id: computer-science-foundations/instructions-and-running-programs/distinguish-working-memory-and-persistent-files/after-the-cut
  q: A note holds milk, eggs and bread on screen. It was last saved when it held milk and eggs. The power goes. What does the note hold when it is opened again?
  a: Milk and eggs.
  why: The saved file is kept on storage; bread was only in memory, which loses its contents without power.
  cite: wp-computer-data-storage
- id: computer-science-foundations/instructions-and-running-programs/distinguish-working-memory-and-persistent-files/where-it-runs
  q: 'Where does a processor read a running program''s instructions from: the disk, or main memory?'
  a: Main memory; the program is read from storage into memory to run.
  why: The processor reads instructions from main memory, and a program is loaded there from storage.
  cite: wp-computer-data-storage
```
