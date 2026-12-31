---
id: e9c13ae1-552d-5860-8283-20bf877cda4e
slug: interleave-two-ready-tasks
title: Interleave two ready tasks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/instructions-and-running-programs/interleave-two-ready-tasks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-computer-multitasking
    publisher: Wikipedia contributors
    title: 'Wikipedia: Computer multitasking'
    url: https://en.wikipedia.org/wiki/Computer_multitasking
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
  - id: wp-context-switch
    publisher: Wikipedia contributors
    title: 'Wikipedia: Context switch'
    url: https://en.wikipedia.org/wiki/Context_switch
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: openstax-processes
    publisher: OpenStax, Rice University
    title: Introduction to Computer Science, 6.3 Processes and Concurrency
    url: https://openstax.org/books/introduction-computer-science/pages/6-3-processes-and-concurrency
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Interleave two ready tasks

## In plain words

A chess player plays two boards at once, making a move on one and then on the other; each board keeps its own game where it was left.

A computer with one processor can still run several tasks over the same period by switching between them: **multitasking**. To switch, it saves the running task's state, including the contents of its registers, loads the saved state of another task and carries on with that one; this is a **context switch**. [src:wp-computer-multitasking]

In this lesson the Pocket computer runs two tasks. Task X, in cells 0 to 3, is LOAD 14, ADD 14, STORE 12, HALT; task Y, in cells 4 to 7, is LOAD 15, ADD 15, STORE 13, HALT. A task's state is its PC and its A, the registers a context switch saves. [src:wp-context-switch] The tasks take turns of 2 instructions each, X first, which is this lesson's own setting where a real system may switch tasks at fixed intervals of time; after each turn the machine saves that task's PC and A and, if the other task has not yet halted, loads the other's. [src:wp-computer-multitasking] HALT ends the task that runs it, and the run ends once both tasks have halted.

Remember one sentence: a task can be paused because its PC and registers are saved. To look it up, see the Wikipedia article Context switch. [src:wp-context-switch]

## Picture

```quarry-visual
caption: Four turns of two Pocket computer tasks sharing one processor
alt: A table of four turns. In turn 1 task X runs and is saved with PC 2 and A 4. In turn 2 task Y runs and is saved with PC 6 and A 10. In turn 3 task X is restored, halts and is saved with PC 4 and A 4. In turn 4 task Y is restored, halts and is saved with PC 8 and A 10. The third turn is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Turn
    - Task
    - Saved after
    rows:
    - - "1"
      - X
      - 'X: PC 2, A 4'
    - - "2"
      - "Y"
      - 'Y: PC 6, A 10'
    - - "3"
      - X
      - 'X: PC 4, A 4'
    - - "4"
      - "Y"
      - 'Y: PC 8, A 10'
    focus:
    - 3
  alt: A table of four turns. In turn 1 task X runs and is saved with PC 2 and A 4. In turn 2 task Y runs and is saved with PC 6 and A 10. In turn 3 task X is restored, halts and is saved with PC 4 and A 4. In turn 4 task Y is restored, halts and is saved with PC 8 and A 10. The third turn is marked.
```

![A table of four turns. In turn 1 task X runs and is saved with PC 2 and A 4. In turn 2 task Y runs and is saved with PC 6 and A 10. In turn 3 task X is restored, halts and is saved with PC 4 and A 4. In turn 4 task Y is restored, halts and is saved with PC 8 and A 10. The third turn is marked.](./assets/diagrams/interleave-two-ready-tasks-picture-1.svg)

## Why it works

If the switches did not save and restore A, Y's run would leave its 10 in A, and X's STORE would write 10 instead of X's 4. Saving and restoring the registers at each switch keeps the tasks apart although they share one A. [src:wp-context-switch] [src:openstax-processes]

Each task here ends with the results it would have had running alone; only the order of the instructions across the two tasks changes. Multitasking does not need tasks to run at exactly the same moment: it lets more than one task advance over a period of time. [src:wp-computer-multitasking]

## The rule

To interleave two tasks on one processor, run one for its turn, save its PC and registers, load the other's saved PC and registers, and continue it. [src:wp-context-switch] In this unit's runs the tasks use different cells, so each ends with the results it would have had alone.

## How to do it

1. Give each task a saved state: its starting PC, and A 0.
2. Load task X's state and run its turn; X goes first.
3. Save its PC and A, then load the other task's saved PC and A, unless that task has already run its HALT.
4. Repeat: run the loaded task's turn, save its PC and A, and load the other task's saved PC and A if that task has not yet run its HALT, until both tasks have run their HALT.

## Trace

```quarry-trace
caption: Trace tasks X (cells 0 to 3) and Y (cells 4 to 7) in turns of two, with cell 14 holding 2 and cell 15 holding 5
columns:
- Turn
- Ran
- A at end
- Saved or result
rows:
- cells:
  - "1 (X)"
  - LOAD 14, ADD 14
  - "4"
  - 'X: PC 2, A 4'
  text: 'X starts at PC 0: 2 + 2 is 4. Its PC and A are saved.'
- cells:
  - "2 (Y)"
  - LOAD 15, ADD 15
  - "10"
  - 'Y: PC 6, A 10'
  text: 'Y starts at PC 4 with A 0: 5 + 5 is 10. Its state is saved.'
- cells:
  - "3 (X)"
  - STORE 12, HALT
  - "4"
  - cell 12 = 4
  text: X's PC 2 and A 4 are restored, so X stores its own 4.
- cells:
  - "4 (Y)"
  - STORE 13, HALT
  - "10"
  - cell 13 = 10
  text: Y's PC 6 and A 10 are restored, and Y stores 10.
```

## The trap

Saving the PC but not A loses the sum X has worked out and still needs for STORE 12: X would resume with Y's 10 in A and store 10 into cell 12.

Restoring the wrong saved state sends a task down the other's instructions: if Y's second turn began from the state X saved after its first turn, PC 2, in place of Y's own PC 6, Y would run X's STORE 12 instead of its own STORE 13. Each task resumes from its own saved PC and A. [src:wp-context-switch]

## Quick checks

```quarry-quick
- id: computer-science-foundations/instructions-and-running-programs/interleave-two-ready-tasks/restore-a
  q: Task X is paused on the Pocket computer after LOAD 14 and ADD 14, with A holding 4. Task Y then leaves 10 in A. What must A hold when X's STORE 12 runs?
  a: "4, X's saved A."
  why: A context switch restores the paused task's saved registers, so X continues as if Y had not run.
  cite: wp-computer-multitasking
- id: computer-science-foundations/instructions-and-running-programs/interleave-two-ready-tasks/one-processor
  q: Does a computer need two processors to run two tasks during the same minute?
  a: No. One processor can switch between them, so both advance during the minute.
  why: Multitasking lets more than one task advance over a period of time without running them at exactly the same moment.
  cite: wp-computer-multitasking
```
