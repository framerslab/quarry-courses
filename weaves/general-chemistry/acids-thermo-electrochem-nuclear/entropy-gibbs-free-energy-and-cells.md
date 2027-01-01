---
id: "86bbf920-6a74-5197-a04c-bd34412ef8bb"
slug: entropy-gibbs-free-energy-and-cells
title: Entropy, Gibbs energy, and which way a change goes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Entropy, Gibbs energy, and which way a change goes

## In plain words

Ice melts in a warm room and never freezes back there. A change that can go on by itself, with nothing pushing it from outside, is called **spontaneous**. What decides? One part is energy: giving out heat helps a change along. The other part is **entropy**, S, which measures how many ways the particles and their energy can be arranged. Shuffle a deck and it ends up mixed, because there are vastly more mixed orders than sorted ones. Matter does the same, and the hotter it is, the more entropy counts. **Gibbs free energy**, G, puts both parts into one number. If ΔG is negative, the change goes forward by itself.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: ΔG of melting ice (kJ/mol)
    data:
      values:
      - t: -20
        g: 0.44
      - t: 0
        g: 0
      - t: 20
        g: -0.44
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Temperature (°C)
          scale:
            domain:
            - -20
            - 20
        "y":
          field: g
          type: quantitative
          title: ΔG
          scale:
            domain:
            - -0.6
            - 0.6
    - data:
        values:
        - g: 0
      mark:
        type: rule
        strokeDash:
        - 4
        - 3
      encoding:
        "y":
          field: g
          type: quantitative
    - data:
        values:
        - t: 0
          g: 0
      mark: point
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: g
          type: quantitative
    - data:
        values:
        - t: -9
          g: 0.35
          l: ice stays ice
        - t: 9
          g: -0.5
          l: ice melts
      mark: text
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: g
          type: quantitative
        text:
          field: l
caption: 'ΔG for ice turning to water at normal pressure, estimated with one ΔH and one ΔS throughout: +0.44 kJ/mol at −20 °C, zero at 0 °C and −0.44 kJ/mol at 20 °C. Above the dashed line ice stays ice. Below it, ice melts.'
```

![ΔG of melting ice (kJ/mol). ΔG by Temperature (°C). 0.44 at −20, 0 at 0 and −0.44 at 20. A dashed line at 0. Marked: ice stays ice and ice melts.](./assets/diagrams/entropy-gibbs-free-energy-and-cells-picture-1.svg)

## Why it works

The second law of thermodynamics says that a change goes by itself only if the entropy of everything together rises: ΔS_{system} + ΔS_{surroundings} > 0. The surroundings gain entropy when they take in heat, and at constant temperature and pressure, when the only work is pushing back the air, that gain is −ΔH ÷ T. So ΔS − [[ΔH|T]] has to be positive. Multiply by −T, which flips the inequality, and you have ΔH − TΔS < 0. So ΔG is −T times the total change in entropy: it states the second law with quantities of the reaction alone.

## The rule

At constant temperature and pressure ΔG = ΔH − TΔS, with T in kelvins, counted for each mole of reaction in the mixture as it stands. ΔG < 0: the change is spontaneous. ΔG = 0: it is at equilibrium. ΔG > 0: the reverse change is spontaneous. A ° marks the standard state, each gas at 1 bar and each dissolved substance at 1 M, both taken as ideal. Then ΔG° = −RT ln K, with R = 8.314 J/(mol·K). In any other mixture ΔG = ΔG° + RT ln Q, where Q is the reaction quotient.

## How to do it

1. Guess the sign of ΔS first. Solid to liquid to gas raises it, and making more moles of gas usually does.
2. From a table, ΔS° is the sum of S° for the products minus the sum for the reactants, each times its coefficient. An element has an S° above zero, although the enthalpy of formation ΔH_{f}° of its reference form is zero.
3. Divide ΔS° by 1,000 to turn J/K into kJ/K, so that it matches ΔH°.
4. Work out ΔG = ΔH − TΔS, or set it to zero and solve T = [[ΔH|ΔS]] for the temperature where the change turns around. There is such a temperature only when ΔH and ΔS have the same sign, and the answer takes both as unchanged by temperature.
5. For the equilibrium constant, use ln K = −[[ΔG°|RT]] with ΔG° in joules, and raise e to that power.

## Table

```quarry-table
head:
- ΔH
- ΔS
- When is ΔG negative, if ΔH and ΔS stay the same?
rows:
- - negative
  - positive
  - at every temperature
- - negative
  - negative
  - below T = ΔH ÷ ΔS
- - positive
  - positive
  - above T = ΔH ÷ ΔS
