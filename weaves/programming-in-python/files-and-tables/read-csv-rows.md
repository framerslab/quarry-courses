---
id: ba2cb0dd-f7fd-5b63-ab57-38016ea7ba35
slug: read-csv-rows
title: Read CSV rows
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/files-and-tables/read-csv-rows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-csv-reader
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: csv.reader'
    url: https://docs.python.org/3.13/library/csv.html#csv.reader
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-csv-reader-objects
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: Reader Objects'
    url: https://docs.python.org/3.13/library/csv.html#reader-objects
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-csv-dialects
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: Dialects and Formatting Parameters'
    url: https://docs.python.org/3.13/library/csv.html#dialects-and-formatting-parameters
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-reading-writing-files
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 7.2 Reading and Writing Files
    url: https://docs.python.org/3.13/tutorial/inputoutput.html#reading-and-writing-files
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.3 Lists
    url: https://docs.python.org/3.13/tutorial/introduction.html#lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6.1 More on Modules
    url: https://docs.python.org/3.13/tutorial/modules.html#more-on-modules
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: rfc4180
    publisher: Internet Engineering Task Force
    title: RFC 4180, Common Format and MIME Type for Comma-Separated Values (CSV) Files, section 2
    url: https://www.rfc-editor.org/rfc/rfc4180.html#section-2
    accessed: "2026-12-25"
    license: BCP 78
  - id: atbs-csv
    publisher: Al Sweigart
    title: 'Automate the Boring Stuff with Python, 3rd edition, chapter 18: CSV, JSON, and XML Files'
    url: https://automatetheboringstuff.com/3e/chapter18.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: uvm-elementary-statistics
    publisher: Clayton Cafiero, University of Vermont
    title: 'An Introduction to Programming and Computer Science with Python: Elementary statistics'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/14_data_analysis_and_presentation/elem_stats.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Read CSV rows

## In plain words

A seed list on paper has a heading line and then one line a variety, each with its name and its count.

A **CSV file** stores a table that way: each row, or record, is a line, with commas between the fields (a field in quote marks may hold line breaks, and then its record runs over more than one line). [src:rfc4180] [src:psf-csv-reader-objects] The `csv` module reads it. `csv.reader` gives each row as a **list of strings**, and `next(reader)` takes one row, such as the header. [src:psf-csv-reader] [src:psf-csv-reader-objects] The csv page says to open the file with `newline=""`. [src:psf-csv-reader]

Remember one sentence: each CSV row comes back as a list of strings. To look it up, see the csv page of the Python 3.13 library reference. [src:psf-csv-reader]

## Picture

```quarry-visual
caption: Each line of seeds.csv and the two strings of the row csv.reader gives for it
alt: A table of three lines of a CSV file and the two fields of the row csv.reader gives for each. The header line variety,packets gives the strings variety and packets. The line kale,3 gives the strings kale and 3. The line basil,12 gives the strings basil and 12. The kale row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Line in file
    - row[0]
    - row[1]
    rows:
    - - variety,packets
      - '''variety'''
      - '''packets'''
    - - kale,3
      - '''kale'''
      - '''3'''
    - - basil,12
      - '''basil'''
      - '''12'''
    focus:
    - 2
  alt: A table of three lines of a CSV file and the two fields of the row csv.reader gives for each. The header line variety,packets gives the strings variety and packets. The line kale,3 gives the strings kale and 3. The line basil,12 gives the strings basil and 12. The kale row is marked.
```

![A table of three lines of a CSV file and the two fields of the row csv.reader gives for each. The header line variety,packets gives the strings variety and packets. The line kale,3 gives the strings kale and 3. The line basil,12 gives the strings basil and 12. The kale row is marked.](./assets/diagrams/read-csv-rows-picture-1.svg)

## Why it works

The reader does no conversion: a count such as `3` comes back as the string `'3'`. [src:psf-csv-reader] So a row's fields are reached by index, as in any list, with `row[0]` for the first. [src:psf-lists] `+` on two fields joins their text instead of adding numbers. [src:psf-text]

`next(reader)` returns the next row, so calling it once before the loop takes the header and the loop then starts at the first data row. [src:psf-csv-reader-objects] [src:uvm-elementary-statistics]

A field that holds a comma is written inside quote marks, and the reader keeps that comma in the field instead of splitting there. [src:psf-csv-dialects] [src:atbs-csv] That is the reason to read CSV with the module rather than cut each line at every comma by hand.

## The rule

Open a CSV file with `newline=""` and pass it to `csv.reader`; each row is a list of strings, and `next(reader)` takes one row, such as the header. [src:psf-csv-reader] [src:psf-csv-reader-objects] A quoted field keeps its comma. [src:psf-csv-dialects] [src:atbs-csv]

