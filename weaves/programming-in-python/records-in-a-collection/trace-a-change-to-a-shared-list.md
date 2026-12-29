---
id: c05e5b44-5ece-5d3b-9e97-df4365e2fdff
slug: trace-a-change-to-a-shared-list
title: Trace a change to a shared list
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/records-in-a-collection/trace-a-change-to-a-shared-list
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-names-and-objects
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 9.1 A Word About Names and Objects
    url: https://docs.python.org/3.13/tutorial/classes.html#a-word-about-names-and-objects
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-shared-list-faq
    publisher: Python Software Foundation
    title: 'Python 3.13 Programming FAQ: Why did changing list ''y'' also change list ''x''?'
    url: https://docs.python.org/3.13/faq/programming.html#why-did-changing-list-y-also-change-list-x
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-copy
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, copy: Shallow and deep copy operations'
    url: https://docs.python.org/3.13/library/copy.html
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-naming-and-binding
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 4.2 Naming and binding
    url: https://docs.python.org/3.13/reference/executionmodel.html#naming-and-binding
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
---

# Trace a change to a shared list

## In plain words

Two people holding the same shopping list see each other's additions; two copies of the list do not.

`plan = beds` does not copy the list: it makes `plan` a second name for the same list. [src:psf-shared-list-faq] A change made through either name, such as `plan.append("pea")`, shows through both, because there is only one list. [src:psf-shared-list-faq] `plan = beds.copy()` makes a separate list with the same items, and changes to it leave `beds` alone. [src:psf-more-on-lists] [src:psf-copy]

Remember one sentence: assignment shares a list, copy() makes a new one. To look it up, see section 9.1 of the Python 3.13 tutorial, A Word About Names and Objects, and section 5.1, More on Lists, for copy(). [src:psf-names-and-objects] [src:psf-more-on-lists]

## Picture

```quarry-visual
caption: What beds shows when plan shares its list, and, in a fresh run, when plan is a copy
alt: A table of three steps. After plan = beds, beds is kale and plan is the same list. After plan.append of pea, beds shows kale and pea, because plan is the same list. In a fresh run that starts again from beds = kale and makes plan with copy, beds stays kale and plan has its own list. The second row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - After
    - beds
    - plan
    rows:
    - - plan = beds
      - '[''kale'']'
      - same list
    - - plan.append
      - '[''kale'', ''pea'']'
      - same list
    - - fresh copy
      - '[''kale'']'
      - own list
    focus:
    - 2
  alt: A table of three steps. After plan = beds, beds is kale and plan is the same list. After plan.append of pea, beds shows kale and pea, because plan is the same list. In a fresh run that starts again from beds = kale and makes plan with copy, beds stays kale and plan has its own list. The second row is marked.
```

![A table of three steps. After plan = beds, beds is kale and plan is the same list. After plan.append of pea, beds shows kale and pea, because plan is the same list. In a fresh run that starts again from beds = kale and makes plan with copy, beds stays kale and plan has its own list. The second row is marked.](./assets/diagrams/trace-a-change-to-a-shared-list-picture-1.svg)

## Why it works

Several names can be bound to the same object; this is called aliasing. [src:psf-names-and-objects] A list can be changed, so a change made through one name is seen through every name bound to it. [src:psf-shared-list-faq] A tuple or a string cannot be changed in place, so no change can show through a second name. [src:psf-shared-list-faq]

Assigning a new value to a name, `plan = ["leek"]`, binds that name to a different list and leaves the first list as it was. [src:psf-naming-and-binding] [src:psf-shared-list-faq] Only a change made to the list itself, such as append, shows through the other name. [src:psf-shared-list-faq]

## The rule

`b = a` binds b to the same list as a, so changes to the list made through either name show through both; [src:psf-shared-list-faq] `b = a.copy()` makes a separate list. [src:psf-more-on-lists] [src:psf-copy] Assigning a new value to b binds b elsewhere and does not change a. [src:psf-naming-and-binding] [src:psf-shared-list-faq]

