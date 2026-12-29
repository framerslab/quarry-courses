---
id: "15275fb4-a3e9-54b0-ae23-1981a1306d5e"
slug: import-a-standard-module
title: Import a standard module
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/organize-a-small-program/import-a-standard-module
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6 Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#modules
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-standard-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.2 Standard Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#standard-modules
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.1 More on Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#more-on-modules
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-import-statement
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.11 The import statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-import-statement
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-math-module
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: Mathematical functions'
    url: https://docs.python.org/3.13/library/math.html#module-math
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-math-sqrt
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: math.sqrt'
    url: https://docs.python.org/3.13/library/math.html#math.sqrt
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-math-pi
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: math.pi'
    url: https://docs.python.org/3.13/library/math.html#math.pi
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-math-floor
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: math.floor'
    url: https://docs.python.org/3.13/library/math.html#math.floor
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-math-ceil
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: math.ceil'
    url: https://docs.python.org/3.13/library/math.html#math.ceil
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-glossary-module
    publisher: Python Software Foundation
    title: 'Python 3.13 Glossary: module'
    url: https://docs.python.org/3.13/glossary.html#term-module
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: uvm-math-module
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 1210 Textbook: Introduction to the math module: pi and sqrt()'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/05_functions/intro_to_math_module.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: think-python-return-values
    publisher: Allen B. Downey, Green Tea Press
    title: Think Python, 2nd Edition, 6.1 Return values
    url: https://greenteapress.com/thinkpython2/html/thinkpython2007.html#sec70
    accessed: "2026-12-25"
    license: CC BY-NC 3.0
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-naming-and-binding
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 4.2 Naming and binding
    url: https://docs.python.org/3.13/reference/executionmodel.html#naming-and-binding
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Import a standard module

## In plain words

A cook takes a measuring jug from the kitchen drawer instead of making one, and calls it by its name.

A **module** is a unit of Python code that a program can import; a module you write yourself is a file of Python definitions and statements. [src:psf-modules] [src:psf-glossary-module] Python comes with a library of standard modules, such as `math`, ready to import. [src:psf-standard-modules] [src:psf-math-module] The line `import math` makes the module available under its name, and its functions and values are then written with the module's name, a dot and their own name: `math.sqrt(49)` gives the square root of 49, and `math.pi` is the number pi. [src:uvm-math-module] [src:psf-math-sqrt] [src:psf-math-pi]

Remember one sentence: import the module once, then write its name before each thing you use from it. [src:uvm-math-module] To look it up, see chapter 6 of the Python 3.13 tutorial, on modules, and the math page of the library reference. [src:psf-modules] [src:psf-math-module]

## Picture

```quarry-visual
caption: Three calls to the math module, a square root, a rounding down and a rounding up, and their values
alt: A table of three calls after import math. math.sqrt of 49 gives 7.0. [src:psf-math-sqrt] [src:psf-math-module] math.floor of 7.8, which rounds down, gives 7. [src:psf-math-floor] math.ceil of 7.2, which rounds up, gives 8. [src:psf-math-ceil] The first row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Expression
    - Value
    rows:
    - - math.sqrt(49)
      - "7.0"
    - - math.floor(7.8)
      - "7"
    - - math.ceil(7.2)
      - "8"
    focus:
    - 1
  alt: A table of three calls after import math. math.sqrt of 49 gives 7.0. [src:psf-math-sqrt] [src:psf-math-module] math.floor of 7.8, which rounds down, gives 7. [src:psf-math-floor] math.ceil of 7.2, which rounds up, gives 8. [src:psf-math-ceil] The first row is marked.
```

![A table of three calls after import math. math.sqrt of 49 gives 7.0. math.floor of 7.8, which rounds down, gives 7. math.ceil of 7.2, which rounds up, gives 8. The first row is marked.](./assets/diagrams/import-a-standard-module-picture-1.svg)

## Why it works

`import math` finds the module, loads it the first time it is imported, and binds the name `math` in your program; the names defined inside it, such as `sqrt`, are not added on their own, so they are reached through `math.`. [src:psf-import-statement] [src:psf-modules] It is customary to put the import lines at the top of the file. [src:psf-more-on-modules]

`math.sqrt(49)` returns the square root of 49 [src:psf-math-sqrt] as a float, as the math functions do unless their entry says otherwise, so it shows as `7.0`, not `7`. [src:psf-math-module] [src:uvm-math-module] `math.floor` gives the largest whole number not above its argument and `math.ceil` the smallest not below it, so 7.8 goes down to 7 and 7.2 goes up to 8. [src:psf-math-floor] [src:psf-math-ceil]

