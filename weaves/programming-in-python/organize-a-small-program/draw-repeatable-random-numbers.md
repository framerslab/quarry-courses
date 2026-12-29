---
id: "0efc7f72-45b2-58e7-9d33-bc0eebaed9ed"
slug: draw-repeatable-random-numbers
title: Draw repeatable random numbers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/organize-a-small-program/draw-repeatable-random-numbers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-random
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, random: Generate pseudo-random numbers'
    url: https://docs.python.org/3.13/library/random.html#module-random
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-randint
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, random: random.randint'
    url: https://docs.python.org/3.13/library/random.html#random.randint
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-choice
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, random: random.choice'
    url: https://docs.python.org/3.13/library/random.html#random.choice
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-seed
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, random: random.seed'
    url: https://docs.python.org/3.13/library/random.html#random.seed
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-reproducibility
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, random: Notes on Reproducibility'
    url: https://docs.python.org/3.13/library/random.html#notes-on-reproducibility
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.1 More on Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#more-on-modules
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-range
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Types: Ranges'
    url: https://docs.python.org/3.13/builtins/stdtypes.html#ranges
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: uvm-seed
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 1210 Textbook: Using the seed'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/12_randomness/seed.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Draw repeatable random numbers

## In plain words

A shuffled deck deals the same hand twice when it is stacked the same way before each deal.

The `random` module makes **pseudo-random** numbers: a sequence that looks random but is worked out from a starting value. [src:psf-random] [src:uvm-seed] `random.randint(1, 6)` returns a whole number from 1 to 6, both ends included, like a die, and `random.choice(crops)` returns one item of the list. [src:psf-random-randint] [src:psf-random-choice] `random.seed(7)` sets the starting value: by reusing a seed, the same sequence should come again from run to run. [src:psf-random-seed] [src:psf-random-reproducibility]

Remember one sentence: the same seed gives the same numbers again. [src:psf-random-reproducibility] To look it up, see the random page of the Python 3.13 library reference, with its Notes on Reproducibility. [src:psf-random] [src:psf-random-reproducibility]

## Picture

```quarry-visual
caption: What three calls from the random module can give
alt: A table of three calls from the random module. randint of 1 and 6 can give any whole number from 1 to 6, both ends included. randint of 0 and 1 gives 0 or 1. choice of a list of crops gives one of its items. The first row is marked. [src:psf-random-randint] [src:psf-random-choice]
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Can give
    rows:
    - - randint(1, 6)
      - "1 to 6"
    - - randint(0, 1)
      - "0 or 1"
    - - choice(crops)
      - one crop
    focus:
    - 1
  alt: A table of three calls from the random module. randint of 1 and 6 can give any whole number from 1 to 6, both ends included. randint of 0 and 1 gives 0 or 1. choice of a list of crops gives one of its items. The first row is marked. [src:psf-random-randint] [src:psf-random-choice]
```

![A table of three calls from the random module. randint of 1 and 6 can give any whole number from 1 to 6, both ends included. randint of 0 and 1 gives 0 or 1. choice of a list of crops gives one of its items. The first row is marked.](./assets/diagrams/draw-repeatable-random-numbers-picture-1.svg)

## Why it works

Without a fixed seed, the generator starts from the current time or from a source the operating system provides, so separate runs can give different numbers. [src:psf-random-seed] [src:uvm-seed] With `random.seed(7)` first, the run is repeatable: a test, or a learner checking a trace, sees the same numbers each time. [src:psf-random-reproducibility] [src:uvm-seed] The library says the sequence should repeat when the seed is reused and several threads are not running; most of its algorithms may change across Python versions, so the numbers shown here are those of Python 3.13. [src:psf-random-reproducibility]

The library also warns that these generators are not for security purposes; the `secrets` module is for those. [src:psf-random]

## The rule

`random.randint(a, b)` returns an integer N with a <= N <= b; [src:psf-random-randint] `random.choice(seq)` returns one item of a sequence that is not empty; [src:psf-random-choice] `random.seed(n)` sets the starting value, and reusing the same seed reproduces the same sequence. [src:psf-random-seed] [src:psf-random-reproducibility]

