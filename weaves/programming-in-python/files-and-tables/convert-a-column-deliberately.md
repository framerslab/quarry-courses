---
id: "203bad8c-c302-545f-824e-c1208b744713"
slug: convert-a-column-deliberately
title: Convert a column deliberately
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/files-and-tables/convert-a-column-deliberately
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
  - id: psf-int
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: int'
    url: https://docs.python.org/3.13/library/functions.html#int
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-float
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: float'
    url: https://docs.python.org/3.13/library/functions.html#float
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-value-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: ValueError'
    url: https://docs.python.org/3.13/library/exceptions.html#ValueError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-type-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: TypeError'
    url: https://docs.python.org/3.13/library/exceptions.html#TypeError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-exceptions-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.2 Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.1 Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-binary-arithmetic
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.7 Binary arithmetic operations
    url: https://docs.python.org/3.13/reference/expressions.html#binary-arithmetic-operations
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Convert a column deliberately

## In plain words

A cashier reading prices off a list adds the amounts, not the written words.

Every field a CSV reader gives is a string. [src:psf-csv-reader] To add up a column or compare its values as numbers, **convert it** on purpose: `int()` for whole numbers and `float()` for numbers with a decimal point. [src:psf-int] [src:psf-float] This course converts each value once, right after the row is read. Converting a field whose text the chosen function cannot read, such as `'seven'`, or `'2.5'` with `int()`, raises a ValueError, which stops the program when nothing handles it. [src:psf-value-error] [src:psf-exceptions-tutorial]

Remember one sentence: convert each number column once, as soon as it is read. To look it up, see int and float in the built-in functions of the Python 3.13 library reference. [src:psf-int] [src:psf-float]

## Picture

```quarry-visual
caption: Three fields and what int() and float() give for each [src:psf-int] [src:psf-float]
alt: A table of three text fields. The field 3 gives 3 with int and 3.0 with float. The field 2.5 raises ValueError with int and gives 2.5 with float. The field seven raises ValueError with both. The 2.5 row is marked. [src:psf-int] [src:psf-float] [src:psf-value-error]
drawing:
  kind: value_rows
  params:
    headings:
    - Field
    - int()
    - float()
    rows:
    - - '''3'''
      - "3"
      - "3.0"
    - - '''2.5'''
      - ValueError
      - "2.5"
    - - '''seven'''
      - ValueError
      - ValueError
    focus:
    - 2
  alt: A table of three text fields. The field 3 gives 3 with int and 3.0 with float. The field 2.5 raises ValueError with int and gives 2.5 with float. The field seven raises ValueError with both. The 2.5 row is marked. [src:psf-int] [src:psf-float] [src:psf-value-error]
```

![A table of three text fields. The field 3 gives 3 with int and 3.0 with float. The field 2.5 raises ValueError with int and gives 2.5 with float. The field seven raises ValueError with both. The 2.5 row is marked.](./assets/diagrams/convert-a-column-deliberately-picture-1.svg)

## Why it works

`+` joins two strings and `*` repeats one, while on numbers they add and multiply, so `'3' + '3'` is `'33'` and `3 + 3` is 6. [src:psf-text] [src:psf-numbers] A column left as text gives no error when it is joined, only a wrong answer. [src:psf-text]

`int('2.5')` raises a ValueError, because `int()` given a string reads only a whole number; `float('2.5')` gives 2.5. [src:psf-int] [src:psf-float] [src:psf-value-error] A word such as `seven` is a string, the right type, but no number, so both raise a ValueError. [src:psf-value-error]

Converting once, into a name such as `packets`, keeps the rest of the loop working with a number and puts any error at the one line where the conversion happens.

## The rule

A CSV field is a string until it is converted. [src:psf-csv-reader] Convert a number column with `int()` or `float()` once, right after the row is read; a field that is not such a number raises a ValueError. [src:psf-int] [src:psf-float] [src:psf-value-error]

## How to do it

1. Decide what each column holds: text, whole numbers or numbers with a decimal point.
2. Right after the row is read, convert each number column into a name of its own, such as `packets = int(row[1])`: the course's practice, with int doing the conversion. [src:psf-int]
3. Use that name, never `row[1]`, in every calculation after it.
4. If the program stops with a ValueError, the conversion refused the field it was given, such as a word in a number column. [src:psf-value-error] [src:psf-int] To see that field, add a line that prints it before the conversion and run the file again.

