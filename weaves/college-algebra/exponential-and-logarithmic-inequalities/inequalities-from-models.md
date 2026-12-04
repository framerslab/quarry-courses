---
id: "82efdb95-b4dd-5482-99d9-cb7af98fe097"
slug: inequalities-from-models
title: Inequalities from models
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inequalities from models

## In plain words

Questions such as “when is the balance above $3,000?” or “how long does at least 10 kg remain?” are inequalities. Write the model, write the condition as an inequality, solve it as in the last two lessons, and then read the answer in the setting of the problem: in these models t is the time since the start, so t ≥ 0, and when a quantity changes only at each year-end and the question asks about year-ends or completed years, the answer is a set of whole numbers of years: the question says whether it wants the first of them, the last or all of them, and there may be none. It is like setting an alarm for when a cake has baked long enough: the recipe gives a boundary time, and what you want is every time from then on.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'condition: 2,000 · 1.04^{t} > 3,000'
  - 'boundary: t ≈ 10.34'
  - 'setting: whole years, so 11'
caption: From a question to an answer
```

## Why it works

A model is a function of time or of some other quantity, and a condition such as “above 3,000” compares that function with a number. Solving the inequality finds every input where the comparison holds. The setting then narrows the answer: inputs the model does not allow, such as negative times, are dropped, and an answer may have to be a whole number.

## The rule

To answer a “when” or “how long” question about a model: write the condition as an inequality, solve it with the base and sign rules of this unit, and keep only the values the setting allows.

## How to do it

1. Write the model and what each letter stands for, with its unit.
2. Write the condition as an inequality: above, below, at least or at most.
3. Solve: isolate the power or the logarithm, then compare exponents, take a logarithm, or rewrite as a power.
4. Keep only the values the setting allows, such as t ≥ 0. When only whole periods count, keep the whole numbers that satisfy the exact inequality, and take the least or the greatest of them if the question asks for it.
5. Check in the original model: the boundary value where the setting allows it, and an allowed value on each side. The exact solution set decides which whole number is the least or the greatest; checking it and its neighbor (the allowed whole number before the least, or after the greatest) confirms the reading. Where no allowed value lies on one side, as before t = 0, the domain restriction is the check on that side.

## Worked example

```quarry-example
title: How long the dye lasts
q: 'A pond is treated with 80 kg of a dye that breaks down so that A(t) = 80e^{−0.1t} kg remain t days after the treatment, for t ≥ 0. The water stays tinted while at least 10 kg remain. For how long is the water tinted? In plain words: solve 80e^{−0.1t} ≥ 10 for t ≥ 0.'
steps:
- do: e^{−0.1t} ≥ [[1|8]].
  because: Dividing both sides by the positive number 80 keeps the direction, and [[10|80]] = [[1|8]].
- do: −0.1t ≥ ln [[1|8]] = −ln 8.
  because: Both sides are positive, so taking ln keeps the order; ln (e^{−0.1t}) = −0.1t, and ln [[1|8]] = −ln 8.
- do: t ≤ [[ln 8|0.1]] ≈ [[2.0794415|0.1]] ≈ 20.79.
  because: Dividing both sides by the negative number −0.1 reverses the direction.
- do: "0 ≤ t ≤ [[ln 8|0.1]], so the water is tinted for about 20.8 days."
  because: The model starts at t = 0, so only times from 0 on count.
a: about 20.8 days
check: 'At t = [[ln 8|0.1]], 80e^{−0.1t} = 80e^{−ln 8} = [[80|8]] = 10, the boundary amount. The amount decreases as t increases, so it is at least 10 kg exactly up to that time: t = 20 gives about 10.83 kg and t = 25 gives about 6.57 kg.'
id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/example
```

## The trap

Giving the boundary and stopping. The boundary t = [[ln 1.5|ln 1.04]] ≈ 10.34 years is where the two sides are equal, and the question asks when the balance is above the level. With interest added once a year, that first happens after 11 years; rounding 10.34 down to 10 names a year when the balance, about $2,960, is still below $3,000.

## Other ways to see it

```quarry-ways
- label: Above a level
  text: A quantity that grows exponentially, a · b^{t} with a > 0 and b > 1, is above any given level from some moment on. If a balance is 2,000 · 1.04^{t} dollars after t whole years, then 2,000 · 1.04^{t} > 3,000 gives t > [[ln 1.5|ln 1.04]] ≈ 10.34, so the balance is first above $3,000 after 11 years.
