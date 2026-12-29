---
id: "1a03f19d-6a33-5008-9431-999972a04ce1"
slug: array-transformations-map-filter-reduce
title: Transforming arrays with map and reduce
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes/array-transformations-map-filter-reduce
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-indexed
    publisher: Mozilla
    title: 'MDN Web Docs: Indexed collections'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Indexed_collections
    accessed: "2026-12-09"
  - id: mdn-array-reduce
    publisher: Mozilla
    title: 'MDN Web Docs: Array.prototype.reduce()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce
    accessed: "2026-12-09"
  - id: mdn-array-sort
    publisher: Mozilla
    title: 'MDN Web Docs: Array.prototype.sort()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
    accessed: "2026-12-09"
---

# Transforming arrays with map and reduce

## In plain words

Array transformation methods process ordered lists without mutating the original array. `map` transforms every element into a new array of equal length, `filter` keeps only elements matching a predicate, and `reduce` folds all elements into a single accumulated value such as a sum, count, or lookup table. [src:mdn-indexed] [src:mdn-array-reduce]

Each method takes a callback invoked in index order for every element. Use `find` when you only need the first matching element, `some` to test whether at least one element matches, and `every` to verify that all elements satisfy a condition. [src:mdn-indexed]

Keep mutating methods apart from non-mutating ones: `push`, `pop`, `splice`, `reverse`, and `sort` change the array in place, whereas `map`, `filter`, `slice`, `concat`, `toSorted`, and `toReversed` return a new array and leave the original untouched. [src:mdn-array-sort]

## Picture

```quarry-visual
caption: Chaining filter, map, and reduce transforms [10, 25, 40] through [25, 40] and [50, 80] to 130 without mutating the input. [src:mdn-indexed] [src:mdn-array-reduce]
alt: Pipeline flowchart showing an input array passing through filter to keep matching elements, through map to double each kept element, and through reduce to sum them into a single total.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[10, 25, 40] -->|filter >= 20| B[25, 40]
        B -->|map * 2| C[50, 80]
        C -->|reduce +| D((130))
    title: 'Array pipeline: filter, map, reduce'
  alt: Left-to-right pipeline diagram transforming an array through filter, map, and reduce into a single numeric total.
```

![Left-to-right pipeline diagram transforming an array through filter, map, and reduce into a single numeric total.](./assets/diagrams/array-transformations-map-filter-reduce-picture-1.svg)

## Why it works

Array methods (`filter`, `map`, `reduce`) express selection, element transformation, and folding as separate steps that each return a new value instead of mutating the input array in place. [src:mdn-indexed] [src:mdn-array-reduce]

## The rule

Pass an initial value to `reduce` (such as `0` or `{}`) to define the return value for empty arrays, and pass a numeric comparator `(a, b) => a - b` when sorting numbers. [src:mdn-array-reduce] [src:mdn-array-sort]

## How to do it

1. Filter first (`arr.filter(...)`) so later `map` steps run only on the elements you keep.
2. Use `map` only when producing a new array of transformed values; use `for...of` for side effects like logging.
3. Supply an explicit initial accumulator as the second argument of `reduce((acc, item) => ..., initial)`.
4. Sort numbers with `arr.toSorted((a, b) => a - b)` to get a numerically ordered copy without mutating `arr`.

## Worked example

```quarry-example
- id: javascript/objects-arrays-and-prototypes/array-transformations-map-filter-reduce/pipeline-total
  title: Filter, double, and sum prices without mutating the source array
  code: |
    const prices = [10, 25, 40];
    const kept = prices.filter((p) => p >= 20);
    const doubled = kept.map((p) => p * 2);
    const total = doubled.reduce((acc, p) => acc + p, 0);
    console.log(kept.join(","), doubled.join(","), total);
    console.log(prices.join(","));
  stdin: ""
  output: "25,40 50,80 130\n10,25,40\n"
  text: '`filter` and `map` each allocate a new array (`[25, 40]`, then `[50, 80]`), and `reduce` folds `[50, 80]` into the number `130`. The final line confirms `prices` holds `10,25,40` unchanged. [src:mdn-indexed] [src:mdn-array-reduce]'
```

## Trace

```quarry-trace
caption: Trace the reduce accumulator across doubled = [50, 80]. [src:mdn-array-reduce]
columns:
- Step
- acc (in)
- p
- acc (out)
rows:
- cells:
  - Initial
  - "0"
  - '-'
  - "0"
  text: The explicit second argument seeds acc at 0. [src:mdn-array-reduce]
- cells:
  - Element 0
  - "0"
  - "50"
  - "50"
  text: Callback computes 0 + 50 and returns 50 as the next accumulator. [src:mdn-array-reduce]
- cells:
  - Element 1
  - "50"
  - "80"
  - "130"
  text: Callback computes 50 + 80 and returns 130 as the final reduce result. [src:mdn-array-reduce]
```

## The trap

Calling `[10, 2, 1].sort()` without a comparator sorts lexicographically as strings (`[1, 10, 2]`) and mutates the original array in place. Similarly, calling `[].reduce((a, b) => a + b)` without an initial value throws a `TypeError`. [src:mdn-array-sort] [src:mdn-array-reduce]

## Quick checks

```quarry-quick
- id: javascript/objects-arrays-and-prototypes/array-transformations-map-filter-reduce/qc-default-sort
  q: What order does `[10, 2, 30].sort()` produce when called with no comparator?
  a: '[10, 2, 30]'
  why: 'Without a compare function, sort converts elements to strings and orders them by UTF-16 code units: "10" comes before "2", which comes before "30".'
  cite: mdn-array-sort
- id: javascript/objects-arrays-and-prototypes/array-transformations-map-filter-reduce/qc-reduce-empty
  q: What does `[].reduce((sum, n) => sum + n, 0)` return, versus omitting the `0`?
  a: With 0 it returns 0; without an initial value it throws a TypeError.
  why: When an array is empty, reduce returns the initial value if supplied and throws TypeError if none was given.
  cite: mdn-array-reduce
```
