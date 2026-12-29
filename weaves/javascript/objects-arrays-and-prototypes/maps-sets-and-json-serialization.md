---
id: "66d8f172-2609-5cc1-a662-ca61f2847876"
slug: maps-sets-and-json-serialization
title: Maps, Sets, and JSON
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes/maps-sets-and-json-serialization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-keyed
    publisher: Mozilla
    title: 'MDN Web Docs: Keyed collections'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Keyed_collections
    accessed: "2026-12-09"
  - id: mdn-json
    publisher: Mozilla
    title: 'MDN Web Docs: JSON'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON
    accessed: "2026-12-09"
---

# Maps, Sets, and JSON

## In plain words

`Map` stores key-value pairs with keys of any type in insertion order, and `Set` stores unique values with fast membership checks. JSON (`JavaScript Object Notation`) serializes plain objects, arrays, strings, numbers, booleans, and `null` to text with `JSON.stringify` and restores them with `JSON.parse` for storage or network transfer. [src:mdn-keyed] [src:mdn-json]

Unlike plain objects, a `Map` has no inherited prototype keys (such as `toString` or `constructor`), exposes its count directly through `.size`, and allows objects or numbers as keys without turning them into strings. A `Set` automatically deduplicates values using SameValueZero equality (`NaN` matches `NaN`). [src:mdn-keyed]

Because JSON supports only six data kinds, `JSON.stringify` omits `undefined` object properties, functions, and symbols, turns `Date` values into ISO strings, and serializes a `Map` or `Set` as `{}` unless you convert them first with `[...set]` or `Object.fromEntries(map)`. [src:mdn-json]

## Picture

```quarry-visual
caption: Array.includes scans up to n items linearly (10, 50, or 100 steps at those sizes), whereas Set.has typically has average O(1) sublinear lookup performance rather than guaranteed worst-case constant time. [src:mdn-keyed]
alt: 'Grouped bar chart contrasting typical lookup work as collection size increases: Array.includes grows linearly with collection size while Set.has stays flat at average constant work.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Typical lookup work: Array vs Set'
      data:
        values:
        - size: "10"
          steps: 10
          kind: Array (worst-case scan)
        - size: "10"
          steps: 1
          kind: Set (typical avg O(1))
        - size: "50"
          steps: 50
          kind: Array (worst-case scan)
        - size: "50"
          steps: 1
          kind: Set (typical avg O(1))
        - size: "100"
          steps: 100
          kind: Array (worst-case scan)
        - size: "100"
          steps: 1
          kind: Set (typical avg O(1))
      mark: bar
      encoding:
        x:
          field: size
          type: nominal
          sort: null
          title: Collection size
        xOffset:
          field: kind
          type: nominal
        "y":
          field: steps
          type: quantitative
          title: Relative lookup steps
        color:
          field: kind
          type: nominal
  alt: Grouped bar chart comparing linear worst-case lookup growth for Array against flat typical lookup work for Set across increasing collection sizes.
```

![Grouped bar chart comparing linear worst-case lookup growth for Array against flat typical lookup work for Set across increasing collection sizes.](./assets/diagrams/maps-sets-and-json-serialization-picture-1.svg)

## Why it works

`Set` checks membership using sublinear hash lookup rather than scanning every element in sequence, `Map` stores dynamic keys separately from `Object.prototype` properties, and converting `Set` and `Map` values to arrays or plain objects provides enumerable data for `JSON.stringify`. [src:mdn-keyed] [src:mdn-json]

## The rule

Use `Set` for unique collections and `.has()` membership checks, `Map` for dynamic key-value tables, and convert both to arrays or plain objects before calling `JSON.stringify`. [src:mdn-keyed] [src:mdn-json]

## How to do it

1. Deduplicate an array in one expression with `[...new Set(items)]`.
2. Update a frequency table with `counts.set(key, (counts.get(key) ?? 0) + 1)`.
3. Before `JSON.stringify`, turn a `Set` into `[...set]` and a string-keyed `Map` into `Object.fromEntries(map)` (or `[...map]` for non-string keys).
4. Wrap `JSON.parse` on external text in `try`/`catch` because invalid JSON syntax throws a `SyntaxError`. [src:mdn-json]

## Worked example

```quarry-example
- id: javascript/objects-arrays-and-prototypes/maps-sets-and-json-serialization/set-map-json-roundtrip
  title: Deduplicate with Set, count with Map, and serialize to JSON
  code: |
    const unique = new Set(["js", "css", "js", "html"]);
    const counts = new Map();
    for (const item of ["a", "b", "a"]) {
      counts.set(item, (counts.get(item) ?? 0) + 1);
    }
    const payload = JSON.stringify({
      tags: [...unique],
      counts: Object.fromEntries(counts)
    });
    const restored = JSON.parse(payload);
    console.log(unique.size, restored.tags.join(","), restored.counts.a);
  stdin: ""
  output: "3 js,css,html 2\n"
  text: '`new Set(...)` keeps three unique tags in insertion order, `counts` tallies `"a"` twice and `"b"` once, and spreading the `Set` plus `Object.fromEntries(counts)` produces a JSON string that `JSON.parse` parses into an array and plain object. [src:mdn-keyed] [src:mdn-json]'
```

## Trace

```quarry-trace
caption: Trace Map frequency updates and JSON serialization
columns:
- Step
- counts state
- Notes
rows:
- cells:
  - new Set(["js","css","js","html"])
  - empty
  - 'Set keeps 3 unique strings: js, css, html.'
  text: Duplicate "js" is ignored automatically. [src:mdn-keyed]
- cells:
  - item = "a"
  - a => 1
  - counts.get("a") is undefined, so counts.get("a") ?? 0 evaluates to 0 and adding 1 stores 1.
  text: Creates the first entry for key "a". [src:mdn-keyed]
- cells:
  - item = "b"
  - a => 1, b => 1
  - Adds entry for key "b".
  text: Insertion order preserves a before b. [src:mdn-keyed]
- cells:
  - item = "a"
  - a => 2, b => 1
  - Increments existing count for "a" to 2.
  text: Overwrites the value at key "a". [src:mdn-keyed]
- cells:
  - JSON.stringify / JSON.parse
  - a => 2, b => 1
  - Round-trips tags array and counts plain object.
  text: Produces restored.counts.a === 2. [src:mdn-json]
```

## The trap

Passing a `Map` or `Set` straight to `JSON.stringify(new Set([1, 2]))` silently returns `"{}"` because `JSON.stringify` only reads enumerable own object properties. Unlike JavaScript object literals, JSON syntax requires double quotes around every key and string and forbids trailing commas. [src:mdn-json]

## Quick checks

```quarry-quick
- id: javascript/objects-arrays-and-prototypes/maps-sets-and-json-serialization/qc-stringify-set
  q: What does `JSON.stringify(new Set([1, 2]))` return?
  a: '"{}"'
  why: Set stores entries internally rather than as enumerable own properties, so JSON.stringify emits "{}" unless you convert it to an array with [...set] first.
  cite: mdn-json
- id: javascript/objects-arrays-and-prototypes/maps-sets-and-json-serialization/qc-stringify-undefined
  q: 'What does `JSON.stringify({ a: 1, b: undefined, c: null })` return?'
  a: '{"a":1,"c":null}'
  why: JSON has no undefined value, so JSON.stringify omits object properties whose value is undefined while keeping null.
  cite: mdn-json
```
