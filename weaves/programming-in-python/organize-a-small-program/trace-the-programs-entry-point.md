---
id: f366b884-0206-5b58-ba24-b9fd8e40829c
slug: trace-the-programs-entry-point
title: Trace the program's entry point
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/organize-a-small-program/trace-the-programs-entry-point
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
  - id: psf-more-on-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.1 More on Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#more-on-modules
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-modules-as-scripts
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.1.1 Executing modules as scripts
    url: https://docs.python.org/3.13/tutorial/modules.html#executing-modules-as-scripts
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-main
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, __main__: Top-level code environment'
    url: https://docs.python.org/3.13/library/__main__.html
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-function-definitions
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.7 Function definitions
    url: https://docs.python.org/3.13/reference/compound_stmts.html#function-definitions
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: think-python-flow-of-execution
    publisher: Allen B. Downey, Green Tea Press
    title: Think Python, 2nd Edition, 3.6 Flow of execution
    url: https://greenteapress.com/thinkpython2/html/thinkpython2004.html#sec32
    accessed: "2026-12-25"
    license: CC BY-NC 3.0
  - id: uvm-main
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 1210 Textbook: main the Python way'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/09_structure%2C_development%2C_and_testing/main.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: uvm-program-structure
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 1210 Textbook: Program structure'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/09_structure%2C_development%2C_and_testing/program_structure.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: wikipedia-entry-point
    publisher: Wikipedia contributors
    title: 'Wikipedia: Entry point, Python'
    url: https://en.wikipedia.org/wiki/Entry_point#Python
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: psf-naming-and-binding
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 4.2 Naming and binding
    url: https://docs.python.org/3.13/reference/executionmodel.html#naming-and-binding
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Trace the program's entry point

## In plain words

A play starts when the curtain rises, not when the actors learn their lines.

Every module has a name, kept in `__name__`. [src:psf-modules] In the file Python runs, the name is `'__main__'`; in a module that is imported, it is the module's own name, such as `'math'`. [src:psf-main] [src:psf-modules-as-scripts] So a program can put its start under one test: `if __name__ == "__main__":` followed by `main()`. [src:psf-main] [src:psf-modules-as-scripts] Python runs a file from its first line; when the lines above the test only import and define, the call to `main()` under it is where the program's work begins, its **entry point**. [src:think-python-flow-of-execution] [src:wikipedia-entry-point]

Remember one sentence: define everything first, then start the program under the `__main__` test. [src:uvm-program-structure] To look it up, see section 6.1.1 of the Python 3.13 tutorial and the `__main__` page of the library reference. [src:psf-modules-as-scripts] [src:psf-main]

## Picture

```quarry-visual
caption: The module name Python gives the file you run and an imported module
alt: A table of two places. In the file you run, __name__ is the string __main__. In the imported math module, __name__ is math. The first row is marked. [src:psf-main] [src:psf-modules]
drawing:
  kind: value_rows
  params:
    headings:
    - Where
    - __name__
    rows:
    - - file you run
      - '''__main__'''
    - - imported math
      - '''math'''
    focus:
    - 1
  alt: A table of two places. In the file you run, __name__ is the string __main__. In the imported math module, __name__ is math. The first row is marked. [src:psf-main] [src:psf-modules]
```

![A table of two places. In the file you run, __name__ is the string __main__. In the imported math module, __name__ is math. The first row is marked.](./assets/diagrams/trace-the-programs-entry-point-picture-1.svg)

## Why it works

A `def` line defines a function and does not run its body; Python runs the file from top to bottom, so a file made only of definitions does nothing visible. [src:psf-function-definitions] [src:think-python-flow-of-execution] When the comparison at the bottom is True, the indented `main()` line calls main, after every function it uses has been defined above. [src:uvm-main]

When another file imports this one, `__name__` is the module's name, not `'__main__'`, so the test is False and `main()` is not called: the other file can use `greet` without the program asking for input. [src:psf-modules-as-scripts] [src:psf-main] The same file then works both as a program and as a module. [src:psf-modules-as-scripts]

