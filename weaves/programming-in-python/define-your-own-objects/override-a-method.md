---
id: "57cb3716-60c4-59f6-baf4-b194e5ab4a2f"
slug: override-a-method
title: Override a method
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/define-your-own-objects/override-a-method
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
  - id: psf-method-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.4 Method Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#method-objects
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-random-remarks
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.4 Random Remarks
    url: https://docs.python.org/3.13/tutorial/classes.html#random-remarks
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-calls
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.3.4 Calls
    url: https://docs.python.org/3.13/reference/expressions.html#calls
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: print'
    url: https://docs.python.org/3.13/library/functions.html#print
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
---

# Override a method

## In plain words

A herb packet keeps the seed packet's layout but prints its own description.

A derived class can **override** a method by defining one of the same name: for a Herb object, Herb's `describe` is found first and runs instead of Seed's. [src:psf-inheritance] The override can still use the base method by calling it through the base class, as in `Seed.describe(self)`. [src:psf-inheritance]

Remember one sentence: after the object's own attributes, its class is searched before the base class, so the derived class's version wins. [src:psf-random-remarks] [src:psf-inheritance] To look it up, see section 9.5 of the Python 3.13 tutorial, Inheritance. [src:psf-inheritance]

## Picture

```quarry-visual
caption: Which describe runs for a Seed object k and a Herb object b [src:psf-inheritance]
alt: A table of two calls. k.describe on a Seed object runs Seed's describe. b.describe on a Herb object runs Herb's describe, which overrides Seed's. The second row is marked. [src:psf-inheritance]
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Runs
    rows:
    - - k.describe()
      - Seed.describe
    - - b.describe()
      - Herb.describe
    focus:
    - 2
  alt: A table of two calls. k.describe on a Seed object runs Seed's describe. b.describe on a Herb object runs Herb's describe, which overrides Seed's. The second row is marked. [src:psf-inheritance]
```

![A table of two calls. k.describe on a Seed object runs Seed's describe. b.describe on a Herb object runs Herb's describe, which overrides Seed's. The second row is marked.](./assets/diagrams/override-a-method-picture-1.svg)

## Why it works

When the object has no attribute of that name, a method call searches the object's class and goes to the base class only when the name is not found there, so the derived class's definition is the one used. [src:psf-random-remarks] [src:psf-inheritance]

This holds inside the base class too: when Seed's `tag` calls `self.describe()` on a Herb object, the object has no `describe` of its own, so the search goes on to Herb and runs Herb's `describe`. [src:psf-inheritance] Calling `Seed.describe(self)` names the base class directly, so it runs Seed's version and lets the override extend it. [src:psf-inheritance] [src:psf-method-objects]

## The rule

A method defined in the derived class overrides the base class's method of the same name; `Base.method(self, args)` calls the base version with the object and any other arguments it takes. [src:psf-inheritance]

## How to do it

1. In the derived class, write a `def` with the same name as the base method. [src:psf-inheritance]
2. To build on the base version, call it as `Seed.describe(self)` and use what it returns. [src:psf-inheritance]
3. To predict a call, look on the object, then in its class, then in the base class. [src:psf-random-remarks] [src:psf-inheritance]

## Worked example

```quarry-example
- id: programming-in-python/define-your-own-objects/override-a-method/two-descriptions
  title: Two descriptions
  code: |
    class Seed:
        def __init__(self, name):
            self.name = name

        def describe(self):
            return self.name + " seed"

        def tag(self):
            return "[" + self.describe() + "]"

    class Herb(Seed):
        def describe(self):
            return self.name + " herb"

    kale = Seed("kale")
    basil = Herb("basil")
    print(kale.describe())
    print(basil.describe())
  stdin: ""
  output: |
    kale seed
    basil herb
  text: Predict both lines, then run the file. The Seed object runs Seed's `describe`, and the Herb object runs Herb's. [src:psf-inheritance] Each `describe` joins the name and a word with `+`. [src:psf-text]
- id: programming-in-python/define-your-own-objects/override-a-method/extend-the-base
  title: Extend the base version
  code: |
    class Seed:
        def __init__(self, name):
            self.name = name

        def describe(self):
            return self.name + " seed"

    class Herb(Seed):
        def describe(self):
            return Seed.describe(self) + ", a herb"

    basil = Herb("basil")
    print(basil.describe())
  stdin: ""
  output: |
    basil seed, a herb
  text: Run the file. Herb's `describe` calls Seed's through the class [src:psf-inheritance] and joins `", a herb"` to what it returns with `+`. [src:psf-text]
- id: programming-in-python/define-your-own-objects/override-a-method/the-base-calls-the-override
  title: The base class calls the override
  code: |
    class Seed:
        def __init__(self, name):
            self.name = name

        def describe(self):
            return self.name + " seed"

        def tag(self):
            return "[" + self.describe() + "]"

    class Herb(Seed):
        def describe(self):
            return self.name + " herb"

    kale = Seed("kale")
    basil = Herb("basil")
    print(kale.tag())
    print(basil.tag())
  stdin: ""
  output: |
    [kale seed]
    [basil herb]
  text: Predict both lines, then run the file. `tag` is Seed's, but its `self.describe()` runs Herb's for the Herb object. [src:psf-inheritance]
```

## Trace

```quarry-trace
caption: Trace the base class calls the override program [src:psf-inheritance]
columns:
- Line
- Runs
- Output
rows:
- cells:
  - '`print(kale.tag())`'
  - Seed.tag, then Seed.describe
  - '[kale seed]'
  text: kale is a Seed, so both names are found in Seed. [src:psf-inheritance]
- cells:
  - '`basil.tag()`'
  - Seed.tag
  - —
  text: Herb has no tag, so Seed's is found. [src:psf-inheritance]
- cells:
  - '`self.describe()`'
  - Herb.describe
  - —
  text: self is basil, so the search reaches Herb first and its describe returns 'basil herb'. [src:psf-inheritance] [src:psf-method-objects]
- cells:
  - '`print(basil.tag())`'
  - Seed.tag, then print
  - '[basil herb]'
  text: Seed.tag resumes and adds the brackets, and print writes the line. [src:psf-text] [src:psf-print]
```

## The trap

Overriding replaces the base method for that class: Herb's `describe` does not run Seed's unless it calls the base version, as in `Seed.describe(self)`. [src:psf-inheritance]

Calling `Seed.describe()` without `self` passes no object, so it raises a TypeError; the base version needs the object as its first argument. [src:psf-method-objects] [src:psf-calls]

## Quick checks

```quarry-quick
- id: programming-in-python/define-your-own-objects/override-a-method/which-version-runs
  q: Seed's `describe` returns `self.name + " seed"`, and `class Herb(Seed):` overrides it to return `self.name + " herb"`. What does `Herb("dill").describe()` return?
  a: '''dill herb''.'
  why: Herb's own describe is found before Seed's.
  cite: psf-inheritance
- id: programming-in-python/define-your-own-objects/override-a-method/base-method-on-a-herb
  q: Seed's `tag` returns `"[" + self.describe() + "]"`, Herb overrides only `describe` to return `self.name + " herb"`, and Herb defines no `tag`. What does `Herb("dill").tag()` return?
  a: '''[dill herb]''.'
  why: tag is found in Seed; for self.describe(), the object has no describe of its own, so the search goes on to Herb.
  cite: psf-inheritance
```
