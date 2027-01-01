---
id: e19832e6-4aea-5335-9f99-a37be91b7627
slug: standard-enthalpies-of-formation
title: Standard enthalpies of formation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Standard enthalpies of formation

## In plain words

A map gives the height of every hill above sea level. From one list of heights you can work out the climb between any two hills, even if nobody has ever walked it. Chemists have built the same kind of list for enthalpy. Their sea level is the elements, each in its usual reference form at a pressure of 1 bar: oxygen as the gas O₂, hydrogen as the gas H₂, carbon as graphite. Each of those counts as 0. The **standard enthalpy of formation** of a compound, written ΔH_{f}°, is the enthalpy change when 1 mole of it is made from those elements. Carbon dioxide stands at −393.5 kJ/mol, far below sea level. With such a list you can find ΔH for any reaction between substances on it.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - s: O₂
        h: 0
      - s: HI
        h: 26.5
      - s: NH₃
        h: -45.9
      - s: CO
        h: -110.5
      - s: H₂O gas
        h: -241.8
      - s: CO₂
        h: -393.5
    mark: bar
    encoding:
      x:
        field: s
        type: nominal
        title: Gases at 25 °C
      "y":
        field: h
        type: quantitative
        title: ΔHf°, kJ/mol
        scale:
          domain:
          - -420
          - 60
caption: 'Standard enthalpies of formation as heights above or below the elements, in kJ/mol: O₂ 0, HI +26.5, NH₃ −45.9, CO −110.5, H₂O as a gas −241.8 and CO₂ −393.5.'
```

![ΔHf°, kJ/mol by Gases at 25 °C. O₂ 0, HI 26.5, NH₃ −45.9, CO −110.5, H₂O gas −241.8 and CO₂ −393.5.](./assets/diagrams/standard-enthalpies-of-formation-picture-1.svg)

## Why it works

Any reaction can take a detour through the elements. First break the reactants down into their elements. That is their formation run backward, so it adds minus their ΔH_{f}° values. Then build the products from the same elements, which adds plus their ΔH_{f}° values. The equation is balanced, so the elements set free are exactly the ones needed. By Hess's law the detour and the direct reaction have the same ΔH. The choice of zero drops out, as sea level does when you subtract one height from another.

## The rule

ΔH° = Σ n ΔH_{f}°(products) − Σ n ΔH_{f}°(reactants), where n is each substance's coefficient in the balanced equation and Σ means add them all. An element in its reference form counts as 0. The sign ° marks standard conditions: each gas at 1 bar, each solid or liquid pure. Tables usually give values for 25 °C.

## How to do it

1. Balance the equation and write the state of every substance.
2. Look up ΔH_{f}° for each substance in that state. Write 0 for an element in its reference form.
3. Multiply each value by its coefficient. Add the products, then add the reactants.
4. Subtract: products minus reactants. Keep parentheses around a negative sum.
5. The answer belongs to the equation as written. For the heat per mole of one substance, divide by its coefficient.

## Table

```quarry-table
head:
- Substance
- ΔH_{f}°, kJ/mol
- Substance
- ΔH_{f}°, kJ/mol
rows:
- - H₂O(l)
  - −285.8
  - CO(g)
  - −110.5
- - H₂O(g)
  - −241.8
  - MgO(s)
  - −601.6
- - CO₂(g)
  - −393.5
  - SiO₂(s), quartz
  - −910.7
- - NH₃(g)
  - −45.9
  - SiF₄(g)
  - −1,615.0
- - HF(g)
  - −273.3
  - HI(g)
  - "+26.5"
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/example
title: Burning ammonia to steam
q: Find ΔH° at 25 °C for 4 NH₃(g) + 3 O₂(g) → 2 N₂(g) + 6 H₂O(g). ΔH_{f}° is −45.9 kJ/mol for NH₃(g) and −241.8 kJ/mol for H₂O(g).
steps:
- do: 'Products: 2 · 0 + 6 · (−241.8) = −1,450.8 kJ.'
  because: N₂(g) is an element in its reference form, and the water is a gas.
- do: 'Reactants: 4 · (−45.9) + 3 · 0 = −183.6 kJ.'
  because: O₂(g) counts as 0.
- do: ΔH° = −1,450.8 − (−183.6) = −1,267.2 kJ.
  because: Products minus reactants. Subtracting −183.6 adds 183.6.
a: ΔH° = −1,267.2 kJ for the equation as written, or −316.8 kJ for each mole of NH₃
check: The bond energies of the last lesson gave about −1,260 kJ, within 1%.
```

## The trap

Losing the minus sign of the reactants' sum. In the worked example, −1,450.8 − (−183.6) is −1,267.2, not −1,634.4.

## Other ways to see it

```quarry-ways
- label: As taking apart and rebuilding
  text: Take a toy car made of bricks apart into loose bricks, then build a toy boat from them. The loose bricks are the elements. The enthalpy change of the whole is that of building the boat minus that of building the car.
- label: As a subtraction of heights
  text: Products are where you end and reactants are where you start. A climb is end minus start, so ΔH° is products minus reactants. A result below 0 means you went down, and heat came out.
```

## Common mistakes

```quarry-counter
- wrong: Iodine is an element, so ΔH_{f}° = 0 for I₂(g).
  why: Only the reference form counts as 0, and at 25 °C iodine's reference form is the solid.
  right: I₂(s) is 0, and I₂(g) is +62.4 kJ/mol, the enthalpy it takes to turn the solid into the gas.
