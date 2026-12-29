---
id: a2dbe654-1d24-522e-a24f-af44c605a041
slug: schedule-processes-round-robin
title: Schedule processes round robin
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/operating-systems/schedule-processes-round-robin
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-scheduling
    publisher: Wikipedia contributors
    title: 'Wikipedia: Scheduling (computing)'
    url: https://en.wikipedia.org/wiki/Scheduling_(computing)
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
  - id: wp-round-robin
    publisher: Wikipedia contributors
    title: 'Wikipedia: Round-robin scheduling'
    url: https://en.wikipedia.org/wiki/Round-robin_scheduling
    accessed: "2026-12-07"
    license: CC BY-SA 4.0
---

# Schedule processes round robin

## In plain words

Children sharing one swing each get a turn of the same length, and anyone who wants more goes to the back of the line.

**Scheduling** is assigning resources, such as the processor, to tasks, and it is done by a **scheduler**. [src:wp-scheduling] A **round-robin** scheduler gives each process a **time slice**, also called a quantum, in turn and in circular order, all of the same length and with no priority. [src:wp-round-robin] A process that has not finished when its slice ends is interrupted and waits for its next turn. [src:wp-round-robin]

Remember one sentence: each ready process gets one equal slice in turn until it finishes. To look it up, see Wikipedia's article Round-robin scheduling. [src:wp-round-robin]

## Picture

```quarry-visual
caption: Three processes scheduled round robin with 100 ms slices [src:wp-round-robin]
alt: A table of three processes that all arrive at time 0, scheduled round robin with slices of 100 milliseconds in the order P1, P2, P3. P1 needs 250 milliseconds of processor time and finishes at 500. P2 needs 100 and finishes at 200. P3 needs 150 and finishes at 450. The first row is marked. [src:wp-round-robin]
drawing:
  kind: value_rows
  params:
    headings:
    - Process
    - Needs
    - Finishes at
    rows:
    - - P1
      - "250 ms"
      - "500 ms"
    - - P2
      - "100 ms"
      - "200 ms"
    - - P3
      - "150 ms"
      - "450 ms"
    focus:
    - 1
  alt: A table of three processes that all arrive at time 0, scheduled round robin with slices of 100 milliseconds in the order P1, P2, P3. P1 needs 250 milliseconds of processor time and finishes at 500. P2 needs 100 and finishes at 200. P3 needs 150 and finishes at 450. The first row is marked. [src:wp-round-robin]
```

![A table of three processes that all arrive at time 0, scheduled round robin with slices of 100 milliseconds in the order P1, P2, P3. P1 needs 250 milliseconds of processor time and finishes at 500. P2 needs 100 and finishes at 200. P3 needs 150 and finishes at 450. The first row is marked.](./assets/diagrams/schedule-processes-round-robin-picture-1.svg)

## Why it works

Round robin is fair: each process gets an equal share in turn, and none waits forever, since every process in the queue comes to the front. [src:wp-round-robin] It is preemptive: the scheduler forces a process off the processor when its slice runs out, even if it could go on. [src:wp-round-robin]

A process that finishes, or blocks, before its slice is over gives up the processor at once, and the scheduler picks the next process in the queue. [src:wp-round-robin] Switching from one process to the next is a context switch, as the unit Instructions and running programs showed.

## The rule

In round-robin scheduling, the process at the front of the ready queue runs for at most one time slice; if it has not finished, it goes to the back of the queue, and the next process runs. [src:wp-round-robin]

## How to do it

1. Write the ready processes in a queue, in order, with the time each still needs.
2. Run the front process for one slice, or for less if it needs less, and take that time off what it needs.
3. If it still needs time, move it to the back of the queue; if not, write the time it finished.
4. Repeat until the queue is empty.

## Trace

```quarry-trace
caption: Trace the round-robin schedule in the picture, slices of 100 ms [src:wp-round-robin]
columns:
- Time (ms)
- Runs
- Still needs after
rows:
- cells:
  - "0 to 100"
  - P1
  - "150"
  text: P1 runs a whole slice, has 150 left and goes to the back. [src:wp-round-robin]
- cells:
  - "100 to 200"
  - P2
  - "0"
  text: P2 needs exactly one slice and finishes at 200. [src:wp-round-robin]
- cells:
  - "200 to 300"
  - P3
  - "50"
  text: P3 runs a whole slice, has 50 left and goes to the back. [src:wp-round-robin]
- cells:
  - "300 to 400"
  - P1
  - "50"
  text: P1 runs its second slice and has 50 left. [src:wp-round-robin]
- cells:
  - "400 to 450"
  - P3
  - "0"
  text: P3 needs only 50, finishes at 450 and gives up the rest of its slice. [src:wp-round-robin]
- cells:
  - "450 to 500"
  - P1
  - "0"
  text: P1 runs its last 50 and finishes at 500. [src:wp-round-robin]
```

## The trap

A process that needs less than a slice does not keep the processor for the whole slice: P3's last turn lasts 50 milliseconds, and P1 starts at 450, not at 500. [src:wp-round-robin]

Round robin gives no priority: a short process does not jump the queue, and P2 waits for P1's first slice even though it needs only one slice itself. [src:wp-round-robin]

## Quick checks

```quarry-quick
- id: computer-science-foundations/operating-systems/schedule-processes-round-robin/two-processes
  q: Two processes, A needing 200 ms and B needing 100 ms, are scheduled round robin with 100 ms slices, A first. When does each finish?
  a: B finishes at 200 ms, and A finishes at 300 ms.
  why: A runs 0 to 100 and goes to the back, B runs 100 to 200 and finishes, and A runs 200 to 300 and finishes.
  cite: wp-round-robin
- id: computer-science-foundations/operating-systems/schedule-processes-round-robin/slice-ends
  q: A process's slice ends before it has finished. Where does it go?
  a: To the back of the ready queue.
  why: Round robin interrupts a process at the end of its slice, and it waits for its next turn.
  cite: wp-round-robin
```
