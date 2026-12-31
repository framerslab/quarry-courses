---
id: "9bc8bd78-7e41-5c2f-8cc4-6087ba953a87"
slug: give-a-class-a-method
title: Give a class a method
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/define-your-own-objects/give-a-class-a-method
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-instance-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.3 Instance Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#instance-objects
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
  - id: psf-class-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.3.2 Class Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#class-objects
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-augmented-assignment
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.2.1 Augmented assignment statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#augmented-assignment-statements
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-calls
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.3.4 Calls
    url: https://docs.python.org/3.13/reference/expressions.html#calls
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-class-instances
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 3.2.11 Class instances
    url: https://docs.python.org/3.13/reference/datamodel.html#id4
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-names-and-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.1 A Word About Names and Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#a-word-about-names-and-objects
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Give a class a method

## In plain words

A packet's instructions belong to the packet: "add more" means add to this packet.

A function stored in a class becomes a **method** when it is reached through an object: `Seed.add` is the function, and `kale.add` is the method that ties it to the object `kale`. [src:psf-instance-objects] [src:psf-method-objects] Calling the method passes the object itself as the first argument, so `kale.add(2)` does the same as `Seed.add(kale, 2)`. [src:psf-method-objects] By convention that first parameter is named `self`, and the method reads and changes the object through it, as in `self.packets += n`. [src:psf-random-remarks]

Remember one sentence: the object before the dot becomes `self`. To look it up, see section 9.3.4 of the Python 3.13 tutorial, Method Objects. [src:psf-method-objects]

## Picture

```quarry-visual
caption: How a method call fills its parameters
alt: A table of two method calls on a Seed object named k. In k.add of 2, self is k and n is 2. In k.seeds of 10, self is k and per_packet is 10. The first row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - self
    - Other names
    rows:
    - - k.add(2)
      - k
      - n = 2
    - - k.seeds(10)
      - k
      - per_packet=10
    focus:
    - 1
  alt: A table of two method calls on a Seed object named k. In k.add of 2, self is k and n is 2. In k.seeds of 10, self is k and per_packet is 10. The first row is marked.
```

![A table of two method calls on a Seed object named k. In k.add of 2, self is k and n is 2. In k.seeds of 10, self is k and per_packet is 10. The first row is marked.](./assets/diagrams/give-a-class-a-method-picture-1.svg)

## Why it works

When a method is called through an object, Python builds the argument list from the object followed by the arguments written, and calls the class's function with it. [src:psf-method-objects] That is why `add` has two parameters but `kale.add(2)` writes one argument. [src:psf-method-objects]

A method that changes `self.packets` changes that object only, and a method can return a value as any function does: `seeds` returns the packets times the seeds in each. [src:psf-class-instances] [src:psf-calls]

## The rule

`obj.method(a, b)` calls `Class.method(obj, a, b)`: the first parameter, `self`, receives the object. [src:psf-method-objects] [src:psf-random-remarks]

## How to do it

1. Indent a `def` under the class with `self` as its first parameter, then the method's own parameters. [src:psf-random-remarks]
2. Inside the method, reach the object's values through `self`, as in `self.packets`. [src:psf-random-remarks]
3. Call the method through an object and write only the arguments after `self`, as in `kale.add(2)`. [src:psf-method-objects]

## Worked example

```quarry-example
- id: programming-in-python/define-your-own-objects/give-a-class-a-method/add-and-count
  title: Add packets and count seeds
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

        def add(self, n):
            self.packets += n

        def seeds(self, per_packet):
            return self.packets * per_packet

    kale = Seed("kale", 3)
    kale.add(2)
    print(kale.packets)
    print(kale.seeds(10))
  stdin: ""
  output: "5\n50\n"
  text: Predict both lines, then run the file. `add` changes the object's count to 5, and `seeds` returns 5 times 10.
- id: programming-in-python/define-your-own-objects/give-a-class-a-method/the-same-call
  title: The same call through the class
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

        def add(self, n):
            self.packets += n

        def seeds(self, per_packet):
            return self.packets * per_packet

    kale = Seed("kale", 3)
    Seed.add(kale, 2)
    print(kale.packets)
  stdin: ""
  output: "5\n"
  text: Run the file. `Seed.add(kale, 2)` passes the object by hand; `kale.add(2)` passes it automatically, so both calls do the same. [src:psf-method-objects]
- id: programming-in-python/define-your-own-objects/give-a-class-a-method/a-missing-argument
  title: A missing argument
  code: |
    class Seed:
        def __init__(self, name, packets):
            self.name = name
            self.packets = packets

        def add(self, n):
            self.packets += n

        def seeds(self, per_packet):
            return self.packets * per_packet

    kale = Seed("kale", 3)
    kale.add()
  stdin: ""
  output: ""
  exception: TypeError
  text: Run the file. Python fills `self` with the object, but nothing fills `n`, so the call stops with a TypeError. [src:psf-method-objects] [src:psf-calls]
```

## Trace

```quarry-trace
caption: Trace the add packets and count seeds program
columns:
- Line
- Names
- Output
rows:
- cells:
  - '`kale = Seed("kale", 3)`'
  - kale.packets = 3
  - —
  text: __init__ stores the starting count. [src:psf-class-objects]
- cells:
  - '`kale.add(2)`'
  - self = kale, n = 2; kale.packets = 5
  - —
  text: The object becomes self, and the method adds 2 to its count. [src:psf-method-objects] [src:psf-augmented-assignment]
- cells:
  - '`print(kale.packets)`'
  - —
  - "5"
  text: The change made through self shows on kale. [src:psf-names-and-objects]
- cells:
  - '`print(kale.seeds(10))`'
  - self = kale, per_packet = 10
  - "50"
  text: seeds returns 5 times 10.
```

## The trap

A method defined without `self`, such as `def add(n):`, still receives the object first, so `kale.add(2)` passes two arguments to one parameter and raises a TypeError. [src:psf-method-objects] [src:psf-calls]

Inside a method, `packets` alone is not the object's count; write `self.packets`. Python has no shorthand for an object's attributes inside its methods. [src:psf-random-remarks]

## Quick checks

```quarry-quick
- id: programming-in-python/define-your-own-objects/give-a-class-a-method/what-self-is
  q: In the call `pea.add(4)` on a `Seed` object `pea`, what does the parameter `self` receive?
  a: The object pea.
  why: The object before the dot is passed as the method's first argument.
  cite: psf-method-objects
- id: programming-in-python/define-your-own-objects/give-a-class-a-method/after-add
  q: A `Seed` object `leek` has `packets` 5 and no other code changes it. After `leek.add(3)`, what is `leek.packets`?
  a: "8."
  why: add runs self.packets += n with self as leek and n as 3, so 5 becomes 8.
  cite: psf-method-objects
```