## How to do it

1. For each assignment from one name to another, draw both names pointing at one list. [src:psf-shared-list-faq]
2. For each change such as append, change the list once and read it through every name that points to it. [src:psf-shared-list-faq]
3. For each `= new value`, move only that name's arrow. [src:psf-shared-list-faq]
4. When a separate list is wanted, use `.copy()`. [src:psf-more-on-lists]

## Worked example

```quarry-example
- id: programming-in-python/records-in-a-collection/trace-a-change-to-a-shared-list/one-list-two-names
  title: One list, two names
  code: |
    beds = ["kale"]
    plan = beds
    plan.append("pea")
    print(beds)
    print(plan)
  stdin: ""
  output: |
    ['kale', 'pea']
    ['kale', 'pea']
  text: Predict both lines, then run the file. `plan` and `beds` name the same list, so the append shows through both. [src:psf-shared-list-faq]
- id: programming-in-python/records-in-a-collection/trace-a-change-to-a-shared-list/a-copy-of-its-own
  title: A copy of its own
  code: |
    beds = ["kale"]
    plan = beds.copy()
    plan.append("pea")
    print(beds)
    print(plan)
  stdin: ""
  output: |
    ['kale']
    ['kale', 'pea']
  text: Run the file. `copy` makes a separate list, so the append changes `plan` only. [src:psf-more-on-lists] [src:psf-copy]
- id: programming-in-python/records-in-a-collection/trace-a-change-to-a-shared-list/a-new-value
  title: A new value moves one name
  code: |
    beds = ["kale"]
    plan = beds
    plan = ["leek"]
    print(beds)
    print(plan)
  stdin: ""
  output: |
    ['kale']
    ['leek']
  text: Predict both lines, then run the file. The third line binds `plan` to a new list; `beds` still names the first one. [src:psf-shared-list-faq]
```

## Trace

```quarry-trace
caption: Trace the one list, two names program
columns:
- Line
- The list
- Names on it
rows:
- cells:
  - '`beds = ["kale"]`'
  - '[''kale'']'
  - beds
  text: One list is made and bound to the name beds.
- cells:
  - '`plan = beds`'
  - '[''kale'']'
  - beds, plan
  text: plan becomes a second name for the same list. [src:psf-shared-list-faq]
- cells:
  - '`plan.append("pea")`'
  - '[''kale'', ''pea'']'
  - beds, plan
  text: append adds an item to the one list. [src:psf-more-on-lists]
- cells:
  - '`print(beds)`'
  - '[''kale'', ''pea'']'
  - beds, plan
  text: beds shows the change made through plan. [src:psf-shared-list-faq]
- cells:
  - '`print(plan)`'
  - '[''kale'', ''pea'']'
  - beds, plan
  text: plan shows the same list. [src:psf-names-and-objects]
```

## The trap

Assigning a list to a second name and then changing it changes the original too: the two names share one list. [src:psf-shared-list-faq]

`copy` makes a separate outer list, but the items are the same objects; a list inside a list is still shared. [src:psf-more-on-lists] [src:psf-copy]

## Quick checks

```quarry-quick
- id: programming-in-python/records-in-a-collection/trace-a-change-to-a-shared-list/shared-append
  q: '`a = [1]`, `b = a`, then `b.append(2)`. What does `print(a)` display?'
  a: '[1, 2].'
  why: a and b name the same list, so the append made through b shows through a.
  cite: psf-names-and-objects
- id: programming-in-python/records-in-a-collection/trace-a-change-to-a-shared-list/copied-append
  q: '`a = [1]`, `b = a.copy()`, then `b.append(2)`. What does `print(a)` display?'
  a: '[1].'
  why: copy made a separate list, so the append changed b's list only.
  cite: psf-more-on-lists
```