## How to do it

1. Write `import csv` at the top of the program; it makes the module available under the name `csv`, as in `csv.reader(f)`. [src:psf-modules]
2. Open the file with `encoding="utf-8"` and `newline=""`, in a with block. [src:psf-reading-writing-files] [src:psf-csv-reader]
3. Make the reader with `csv.reader(f)`. [src:psf-csv-reader]
4. If the first line is a header, take it with `next(reader)`. [src:psf-csv-reader-objects] [src:uvm-elementary-statistics]
5. Loop over the reader and reach each field by its index. [src:atbs-csv] [src:psf-lists]

## Worked example

```quarry-example
- id: programming-in-python/files-and-tables/read-csv-rows/rows-as-lists
  title: Print each row as it is read
  code: |
    import csv

    with open("seeds.csv", "w", encoding="utf-8", newline="") as f:
        f.write("variety,packets\n")
        f.write("kale,3\n")
        f.write("basil,12\n")

    with open("seeds.csv", encoding="utf-8", newline="") as f:
        reader = csv.reader(f)
        for row in reader:
            print(row)
  stdin: ""
  output: |
    ['variety', 'packets']
    ['kale', '3']
    ['basil', '12']
  text: Run the file in an empty folder. The first block writes a small CSV file; the second prints each row the reader gives. Every field, the counts too, is a string. [src:psf-csv-reader]
- id: programming-in-python/files-and-tables/read-csv-rows/take-the-header
  title: Take the header, then the rows
  code: |
    import csv

    with open("seeds.csv", "w", encoding="utf-8", newline="") as f:
        f.write("variety,packets\n")
        f.write("kale,3\n")
        f.write("basil,12\n")

    with open("seeds.csv", encoding="utf-8", newline="") as f:
        reader = csv.reader(f)
        header = next(reader)
        print(header)
        for row in reader:
            print(row[0], "has", row[1], "packets")
  stdin: ""
  output: |
    ['variety', 'packets']
    kale has 3 packets
    basil has 12 packets
  text: Predict the output first, then run the file. `next(reader)` takes the header row, so the loop starts at kale. [src:psf-csv-reader-objects] `print` with several arguments writes them with one space between. [src:psf-print]
- id: programming-in-python/files-and-tables/read-csv-rows/quoted-comma
  title: A comma inside quote marks
  code: |
    import csv

    with open("seeds.csv", "w", encoding="utf-8", newline="") as f:
        f.write('"basil, sweet",12\n')

    with open("seeds.csv", encoding="utf-8", newline="") as f:
        for row in csv.reader(f):
            print(row)
            print(len(row))
  stdin: ""
  output: |
    ['basil, sweet', '12']
    2
  text: Run the file. The line holds two commas, but the first is inside quote marks, so the row has two fields, and the first keeps its comma. [src:psf-csv-dialects] [src:atbs-csv] `len(row)` gives the number of items in the list. [src:psf-lists]
```

## Trace

```quarry-trace
caption: Trace the program that takes the header first
columns:
- Step
- Row
- Output
rows:
- cells:
  - '`next(reader)`, then `print(header)`'
  - header
  - '[''variety'', ''packets'']'
  text: The first row is taken before the loop and printed as a list.
- cells:
  - loop, first pass
  - kale row
  - kale has 3 packets
  text: '`row[0]` is `''kale''` and `row[1]` is `''3''`.'
- cells:
  - loop, second pass
  - basil row
  - basil has 12 packets
  text: The last row; the loop then ends.
```

## The trap

Forgetting to take the header makes the loop treat `variety` and `packets` as data. Take it with `next(reader)` first. [src:psf-csv-reader-objects] [src:uvm-elementary-statistics]

Cutting a line at every comma by hand breaks a quoted field such as `"basil, sweet"` in two. Let the reader split it. [src:atbs-csv]

## Quick checks

```quarry-quick
- id: programming-in-python/files-and-tables/read-csv-rows/one-line
  q: What row does `csv.reader` give for the line `leek,7`?
  a: '`[''leek'', ''7'']`: a list of two strings.'
  why: The reader splits the line at the comma and does no conversion, so 7 stays the string '7'.
  cite: psf-csv-reader
- id: programming-in-python/files-and-tables/read-csv-rows/text-plus-text
  q: For the row `['kale', '3']`, what does `row[1] + row[1]` give?
  a: '`''33''`.'
  why: row[1] is the string '3', and + joins two strings, so the result is the string '33', not 6.
  cite: psf-text
```