## The rule

In the file Python runs, `__name__` is `'__main__'`, and in an imported module it is the module's name; code under `if __name__ == "__main__":` runs only when the file is run as a program. [src:psf-main] [src:psf-modules-as-scripts]

## How to do it

1. Put the import lines at the top, then the function definitions. [src:psf-more-on-modules] [src:uvm-program-structure]
2. Put the program's steps in a function named `main`. [src:psf-main]
3. End the file with `if __name__ == "__main__":` and, indented under it, `main()`. [src:psf-main] [src:psf-modules-as-scripts]
4. To trace it, run the top-level lines in order, skip each function body when its def line runs, and enter a body only when the function is called. [src:think-python-flow-of-execution]

## Worked example

```quarry-example
- id: programming-in-python/organize-a-small-program/trace-the-programs-entry-point/two-names
  title: Two names
  code: |
    import math

    print(__name__)
    print(math.__name__)
  stdin: ""
  output: |
    __main__
    math
  text: Run the file. In the file you run, `__name__` is `__main__`; the math module it imported keeps its own name. [src:psf-main] [src:psf-modules]
- id: programming-in-python/organize-a-small-program/trace-the-programs-entry-point/greet-from-main
  title: A program with a main function
  code: |
    def greet(name):
        """Return a greeting for name."""
        return f"Hello, {name}"


    def main():
        name = input()
        print(greet(name))


    if __name__ == "__main__":
        main()
  stdin: |
    Sam
  output: |
    Hello, Sam
  text: Save the code as `greet.py`, run the file and type Sam. The two definitions run first and print nothing; the test at the bottom is True, so main reads the name and prints the greeting. [src:uvm-main] [src:psf-function-definitions]
- id: programming-in-python/organize-a-small-program/trace-the-programs-entry-point/what-runs-first
  title: What runs first
  code: |
    print("top of the file")


    def main():
        print("main runs")


    print(__name__ == "__main__")
    if __name__ == "__main__":
        main()
  stdin: ""
  output: |
    top of the file
    True
    main runs
  text: Predict the three lines, then run the file. The first print runs at once, the def line only defines main, and main runs last, under the test. [src:think-python-flow-of-execution] [src:psf-main]
```

## Trace

```quarry-trace
caption: Trace the program with a main function, with Sam typed
columns:
- Line
- What happens
- Output
rows:
- cells:
  - '`def greet(name):`'
  - greet is defined
  - —
  text: The body is not run yet. [src:psf-function-definitions]
- cells:
  - '`def main():`'
  - main is defined
  - —
  text: Again only a definition. [src:psf-function-definitions]
- cells:
  - '`if __name__ == "__main__":`'
  - "True"
  - —
  text: This is the file Python runs.
- cells:
  - '`main()`'
  - reads Sam
  - Hello, Sam
  text: 'The call runs main''s body: it reads the name and prints greet''s result. [src:psf-function-definitions]'
```

## The trap

Removing the test together with its call means main's body never runs, though the other top-level lines still do; a call placed before `def main():` raises a NameError, because `main` is not yet defined. [src:think-python-flow-of-execution] [src:psf-naming-and-binding]

The test compares with the string `"__main__"`, two underscores on each side: in the file you run, `__name__ == "main"` is False. [src:psf-main] [src:uvm-main]

## Quick checks

```quarry-quick
- id: programming-in-python/organize-a-small-program/trace-the-programs-entry-point/name-in-the-program
  q: You run a file whose only line is `print(__name__)`. What does it display?
  a: '`__main__`.'
  why: In the file Python runs, `__name__` is `'__main__'`.
  cite: psf-main
- id: programming-in-python/organize-a-small-program/trace-the-programs-entry-point/imported-not-run
  q: '`garden.py` ends with `if __name__ == "__main__":` and `main()` under it; nothing else in it calls `main()`. Another file imports garden. Is `main()` called?'
  a: No.
  why: In an imported module, `__name__` is the module's name, `'garden'`, so the test is False.
  cite: psf-modules-as-scripts
```
