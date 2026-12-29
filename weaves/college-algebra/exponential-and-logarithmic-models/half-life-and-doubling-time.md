---
id: a868a71c-67fb-544b-91bd-6ffe29a4fd57
slug: half-life-and-doubling-time
title: Half-life and doubling time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Half-life and doubling time

## In plain words

An amount that changes exponentially takes the same time to double, or to halve, wherever you start. That time is its **doubling time** when it grows and its **half-life** when it decays. A sample with a half-life of 3 hours goes 80 g, 40 g, 20 g, 10 g at 0, 3, 6 and 9 hours. Written as a formula, A(t) = A₀ · ([[1|2]])^{t/h}, where A₀ is the starting amount, h the half-life and t the time in the same unit as h. It is like a ball that bounces back to half its height on every bounce: after n bounces it is at ([[1|2]])ⁿ of its starting height, so the count of bounces says what fraction is left, the way the count of half-lives does.

## Picture

```quarry-visual
kind: fntable
params:
  in: half-lives
  out: fraction left
  x:
  - 0
  - 1
  - 2
  - 3
  - 4
  "y":
  - 1
  - "1/2"
  - "1/4"
  - "1/8"
  - "1/16"
caption: After n half-lives, ([[1|2]])ⁿ of the start is left.
```

![A table of the inputs half-lives and the outputs fraction left: 0 gives 1, 1 gives 1/2, 2 gives 1/4, 3 gives 1/8 and 4 gives 1/16.](./assets/diagrams/half-life-and-doubling-time-picture-1.svg)

## Why it works

Exponential change multiplies by the same factor over every interval of the same length. Over one half-life that factor is [[1|2]], so after t units of time, which is [[t|h]] half-lives, the factor is ([[1|2]])^{t/h}. The starting value does not matter, which is why one half-life or one doubling time describes the whole curve.

## The rule

Decay with half-life h: A(t) = A₀ · ([[1|2]])^{t/h}. Growth with doubling time d: A(t) = A₀ · 2^{t/d}. For A(t) = A₀e^{kt} with A₀ > 0 and k ≠ 0: the doubling time (k > 0) or half-life (k < 0) is ln 2 ÷ |k|.

## How to do it

1. Name the starting amount, the half-life or doubling time, and the time asked about; give the two times in the same unit.
2. Count how many half-lives or doubling times fit: [[t|h]] or [[t|d]].
3. Multiply the start by ([[1|2]]) or 2 to that power.
4. To find a time or a half-life, take a logarithm of both sides and solve for the unknown exponent.

## Worked example

```quarry-example
title: What is left of a sample
q: 'A laboratory tracer has a half-life of 8 days. A vial holds 200 mg of it. How much is left after 20 days? In plain words: 20 days is 2.5 half-lives, so take [[1|2]] to the power 2.5.'
steps:
- do: A(t) = 200 · ([[1|2]])^{t/8}.
  because: Start 200 mg, half-life 8 days.
- do: A(20) = 200 · ([[1|2]])^{20/8} = 200 · ([[1|2]])^{2.5}.
  because: "20 days is [[20|8]] = 2.5 half-lives."
- do: ([[1|2]])^{2.5} ≈ 0.1767767, so A(20) ≈ 35.4 mg.
  because: Two halvings leave 50 mg, and the remaining half of a half-life multiplies by ([[1|2]])^{0.5} = [[1|√{2}]] ≈ 0.7071068; round at the end.
a: about 35.4 mg
check: 'Two half-lives (16 days) leave 50 mg, and the remaining half of a half-life multiplies by ([[1|2]])^{0.5} = [[1|√{2}]] ≈ 0.70711: 50 · 0.70711 ≈ 35.36 mg.'
id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/example
```

## The trap

Multiplying the time by [[1|2]] instead of raising [[1|2]] to a power. After 2.5 half-lives the amount is the start times ([[1|2]])^{2.5} ≈ 0.18, not the start times 2.5 · [[1|2]] = 1.25.

## Other ways to see it

```quarry-ways
- label: As a table
  text: 'Every half-life multiplies the amount by [[1|2]]. After n half-lives, [[1|2ⁿ]] of the start is left: [[1|2]], [[1|4]], [[1|8]], [[1|16]] after 1, 2, 3, 4 half-lives.'
  visual:
    kind: fntable
    params:
      in: hours
      out: grams
      x:
      - 0
      - 3
      - 6
      - 9
      - 12
      "y":
      - 80
      - 40
      - 20
      - 10
      - 5
    caption: 'A 3-hour half-life: the amount halves every 3 hours.'
- label: Growth the same way
  text: An amount with doubling time d grows as A(t) = A₀ · 2^{t/d}. A culture of 500 cells with a doubling time of 4 hours holds 500 · 2^{12/4} = 500 · 8 = 4,000 cells after 12 hours.
- label: In base e
  text: 'A(t) = A₀e^{kt} with k > 0 doubles when e^{kt} = 2, at t = [[ln 2|k]]. With k < 0 it halves when e^{kt} = [[1|2]], at t = [[ln 2|−k]]. So doubling time is [[ln 2|k]] and half-life is ln 2 ÷ |k|: a rate of 7% a year compounded continuously doubles in [[ln 2|0.07]] ≈ 9.9 years.'
```

