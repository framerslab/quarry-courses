---
id: f0f9eba1-a6de-5c9b-98d0-3ca543759bf9
slug: locate-a-file-relative-to-the-working-directory
title: Locate a file relative to the working directory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/files-and-tables/locate-a-file-relative-to-the-working-directory
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-open
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Functions: open'
    url: https://docs.python.org/3.13/builtins/functions.html#open
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-pathlib-operators
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, pathlib: Operators'
    url: https://docs.python.org/3.13/library/pathlib.html#operators
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-pathlib-properties
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, pathlib: Methods and properties'
    url: https://docs.python.org/3.13/library/pathlib.html#methods-and-properties
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-pathlib-exists
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, pathlib: Path.exists'
    url: https://docs.python.org/3.13/library/pathlib.html#pathlib.Path.exists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-pathlib-mkdir
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, pathlib: Path.mkdir'
    url: https://docs.python.org/3.13/library/pathlib.html#pathlib.Path.mkdir
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: think-python-files
    publisher: Allen B. Downey, Green Tea Press
    title: 'Think Python 2e, chapter 14: Files'
    url: https://greenteapress.com/thinkpython2/html/thinkpython2015.html
    accessed: "2026-12-25"
    license: CC BY-NC 3.0
  - id: pydis-relative-path
    publisher: Python Discord
    title: Relative path
    url: https://www.pythondiscord.com/pages/tags/relative-path/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: psf-pathlib-basic-use
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, pathlib: Basic use'
    url: https://docs.python.org/3.13/library/pathlib.html#basic-use
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.1 More on Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#more-on-modules
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-exceptions-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Locate a file relative to the working directory

## In plain words

Directions that say "second door on the left" work only from the hall where they start.

A file name in a program works the same way. A **relative path**, such as `data/seeds.txt`, is looked up from the **working directory**: the folder the program runs in, which is not always the folder that holds the script. [src:psf-open] [src:pydis-relative-path] The `pathlib` module builds paths as objects. Its line `from pathlib import Path` imports the name `Path` from that module, [src:psf-pathlib-basic-use] [src:psf-modules] `/` joins one part of a path to the next, and a path gives its last part, its suffix and its parent folder. [src:psf-pathlib-operators] [src:psf-pathlib-properties]

Remember one sentence: a relative path starts from the folder the program runs in. To look it up, see open() among the built-in functions of the Python 3.13 built-ins reference. [src:psf-open]

## Picture

```quarry-visual
caption: The parts of the relative path data/seeds.txt
alt: A table of the parts of the path data/seeds.txt. Its name is seeds.txt, its suffix is .txt and its parent is data. The whole path is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Part
    - Value
    rows:
    - - the path
      - data/seeds.txt
    - - name
      - seeds.txt
    - - suffix
      - ".txt"
    - - parent
      - data
    focus:
    - 1
  alt: A table of the parts of the path data/seeds.txt. Its name is seeds.txt, its suffix is .txt and its parent is data. The whole path is marked.
```

![A table of the parts of the path data/seeds.txt. Its name is seeds.txt, its suffix is .txt and its parent is data. The whole path is marked.](./assets/diagrams/locate-a-file-relative-to-the-working-directory-picture-1.svg)

## Why it works

`open()` takes a path that is absolute or relative to the current working directory. [src:psf-open] So the same program can find `data/seeds.txt` when it runs from one folder and fail from another, with no change to its code. [src:pydis-relative-path]

Joining parts with `/` builds a path object from its parts; printed, the path shows the separator the system uses: a slash here, and a backslash on Windows. [src:psf-pathlib-operators] For a path of more than one part whose name has an ending, such as `data/seeds.txt`, `.name` is the last part, `.suffix` is the ending from the last dot of the name, and `.parent` is the path without its last part. [src:psf-pathlib-properties]

`.exists()` answers True when a file or folder is at the path, and `.mkdir()` makes a folder; it raises FileExistsError when the folder is already there. [src:psf-pathlib-exists] [src:psf-pathlib-mkdir] Opening a path to read when nothing is there raises a FileNotFoundError, which stops the program when nothing handles it. [src:think-python-files] [src:psf-exceptions-tutorial]

## The rule

A relative path is looked up from the working directory, the folder the program runs in. [src:psf-open] `Path("data") / "seeds.txt"` joins two parts; `.name`, `.suffix` and `.parent` give its last part, its suffix and its parent folder; `.exists()` says whether anything is there. [src:psf-pathlib-operators] [src:psf-pathlib-properties] [src:psf-pathlib-exists]

