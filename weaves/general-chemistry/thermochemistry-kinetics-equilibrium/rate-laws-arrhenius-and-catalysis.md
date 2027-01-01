---
id: "8ffd26fb-18c2-5d5e-89cf-6bfc2f8882f1"
slug: rate-laws-arrhenius-and-catalysis
title: Rate laws, Arrhenius, and catalysis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Rate laws, Arrhenius, and catalysis

## In plain words

Dancers on a crowded floor bump into each other more often than on an empty one. Molecules are like that. Most of them must collide to react, so a more concentrated mixture usually reacts faster. The **reaction rate** is how fast a concentration changes, in moles per liter per second, written M/s. A **rate law** says how the rate depends on the concentrations: rate = k[A]ᵐ[B]ⁿ. Square brackets mean molarity. The powers m and n are found by experiment, and each is called the **order** in its substance. Everything else sits in k, the **rate constant**: how hard the molecules hit, which depends on the temperature, and how hard they need to hit, which a catalyst can change.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        E: 0
      - x: 2
        E: 0
      - x: 2.5
        E: 5
      - x: 3
        E: 18.8
      - x: 3.5
        E: 37.5
      - x: 4
        E: 56.3
      - x: 4.5
        E: 70
      - x: 5
        E: 75
      - x: 5.5
        E: 67.3
      - x: 6
        E: 46.3
      - x: 6.5
        E: 17.5
      - x: 7
        E: -11.3
      - x: 7.5
        E: -32.3
      - x: 8
        E: -40
      - x: 10
        E: -40
    layer:
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Progress of the reaction
        "y":
          field: E
          type: quantitative
          title: Energy, kJ/mol
          scale:
            domain:
            - -50
            - 90
    - data:
        values:
        - x: 0
          E: 0
        - x: 2
          E: 0
        - x: 2.5
          E: 3.4
        - x: 3
          E: 12.5
        - x: 3.5
          E: 25
        - x: 4
          E: 37.5
        - x: 4.5
          E: 46.6
        - x: 5
          E: 50
        - x: 5.5
          E: 44
        - x: 6
          E: 27.5
        - x: 6.5
          E: 5
        - x: 7
          E: -17.5
        - x: 7.5
          E: -34
        - x: 8
          E: -40
        - x: 10
          E: -40
      mark:
        type: line
        strokeDash:
        - 5
        - 3
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: E
          type: quantitative
    - data:
        values:
        - x: 5
          E: 75
          label: no catalyst
        - x: 4.65
          E: 8
          label: with catalyst
        - x: 1
          E: 0
          label: reactants
        - x: 9
          E: -40
          label: products
      mark: text
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: E
          type: quantitative
        text:
          field: label
