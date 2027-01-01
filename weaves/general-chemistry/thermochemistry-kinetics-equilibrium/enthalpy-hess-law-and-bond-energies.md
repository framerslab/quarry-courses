---
id: "263cf2f0-c5f5-5acb-ad2d-f6e93b9e0dc1"
slug: enthalpy-hess-law-and-bond-energies
title: Enthalpy, Hess's law, and bond energies
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Enthalpy, Hess's law, and bond energies

## In plain words

Climb a hill by the road or by the steep path, and at the top you stand at the same height. Only the start and the finish count. A quantity like that is called a **state function**. Enthalpy, H, is one: its change, ΔH, is the heat of a reaction at constant pressure, when the only work is pushing back the air. So you can find the ΔH of a reaction you cannot measure. Take another route from the same reactants to the same products, and add up the ΔH of its steps. That is **Hess's law**. One route always exists on paper for gases: pull the molecules apart into atoms, which costs energy, then let the new bonds form, which pays energy back. The cost of breaking 1 mole of one kind of bond is its **bond energy**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        H: 0
      - x: 3
        H: 0
      - x: 3
        H: -280.7
      - x: 6
        H: -280.7
      - x: 6
        H: -577.6
      - x: 10
        H: -577.6
    layer:
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Route
          scale:
            domain:
            - 0
            - 10
        "y":
          field: H
          type: quantitative
          title: Enthalpy, kJ
          scale:
            domain:
            - -640
            - 130
    - data:
        values:
        - x: 3
          H: 0
        - x: 9
          H: 0
        - x: 9
          H: -577.6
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
          field: H
          type: quantitative
    - data:
        values:
        - x: 1.4
          H: 0
          label: Sn + O₂
        - x: 4.5
          H: -280.7
          label: SnO + ½ O₂
        - x: 7.6
          H: -577.6
          label: SnO₂
      mark: text
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: H
          type: quantitative
        text:
          field: label
caption: Two routes from tin and oxygen to SnO₂. The staircase goes down 280.7 kJ and then 296.9 kJ. The dashed route goes down 577.6 kJ at once. Both end at the same level.
```

![Enthalpy, kJ by Route. Solid line: 0 at 0, 0 at 3, −280.7 at 3, −280.7 at 6, −577.6 at 6 and −577.6 at 10. Dashed line: 0 at 3, 0 at 9 and −577.6 at 9. Marked: Sn + O₂, SnO + ½ O₂ and SnO₂.](./assets/diagrams/enthalpy-hess-law-and-bond-energies-picture-1.svg)

## Why it works

If two routes with the same start and the same finish gave different totals, you could go out by one, come back by the other, and end up with energy made from nothing. Energy is conserved, so that cannot happen. The rules follow. Running an equation backward swaps start and finish, so ΔH changes sign. Doubling every amount doubles the heat. Bond energies use the same law, with separate atoms as the halfway point. They give only an estimate, because a table lists one average for each kind of bond, while the same bond is a little stronger in one molecule than in another.

## The rule

If equations add up to a target equation, their ΔH values add up to its ΔH. Reverse an equation, and ΔH changes sign. Multiply an equation by a number, and ΔH is multiplied by it too. From bond energies, with every substance a gas: ΔH ≈ (sum for bonds broken) − (sum for bonds formed).

## How to do it

1. Write the target equation with its states: (s), (l) or (g).
2. Take the given equations one at a time. Reverse or multiply each so that its substances stand on the same side as in the target, with the same coefficients. Do the same to its ΔH.
3. Add the equations. Cancel what stands on both sides in the same state. What is left must be the target.
4. Add the ΔH values.
5. From bond energies: draw each molecule's Lewis structure, count every bond broken and every bond formed, using the coefficients, and take broken minus formed.

## Table

```quarry-table
head:
- Bond
- Bond energy, kJ/mol
- Bond
- Bond energy, kJ/mol
rows:
- - H–H
  - "436"
  - O–H
  - "463"
- - O=O
  - "498"
  - N–H
  - "391"
- - N≡N
  - "945"
  - H–F
  - "571"