## How to do it

1. Write `import random` at the top of the file. [src:psf-more-on-modules]
2. To make a run repeatable, call `random.seed` once with a number before any draw. [src:psf-random-seed] [src:psf-random-reproducibility]
3. Draw with `random.randint(a, b)` for a number from a to b, or `random.choice(items)` for one item of a list that is not empty. [src:psf-random-randint] [src:psf-random-choice]
4. Run the file twice and compare: with the seed, the lines match. [src:psf-random-reproducibility]

## Worked example

```quarry-example
- id: programming-in-python/organize-a-small-program/draw-repeatable-random-numbers/same-seed-same-roll
  title: The same seed, the same roll
  code: |
    import random

    random.seed(7)
    print(random.randint(1, 6))
    print(random.randint(1, 6))
    print(random.randint(1, 6))
    random.seed(7)
    print(random.randint(1, 6))
  stdin: ""
  output: "3\n2\n4\n3\n"
  text: Run the file twice; the four lines are the same each time. [src:psf-random-reproducibility] After the seed is set to 7 again, the next roll repeats the first roll. [src:uvm-seed]
- id: programming-in-python/organize-a-small-program/draw-repeatable-random-numbers/pick-a-crop
  title: Pick a crop
  code: |
    import random

    random.seed(3)
    crops = ["kale", "pea", "leek"]
    print(random.choice(crops))
    print(random.choice(crops))
    print(random.choice(crops))
  stdin: ""
  output: |
    kale
    leek
    leek
  text: Run the file. Each call picks one item from the whole list again, so the same item can come twice. [src:psf-random-choice] [src:uvm-seed]
- id: programming-in-python/organize-a-small-program/draw-repeatable-random-numbers/seed-in-the-loop
  title: A seed inside the loop
  code: |
    import random

    for roll in range(3):
        random.seed(5)
        print(random.randint(1, 6))
  stdin: ""
  output: "5\n5\n5\n"
  text: Predict the three lines, then run the file. Each pass sets the seed back to 5, so each pass draws the same first number. [src:uvm-seed]
```

## Trace

```quarry-trace
caption: Trace the same seed, the same roll program
columns:
- Line
- Output
rows:
- cells:
  - '`random.seed(7)`'
  - —
  text: The starting value is set. [src:psf-random-seed]
- cells:
  - three `print(random.randint(1, 6))` lines
  - "3, 2, 4"
  text: Each call gives the next number of the sequence, from 1 to 6. [src:psf-random-randint] [src:uvm-seed]
- cells:
  - '`random.seed(7)`'
  - —
  text: The same starting value is set again. [src:uvm-seed]
- cells:
  - '`print(random.randint(1, 6))`'
  - "3"
  text: The sequence starts over, so the first number comes again. [src:uvm-seed]
```

## The trap

`randint` includes both ends: `random.randint(1, 6)` can give 6, while `range(1, 6)` stops at 5. [src:psf-random-randint] [src:psf-range]

Setting the same seed at the start of every pass of a loop makes every pass start the sequence over, so with seed 5 each pass draws the same first number. Seed once, before the draws. [src:uvm-seed]

## Quick checks

```quarry-quick
- id: programming-in-python/organize-a-small-program/draw-repeatable-random-numbers/can-it-give-ten
  q: Can `random.randint(1, 10)` give 10?
  a: Yes.
  why: randint(a, b) returns a number N with a <= N <= b, so both 1 and 10 can come.
  cite: psf-random-randint
- id: programming-in-python/organize-a-small-program/draw-repeatable-random-numbers/two-seeded-runs
  q: A program that starts no other threads calls `random.seed(42)` and then prints `random.randint(1, 100)` three times. You run it twice in Python 3.13. Are the two runs' lines the same?
  a: Yes.
  why: Reusing a seed reproduces the same sequence from run to run.
  cite: psf-random-reproducibility
```