caption: The energy climb of one reaction. The solid line has no catalyst and a barrier of 75 kJ/mol. The dashed line is the path with a catalyst, with a barrier of 50 kJ/mol. The products lie 40 kJ/mol below the reactants on both paths.
```

![Energy, kJ/mol by Progress of the reaction. Solid line: from 0 at 0 level to 0 at 2, up to 75 at 5, down to −40 at 8 and level to −40 at 10. Dashed line: from 0 at 0 level to 0 at 2, up to 50 at 5, down to −40 at 8 and level to −40 at 10. Marked: no catalyst, with catalyst, reactants and products.](./assets/diagrams/rate-laws-arrhenius-and-catalysis-picture-1.svg)

## Why it works

ΔH tells you how much heat a reaction gives or takes, never how fast it goes. Speed depends on the climb in between. Before old bonds can give way to new ones, the colliding molecules must be squeezed into a strained arrangement of high energy. The energy needed to reach it is the **activation energy**, E_{a}. Only a small share of collisions bring that much and also meet at a workable angle. Warming raises the share steeply. For a barrier of 50 kJ/mol, going from 25 °C to 35 °C nearly doubles it, although the molecules move less than 2% faster.

## The rule

rate = k[A]ᵐ[B]ⁿ, with orders m and n that come from measurement, not from the balanced equation. The **Arrhenius equation** gives the rate constant: k = A e^{−E_{a}/(RT)}. Here A is a number that belongs to the reaction, not a concentration, R = 8.314 J/(mol·K), and T is in kelvins. For two temperatures, if A and E_{a} hardly change between them, ln([[k₂|k₁]]) = [[E_{a}|R]]([[1|T₁]] − [[1|T₂]]).

## How to do it

1. To find an order, pick two runs in which only one concentration changes.
2. Divide the two rates, and divide the two concentrations. The order is the power that turns the concentration ratio into the rate ratio: 3^{1} = 3, and 1.5² = 2.25.
3. Do the same for each reactant. Then put one run's numbers into the rate law and solve for k, units included.
4. For a change of temperature, write both temperatures in kelvins, put in what you know, and solve the two-temperature equation for the rest.
5. For a catalyst, change E_{a} and leave ΔH alone.

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/example
title: Orders from three runs
q: |-
  For 2 A + B → C, three runs are timed at one temperature.
  Run 1: [A] = 0.12 M, [B] = 0.20 M, starting rate 0.00144 M/s.
  Run 2: [A] = 0.36 M, [B] = 0.20 M, starting rate 0.00432 M/s.
  Run 3: [A] = 0.12 M, [B] = 0.30 M, starting rate 0.00324 M/s.
  Find the rate law and k.
visual:
  kind: value_rows
  params:
    headings:
    - '[A]'
    - '[B]'
    - Rate
    rows:
    - - "0.12"
      - "0.20"
      - "0.00144"
    - - "0.36"
      - "0.20"
      - "0.00432"
    - - "0.12"
      - "0.30"
      - "0.00324"
    focus:
    - 1
  caption: Runs 1, 2 and 3 from top to bottom. Only [A] changes from run 1 to run 2, and only [B] changes from run 1 to run 3. Concentrations in M, rates in M/s.
  given: true
steps:
- do: 'Runs 1 and 2: [A] is 3 times as large, and the rate is 0.00432 ÷ 0.00144 = 3 times as large. The order in A is 1.'
  because: '[B] stays at 0.20 M, so A alone made the difference, and 3^{1} = 3.'
- do: 'Runs 1 and 3: [B] is 1.5 times as large, and the rate is 0.00324 ÷ 0.00144 = 2.25 times as large. The order in B is 2.'
  because: '[A] stays at 0.12 M, and 1.5² = 2.25.'
- do: rate = k[A][B]², so k = [[0.00144|0.12 · 0.20²]] = [[0.00144|0.0048]] = 0.30.
  because: Run 1 supplies the numbers. Any run would do.
- do: The units of k are 1/(M²·s), written M^{−2}·s^{−1}.
  because: The rate is in M/s, and M/s divided by M · M² leaves 1/(M²·s).
a: rate = k[A][B]², with k = 0.30 M^{−2}·s^{−1}
check: 'Run 2: 0.30 · 0.36 · 0.20² = 0.00432 M/s, and run 3: 0.30 · 0.12 · 0.30² = 0.00324 M/s, both as measured.'
```

## The trap

Using the coefficients of the balanced equation as the orders. In the worked example the coefficients are 2 and 1 and the orders are 1 and 2. In 2 N₂O₅ → 4 NO₂ + O₂ the coefficient of N₂O₅ is 2, but experiments give rate = k[N₂O₅], first order.

## Other ways to see it

```quarry-ways
- label: As a mountain pass
  text: Reactants and products are two valleys joined by a pass. ΔH is the difference in height between the valleys. E_{a} is the climb from the first valley up to the pass. A catalyst opens a lower pass. The valleys stay where they are.
- label: As a doubling test
  text: 'Double one concentration and watch the rate. No change: order 0, because 2^{0} = 1. Twice as fast: order 1. Four times as fast: order 2, because 2² = 4.'
- label: As a share of collisions
  text: The factor e^{−E_{a}/(RT)} is roughly the share of collisions with enough energy. For 50 kJ/mol at 298 K it is 1.7 × 10^{−9}, about two in a billion. In a gas at 1 atm and room temperature each molecule collides billions of times a second, so even that small a share is enough for a reaction to run.
```

## Going further

