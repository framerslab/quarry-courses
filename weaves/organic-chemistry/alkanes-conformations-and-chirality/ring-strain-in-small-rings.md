---
id: "195a3fea-be37-5528-9942-90a3a25111ac"
slug: ring-strain-in-small-rings
title: Measure the strain of a ring
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Measure the strain of a ring

## In plain words

Push three stiff straws into a triangle and every joint is bent to 60°. A carbon with four single bonds prefers an angle of about 109.5°, so a ring of three carbons is under load like a bent spring. That load is **angle strain**. A flat ring pays a second cost, the one you met in the last lesson: its C-H bonds face each other all the way round, which is torsional strain. The two together are most of a ring's **ring strain**, the extra energy it holds because it is closed. Chemists measure it by burning a weighed sample inside a sealed steel vessel that takes up the heat. They then correct the value to constant pressure, as in the table below. These gases and liquids catch fire and explode easily, so this is never done in the open. A strained ring gives out its load as extra heat. Rings of three and four carbons give out the most, and a ring of six gives out almost none.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Ring strain (kJ/mol)
    data:
      values:
      - ring: C₃
        kJ: 115
      - ring: C₄
        kJ: 109
      - ring: C₅
        kJ: 26
      - ring: C₆
        kJ: 0
      - ring: C₇
        kJ: 24
    layer:
    - mark: bar
    - mark: text
      encoding:
        text:
          field: t
      data:
        values:
        - ring: C₃
          kJ: 115
          t: "115"
        - ring: C₄
          kJ: 109
          t: "109"
        - ring: C₅
          kJ: 26
          t: "26"
        - ring: C₆
          kJ: 0
          t: "0"
        - ring: C₇
          kJ: 24
          t: "24"
    encoding:
      x:
        field: ring
        type: nominal
        title: carbons in the ring
      "y":
        field: kJ
        type: quantitative
        title: ring strain (kJ/mol)
        scale:
          domain:
          - 0
          - 130
caption: 'Ring strain worked out from heats of combustion: 115 kJ/mol for three carbons, 109 for four, 26 for five, 0 for six and 24 for seven.'
```

![Ring strain (kJ/mol). ring strain (kJ/mol) by carbons in the ring. C₃ 115, C₄ 109, C₅ 26, C₆ 0 and C₇ 24. Marked: 115, 109, 26, 0 and 24.](./assets/diagrams/ring-strain-in-small-rings-picture-1.svg)

## Why it works

Every ring made of CH₂ groups burns to the same products: one CO₂ and one H₂O for each CH₂. The end of the fire is therefore the same, so any difference in heat for each CH₂ must have been there at the start, in the ring. Cyclohexane is a fair zero point. It gives 658.8 kJ for each mole of CH₂ groups, and long open chains, which have nothing to bend them, give almost the same amount for each CH₂ added. Rings of four or more fold out of the flat to turn their bonds away from each other, even when that makes the angles slightly worse.

## The rule

The heat of combustion H is the heat that one mole gives when it burns, here for the gas, with CO₂ and liquid water as products. For a ring of n CH₂ groups, in kJ/mol:
heat for each CH₂ = [[H|n]]
ring strain ≈ H − n · 658.8
A flat ring with n equal corners has corners of [[(n − 2) · 180°|n]].

## How to do it

1. Count the CH₂ groups, n.
2. Multiply n by 658.8 kJ/mol. That is the heat an unstrained ring of the same size would give.
3. Subtract it from the measured heat. What is left over is the ring strain.
4. To compare rings of different sizes, divide the strain by n.
5. To see where the strain comes from, compare the flat corner with 109.5°, and count the C-H pairs that face each other.

## Table

```quarry-table
head:
- Ring
- Heat of combustion, kJ/mol
- For each CH₂
- Ring strain, kJ/mol
rows:
- - cyclopropane, C₃H₆
  - "2,091"
  - "697.0"
  - "115"
- - cyclobutane, C₄H₈
  - "2,744"
  - "686.0"
  - "109"
- - cyclopentane, C₅H₁₀
  - "3,320"
  - "664.0"
  - "26"
- - cyclohexane, C₆H₁₂
  - "3,953"
  - "658.8"
  - "0"
- - cycloheptane, C₇H₁₄
  - "4,636"
  - "662.3"
  - "24"
```

## Worked example

```quarry-example
title: The strain in a four-carbon ring
q: One mole of cyclobutane gas, C₄H₈, gives 2,744 kJ when it burns. How large is its ring strain?
steps:
- do: 'Heat for each CH₂: 2,744 ÷ 4 = 686.0 kJ.'
  because: C₄H₈ is four CH₂ groups in a ring.
- do: 'Extra for each CH₂: 686.0 − 658.8 = 27.2 kJ.'
  because: "658.8 is what a CH₂ group gives when nothing strains it."
- do: 'For the whole ring: 4 · 27.2 = 108.8 kJ.'
  because: Each of the four groups carries its share of the strain.
a: About 109 kJ/mol
check: 'Work on the whole ring at once: 4 · 658.8 = 2,635.2, and 2,744 − 2,635.2 = 108.8.'
id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/example
```

## The trap

Comparing total heats. Cyclohexane gives 3,953 kJ and cyclopropane only 2,091 kJ, yet cyclopropane is the strained one. The larger ring gives more heat because it has twice as many CH₂ groups to burn. Divide by n first.

## Other ways to see it

```quarry-ways
- label: As a set mousetrap
  text: 'A set trap and a sprung trap are made of the same wood and wire. The set one holds more energy because its spring is bent. Cyclopropane is the set trap: the same CH₂ groups as cyclohexane, held bent.'
