---
id: c7849496-c327-52e9-86ec-909d9b05ef23
slug: keep-each-objects-own-values
title: Keep each object's own values
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/define-your-own-objects/keep-each-objects-own-values
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-class-and-instance-variables
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.5 Class and Instance Variables
    url: https://docs.python.org/3.13/tutorial/classes.html#class-and-instance-variables
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-remarks
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.4 Random Remarks
    url: https://docs.python.org/3.13/tutorial/classes.html#random-remarks
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-class-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.2 Class Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#class-objects
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-class-instances
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 3.2.11 Class instances
    url: https://docs.python.org/3.13/reference/datamodel.html#id4
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Keep each object's own values

## In plain words

Every packet in a box says "seed" on the side, but each has its own name.

A **class variable** is an attribute of the class itself, shared by every instance, such as one assigned in the class body, outside any method; an **instance variable** is an attribute of one object, usually assigned through `self` in `__init__`. [src:psf-class-and-instance-variables] Reading `kale.kind` finds the shared value on the class when the object has no attribute of that name; an attribute on the object comes first. [src:psf-random-remarks] [src:psf-class-instances]

Remember one sentence: a value set on the object belongs to that object, and a value in the class body is shared. To look it up, see section 9.3.5 of the Python 3.13 tutorial, Class and Instance Variables. [src:psf-class-and-instance-variables]

## Picture

```quarry-visual
caption: Where a class variable and an instance variable are kept
alt: A table of two names of the Seed class. kind is kept on the class and shared by every object. name is kept on each object and not shared. The second row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Name
    - Kept on
    - Shared?
    rows:
    - - kind
      - the class
      - "yes"
    - - name
      - each object
      - "no"
    focus:
    - 2
  alt: A table of two names of the Seed class. kind is kept on the class and shared by every object. name is kept on each object and not shared. The second row is marked.
```

![A table of two names of the Seed class. kind is kept on the class and shared by every object. name is kept on each object and not shared. The second row is marked.](./assets/diagrams/keep-each-objects-own-values-picture-1.svg)

## Why it works

There is one class, so a value assigned in its body exists once, and every instance with no attribute of that name of its own reads the same one. [src:psf-class-and-instance-variables] [src:psf-class-instances] `__init__` runs once per new object, so `self.name = name` gives each object a value of its own. [src:psf-class-objects] [src:psf-class-and-instance-variables]

Sharing matters most for a list: one list in the class body is changed by the `append` of every object that reaches it, so a bed that should keep only its own crops needs its own list, made in `__init__`. [src:psf-class-and-instance-variables]

## The rule

Assign shared values in the class body and per-object values through `self` in `__init__`; give each object its own list there. [src:psf-class-and-instance-variables]

## How to do it

1. Write a value every object shares in the class body, as in `kind = "seed"`. [src:psf-class-and-instance-variables]
2. Write each value an object owns in `__init__`, through `self`, as in `self.name = name`. [src:psf-class-and-instance-variables]
3. For a list each object fills, write `self.crops = []` in `__init__`, never `crops = []` in the class body. [src:psf-class-and-instance-variables]

## Worked example

```quarry-example
- id: programming-in-python/define-your-own-objects/keep-each-objects-own-values/shared-and-own
  title: A shared kind, a name each
  code: |
    class Seed:
        kind = "seed"

        def __init__(self, name):
            self.name = name

    kale = Seed("kale")
    pea = Seed("pea")
    print(kale.kind, pea.kind)
    print(kale.name, pea.name)
  stdin: ""
  output: |
    seed seed
    kale pea
  text: Predict both lines, then run the file. Both objects read the class's `kind`, and each has its own `name`. [src:psf-class-and-instance-variables]
- id: programming-in-python/define-your-own-objects/keep-each-objects-own-values/one-list-for-every-bed
  title: One list for every bed
  code: |
    class Bed:
        crops = []

        def plant(self, crop):
            self.crops.append(crop)

    a = Bed()
    b = Bed()
    a.plant("kale")
    b.plant("pea")
    print(a.crops)
  stdin: ""
  output: |
    ['kale', 'pea']
  text: '`append` adds an item to the end of a list. [src:psf-more-on-lists] Predict the line, then run the file. `crops` is assigned in the class body, so `a` and `b` append to the same list. [src:psf-class-and-instance-variables]'
- id: programming-in-python/define-your-own-objects/keep-each-objects-own-values/a-list-for-each-bed
  title: A list for each bed
  code: |
    class Bed:
        def __init__(self):
            self.crops = []

        def plant(self, crop):
            self.crops.append(crop)

    a = Bed()
    b = Bed()
    a.plant("kale")
    b.plant("pea")
    print(a.crops)
    print(b.crops)
  stdin: ""
  output: |
    ['kale']
    ['pea']
  text: Run the file. `__init__` makes a new list for each object, so each bed keeps its own crops. [src:psf-class-and-instance-variables]
```

## Trace

```quarry-trace
caption: Trace the one list for every bed program
columns:
- Line
- The list
- Output
rows:
- cells:
  - '`class Bed:`'
  - Bed.crops = []
  - —
  text: The class body makes one list, kept on the class. [src:psf-class-and-instance-variables]
- cells:
  - '`a = Bed()` and `b = Bed()`'
  - Bed.crops = []
  - —
  text: Bed defines no __init__ that makes a list, so neither object gets one of its own. [src:psf-class-and-instance-variables]
- cells:
  - '`a.plant("kale")`'
  - '[''kale'']'
  - —
  text: self.crops finds the class's list, and append adds to it. [src:psf-class-instances] [src:psf-more-on-lists]
- cells:
  - '`b.plant("pea")`'
  - '[''kale'', ''pea'']'
  - —
  text: b finds the same list. [src:psf-class-and-instance-variables]
- cells:
  - '`print(a.crops)`'
  - '[''kale'', ''pea'']'
  - '[''kale'', ''pea'']'
  text: a shows both crops.
```

## The trap

A list written in the class body is one list for every object that has no `crops` of its own: an `append` through one such object changes that list, and every other such object shows the change. [src:psf-class-and-instance-variables] [src:psf-class-instances]

Assigning through an object, as in `pea.kind = "bean"`, does not change the class: it gives `pea` an attribute of its own, found before the class's, and the other objects still read `"seed"`. [src:psf-random-remarks] [src:psf-class-instances]

## Quick checks

```quarry-quick
- id: programming-in-python/define-your-own-objects/keep-each-objects-own-values/read-the-shared-value
  q: '`class Seed:` has `kind = "seed"` in its body and no other line assigns `kind`. `leek` is a Seed object. What is `leek.kind`?'
  a: '''seed''.'
  why: leek has no kind attribute of its own, so the class's shared value is found.
  cite: psf-class-and-instance-variables
- id: programming-in-python/define-your-own-objects/keep-each-objects-own-values/own-attribute-first
  q: '`class Seed:` has `kind = "seed"` in its body. `a` and `b` are Seed objects, and the only other line is `a.kind = "bean"`. What is `b.kind`?'
  a: '''seed''.'
  why: The assignment gave a an attribute of its own; b still finds the class's value.
  cite: psf-random-remarks
```