- label: Below a level
  text: 'A quantity that decays exponentially toward 0, a · b^{t} with a > 0 and 0 < b < 1, falls below any positive level it starts at or above: if it equals the level at t = T, it is below the level exactly for t > T. One that starts below the level stays below it at every allowed time. If 80e^{−0.1t} kg remain after t days, then 80e^{−0.1t} ≥ 10 gives t ≤ [[ln 8|0.1]] ≈ 20.79, so at least 10 kg remain for about the first 20.79 days.'
  visual:
    kind: graph
    params:
      fn: exp
      a: 80
      b: -0.1
      xr:
      - 0
      - 30
      yr:
      - 0
      - 90
      hlines:
      - 10
      points:
      - - 20.79
        - 10
        - t ≈ 20.8
    caption: The curve y = 80e^{−0.1t} stays at or above the line y = 10 until about t = 20.8.
- label: A logarithmic scale
  text: 'Sound level in decibels is L = 10 · log ([[I|I₀]]), where I is the sound''s intensity and I₀ a fixed reference intensity. L ≥ 85 says log ([[I|I₀]]) ≥ 8.5, so [[I|I₀]] ≥ 10^{8.5}: the intensity is at least about 316 million times the reference.'
```

## Common mistakes

```quarry-counter
- wrong: "80e^{−0.1t} ≥ 10 gives t ≥ 20.79, so the water is tinted from day 20.79 on."
  why: Dividing by −0.1 reverses the direction, and a decaying amount is at or above a level before the boundary time, not after it.
  right: "0 ≤ t ≤ [[ln 8|0.1]] ≈ 20.79: tinted for about the first 20.8 days."
- wrong: The balance 2,000 · 1.04^{t} is first above $3,000 after 10 years, because 10.34 rounds to 10.
  why: After 10 years the balance is about $2,960.49, which is below $3,000; the answer has to be a whole number above 10.34.
  right: After 11 years, when the balance is about $3,078.91.
```

## Tips

- Write the condition as an inequality.
- Exponential growth: above the level after the boundary. Exponential decay: below a positive level after the boundary.
- Read the answer in the setting: t ≥ 0, whole periods.

## Reminders

```quarry-remind
- skill: Growth by a percent
  text: 'Growing 4% a year multiplies by 1.04 each year: 2,000 · 1.04^{t} after t years.'
