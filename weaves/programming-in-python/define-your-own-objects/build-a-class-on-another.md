---
id: "97ca579a-30a2-5e46-95fc-6df7a92d06c8"
slug: build-a-class-on-another
title: Build a class on another
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/define-your-own-objects/build-a-class-on-another
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-inheritance
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.5 Inheritance
    url: https://docs.python.org/3.13/tutorial/classes.html#inheritance
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-isinstance
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: isinstance'
    url: https://docs.python.org/3.13/library/functions.html#isinstance
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-issubclass
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: issubclass'
    url: https://docs.python.org/3.13/library/functions.html#issubclass
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-class-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.2 Class Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#class-objects
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-instance-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.3 Instance Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#instance-objects
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-attribute-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: AttributeError'
    url: https://docs.python.org/3.13/library/exceptions.html#AttributeError
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-remarks
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.4 Random Remarks
    url: https://docs.python.org/3.13/tutorial/classes.html#random-remarks
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
---

# Build a class on another

## In plain words

A herb packet is a seed packet with one more instruction on the back.

**Inheritance** builds a new class on an existing one: `class Herb(Seed):` makes Herb a **derived class** of the **base class** Seed. [src:psf-inheritance] An attribute not found on a Herb object or in Herb is looked up in Seed, so a Herb object has Seed's `__init__` and `add` without writing them again. [src:psf-random-remarks] [src:psf-inheritance] `isinstance(basil, Seed)` is True for a Herb object, because Herb is derived from Seed. [src:psf-inheritance] [src:psf-isinstance]

Remember one sentence: a name the new class does not define is looked for next in the class it is built on. To look it up, see section 9.5 of the Python 3.13 tutorial, Inheritance. [src:psf-inheritance]

## Picture

```quarry-visual
caption: Where each name is found for the Herb object basil [src:psf-inheritance] [src:psf-instance-objects]
alt: A table of three names looked up on the Herb object basil. basil.name is found on the object. basil.add is found in Seed, the base class. basil.cuttings is found in Herb. The second row is marked. [src:psf-instance-objects] [src:psf-inheritance]
drawing:
  kind: value_rows
  params:
    headings:
    - Looked up
    - Found in
    rows:
    - - basil.name
      - the object
    - - basil.add
      - Seed
    - - basil.cuttings
      - Herb
    focus:
    - 2
  alt: A table of three names looked up on the Herb object basil. basil.name is found on the object. basil.add is found in Seed, the base class. basil.cuttings is found in Herb. The second row is marked. [src:psf-instance-objects] [src:psf-inheritance]
```

![A table of three names looked up on the Herb object basil. basil.name is found on the object. basil.add is found in Seed, the base class. basil.cuttings is found in Herb. The second row is marked.](./assets/diagrams/build-a-class-on-another-picture-1.svg)

## Why it works

Python remembers the base class when it makes the derived class, and when a name is not found in the class it searches the base class next. [src:psf-inheritance] Making a Herb runs the `__init__` found that way, Seed's, so `Herb("basil", 4)` stores a name and a count. [src:psf-inheritance] [src:psf-class-objects]

The search goes from the derived class to the base, never back: a Seed object has no `cuttings`, so `kale.cuttings()` raises an AttributeError. [src:psf-inheritance] [src:psf-attribute-error] `issubclass(Herb, Seed)` checks whether Herb is a subclass of Seed, and returns True. [src:psf-issubclass]

## The rule

`class D(B):` derives D from B; a name not found on a D object or in D is looked up in B. `isinstance(obj, B)` is True for an instance of B or of a class derived from it. [src:psf-inheritance] [src:psf-isinstance]

## How to do it

1. Write the base class's name in parentheses after the new class's name, as in `class Herb(Seed):`. [src:psf-inheritance]
2. Write in the derived class only what is new, such as a `cuttings` method. [src:psf-inheritance]
3. To find where a name comes from, look on the object, then in its class, then in the base class. [src:psf-random-remarks] [src:psf-inheritance]

## Worked example

