---
id: "8894078e-c945-5848-bffe-3081e396f814"
slug: make-an-object-from-a-class
title: Make an object from a class
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/define-your-own-objects/make-an-object-from-a-class
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-class-definition
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.1 Class Definition Syntax
    url: https://docs.python.org/3.13/tutorial/classes.html#class-definition-syntax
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
  - id: psf-random-remarks
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.4 Random Remarks
    url: https://docs.python.org/3.13/tutorial/classes.html#random-remarks
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-what-is-a-class
    publisher: Python Software Foundation
    title: 'Python 3.13 Programming FAQ: What is a class?'
    url: https://docs.python.org/3.13/faq/programming.html#what-is-a-class
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-names-of-objects
    publisher: Python Software Foundation
    title: 'Python 3.13 Programming FAQ: How can my code discover the name of an object?'
    url: https://docs.python.org/3.13/faq/programming.html#how-can-my-code-discover-the-name-of-an-object
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-glossary-attribute
    publisher: Python Software Foundation
    title: 'Python 3.13 Glossary: attribute'
    url: https://docs.python.org/3.13/glossary.html#term-attribute
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-class-and-instance-variables
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.5 Class and Instance Variables
    url: https://docs.python.org/3.13/tutorial/classes.html#class-and-instance-variables
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-basic-customization
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 3.3.1 Basic customization
    url: https://docs.python.org/3.13/reference/datamodel.html#basic-customization
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-class-instances
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 3.2.11 Class instances
    url: https://docs.python.org/3.13/reference/datamodel.html#id4
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-attribute-access
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 3.3.2 Customizing attribute access
    url: https://docs.python.org/3.13/reference/datamodel.html#customizing-attribute-access
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-first-steps
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: think-python-inheritance
    publisher: Allen B. Downey
    title: Think Python, 3rd Edition, 17.8 Parents and children
    url: https://allendowney.github.io/ThinkPython/chap17.html#parents-and-children
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Make an object from a class

## In plain words

A printed form for a seed packet has blanks for a name and a count; each packet you fill in is a separate copy.

A **class** is a definition of a new kind of object, written with the `class` statement. [src:psf-what-is-a-class] Calling the class, as in `Seed("kale", 3)`, makes a new **instance** of it. [src:psf-class-objects] When the class defines `__init__`, the call runs it with the new instance as its first argument, `self`, and passes on the arguments given, so `self.name = name` stores the name on the new object. [src:psf-class-objects] [src:psf-basic-customization] An **attribute** is a value stored on an object, read with a dot, as in `kale.name`. [src:psf-glossary-attribute]

Remember one sentence: the class is the form, and each call fills in a new copy. To look it up, see section 9.3.2 of the Python 3.13 tutorial, Class Objects. [src:psf-class-objects]

## Picture

```quarry-visual
caption: Reading the attributes of two Seed objects, kale and pea
alt: A table of three expressions. kale.name is the string kale. kale.packets is 3. pea.packets is 12, because pea is a separate object made from the same class. The third row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Expression
    - Value
    rows:
    - - kale.name
      - '''kale'''
    - - kale.packets
      - "3"
    - - pea.packets
      - "12"
    focus:
    - 3
  alt: A table of three expressions. kale.name is the string kale. kale.packets is 3. pea.packets is 12, because pea is a separate object made from the same class. The third row is marked.
```

![A table of three expressions. kale.name is the string kale. kale.packets is 3. pea.packets is 12, because pea is a separate object made from the same class. The third row is marked.](./assets/diagrams/make-an-object-from-a-class-picture-1.svg)

## Why it works

The `class` statement runs like a `def` statement: it makes the class object and binds it to the name `Seed`. [src:psf-class-definition] Each call of the class makes a new, separate object, and `__init__` gives it its starting values. [src:psf-class-objects]

A data attribute of one object is created the first time it is assigned on that object, and reading `kale.x` looks on the object and then in its class; `color` is assigned in neither, so reading `kale.color` raises an AttributeError. [src:psf-instance-objects] [src:psf-class-instances] [src:psf-attribute-access]

