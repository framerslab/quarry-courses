---
id: "03795274-05d5-57d6-b1d8-149cd629a9c0"
slug: regular-expressions-and-text-matching
title: Regular expressions and text matching
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes/regular-expressions-and-text-matching
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-regex
    publisher: Mozilla
    title: 'MDN Web Docs: Regular expressions'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions
    accessed: "2026-12-09"
  - id: ecma-regex
    publisher: Ecma International TC39
    title: 'ECMAScript Language Specification: RegExp Objects'
    url: https://tc39.es/ecma262/#sec-regexp-regular-expression-objects
    accessed: "2026-12-09"
---

# Regular expressions and text matching

## In plain words

A regular expression (`RegExp`) is a pattern that matches, extracts, or replaces structured substrings in text. Using character classes (`\d`, `\w`), quantifiers (`+`, `*`, `{m,n}`), anchors (`^`, `$`), capture groups, and flags (`g`, `i`), JavaScript methods such as `test`, `match`, `matchAll`, and `replace` inspect, extract, and rewrite matching text. [src:mdn-regex] [src:ecma-regex]

Write fixed patterns as literals (`/pattern/flags`), and use `new RegExp(src, flags)` only when building a pattern dynamically from a string. Anchors (`^` for start, `$` for end) ensure an entire input matches a format rather than merely containing a matching substring somewhere inside. [src:mdn-regex]

Parentheses `(...)` capture sub-matches into indexed slots (`match[1]`, `match[2]`) or named groups (`(?<dept>[a-z]+)`). Adding the `g` flag finds every match in `matchAll` and `replace`, while `i` makes letter matching case-insensitive. [src:mdn-regex]

## Picture

```quarry-visual
caption: The anchored pattern /^[a-z]+-\d+$/i requires one or more ASCII letters (case-insensitive), a hyphen, and one or more digits from start to end. [src:mdn-regex]
alt: 'State diagram for /^[a-z]+-\d+$/i: from Start on the start anchor ^, one or more case-insensitive ASCII letters enter and loop in Letters, a hyphen transitions to Dash, one or more digits enter and loop in Digits, and the end anchor $ accepts.'
drawing:
  kind: mermaid
  params:
    source: |-
      stateDiagram-v2
        [*] --> Start : ^
        Start --> Letters : A-Z or a-z
        Letters --> Letters : A-Z or a-z
        Letters --> Dash : -
        Dash --> Digits : 0-9
        Digits --> Digits : 0-9
        Digits --> [*] : $
    title: Pattern /^[a-z]+-\d+$/i
  alt: State transition diagram starting at ^, consuming one or more case-insensitive ASCII letters in Letters, a hyphen to Dash, one or more digits in Digits, and accepting at $.
```

![State transition diagram starting at ^, consuming one or more case-insensitive ASCII letters in Letters, a hyphen to Dash, one or more digits in Digits, and accepting at $.](./assets/diagrams/regular-expressions-and-text-matching-picture-1.svg)

## Why it works

Regular expressions express character classes, repetition, anchors, and capture groups in a single pattern for validating IDs, extracting structured fields from log lines, and replacing matched substrings. [src:mdn-regex]

## The rule

Anchor whole-string validations with `^` and `$`, escape literal dots or dashes when needed, and avoid reusing a `/g` regex across repeated `.test()` calls because `lastIndex` mutates between calls. [src:mdn-regex] [src:ecma-regex]

## How to do it

1. Decide whether you are validating a full string (add `^...$`) or searching inside longer text (omit anchors).
2. Use `regex.test(str)` for a boolean check, `str.match(regex)` for a single capture extraction, and `str.matchAll(/.../g)` to iterate all matches with groups.
3. Use `str.replace(/.../g, replacement)` (or `replaceAll` for plain strings) to rewrite every occurrence.
4. Test both matching inputs and near-miss inputs (missing hyphen, extra trailing characters) to verify anchors.

## Worked example

```quarry-example
- id: javascript/objects-arrays-and-prototypes/regular-expressions-and-text-matching/validate-extract-replace
  title: Validate an ID, extract capture groups, and mask digits
  code: |
    const codeRe = /^([a-z]+)-(\d+)$/i;
    console.log(codeRe.test("oak-42"), codeRe.test("oak42"));
    const found = "OAK-42".match(codeRe);
    console.log(found[1], found[2]);
    const masked = "Call 555-0142 or 555-0199".replace(/\d{4}/g, "XXXX");
    console.log(masked);
  stdin: ""
  output: |
    true false
    OAK 42
    Call 555-XXXX or 555-XXXX
  text: '`codeRe.test` accepts `"oak-42"` and rejects `"oak42"` because the hyphen is required. Matching `"OAK-42"` succeeds thanks to the `i` flag and places the two captured groups in `found[1]` (`"OAK"`) and `found[2]` (`"42"`). The `g` flag in `replace` masks both four-digit runs. [src:mdn-regex]'
```

## Trace

```quarry-trace
caption: Trace each regular expression operation and its match result
columns:
- Operation
- Input
- Result
rows:
- cells:
  - codeRe.test("oak-42")
  - '"oak-42"'
  - "true"
  text: Letters, hyphen, and digits span the entire string from ^ to $.
- cells:
  - codeRe.test("oak42")
  - '"oak42"'
  - "false"
  text: Missing hyphen fails the pattern.
- cells:
  - '"OAK-42".match(codeRe)'
  - '"OAK-42"'
  - '["OAK-42", "OAK", "42"]'
  text: Group 0 is the full match; groups 1 and 2 hold the parenthesized parts. [src:mdn-regex]
- cells:
  - replace(/\d{4}/g, "XXXX")
  - '"Call 555-0142 or 555-0199"'
  - '"Call 555-XXXX or 555-XXXX"'
  text: Three-digit prefixes remain unchanged; both four-digit runs are replaced. [src:mdn-regex]
```

## The trap

A regex with the `g` flag is stateful: `const re = /\d+/g; re.test("12"); re.test("12");` returns `true` then `false` because the first call leaves `re.lastIndex` at the end of `"12"` (index `2`), so the second call finds no match there. Omit `g` when calling `.test()`. Also watch unescaped `.` (which matches any character except newline, not a literal period). [src:mdn-regex] [src:ecma-regex]

## Quick checks

```quarry-quick
- id: javascript/objects-arrays-and-prototypes/regular-expressions-and-text-matching/qc-anchors
  q: What does `/\d{3}/.test("id-123-end")` return, compared with `/^\d{3}$/.test("id-123-end")`?
  a: true, then false
  why: Without ^ and $, /\d{3}/ succeeds because "123" appears inside the string; with ^ and $, the entire string must consist of exactly three digits.
  cite: mdn-regex
- id: javascript/objects-arrays-and-prototypes/regular-expressions-and-text-matching/qc-g-flag-lastindex
  q: Why can calling `re.test("ab")` twice in a row on `const re = /ab/g;` return `true` and then `false`?
  a: The g flag advances re.lastIndex after each match, so the second call starts searching at index 2 and finds no match.
  cite: ecma-regex
  why: Global RegExp instances store their cursor in lastIndex across calls to test() and exec().
```