## Common mistakes

```quarry-counter
- wrong: After 20 days with an 8-day half-life, 200 mg becomes 200 − 20 · [[200|16]] = −50 mg.
  why: Exponential decay never reaches zero, let alone a negative amount; it multiplies by the same factor in equal times.
  right: "200 · ([[1|2]])^{20/8} ≈ 35.4 mg."
- wrong: A half-life of 6 hours means everything is gone after 12 hours.
  why: After 12 hours, two half-lives, a quarter is left.
  right: A(12) = A₀ · ([[1|2]])² = [[A₀|4]].
```

## Tips

- Count half-lives: [[t|h]].
- Each half-life multiplies by [[1|2]].
- Half-life or doubling time is ln 2 ÷ |k| in base e.

## Reminders

```quarry-remind
- skill: Powers of one half
  text: '([[1|2]])ⁿ = [[1|2ⁿ]]: ([[1|2]])³ = [[1|8]].'
- skill: Solving for an exponent
  text: 'Take a logarithm of both sides and bring the exponent down: 2^{x} = 10 gives x = [[ln 10|ln 2]] ≈ 3.3219.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: whole half-lives'
  q: "80 g of a substance has a half-life of 3 hours. How much is left after 9 hours?"
  steps:
  - do: "9 hours is [[9|3]] = 3 half-lives."
    because: Each half-life takes 3 hours, and 3 hours goes into 9 hours three times.
  - do: "80 · ([[1|2]])³ = 80 · [[1|8]] = 10."
    because: Halve three times.
  a: "10 g"
  check: "80 → 40 → 20 → 10: three halvings."
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/ladder/rung-1-whole-half-lives
- title: 'Rung 2: a time from whole halvings'
  q: "500 mg of a substance has a half-life of 10 days. After how long are 62.5 mg left?"
  steps:
  - do: '[[62.5|500]] = [[1|8]] = ([[1|2]])³.'
    because: Compare what is left with the start.
  - do: 'Three half-lives: 3 · 10 = 30 days.'
    because: Each halving takes 10 days.
  a: "30 days"
  check: "500 → 250 → 125 → 62.5 in three steps of 10 days."
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/ladder/rung-2-a-time-from-whole-halvings
- title: 'Rung 3: a half-life from k'
  q: An amount follows A(t) = A₀e^{−0.0462t}, with t in years. Find its half-life to one decimal place.
  steps:
  - do: The half-life is ln 2 ÷ |k| = [[ln 2|0.0462]].
    because: Half-life from the continuous rate.
  - do: '[[ln 2|0.0462]] ≈ 15.0032, so the half-life is about 15.0 years.'
    because: Divide the full value of ln 2 by 0.0462.
  a: about 15.0 years
  check: 'e^{−0.0462 · 15.003} ≈ 0.5000: after 15.0 years half is left.'
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/ladder/rung-3-a-half-life-from-k
- title: 'Rung 4: a half-life from two readings'
  q: A sample decays exponentially from 400 units to 300 units in 5 years. Find its half-life to one decimal place.
  steps:
  - do: "300 = 400 · ([[1|2]])^{5/h}, so [[3|4]] = ([[1|2]])^{5/h}."
    because: Divide both sides by 400.
  - do: ln [[3|4]] = [[5|h]] · ln [[1|2]].
    because: Take the natural logarithm of both sides; the power rule brings [[5|h]] down.
  - do: h = [[5 · ln 0.5|ln 0.75]] ≈ [[−3.4657359|−0.2876821]] ≈ 12.0471.
    because: Solve for h; both logarithms are negative, so h is positive.
  a: about 12.0 years
  check: "400 · ([[1|2]])^{5/12.0471} ≈ 300.00."
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/ladder/rung-4-a-half-life-from-two-readings
```

## Flash cards

```quarry-flash
- q: What fraction is left after 4 half-lives?
  a: ([[1|2]])⁴ = [[1|16]].
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/flash/what-fraction-is-left-after-4
- q: A(t) = A₀e^{0.05t}. What is the doubling time?
  a: '[[ln 2|0.05]] ≈ 13.86 time units.'
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/flash/a-t-a0e-0-05t-what-is-the
- q: Does an exponentially decaying amount ever reach 0?
  a: 'No: it is multiplied by the same positive factor in each half-life, so it stays positive.'
  id: college-algebra/exponential-and-logarithmic-models/half-life-and-doubling-time/flash/does-an-exponentially-decaying-amount-ever
```
