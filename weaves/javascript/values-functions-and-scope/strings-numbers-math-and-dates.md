---
id: "0abbb6cd-3b48-5899-872d-fc9b66cbb07c"
slug: strings-numbers-math-and-dates
title: Strings, numbers, Math, and dates
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/values-functions-and-scope/strings-numbers-math-and-dates
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-text
    publisher: Mozilla
    title: 'MDN Web Docs: Text formatting'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Text_formatting
    accessed: "2026-12-09"
  - id: mdn-numbers-dates
    publisher: Mozilla
    title: 'MDN Web Docs: Numbers and dates'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Numbers_and_dates
    accessed: "2026-12-09"
  - id: mdn-intl
    publisher: Mozilla
    title: 'MDN Web Docs: Internationalization (Intl)'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Internationalization
    accessed: "2026-12-09"
---

# Strings, numbers, Math, and dates

## In plain words

JavaScript strings are immutable UTF-16 text sequences formatted with template literals, while numbers use IEEE 754 double-precision floating-point arithmetic alongside `Math` helpers for rounding and clamping. `Date` timestamps represent milliseconds since the Unix epoch, and `Intl` formatters turn numbers and dates into locale-aware strings. [src:mdn-text] [src:mdn-numbers-dates] [src:mdn-intl]

Every string method (`trim`, `slice`, `toLowerCase`, `replaceAll`, `includes`, `split`) returns a new string and leaves the original unchanged. Template literals wrapped in backticks interpolate expressions with `${expr}` across single or multiple lines. [src:mdn-text]

Because binary floating-point cannot represent tenths such as `0.1` or `0.2` exactly, `0.1 + 0.2` produces `0.30000000000000004`. Represent currency in integer cents or round before display, and construct ISO dates in UTC (`Z`) or format dates with `Intl.DateTimeFormat` using an explicit `timeZone`. [src:mdn-numbers-dates] [src:mdn-intl]

## Picture

```quarry-visual
caption: Math.floor, Math.trunc, Math.round, and Math.ceil return 2, 2, 2, and 3 for 2.3, and -3, -2, -2, and -2 for -2.3. [src:mdn-numbers-dates]
alt: Grouped bar chart comparing the outputs of Math.floor, Math.trunc, Math.round, and Math.ceil for a positive decimal input and a negative decimal input, showing where floor and ceil diverge by sign.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Rounding 2.3 vs -2.3
      data:
        values:
        - fn: floor
          out: 2
          input: "2.3"
        - fn: floor
          out: -3
          input: "-2.3"
        - fn: trunc
          out: 2
          input: "2.3"
        - fn: trunc
          out: -2
          input: "-2.3"
        - fn: round
          out: 2
          input: "2.3"
        - fn: round
          out: -2
          input: "-2.3"
        - fn: ceil
          out: 3
          input: "2.3"
        - fn: ceil
          out: -2
          input: "-2.3"
      mark: bar
      encoding:
        x:
          field: fn
          type: nominal
          sort: null
          title: Math method
        xOffset:
          field: input
          type: nominal
        "y":
          field: out
          type: quantitative
          title: Result
        color:
          field: input
          type: nominal
  alt: Grouped bar chart pairing each Math rounding method across a positive and a negative decimal input.
```

![Grouped bar chart pairing each Math rounding method across a positive and a negative decimal input.](./assets/diagrams/strings-numbers-math-and-dates-picture-1.svg)

## Why it works

String methods return new strings rather than mutating existing ones, integer-cent arithmetic operates on whole numbers rather than binary fractions, UTC ISO strings specify an explicit offset when parsing timestamps, and `Intl.DateTimeFormat` formats dates with an explicit time zone. [src:mdn-text] [src:mdn-numbers-dates] [src:mdn-intl]

## The rule

Capture the return value of string methods (by assigning the result or chaining into the next call), avoid exact `===` checks on raw floating-point sums, parse timestamps with an explicit offset such as `Z` for UTC, and format dates with `toISOString()` or `Intl.DateTimeFormat`. [src:mdn-text] [src:mdn-numbers-dates] [src:mdn-intl]

## How to do it