```quarry-parts
- title: One reaction, one rate
  plain: In 2 N₂O₅ → 4 NO₂ + O₂, the gas NO₂ appears four times as fast as O₂. To give the whole reaction a single rate, divide the change of each substance by its coefficient, and put a minus sign in front for a reactant, because its concentration falls.
  facts:
  - In a fixed volume, with no other reaction going on, rate = −[[1|2]] · [[ Δ[N₂O₅]|Δt ]] = [[1|4]] · [[ Δ[NO₂]|Δt ]] = [[ Δ[O₂]|Δt ]].
  - While the reaction runs forward the rate is positive, although the change of a reactant is negative.
- title: Units of k
  plain: With time in seconds the rate is in M/s, so k takes whatever units make that true. The units of k tell you the overall order, which is the sum of the orders.
  facts:
  - 'Overall order 0: M/s.'
  - 'Overall order 1: 1/s, written s^{−1}.'
  - 'Overall order 2: 1/(M·s), written M^{−1}·s^{−1}.'
  - 'Overall order 3: 1/(M²·s), written M^{−2}·s^{−1}.'
- title: From one temperature to another
  plain: The two-temperature equation is the Arrhenius equation used twice. Take ln of both sides of k = A e^{−E_{a}/(RT)}, once for each temperature. Then subtract the first line from the second. The constant A is in both, so it drops out, and you never need to know it.
  facts:
  - ln k₁ = ln A − [[E_{a}|R]] · [[1|T₁]].
  - ln k₂ = ln A − [[E_{a}|R]] · [[1|T₂]].
  - 'Subtract: ln k₂ − ln k₁ = ln([[k₂|k₁]]) = [[E_{a}|R]]([[1|T₁]] − [[1|T₂]]).'
- title: What a catalyst does
  plain: 'A **catalyst** speeds a reaction up and is not used up. It takes part: one step uses it and a later step gives it back. That opens another path with a lower activation energy. The path starts and ends at the same places, so ΔH is the same, and the way back has the same lower pass.'
  facts:
  - A catalyst speeds up the forward and the reverse reaction alike, so it does not change where a reaction settles.
  - Enzymes are the catalysts of living cells. A car's catalytic converter holds solid ones, which work on gases passing over their surface.
```

## Common mistakes

```quarry-counter
- wrong: A catalyst makes a reaction give out more heat.
  why: It changes the path, not the start or the finish, and ΔH depends only on those.
  right: The same heat comes out in less time.
- wrong: From 25 °C to 50 °C the temperature doubles, so T₂ = 2T₁ in the Arrhenius equation.
  why: The equation counts from absolute zero.
  right: T₁ = 298 K and T₂ = 323 K, a rise of about 8%.
```

## Tips

- Ratios save work: units and k cancel when you divide one run by another.
- Plot ln k against 1/T. The points lie on a straight line with slope −E_{a}/R.

## Reminders

