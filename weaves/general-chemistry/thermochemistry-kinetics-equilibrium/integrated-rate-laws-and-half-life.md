---
id: bdddd863-0231-5528-ae16-ec80e2a1a893
slug: integrated-rate-laws-and-half-life
title: Integrated rate laws and half-life
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Integrated rate laws and half-life

## In plain words

A candle that burns 2 cm an hour loses the same length every hour. A ball that bounces back to half its height each time loses the same share at every bounce. Reactions can fade in either way, and some slow down even more than the ball. An **integrated rate law** tells you how much reactant is left after a given time. In a zero-order reaction the same amount goes every second, like the candle. In a first-order reaction the same share goes every second, like the ball. The time in which half of a reactant is used up is its **half-life**, t_{1/2}. In a first-order reaction each half-life is as long as the one before: 100% becomes 50%, then 25%, then 12.5%.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - t: 0
        p: 100
      - t: 2
        p: 84.1
      - t: 4
        p: 70.7
      - t: 6
        p: 59.5
      - t: 8
        p: 50
      - t: 10
        p: 42
      - t: 12
        p: 35.4
      - t: 14
        p: 29.7
      - t: 16
        p: 25
      - t: 18
        p: 21
      - t: 20
        p: 17.7
      - t: 22
        p: 14.9
      - t: 24
        p: 12.5
      - t: 28
        p: 8.8
      - t: 32
        p: 6.25
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time, hours
        "y":
          field: p
          type: quantitative
          title: Percent left
          scale:
            domain:
            - 0
            - 108
    - data:
        values:
        - t: 0
          p: 100
        - t: 8
          p: 50
        - t: 16
          p: 25
        - t: 24
          p: 12.5
        - t: 32
          p: 6.25
      mark: point
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: p
          type: quantitative
    - data:
        values:
        - t: 10.5
          p: 50
          label: "50%"
        - t: 18.5
          p: 25
          label: "25%"
        - t: 26.5
          p: 12.5
          label: "12.5%"
      mark: text
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: p
          type: quantitative
        text:
          field: label
caption: A first-order reaction with a half-life of 8 hours. The amount left is 50% at 8 hours, 25% at 16, 12.5% at 24 and 6.25% at 32.
```

![Percent left by Time, hours. From 100 at 0 down to 6.25 at 32. 100 at 0, 50 at 8, 25 at 16, 12.5 at 24 and 6.25 at 32. Marked: 50%, 25% and 12.5%.](./assets/diagrams/integrated-rate-laws-and-half-life-picture-1.svg)

## Why it works

A rate law gives the rate at this moment. Except in zero order, the rate changes as the reactant is used up, so you cannot multiply one rate by the whole time. Adding up all the tiny changes, which is what integrating means, gives one equation for each order. For first order the sum brings in the natural logarithm. The half-life follows: write [[1|2]][A]₀ for [A], and ln([[1|2]]) = −kt gives t = [[ln 2|k]]. The starting amount has dropped out. With the rate law k[A]², half the concentration means a quarter of the rate, so every halving takes twice as long as the last.

## The rule

For A → products, [A]₀ is the concentration at the start and [A] the concentration after a time t, falling at the rate k[A]ⁿ. Zero order: [A] = [A]₀ − kt. First order: ln[A] = ln[A]₀ − kt, which is the same as [A] = [A]₀ e^{−kt}. Second order: [[1|[A] ]] = [[1|[A]₀ ]] + kt.

## How to do it

1. Find the order: from the problem, from the units of k, or from data.
2. From data taken at equal time steps, make a row for [A], one for ln[A] and one for 1/[A]. The row that changes by equal steps names the order: zero, first or second.
3. The size of the step divided by the time between readings is k.
4. Put the numbers into that order's equation and solve for what is missing.
5. For a whole number of first-order half-lives, skip the equation and halve again and again.

## Table

```quarry-table
head:
- Order
- Straight-line plot
- Slope
- Half-life
- Units of k
rows:
- - "0"
  - '[A] against t'
  - −k
  - '[[ [A]₀|2k]]'
  - M/s
- - "1"
  - ln[A] against t
  - −k
  - '[[ln 2|k]] ≈ [[0.693|k]]'
  - s^{−1}
- - "2"
  - "1/[A] against t"
  - +k
  - '[[1|k[A]₀ ]]'
  - M^{−1}·s^{−1}
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/example
title: A dye that fades
q: A dye fades in a first-order reaction with k = 0.0150 min^{−1}. The solution starts at 0.0640 M. What is the concentration after 2 hours, and when is 10% of the dye left?
steps:
- do: '[A] = 0.0640 · e^{−0.0150 · 120} = 0.0640 · e^{−1.80}.'
  because: First order. k is per minute, so 2 hours must be 120 minutes.
- do: e^{−1.80} = 0.165, so [A] = 0.0106 M.
  because: "0.0640 · 0.1653 = 0.0106."
- do: "10% left means [[ [A]|[A]₀ ]] = 0.10, so ln 0.10 = −0.0150 t."
  because: Only the ratio matters, so the starting concentration is not needed.
- do: t = [[2.303|0.0150]] = 154 min.
  because: ln 0.10 = −2.303, and the minus signs cancel.
a: "0.0106 M after 2 hours, and 10% left after 154 minutes"
check: The half-life is 0.693 ÷ 0.0150 = 46.2 min. Three half-lives, 139 min, leave 12.5%, so 10% a little later fits. And 120 min is 2.60 half-lives, which leaves (0.5)^{2.60} = 0.165.
```

## The trap

Using t_{1/2} = 0.693/k for every reaction. It holds for first order only. For the other orders the half-life changes as the reactant runs down.

## Other ways to see it

```quarry-ways
- label: As three runners who tire
  text: Three runners go on while the reactant runs down. The zero-order runner keeps one speed to the end. The first-order runner halves the speed when half the reactant is gone. The second-order runner drops to a quarter of the speed at the same point, because half times half is a quarter.
