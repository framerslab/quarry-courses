---
id: "21343ae0-f869-5f39-b215-11bdea6adce3"
slug: write-a-summary-csv
title: Write a summary CSV
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/files-and-tables/write-a-summary-csv
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-csv-writer
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: csv.writer'
    url: https://docs.python.org/3.13/library/csv.html#csv.writer
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-csv-writer-objects
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: Writer Objects'
    url: https://docs.python.org/3.13/library/csv.html#writer-objects
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-csv-dialects
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: Dialects and Formatting Parameters'
    url: https://docs.python.org/3.13/library/csv.html#dialects-and-formatting-parameters
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-csv-quote-minimal
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: csv.QUOTE_MINIMAL'
    url: https://docs.python.org/3.13/library/csv.html#csv.QUOTE_MINIMAL
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-dictionaries
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.5 Dictionaries
    url: https://docs.python.org/3.13/tutorial/datastructures.html#dictionaries
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-csv-reader
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, csv: csv.reader'
    url: https://docs.python.org/3.13/library/csv.html#csv.reader
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-repr
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 7.1 Fancier Output Formatting
    url: https://docs.python.org/3.13/tutorial/inputoutput.html#fancier-output-formatting
    accessed: "2026-12-25"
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
  - id: psf-dict-type
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Types: Mapping Types, dict'
    url: https://docs.python.org/3.13/builtins/stdtypes.html#mapping-types-dict
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: rfc4180
    publisher: Internet Engineering Task Force
    title: RFC 4180, Common Format and MIME Type for Comma-Separated Values (CSV) Files, section 2
    url: https://www.rfc-editor.org/rfc/rfc4180.html#section-2
    accessed: "2026-12-25"
    license: BCP 78
  - id: uvm-iterating-strings
    publisher: Clayton Cafiero, University of Vermont
    title: 'An Introduction to Programming and Computer Science with Python: Iterating over strings'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/11_loops/iterating_over_strings.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Write a summary CSV

## In plain words

At the end of the season the long seed list becomes a short one: each variety once, with its total.

`csv.writer` writes such a table. Each call of `writer.writerow(...)` turns one list into one comma-separated row, a line here, turning numbers into text on the way. [src:psf-csv-writer] [src:psf-csv-writer-objects] It puts quote marks around a field that holds a comma, and by default it ends each row with `\r\n`. [src:psf-csv-quote-minimal] [src:psf-csv-dialects] The file is opened with `newline=""`, as for reading. [src:psf-csv-writer]

Remember one sentence: one list in, one row out. To look it up, see csv.writer on the csv page of the Python 3.13 library reference. [src:psf-csv-writer]

## Picture

```quarry-visual
caption: Each list passed to writerow and the line it becomes
alt: A table of three lists and the lines they become. The header list becomes variety,packets. The list of kale and the number 7 becomes kale,7. The list of basil and 12 becomes basil,12. The kale row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - List written
    - Line in file
    rows:
    - - header list
      - variety,packets
    - - '[''kale'', 7]'
      - kale,7
    - - '[''basil'', 12]'
      - basil,12
    focus:
    - 2
  alt: A table of three lists and the lines they become. The header list becomes variety,packets. The list of kale and the number 7 becomes kale,7. The list of basil and 12 becomes basil,12. The kale row is marked.
```

![A table of three lists and the lines they become. The header list becomes variety,packets. The list of kale and the number 7 becomes kale,7. The list of basil and 12 becomes basil,12. The kale row is marked.](./assets/diagrams/write-a-summary-csv-picture-1.svg)

## Why it works

A dictionary keeps one total a key, and looping over it gives its keys in the order they were first added, so the summary lists kale before basil. [src:psf-dictionaries] [src:psf-dict-type] The loop asks `variety in counts`: a variety already in the dictionary has its packets added to its total, and a new one is stored with its first count. [src:psf-dictionaries]

A writer row may hold strings or numbers, [src:psf-csv-writer-objects] and the writer turns the numbers into text. [src:psf-csv-writer] So reading the summary back gives `'7'`, a string, as in the reading lesson. [src:psf-csv-reader]

The default line ending is `\r\n`, and the reader accepts it. [src:psf-csv-dialects] `repr()` shows a string with such characters written out, which is how the second example shows them. [src:psf-repr]

