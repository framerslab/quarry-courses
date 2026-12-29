---
id: e8d0c8a9-406b-571b-9ed9-fe5bdd046af0
slug: trace-a-local-name
title: Trace a local name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/functions/trace-a-local-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-naming
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 4.2 Naming and binding
    url: https://docs.python.org/3.13/reference/executionmodel.html#resolution-of-names
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Trace a local name

## In plain words

A workshop lends each visitor a tray of tools at the door. The visitor uses the tools inside and hands the tray back on the way out. The next visitor gets a fresh tray, and nothing on a tray leaves the workshop.

A function works with names in the same way. A name that gets its value inside a function, including each parameter, is a **local** name. Each call gets its own set of local names, and they are gone when the call ends. [src:psf-defining-functions]

A name that gets its value in the file's own lines, outside every function, is a **global** name. A function can read a global name. An assignment inside a function makes a local name, and that is true when a global name of the same spelling exists as well. [src:psf-defining-functions]

Remember one sentence: a name assigned inside a function lives and ends with one call. To look it up, see section 4.2 of the Python 3.13 language reference, on naming and binding. [src:psf-naming]

## Picture

```quarry-visual
caption: Two names spelled count in the counter program
alt: A table of two names that are both spelled count. The local count holds 0 inside the function reset and is gone after the call. The global count is not changed inside reset and holds 5 after the call. The row for the global name is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Name
    - Inside reset
    - After the call
    rows:
    - - count (local)
      - "0"
      - gone
    - - count (global)
      - not changed
      - "5"
    focus:
    - 2
  alt: A table of two names that are both spelled count. The local count holds 0 inside the function reset and is gone after the call. The global count is not changed inside reset and holds 5 after the call. The row for the global name is marked.
```

![A table of two names that are both spelled count. The local count holds 0 inside the function reset and is gone after the call. The global count is not changed inside reset and holds 5 after the call. The row for the global name is marked.](./assets/diagrams/trace-a-local-name-picture-1.svg)

## Why it works

Python decides which names are local to a function from its definition, before any call runs: the parameters named in the `def` line and every name the body assigns. At the start of each call the parameters get their values, and each other local name has no value until its assignment line runs. [src:psf-naming] When the body uses a parameter or a name that it assigns anywhere in the body, even on a line above the assignment, Python uses the local name. [src:psf-naming] For any other name it looks among the global names, and after those among Python's built-in names, which is where `print` is found. [src:psf-defining-functions]

That order explains the counter program. Inside `reset`, the line `count = 0` makes a local `count`. The print line in the body uses that local name and displays `0`. The global `count` was never touched, so the last line of the file displays `5`. [src:psf-defining-functions]

When the call ends, its local names end with it. A line outside every function cannot reach them: Python looks for the name among the global names and then the built-in names, and if neither has that spelling, the program stops with a NameError. Another function that has the same spelling as a parameter, or assigns it, gets a local name of its own. One that does neither looks among the global and built-in names, and stops with a NameError when neither has it. Either way it never reaches this call's local name. [src:psf-naming]

## The rule

A parameter, and any name assigned anywhere in a function's body, is local to one call of that function. A name that is neither a parameter nor assigned in the body is looked up among the global names, and after those among Python's built-in names. An assignment in the body makes or changes a local name and leaves a global name of the same spelling as it was. Outside the function the local names do not exist. [src:psf-defining-functions] [src:psf-naming]

## How to do it

1. Draw two columns for names: one for the file's global names and one for the call's local names.
2. At a call, start a fresh local column and write each parameter in it with the argument it received.
3. When the body uses a parameter or a name that it assigns, read it from the local column. If that local name has no value yet on that line, the program stops with an UnboundLocalError. For any other name, read the global column, and after that Python's built-in names such as `print`. [src:psf-naming] [src:psf-defining-functions]
4. At an assignment inside the body, first work out the right side, reading each name as the step before says. Then write or change the name on the left in the local column. Leave the global column alone. [src:psf-defining-functions]
5. At a return line, work out the value to give back while the local column is still there.
6. When the call ends, cross out the whole local column. If the rest of the program needs the returned value, give it a name at the call.

## Worked example