1. Clean text by chaining immutable methods (such as `raw.trim().toUpperCase()` for uppercase codes, or `.toLowerCase()` when lowercase is needed) and assigning the returned string. [src:mdn-text]
2. Build formatted messages with template literals (`` `${label}: $${dollars}` ``) instead of nested `+` concatenation.
3. Compute decimal money in whole cents or round with `Math.round(amount * 100)`, then divide by `100` before calling `.toFixed(2)` for dollar display. [src:mdn-numbers-dates]
4. Parse dates using ISO-8601 strings with explicit timezone offsets (such as `2026-06-15T00:00:00Z`) and format output with `toISOString()` or `Intl.DateTimeFormat`. [src:mdn-numbers-dates] [src:mdn-intl]

## Worked example

```quarry-example
- id: javascript/values-functions-and-scope/strings-numbers-math-and-dates/format-receipt-line
  title: Normalize a code, round cents, and format a UTC date
  code: |
    const raw = "  oak-04  ";
    const label = raw.trim().toUpperCase();
    const cents = Math.round((0.1 + 0.2) * 100);
    const dollars = (cents / 100).toFixed(2);
    const d = new Date("2026-06-15T00:00:00Z");
    const iso = d.toISOString().slice(0, 10);
    console.log(`${label}: $${dollars} on ${iso}`);
  stdin: ""
  output: |
    OAK-04: $0.30 on 2026-06-15
  text: '`raw.trim().toUpperCase()` returns `"OAK-04"` without mutating `raw`. Rounding `(0.1 + 0.2) * 100` yields `30` cents, `(cents / 100).toFixed(2)` formats `"0.30"`, and slicing the UTC ISO string extracts `"2026-06-15"`. [src:mdn-text] [src:mdn-numbers-dates]'
```

## Trace

```quarry-trace
caption: Trace string normalization, cent rounding, and UTC date extraction
columns:
- Expression
- Result
- Type
rows:
- cells:
  - raw.trim().toUpperCase()
  - '"OAK-04"'
  - string
  text: Removes outer spaces and converts lowercase letters to uppercase in a new string. [src:mdn-text]
- cells:
  - Math.round((0.1 + 0.2) * 100)
  - "30"
  - number
  text: Rounds the binary floating-point product (0.1 + 0.2) * 100 to the integer 30. [src:mdn-numbers-dates]
- cells:
  - (cents / 100).toFixed(2)
  - '"0.30"'
  - string
  text: Divides 30 by 100 and formats the result as the two-decimal string "0.30". [src:mdn-numbers-dates]
- cells:
  - d.toISOString().slice(0, 10)
  - '"2026-06-15"'
  - string
  text: Takes indices 0 through 9 of the UTC ISO timestamp string. [src:mdn-text] [src:mdn-numbers-dates]
```

## The trap

Two frequent bugs: calling `raw.trim()` without storing its result (strings never mutate in place), and passing a 1-based month to `new Date(2026, 6, 15)` or `Date.UTC(2026, 6, 15)` (month arguments in both the `Date` constructor and `Date.UTC` are 0-based from `0` for January through `11` for December, so `6` is July, not June). Also remember `Number.toFixed(2)` returns a string, not a number. [src:mdn-numbers-dates]

## Quick checks

```quarry-quick
- id: javascript/values-functions-and-scope/strings-numbers-math-and-dates/qc-floor-vs-trunc
  q: What does `console.log(Math.floor(-2.3), Math.trunc(-2.3))` print?
  a: "-3 -2"
  why: Math.floor rounds downward toward negative infinity (-3), whereas Math.trunc drops the fractional digits toward zero (-2).
  cite: mdn-numbers-dates
- id: javascript/values-functions-and-scope/strings-numbers-math-and-dates/qc-string-immutability
  q: After running `let tag = "red"; tag.toUpperCase(); console.log(tag);`, what is printed?
  a: red
  why: Strings are immutable; toUpperCase() returns a new string "RED" and leaves tag unchanged because the return value was not assigned.
  cite: mdn-text
- id: javascript/values-functions-and-scope/strings-numbers-math-and-dates/qc-date-month-index
  q: Which calendar month does `new Date(Date.UTC(2026, 0, 15))` represent?
  a: January
  why: In the JavaScript Date constructor and Date.UTC, months are zero-indexed from 0 (January) through 11 (December).
  cite: mdn-numbers-dates
```
