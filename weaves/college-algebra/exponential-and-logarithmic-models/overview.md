---
id: "1d2b7096-0de1-5742-971f-5ba35741eaa8"
slug: overview
title: Exponential and logarithmic models
version: "1.0.0"
contentType: reference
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
  lessons:
  - half-life-and-doubling-time
  - newton-s-law-of-cooling
  - logistic-growth
  - an-exponential-model-in-base-e
  - choosing-a-model-for-data
---

# Exponential and logarithmic models

## The story

Formulas earn their keep when they describe something real. This unit builds the exponential and logarithmic models used in science and finance: half-lives and doubling times, a hot drink cooling toward room temperature, a population that grows quickly and then levels off at a ceiling, the same exponential model written in base e, and how to tell from a table of data which kind of model it calls for.

## In picture-book words

```quarry-eli5
text: |-
  A ball that bounces back to half its height on every bounce: 2 m, then 1 m, then 50 cm, then 25 cm. The bounces keep coming, each half the last, and the ball never quite stops in this picture. In the picture one bounce is one step; a **half-life** is the same halving over equal stretches of time.

  Now a parking lot: cars pour in while it is empty, and the last spaces fill slowly. A **logistic** curve is one model of growth like that, growth that slows as it nears a ceiling. This unit is about recognizing which story a set of numbers tells, and writing the formula for it.
visual:
  kind: fntable
  params:
    in: bounce
    out: height (m)
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 2
    - 1
    - 0.5
    - 0.25
    - 0.125
  caption: A ball bouncing to half its height each time.
```

## The plan

```quarry-plan
know:
- 'Half-life h: A(t) = A₀ · ([[1|2]])^{t/h}; doubling time d: A(t) = A₀ · 2^{t/d}.'
- For A₀e^{kt} with A₀ > 0 and k ≠ 0, the doubling time or half-life is ln 2 ÷ |k|.
- 'Newton''s Law of Cooling: T(t) = T_{s} + (T₀ − T_{s})e^{−kt}, k > 0.'
- 'Logistic: P(t) = [[c|1 + ae^{−bt}]], ceiling c, start [[c|1 + a]], half of c at t = [[ln a|b]] when a > 1 (for a ≤ 1 it starts at or above half).'
- a · b^{t} = a · e^{kt} with k = ln b.
rebuild:
- Half-life. Count half-lives, [[t|h]], and raise [[1|2]] to that power.
- Cooling. Model the gap between the object and the room as exponential decay, then add the room back.
sheet:
- A(t) = A₀ · ([[1|2]])^{t/h}; A(t) = A₀ · 2^{t/d}; ln 2 ÷ |k|.
- T(t) = T_{s} + (T₀ − T_{s})e^{−kt}.
- P(t) = [[c|1 + ae^{−bt}]]; a = [[c|P(0)]] − 1.
- b^{t} = e^{(ln b)t}.
- 'At equally spaced x: constant differences suggest linear; a constant positive ratio other than 1 suggests exponential.'
devices:
- Count half-lives.
- Model the gap.
- c is the ceiling.
```

## Refreshers

```quarry-refresh
title: Solving an exponential equation with logarithms
plain: 'To find an unknown exponent, get the power alone on one side; it must equal a positive number, since a positive base to any power is positive, so e^{x} = −3 has no real solution. Then take a logarithm of both sides and bring the exponent down with the power rule. For a power of e, use ln, which undoes e directly. It is like opening a locked box with the one key that fits its lock: ln fits e.'
why: The logarithm of b^{x} is x log b, so taking a logarithm turns the exponent into a factor you can divide by. ln (e^{x}) = x because ln undoes e.
steps:
- 'The problem: solve 3e^{0.5t} = 24.'
- 'Divide by 3: e^{0.5t} = 8.'
- 'Take ln of both sides: 0.5t = ln 8.'
- 'Divide both sides by 0.5 to leave t alone: t = [[ln 8|0.5]] ≈ 4.1589.'
- 'Check: 3e^{0.5 · 4.1589} ≈ 3 · 8.000 = 24.'
tryit:
- q: Solve e^{2t} = 10.
  a: t = [[ln 10|2]] ≈ 1.1513.
  id: college-algebra/exponential-and-logarithmic-models/refresh/solving-an-exponential-equation-with-logarithms/try/solve-e-2t-10
- q: Solve 5 · 2^{t} = 40.
  a: "2^{t} = 8, so t = 3."
  id: college-algebra/exponential-and-logarithmic-models/refresh/solving-an-exponential-equation-with-logarithms/try/solve-5-2-t-40
counter:
- wrong: 'From 3e^{0.5t} = 24, take ln first: ln 3 · 0.5t = ln 24.'
  why: ln (3e^{0.5t}) = ln 3 + 0.5t, a sum, not a product.
  right: Divide by 3 first, or use ln 3 + 0.5t = ln 24.
tips:
- Isolate the power first.
- ln undoes e.
visual:
  kind: note
  params:
    lines:
    - "3e^{0.5t} = 24"
    - e^{0.5t} = 8
    - t = [[ln 8|0.5]] ≈ 4.159
  caption: Isolate, then take ln.
id: college-algebra/exponential-and-logarithmic-models/refresh/solving-an-exponential-equation-with-logarithms
```

