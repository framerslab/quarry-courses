---
id: b9708bd2-d033-53ab-81bb-3d59d4d5ffc0
slug: doubling-time-and-growth-equations
title: Doubling time and growth equations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Doubling time and growth equations

## In plain words

Growth questions often ask when, not how much: when does an amount double, when does it reach a target? The unknown is then the time in the exponent, and a logarithm brings it down. An amount growing continuously at rate r doubles when e^{rt} = 2, at t = [[ln 2|r]]. One that grows by a percent r credited once a year first reaches double at the first whole year at or past [[ln 2|ln(1 + r)]]. It is like asking how many folds of paper reach a given thickness: the count of folds is the exponent you solve for.

## Picture

```quarry-visual
kind: graph
params:
  fn: exp
  a: 1000
  b: 0.05
  xr:
  - 0
  - 25
  yr:
  - 0
  - 4000
  points:
  - - 13.8629
    - 2000
    - (13.86, 2,000)
  hlines:
  - 2000
caption: y = 1,000e^{0.05t} doubles to 2,000 at t ≈ 13.86 years.
```

![The graph of y = 1000·e^(0.05x) for x from 0 to 25.](./assets/diagrams/doubling-time-and-growth-equations-picture-1.svg)

## Why it works

Doubling means the amount becomes twice its start, so the start cancels: a · e^{rt} = 2a gives e^{rt} = 2, whatever a is (a > 0). Taking ln of both sides gives rt = ln 2, so t = [[ln 2|r]] for r > 0. With growth credited once a year the balance at whole years is a(1 + r)^{n}; solving (1 + r)^{t} = 2 the same way gives the crossing t = [[ln 2|ln(1 + r)]], and the first whole year at or past it is when the balance first reaches or passes 2a.

## The rule

For a > 0 and a rate r > 0: a · e^{rt} = 2a when t = [[ln 2|r]]. With growth r credited once a year, the balance first reaches or passes 2a at the first whole number of years at or past [[ln 2|ln(1 + r)]]. From a · e^{kt} with k ≠ 0, a target T > 0 is reached at t = [[ln(T/a)|k]]; that time is not negative only when T ≥ a for growth (k > 0) or T ≤ a for decay (k < 0).

## How to do it

1. Write the growth equation with the target on one side.
2. Divide by the starting amount to isolate the power.
3. Take ln of both sides and solve for the time.
4. For growth credited once a year, take the first whole year at or past the unrounded crossing time, and check that the year before falls short of the target and that year meets or passes it.
5. Check by putting the time back, and say the answer in the story's units.

## Worked example

```quarry-example
title: When does an account reach a target?
q: '$4 thousand grows continuously at 30% a year (a rate chosen to keep the numbers small): A(t) = 4e^{0.3t} thousand dollars. When does it reach $20 thousand, to the nearest hundredth of a year? In plain words: solve 4e^{0.3t} = 20.'
steps:
- do: e^{0.3t} = 5.
  because: Divide both sides by 4.
- do: "0.3t = ln 5."
  because: Take ln of both sides.
- do: t = [[ln 5|0.3]] ≈ [[1.6094379|0.3]] ≈ 5.36.
  because: Divide by 0.3.
a: About 5.36 years
check: "4e^{0.3 · 5.3647930} ≈ 4 · 5.0000 = 20.000."
id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/example
```

## The trap

Dividing the target by the rate instead of taking a logarithm. e^{0.05t} = 2 does not give t = [[2|0.05]] = 40; 2 is not a power of e you can name, so a logarithm brings the exponent down, ln being the simplest here: t = [[ln 2|0.05]] ≈ 13.86.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'At 5% compounded continuously, t = [[ln 2|0.05]] ≈ 13.86 years. At 5% a year paid once a year, the balance first reaches double after 15 payments, the first whole year past [[ln 2|ln 1.05]] ≈ 14.21: 1.05^{14} ≈ 1.9799 and 1.05^{15} ≈ 2.0789.'
  visual:
    kind: note
    params:
      lines:
      - 'continuous: [[ln 2|0.05]] ≈ 13.86 years'
      - 'credited once a year: first at year 15 (the crossing is at about 14.21)'
    caption: Doubling at 5%