- skill: Logarithm of a quotient
  text: 'For a > 0 and b > 0, ln a − ln b = ln ([[a|b]]): ln 14,000 − ln 10,000 = ln 1.4.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: above a level, whole years'
  q: A balance is 2,000 · 1.04^{t} dollars after t whole years, with interest added once at the end of each year. After how many years is it first above $3,000?
  steps:
  - do: "1.04^{t} > 1.5."
    because: Dividing both sides of 2,000 · 1.04^{t} > 3,000 by the positive number 2,000 keeps the direction.
  - do: t > [[ln 1.5|ln 1.04]] ≈ [[0.4054651|0.0392207]] ≈ 10.34.
    because: Taking ln keeps the order of positive numbers, and ln 1.04 is positive, so dividing by it keeps the direction.
  - do: The first whole number of years is 11.
    because: t counts whole years, and the smallest whole number above 10.34 is 11.
  a: after 11 years
  check: After 10 years the balance is 2,000 · 1.04¹⁰ ≈ 2,960.49 dollars, below 3,000. After 11 years it is 2,000 · 1.04¹¹ ≈ 3,078.91 dollars, above 3,000, and it keeps growing.
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/ladder/rung-1-above-a-level-whole-years
- title: 'Rung 2: below a level'
  q: A 500 mg sample has a half-life of 6 hours, so 500 · 0.5^{t/6} mg remain after t hours, for t ≥ 0. When are fewer than 50 mg left? Give the boundary to two decimal places.
  steps:
  - do: "0.5^{t/6} < 0.1."
    because: Dividing both sides of 500 · 0.5^{t/6} < 50 by the positive number 500 keeps the direction.
  - do: '[[t|6]] · ln 0.5 < ln 0.1.'
    because: Both sides are positive, so taking ln keeps the order, and the power rule brings [[t|6]] down.
  - do: '[[t|6]] > [[ln 0.1|ln 0.5]] ≈ 3.3219281.'
    because: ln 0.5 is negative, so dividing both sides by it reverses the direction.
  - do: t > [[6 · ln 0.1|ln 0.5]] ≈ 6 · 3.3219281 ≈ 19.93.
    because: Multiplying both sides by the positive number 6 keeps the direction.
  a: after about 19.93 hours
  check: 'At t = [[6 · ln 0.1|ln 0.5]] the exponent [[t|6]] is [[ln 0.1|ln 0.5]], and 0.5 raised to that power is 0.1, so 500 · 0.1 = 50 mg remain. The amount decreases as t increases, so it is below 50 mg exactly after that time: t = 24 gives 500 · 0.5⁴ = 31.25 mg, and t = 18 gives 500 · 0.5³ = 62.5 mg.'
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/ladder/rung-2-below-a-level
- title: 'Rung 3: a logarithmic scale'
  q: Sound level in decibels is L = 10 · log ([[I|I₀]]), with base-10 logarithm, where I₀ is a fixed positive reference intensity. For which intensities I is the level at least 85 decibels?
  steps:
  - do: log ([[I|I₀]]) ≥ 8.5.
    because: Dividing both sides of 10 · log ([[I|I₀]]) ≥ 85 by the positive number 10 keeps the direction.
  - do: '[[I|I₀]] ≥ 10^{8.5}.'
    because: The base 10 is above 1, so the logarithm is at least 8.5 exactly when its input is at least 10^{8.5}; that input is then positive, as the domain requires.
  - do: I ≥ 10^{8.5} · I₀ ≈ 316,000,000 · I₀.
    because: Multiplying both sides by the positive number I₀ keeps the direction; 10^{8.5} ≈ 316,227,766.
  a: I ≥ 10^{8.5} · I₀, about 316 million times the reference intensity
  check: 'At I = 10^{8.5} · I₀ the level is 10 · log (10^{8.5}) = 10 · 8.5 = 85 decibels. The level increases as I increases, so it is at least 85 exactly from that intensity up: I = 10⁹ · I₀ gives 90 decibels and I = 10⁸ · I₀ gives 80.'
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/ladder/rung-3-a-logarithmic-scale
- title: 'Rung 4: one model overtakes another'
  q: Town A has 10,000 people and grows 3% a year, so it has 10,000 · 1.03^{t} people after t years. Town B has 14,000 people and grows 1% a year, so it has 14,000 · 1.01^{t}. Treating t as any real number from 0 on, after how many years is Town A the larger? Give the boundary to two decimal places.
  steps:
  - do: "10,000 · 1.03^{t} > 14,000 · 1.01^{t}."
    because: Town A being larger is this comparison of the two models.
  - do: t · ln 1.03 + ln 10,000 > t · ln 1.01 + ln 14,000.
    because: Both sides are positive, so taking ln keeps the order; the logarithm of a product is the sum of the logarithms, and the power rule brings t down.
  - do: t · (ln 1.03 − ln 1.01) > ln 14,000 − ln 10,000 = ln 1.4.
    because: Collecting the terms with t on the left and the numbers on the right; a difference of logarithms is the logarithm of the quotient.
  - do: t > [[ln 1.4|ln 1.03 − ln 1.01]] ≈ [[0.3364722|0.0196085]] ≈ 17.16.
    because: ln 1.03 − ln 1.01 is positive because 1.03 is above 1.01, so dividing by it keeps the direction.
  a: after about 17.16 years
  check: The ratio of A's population to B's is [[10|14]] · ([[1.03|1.01]])^{t}, which increases with t and equals 1 at t ≈ 17.16, so A is the larger exactly after that. After 17 years A has about 16,528 people and B about 16,580; after 18 years A has about 17,024 and B about 16,746.
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/ladder/rung-4-one-model-overtakes-another
```

## Flash cards

```quarry-flash
- q: Interest is posted once a year, and the growing exponential model of the balance reaches a level at t ≈ 6.2 years. At which year-end is the posted balance first above the level?
  a: Year 7, the first whole number of years after 6.2.
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/flash/interest-is-posted-once-a-year
- q: An exponentially decaying amount equals a level at t = 12 hours. When is it below the level?
  a: For t > 12 hours.
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/flash/an-exponentially-decaying-amount-equals-a
- q: L = 10 · log ([[I|I₀]]) ≥ 60. What does that say about [[I|I₀]]?
  a: '[[I|I₀]] ≥ 10⁶.'
  id: college-algebra/exponential-and-logarithmic-inequalities/inequalities-from-models/flash/l-10-log-i-i0
```