- - F–F
  - "159"
  - H–Cl
  - "432"
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/example
title: The second stage of burning tin
q: Given (1) Sn(s) + ½ O₂(g) → SnO(s), ΔH = −280.7 kJ, and (2) Sn(s) + O₂(g) → SnO₂(s), ΔH = −577.6 kJ, find ΔH for SnO(s) + ½ O₂(g) → SnO₂(s).
steps:
- do: 'Reverse (1): SnO(s) → Sn(s) + ½ O₂(g), ΔH = +280.7 kJ.'
  because: The target has SnO on the left. Reversing changes the sign.
- do: 'Keep (2) as it is: Sn(s) + O₂(g) → SnO₂(s), ΔH = −577.6 kJ.'
  because: The target has one SnO₂ on the right, and so does (2).
- do: Add them. Sn cancels, and ½ O₂ on the right cancels half of the O₂ on the left. That leaves SnO(s) + ½ O₂(g) → SnO₂(s).
  because: What stands on both sides is not part of the overall change.
- do: ΔH = 280.7 − 577.6 = −296.9 kJ.
  because: The ΔH values add as the equations do.
a: ΔH = −296.9 kJ
check: 'Go down the staircase in the picture: −280.7 − 296.9 = −577.6 kJ, the direct drop.'
```

## The trap

Taking formed minus broken. The size comes out right and the sign wrong, so a reaction that gives out heat looks as if it takes heat in.

## Other ways to see it

```quarry-ways
- label: As a hike
  text: ΔH is the difference in height between two camps. Walk there by any trail, through any number of stops, and the ups and downs add up to the same difference. Walk back and the sign flips.
- label: As paying and being paid
  text: Breaking a bond costs energy, so it counts as plus. Forming a bond pays energy out, so it counts as minus. Pay for the reactants' bonds first, then collect for the products' bonds. If you collect more than you paid, ΔH is negative and the reaction gives out heat.
- label: As adding equations
  text: Treat each equation as a line of algebra with its ΔH attached. You may flip a line, scale it, or add two lines, as long as you do the same to the ΔH. Whatever appears on both sides cancels.
```

## Common mistakes

```quarry-counter
- wrong: Breaking bonds releases the energy stored in them.
  why: Bonded atoms are held together, so pulling them apart always takes energy.
  right: Energy comes out when bonds form. H₂ and F₂ cost 595 kJ to pull apart, and the new H–F bonds pay back 1,142 kJ.
- wrong: H₂O(l) on one side cancels H₂O(g) on the other.
  why: Liquid and vapor have different enthalpies, so they are different entries.
  right: Add the step H₂O(l) → H₂O(g), ΔH = +44.0 kJ at 25 °C, and then cancel.
```

## Tips

- The steps need not be the way the reaction happens. Any route on paper that adds up to the target will do.
- Broken minus formed: you pay first, then you are paid.

## Reminders

```quarry-remind
- skill: Calorimetry
  text: ΔH is negative when heat leaves the reaction and positive when heat enters it.
