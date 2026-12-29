---
id: "1d1f496a-8a23-5b4c-bd56-81ac0d804acf"
slug: choose-a-list-or-dictionary-for-a-roster
title: Choose a list or dictionary for a roster
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/lists-and-dictionaries/choose-a-list-or-dictionary-for-a-roster
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.3 Lists
    url: https://docs.python.org/3.13/tutorial/introduction.html#lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-dictionaries
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.5 Dictionaries
    url: https://docs.python.org/3.13/tutorial/datastructures.html#dictionaries
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-sequence-operations
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Common Sequence Operations'
    url: https://docs.python.org/3.13/library/stdtypes.html#common-sequence-operations
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-index-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: IndexError'
    url: https://docs.python.org/3.13/library/exceptions.html#IndexError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Choose a list or dictionary for a roster

## In plain words

A class has a seating order and a room for each student. The seating order is about position: who sits first, second, third. The rooms are about lookup: which room is Cy's?

A list fits the first job: its items keep their order and are read by position. A dictionary fits the second: it reads a value by a key, such as a name, without counting along. [src:psf-lists] [src:psf-dictionaries]

Remember one sentence: position means a list, lookup by name means a dictionary. The choice is this lesson's advice; the two types are described in sections 3.1.3 and 5.5 of the Python 3.13 tutorial. [src:psf-lists] [src:psf-dictionaries]

## Picture

```quarry-visual
caption: Which type answers each roster question [src:psf-lists]
alt: A table of three roster questions. Who sits second is answered by the list, read with seats[1]. Cy's room is answered by the dictionary, read with rooms with the key Cy. Who is first is answered by the list, read with seats[0]. The first two rows are marked. [src:psf-lists] [src:psf-dictionaries]
drawing:
  kind: value_rows
  params:
    headings:
    - Question
    - Choose
    - Read with
    rows:
    - - Who sits 2nd?
      - list
      - seats[1]
    - - Cy's room?
      - dictionary
      - rooms["Cy"]
    - - Who is first?
      - list
      - seats[0]
    focus:
    - 1
    - 2
  alt: A table of three roster questions. Who sits second is answered by the list, read with seats[1]. Cy's room is answered by the dictionary, read with rooms with the key Cy. Who is first is answered by the list, read with seats[0]. The first two rows are marked. [src:psf-lists] [src:psf-dictionaries]
```

![A table of three roster questions. Who sits second is answered by the list, read with seats\[1\]. Cy's room is answered by the dictionary, read with rooms with the key Cy. Who is first is answered by the list, read with seats\[0\]. The first two rows are marked.](./assets/diagrams/choose-a-list-or-dictionary-for-a-roster-picture-1.svg)

## Why it works

A list of names can say where Cy sits, but it holds no rooms. The plain way to find a room by name is to store the rooms by name: a dictionary keyed by name reads Cy's room directly. [src:psf-dictionaries]

Each name used as a key holds one room, because keys are unique. Several names can hold the same room, because values can repeat. [src:psf-dictionaries]

A list allows repeats and keeps order, so it suits a sequence such as a seating plan or a queue. [src:psf-lists] [src:psf-sequence-operations]

## The rule

Use a list when the order or position of values matters, and read it by index. Use a dictionary when values are looked up by a key such as a name, and read it by key. Keys of a dictionary are unique; values and list items may repeat. [src:psf-lists] [src:psf-dictionaries]

## How to do it

1. Write the questions the program must answer.
2. If a question asks by position, such as first or next, keep a list. [src:psf-lists]
3. If a question asks by a name or code, keep a dictionary with that name as the key. [src:psf-dictionaries]
4. Check the keys: each key holds one value only. [src:psf-dictionaries]
5. Use both when the program needs both kinds of question.

## Worked example

```quarry-example
- id: programming-in-python/lists-and-dictionaries/choose-a-list-or-dictionary-for-a-roster/seats-and-rooms
  title: Keep a seating list and a room dictionary
  code: |
    seats = ["Ada", "Ben", "Cy"]
    rooms = {"Ada": "B2", "Ben": "A1", "Cy": "B2"}
    print(seats[1])
    print(rooms["Cy"])
    seats.append("Dee")
    rooms["Dee"] = "A1"
    print(seats)
    print(rooms["Dee"])
  stdin: ""
  output: |
    Ben
    B2
    ['Ada', 'Ben', 'Cy', 'Dee']
    A1
  text: Predict the four output lines first, then run the file. The list answers who sits second; the dictionary answers Cy's room without counting along. Dee is added to both. [src:psf-lists] [src:psf-dictionaries]
```

## Trace

```quarry-trace
caption: Trace the roster program [src:psf-dictionaries]
columns:
- Line
- Reads
- Output
rows:
- cells:
  - '`print(seats[1])`'
  - the item at index 1
  - Ben
  text: Position 1 is the second seat. [src:psf-lists]
- cells:
  - '`print(rooms["Cy"])`'
  - the value of key Cy
  - B2
  text: The room is read by name. [src:psf-dictionaries]
- cells:
  - '`seats.append("Dee")`, `rooms["Dee"] = "A1"`'
  - —
  - —
  text: Dee joins the end of the list and becomes a key. [src:psf-more-on-lists] [src:psf-dictionaries]
- cells:
  - '`print(seats)`'
  - the whole list
  - '[''Ada'', ''Ben'', ''Cy'', ''Dee'']'
  text: The list keeps its order. [src:psf-lists]
- cells:
  - '`print(rooms["Dee"])`'
  - the value of key Dee
  - A1
  text: The new pair is read by name. [src:psf-dictionaries]
```

## The trap

Using a name as a list index stops the program: `seats["Cy"]` raises a TypeError, because a list index is a whole number. Keep a dictionary for lookups by name. [src:psf-index-error]

Using one dictionary for values that share a key loses one of them: storing a second value with the same key replaces the first. [src:psf-dictionaries]

## Quick checks

```quarry-quick
- id: programming-in-python/lists-and-dictionaries/choose-a-list-or-dictionary-for-a-roster/pick-the-type
  q: 'A program must answer two questions about a library: which book is fifth on the returns trolley, and which shelf holds a given title. Which type fits each question?'
  a: A list for the trolley, and a dictionary from title to shelf.
  why: The fifth book is a question of position, read with an index. The shelf is looked up by the title, a key.
  cite: psf-dictionaries
- id: programming-in-python/lists-and-dictionaries/choose-a-list-or-dictionary-for-a-roster/shared-key
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    rooms = {"Ada": "B2"}
    rooms["Ada"] = "A1"
    print(rooms)
    ~~~
  a: 'It displays {''Ada'': ''A1''}.'
  why: Ada is already a key, so storing again replaces B2 with A1; the dictionary still holds one pair.
  cite: psf-dictionaries
```
