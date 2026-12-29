---
id: "901d79eb-f320-5239-beee-55d98307d6aa"
slug: compile-a-program-before-it-runs
title: Compile a program before it runs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/from-source-code-to-machine-code/compile-a-program-before-it-runs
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
  - id: wp-compiler
    publisher: Wikipedia contributors
    title: 'Wikipedia: Compiler'
    url: https://en.wikipedia.org/wiki/Compiler
    accessed: "2026-12-05"
    license: CC BY-SA 4.0
  - id: think-java-compiling
    publisher: Allen Downey and Chris Mayfield
    title: 'Think Java, 2nd edition: 1.4 Compiling Java Programs'
    url: https://chrismayfield.github.io/ThinkJava2/ch01.html#compiling-java-programs
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Compile a program before it runs

## In plain words

A translator turns a whole book into another language before anyone reads the copy.

A **compiler** is a program that translates a program from its source language into another language, its target. [src:wp-compiler] The Field Guide describes a compiler that converts your program to machine language, which is then run on the computer. [src:fg-process] The cell numbers and codes in this lesson follow rules this unit and the previous one made up for practice, so no source is cited for them. This unit's compiler works that way: it turns the two-line program `c = a + b` and `d = c + c` into seven instructions in cells 0 to 6, ending with HALT. The Pocket computer then runs those cells, and it can run them again on new numbers in a and b without compiling again.

Remember one sentence: compile the whole program first, then run the machine code. To look it up, see section 3.4 of the Field Guide's chapter on programming languages. [src:fg-process]

## Picture

```quarry-visual
caption: Where a compiler puts the instructions of a two-line program
alt: A table of a two-line program and its compiled instructions. The line c = a + b becomes LOAD, ADD and STORE in cells 0 to 2. The line d = c + c becomes LOAD, ADD and STORE in cells 3 to 5. The end of the program becomes HALT in cell 6. The second row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - Cells
    - Instructions
    rows:
    - - c = a + b
      - "0 to 2"
      - LOAD ADD STORE
    - - d = c + c
      - "3 to 5"
      - LOAD ADD STORE
    - - (end)
      - "6"
      - HALT
    focus:
    - 2
  alt: A table of a two-line program and its compiled instructions. The line c = a + b becomes LOAD, ADD and STORE in cells 0 to 2. The line d = c + c becomes LOAD, ADD and STORE in cells 3 to 5. The end of the program becomes HALT in cell 6. The second row is marked.
```

![A table of a two-line program and its compiled instructions. The line c = a + b becomes LOAD, ADD and STORE in cells 0 to 2. The line d = c + c becomes LOAD, ADD and STORE in cells 3 to 5. The end of the program becomes HALT in cell 6. The second row is marked.](./assets/diagrams/compile-a-program-before-it-runs-picture-1.svg)

## Why it works

This unit's compiler works on the program as a whole, so the machine code exists before the first instruction runs. [src:think-java-compiling] The data is then given to that machine code program, which produces the result; [src:fg-process] the program is not translated again for each run. [src:think-java-compiling]

In this unit the compiler places the instructions in cells from 0 in the order of the lines, three for each line with arithmetic and one HALT at the end, and the Pocket computer starts each run at cell 0. These placement rules are this unit's own. With a = 5 and b = 3 it leaves 8 in c and 16 in d.

## The rule

This unit's compiler translates the whole line program into Pocket computer machine code before it runs: the compiled lines fill cells from 0 in order, and HALT follows the last line. The machine code then runs on the data and can run again without being translated again. [src:think-java-compiling]

## How to do it

1. Translate each line in order with the rule of the previous lesson.
2. Write the instructions into cells 0, 1, 2 and on, line after line, and add HALT after the last line.
3. Run the cells on the Pocket computer from cell 0, with the starting numbers in the data cells.
4. To run on new numbers, change only the data cells and run the same instructions again.

## Trace

```quarry-trace
caption: Trace the compiled program with a = 5 and b = 3
columns:
- Cell
- Instruction
- A
- Changed
rows:
- cells:
  - "0"
  - LOAD 14
  - "5"
  - —
  text: a is loaded.
- cells:
  - "1"
  - ADD 15
  - "8"
  - —
  text: b is added.
- cells:
  - "2"
  - STORE 13
  - "8"
  - c = 8
  text: The first line's result is stored in c.
- cells:
  - "3"
  - LOAD 13
  - "8"
  - —
  text: The second line starts by loading c.
- cells:
  - "4"
  - ADD 13
  - "16"
  - —
  text: c is added to itself.
- cells:
  - "5"
  - STORE 12
  - "16"
  - d = 16
  text: The result is stored in d.
- cells:
  - "6"
  - HALT
  - "16"
  - —
  text: The machine stops.
```

## The trap

Running the compiled program again does not compile it again [src:think-java-compiling]: the seven instructions stay in cells 0 to 6, and only the data cells change.

The compiler does not run the program: it only writes the instructions. [src:fg-process] Nothing in c or d changes until the Pocket computer runs them.

## Quick checks

```quarry-quick
- id: computer-science-foundations/from-source-code-to-machine-code/compile-a-program-before-it-runs/three-lines
  q: In this unit, a program has three lines, each of the form `x = y + z`. How many cells do its compiled instructions fill, HALT included?
  a: "10."
  why: Each line becomes three instructions, 9 in all, and HALT adds one.
  cite: fg-process
- id: computer-science-foundations/from-source-code-to-machine-code/compile-a-program-before-it-runs/new-numbers
  q: The compiled two-line program runs again with a = 2 and b = 4. What does d hold when it halts?
  a: "12."
  why: c becomes 2 + 4 = 6, and d becomes 6 + 6 = 12; the same instructions run on the new numbers.
  cite: fg-process
```