```quarry-example
- id: programming-in-python/define-your-own-objects/build-a-class-on-another/a-herb-packet
  title: A herb packet
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

        def add(self, n):
            self.packets += n

        def seeds(self, per_packet):
            return self.packets * per_packet

    class Herb(Seed):
        def cuttings(self):
            return self.packets * 2

    basil = Herb("basil", 4)
    basil.add(1)
    print(basil.name, basil.packets)
    print(basil.cuttings())
  stdin: ""
  output: |
    basil 5
    10
  text: Predict both lines, then run the file. `__init__` and `add` come from Seed, and `cuttings` from Herb. [src:psf-inheritance]
- id: programming-in-python/define-your-own-objects/build-a-class-on-another/ask-about-the-relation
  title: Ask about the relation
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

        def add(self, n):
            self.packets += n

        def seeds(self, per_packet):
            return self.packets * per_packet

    class Herb(Seed):
        def cuttings(self):
            return self.packets * 2

    basil = Herb("basil", 4)
    kale = Seed("kale", 3)
    print(isinstance(basil, Seed))
    print(isinstance(kale, Herb))
    print(issubclass(Herb, Seed))
  stdin: ""
  output: |
    True
    False
    True
  text: Run the file. A Herb object is an instance of Seed, a plain Seed is not a Herb, and Herb is a subclass of Seed. [src:psf-inheritance] [src:psf-isinstance] [src:psf-issubclass]
- id: programming-in-python/define-your-own-objects/build-a-class-on-another/not-in-the-base
  title: Not in the base class
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

        def add(self, n):
            self.packets += n

        def seeds(self, per_packet):
            return self.packets * per_packet

    class Herb(Seed):
        def cuttings(self):
            return self.packets * 2

    kale = Seed("kale", 3)
    print(kale.cuttings())
  stdin: ""
  output: ""
  exception: AttributeError
  text: Run the file. `cuttings` is defined in Herb only, so a Seed object does not have it [src:psf-inheritance], and reading it stops the program with an AttributeError. [src:psf-attribute-error]
```

## Trace

```quarry-trace
caption: Trace the a herb packet program [src:psf-inheritance]
columns:
- Line
- Found in
- Output
rows:
- cells:
  - '`basil = Herb("basil", 4)`'
  - '__init__: Seed'
  - —
  text: Herb defines no __init__, so Seed's runs. [src:psf-inheritance]
- cells:
  - '`basil.add(1)`'
  - 'add: Seed'
  - —
  text: add is found in the base class; packets becomes 5. [src:psf-inheritance]
- cells:
  - '`print(basil.name, basil.packets)`'
  - 'name, packets: the object'
  - basil 5
  text: Both values are attributes of the object. [src:psf-instance-objects]
- cells:
  - '`print(basil.cuttings())`'
  - 'cuttings: Herb'
  - "10"
  text: cuttings returns 5 times 2. [src:psf-inheritance]
```

## The trap

Inheritance goes one way: a derived class has its base's methods, but the base class does not gain the derived class's. [src:psf-inheritance]

`isinstance(basil, Seed)` is True even though basil was made by Herb; ask `isinstance(basil, Herb)` to know it is a Herb. [src:psf-isinstance]

## Quick checks

```quarry-quick
- id: programming-in-python/define-your-own-objects/build-a-class-on-another/where-add-comes-from
  q: '`class Herb(Seed):` defines only `cuttings`, and Seed defines `__init__` and `add`. Which class''s `add` runs for `Herb("dill", 2).add(1)`?'
  a: Seed's.
  why: Herb has no add, so the search goes on to its base class, Seed.
  cite: psf-inheritance
- id: programming-in-python/define-your-own-objects/build-a-class-on-another/is-a-seed-a-herb
  q: '`class Herb(Seed):` and `kale = Seed("kale", 3)`. What does `isinstance(kale, Herb)` give?'
  a: False.
  why: kale was made by Seed, and Seed is not derived from Herb.
  cite: psf-isinstance
```