## The rule

`class Name:` defines a class; [src:psf-class-definition] `Name(args)` makes a new instance and, when the class defines or inherits `__init__`, runs `__init__(self, args)` on it; [src:psf-class-objects] [src:psf-basic-customization] [src:think-python-inheritance] `obj.attr` reads an attribute, looked for on the object and then in its class. [src:psf-class-instances]

## How to do it

1. Write `class Seed:` and, indented under it, `def __init__(self, name, packets):` with one line per value, such as `self.name = name`. [src:psf-class-objects]
2. Make an object by calling the class with the values `__init__` takes after `self`, as in `kale = Seed("kale", 3)`. [src:psf-class-objects]
3. Read a value with the object's name, a dot and the attribute, as in `kale.packets`. [src:psf-glossary-attribute]

## Worked example

```quarry-example
- id: programming-in-python/define-your-own-objects/make-an-object-from-a-class/make-a-seed
  title: Make a seed packet
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

    kale = Seed("kale", 3)
    print(kale.name)
    print(kale.packets)
  stdin: ""
  output: |
    kale
    3
  text: Predict both lines, then run the file. The call `Seed("kale", 3)` runs `__init__`, which stores the two values on the new object. [src:psf-class-objects]
- id: programming-in-python/define-your-own-objects/make-an-object-from-a-class/two-packets
  title: Two packets from one class
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

    kale = Seed("kale", 3)
    pea = Seed("pea", 12)
    print(kale.packets, pea.packets)
  stdin: ""
  output: "3 12\n"
  text: Run the file. Each call makes a separate object, so `kale` and `pea` keep their own counts; `print` writes its two values with a space between them. [src:psf-class-objects] [src:psf-class-and-instance-variables] [src:psf-first-steps]
- id: programming-in-python/define-your-own-objects/make-an-object-from-a-class/a-missing-attribute
  title: An attribute never assigned
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

    kale = Seed("kale", 3)
    print(kale.color)
  stdin: ""
  output: ""
  exception: AttributeError
  text: Run the file. No line assigns `color` to the object, so reading `kale.color` stops the program with an AttributeError. [src:psf-attribute-access] [src:psf-handling-exceptions]
```

## Trace

```quarry-trace
caption: Trace the make a seed packet program
columns:
- Line
- Names
- Output
rows:
- cells:
  - '`class Seed:`'
  - Seed = the class
  - —
  text: The class statement makes the class and binds it to Seed. [src:psf-class-definition]
- cells:
  - '`kale = Seed("kale", 3)`'
  - kale.name = 'kale', kale.packets = 3
  - —
  text: The call makes an object and runs __init__ with self as that object. [src:psf-class-objects]
- cells:
  - '`print(kale.name)`'
  - —
  - kale
  text: print writes the string itself. [src:psf-first-steps]
- cells:
  - '`print(kale.packets)`'
  - —
  - "3"
  text: The count prints as 3.
```

## The trap

`kale = Seed` without parentheses makes no object: it binds `kale` to the class itself. The parentheses call the class. [src:psf-class-objects] [src:psf-names-of-objects]

Inside `__init__`, `name = name` without `self.` sets nothing on the object; only `self.name = name` makes the attribute. [src:psf-class-objects] [src:psf-random-remarks]

## Quick checks

```quarry-quick
- id: programming-in-python/define-your-own-objects/make-an-object-from-a-class/read-an-attribute
  q: '`Seed` is the class in this lesson. After `leek = Seed("leek", 5)`, what is `leek.packets`?'
  a: "5."
  why: The call runs __init__, which stores 5 as the object's packets attribute.
  cite: psf-class-objects
- id: programming-in-python/define-your-own-objects/make-an-object-from-a-class/two-objects
  q: '`Seed` is the class in this lesson. After `a = Seed("kale", 3)` and `b = Seed("pea", 12)`, what is `a.packets`?'
  a: "3."
  why: Each call makes a separate object, and a was made with the count 3.
  cite: psf-class-objects
```
