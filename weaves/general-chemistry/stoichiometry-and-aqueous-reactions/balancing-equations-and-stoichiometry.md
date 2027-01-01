---
id: cbccefd5-5ccc-5f16-998a-6c5623fc15fd
slug: balancing-equations-and-stoichiometry
title: Balancing equations and stoichiometry
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Balancing equations and stoichiometry

## In plain words

A recipe says how much of each thing goes in and how much comes out, and you can double it or halve it. A **chemical equation** is a recipe for a reaction. The starting substances, the **reactants**, stand left of the arrow. The new substances, the **products**, stand right of it. The hydrogen peroxide in a first-aid bottle slowly turns into water and oxygen: 2 H₂O₂ → 2 H₂O + O₂. The large numbers in front are **coefficients**: two molecules of hydrogen peroxide give two of water and one of oxygen. The equation is **balanced**, because each side holds 4 hydrogen and 4 oxygen atoms. Working out amounts from a balanced equation is called **stoichiometry**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Atom
  - Left
  - Right
  rows:
  - - H
    - "2 × 2 = 4"
    - "2 × 2 = 4"
  - - O
    - "2 × 2 = 4"
    - "2 + 2 = 4"
  focus: []
caption: The atoms of 2 H₂O₂ on the left and of 2 H₂O + O₂ on the right. Two H₂O₂ hold 4 H and 4 O. Two H₂O hold 4 H and 2 O, and O₂ adds 2 more O. Each atom has the same count on both sides.
```

![Values compared in marked rows](./assets/diagrams/balancing-equations-and-stoichiometry-picture-1.svg)

## Why it works

A reaction rearranges atoms. It neither makes nor destroys them, so every atom on the left has to turn up on the right, and the total mass stays the same. Coefficients count particles, and a mole is a fixed number of particles, so the same coefficients count moles: 2 mol of hydrogen peroxide give 2 mol of water and 1 mol of oxygen. They do not count grams, because a mole of one substance can weigh more than a mole of another. That is why every calculation from mass to mass goes through moles.

## The rule

Balance with coefficients, never by changing a subscript: each element has the same number of atoms on both sides, and the total charge is the same on both sides. The coefficients of a balanced equation give the **mole ratio**: moles of B = moles of A × [[coefficient of B|coefficient of A]]. Moles = [[mass|molar mass]] on the way in, and mass = moles × molar mass on the way out.

## How to do it

1. Write the correct formula of every reactant and product. From here on the formulas stay as they are.
2. Set coefficients first for the elements that appear in only one formula on each side. Leave an element that stands alone, such as O₂, until last.
3. If a coefficient comes out as a fraction, multiply every coefficient by the bottom number of that fraction. If all of them share a factor, divide it out. Then count every atom again.
4. To find a mass from a mass, divide the given mass by its molar mass to get moles.
5. Multiply by the mole ratio, with the substance you want on top.
6. Multiply by the molar mass of the substance you want.

## Table

```quarry-table
head:
- Sign
- Read it as
- Example
rows:
- - →
  - gives, or turns into
  - "2 H₂O₂ → 2 H₂O + O₂"
- - (s), (l), (g)
  - solid, liquid, gas
  - H₂O(l) is liquid water
- - (aq)
  - dissolved in water; short for aqueous
  - NaCl(aq) is salt water
- - a number in front
  - how many of that formula; no number means 1
  - "2 H₂O is two water molecules"
- - a small low number
  - how many of that atom in one formula
  - H₂O holds 2 H and 1 O