- wrong: Water is −285.8 kJ/mol in every equation.
  why: That value belongs to the liquid.
  right: Use −241.8 when the equation says H₂O(g).
```

## Tips

- Before you look anything up, circle the elements in their reference forms and write 0 under them.
- The reference form is the most stable one, with one exception to know: for phosphorus the tables use the white form.

## Reminders

```quarry-remind
- skill: Hess's law
  text: Any route from the same reactants to the same products has the same ΔH.
- skill: Subtracting a negative
  text: 'a − (−b) = a + b: 5 − (−2) = 7.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/ladder/rung-1-magnesium-in-carbon-dioxide
  title: 'Rung 1: magnesium in carbon dioxide'
  q: 'Burning magnesium keeps burning in carbon dioxide, so a carbon dioxide extinguisher does not put it out: 2 Mg(s) + CO₂(g) → 2 MgO(s) + C(graphite). ΔH_{f}° is −393.5 kJ/mol for CO₂(g) and −601.6 kJ/mol for MgO(s). Find ΔH°.'
  steps:
  - do: 'Products: 2 · (−601.6) + 0 = −1,203.2 kJ.'
    because: Graphite is carbon's reference form.
  - do: 'Reactants: 2 · 0 + (−393.5) = −393.5 kJ.'
    because: Solid magnesium is an element in its reference form.
  - do: ΔH° = −1,203.2 − (−393.5) = −809.7 kJ.
    because: Products minus reactants.
  a: ΔH° = −809.7 kJ
  check: 'By the detour: taking CO₂ apart costs 393.5 kJ, forming 2 MgO gives back 1,203.2 kJ, and 393.5 − 1,203.2 = −809.7.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/ladder/rung-2-liquid-water-instead-of-steam
  title: 'Rung 2: liquid water instead of steam'
  q: 'Find ΔH° for the worked example when the water ends as a liquid: 4 NH₃(g) + 3 O₂(g) → 2 N₂(g) + 6 H₂O(l). ΔH_{f}° is −45.9 kJ/mol for NH₃(g) and −285.8 kJ/mol for H₂O(l).'
  steps:
  - do: 'Products: 6 · (−285.8) = −1,714.8 kJ.'
    because: Use the entry for the liquid.
  - do: ΔH° = −1,714.8 − (−183.6) = −1,531.2 kJ.
    because: The reactants are the same as before.
  a: ΔH° = −1,531.2 kJ
  check: That is 264.0 kJ more heat than with steam. Condensing 6 mol of water at 25 °C gives out 6 · (285.8 − 241.8) = 6 · 44.0 = 264.0 kJ.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/ladder/rung-3-four-compounds
  title: 'Rung 3: four compounds'
  q: 'Hydrogen fluoride, a very poisonous gas, attacks quartz: SiO₂(s) + 4 HF(g) → SiF₄(g) + 2 H₂O(l). In kJ/mol, ΔH_{f}° is −910.7 for SiO₂(s), −273.3 for HF(g), −1,615.0 for SiF₄(g) and −285.8 for H₂O(l). Find ΔH°.'
  steps:
  - do: 'Products: −1,615.0 + 2 · (−285.8) = −2,186.6 kJ.'
    because: One SiF₄ and two liquid H₂O.
  - do: 'Reactants: −910.7 + 4 · (−273.3) = −2,003.9 kJ.'
    because: One SiO₂ and four HF.
  - do: ΔH° = −2,186.6 − (−2,003.9) = −182.7 kJ.
    because: Products minus reactants.
  a: ΔH° = −182.7 kJ
  check: 'By the detour: taking the reactants apart costs 2,003.9 kJ, forming the products gives back 2,186.6 kJ, and 2,003.9 − 2,186.6 = −182.7.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/ladder/rung-4-find-a-missing-entry
  title: 'Rung 4: find a missing entry'
  q: 'A calorimeter gives ΔH° = −3,228 kJ for burning 1 mole of benzoic acid: C₇H₆O₂(s) + [[15|2]] O₂(g) → 7 CO₂(g) + 3 H₂O(l). ΔH_{f}° is −393.5 kJ/mol for CO₂(g) and −285.8 kJ/mol for H₂O(l). Find ΔH_{f}° of benzoic acid.'
  steps:
  - do: 'Products: 7 · (−393.5) + 3 · (−285.8) = −2,754.5 − 857.4 = −3,611.9 kJ.'
    because: Both products are in the table.
  - do: Call the unknown y. Then −3,228 = −3,611.9 − y.
    because: Products minus reactants, and O₂ counts as 0.
  - do: y = −3,611.9 + 3,228 = −383.9, so about −384 kJ/mol.
    because: Add y to both sides and 3,228 to both sides. The measurement is good to 1 kJ, so the answer is too.
  a: ΔH_{f}° is about −384 kJ/mol
  check: 'Put it back: −3,611.9 − (−384) = −3,227.9, which rounds to −3,228.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/flash/which-form-of-carbon-counts-as
  q: Which form of carbon counts as 0 in a table of ΔH_{f}°?
  a: Graphite.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/flash/from-formation-values-which-sum-comes
  q: From formation values, which sum comes first?
  a: Products, then subtract reactants.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/standard-enthalpies-of-formation/flash/co-is-110-5-kj-mol-and-co2
  q: CO is −110.5 kJ/mol and CO₂ is −393.5 kJ/mol. What is ΔH° for CO + ½ O₂ → CO₂?
  a: −283.0 kJ, because −393.5 − (−110.5) = −283.0.
```