- label: As a picture
  text: 'y = 1,000e^{0.05t} reaches 2,000 at t ≈ 13.86: the doubling time is where the curve crosses twice its start.'
  visual:
    kind: graph
    params:
      fn: exp
      a: 1000
      b: 0.05
      xr:
      - 0
      - 25
      yr:
      - 0
      - 4000
      points:
      - - 13.8629
        - 2000
        - (13.86, 2,000)
      hlines:
      - 2000
    caption: y = 1,000e^{0.05t} crosses 2,000 at t ≈ 13.86.
```

## Common mistakes

```quarry-counter
- wrong: e^{0.05t} = 2, so t = [[2|0.05]] = 40.
  why: That treats e^{0.05t} as 0.05t. At t = 40, e^{2} ≈ 7.39, not 2.
  right: t = [[ln 2|0.05]] ≈ 13.86.
- wrong: "4e^{0.3t} = 20, so 0.3t = ln 20 − 4."
  why: The 4 multiplies the power; divide by it before taking ln.
  right: e^{0.3t} = 5, so t = [[ln 5|0.3]] ≈ 5.36.
```

## Tips

- Doubling: the start cancels.
- Divide, then take ln.
- Continuous doubling time: [[ln 2|r]].

## Reminders

```quarry-remind
- skill: Continuous growth
  text: 'a · e^{kt}: k > 0 grows and k < 0 shrinks, for a > 0.'
- skill: ln of a power of e
  text: ln(e^{u}) = u for every real u.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: doubling, continuous'
  q: How long does an amount growing continuously at 5% a year take to double, to the nearest hundredth of a year?
  steps:
  - do: e^{0.05t} = 2.
    because: Doubling cancels the start.
  - do: t = [[ln 2|0.05]] ≈ 13.86.
    because: Take ln and divide by 0.05.
  a: About 13.86 years
  check: e^{0.05 · 13.8629436} ≈ 2.0000.
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/ladder/rung-1-doubling-continuous
- title: 'Rung 2: doubling, yearly'
  q: An amount grows 5% a year, credited once at the end of each year. After how many whole years has it first at least doubled?
  steps:
  - do: "1.05^{t} = 2 when t = [[ln 2|ln 1.05]] ≈ 14.21."
    because: 'Take ln of both sides and divide: the crossing of the smooth curve.'
  - do: The balance changes only at year ends, so the first whole year at or past 14.21 is 15.
    because: After 14 years it has not yet doubled.
  a: After 15 years
  check: "1.05^{14} ≈ 1.9799, less than 2, and 1.05^{15} ≈ 2.0789, more than 2."
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/ladder/rung-2-doubling-yearly
- title: 'Rung 3: find the rate from a half-life'
  q: A substance follows N(t) = 100e^{−kt} and half of it is left after 8 hours. Find k to four decimal places.
  steps:
  - do: "100e^{−8k} = 50, so e^{−8k} = [[1|2]]."
    because: Half of 100 is 50; divide by 100.
  - do: −8k = ln [[1|2]] = −ln 2.
    because: Take ln of both sides; [[1|2]] = 2^{−1}, so ln [[1|2]] = −ln 2.
  - do: k = [[ln 2|8]] ≈ 0.0866.
    because: Divide by −8.
  a: k ≈ 0.0866 per hour
  check: "100e^{−8 · 0.0866434} ≈ 50.000."
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/ladder/rung-3-find-the-rate-from-a-half-life
- title: 'Rung 4: a target that is never reached'
  q: Can A(t) = 3e^{0.2t} ever equal −6?
  steps:
  - do: "3e^{0.2t} > 0 for every t."
    because: "3 is positive and e^{0.2t} is positive."
  - do: So it never equals −6.
    because: A positive number is never negative.
  a: "No"
  check: "3e^{0.2t} is positive for every real t, so it never equals −6."
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/ladder/rung-4-a-target-that-is-never-reached
```

## Flash cards

```quarry-flash
- q: What is the doubling time at a continuous rate of 7% a year?
  a: '[[ln 2|0.07]] ≈ 9.90 years.'
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/flash/what-is-the-doubling-time-at
- q: In a · e^{rt} = 2a, why does a not matter?
  a: Dividing both sides by a, which is not 0, leaves e^{rt} = 2.
  id: college-algebra/exponential-and-logarithmic-equations/doubling-time-and-growth-equations/flash/in-a-e-rt-2a
```