- - positive
  - negative
  - at no temperature
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/example
title: Making chlorine from hydrogen chloride
q: Factories recover chlorine by the reaction 4 HCl(g) + O₂(g) → 2 Cl₂(g) + 2 H₂O(g). Use the values in the picture to find ΔH°, ΔS° and ΔG° at 298 K, and the temperature at which the reaction stops being spontaneous under standard conditions.
visual:
  kind: value_rows
  params:
    headings:
    - Gas
    - ΔHf°
    - S°
    rows:
    - - HCl
      - −92.3
      - "186.9"
    - - O₂
      - "0"
      - "205.2"
    - - Cl₂
      - "0"
      - "223.1"
    - - H₂O
      - −241.8
      - "188.8"
    focus: []
  caption: ΔH_{f}° in kJ/mol and S° in J/(mol·K), at 25 °C.
steps:
- do: ΔH° = 2(−241.8) − 4(−92.3) = −483.6 + 369.2 = −114.4 kJ.
  because: Products minus reactants. O₂ and Cl₂ are elements in their reference forms, so their ΔH_{f}° is zero.
- do: ΔS° = 2(223.1) + 2(188.8) − 4(186.9) − 205.2 = −129.0 J/K, or −0.1290 kJ/K.
  because: Products minus reactants again, and here the elements count.
- do: ΔG° = −114.4 − 298(−0.1290) = −114.4 + 38.4 = −76.0 kJ.
  because: Both terms are in kJ.
- do: T = [[−114.4|−0.1290]] = 887 K.
  because: ΔG° = 0 where ΔH° = TΔS°. This takes ΔH° and ΔS° as the same at every temperature, which is a fair approximation.
a: |-
  ΔH° = −114.4 kJ
  ΔS° = −129.0 J/K
  ΔG° = −76.0 kJ at 298 K
  spontaneous below about 887 K
check: Five moles of gas become four, so a negative ΔS° is what you expect. Both ΔH° and ΔS° are negative, so the low-temperature side must be the spontaneous one. At 887 K, −114.4 + 887(0.1290) = 0.0 kJ.
```

## The trap

Putting ΔH in kilojoules and ΔS in joules into the same line. With +43.5 kJ and +124 J/K at 298 K you would get about −36,900 in place of +6.5 kJ, and the wrong verdict with it.

## Other ways to see it

```quarry-ways
- label: As two votes
  text: 'Enthalpy votes for giving out heat. Entropy votes for spreading out. Temperature is the volume knob on the second vote: TΔS is small in the cold and large in the heat. When the two disagree, there is a temperature at which they tie, and the change turns around there.'
- label: With ice
  text: 'At 0 °C melting takes in 6.01 kJ/mol and raises the entropy by 22.0 J/(mol·K). Take both as the same a few degrees away. At −10 °C, which is 263 K, ΔG = 6.01 − 263(0.0220) = +0.22 kJ/mol: ice stays ice. At +10 °C, which is 283 K, ΔG = 6.01 − 283(0.0220) = −0.22 kJ/mol: it melts.'
- label: As the most work you can get
  text: At constant temperature and pressure, the fall in free energy is the largest amount of useful work a change can deliver. A battery hands it over as electricity. Living cells pair a reaction that releases free energy (ΔG < 0) with one that needs it, and that is how energy from food ends up stored in the molecule ATP.
```

## Common mistakes

```quarry-counter
- wrong: Spontaneous means fast.
  why: ΔG compares the start with the end. The speed depends on the activation energy in between.
  right: Paper in air has a large negative ΔG for burning, and a book lasts for centuries until something lights it.
- wrong: A change that takes in heat cannot be spontaneous.
  why: That counts one of the two votes. A large enough rise in entropy outweighs the heat.
  right: Ice melts at 10 °C while it takes in heat.
- wrong: If ΔG° is positive, the reaction gives no product at all.
  why: ΔG° sets K. With ΔG° positive, K is below 1, but it is not zero.
  right: For A ⇌ B with ΔG° = +14.0 kJ/mol at 298 K, K = 0.0035. Start with A alone, and about 0.35% of it turns into B before the mixture is at equilibrium.
```

## Tips

- The sign of ΔG° tells you which side of 1 K is on: negative above 1, zero at 1, positive below 1.
- ΔG° belongs to standard conditions, ΔG to the mixture in front of you. At equilibrium ΔG is zero, and ΔG° usually is not.

## Reminders

```quarry-remind
- skill: Equilibrium, ICE tables, Le Chatelier
  text: ΔG° = −RT ln K ties the standard free energy to the equilibrium constant, and comparing Q with K gives the same verdict as the sign of ΔG.
