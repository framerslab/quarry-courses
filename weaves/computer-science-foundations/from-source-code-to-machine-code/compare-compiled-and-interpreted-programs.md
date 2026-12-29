---
id: "8dedcf73-707b-5940-a762-cd67d84bb75c"
slug: compare-compiled-and-interpreted-programs
title: Compare compiled and interpreted programs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/from-source-code-to-machine-code/compare-compiled-and-interpreted-programs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fg-process
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Programming Languages, 3.4 How does the computer process your program?'
    url: https://github.com/uccser/cs-field-guide/blob/develop/csfieldguide/chapters/content/en/programming-languages/sections/how-does-the-computer-process-your-program.md
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-interpreter
    publisher: Wikipedia contributors
    title: 'Wikipedia: Interpreter (computing)'
    url: https://en.wikipedia.org/wiki/Interpreter_(computing)
    accessed: "2026-12-05"
    license: CC BY-SA 4.0
---

# Compare compiled and interpreted programs

## In plain words

A printed timetable is made once and kept; a guide beside you works out each step again on every trip.

This lesson runs the same two-line program, `c = a + b` and `d = c + c`, through the unit's own compiler and its own interpreter. The cell numbers and codes in this lesson follow rules this unit and the previous one made up for practice, so no source is cited for them. The compiler leaves seven instructions in cells 0 to 6, and the Pocket computer can run them again on new numbers with no compiler present. The interpreter keeps no instructions, so every run needs the interpreter and the two lines again.

In the Field Guide's account, a program in machine code can be handed to people who have no interpreter for its language, without giving them its **source code**, the program text the programmer writes. [src:fg-process] It adds that most modern languages mix the two: most Java programs are compiled to an intermediate language, **bytecode**, which an interpreter then runs. [src:fg-process]

Remember one sentence: the unit's compiler leaves machine code behind; its interpreter leaves only the results. To look it up, see section 3.4 of the Field Guide's chapter on programming languages.

## Picture

```quarry-visual
caption: The unit's compiler and interpreter on the same two-line program
alt: A table comparing the unit's compiler and interpreter on the program c = a + b, d = c + c. After a run, both have left the results in c and d; the compiler has also left 7 instructions, and the interpreter no code. To run again, the compiled program needs only the Pocket computer, while the interpreted one needs the interpreter and the two lines. The compiler works the lines out once; the interpreter works them out on every run. The first row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Question
    - Compiler
    - Interpreter
    rows:
    - - code kept
      - "7 instructions"
      - no code
    - - rerun needs
      - Pocket computer
      - it + the lines
    - - line work
      - once
      - every run
    focus:
    - 1
  alt: A table comparing the unit's compiler and interpreter on the program c = a + b, d = c + c. After a run, both have left the results in c and d; the compiler has also left 7 instructions, and the interpreter no code. To run again, the compiled program needs only the Pocket computer, while the interpreted one needs the interpreter and the two lines. The compiler works the lines out once; the interpreter works them out on every run. The first row is marked.
```

![A table comparing the unit's compiler and interpreter on the program c = a + b, d = c + c. After a run, both have left the results in c and d; the compiler has also left 7 instructions, and the interpreter no code. To run again, the compiled program needs only the Pocket computer, while the interpreted one needs the interpreter and the two lines. The compiler works the lines out once; the interpreter works them out on every run. The first row is marked.](./assets/diagrams/compare-compiled-and-interpreted-programs-picture-1.svg)

## Why it works

The unit's compiler does its translation in an extra phase before the first run, as in the Field Guide's account of compiling. [src:fg-process] Its output, the instructions in cells 0 to 6, is all the Pocket computer needs to run the program again on new numbers. The unit's interpreter works the lines out while the program runs, so every run works them out again, and each run needs the interpreter present.

The Field Guide names Scratch and Alice as interpreted languages used for teaching, and PHP, Ruby and Python as languages used for short scripts. [src:fg-process] An interpreter may first translate source code into an intermediate form such as bytecode. [src:wp-interpreter]

## The rule

In this unit, the compiler translates once and leaves machine code that runs again with no compiler present, while the interpreter works each line out on every run and keeps no machine code. Most modern languages mix the two, for example Java compiled to bytecode that an interpreter runs. [src:fg-process]

## How to do it

1. Run the program once each way on the same numbers.
2. After each run, list what is left: both leave their results in c and d, and the compiled run also leaves its instructions in cells 0 to 6.
3. To run again on new numbers, note what each way needs: the Pocket computer alone, or the interpreter and the lines.

## Trace

```quarry-trace
caption: Trace two runs of c = a + b, d = c + c, compiled and interpreted
columns:
- When
- Compiled
- Interpreted
rows:
- cells:
  - before run 1
  - "7 instructions written"
  - nothing written
  text: The compiler's phase comes before the first run. [src:fg-process]
- cells:
  - run 1, a = 5, b = 3
  - d = 16
  - d = 16
  text: Both ways give the same result.
- cells:
  - run 2, a = 2, b = 4
  - d = 12, same 7 instructions
  - d = 12, lines worked out again
  text: The compiled instructions run again; the interpreter repeats its work.
```

## The trap

Both ways give the same results for this program: the difference is when the lines are worked out and what is kept, not what the program computes.

A language is not always either compiled or interpreted: the Field Guide notes that most modern languages mix the two, such as Java with its bytecode. [src:fg-process]

## Quick checks

```quarry-quick
- id: computer-science-foundations/from-source-code-to-machine-code/compare-compiled-and-interpreted-programs/third-run
  q: The unit's compiled two-line program runs a third time, on a = 1 and b = 1. Is the compiler needed for that run?
  a: No.
  why: The seven instructions are still in cells 0 to 6, and the Pocket computer runs them.
  cite: fg-process
- id: computer-science-foundations/from-source-code-to-machine-code/compare-compiled-and-interpreted-programs/java-steps
  q: Most Java programs pass through two steps before their work is done. What are they?
  a: They are compiled to bytecode, and an interpreter runs the bytecode.
  why: The Field Guide gives Java as a language that mixes compiling and interpreting.
  cite: fg-process
```
