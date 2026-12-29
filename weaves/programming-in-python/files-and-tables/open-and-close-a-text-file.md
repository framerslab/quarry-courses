---
id: "9c745ba2-2124-5c29-b199-a553ef276e41"
slug: open-and-close-a-text-file
title: Open and close a text file
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/files-and-tables/open-and-close-a-text-file
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-reading-writing-files
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 7.2 Reading and Writing Files
    url: https://docs.python.org/3.13/tutorial/inputoutput.html#reading-and-writing-files
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-file-methods
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 7.2.1 Methods of File Objects
    url: https://docs.python.org/3.13/tutorial/inputoutput.html#methods-of-file-objects
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: uvm-reading-file
    publisher: Clayton Cafiero, University of Vermont
    title: 'An Introduction to Programming and Computer Science with Python: Reading from a file'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/13_file_io/reading_file.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: atbs-files
    publisher: Al Sweigart
    title: 'Automate the Boring Stuff with Python, 3rd edition, chapter 10: Reading and Writing Files'
    url: https://automatetheboringstuff.com/3e/chapter10.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: psf-open
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Functions: open'
    url: https://docs.python.org/3.13/builtins/functions.html#open
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Open and close a text file

## In plain words

A notebook is opened, written in or read, and closed again before it goes back on the shelf.

`open()` gives a **file object** for one file. Its mode says what the program will do: `"w"` writes and first erases the file, `"a"` adds to its end, and `"r"`, the default, reads. A **with block** closes the file when the block ends, even if an exception stops it. [src:psf-reading-writing-files] The tutorial recommends `encoding="utf-8"` for text files. [src:psf-reading-writing-files]

Remember one sentence: open in the mode you mean, inside a with block. To look it up, see section 7.2 of the Python 3.13 tutorial, on reading and writing files. [src:psf-reading-writing-files]

## Picture

```quarry-visual
caption: Three modes of open() and what each does to the lines already in the file [src:psf-reading-writing-files]
alt: A table of three modes. r reads and keeps the file's lines. w writes and erases the lines that were there. a adds to the end and keeps them. The w row is marked. [src:psf-reading-writing-files]
drawing:
  kind: value_rows
  params:
    headings:
    - Mode
    - Does
    - Old lines
    rows:
    - - '"r"'
      - reads
      - kept
    - - '"w"'
      - writes
      - erased
    - - '"a"'
      - adds to end
      - kept
    focus:
    - 2
  alt: A table of three modes. r reads and keeps the file's lines. w writes and erases the lines that were there. a adds to the end and keeps them. The w row is marked. [src:psf-reading-writing-files]
```

