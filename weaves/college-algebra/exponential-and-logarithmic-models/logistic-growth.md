---
id: "09df6dd9-f43a-59aa-accd-f8713c528528"
slug: logistic-growth
title: Logistic growth
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Logistic growth

## In plain words

A real population cannot keep growing exponentially forever: a pond holds only so many fish, a town only so many people who can hear a rumor. **Logistic growth** slows as it nears a ceiling, the **carrying capacity** c, and when it starts far below that ceiling it begins almost exponentially, tracing an S-shaped curve. The model is P(t) = [[c|1 + ae^{−bt}]] with c, a and b positive. It is like a rumor in a school: few people know it at first, so it spreads slowly; it spreads fastest when many know it and many have not heard it; and it slows as fewer people are left to hear it.

## Picture

```quarry-visual
kind: fntable
params:
  in: t
  out: P(t)
  x:
  - 0
  - 2
  - 4
  - 6
  - 8
  - 12
  "y":
  - 100
  - 185
  - 299
  - 413
  - 498
  - 576
caption: 'An S-curve: P(t) = 600 ÷ (1 + 5e^{−0.4t}), rounded.'
```

![A table of the inputs t and the outputs P(t): 0 gives 100, 2 gives 185, 4 gives 299, 6 gives 413, 8 gives 498 and 12 gives 576.](./assets/diagrams/logistic-growth-picture-1.svg)

## Why it works

While ae^{−bt} is large compared with 1, which happens early on when a is large, P(t) ≈ [[c|a]]e^{bt}, which grows exponentially. As t grows, ae^{−bt} shrinks toward 0, the denominator shrinks toward 1, and P(t) approaches c from below.

## The rule

P(t) = [[c|1 + ae^{−bt}]] with c, a, b > 0: P(0) = [[c|1 + a]], P(t) → c as t grows, and P(t) = [[c|2]] at t = [[ln a|b]], a time after the start when a > 1; when a ≤ 1 the model starts at or above half its capacity and its growth only slows.

## How to do it

1. Read c, the carrying capacity, from the top of the fraction.
2. Find a from the start: a = [[c|P(0)]] − 1.
3. To find P at a time, substitute and compute.
4. To find the time P reaches a value, first check it can be reached (for t ≥ 0, from P(0) up to but not including c), then solve for e^{−bt} and take ln.

## Worked example

```quarry-example
title: Fish in a pond
q: 'A pond can hold 4,000 fish. It is stocked with 200, and the population follows P(t) = [[4,000|1 + 19e^{−0.6t}]] with t in years. How many fish are there after 3 years, and when does the pond hold 2,000? In plain words: substitute t = 3, then solve P(t) = 2,000.'
steps:
- do: P(3) = [[4,000|1 + 19e^{−1.8}]].
  because: "0.6 · 3 = 1.8."
- do: "19e^{−1.8} ≈ 3.1406789, so P(3) ≈ [[4,000|4.1406789]] ≈ 966."
  because: The denominator is 1 + 3.1406789 = 4.1406789, and 4,000 ÷ 4.1406789 ≈ 966.03, which rounds to 966 whole fish.
- do: "2,000 = [[4,000|1 + 19e^{−0.6t}]] gives 1 + 19e^{−0.6t} = 2, so e^{−0.6t} = [[1|19]] and t = [[ln 19|0.6]] ≈ 4.91."
  because: Cross-multiply, isolate the power of e, and take ln.
a: about 966 fish; about 4.9 years
check: 'At t = 3: 19e^{−1.8} ≈ 3.1406789, and [[4,000|4.1406789]] ≈ 966.03. At t = [[ln 19|0.6]]: 19e^{−ln 19} = 1, so P = [[4,000|2]] = 2,000.'
id: college-algebra/exponential-and-logarithmic-models/logistic-growth/example
```

## The trap

Letting a logistic model grow past its capacity. P(t) stays below c for every t when it starts below c: a pond that holds 4,000 fish never holds 4,500 in this model.

## Other ways to see it

```quarry-ways
- label: Reading the parts
  text: At t = 0, P(0) = [[c|1 + a]], so a = [[c|P(0)]] − 1. As t grows, e^{−bt} shrinks toward 0 and P(t) rises toward c. The constant b sets how fast.
- label: As a table
  text: 'A pond that holds 4,000 fish, stocked with 200: P(t) = [[4,000|1 + 19e^{−0.6t}]]. The count climbs fastest near 2,000, half the capacity, and then levels off.'
  visual:
    kind: fntable
    params:
      in: year
      out: fish
      x:
      - 0
      - 2
      - 4
      - 6
      - 8
      - 10
      "y":
      - 200
      - 595
      - 1469
      - 2633
      - 3459
      - 3820
    caption: Fish in the pond by year, P(t) = 4,000 ÷ (1 + 19e^{−0.6t}), rounded.
- label: The middle of the S
  text: 'P(t) is half of c when ae^{−bt} = 1, at t = [[ln a|b]]. New growth needs both members to produce it and room to grow into, so a population P with room c − P left grows at a rate proportional to P(c − P). Two numbers with the fixed sum c have the largest product when they are equal, so the growth is fastest when P = [[c|2]]. For t ≥ 0 that moment comes at t = [[ln a|b]] when the model starts below half of c (a > 1): the growth speeds up before it and slows down after it. When a ≤ 1 the model starts at or above half of c, so for t ≥ 0 its growth is fastest at the start, t = 0, and slows from there.'
```

