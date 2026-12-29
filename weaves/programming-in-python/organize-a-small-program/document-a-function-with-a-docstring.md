---
id: "20e13e26-a6a9-5491-aebe-0422e621d75e"
slug: document-a-function-with-a-docstring
title: Document a function with a docstring
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/organize-a-small-program/document-a-function-with-a-docstring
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
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-documentation-strings
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.9.7 Documentation Strings
    url: https://docs.python.org/3.13/tutorial/controlflow.html#documentation-strings
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: pep-257
    publisher: Python Software Foundation
    title: PEP 257, Docstring Conventions, by David Goodger and Guido van Rossum
    url: https://peps.python.org/pep-0257/
    accessed: "2026-12-05"
    license: Placed in the public domain
  - id: psf-function-doc
    publisher: Python Software Foundation
    title: 'Python 3.13 Language Reference, 3.2 The standard type hierarchy: function.__doc__'
    url: https://docs.python.org/3.13/reference/datamodel.html#function.__doc__
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
---

# Document a function with a docstring

## In plain words

A label on a jar of seeds says what is inside before anyone opens it.

A **docstring** is a string literal written as the first statement of a function's body: it says what the function does. [src:psf-defining-functions] Python keeps it with the function, in `area.__doc__`. [src:psf-documentation-strings] By convention the first line is a short summary that begins with a capital letter and ends with a period, written as a command, such as `"""Return the area of a rectangle."""`. [src:psf-documentation-strings] [src:pep-257]

Remember one sentence: a string that is the first statement of the body is the function's label. To look it up, see section 4.9.7 of the Python 3.13 tutorial, Documentation Strings, and PEP 257. [src:psf-documentation-strings] [src:pep-257]

## Picture

```quarry-visual
caption: The parts of a docstring of more than one line [src:psf-documentation-strings]
alt: A table of the parts of a longer docstring. The first line holds the summary. The second line is blank. The lines after it hold more detail, such as how to call the function. The first row is marked. [src:psf-documentation-strings]
drawing:
  kind: value_rows
  params:
    headings:
    - Where
    - What it holds
    rows:
    - - first line
      - the summary
    - - blank line
      - nothing
    - - the rest
      - more detail
    focus:
    - 1
  alt: A table of the parts of a longer docstring. The first line holds the summary. The second line is blank. The lines after it hold more detail, such as how to call the function. The first row is marked. [src:psf-documentation-strings]
```

![A table of the parts of a longer docstring. The first line holds the summary. The second line is blank. The lines after it hold more detail, such as how to call the function. The first row is marked.](./assets/diagrams/document-a-function-with-a-docstring-picture-1.svg)

## Why it works

A docstring is usually written in triple double quotes, `"""`, as PEP 257 recommends; they also let it run over several lines. [src:pep-257] Only a string that is the first statement of the body counts: a string placed after another statement is an ordinary expression, and a function with no docstring has `__doc__` equal to `None`. [src:psf-defining-functions] [src:psf-function-doc]

By convention, a longer docstring has its summary line, a blank line, then more lines, such as how to call the function, what it returns or what else it does. [src:psf-documentation-strings] Python 3.13 removes the indentation that the lines of a longer docstring share, so printing `__doc__` shows this lesson's example lines at the margin. [src:psf-documentation-strings] The summary says what the function does or returns as a command, such as "Return ...", and not "Returns ...", as PEP 257 asks. [src:pep-257]

## The rule

A string literal that is the first statement of a function's body is its docstring; Python keeps it as the function's `__doc__`. [src:psf-defining-functions] [src:psf-documentation-strings] By convention its first line is a short summary that begins with a capital letter and ends with a period. [src:psf-documentation-strings]

## How to do it

1. Right under the `def` line, indented, write the docstring in triple quotes, before any other line of the body. [src:psf-defining-functions] [src:pep-257]
2. Write the first line as a command saying what the function does or returns, such as `Return the area of a rectangle.` [src:pep-257]
3. For more detail, leave a blank line, then describe how to call the function, such as an example call and its result. [src:psf-documentation-strings]
4. Check it with `print(name.__doc__)`. [src:psf-documentation-strings]

## Worked example

```quarry-example
- id: programming-in-python/organize-a-small-program/document-a-function-with-a-docstring/a-one-line-docstring
  title: A one-line docstring
  code: |
    def area(width, length):
        """Return the area of a rectangle."""
        return width * length

    print(area(3, 4))
    print(area.__doc__)
  stdin: ""
  output: "12\nReturn the area of a rectangle.\n"
  text: Run the file. The docstring does not change what the function returns; `__doc__` gives its text. [src:psf-defining-functions] [src:psf-documentation-strings]
- id: programming-in-python/organize-a-small-program/document-a-function-with-a-docstring/a-longer-docstring
  title: A docstring with an example call
  code: |
    def share(total, people):
        """Return each person's whole share of total.

        share(12, 5) gives 2, and 2 are left over."""
        return total // people

    print(share.__doc__)
    print("end")
  stdin: ""
  output: |
    Return each person's whole share of total.

    share(12, 5) gives 2, and 2 are left over.
    end
  text: Predict the lines, then run the file. The summary, the blank line and the example line print at the margin. [src:psf-documentation-strings]
- id: programming-in-python/organize-a-small-program/document-a-function-with-a-docstring/not-the-first-line
  title: A string that is not the first line
  code: |
    def area(width, length):
        result = width * length
        """Return the area of a rectangle."""
        return result

    print(area(3, 4))
    print(area.__doc__)
  stdin: ""
  output: "12\nNone\n"
  text: Predict both lines, then run the file. The string comes after an assignment, so it is not a docstring, and `__doc__` is None. [src:psf-defining-functions] [src:psf-function-doc]
```

## Trace

```quarry-trace
caption: Trace the one-line docstring program [src:psf-defining-functions]
columns:
- Line
- Output
rows:
- cells:
  - '`def area(width, length):`'
  - —
  text: The function is defined, with its docstring kept as `area.__doc__`. [src:psf-defining-functions] [src:psf-documentation-strings]
- cells:
  - '`print(area(3, 4))`'
  - "12"
  text: The call runs the body and returns 3 * 4. [src:psf-defining-functions]
- cells:
  - '`print(area.__doc__)`'
  - Return the area of a rectangle.
  text: The docstring is printed as text. [src:psf-documentation-strings]
```

## The trap

A comment that starts with `#` is not a docstring, and Python skips it: a function whose first statement is not a string has `__doc__` equal to `None`, however many comments explain it. Use a string as the first statement. [src:psf-defining-functions] [src:psf-function-doc]

A summary that only repeats the function's name and parameters, such as "area(width, length)", does not say what the function is for; the tutorial asks the first line to summarize its purpose without restating the name. [src:psf-documentation-strings]

## Quick checks

```quarry-quick
- id: programming-in-python/organize-a-small-program/document-a-function-with-a-docstring/which-is-the-docstring
  q: A function's body starts with `total = 0`, and the next line is `"""Return the sum of prices."""`. What is the function's `__doc__`?
  a: None.
  why: Only a string that is the first statement of the body is the docstring; this one comes after an assignment.
  cite: psf-defining-functions
- id: programming-in-python/organize-a-small-program/document-a-function-with-a-docstring/a-good-summary
  q: 'Which first line follows the convention: `"""Return the cost of n packets."""` or `"""cost(n) -> number"""`?'
  a: '`"""Return the cost of n packets."""`.'
  why: The first line should be a short summary that begins with a capital letter and ends with a period, and it should not restate the name.
  cite: psf-documentation-strings
```
