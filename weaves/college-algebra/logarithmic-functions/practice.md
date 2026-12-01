---
id: "78f666b6-0dbc-51d6-b239-b32b9aa85b7b"
slug: practice
title: 'Logarithmic functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/logarithmic-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Logarithmic functions: practice

## Worked examples

```quarry-examples
- title: How many doublings
  q: 'A culture of bacteria doubles every hour, starting from 1,000 cells. After how many hours does it hold 64,000 cells? In plain words: 1,000 · 2^{t} = 64,000; find t.'
  steps:
  - do: "2^{t} = 64."
    because: Divide both sides by 1,000.
  - do: t = log_{2} 64.
    because: The exponent that turns 2 into 64 is the logarithm of 64 to base 2.
  - do: "64 = 2⁶, so t = 6."
    because: Write 64 as a power of 2.
  a: "6 hours"
  check: "1,000 · 2⁶ = 1,000 · 64 = 64,000."
  id: college-algebra/logarithmic-functions/example/how-many-doublings
- title: Digits and the common logarithm
  q: 'log 3,500 ≈ 3.544. How many digits does 3,500 have before the decimal point, and how does the logarithm show it? In plain words: compare 3,500 with powers of 10.'
  steps:
  - do: "10³ = 1,000 and 10⁴ = 10,000."
    because: List the powers of 10 around 3,500.
  - do: "1,000 ≤ 3,500 < 10,000, so 3 ≤ log 3,500 < 4."
    because: A larger input has a larger common logarithm.
  - do: "3,500 has 4 digits, one more than the whole part 3 of its logarithm."
    because: Every number x with 1,000 ≤ x < 10,000 has 4 digits before the decimal point.
  a: "4 digits; the whole part of log 3,500 is 3"
  check: "10³ = 1,000 ≤ 3,500 < 10,000 = 10⁴, so 3,500 is among the numbers with 4 digits before the point, and 10^{3.544068} ≈ 3,500 confirms the logarithm."
  id: college-algebra/logarithmic-functions/example/digits-and-the-common-logarithm
```

## Traps

```quarry-traps
- 'Swapping the parts of a logarithm: log_{2} 8 = 3 means 2³ = 8, not 3² = 8.'
- Taking the logarithm of 0 or of a negative number. No power of a positive base is 0 or negative.
- Reading log_{b} 1 as 1; it is 0 in every base.
- Reading log x as base e. In this unit log x is base 10 and ln x is base e.
- 'Giving every logarithmic function the domain x > 0. The condition is on the inside: log (x + 4) needs x > −4.'
```

## Quick checks

```quarry-quick
- q: Write 2⁶ = 64 in logarithmic form.
  a: log_{2} 64 = 6.
  id: college-algebra/logarithmic-functions/quick/write-26-64-in-logarithmic
- q: Find log_{3} 9.
  a: "2, because 3² = 9."
  id: college-algebra/logarithmic-functions/quick/find-log-3-9
- q: Find log_{10} 0.1.
  a: −1, because 10^{−1} = 0.1.
  id: college-algebra/logarithmic-functions/quick/find-log-10-0-1
- q: What is ln 1?
  a: "0, because e⁰ = 1."
  id: college-algebra/logarithmic-functions/quick/what-is-ln-1
- q: Simplify log_{7} 7^{4}.
  a: "4."
  id: college-algebra/logarithmic-functions/quick/simplify-log-7-7-4
- q: What is the domain of f(x) = log (x − 6)?
  a: x > 6, because the inside x − 6 must be positive.
  id: college-algebra/logarithmic-functions/quick/what-is-the-domain-of-f-x
- q: Which line is the vertical asymptote of y = ln x?
  a: x = 0, the y-axis.
  id: college-algebra/logarithmic-functions/quick/which-line-is-the-vertical-asymptote
```