## Common mistakes

```quarry-counter
- wrong: With P(t) = [[600|1 + 5e^{−0.4t}]], P(20) is about 1,800, since the growth keeps going.
  why: The denominator 1 + 5e^{−8} is barely above 1, so P(20) ≈ 599.
  right: P(20) ≈ 599, slightly below the capacity 600.
- wrong: In P(t) = [[c|1 + ae^{−bt}]], the starting value is c.
  why: At t = 0 the denominator is 1 + a.
  right: P(0) = [[c|1 + a]].
```

## Tips

- c is the ceiling.
- a = [[c|P(0)]] − 1.
- Fastest growth at half the ceiling, for a model that starts below half of it.

## Reminders

```quarry-remind
- skill: Clearing a denominator
  text: "300 = [[600|D]] means 300D = 600, so D = 2."
- skill: e to a large negative power
  text: 'e^{−8} ≈ 0.000335: small, but still positive.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: read the model'
  q: For P(t) = [[600|1 + 5e^{−0.4t}]], find the carrying capacity and P(0).
  steps:
  - do: 'The carrying capacity is the top: 600.'
    because: As t grows, P(t) approaches c.
  - do: P(0) = [[600|1 + 5]] = 100.
    because: e⁰ = 1.
  a: "600 and 100"
  check: As t grows, 5e^{−0.4t} shrinks toward 0, so the denominator approaches 1 and P(t) approaches 600; and a = [[600|100]] − 1 = 5 matches the model.
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/ladder/rung-1-read-the-model
- title: 'Rung 2: a value'
  q: For P(t) = [[600|1 + 5e^{−0.4t}]], find P(5) to the nearest whole number.
  steps:
  - do: P(5) = [[600|1 + 5e^{−2}]].
    because: "0.4 · 5 = 2."
  - do: "5e^{−2} ≈ 0.6766764, so P(5) ≈ [[600|1.6766764]] ≈ 358."
    because: Divide and round.
  a: about 358
  check: "1 + 5e^{−2} ≈ 1.6766764, and 600 ÷ 1.6766764 ≈ 357.85."
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/ladder/rung-2-a-value
- title: 'Rung 3: the time to a value'
  q: For P(t) = [[600|1 + 5e^{−0.4t}]], when does P reach 300?
  steps:
  - do: "300 = [[600|1 + 5e^{−0.4t}]] gives 1 + 5e^{−0.4t} = 2."
    because: Multiply both sides by the denominator and divide by 300.
  - do: e^{−0.4t} = 0.2, so t = [[ln 5|0.4]] ≈ 4.02.
    because: Isolate the power of e and take ln.
  a: about 4.02
  check: 'It is the middle of the S: t = [[ln a|b]] = [[ln 5|0.4]], where P = [[600|2]].'
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/ladder/rung-3-the-time-to-a-value
- title: 'Rung 4: build the model'
  q: A new app has 1,500 possible users in a club. 50 use it at the start and 150 after 2 weeks. Find a and b for P(t) = [[1,500|1 + ae^{−bt}]].
  steps:
  - do: a = [[1,500|50]] − 1 = 29.
    because: From P(0) = 50.
  - do: "150 = [[1,500|1 + 29e^{−2b}]] gives 1 + 29e^{−2b} = 10, so e^{−2b} = [[9|29]]."
    because: Use the 2-week reading.
  - do: b = [[ln (29 ÷ 9)|2]] ≈ 0.5850.
    because: Take ln and divide by −2.
  a: a = 29, b ≈ 0.585
  check: 'At t = 0: [[1,500|1 + 29]] = 50. With b = [[ln (29 ÷ 9)|2]], −2b = −ln [[29|9]] = ln [[9|29]], so e^{−2b} = [[9|29]]; then at t = 2, 1 + 29 · [[9|29]] = 10 and [[1,500|10]] = 150.'
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/ladder/rung-4-build-the-model
```

## Flash cards

```quarry-flash
- q: What is the carrying capacity of P(t) = [[900|1 + 8e^{−0.3t}]]?
  a: "900."
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/flash/what-is-the-carrying-capacity-of
- q: What is P(0) for P(t) = [[900|1 + 8e^{−0.3t}]]?
  a: '[[900|9]] = 100.'
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/flash/what-is-p-0-for-p-t
- q: When is a logistic population growing fastest?
  a: 'For t ≥ 0: at half the carrying capacity, t = [[ln a|b]], when the model starts below half (a > 1); when a ≤ 1 its growth is fastest at the start, t = 0, and slows from there.'
  id: college-algebra/exponential-and-logarithmic-models/logistic-growth/flash/when-is-a-logistic-population-growing
```