## How to do it

1. Note the folder the program runs in: that is where a relative path starts. [src:psf-open]
2. Build the path from its parts with `Path` and `/`. [src:psf-pathlib-operators]
3. Print the path to see what the program will look for, [src:psf-pathlib-operators] or its `.name` and `.parent` to see its parts. [src:psf-pathlib-properties]
4. Check `.exists()` before relying on the file, and make a missing folder with `.mkdir()`. [src:psf-pathlib-exists] [src:psf-pathlib-mkdir]

## Worked example

```quarry-example
- id: programming-in-python/files-and-tables/locate-a-file-relative-to-the-working-directory/parts-of-a-path
  title: Read the parts of a path
  code: |
    from pathlib import Path

    report = Path("data") / "seeds.txt"
    print(report)
    print(report.name)
    print(report.suffix)
    print(report.parent)
  stdin: ""
  output: |
    data/seeds.txt
    seeds.txt
    .txt
    data
  text: Predict the four lines, then run the file. The path is built from two parts. `.name` gives its last part, `.suffix` the ending of that name, and `.parent` the path of its folder. On Windows the first line shows a backslash instead of the slash. [src:psf-pathlib-operators] [src:psf-pathlib-properties]
- id: programming-in-python/files-and-tables/locate-a-file-relative-to-the-working-directory/make-a-folder
  title: Check, make, check again
  code: |
    from pathlib import Path

    folder = Path("data")
    print(folder.exists())
    folder.mkdir()
    print(folder.exists())
    print((folder / "seeds.txt").exists())
  stdin: ""
  output: |
    False
    True
    False
  text: Save the file in an empty folder and run it there once. No `data` folder exists at first, `.mkdir()` makes it, and the folder still holds no `seeds.txt`.
- id: programming-in-python/files-and-tables/locate-a-file-relative-to-the-working-directory/nothing-there
  title: Open a file that is not there
  code: |
    from pathlib import Path

    seeds = Path("data") / "seeds.txt"
    print(seeds.exists())
    open(seeds, encoding="utf-8")
  stdin: ""
  output: |
    False
  exception: FileNotFoundError
  text: 'Run the file in an empty folder. `encoding="utf-8"` names an option of `open()`: the encoding, the rule that turns the file''s bytes into text. [src:psf-open] `print(seeds.exists())` prints False, then opening the path to read stops the program with a FileNotFoundError. [src:psf-pathlib-exists] [src:think-python-files] Called with a path and an encoding alone, `open()` opens the file to read text; the next lesson covers the modes. [src:psf-open]'
```

## Trace

```quarry-trace
caption: Trace the check, make, check again program in an empty folder
columns:
- Line
- Folder holds
- Output
rows:
- cells:
  - '`print(folder.exists())`'
  - nothing
  - "False"
  text: Nothing named `data` is in the working directory yet.
- cells:
  - '`folder.mkdir()`'
  - data
  - —
  text: The folder is made; this line prints nothing.
- cells:
  - '`print(folder.exists())`'
  - data
  - "True"
  text: Now a folder is at the path.
- cells:
  - '`print((folder / "seeds.txt").exists())`'
  - data
  - "False"
  text: The folder is empty, so nothing is at `data/seeds.txt`.
```

## The trap

Running a script from another folder changes where its relative paths point. A program that finds its file from one folder can stop with a FileNotFoundError from another. [src:pydis-relative-path] [src:think-python-files]

Running the folder-making program a second time stops at `.mkdir()` with a FileExistsError, because the folder is already there. [src:psf-pathlib-mkdir]

## Quick checks

```quarry-quick
- id: programming-in-python/files-and-tables/locate-a-file-relative-to-the-working-directory/which-file
  q: A program runs with the working directory `/home/sam/garden` and calls `open("notes/plan.txt", encoding="utf-8")`. Which file does it open?
  a: '`/home/sam/garden/notes/plan.txt`.'
  why: A relative path is looked up from the working directory, so `notes/plan.txt` is joined to `/home/sam/garden`.
  cite: psf-open
- id: programming-in-python/files-and-tables/locate-a-file-relative-to-the-working-directory/name-and-parent
  q: What do `.name`, `.suffix` and `.parent` give for `Path("logs") / "may.csv"`?
  a: '`may.csv`, `.csv` and `logs`.'
  why: The name is the last part, the suffix is the name from its last dot, and the parent is the path without its last part.
  cite: psf-pathlib-properties
```
