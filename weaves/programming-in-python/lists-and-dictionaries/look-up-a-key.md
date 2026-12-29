---
id: "4041b157-3598-503d-885f-3579e94b8b87"
slug: look-up-a-key
title: Look up a key
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/lists-and-dictionaries/look-up-a-key
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-dictionaries
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.5 Dictionaries
    url: https://docs.python.org/3.13/tutorial/datastructures.html#dictionaries
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-key-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: KeyError'
    url: https://docs.python.org/3.13/library/exceptions.html#KeyError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Look up a key

## In plain words

A phone book is not read by position: you look up a name and read the number beside it.

A **dictionary** works that way. It holds **key: value** pairs between curly braces, such as `{"Ada": 4098, "Ben": 4139}`. Each key appears once, and `phone["Ada"]` gives the value stored with the key `"Ada"`. [src:psf-dictionaries]

Storing with a key, as in `phone["Cy"] = 4127`, adds the pair when the key is new and replaces the old value when the key is already there. `"Ben" in phone` is `True` when `"Ben"` is a key. [src:psf-dictionaries]

Remember one sentence: a dictionary finds a value by its key. To look it up, see section 5.5 of the Python 3.13 tutorial, on dictionaries. [src:psf-dictionaries]

## Picture

```quarry-visual
caption: The phone dictionary after the worked example's lines [src:psf-dictionaries]
alt: A table of the dictionary phone after the worked example runs. The key Ada holds 4100, the key Ben 4139 and the key Cy 4127. The row for Ada is marked, since its value was replaced. [src:psf-dictionaries]
drawing:
  kind: value_rows
  params:
    headings:
    - Key
    - Value
    rows:
    - - Ada
      - "4100"
    - - Ben
      - "4139"
    - - Cy
      - "4127"
    focus:
    - 1
  alt: A table of the dictionary phone after the worked example runs. The key Ada holds 4100, the key Ben 4139 and the key Cy 4127. The row for Ada is marked, since its value was replaced. [src:psf-dictionaries]
```

![A table of the dictionary phone after the worked example runs. The key Ada holds 4100, the key Ben 4139 and the key Cy 4127. The row for Ada is marked, since its value was replaced.](./assets/diagrams/look-up-a-key-picture-1.svg)

## Why it works

A list is indexed by whole-number positions; a dictionary is indexed by its keys. Strings and numbers can be keys. [src:psf-dictionaries]

Keys are unique within one dictionary, so storing with a key in use forgets the old value. In the worked example, `phone["Ada"] = 4100` replaces 4098, and the dictionary still holds three pairs. [src:psf-dictionaries]

Reading a key that is not there stops the program with a KeyError. Test with `in` first. Printing a dictionary shows its pairs in curly braces, in the order the keys were added. [src:psf-dictionaries] [src:psf-key-error]

## The rule

A dictionary holds key: value pairs with unique keys. `d[k]` gives the value stored with key `k`, and a missing key raises a KeyError. `d[k] = v` adds the pair, or replaces the value when `k` is already a key. `k in d` is `True` when `k` is a key. [src:psf-dictionaries] [src:psf-key-error]

## How to do it

1. Write each key with its value, in pairs, as the dictionary is built. [src:psf-dictionaries]
2. For `d[k] = v`, replace the value if `k` is already a key; otherwise add the new pair at the end, since the keys keep the order they were added in. [src:psf-dictionaries]
3. For `d[k]`, find the key and read its value; if the key is missing, the program stops with a KeyError. [src:psf-key-error]
4. For `k in d`, answer `True` when `k` is one of the keys, and `False` otherwise. [src:psf-dictionaries]

## Worked example

```quarry-example
- id: programming-in-python/lists-and-dictionaries/look-up-a-key/phone-book
  title: Store, replace and read by key
  code: |
    phone = {"Ada": 4098, "Ben": 4139}
    phone["Cy"] = 4127
    phone["Ada"] = 4100
    print(phone["Ada"])
    print(phone)
    print("Ben" in phone)
  stdin: ""
  output: "4100\n{'Ada': 4100, 'Ben': 4139, 'Cy': 4127}\nTrue\n"
  text: Predict the three output lines first, then run the file. Cy is a new key, so its pair is added; Ada is already a key, so its value is replaced. Python prints the text keys with single quotation marks. [src:psf-dictionaries]
- id: programming-in-python/lists-and-dictionaries/look-up-a-key/missing-key
  title: Read a key that is not there
  code: |
    phone = {"Ada": 4098}
    print(phone["Dee"])
  stdin: ""
  output: ""
  exception: KeyError
  text: Save the two lines as `dee.py` and run the file. Dee is not a key, so the program stops with a KeyError. [src:psf-key-error]
```

## Trace

```quarry-trace
caption: Trace the phone book program [src:psf-dictionaries]
columns:
- Line
- phone
- Output
rows:
- cells:
  - '`phone = {...}`'
  - Ada 4098, Ben 4139
  - —
  text: Two pairs. [src:psf-dictionaries]
- cells:
  - '`phone["Cy"] = 4127`'
  - Ada 4098, Ben 4139, Cy 4127
  - —
  text: Cy is new, so the pair is added. [src:psf-dictionaries]
- cells:
  - '`phone["Ada"] = 4100`'
  - Ada 4100, Ben 4139, Cy 4127
  - —
  text: Ada is already a key, so 4098 is replaced. [src:psf-dictionaries]
- cells:
  - '`print(phone["Ada"])`'
  - unchanged
  - "4100"
  text: The value stored with Ada. [src:psf-dictionaries]
- cells:
  - '`print(phone)`'
  - unchanged
  - '{''Ada'': 4100, ''Ben'': 4139, ''Cy'': 4127}'
  text: The pairs are printed in curly braces, in the order the keys were added. [src:psf-dictionaries]
- cells:
  - '`print("Ben" in phone)`'
  - unchanged
  - "True"
  text: Ben is a key. [src:psf-dictionaries]
```

## The trap

Reading a key that was never stored stops the program with a KeyError. When a key may be missing, test it with `in` first. [src:psf-key-error] [src:psf-dictionaries]

A dictionary is not read by position. `phone[0]` looks for the key 0, not the first pair, and here it stops with a KeyError because 0 is not one of its keys. [src:psf-dictionaries] [src:psf-key-error]

## Quick checks

```quarry-quick
- id: programming-in-python/lists-and-dictionaries/look-up-a-key/replace-a-value
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    stock = {"pens": 4, "cups": 2}
    stock["pens"] = 9
    stock["jars"] = 1
    print(stock["pens"])
    print(stock)
    ~~~
  a: 'It displays 9 and then {''pens'': 9, ''cups'': 2, ''jars'': 1}.'
  why: pens is already a key, so its value becomes 9 and it keeps its place. jars is new, so a third pair is added at the end.
  cite: psf-dictionaries
- id: programming-in-python/lists-and-dictionaries/look-up-a-key/in-or-crash
  q: '`ages = {"Ada": 12}`. What does `print("Ben" in ages)` display, and what does `print(ages["Ben"])` do?'
  a: The first displays False. The second stops the program with a KeyError.
  why: Ben is not a key. `in` answers the question; reading the missing key raises KeyError.
  cite: psf-dictionaries
```
