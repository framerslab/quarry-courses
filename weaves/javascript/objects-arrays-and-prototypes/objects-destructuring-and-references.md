---
id: "780c10d0-9529-5cbb-9cab-623ba9766a66"
slug: objects-destructuring-and-references
title: Objects, destructuring, and references
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes/objects-destructuring-and-references
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-objects
    publisher: Mozilla
    title: 'MDN Web Docs: Working with objects'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects
    accessed: "2026-12-09"
  - id: mdn-destructuring
    publisher: Mozilla
    title: 'MDN Web Docs: Destructuring assignment'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring
    accessed: "2026-12-09"
  - id: mdn-spread
    publisher: Mozilla
    title: 'MDN Web Docs: Spread syntax (...)'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax
    accessed: "2026-12-09"
---

# Objects, destructuring, and references

## In plain words

JavaScript objects map string or symbol keys to values and are assigned by reference rather than copied. Assigning one object variable to another makes both names point to the same heap object, while destructuring unpacks properties into local bindings and spread syntax (`{ ...obj }`) creates a shallow top-level copy. [src:mdn-objects] [src:mdn-destructuring]

Declaring an object with `const` locks the binding to that reference, not the properties inside the object; `const user = { name: "Ada" }; user.name = "Grace";` is valid. Optional chaining (`user?.address?.city`) short-circuits to `undefined` instead of throwing a `TypeError` when an intermediate value is `null` or `undefined`. [src:mdn-objects]

Spread syntax (`{ ...item, stock: 2 }`) allocates a fresh outer object with copied top-level properties and updated overrides. If an object contains nested arrays or objects that must be mutated independently, make an explicit deep copy with `structuredClone(item)`. [src:mdn-spread]

## Picture

```quarry-visual
caption: Aliasing shares one heap object, whereas object spread creates a new top-level copy. [src:mdn-objects] [src:mdn-spread]
alt: Flowchart showing bindings item and alias pointing to the same heap object, while binding copy created with object spread points to a distinct heap object.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[item] --> O1[(Heap obj: stock 9)]
        B[alias] --> O1
        C["copy = { ...item, stock: 2 }"] --> O2[(New obj: stock 2)]
    title: Object reference vs spread copy
  alt: Flowchart showing item and alias referencing one shared heap object, while copy created by spread points to a separate heap object.
```

![Flowchart showing item and alias referencing one shared heap object, while copy created by spread points to a separate heap object.](./assets/diagrams/objects-destructuring-and-references-picture-1.svg)

## Why it works

When a helper function mutates an object argument through a shared reference, the caller observes the updated properties. Distinguishing aliasing (`=`), shallow copying (`{ ...obj }`), and deep copying (`structuredClone`) determines which objects share memory and which are independent copies. [src:mdn-objects] [src:mdn-spread]

## The rule

Assignment (`b = a`) aliases the same object; spread (`{ ...a }`) copies only top-level properties; use `structuredClone(a)` when nested objects or arrays must also be independent. [src:mdn-spread]

## How to do it

1. Read fixed property names with dot notation (`item.stock`) and computed keys with brackets (`item[key]`).
2. Unpack needed fields concisely with destructuring (`const { name, stock = 0 } = item`).
3. Produce updated copies without mutating inputs by spreading into a new literal (`const next = { ...item, stock: 2 }`).
4. Use `structuredClone(obj)` whenever nested arrays or sub-objects must not remain shared.

## Worked example

```quarry-example
- id: javascript/objects-arrays-and-prototypes/objects-destructuring-and-references/alias-vs-spread
  title: Observe shared references, spread copying, and destructuring
  code: |
    const item = { name: "mug", stock: 4, tags: ["sale"] };
    const alias = item;
    alias.stock = 9;
    const copy = { ...item, stock: 2 };
    const { name, stock } = copy;
    console.log(item.stock, name, stock);
    console.log(copy.tags === item.tags);
  stdin: ""
  output: "9 mug 2\ntrue\n"
  text: Mutating `alias.stock` changes `item.stock` to `9` because both variables hold the same reference. Spreading into `copy` gives `copy` its own `stock` (`2`), while `copy.tags === item.tags` is `true` because spread performs a shallow copy. [src:mdn-objects] [src:mdn-spread]
```

## Trace

```quarry-trace
caption: Trace item, alias, and copy across mutation and shallow copying
columns:
- Line
- item.stock
- copy.stock
- Shared tags?
rows:
- cells:
  - const alias = item;
  - "4"
  - unset
  - same object
  text: item and alias both point to the single object in memory.
- cells:
  - alias.stock = 9;
  - "9"
  - unset
  - same object
  text: Writing through alias updates the single shared object.
- cells:
  - 'const copy = { ...item, stock: 2 };'
  - "9"
  - "2"
  - "true"
  text: Allocates a new outer object with stock 2, while copying the tags array reference. [src:mdn-spread]
- cells:
  - const { name, stock } = copy;
  - "9"
  - "2"
  - "true"
  text: Unpacks name ("mug") and stock (2) into local bindings. [src:mdn-destructuring]
```

## The trap

Assuming `{ ...obj }` isolates nested properties leads to silent aliasing: pushing to `copy.tags` also mutates `item.tags`. Another trap is comparing two distinct objects with `===` (`{ a: 1 } === { a: 1 }` is `false` because `===` compares object references, not property contents). [src:mdn-spread]

## Quick checks

```quarry-quick
- id: javascript/objects-arrays-and-prototypes/objects-destructuring-and-references/qc-object-identity
  q: 'What does `console.log({ id: 1 } === { id: 1 })` print, and why?'
  a: false, because two object literals create two separate references in memory.
  why: Strict equality checks whether two object operands reference the exact same object instance, not whether their properties match.
  cite: mdn-objects
- id: javascript/objects-arrays-and-prototypes/objects-destructuring-and-references/qc-shallow-nested
  q: |-
    What does this snippet print?

    ~~~javascript
    const a = { nums: [1, 2] };
    const b = { ...a };
    b.nums.push(3);
    console.log(a.nums.length);
    ~~~
  a: "3"
  why: Object spread performs a shallow copy, so a.nums and b.nums reference the same underlying array.
  cite: mdn-spread
```
