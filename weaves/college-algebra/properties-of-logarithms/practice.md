---
id: "5e753e6e-0679-5a29-9240-4801e0a4a516"
slug: practice
title: 'Properties of logarithms: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Properties of logarithms: practice

## Worked examples

```quarry-examples
- title: How many digits a big power has
  q: 'How many digits does 7^{50} have? Use log 7 ≈ 0.845098. In plain words: a whole number n ≥ 1 has one more digit than the whole-number part of log n.'
  steps:
  - do: log (7^{50}) = 50 log 7 ≈ 50 · 0.845098 = 42.2549.
    because: The power rule.
  - do: So 10^{42} ≤ 7^{50} < 10^{43}.
    because: A common logarithm between 42 and 43 puts the number between those powers of 10.
  - do: A whole number from 10^{42} up to but not including 10^{43} has 43 digits.
    because: "10^{42} is 1 followed by 42 zeros, the smallest number with 43 digits."
  a: "43 digits"
  check: "7^{50} = 1,798,465,042,647,412,146,620,280,340,569,649,349,251,249, which has 43 digits: a leading 1 and 14 groups of three."
  id: college-algebra/properties-of-logarithms/example/how-many-digits-a-big-power-has
- title: Expand and check with numbers
  q: 'Expand ln ([[x²√{x + 1}|(x − 3)⁴]]) for x > 3, and check the answer at x = 8. In plain words: top minus bottom, then each factor, then the exponents.'
  steps:
  - do: ln ([[x²√{x + 1}|(x − 3)⁴]]) = ln (x²√{x + 1}) − ln ((x − 3)⁴).
    because: The quotient rule; for x > 3 every factor is positive.
  - do: = ln (x²) + ln √{x + 1} − ln ((x − 3)⁴).
    because: The product rule on the top.
  - do: = 2 ln x + [[1|2]] ln (x + 1) − 4 ln (x − 3).
    because: The power rule; √{x + 1} = (x + 1)^{[[1|2]]}.
  a: "2 ln x + [[1|2]] ln (x + 1) − 4 ln (x − 3)"
  check: 'At x = 8: the input is [[64 · 3|5⁴]] = [[192|625]] = 0.3072, and ln 0.3072 ≈ −1.180256; the expansion gives 2 ln 8 + [[1|2]] ln 9 − 4 ln 5 ≈ 4.158883 + 1.098612 − 6.437752 = −1.180257, the same to five decimals.'
  id: college-algebra/properties-of-logarithms/example/expand-and-check-with-numbers
```

## Traps

```quarry-traps
- 'Splitting a sum: no general rule rewrites log_{b} (M + N) as log_{b} M + log_{b} N.'
- 'Dividing logarithms: the quotient rule subtracts; log_{b} M ÷ log_{b} N is not log_{b} ([[M|N]]) in general.'
- 'Squaring the logarithm: (log_{b} M)² is not log_{b} (M²) in general.'
- 'Condensing with a coefficient left outside: 2 log x + log y is log (x²y); 2 log (xy) is wrong in general.'
- 'Forgetting the domain: a condensed or expanded form is equal to the original only where every logarithm has a positive input.'
```

## Quick checks

```quarry-quick
- q: Combine log_{2} 4 + log_{2} 16.
  a: log_{2} 64 = 6.
  id: college-algebra/properties-of-logarithms/quick/combine-log-2-4-log-2-16
- q: Combine log 5,000 − log 5.
  a: log 1,000 = 3.
  id: college-algebra/properties-of-logarithms/quick/combine-log-5-000-log-5
- q: Expand log_{3} (x⁵) for x > 0.
  a: "5 log_{3} x."
  id: college-algebra/properties-of-logarithms/quick/expand-log-3-x5-for-x
- q: Expand ln ([[ab|c]]) for a > 0, b > 0, c > 0.
  a: ln a + ln b − ln c.
  id: college-algebra/properties-of-logarithms/quick/expand-ln-ab-c-for-a
- q: Condense 3 log_{4} x − log_{4} y for x > 0, y > 0.
  a: log_{4} ([[x³|y]]), for x > 0 and y > 0.
  id: college-algebra/properties-of-logarithms/quick/condense-3-log-4-x-log-4
- q: Write log_{8} 30 with natural logarithms.
  a: '[[ln 30|ln 8]].'
  id: college-algebra/properties-of-logarithms/quick/write-log-8-30-with-natural-logarithms
- q: Is log (2 + 8) equal to log 2 + log 8?
  a: 'No: log 10 = 1, while log 2 + log 8 = log 16 ≈ 1.2041.'
  id: college-algebra/properties-of-logarithms/quick/is-log-2-8-equal
```