- label: As a bill split by the plate
  text: A table of six usually pays more than a table of three, and that tells you nothing about the prices. Divide each bill by the number of plates. In the same way, divide the heat by the number of CH₂ groups before you compare two rings.
- label: With the angles alone
  text: A flat triangle with equal sides has corners of 60°, a square 90°, a regular pentagon 108°, a regular hexagon 120°. Three and four are far below 109.5°. Five is close. Six would be too wide if it were flat, and the next lesson shows how it folds to get the angle right.
```

## Common mistakes

```quarry-counter
- wrong: The more carbons in the ring, the less strain it has.
  why: Seven carbons cannot all be staggered at once, and hydrogens on opposite sides start to crowd each other.
  right: 'Strain falls from three carbons to six and then rises: cycloheptane holds about 24 kJ/mol. Much larger rings hold little again.'
- wrong: Cyclobutane is a flat square with 90° corners.
  why: A flat square would line up all of its C-H bonds, 8 facing pairs.
  right: Cyclobutane folds slightly along its diagonal. Its corners close to about 88°, and its C-H bonds move out of line.
```

## Tips

- Three and four strained, five and six stable: most rings in nature have five or six members.
- A ring drawn as a flat polygon shows which atoms are joined. It does not show the shape.

## Reminders

```quarry-remind
- skill: Add up the strain in a twisting chain
  text: Two C-H bonds that face each other across a C-C bond cost about 4.0 kJ/mol.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the corner of a pentagon'
  q: How wide is the corner of a flat ring of five carbons, and how far is that from 109.5°?
  steps:
  - do: '[[(5 − 2) · 180°|5]] = [[540°|5]] = 108°.'
    because: A polygon with n corners splits into n − 2 triangles, and each triangle holds 180°.
  - do: "109.5° − 108° = 1.5°."
    because: Compare with the angle that four single bonds prefer.
  a: "108°, only 1.5° too narrow"
  check: Five corners of 108° add to 540°, which is three triangles of 180°.
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/ladder/rung-1-the-corner-of-a-pentagon
- title: 'Rung 2: strain from a heat'
  q: One mole of cyclopropane gas gives 2,091 kJ when it burns. Find its ring strain.
  steps:
  - do: An unstrained ring of three would give 3 · 658.8 = 1,976.4 kJ.
    because: Three CH₂ groups at 658.8 each.
  - do: "2,091 − 1,976.4 = 114.6 kJ."
    because: The surplus is the energy the bent ring was holding.
  a: About 115 kJ/mol
  check: "114.6 ÷ 3 = 38.2 for each CH₂, and 658.8 + 38.2 = 697.0, the value in the table."
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/ladder/rung-2-strain-from-a-heat
- title: 'Rung 3: two causes in one ring'
  q: Three carbons always lie flat, so in cyclopropane every C-H bond faces a neighbor. An H and H pair that face each other cost about 4.0 kJ/mol. Estimate how much of the 115 kJ/mol is torsional and how much is left for the bent angles.
  steps:
  - do: 'Facing pairs: 3 bonds in the ring, with 2 pairs each, make 6.'
    because: Along each C-C bond, the two H atoms of one carbon face the two H atoms of the next.
  - do: 'Torsional part: 6 · 4.0 = 24 kJ/mol.'
    because: An H and H pair that face each other cost 4.0.
  - do: 'Left for the angles: 115 − 24 = 91 kJ/mol.'
    because: Three corners of 60° in place of 109.5° account for the rest.
  a: About 24 kJ/mol torsional and 91 kJ/mol from the angles
  check: "24 + 91 = 115. The split is an estimate, since the price 4.0 was fitted to ethane."
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/ladder/rung-3-two-causes-in-one-ring
- title: 'Rung 4: a sign that cyclopentane is not flat'
  q: Suppose cyclopentane were flat. With about 4.0 kJ/mol for each H and H pair that face each other, estimate its torsional strain and compare it with the measured ring strain, 26 kJ/mol. What do you conclude?
  steps:
  - do: 'Facing pairs in a flat ring of five: 5 · 2 = 10. Strain: 10 · 4.0 = 40 kJ/mol.'
    because: Five C-C bonds with two facing pairs each.
  - do: "40 is more than the 26 that is measured for all kinds of strain together."
    because: A part cannot be larger than the whole, so the estimate for a flat ring does not fit the real one.
  - do: So the ring is very likely not flat. It folds one corner up, and the C-H bonds turn partly out of each other's way.
    because: Folding costs a little angle strain and saves more torsional strain.
  a: A flat ring would hold about 40 kJ/mol of torsional strain by this estimate. The measured 26 is less, which points to a ring that folds.
  check: 'The angles agree: a flat corner is 108°, almost ideal, so the facing bonds are the main thing that could push the ring out of the flat. The price 4.0 was fitted to ethane, so this is strong evidence and not a proof. Measurements of the shape confirm the fold.'
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/ladder/rung-4-proof-that-cyclopentane-is-not-flat
```

## Flash cards

```quarry-flash
- q: Which two costs make up most of the strain in a small ring?
  a: Angle strain, from corners far from 109.5°, and torsional strain, from C-H bonds that face each other.
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/flash/which-two-costs-make-up-most
- q: Why divide a ring's heat of combustion by its number of CH₂ groups?
  a: A larger ring has more to burn. The heat for each CH₂ can be set beside 658.8, and the surplus is the strain that each CH₂ carries.
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/flash/why-divide-a-ring-s-heat-of
- q: Among rings of three to seven carbons, which has almost no strain?
  a: The ring of six, cyclohexane.
  id: organic-chemistry/alkanes-conformations-and-chirality/ring-strain-in-small-rings/flash/among-rings-of-three-to-seven
```