```quarry-example
- id: programming-in-python/functions/trace-a-local-name/reset-leaves-count
  title: Assign a name that also exists outside
  code: |
    count = 5

    def reset():
        count = 0
        print(count)

    reset()
    print(count)
  stdin: ""
  output: "0\n5\n"
  text: Predict the two output lines first. Then save the code as `counter.py` and run the file, or follow the trace below. The assignment in the body makes a local name, and the global name keeps its value. [src:psf-defining-functions]
- id: programming-in-python/functions/trace-a-local-name/tip-stays-inside
  title: Use a local name outside its function
  code: |
    def add_tip(bill):
        tip = 2
        return bill + tip

    print(add_tip(10))
    print(tip)
  stdin: ""
  output: "12\n"
  exception: NameError
  text: Predict what happens on each of the last two lines first. Then save the code as `tip.py` and run the file. The call returns 12, which is displayed. The last line asks for `tip` outside the function, where no such name exists, and the program stops with a NameError. [src:psf-naming]
- id: programming-in-python/functions/trace-a-local-name/read-a-global-rate
  title: Read a global name inside a function
  code: |
    rate = 3

    def cost(hours):
        return hours * rate

    print(cost(4))
  stdin: ""
  output: "12\n"
  text: Predict the output line first. Then save the code as `rate.py` and run the file. The body assigns nothing to `rate`, so Python finds no local name of that spelling and uses the global one. [src:psf-defining-functions]
```

## Trace

```quarry-trace
caption: Trace the counter program
columns:
- Instruction
- Global count
- Local count
- Output
rows:
- cells:
  - '`count = 5`'
  - "5"
  - none
  - —
  text: An assignment at the margin makes a global name.
- cells:
  - '`def reset():`'
  - "5"
  - none
  - —
  text: The def line stores the body. No local name exists yet.
- cells:
  - '`reset()`'
  - "5"
  - no value yet
  - —
  text: The call starts. count is local to reset, because the body assigns it, but it has no value until that line runs. [src:psf-naming]
- cells:
  - '`count = 0`'
  - "5"
  - "0"
  - —
  text: The assignment in the body makes a local count. The global count stays 5. [src:psf-defining-functions]
- cells:
  - '`print(count)`'
  - "5"
  - "0"
  - "0"
  text: The body assigns count, so this line uses the local count.
- cells:
  - '`print(count)`'
  - "5"
  - none
  - "5"
  text: The call has ended and its local name is gone. This line is at the margin, so it uses the global count.
```

## The trap

The common surprise is expecting an assignment inside a function to change a global name. In the counter program the global `count` still holds `5` after `reset()` has run. To change a value for the rest of the program, have the function return the new value and assign it at the call. With a `reset` whose body ends in `return 0`, the line `count = reset()` gives the global `count` the value `0`. [src:psf-defining-functions]

A sharper form of the same slip is a line such as `count = count + 1` inside a function, with `count` assigned only at the margin. The assignment makes `count` local, so the right side asks for a local name that has no value yet, and the program stops with an UnboundLocalError, which is a kind of NameError. Pass the value in as an argument and return the result. [src:psf-naming]

## Quick checks

```quarry-quick
- id: programming-in-python/functions/trace-a-local-name/paint-the-wall
  q: |-
    Predict the two lines this program displays. The program reads no input.

    ~~~python
    color = "white"

    def paint():
        color = "green"
        print(color)

    paint()
    print(color)
    ~~~
  a: It displays green and then white.
  why: The assignment in the body makes a local color, and the print line in the body uses it. The global color is not changed, and the last line displays it.
  cite: psf-defining-functions
- id: programming-in-python/functions/trace-a-local-name/where-is-total
  q: |-
    This program stops with an error on its last line. Which name causes it, and what one change to the last two lines displays 9?

    ~~~python
    def add(a, b):
        total = a + b
        return total

    add(4, 5)
    print(total)
    ~~~
  a: 'The name total causes it, because total is local to add. Give the returned value a name at the call and print that name: `result = add(4, 5)` and then `print(result)`.'
  why: total exists only during the call. The call returns 9, and a name assigned at the margin can hold that value for the last line.
  cite: psf-naming
```