- skill: Lewis structures
  text: 'A double or triple bond is one entry in the table: O=O counts once at 498, not as two single bonds.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/ladder/rung-1-turn-around-and-scale
  title: 'Rung 1: turn around and scale'
  q: N₂(g) + 3 H₂(g) → 2 NH₃(g) has ΔH = −91.8 kJ. Find ΔH for NH₃(g) → ½ N₂(g) + [[3|2]] H₂(g).
  steps:
  - do: 'Reverse: 2 NH₃(g) → N₂(g) + 3 H₂(g), ΔH = +91.8 kJ.'
    because: The target starts from ammonia.
  - do: 'Halve: NH₃(g) → ½ N₂(g) + [[3|2]] H₂(g), ΔH = +45.9 kJ.'
    because: The target has one NH₃, not two.
  a: ΔH = +45.9 kJ
  check: 'Double it and turn it around again: −2 · 45.9 = −91.8 kJ.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/ladder/rung-2-two-equations-both-scaled
  title: 'Rung 2: two equations, both scaled'
  q: 'Refineries turn hydrogen sulfide, a very poisonous gas, into solid sulfur: 2 H₂S(g) + SO₂(g) → 3 S(s) + 2 H₂O(l). Find ΔH from (1) H₂S(g) + [[3|2]] O₂(g) → SO₂(g) + H₂O(l), ΔH = −562.0 kJ, and (2) S(s) + O₂(g) → SO₂(g), ΔH = −296.8 kJ.'
  steps:
  - do: 'Double (1): 2 H₂S + 3 O₂ → 2 SO₂ + 2 H₂O, ΔH = −1,124.0 kJ.'
    because: The target has 2 H₂S on the left.
  - do: 'Reverse (2) and triple it: 3 SO₂ → 3 S + 3 O₂, ΔH = +890.4 kJ.'
    because: The target has 3 S on the right, and 3 · 296.8 = 890.4.
  - do: 'Add: 3 O₂ cancels, and 3 SO₂ on the left less 2 SO₂ on the right leaves 1 SO₂ on the left.'
    because: That is the target.
  - do: ΔH = −1,124.0 + 890.4 = −233.6 kJ.
    because: Add the two ΔH values.
  a: ΔH = −233.6 kJ
  check: 'The next lesson works from formation values: 2 · (−285.8) − [2 · (−20.6) + (−296.8)] = −233.6 kJ, where −20.6 kJ/mol belongs to H₂S(g).'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/ladder/rung-3-from-bond-energies
  title: 'Rung 3: from bond energies'
  q: 'On paper, because this mixture explodes, estimate ΔH for H₂(g) + F₂(g) → 2 HF(g) from bond energies: H–H 436, F–F 159 and H–F 571 kJ/mol.'
  steps:
  - do: 'Broken: one H–H and one F–F, 436 + 159 = 595 kJ.'
    because: Every bond of the reactants comes apart.
  - do: 'Formed: two H–F, 2 · 571 = 1,142 kJ.'
    because: Each HF has one bond, and there are two of them.
  - do: ΔH ≈ 595 − 1,142 = −547 kJ.
    because: Broken minus formed.
  a: ΔH ≈ −547 kJ
  check: The next lesson has a measured value, −273.3 kJ for each mole of HF, and 2 · (−273.3) = −546.6 kJ.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/ladder/rung-4-many-bonds-at-once
  title: 'Rung 4: many bonds at once'
  q: 'Estimate ΔH for burning ammonia to nitrogen and steam: 4 NH₃(g) + 3 O₂(g) → 2 N₂(g) + 6 H₂O(g). The bond energies are N–H 391, O=O 498, N≡N 945 and O–H 463 kJ/mol.'
  steps:
  - do: 'Broken: 4 · 3 = 12 N–H and 3 O=O, so 12 · 391 + 3 · 498 = 4,692 + 1,494 = 6,186 kJ.'
    because: Each NH₃ has three N–H bonds.
  - do: 'Formed: 2 N≡N and 6 · 2 = 12 O–H, so 2 · 945 + 12 · 463 = 1,890 + 5,556 = 7,446 kJ.'
    because: Each H₂O has two O–H bonds.
  - do: ΔH ≈ 6,186 − 7,446 = −1,260 kJ.
    because: Broken minus formed.
  a: ΔH ≈ −1,260 kJ for the equation as written
  check: There are 12 hydrogen atoms, each held by one bond before and one after, and 12 N–H against 12 O–H agrees. The next lesson gets −1,267 kJ from measured values.
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/flash/what-makes-enthalpy-a-state-function
  q: What makes enthalpy a state function?
  a: Its change depends only on the start and the finish, not on the route.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/flash/a-2-b-has-h
  q: A → 2 B has ΔH = +84 kJ. What is ΔH for B → ½ A?
  a: '−42 kJ: reversing gives −84 kJ and halving gives −42 kJ.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/enthalpy-hess-law-and-bond-energies/flash/bond-energies-which-sum-comes-first
  q: 'Bond energies: which sum comes first, broken or formed?'
  a: Broken, then subtract formed.
```
