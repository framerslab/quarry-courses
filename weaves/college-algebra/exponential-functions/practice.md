---
id: e38a0ec5-6e30-50a0-a698-a0da1e4f7a77
slug: practice
title: 'Exponential functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exponential functions: practice

## Worked examples

```quarry-examples
- title: A raise that adds against a raise that multiplies
  q: 'Job A starts at $42,000 and adds $2,000 a year. Job B starts at $42,000 and raises the pay 4% a year. Which pays more after 5 years, and in which year does the other one take the lead? In plain words: one salary grows linearly and the other exponentially; compare them.'
  steps:
  - do: A(t) = 42,000 + 2,000t and B(t) = 42,000 · 1.04^{t}.
    because: A adds the same amount each year; B multiplies by 1 + 0.04 each year.
  - do: A(5) = 52,000 and B(5) = 42,000 · 1.04⁵ = 42,000 · 1.2166529024 ≈ 51,099.42.
    because: Put t = 5 into each.
  - do: A(9) = 60,000 and B(9) = 42,000 · 1.04⁹ ≈ 42,000 · 1.4233118124 ≈ 59,779.10; A(10) = 62,000 and B(10) = 42,000 · 1.04^{10} ≈ 42,000 · 1.4802442849 ≈ 62,170.26.
    because: Keep going year by year until B passes A.
  a: After 5 years job A pays more ($52,000 against about $51,099). Job B takes the lead in year 10.
  check: Year by year, A minus B is 320, 572.80, 755.71, 865.94, 900.58, 856.60, 730.87, 520.10 and 220.90 for years 1 to 9, so A leads every one of those years; at year 10 it is −170.26, so B leads.
  id: college-algebra/exponential-functions/example/a-raise-that-adds-against-a-raise-that-multiplies
- title: A car that loses value
  q: 'A car bought for $18,000 loses 12% of its value each year. What is it worth after 6 years, to the nearest dollar? In plain words: find the decay factor and use V(t) = a · b^{t}.'
  steps:
  - do: b = 1 − 0.12 = 0.88.
    because: Losing 12% each year keeps 88%.
  - do: V(t) = 18,000 · 0.88^{t}.
    because: Starting value times the factor once a year.
  - do: "0.88⁶ ≈ 0.46440409."
    because: Evaluate the power first.
  - do: V(6) ≈ 18,000 · 0.46440409 ≈ 8,359.
    because: Multiply and round to dollars.
  a: About $8,359
  check: Multiplying 18,000 by 0.88 six times gives 8,359.27..., which rounds to $8,359.
  id: college-algebra/exponential-functions/example/a-car-that-loses-value
- title: Monthly against continuous
  q: '$5,000 is invested at 4.8% a year for 10 years. How much more does continuous compounding give than monthly compounding, to the nearest cent? In plain words: work out both balances and subtract.'
  steps:
  - do: 'Monthly: 5,000 · (1 + [[0.048|12]])^{120} = 5,000 · 1.004^{120} ≈ 8,072.63918.'
    because: '[[r|n]] = 0.004 and nt = 120; keep five decimals until the end.'
  - do: 'Continuous: 5,000 · e^{0.048 · 10} = 5,000 · e^{0.48} ≈ 8,080.37201.'
    because: A = Pe^{rt} with rt = 0.48.
  - do: "8,080.37201 − 8,072.63918 ≈ 7.73283, which rounds to 7.73."
    because: Subtract the balances before rounding them, then round the difference once, to cents.
  a: Continuous compounding gives $7.73 more.
  check: In one expression, 5,000(e^{0.48} − 1.004^{120}) ≈ 7.73283, which rounds to $7.73.
  id: college-algebra/exponential-functions/example/monthly-against-continuous
```

## Traps

```quarry-traps
- 'Calling a table exponential because its outputs grow fast. Check the ratios over equally spaced inputs: at x = 0, 1, 2, 3 the outputs 1, 4, 9, 16 grow fast, but 4 ÷ 1 = 4 and 9 ÷ 4 = 2.25 differ, so it is not exponential.'
- 'Using the percent as the factor: 3% growth multiplies by 1.03, not by 0.03 or 3.'
- Writing a 15% loss as the factor 0.15. The part kept is 85%, so the factor is 0.85.
- In compound interest, using r instead of [[r|n]], or t instead of nt.
- 'Taking a root as division: b³ = 8 gives b = 2, not [[8|3]].'
- Rounding e to 2.7 or 2.72 instead of using the calculator's e^{x} key.
```

## Quick checks

```quarry-quick
- q: A table pairs x = 0, 1, 2, 3 with y = 3, 6, 12, 24. Linear or exponential?
  a: Exponential, because each output is 2 times the one before.
  id: college-algebra/exponential-functions/quick/a-table-pairs-x-0
- q: In f(x) = 3 · 2^{x}, what is f(4)?
  a: "48, because 2⁴ = 16 and 3 · 16 = 48."
  id: college-algebra/exponential-functions/quick/in-f-x-3-2-x
- q: Is f(x) = 64 · ([[1|2]])^{x} growth or decay?
  a: Decay, because the factor [[1|2]] is between 0 and 1.
  id: college-algebra/exponential-functions/quick/is-f-x-64-1-2-x
- q: A town shrinks 2% a year. What does each year multiply its population by?
  a: "0.98, because 1 − 0.02 = 0.98."
  id: college-algebra/exponential-functions/quick/a-town-shrinks-2-a-year
- q: An exponential function passes through (0, 4) and (1, 12). What is it?
  a: f(x) = 4 · 3^{x}, because a = 4 and b = [[12|4]] = 3.
  id: college-algebra/exponential-functions/quick/an-exponential-function-passes-through-0
- q: Interest of 6% a year is paid monthly. What is [[r|n]]?
  a: "0.005, because [[0.06|12]] = 0.005."
  id: college-algebra/exponential-functions/quick/interest-of-6-a-year-is
- q: What is e to three decimals?
  a: "2.718."
  id: college-algebra/exponential-functions/quick/what-is-e-to-three-decimals
- q: In A(t) = 50e^{−0.2t}, what is A(0)?
  a: "50, because e⁰ = 1."
  id: college-algebra/exponential-functions/quick/in-a-t-50e-0-2t-what-is
```
