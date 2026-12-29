---
id: "6a0bec3b-74a1-5905-bb58-1aeaf689cd6c"
slug: overview
title: Objects, arrays, and prototypes
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - objects-destructuring-and-references
  - array-transformations-map-filter-reduce
  - maps-sets-and-json-serialization
  - regular-expressions-and-text-matching
  - prototypes-this-and-classes
  - error-handling-and-debugging
---

# Objects, arrays, and prototypes

## The story

Work with object references, destructuring, and array pipelines, choose Map, Set, JSON, or RegExp for structured data, trace prototype delegation and this binding, and handle errors with try, catch, and finally.

## Vocabulary

```quarry-vocab
- id: javascript/objects-arrays-and-prototypes/vocab/reference
  term: Object reference
  plain: A pointer to an object in memory; assigning an object variable copies the reference rather than duplicating the object.
- id: javascript/objects-arrays-and-prototypes/vocab/shallow-copy
  term: Shallow copy
  plain: A new object or array whose top-level slots are copied while any nested objects or arrays remain shared by reference.
- id: javascript/objects-arrays-and-prototypes/vocab/prototype-chain
  term: Prototype chain
  plain: The linked sequence of fallback objects JavaScript searches when looking up a property that is not directly on an instance.
- id: javascript/objects-arrays-and-prototypes/vocab/this-binding
  term: this binding
  plain: The receiver object inside a function call, determined by the call site for regular functions or inherited lexically for arrow functions.
- id: javascript/objects-arrays-and-prototypes/vocab/json
  term: JSON
  plain: JavaScript Object Notation, a text format for exchanging plain objects, arrays, strings, numbers, booleans, and null.
```