```

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/example
title: The carbon dioxide from a candle
q: Candle wax is a mixture. Let C₂₅H₅₂ (molar mass 352.7 g/mol) stand for it. Balance its burning, C₂₅H₅₂ + O₂ → CO₂ + H₂O, and find the mass of CO₂ (44.01 g/mol) that 1.00 g of wax gives.
steps:
- do: 'Carbon: 25 on the left, so 25 CO₂. Hydrogen: 52 on the left, so 26 H₂O.'
  because: Carbon and hydrogen each stand in one formula on each side, and each H₂O holds 2 hydrogen atoms.
- do: 'Oxygen on the right: 25 × 2 + 26 × 1 = 76 atoms, so 38 O₂. The equation is C₂₅H₅₂ + 38 O₂ → 25 CO₂ + 26 H₂O.'
  because: O₂ stands alone, so its coefficient disturbs no other element. That is why it goes last.
- do: 'Moles of wax: 1.00 g ÷ 352.7 g/mol = 0.002835 mol.'
  because: The coefficients count moles, so the grams have to become moles first.
- do: 'Moles of CO₂: 0.002835 mol wax × [[25 mol CO₂|1 mol wax]] = 0.07088 mol CO₂.'
  because: The mole ratio comes from the balanced equation, with the substance you want on top.
- do: 'Mass of CO₂: 0.07088 mol × 44.01 g/mol = 3.12 g.'
  because: The answer keeps three significant figures, as many as 1.00 g has.
a: |-
  C₂₅H₅₂ + 38 O₂ → 25 CO₂ + 26 H₂O
  3.12 g of CO₂
check: 'The wax uses 0.002835 × 38 × 32.00 = 3.45 g of O₂ and makes 0.002835 × 26 × 18.02 = 1.33 g of water. In: 1.00 + 3.45 = 4.45 g. Out: 3.12 + 1.33 = 4.45 g. The CO₂ weighs more than the wax because its oxygen came from the air.'
```

## The trap

Using the mole ratio on grams. One mole of candle wax gives 25 moles of CO₂, but 1 g of wax gives 3.12 g of CO₂, not 25 g. Turn grams into moles before you touch a coefficient.

## Other ways to see it

```quarry-ways
- label: As dancers
  text: Twelve dancers come in as 6 pairs and regroup as 4 trios. Nobody joins and nobody leaves, so the head count is 12 before and 12 after. Atoms regroup in a reaction the same way.
- label: In any batch size
  text: "2 H₂O₂ → 2 H₂O + O₂ holds for 2, 2 and 1 molecules, for 2, 2 and 1 dozen, and for 2, 2 and 1 moles. Half a batch, 1, 1 and 0.5 mol, is as true. Only the ratio counts."
- label: As a bridge
  text: Grams of one substance do not turn straight into grams of another. Go down from grams to moles, cross over on the ratio of the coefficients, and climb back up to grams.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Wax
        - "1.00 g"
      - - ÷ 352.7 g/mol
        - "0.002835 mol"
      - - × 25
        - "0.07088 mol"
      - - × 44.01 g/mol
        - "3.12 g CO₂"
    caption: 'The bridge for a burning candle, worked out in the example: grams of wax, moles of wax, moles of CO₂, grams of CO₂.'
```

## Common mistakes

```quarry-counter
- wrong: To balance H₂O₂ → H₂O + O₂, write H₂O₂ → H₂ + O₂.
  why: The atoms match now, but a formula was changed. H₂O became H₂, so the equation describes a different reaction.
  right: 'Keep the formulas and set coefficients: 2 H₂O₂ → 2 H₂O + O₂.'
- wrong: "6 Li + N₂ → 2 Li₃N says that 6 g of lithium reacts with 1 g of nitrogen."
  why: The coefficients count moles. 6 mol of Li weighs 6 × 6.94 = 41.64 g, and 1 mol of N₂ weighs 28.01 g.
  right: "41.64 g of lithium reacts with 28.01 g of nitrogen and gives 69.65 g of Li₃N."
```

## Tips

- A count you did not use to set a coefficient is the best test of the finished equation.
- Add up the grams going in and the grams coming out. If the two totals differ by more than rounding, look for a slip in the equation, in a molar mass or in the arithmetic.

## Reminders