![A table of three modes. r reads and keeps the file's lines. w writes and erases the lines that were there. a adds to the end and keeps them. The w row is marked.](./assets/diagrams/open-and-close-a-text-file-picture-1.svg)

## Why it works

A file object reads and writes strings in text mode. On a file newly opened to read, `f.read()` returns the whole file as one string, and a loop over the file gives one line at a time with its `\n` still at the end when the line has one, so `print(line, end="")` prints it without a second line break. [src:psf-file-methods] [src:uvm-reading-file] On a file opened with `"w"` or `"a"`, `f.write(s)` writes the string and returns the number of characters written. [src:psf-file-methods]

Text written without closing the file might not all reach the disk, even when the program ends with no error. [src:psf-reading-writing-files] A with block closes the file at its end, and `f.closed` is True afterwards; a closed file object cannot be read or written again. [src:psf-reading-writing-files]

## The rule

`open(name, "w", encoding="utf-8")` erases the file, and its writes then fill it; `"a"` writes at its end and `"r"`, the default, reads it. [src:psf-reading-writing-files] [src:psf-open] A with block closes the file when it ends, and the closed file object cannot read or write again. [src:psf-reading-writing-files]

## How to do it

1. Decide whether the program reads, replaces or adds to the file, and pick `"r"`, `"w"` or `"a"`. [src:psf-open]
2. Write `with open(name, mode, encoding="utf-8") as f:` and put every read or write of the file in the indented block. [src:psf-reading-writing-files]
3. End each written line with `\n`. [src:atbs-files]
4. To read, open the file in a block of its own with `"r"`, the default, then read the whole file with `f.read()` or loop over `f` for one line at a time. [src:psf-open] [src:psf-file-methods]
5. After the block ends, use the text you read: the closed file object can no longer read or write. [src:psf-reading-writing-files]

## Worked example

```quarry-example
- id: programming-in-python/files-and-tables/open-and-close-a-text-file/write-then-read
  title: Write two lines, read them back
  code: |
    with open("seeds.txt", "w", encoding="utf-8") as f:
        f.write("kale\n")
        f.write("basil\n")

    with open("seeds.txt", encoding="utf-8") as f:
        text = f.read()
    print(text, end="")
    print(f.closed)
  stdin: ""
  output: |
    kale
    basil
    True
  text: Run the file in an empty folder. The first block writes two lines to `seeds.txt`; the second reads the whole file into `text`. [src:psf-file-methods] After the block, `f.closed` is True. [src:psf-reading-writing-files]
- id: programming-in-python/files-and-tables/open-and-close-a-text-file/append-then-erase
  title: Add a line, then replace them all
  code: |
    with open("seeds.txt", "w", encoding="utf-8") as f:
        f.write("kale\n")
    with open("seeds.txt", "a", encoding="utf-8") as f:
        f.write("basil\n")
    with open("seeds.txt", encoding="utf-8") as f:
        for line in f:
            print(line, end="")

    with open("seeds.txt", "w", encoding="utf-8") as f:
        f.write("leek\n")
    with open("seeds.txt", encoding="utf-8") as f:
        print(f.read(), end="")
  stdin: ""
  output: |
    kale
    basil
    leek
  text: Predict the output first, then run the file in an empty folder. `"a"` adds basil after kale, so the loop prints both. The last `"w"` erases them, so the file then holds only leek. [src:psf-reading-writing-files]
- id: programming-in-python/files-and-tables/open-and-close-a-text-file/read-after-close
  title: Use the file after its block
  code: |
    with open("seeds.txt", "w", encoding="utf-8") as f:
        f.write("kale\n")
    print(f.read())
  stdin: ""
  output: ""
  exception: ValueError
  text: Run the file. The with block has closed `f`, so `f.read()` stops the program with a ValueError, as in the tutorial's own example. [src:psf-reading-writing-files]
```

## Trace

```quarry-trace
caption: Trace what seeds.txt holds after each block of the add-then-replace program
columns:
- Block
- Mode
- File holds
rows:
- cells:
  - "1"
  - '"w"'
  - kale
  text: The file is made and kale is written.
- cells:
  - "2"
  - '"a"'
  - kale, basil
  text: basil is added at the end; kale is kept.
- cells:
  - "3"
  - '"r"'
  - kale, basil
  text: The loop prints both lines and the file does not change.
- cells:
  - "4"
  - '"w"'
  - leek
  text: Opening with "w" erases both lines, then `f.write` writes leek. [src:psf-reading-writing-files] [src:psf-file-methods]
- cells:
  - "5"
  - '"r"'
  - leek
  text: '`f.read()` returns `leek` with its line break.'
```

## The trap

Opening a file with `"w"` to add one line erases every line it held. Use `"a"` to add. [src:psf-reading-writing-files]

`f.write("kale")` adds no line break of its own: `f.write("kale")` then `f.write("basil")` put `kalebasil` on one line. [src:atbs-files]

## Quick checks

```quarry-quick
- id: programming-in-python/files-and-tables/open-and-close-a-text-file/what-is-left
  q: '`plan.txt` holds two lines. A program opens it with `"w"` and writes `"mint\n"`. What does the file hold afterwards?'
  a: 'One line: mint.'
  why: Mode "w" erases the file before writing, so the two old lines are gone.
  cite: psf-reading-writing-files
- id: programming-in-python/files-and-tables/open-and-close-a-text-file/count-written
  q: What number does `f.write("basil\n")` return?
  a: "6."
  why: 'write returns the number of characters written: five letters and the line break.'
  cite: psf-file-methods
```