- label: With numbers
  text: Start at 0.80 M with a first half-life of 10 s. After 10 s all three orders are at 0.40 M. The zero-order reaction is finished at 20 s. The first-order one is at 0.20 M at 20 s. The second-order one needs until 30 s to reach 0.20 M, because its second half-life is 20 s.
```

## Common mistakes

```quarry-counter
- wrong: After two half-lives a first-order reaction is finished.
  why: The second half-life takes half of what is left, not the other half of the start.
  right: After two half-lives 25% is left, and after three 12.5%.
- wrong: A second-order reaction has 1/[A] falling along a line of slope −k.
  why: As [A] gets smaller, 1/[A] gets larger.
  right: "1/[A] rises along a line of slope +k."
```

## Tips

- Keep the time in the unit k uses: minutes with min^{−1}, seconds with s^{−1}.
- Check a first-order answer by counting half-lives and seeing which two halvings it falls between.

## Reminders

```quarry-remind
- skill: Natural logarithms
  text: ln(a/b) = ln a − ln b, ln 2 = 0.693 and ln([[1|2]]) = −0.693.
- skill: Orders
  text: 'Zero order: the rate ignores [A]. First: the rate follows [A]. Second: the rate follows [A]².'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/ladder/rung-1-count-half-lives
  title: 'Rung 1: count half-lives'
  q: A first-order reaction has k = 0.0866 per hour. What is its half-life, and what share of the reactant is left after 24 hours?
  steps:
  - do: t_{1/2} = [[0.693|0.0866]] = 8.00 hours.
    because: 'First order: the half-life is ln 2 over k.'
  - do: "24 hours is 3 half-lives: 100%, 50%, 25%, 12.5%."
    because: Each half-life leaves half of what was there.
  a: "8.00 hours, and 12.5% left"
  check: e^{−0.0866 · 24} = e^{−2.078} = 0.125.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/ladder/rung-2-a-steady-loss
  title: 'Rung 2: a steady loss'
  q: A zero-order reaction has k = 0.015 M/s and starts at 0.90 M. What is left after 40 s, and when does the reactant run out?
  steps:
  - do: '[A] = 0.90 − 0.015 · 40 = 0.30 M.'
    because: The same 0.015 M goes every second.
  - do: "0 = 0.90 − 0.015 t, so t = 60 s."
    because: It runs out when [A] reaches 0.
  a: "0.30 M after 40 s, and none after 60 s"
  check: The half-life is 0.90 ÷ (2 · 0.015) = 30 s, half of the 60 s it takes to run out.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/ladder/rung-3-half-lives-that-grow
  title: 'Rung 3: half-lives that grow'
  q: A substance A disappears at the rate k[A]², with k = 0.250 M^{−1}·s^{−1} and starts at 0.400 M. Find [A] after 30.0 s, and its first two half-lives.
  steps:
  - do: '[[1|[A] ]] = [[1|0.400]] + 0.250 · 30.0 = 2.50 + 7.50 = 10.0.'
    because: The second-order equation works with 1/[A].
  - do: '[A] = [[1|10.0]] = 0.100 M.'
    because: Turn the fraction over at the end.
  - do: 'First half-life: [[1|0.250 · 0.400]] = 10.0 s. Second: [[1|0.250 · 0.200]] = 20.0 s.'
    because: The second one starts from 0.200 M.
  a: "0.100 M after 30.0 s; half-lives of 10.0 s and 20.0 s"
  check: "0.400 M falls to 0.200 M in 10.0 s and to 0.100 M in 20.0 s more, 30.0 s in all."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/ladder/rung-4-the-order-from-data
  title: 'Rung 4: the order from data'
  q: 'A reactant is measured every 20 s, starting at 0 s: 0.500 M, 0.333 M, 0.250 M, 0.200 M. Find the order and k.'
  visual:
    kind: fntable
    params:
      in: t, s
      out: '[A], M'
      x:
      - 0
      - 20
      - 40
      - 60
      "y":
      - "0.500"
      - "0.333"
      - "0.250"
      - "0.200"
    caption: 'The concentration at 0, 20, 40 and 60 s: 0.500, 0.333, 0.250 and 0.200 M.'
    given: true
  steps:
  - do: '[A] falls by 0.167, 0.083 and 0.050. Not zero order.'
    because: Zero order needs equal steps in [A].
  - do: ln[A] is −0.693, −1.100, −1.386, −1.609. The steps are −0.41, −0.29 and −0.22. Not first order.
    because: First order needs equal steps in ln[A].
  - do: "1/[A] is 2.00, 3.00, 4.00, 5.00. The steps are equal, so the reaction is second order."
    because: Second order needs equal steps in 1/[A].
  - do: k = [[1.00|20]] = 0.050 M^{−1}·s^{−1}.
    because: "1/[A] rises by 1.00 every 20 s, and the slope is k."
  a: Second order, k = 0.050 M^{−1}·s^{−1}
  check: 'At 60 s: 2.00 + 0.050 · 60 = 5.00, and 1 ÷ 5.00 = 0.200 M, as measured.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/flash/which-order-has-a-half-life-that
  q: Which order has a half-life that never changes?
  a: 'First order: t_{1/2} = 0.693/k.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/flash/1-a-against-time-is-a-straight
  q: "1/[A] against time is a straight line. Which order?"
  a: Second, and the slope is +k.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/integrated-rate-laws-and-half-life/flash/what-share-of-a-first-order-reactant
  q: What share of a first-order reactant is left after 4 half-lives?
  a: "6.25%, because 100 → 50 → 25 → 12.5 → 6.25."
```