## The rule

`csv.writer(f)` on a file opened with `newline=""` writes each list passed to `writerow` as one row, a line unless a field holds a line break; [src:psf-csv-writer] [src:psf-csv-writer-objects] [src:rfc4180] numbers become text, a field holding a comma is quoted, and each row ends with `\r\n` by default. [src:psf-csv-writer] [src:psf-csv-quote-minimal] [src:psf-csv-dialects]

## How to do it

1. Work out the summary first, such as a dictionary of totals.
2. Open the output file with `"w"`, `encoding="utf-8"` and `newline=""`, in a with block. [src:psf-reading-writing-files] [src:psf-csv-writer]
3. Make the writer with `csv.writer(f)` and write the header row. [src:psf-csv-writer]
4. Write one row a key, as a list of the key and its total.
5. Read the file back with `csv.reader` and check its rows.

## Worked example

```quarry-example
- id: programming-in-python/files-and-tables/write-a-summary-csv/write-a-summary
  title: Total by variety and write it out
  code: |
    import csv

    rows = [["kale", "3"], ["basil", "12"], ["kale", "4"]]
    counts = {}
    for row in rows:
        variety = row[0]
        packets = int(row[1])
        if variety in counts:
            counts[variety] = counts[variety] + packets
        else:
            counts[variety] = packets

    with open("summary.csv", "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["variety", "packets"])
        for variety in counts:
            writer.writerow([variety, counts[variety]])

    with open("summary.csv", encoding="utf-8", newline="") as f:
        for row in csv.reader(f):
            print(row)
  stdin: ""
  output: |
    ['variety', 'packets']
    ['kale', '7']
    ['basil', '12']
  text: Predict the rows first, then run the file in an empty folder. `rows` is a list whose items are row lists, [src:psf-lists] in the form a reader gives them. [src:psf-csv-reader] `variety in counts` is True when the variety is already a key. [src:psf-dictionaries] kale appears twice and is totaled to 7, and the writer writes each total in its row. [src:psf-csv-writer-objects] Read back, the totals are strings. [src:psf-csv-reader]
- id: programming-in-python/files-and-tables/write-a-summary-csv/see-the-text
  title: See the text the writer made
  code: |
    import csv

    with open("summary.csv", "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["kale", 7])
        writer.writerow(["basil, sweet", 12])

    with open("summary.csv", encoding="utf-8", newline="") as f:
        print(repr(f.read()))
  stdin: ""
  output: |
    'kale,7\r\n"basil, sweet",12\r\n'
  text: Run the file. Each row ends with `\r\n`, and the field with a comma is inside quote marks. [src:psf-csv-dialects] [src:psf-csv-quote-minimal] `repr()` shows those characters written out. [src:psf-repr]
```

## Trace

```quarry-trace
caption: Trace the totals before the summary is written
columns:
- Row
- Key
- counts after
rows:
- cells:
  - '[''kale'', ''3'']'
  - kale
  - kale 3
  text: kale is not a key yet, so it is stored with 3.
- cells:
  - '[''basil'', ''12'']'
  - basil
  - kale 3, basil 12
  text: basil is added after kale.
- cells:
  - '[''kale'', ''4'']'
  - kale
  - kale 7, basil 12
  text: kale already has 3, so its total becomes 7; its place stays first.
```

## The trap

Opening the output file without `newline=""` can put an extra `\r` into each line on some systems. [src:psf-csv-writer]

A row is any iterable of strings or numbers, and a string is an iterable of its characters, so `writer.writerow("kale,7")` writes each character as a field of its own. Pass a list. [src:psf-csv-writer-objects] [src:uvm-iterating-strings]

## Quick checks

```quarry-quick
- id: programming-in-python/files-and-tables/write-a-summary-csv/one-row
  q: With the default settings, what does `writer.writerow(["leek", 5])` add to the file?
  a: The line `leek,5` followed by `\r\n`.
  why: The default dialect ends each row writerow writes with \r\n.
  cite: psf-csv-dialects
- id: programming-in-python/files-and-tables/write-a-summary-csv/read-back
  q: After the summary is read back with `csv.reader`, is kale's total the number 7 or the string `'7'`?
  a: The string `'7'`.
  why: The reader gives every field as a string, so 7 comes back as '7'.
  cite: psf-csv-reader
```