```quarry-remind
- skill: Natural logarithms
  text: 'ln and e undo each other: if ln x = −1.742, then x = e^{−1.742} = 0.175.'
- skill: Kelvins
  text: 'T in K is the temperature in °C plus 273.15: 25 °C is 298 K.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/ladder/rung-1-one-rate-gives-the-others
  title: 'Rung 1: one rate gives the others'
  q: In 2 N₂O₅ → 4 NO₂ + O₂, NO₂ appears at 0.0120 M/s. How fast does O₂ appear, and how fast does N₂O₅ disappear?
  steps:
  - do: 'Rate of the reaction: 0.0120 ÷ 4 = 0.0030 M/s.'
    because: Divide by the coefficient of NO₂.
  - do: 'O₂: 1 · 0.0030 = 0.0030 M/s. N₂O₅: 2 · 0.0030 = 0.0060 M/s.'
    because: Multiply by each substance's own coefficient.
  a: O₂ appears at 0.0030 M/s and N₂O₅ disappears at 0.0060 M/s
  check: The three speeds 0.0060, 0.0120 and 0.0030 are in the ratio 2 to 4 to 1, like the coefficients.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/ladder/rung-2-use-a-rate-law
  title: 'Rung 2: use a rate law'
  q: Use the rate law of the worked example, rate = 0.30[A][B]². Find the rate at [A] = 0.24 M and [B] = 0.40 M. By what factor has it grown since run 1, which had a rate of 0.00144 M/s?
  steps:
  - do: "0.30 · 0.24 · 0.40² = 0.01152 M/s."
    because: Only [B] is squared.
  - do: "0.01152 ÷ 0.00144 = 8."
    because: Divide by the rate of run 1.
  a: "0.01152 M/s, 8 times the rate of run 1"
  check: Both concentrations doubled, and 2^{1} · 2² = 8.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/ladder/rung-3-the-barrier-from-two-temperatures
  title: 'Rung 3: the barrier from two temperatures'
  q: A rate constant is 2.4 × 10^{−4} s^{−1} at 298 K and 1.1 × 10^{−3} s^{−1} at 318 K. Find E_{a}.
  steps:
  - do: ln([[1.1 × 10^{−3}|2.4 × 10^{−4}]]) = ln 4.583 = 1.5224.
    because: The left side of the two-temperature equation.
  - do: '[[1|298]] − [[1|318]] = 2.1105 × 10^{−4} K^{−1}.'
    because: Keep five figures here, because two close numbers are subtracted.
  - do: E_{a} = [[8.314 · 1.5224|2.1105 × 10^{−4}]] = 6.00 × 10^{4} J/mol, which is 60 kJ/mol to the two figures of the data.
    because: Multiply both sides by R and divide by the bracket. R is in joules, so the answer is too.
  a: E_{a} is about 60 kJ/mol
  check: '[[60,000|8.314]] · 2.1105 × 10^{−4} ≈ 1.523, and e^{1.523} = 4.6, the ratio of the two rate constants.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/ladder/rung-4-a-colder-day
  title: 'Rung 4: a colder day'
  q: For the reaction of rung 3, E_{a} = 60 kJ/mol and k = 2.4 × 10^{−4} s^{−1} at 298 K. Find k at 5 °C.
  steps:
  - do: "5 °C is 278 K. Take T₁ = 298 K and T₂ = 278 K."
    because: k is known at 298 K. The equation needs kelvins.
  - do: ln([[k₂|k₁]]) = [[60,000|8.314]]([[1|298]] − [[1|278]]) = 7,217 · (−2.414 × 10^{−4}) = −1.742.
    because: It is colder, so the bracket is negative and k falls.
  - do: k₂ = 2.4 × 10^{−4} · e^{−1.742} = 2.4 × 10^{−4} · 0.175 = 4.2 × 10^{−5} s^{−1}.
    because: Raising e to both sides undoes ln.
  a: k is about 4.2 × 10^{−5} s^{−1} at 5 °C
  check: "2.4 × 10^{−4} ÷ 4.2 × 10^{−5} = 5.7 times slower over 20 °C of cooling. From 298 K to 318 K it was 4.6 times faster. The two are alike, and the step at the colder end is the larger one, as the equation predicts."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/ladder/rung-5-a-lower-pass
  title: 'Rung 5: a lower pass'
  q: A catalyst lowers E_{a} from 75 kJ/mol to 50 kJ/mol, as in the picture. If the constant A, the form of the rate law and the concentrations stay the same, by what factor does the rate grow at 298 K?
  steps:
  - do: '[[k_{cat}|k]] = e^{(75,000 − 50,000)/(8.314 · 298)}.'
    because: A cancels when one rate constant is divided by the other, and the exponents subtract.
  - do: "25,000 ÷ (8.314 · 298) = 10.09, and e^{10.09} = 2.4 × 10^{4}."
    because: "8.314 · 298 = 2,478."
  a: About 24,000 times faster
  check: ln 24,000 = 10.09, and 10.09 · 2,478 = 25,000 J/mol, the drop in the barrier.
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/flash/the-rate-goes-up-9-times
  q: The rate goes up 9 times when [A] is tripled. What is the order in A?
  a: "2, because 3² = 9."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/flash/where-do-the-orders-of-a
  q: Where do the orders of a rate law come from?
  a: From experiment, not from the balanced equation.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/rate-laws-arrhenius-and-catalysis/flash/how-does-a-catalyst-raise-the
  q: How does a catalyst raise the rate?
  a: It opens another path with a lower activation energy.
```
