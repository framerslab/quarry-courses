---
id: ea804593-1cc8-57a8-9360-e638cadf110d
slug: interpret-a-program-one-line-at-a-time
title: Interpret a program one line at a time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/from-source-code-to-machine-code/interpret-a-program-one-line-at-a-time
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

# Interpret a program one line at a time

## In plain words

An interpreter at a meeting turns each sentence into the other language as soon as it is spoken.

An **interpreter** is a program that carries out a program without first compiling it to machine code. [src:wp-interpreter] The Field Guide describes one that reads your program line by line, works out what each line says and does it at once. [src:fg-process] This unit's interpreter works that way and keeps no machine code program: it takes the line `c = a + b`, carries out its three steps on the cells, and only then reads the next line.

Remember one sentence: read a line, do it, then read the next. To look it up, see section 3.4 of the Field Guide's chapter on programming languages. [src:fg-process]

## Picture

```quarry-visual
caption: An interpreter running three lines with a = 5 and b = 3, where the third names f, which has no cell
alt: A table of three lines run by the unit's interpreter with a = 5 and b = 3. c = a + b is done and leaves c = 8. d = c + c is done and leaves d = 16. c = d + f stops the run, because f has no cell in the name table. The third row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - Interpreter
    - After
    rows:
    - - c = a + b
      - does it
      - c = 8
    - - d = c + c
      - does it
      - d = 16
    - - c = d + f
      - stops
      - no cell f
    focus:
    - 3
  alt: A table of three lines run by the unit's interpreter with a = 5 and b = 3. c = a + b is done and leaves c = 8. d = c + c is done and leaves d = 16. c = d + f stops the run, because f has no cell in the name table. The third row is marked.
```

![A table of three lines run by the unit's interpreter with a = 5 and b = 3. c = a + b is done and leaves c = 8. d = c + c is done and leaves d = 16. c = d + f stops the run, because f has no cell in the name table. The third row is marked.](./assets/diagrams/interpret-a-program-one-line-at-a-time-picture-1.svg)

## Why it works

Because each line is done before the next is read, the lines before a faulty line have already run. In this unit's interpreter, a name missing from the name table stops the run at its line, so in the program above c and d are already changed when the run stops at the third line. The unit's compiler, which translates the whole program before anything runs, stops at the same missing name before any instruction has run.

The Field Guide notes that interpreters are widely used for introductory languages, such as Scratch and Alice, and for short scripts. [src:fg-process]

## The rule

This unit's interpreter reads one line, works out what it does and does it, then reads the next line, as in the Field Guide's account. [src:fg-process] A line whose name has no cell stops it at that line, after the lines before it have run.

## How to do it

1. Start at the first line.
2. Look up its names in the name table; if one has no cell, stop at this line.
3. Carry out the line on the cells: work out the right side and put the result in the name on the left.
4. Go to the next line and repeat until there is no line left.

## Trace

```quarry-trace
caption: Trace the interpreter on three lines with a = 5 and b = 3
columns:
- Line
- Names found
- Cells after
rows:
- cells:
  - c = a + b
  - a, b, c
  - c = 8
  text: "5 + 3 is worked out and put in c."
- cells:
  - d = c + c
  - c, d
  - d = 16
  text: "8 + 8 is worked out and put in d."
- cells:
  - c = d + f
  - f missing
  - no write; c = 8, d = 16
  text: f has no cell, so the run stops; c and d keep 8 and 16.
```

## The trap

This unit's interpreter does not check the whole program first: the missing name in the last line is found only when the run reaches that line, after the earlier lines have changed the cells.

The unit's interpreter keeps no machine code: run the program again, and it works out each line again.

## Quick checks

```quarry-quick
- id: computer-science-foundations/from-source-code-to-machine-code/interpret-a-program-one-line-at-a-time/stopped-at-two
  q: In this unit, a program's first line is `c = a + b` and its second line is `d = g + a`, where g has no cell. With a = 5 and b = 3, what does c hold when the interpreter stops?
  a: "8."
  why: The first line runs before the second is read, so c = 5 + 3 = 8 is already stored when g is found missing.
  cite: fg-process
- id: computer-science-foundations/from-source-code-to-machine-code/interpret-a-program-one-line-at-a-time/compiler-same-program
  q: The unit's compiler is given the same two lines. Has any line run when it stops at the missing name g?
  a: No.
  why: The compiler translates the whole program before anything runs, so it stops before the first instruction runs.
  cite: fg-process
```
