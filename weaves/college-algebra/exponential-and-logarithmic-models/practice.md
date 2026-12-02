---
id: ef0ad2aa-dcbc-5ef1-8a0b-2a3a6663dcad
slug: practice
title: 'Exponential and logarithmic models: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-models
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exponential and logarithmic models: practice

## Worked examples

```quarry-examples
- title: Doubling a population
  q: 'A town of 12,000 grows at a continuous rate of 2.5% a year: P(t) = 12,000e^{0.025t}. When will it reach 24,000, and when 30,000? In plain words: the first is one doubling time; the second needs ln.'
  steps:
  - do: The doubling time is [[ln 2|0.025]] ≈ 27.73 years.
    because: Doubling time from the continuous rate.
  - do: "30,000 = 12,000e^{0.025t} gives e^{0.025t} = 2.5."
    because: Divide by 12,000.
  - do: t = [[ln 2.5|0.025]] ≈ [[0.9162907|0.025]] ≈ 36.65 years.
    because: Take ln and divide.
  a: about 27.7 years and about 36.7 years
  check: At the doubling time, 12,000e^{0.025 · [[ln 2|0.025]]} = 12,000e^{ln 2} = 24,000; and 12,000e^{0.025 · 36.6516} ≈ 30,000.
  id: college-algebra/exponential-and-logarithmic-models/example/doubling-a-population
- title: Which model, and a prediction
  q: 'A mold colony is weighed every hour: 150, 225, 337.5, 506.25 mg at t = 0, 1, 2, 3. Choose a model and predict the mass at t = 5. In plain words: test the ratios, then extend.'
  steps:
  - do: 'Ratios: [[225|150]] = 1.5, [[337.5|225]] = 1.5, [[506.25|337.5]] = 1.5.'
    because: Constant ratios at equal steps.
  - do: M(t) = 150 · 1.5^{t}.
    because: Exponential, start 150, factor 1.5.
  - do: M(5) = 150 · 1.5⁵ = 150 · 7.59375 ≈ 1,139.
    because: Extend two more hours.
  a: exponential; about 1,139 mg
  check: "150 · 1.5^{t} at t = 0, 1, 2, 3 gives 150, 225, 337.5, 506.25, the data; and 506.25 · 1.5 · 1.5 = 1,139.0625 = 150 · 1.5⁵."
  id: college-algebra/exponential-and-logarithmic-models/example/which-model-and-a-prediction
```

## Traps

```quarry-traps
- Multiplying the time by [[1|2]] instead of raising [[1|2]] to the number of half-lives.
- Using T₀ in place of the gap T₀ − T_{s} in Newton's Law of Cooling.
- Letting a logistic model pass its carrying capacity.
- 'Mixing up the two kinds of rate: an effective change of r percent per unit of time (r > −100) has k = ln (1 + [[r|100]]); only a continuous rate of r percent has k = [[r|100]].'
- Calling data exponential without testing for a constant ratio at equal x-steps.
```

## Quick checks

```quarry-quick
- q: A substance has a half-life of 5 days. What fraction is left after 15 days?
  a: ([[1|2]])³ = [[1|8]].
  id: college-algebra/exponential-and-logarithmic-models/quick/a-substance-has-a-half-life-of
- q: What is the doubling time of A₀e^{0.04t}?
  a: '[[ln 2|0.04]] ≈ 17.33.'
  id: college-algebra/exponential-and-logarithmic-models/quick/what-is-the-doubling-time-of
- q: Tea at 85 °C cools in a 20 °C room. Write T(t) with an unknown k.
  a: T(t) = 20 + 65e^{−kt}.
  id: college-algebra/exponential-and-logarithmic-models/quick/tea-at-85-c-cools-in
- q: What is the carrying capacity of P(t) = [[2,500|1 + 9e^{−0.5t}]]?
  a: "2,500."
  id: college-algebra/exponential-and-logarithmic-models/quick/what-is-the-carrying-capacity-of
- q: What is P(0) for P(t) = [[2,500|1 + 9e^{−0.5t}]]?
  a: '[[2,500|10]] = 250.'
  id: college-algebra/exponential-and-logarithmic-models/quick/what-is-p-0-for-p-t
- q: Write 6 · 1.1^{t} in base e.
  a: "6e^{(ln 1.1)t} ≈ 6e^{0.0953t}."
  id: college-algebra/exponential-and-logarithmic-models/quick/write-6-1-1-t-in-base
- q: y = 7, 14, 28, 56 at x = 0, 1, 2, 3. Which model?
  a: 'Exponential: y = 7 · 2^{x}.'
  id: college-algebra/exponential-and-logarithmic-models/quick/y-7-14-28-56
```