```quarry-remind
- skill: Moles and molar mass
  text: The molar mass is the grams in one mole. 9.01 g of water ÷ 18.02 g/mol = 0.500 mol, and 0.500 mol × 18.02 g/mol = 9.01 g.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/ladder/rung-1-two-elements
  title: 'Rung 1: two elements'
  q: 'Lithium metal reacts with nitrogen gas: Li + N₂ → Li₃N. Balance the equation.'
  steps:
  - do: 'Nitrogen: 2 atoms on the left, so 2 Li₃N.'
    because: N₂ brings two nitrogen atoms, and each Li₃N holds one.
  - do: 'Lithium: 2 × 3 = 6 on the right, so 6 Li.'
    because: Li stands alone, so setting it last disturbs nothing.
  a: "6 Li + N₂ → 2 Li₃N"
  check: 'Left: 6 Li and 2 N. Right: 2 × 3 = 6 Li and 2 × 1 = 2 N.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/ladder/rung-2-a-group-that-stays-whole
  title: 'Rung 2: a group that stays whole'
  q: Balance Mg(OH)₂ + H₃PO₄ → Mg₃(PO₄)₂ + H₂O.
  steps:
  - do: Count PO₄ as one piece. The right side has 2, so 2 H₃PO₄. The right side has 3 Mg, so 3 Mg(OH)₂.
    because: The PO₄ group goes through this reaction unbroken, so counting it whole saves work.
  - do: 'Hydrogen on the left: 3 × 2 + 2 × 3 = 12, so 6 H₂O.'
    because: All the hydrogen ends up in water, 2 atoms to a molecule.
  a: "3 Mg(OH)₂ + 2 H₃PO₄ → Mg₃(PO₄)₂ + 6 H₂O"
  check: 'Left: 3 Mg, 2 P, 12 H and 6 + 8 = 14 O. Right: 3 Mg, 2 P, 12 H and 8 + 6 = 14 O.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/ladder/rung-3-a-fraction-on-the-way
  title: 'Rung 3: a fraction on the way'
  q: 'Methanol, CH₃OH, is a poisonous liquid that some camp stoves burn. Balance its burning: CH₃OH + O₂ → CO₂ + H₂O.'
  steps:
  - do: 'Carbon: 1 on the left, so 1 CO₂. Hydrogen: 3 + 1 = 4 on the left, so 2 H₂O.'
    because: The hydrogen in OH counts along with the other three.
  - do: 'Oxygen on the right: 2 + 2 = 4. The methanol brings 1, so O₂ has to bring 3 atoms, which is [[3|2]] O₂.'
    because: Oxygen inside the fuel counts too.
  - do: 'Multiply every coefficient by 2: 2 CH₃OH + 3 O₂ → 2 CO₂ + 4 H₂O.'
    because: Doubling the whole recipe keeps the ratio and clears the fraction.
  a: "2 CH₃OH + 3 O₂ → 2 CO₂ + 4 H₂O"
  check: 'Left: 2 C, 8 H and 2 + 6 = 8 O. Right: 2 C, 8 H and 4 + 4 = 8 O.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/ladder/rung-4-from-grams-to-grams
  title: 'Rung 4: from grams to grams'
  q: What mass of O₂ (32.00 g/mol) does it take to burn 5.00 g of methanol (32.04 g/mol)? Use 2 CH₃OH + 3 O₂ → 2 CO₂ + 4 H₂O.
  steps:
  - do: 'Moles of methanol: 5.00 g ÷ 32.04 g/mol = 0.15605 mol.'
    because: Grams have to become moles before the coefficients can be used.
  - do: 'Moles of O₂: 0.15605 mol × [[3|2]] = 0.2341 mol.'
    because: The equation asks for 3 mol of O₂ for every 2 mol of methanol.
  - do: 'Mass of O₂: 0.2341 mol × 32.00 g/mol = 7.49 g.'
    because: Multiply by the molar mass of the substance you want.
  a: "7.49 g of O₂"
  check: The products are 0.1561 × 44.01 = 6.87 g of CO₂ and 0.3121 × 18.02 = 5.62 g of water, 12.49 g together. The reactants are 5.00 + 7.49 = 12.49 g.
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/flash/why-must-you-never-change-a
  q: Why must you never change a subscript to balance an equation?
  a: A subscript is part of the formula. Changing it names a different substance.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/flash/in-2-ch3oh-3-o2
  q: In 2 CH₃OH + 3 O₂ → 2 CO₂ + 4 H₂O, how many moles of O₂ go with 1 mol of CH₃OH?
  a: "1.5 mol, because 3 ÷ 2 = 1.5."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/flash/what-do-the-coefficients-of-an
  q: What do the coefficients of an equation count?
  a: Particles, and so moles too. They do not count grams.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/flash/what-does-aq-after-a-formula
  q: What does (aq) after a formula mean?
  a: Dissolved in water.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/balancing-equations-and-stoichiometry/flash/chemical-equation
  q: chemical equation
  a: A chemical equation is a recipe for a reaction.
```