```quarry-refresh
title: Growth factors and percent change
plain: 'A change of r percent per step multiplies by the factor b = 1 + [[r|100]], with r negative for a decrease: a 6% increase (r = 6) multiplies by 1.06, and a 6% decrease (r = −6) by 0.94. Repeated over t steps, the factor becomes b^{t}. Like a price tag marked up by the same percent each year, the markups multiply rather than add.'
why: Adding r percent of an amount to the amount gives the amount times (1 + [[r|100]]). Each step does that to the newest amount, so the factors multiply.
steps:
- 'The problem: $1,200 grows 5% a year for 4 years.'
- 'The factor is 1.05: each year keeps the whole amount, 100%, and adds 5%.'
- 'Four years apply the factor four times: 1,200 · 1.05⁴ ≈ 1,200 · 1.2155063 ≈ 1,458.61.'
- 'Check year by year: 1,200 · 1.05 = 1,260; 1,260 · 1.05 = 1,323; 1,323 · 1.05 = 1,389.15; 1,389.15 · 1.05 = 1,458.6075, which rounds to 1,458.61.'
tryit:
- q: What factor does a 12% decrease give?
  a: "0.88."
  id: college-algebra/exponential-and-logarithmic-models/refresh/growth-factors-and-percent-change/try/what-factor-does-a-12-decrease
- q: A factor of 1.035 means what percent change?
  a: An increase of 3.5%.
  id: college-algebra/exponential-and-logarithmic-models/refresh/growth-factors-and-percent-change/try/a-factor-of-1-035-means-what
counter:
- wrong: A 5% yearly growth for 4 years is a 20% total growth.
  why: 'The increases compound: 1.05⁴ ≈ 1.2155.'
  right: About 21.55% in all.
tips:
- The factor is 1 + [[r|100]].
- 'A decrease has a negative r: −6% gives 0.94.'
visual:
  kind: fntable
  params:
    in: year
    out: dollars
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 1200
    - 1260
    - 1323
    - 1389.15
    - 1458.61
  caption: $1,200 growing 5% a year, rounded to the cent.
id: college-algebra/exponential-and-logarithmic-models/refresh/growth-factors-and-percent-change
```

## Vocabulary

```quarry-vocab
- term: half-life
  plain: The time it takes an exponentially decaying amount to fall to half of its value.
  like: A ball that bounces back to half its height each time.
  example: With a half-life of 3 hours, 80 g becomes 40 g after 3 hours.
  visual:
    kind: fntable
    params:
      in: half-lives
      out: fraction left
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 1
      - "1/2"
      - "1/4"
      - "1/8"
    caption: Halving every half-life.
  id: college-algebra/exponential-and-logarithmic-models/term/half-life
- term: doubling time
  plain: The time it takes an exponentially growing amount to double.
  like: A stack of paper that doubles in height with every fold.
  example: At a continuous rate of 7% per year, the doubling time is [[ln 2|0.07]] ≈ 9.9 years.
  visual:
    kind: note
    params:
      lines:
      - d = [[ln 2|k]] for A₀e^{kt}, k > 0
    caption: Doubling time
  id: college-algebra/exponential-and-logarithmic-models/term/doubling-time
- term: Newton's Law of Cooling
  plain: 'T(t) = T_{s} + (T₀ − T_{s})e^{−kt}: the gap between an object''s temperature and its surroundings'' decays exponentially.'
  like: A cup of tea settling toward room temperature.
  example: 'Soup at 90 °C in a 20 °C room: T(t) = 20 + 70e^{−kt}.'
  visual:
    kind: graph
    params:
      fn: exp
      a: 70
      b: -0.0336
      k: 20
      xr:
      - 0
      - 120
      yr:
      - 0
      - 100
      marks:
      - asymptotes
    caption: T(t) = 20 + 70e^{−0.0336t} levels off at 20.
  id: college-algebra/exponential-and-logarithmic-models/term/newton-s-law-of-cooling
- term: carrying capacity
  plain: The ceiling c that a logistic model approaches as time goes on.
  like: The number of spaces in a parking lot.
  example: P(t) = [[4,000|1 + 19e^{−0.6t}]] has carrying capacity 4,000.
  visual:
    kind: note
    params:
      lines:
      - 'c: the carrying capacity'
    caption: P(t) = [[c|1 + ae^{−bt}]]
  id: college-algebra/exponential-and-logarithmic-models/term/carrying-capacity
- term: logistic model
  plain: 'P(t) = [[c|1 + ae^{−bt}]] with c, a, b > 0: growth that levels off at c; when it starts far below c (a much larger than 1) it begins nearly exponential.'
  like: 'A rumor spreading through a school: slowly, then fast, then hardly at all once nearly everyone has heard.'
  example: P(t) = [[600|1 + 5e^{−0.4t}]] starts at 100 and approaches 600.
  visual:
    kind: fntable
    params:
      in: t
      out: P(t)
      x:
      - 0
      - 4
      - 8
      - 12
      "y":
      - 100
      - 299
      - 498
      - 576
    caption: An S-curve, rounded.
  id: college-algebra/exponential-and-logarithmic-models/term/logistic-model
- term: continuous rate
  plain: 'The k in A₀e^{kt}: k = ln b for the factor b per unit of time; positive for growth, negative for decay.'
  like: The same price quoted in another currency.
  example: "1.08^{t} ≈ e^{0.0770t}, a continuous rate of about 7.70%."
  visual:
    kind: note
    params:
      lines:
      - b = 1.08 gives k ≈ 0.0770
    caption: k = ln b
  id: college-algebra/exponential-and-logarithmic-models/term/continuous-rate
```