## The rule

`import math` binds the name `math`; [src:psf-import-statement] then `math.sqrt(x)` returns the square root of x, `math.pi` is pi, [src:psf-math-sqrt] [src:psf-math-pi] `math.floor(x)` rounds down and `math.ceil(x)` rounds up to a whole number. [src:psf-math-floor] [src:psf-math-ceil] Using `math` when no line has bound it raises a NameError. [src:psf-naming-and-binding]

## How to do it

1. Write `import math` at the top of the file. [src:psf-more-on-modules]
2. Write each function or value from it with the module's name first, such as `math.sqrt(49)`. [src:psf-modules]
3. If the run stops with a NameError for `math`, look for the missing import line. [src:psf-naming-and-binding]

## Worked example

```quarry-example
- id: programming-in-python/organize-a-small-program/import-a-standard-module/four-tools
  title: Four things from math
  code: |
    import math

    print(math.sqrt(49))
    print(math.pi)
    print(math.floor(7.8))
    print(math.ceil(7.2))
  stdin: ""
  output: "7.0\n3.141592653589793\n7\n8\n"
  text: Predict the four lines, then run the file. sqrt gives the square root of 49 [src:psf-math-sqrt] as a float, 7.0 [src:psf-math-module]; pi prints with its digits [src:psf-math-pi]; floor and ceil give whole numbers. [src:psf-math-floor] [src:psf-math-ceil]
- id: programming-in-python/organize-a-small-program/import-a-standard-module/round-bed
  title: The area of a round bed
  code: |
    import math

    radius = 2
    area = math.pi * radius * radius
    print(area)
    print(math.floor(area))
  stdin: ""
  output: "12.566370614359172\n12\n"
  text: Run the file. A round bed of radius 2 has the area pi times 2 times 2, with pi taken from `math.pi` [src:psf-math-pi] [src:think-python-return-values]; `math.floor` rounds the area down to a whole number. [src:psf-math-floor]
- id: programming-in-python/organize-a-small-program/import-a-standard-module/no-import
  title: The import left out
  code: |
    print(math.sqrt(49))
  stdin: ""
  output: ""
  exception: NameError
  text: Run the file. With no `import math` line the name `math` is not defined, so the first line stops the program with a NameError. [src:psf-naming-and-binding] [src:psf-handling-exceptions]
```

## Trace

```quarry-trace
caption: Trace the four things from math program
columns:
- Line
- Output
rows:
- cells:
  - '`import math`'
  - —
  text: The name math now stands for the module. [src:psf-import-statement]
- cells:
  - '`print(math.sqrt(49))`'
  - "7.0"
  text: The square root of 49 comes back as the float 7.0. [src:psf-math-sqrt] [src:psf-math-module]
- cells:
  - '`print(math.pi)`'
  - "3.141592653589793"
  text: pi prints with its digits. [src:psf-math-pi]
- cells:
  - '`print(math.floor(7.8))`'
  - "7"
  text: "7.8 is rounded down. [src:psf-math-floor]"
- cells:
  - '`print(math.ceil(7.2))`'
  - "8"
  text: "7.2 is rounded up. [src:psf-math-ceil]"
```

## The trap

`import math` does not make `sqrt` available on its own: `sqrt(49)` after it raises a NameError, because only the name `math` was bound. [src:psf-modules] [src:psf-naming-and-binding]

`math.floor` always rounds down and `math.ceil` always rounds up, whatever the decimal part: `math.ceil(7.01)` is 8 and `math.floor(7.99)` is 7. [src:psf-math-floor] [src:psf-math-ceil]

## Quick checks

```quarry-quick
- id: programming-in-python/organize-a-small-program/import-a-standard-module/sqrt-of-64
  q: After `import math`, what does `print(math.sqrt(64))` display?
  a: "8.0."
  why: The square root of 64 is 8, and math.sqrt returns it as a float, 8.0, as math's functions do unless their entry says otherwise.
  cite: psf-math-module
- id: programming-in-python/organize-a-small-program/import-a-standard-module/ceil-of-a-count
  q: Seeds come 12 to a packet. After `import math`, what does `math.ceil(30 / 12)` give, the number of packets needed for 30 seeds?
  a: "3."
  why: "30 / 12 is 2.5, and math.ceil rounds up to the next whole number, 3."
  cite: psf-math-ceil
```