## Worked example

```quarry-example
- id: programming-in-python/files-and-tables/convert-a-column-deliberately/text-or-number
  title: Join the text, add the numbers
  code: |
    row = ["kale", "3"]
    print(row[1] + row[1])
    packets = int(row[1])
    print(packets + packets)
  stdin: ""
  output: "33\n6\n"
  text: Predict both lines, then run the file. The strings join into 33; once converted, the numbers add to 6. [src:psf-text] [src:psf-int]
- id: programming-in-python/files-and-tables/convert-a-column-deliberately/total-a-column
  title: Total the packets column
  code: |
    import csv

    with open("seeds.csv", "w", encoding="utf-8", newline="") as f:
        f.write("variety,packets\n")
        f.write("kale,3\n")
        f.write("basil,12\n")
        f.write("leek,7\n")

    total = 0
    with open("seeds.csv", encoding="utf-8", newline="") as f:
        reader = csv.reader(f)
        next(reader)
        for row in reader:
            packets = int(row[1])
            total = total + packets
    print("Total packets:", total)
  stdin: ""
  output: |
    Total packets: 22
  text: 'Run the file in an empty folder. The header is taken, then each count is converted once and added: 3 + 12 + 7 is 22. [src:psf-csv-reader-objects] [src:psf-int]'
- id: programming-in-python/files-and-tables/convert-a-column-deliberately/a-word-in-the-column
  title: A word where a number belongs
  code: |
    import csv

    with open("seeds.csv", "w", encoding="utf-8", newline="") as f:
        f.write("variety,packets\n")
        f.write("kale,3\n")
        f.write("leek,seven\n")
        f.write("basil,12\n")

    with open("seeds.csv", encoding="utf-8", newline="") as f:
        reader = csv.reader(f)
        next(reader)
        for row in reader:
            packets = int(row[1])
            print(row[0], packets)
  stdin: ""
  output: |
    kale 3
  exception: ValueError
  text: Predict the output first, then run the file. The kale row converts and prints. `int('seven')` raises a ValueError, so the program stops before the basil row. [src:psf-int] [src:psf-value-error]
```

## Trace

```quarry-trace
caption: Trace the running total of the packets column [src:psf-int]
columns:
- Row
- row[1]
- packets
- total
rows:
- cells:
  - kale
  - '''3'''
  - "3"
  - "3"
  text: The string '3' becomes the number 3 and is added to 0. [src:psf-int]
- cells:
  - basil
  - '''12'''
  - "12"
  - "15"
  text: "3 + 12 is 15. [src:psf-numbers]"
- cells:
  - leek
  - '''7'''
  - "7"
  - "22"
  text: "15 + 7 is 22, the total printed after the loop. [src:psf-numbers]"
```

## The trap

Adding `row[1]` without converting it joins text: the total of `'3'` and `'12'` would read `'312'` if it started from an empty string. [src:psf-text] Starting from 0 stops with a TypeError instead, since `+` cannot add a string to a number. [src:psf-binary-arithmetic] [src:psf-type-error]

`int("2.5")` raises a ValueError. [src:psf-int] [src:psf-value-error] A column with decimal points needs `float()`. [src:psf-float]

## Quick checks

```quarry-quick
- id: programming-in-python/files-and-tables/convert-a-column-deliberately/times-two
  q: For the row `['basil', '12']`, what does `row[1] * 2` give, and what does `int(row[1]) * 2` give?
  a: '`''1212''` and 24.'
  why: '`*` with a sequence and an integer repeats the sequence, so the string comes back twice; after int, both are numbers and `*` multiplies them, giving 24.'
  cite: psf-binary-arithmetic
- id: programming-in-python/files-and-tables/convert-a-column-deliberately/which-function
  q: 'A column holds the field `2.5`. Which conversion keeps its value: `int()` or `float()`?'
  a: '`float()`, which gives 2.5.'
  why: float reads the decimal point in the string '2.5' and gives the number 2.5.
  cite: psf-float
```