- skill: Molarity and aqueous reactions
  text: In the standard state, 1 M means one mole of the dissolved substance in each liter of solution.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/ladder/rung-1-the-sign-of-the-entropy-change
  title: 'Rung 1: the sign of the entropy change'
  q: Does the entropy of the substances rise or fall when (a) water vapor condenses on a cold window, (b) 2 KClO₃(s) → 2 KCl(s) + 3 O₂(g), (c) 2 SO₂(g) + O₂(g) → 2 SO₃(g)?
  steps:
  - do: (a) falls. (b) rises.
    because: Gas to liquid leaves far fewer arrangements. Solid to gas gives far more.
  - do: (c) falls.
    because: Three moles of gas become two.
  a: |-
    (a) falls
    (b) rises
    (c) falls
  check: 'Count moles of gas before and after: (a) gas to none, (b) 0 to 3, (c) 3 to 2.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/ladder/rung-2-watch-the-units
  title: 'Rung 2: watch the units'
  q: A liquid boils with ΔH = +43.5 kJ/mol and ΔS = +124 J/(mol·K) at 1 bar. Find ΔG at 298 K, and the boiling point. Take ΔH and ΔS as the same at every temperature.
  steps:
  - do: ΔS = 0.124 kJ/(mol·K).
    because: ΔH is in kJ, so ΔS must be too.
  - do: ΔG = 43.5 − 298(0.124) = 43.5 − 37.0 = +6.5 kJ/mol.
    because: Positive, so at 25 °C the liquid does not boil.
  - do: T = [[43.5|0.124]] = 351 K, which is 78 °C.
    because: At the boiling point liquid and vapor are in equilibrium, so ΔG = 0.
  a: ΔG = +6.5 kJ/mol at 298 K; it boils at 351 K (78 °C)
  check: Both signs are positive, so it is spontaneous only above the turning temperature, and 298 K is below 351 K.
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/ladder/rung-3-which-way-from-here
  title: 'Rung 3: which way from here?'
  q: For A(aq) ⇌ B(aq), ΔG° = −8.40 kJ/mol at 298 K. Find K. A mixture has Q = 100. Find ΔG there and say which way it runs.
  steps:
  - do: ln K = [[8,400|(8.314)(298)]] = 3.39, so K = e^{3.39} = 30.
    because: ΔG° = −RT ln K, with ΔG° in joules because R is in joules.
  - do: ΔG = −8.40 + (0.008314)(298) ln 100 = −8.40 + 11.4 = +3.0 kJ/mol.
    because: ΔG = ΔG° + RT ln Q, with R in kJ this time.
  - do: It runs backward, from B to A.
    because: ΔG is positive for the forward direction.
  a: |-
    K is about 30
    ΔG = +3.0 kJ/mol, so the mixture runs backward
  check: Q = 100 is larger than K = 30, so there is too much product already. Both tests agree.
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/ladder/rung-4-one-reaction-drives-another
  title: 'Rung 4: one reaction drives another'
  q: A living cell needs a step with ΔG° = +14.0 kJ/mol. It couples the step to another with ΔG° = −31.0 kJ/mol, so that the two always happen together. Find ΔG° for the pair, and K at 298 K with and without the coupling.
  steps:
  - do: ΔG° = 14.0 − 31.0 = −17.0 kJ/mol.
    because: G is a state function, so the ΔG° values of added steps add, as ΔH does in Hess's law.
  - do: 'Alone: ln K = −[[14,000|2,478]] = −5.65, so K = 0.0035.'
    because: RT = 8.314 × 298 = 2,478 J/mol.
  - do: 'Coupled: ln K = [[17,000|2,478]] = 6.86, so K is about 950.'
    because: The sum is what counts, and it is negative.
  a: |-
    ΔG° = −17.0 kJ/mol
    K = 0.0035 alone and about 950 coupled
  check: Adding reactions multiplies their constants. The driving step alone has ln K = 31,000 ÷ 2,478 ≈ 12.51, and −5.65 + 12.51 = 6.86.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/flash/what-does-entropy-measure
  q: What does entropy measure?
  a: How many ways the particles and their energy can be arranged.
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/flash/h-and-s-are-both-positive
  q: ΔH and ΔS are both positive and hardly change with temperature. When is the change spontaneous?
  a: Above T = ΔH ÷ ΔS.
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/flash/g-is-negative-is-k-above
  q: ΔG° is negative. Is K above or below 1?
  a: Above 1, because ΔG° = −RT ln K.
- id: general-chemistry/acids-thermo-electrochem-nuclear/entropy-gibbs-free-energy-and-cells/flash/what-is-g-at-equilibrium
  q: What is ΔG at equilibrium?
  a: Zero.
```
