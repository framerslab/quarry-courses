---
id: d703f346-511d-5989-ba79-bcc508544ce5
slug: follow-a-process-through-its-states
title: Follow a process through its states
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/operating-systems/follow-a-process-through-its-states
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-process
    publisher: Wikipedia contributors
    title: 'Wikipedia: Process (computing)'
    url: https://en.wikipedia.org/wiki/Process_(computing)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-process-state
    publisher: Wikipedia contributors
    title: 'Wikipedia: Process state'
    url: https://en.wikipedia.org/wiki/Process_state
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: dis-processes
    publisher: Suzanne J. Matthews, Tia Newhall and Kevin C. Webb
    title: 'Dive Into Systems: 13.2. Processes'
    url: https://diveintosystems.org/book/C13-OS/processes.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 4.0
---

# Follow a process through its states

## In plain words

A recipe in a book is not a meal; cooking it is, and the same recipe can be cooked twice at once in two kitchens.

A **process** is a program being executed. [src:wp-process] A program is a passive collection of instructions, usually in a file, and a process is those instructions being carried out after they are loaded into memory; opening a program twice often makes two processes. [src:wp-process] A process moves through **states**: **new** when it is created, **ready** when it waits for the processor, **running** while its instructions are carried out, **blocked** while it waits for something such as input, and **terminated** when it has finished. [src:wp-process-state]

Remember one sentence: one process at a time runs on each processor, and the ready ones wait their turn. To look it up, see Wikipedia's article Process state. [src:wp-process-state]

## Picture

```quarry-visual
caption: Four states of a process
alt: A table of four process states. A ready process waits to run on a processor. A running process runs on the processor now. A blocked process waits for an event, such as input. A terminated process has finished. The second row, running, is marked. [src:wp-process-state]
drawing:
  kind: value_rows
  params:
    headings:
    - State
    - The process
    rows:
    - - ready
      - waits to run
    - - running
      - runs now
    - - blocked
      - waits for event
    - - terminated
      - has finished
    focus:
    - 2
  alt: A table of four process states. A ready process waits to run on a processor. A running process runs on the processor now. A blocked process waits for an event, such as input. A terminated process has finished. The second row, running, is marked. [src:wp-process-state]
```

![A table of four process states. A ready process waits to run on a processor. A running process runs on the processor now. A blocked process waits for an event, such as input. A terminated process has finished. The second row, running, is marked.](./assets/diagrams/follow-a-process-through-its-states-picture-1.svg)

## Why it works

A processor runs at most one process at a time, so in a one-processor system every other process that could run is ready and waiting in a queue. [src:wp-process-state] A process that cannot go on until something happens outside it, such as a person typing or a printer becoming free, is blocked rather than ready, because giving it the processor would be of no use. [src:wp-process-state] [src:dis-processes]

When the event comes, a blocked process becomes ready again and waits for its turn; a running process that completes its work is terminated. [src:dis-processes] [src:wp-process-state]

## The rule

A process is new when created, ready while it waits for the processor, running while it executes, blocked while it waits for an outside event, and terminated when it finishes; at most one process runs on each processor. [src:wp-process-state]

## How to do it

1. Start the process in new, then move it to ready.
2. Move it to running when the processor is given to it.
3. Move it to blocked if it must wait for input or a device, and back to ready when the wait is over.
4. Move it to terminated when it finishes.

## Trace

```quarry-trace
caption: Trace a process that asks for a person's input
columns:
- Event
- State before
- State after
rows:
- cells:
  - admitted
  - new
  - ready
  text: A new process is admitted to the ready state. [src:wp-process-state]
- cells:
  - given the processor
  - ready
  - running
  text: A process runs when it is chosen for execution. [src:wp-process-state]
- cells:
  - asks for input
  - running
  - blocked
  text: It cannot go on without the input, so it blocks. [src:wp-process-state]
- cells:
  - input typed
  - blocked
  - ready
  text: The event has come, so it waits for the processor again. [src:dis-processes]
- cells:
  - given the processor
  - ready
  - running
  text: It is chosen again and carries on. [src:dis-processes]
- cells:
  - finishes
  - running
  - terminated
  text: Completing its work ends the process. [src:wp-process-state]
```

## The trap

A blocked process does not go straight back to running when its input comes: it becomes ready and waits for the processor like the others. [src:dis-processes]

A program and a process are not the same thing: one program opened twice can be two processes, each with its own memory and state. [src:wp-process]

## Quick checks

```quarry-quick
- id: computer-science-foundations/operating-systems/follow-a-process-through-its-states/how-many-running
  q: A computer has one processor and five processes that could all run. How many are running at one moment, and what are the others?
  a: One is running, and the other four are ready.
  why: A processor runs at most one process at a time, and processes waiting for it are ready.
  cite: wp-process-state
- id: computer-science-foundations/operating-systems/follow-a-process-through-its-states/waiting-for-a-printer
  q: A running process needs a printer that is busy. Which state does it move to?
  a: Blocked.
  why: A process that cannot go on without an outside event, such as a device becoming free, is blocked.
  cite: wp-process-state
```
