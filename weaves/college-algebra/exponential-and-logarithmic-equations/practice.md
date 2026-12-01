---
id: "9c3aa51f-fe9b-5915-8761-98bd13385b75"
slug: practice
title: 'Exponential and logarithmic equations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exponential and logarithmic equations: practice

## Worked examples

```quarry-examples
- title: The yeast jar
  q: 'A jar of yeast doubles every hour. Take as the model that its size after t hours, whole or not, is 2^{t} times the start. After how many hours is it 40 times its starting size, to the nearest hundredth of an hour? In plain words: solve 2^{t} = 40.'
  steps:
  - do: t · ln 2 = ln 40.
    because: Take ln of both sides; the exponent comes down.
  - do: t = [[ln 40|ln 2]] ≈ [[3.6888795|0.6931472]] ≈ 5.32.
    because: Divide by ln 2.
  a: About 5.32 hours
  check: "2^{5.3219281} ≈ 40.000, and 5.32 lies between 5 and 6, where 2⁵ = 32 and 2⁶ = 64."
  id: college-algebra/exponential-and-logarithmic-equations/example/the-yeast-jar
- title: Savings that double
  q: '$1,000 earns 6% a year, compounded once a year. After how many whole years has it first doubled? In plain words: find the smallest whole t with 1.06^{t} ≥ 2.'
  steps:
  - do: "1.06^{t} = 2 when t = [[ln 2|ln 1.06]] ≈ 11.90."
    because: Take ln of both sides and divide.
  - do: Interest is paid only at the end of each year, so the first whole year at or past 11.90 is 12.
    because: The balance changes only on payment dates.
  - do: "1.06^{11} ≈ 1.8983 and 1.06^{12} ≈ 2.0122."
    because: The 11th year leaves it short of 2; the 12th passes 2.
  a: After 12 years
  check: "1,000 · 1.06^{12} ≈ 2,012.20, more than 2,000, while 1,000 · 1.06^{11} ≈ 1,898.30 is less."
  id: college-algebra/exponential-and-logarithmic-equations/example/savings-that-double
```

## Traps

```quarry-traps
- Comparing exponents before both sides have one base.
- Writing ln(3 · 2^{x}) as x · ln 6; isolating the power first keeps the algebra simple.
- Treating [[ln a|ln b]] as ln(a − b) or ln [[a|b]].
- Skipping the check that every logarithm's input is positive.
- Dividing by the rate instead of taking ln in a growth equation.
```

## Quick checks

```quarry-quick
- q: Solve 2^{x} = 64.
  a: x = 6, because 64 = 2⁶.
  id: college-algebra/exponential-and-logarithmic-equations/quick/solve-2-x-64
- q: Solve 3^{x} = 10, exactly.
  a: x = [[ln 10|ln 3]] ≈ 2.0959.
  id: college-algebra/exponential-and-logarithmic-equations/quick/solve-3-x-10-exactly
- q: Solve log_{7} x = 2.
  a: x = 7² = 49.
  id: college-algebra/exponential-and-logarithmic-equations/quick/solve-log-7-x-2
- q: Solve e^{x} = 1.
  a: x = 0, because e⁰ = 1.
  id: college-algebra/exponential-and-logarithmic-equations/quick/solve-e-x-1
- q: How many real solutions has 5^{x} = −1?
  a: 'None: 5^{x} is positive for every real x.'
  id: college-algebra/exponential-and-logarithmic-equations/quick/how-many-real-solutions-has-5-x
- q: What is the doubling time at a continuous rate of 10% a year?
  a: '[[ln 2|0.1]] ≈ 6.93 years.'
  id: college-algebra/exponential-and-logarithmic-equations/quick/what-is-the-doubling-time-at
```
