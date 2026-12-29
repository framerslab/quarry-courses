---
id: "5edc4a4e-8506-5d04-bb6f-a16153a08188"
slug: read-a-qualified-name
title: Read a qualified name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/organize-a-small-program/read-a-qualified-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: thinkcs-modules
    publisher: Peter Wentworth, Jeffrey Elkner, Allen B. Downey and Chris Meyers, Open Book Project
    title: 'How to Think Like a Computer Scientist: Learning with Python 3, 12 Modules'
    url: https://openbookproject.net/thinkcs/python/english3e/modules.html
    accessed: "2026-12-25"
    license: GNU Free Documentation License, Version 1.3
    section: "12.7 Attributes and the dot operator, 12.10 Glossary"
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
  - id: psf-math-sqrt
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: math.sqrt'
    url: https://docs.python.org/3.13/library/math.html#math.sqrt
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-math-floor
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, math: math.floor'
    url: https://docs.python.org/3.13/library/math.html#math.floor
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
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

# Read a qualified name

## In plain words

A letter reaches the right Sam because the address names the house as well as the person.

A **qualified name** is a name written with the name its module was imported as and a dot before it, such as `math.sqrt`, or `m.sqrt` after `import math as m`: it says where the name comes from. [src:thinkcs-modules] [src:psf-more-on-modules] Two other forms of import change how names are written. `from math import sqrt` binds `sqrt` itself, so you write `sqrt(81)`, and it does not bind the name `math`. [src:psf-more-on-modules] `import math as m` binds the module to the shorter name `m`, so you write `m.sqrt(81)`. [src:psf-more-on-modules] [src:psf-import-statement]

Remember one sentence: each import line decides how the names it brings in are written. To look it up, see section 6.1 of the Python 3.13 tutorial, More on Modules. [src:psf-more-on-modules]

## Picture

```quarry-visual
caption: Three forms of import, the name each binds, and how each lets you write the square root of 16
alt: A table of three forms of import. import math binds math, and you write math.sqrt of 16. from math import sqrt binds sqrt, and you write sqrt of 16 with no module name. import math as m binds m, and you write m.sqrt of 16. The second row is marked. [src:psf-more-on-modules]
drawing:
  kind: value_rows
  params:
    headings:
    - Import form
    - Binds
    - Then write
    rows:
    - - import math
      - math
      - math.sqrt(16)
    - - from … import
      - sqrt
      - sqrt(16)
    - - import … as m
      - m
      - m.sqrt(16)
    focus:
    - 2
  alt: A table of three forms of import. import math binds math, and you write math.sqrt of 16. from math import sqrt binds sqrt, and you write sqrt of 16 with no module name. import math as m binds m, and you write m.sqrt of 16. The second row is marked. [src:psf-more-on-modules]
```

![A table of three forms of import. import math binds math, and you write math.sqrt of 16. from math import sqrt binds sqrt, and you write sqrt of 16 with no module name. import math as m binds m, and you write m.sqrt of 16. The second row is marked.](./assets/diagrams/read-a-qualified-name-picture-1.svg)

## Why it works

`from math import sqrt, pi` binds the listed names in your program and does not bind `math`, so in a file where no statement binds `math`, `math.pi` raises a NameError. [src:psf-more-on-modules] [src:psf-naming-and-binding] `import math as m` imports the module in the same way as `import math`; the only difference is the name it is bound to. [src:psf-more-on-modules]

The qualified form keeps the source of each name in view: a reader who meets `math.floor` knows it is the math module's floor and not a function of the program. [src:thinkcs-modules]

## The rule

`import math` binds `math`, and you write `math.sqrt`; `from math import sqrt` binds `sqrt` only, and you write `sqrt`; `import math as m` binds the module to `m`, and you write `m.sqrt`. [src:psf-more-on-modules] [src:psf-import-statement] A name that Python cannot find, because nothing bound it, raises a NameError. [src:psf-naming-and-binding]

## How to do it

1. Read the import lines at the top of the file first.
2. For each name that comes from a module, find the import line that binds it: the module's name or its `as` name before a dot, or a name listed after `import` in a `from` line. [src:psf-import-statement]
3. Write each name the way its import line allows, and keep the qualified form when the source of a name should stay clear. [src:thinkcs-modules]

## Worked example

```quarry-example
- id: programming-in-python/organize-a-small-program/read-a-qualified-name/names-from-math
  title: Two names taken from math
  code: |
    from math import sqrt, pi

    print(sqrt(81))
    print(pi)
  stdin: ""
  output: "9.0\n3.141592653589793\n"
  text: Predict both lines, then run the file. `sqrt` and `pi` were imported by name, so they are written with no module name. [src:psf-more-on-modules]
- id: programming-in-python/organize-a-small-program/read-a-qualified-name/a-short-name
  title: The module under a short name
  code: |
    import math as m

    print(m.sqrt(25))
    print(m.floor(2.9))
  stdin: ""
  output: "5.0\n2\n"
  text: Run the file. `m` is the math module under another name, so `m.sqrt` and `m.floor` are math's functions. [src:psf-more-on-modules] [src:psf-math-sqrt] [src:psf-math-floor]
- id: programming-in-python/organize-a-small-program/read-a-qualified-name/math-was-not-bound
  title: math was not bound
  code: |
    from math import sqrt

    print(sqrt(16))
    print(math.pi)
  stdin: ""
  output: "4.0\n"
  exception: NameError
  text: Predict what happens, then run the file. The first print works; the second stops the program, because the `from` line bound `sqrt` and never `math`. [src:psf-more-on-modules] [src:psf-naming-and-binding] [src:psf-handling-exceptions]
```

## Trace

```quarry-trace
caption: Trace the math was not bound program
columns:
- Line
- Bound names
- Output
rows:
- cells:
  - '`from math import sqrt`'
  - sqrt
  - —
  text: Only sqrt is bound. [src:psf-more-on-modules]
- cells:
  - '`print(sqrt(16))`'
  - sqrt
  - "4.0"
  text: sqrt is math's square root function. [src:psf-math-sqrt]
- cells:
  - '`print(math.pi)`'
  - sqrt
  - —
  text: math was never bound, so the program stops at this line with a NameError; this line prints nothing. [src:psf-naming-and-binding] [src:psf-handling-exceptions]
```

## The trap

In a file where nothing binds the name `math`, `from math import sqrt` lets `sqrt(16)` work, while `math.sqrt(16)` raises a NameError. [src:psf-more-on-modules] [src:psf-naming-and-binding]

`from math import *` brings in every public name of the module at once; the tutorial calls it frowned upon, because it often makes code hard to read, and warns that the names it adds are unknown and can hide names you have defined. [src:psf-more-on-modules] [src:psf-import-statement]

## Quick checks

```quarry-quick
- id: programming-in-python/organize-a-small-program/read-a-qualified-name/after-from
  q: 'A file''s only import is `from math import floor`, and nothing else in it binds `math`. Which line works: `floor(2.5)` or `math.floor(2.5)`?'
  a: '`floor(2.5)`.'
  why: The from line binds floor only; math is not bound, so math.floor raises a NameError.
  cite: psf-more-on-modules
- id: programming-in-python/organize-a-small-program/read-a-qualified-name/after-as
  q: A file starts with `import math as m`. How do you write the square root of 9?
  a: '`m.sqrt(9)`.'
  why: as binds the module to the name m, so its functions are written after m and a dot.
  cite: psf-more-on-modules
```
