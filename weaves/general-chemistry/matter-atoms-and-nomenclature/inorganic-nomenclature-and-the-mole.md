---
id: eca48b0f-5bdc-5e48-a6eb-f0fb797b8394
slug: inorganic-nomenclature-and-the-mole
title: Names, formulas, moles, and molar mass
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Names, formulas, moles, and molar mass

## In plain words

A bank counts coins by weighing the bag. Atoms are far too small to count one at a time, so chemists count them in the same way, by weighing. To make that work they count in a very large unit. A dozen is 12 things, a ream is 500 sheets, and a **mole** is 6.022 × 10²³ particles. The size of that number pays off at the scale: one atom of calcium has an average mass of 40.078 u, and one mole of calcium atoms has a mass of 40.078 g. The same digits serve for the atom and for the mole. The mass of one mole of a substance is its **molar mass**, in grams per mole. For a compound, the name gives you the formula, and the formula tells you which masses to add.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Mass
    - "12.0 g"
  - - ÷ 132.13 g/mol
    - "0.0908 mol"
  - - × 6.022 × 10²³
    - "5.47 × 10²²"
caption: 'From grams to moles to formula units, for ammonium sulfate. Divide by the molar mass, then multiply by the number of particles in a mole. The last tile counts formula units: 5.47 × 10²² of them. A formula unit is one set of the ions in the formula, and here each one holds two ammonium ions.'
```

![A calculation drawn in stages](./assets/diagrams/inorganic-nomenclature-and-the-mole-picture-1.svg)

## Why it works

An average calcium atom is 40.078 ÷ 12.011 = 3.34 times as heavy as an average carbon atom. Take equal, large numbers of each, a billion or a mole, and the calcium is again 3.34 times as heavy. A mole is the number of atoms that turns those masses in u into the same figures in grams. The count matters because reactions happen atom by atom and molecule by molecule. Equal masses of two substances hardly ever hold equal numbers of particles, so a recipe written in grams alone would hide what is reacting with what.

## The rule

Molar mass M = the sum of (atomic mass × number of those atoms in the formula), in g/mol. With n for the number of moles and m for the mass in grams, n = [[m|M]] and m = n × M. The number of particles is N = n × N_{A}, where N_{A} ≈ 6.022 × 10²³ per mole is the **Avogadro constant**.

## How to do it

1. Turn the name into a formula, and count the atoms of each element. A small number outside parentheses multiplies everything inside.
2. Look up each atomic mass. The molar mass of an element, counted in single atoms, is its average atomic mass, read in grams per mole.
3. Multiply each atomic mass by its count and add. That is the molar mass of the compound.
4. Set up the chain so that the units cancel: grams × [[1 mol|M grams]] gives moles, and moles × [[6.022 × 10²³ particles|1 mol]] gives particles.
5. Say what you have counted: atoms, molecules, ions or formula units (one set of the ions in the formula).

## Table

```quarry-table
head:
- Element
- u per atom, g per mole
- Element
- u per atom, g per mole
rows:
- - hydrogen, H
  - "1.008"
  - aluminum, Al
  - "26.982"
- - helium, He
  - "4.0026"
  - silicon, Si
  - "28.085"
- - carbon, C
  - "12.011"
  - sulfur, S
  - "32.06"
- - nitrogen, N
  - "14.007"
  - chlorine, Cl
  - "35.45"
- - oxygen, O
  - "15.999"
  - calcium, Ca
  - "40.078"
- - fluorine, F
  - "18.998"
  - manganese, Mn
  - "54.938"
- - magnesium, Mg
  - "24.305"
  - copper, Cu
  - "63.546"
```

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/example
title: From a name on a packet to a number of ions
q: A packet holds 12.0 g of ammonium sulfate, a plant food. How many moles is that, and how many ammonium ions does the packet hold?
steps:
- do: 'The formula is (NH₄)₂SO₄: 2 N, 8 H, 1 S and 4 O.'
  because: NH₄⁺ and SO₄²⁻ cancel two to one, and the 2 outside the parentheses doubles the N and the H₄.
- do: M = 2(14.007) + 8(1.008) + 32.06 + 4(15.999) = 28.014 + 8.064 + 32.06 + 63.996 = 132.13 g/mol.
  because: The molar mass is the sum over every atom in the formula. The sum stops at the hundredths, because 32.06 does.
- do: n = 12.0 g × [[1 mol|132.13 g]] = 0.09082 mol, which rounds to 0.0908 mol.
  because: Grams cancel. The mass of the packet has three significant figures.
- do: 'Ammonium ions: 0.09082 mol × 2 × 6.022 × 10²³ per mole = 1.09 × 10²³.'
  because: Each formula unit holds two NH₄⁺. The 0.09082, with its extra digit, goes into this step.
a: "0.0908 mol of ammonium sulfate\n1.09 × 10²³ ammonium ions"
check: A whole mole, 132.13 g, would hold 2 × 6.022 × 10²³ = 1.204 × 10²⁴ ammonium ions. The packet is about one eleventh of that mass, and 1.204 × 10²⁴ ÷ 11.01 = 1.09 × 10²³.
```

## The trap

Using the mass of one atom where the substance is made of molecules. Oxygen gas is O₂, so its molar mass is 2 × 15.999 = 31.998 g/mol, and 15.999 g/mol belongs to single oxygen atoms. Write the formula of the substance before you add anything.

## Other ways to see it

```quarry-ways
- label: As egg boxes
  text: A dozen quail eggs and a dozen goose eggs are both 12 eggs, and they have very different masses. A mole of helium atoms has a mass of 4.0 g and a mole of lead atoms 207 g. The count is the same and the mass is not.
- label: With the size of the number
  text: Suppose you counted a billion particles every second without a pause. One mole would take you about 19 million years. Yet a mole of water molecules is 18 g, a little more than a tablespoon. That is how small a molecule is.
- label: As a price per box
  text: 'If screws cost 6 dollars a box, 30 dollars of screws is 30 ÷ 6 = 5 boxes. Molar mass is the grams per mole in the same way: 30 g of a substance at 6 g per mole would be 5 moles. Divide by the rate to get the count.'
```

## Going further

```quarry-parts
- title: What one mole of a compound holds
  plain: Water is made of molecules, so a mole of water is 6.022 × 10²³ molecules. The ions of an ionic compound are not grouped into molecules. Its counting unit is one set of the ions in its formula, called a **formula unit**. For Mg(NO₃)₂ that set is one Mg²⁺ and two NO₃⁻.
  facts:
  - The small numbers in a formula work for moles as they do for single units. One mole of Mg(NO₃)₂ holds 1 mole of Mg²⁺ and 2 moles of NO₃⁻.
  - Counted as atoms, the same mole holds 1 mole of Mg, 2 moles of N and 6 moles of O.
  - The number in a mole is fixed by definition at exactly 6.02214076 × 10²³. Four digits, 6.022 × 10²³, are enough for the problems of this course.
  - The digits in u and in g/mol agree to about nine figures, far beyond what a balance can show.
```

## Common mistakes

```quarry-counter
- wrong: The molar mass of Ca(OH)₂ is 40.078 + 15.999 + 2 × 1.008 = 58.093 g/mol.
  why: The 2 stands outside the parentheses, so it doubles the oxygen as well as the hydrogen.
  right: "40.078 + 2 × (15.999 + 1.008) = 74.092 g/mol."
- wrong: "1.0 g of hydrogen gas and 1.0 g of oxygen gas hold the same number of molecules, because the masses are equal."
  why: One H₂ molecule is about 16 times as light as one O₂ molecule, so it takes about 16 times as many to make a gram.
  right: "1.0 g of H₂ is 1.0 ÷ 2.016 = 0.50 mol, and 1.0 g of O₂ is 1.0 ÷ 31.998 = 0.031 mol."
- wrong: "2.0 mol of water has a mass of 2.0 ÷ 18.015 = 0.11 g."
  why: 'The units give it away: mol ÷ (g/mol) is mol²/g, which is no mass.'
  right: "2.0 mol × 18.015 g/mol = 36 g."
```

## Tips

- Judge the size first. Fewer grams than the molar mass means less than one mole. A gram of most simple substances holds between 10²¹ and 10²⁴ particles.
- Make it a habit to go through moles. It is the one road that serves grams, particles and the amounts in a reaction alike.

## Reminders

```quarry-remind
- skill: Average atomic mass
  text: The decimal number in the periodic table box is the average over the natural isotopes, in u.
- skill: Conversion factors
  text: Put the unit you want to remove on the opposite side of the line, so that it cancels.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/ladder/rung-1-a-molar-mass
  title: 'Rung 1: a molar mass'
  q: What is the molar mass of sulfur hexafluoride?
  steps:
  - do: The formula is SF₆.
    because: Hexa- means six fluorine atoms, and sulfur without a prefix means one.
  - do: "32.06 + 6 × 18.998 = 32.06 + 113.988 = 146.05 g/mol."
    because: Add one sulfur and six fluorines, and stop at the hundredths.
  a: "146.05 g/mol"
  check: With round numbers, 32 + 6 × 19 = 146.
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/ladder/rung-2-grams-to-moles
  title: 'Rung 2: grams to moles'
  q: How many moles are in 5.85 g of dinitrogen monoxide?
  steps:
  - do: 'N₂O: M = 2 × 14.007 + 15.999 = 44.013 g/mol.'
    because: Di- gives two nitrogens and mono- gives one oxygen.
  - do: "5.85 g × [[1 mol|44.013 g]] = 0.133 mol."
    because: Grams cancel, and 5.85 has three significant figures.
  a: "0.133 mol"
  check: The mass is less than one molar mass, so the answer has to be less than 1 mol, and 0.133 × 44.013 = 5.85.
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/ladder/rung-3-moles-to-grams
  title: 'Rung 3: moles to grams'
  q: 'A question for paper: a procedure calls for 0.250 mol of magnesium nitrate, a salt that makes a fire burn harder and is handled only by trained people. How many grams is that?'
  steps:
  - do: 'Mg(NO₃)₂ holds 1 Mg, 2 N and 6 O: M = 24.305 + 28.014 + 95.994 = 148.313 g/mol.'
    because: Mg²⁺ needs two NO₃⁻, and each nitrate brings one N and three O.
  - do: "0.250 mol × [[148.313 g|1 mol]] = 37.1 g."
    because: Moles have to cancel, so the molar mass goes in with grams on top.
  a: "37.1 g"
  check: A quarter of a mole is a quarter of the molar mass, and 148 ÷ 4 = 37.
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/ladder/rung-4-one-molecule
  title: 'Rung 4: one molecule'
  q: What is the average mass, in grams, of one molecule of carbon dioxide?
  steps:
  - do: 'CO₂: M = 12.011 + 2 × 15.999 = 44.009 g/mol.'
    because: One mole of CO₂ has this mass.
  - do: '[[44.009 g|1 mol]] × [[1 mol|6.022 × 10²³ molecules]] = 7.308 × 10⁻²³ g per molecule.'
    because: Share the mass of a mole equally among the molecules in it. Moles cancel.
  a: "7.308 × 10⁻²³ g"
  check: "7.308 × 10⁻²³ g × 6.022 × 10²³ = 44.01 g, one mole again."
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/ladder/rung-5-atoms-inside-a-hydrate
  title: 'Rung 5: atoms inside a hydrate'
  q: How many oxygen atoms are in 1.00 g of copper(II) sulfate pentahydrate?
  steps:
  - do: 'The formula is CuSO₄·5H₂O. Oxygen atoms: 4 + 5 = 9. Hydrogen atoms: 5 × 2 = 10.'
    because: Sulfate brings four oxygens, and each of the five waters brings one more.
  - do: M = 63.546 + 32.06 + 9(15.999) + 10(1.008) = 249.68 g/mol.
    because: The water is part of the solid, so its mass counts.
  - do: "1.00 g × [[1 mol|249.68 g]] = 0.004005 mol."
    because: Grams to moles, with an extra digit kept.
  - do: "0.004005 mol × 9 × 6.022 × 10²³ per mole = 2.17 × 10²² oxygen atoms."
    because: Each formula unit holds nine oxygen atoms, and the mass has three significant figures.
  a: "2.17 × 10²² oxygen atoms"
  check: 'By mass instead: oxygen is 143.991 ÷ 249.68 = 0.5767 of the solid, so 1.00 g holds 0.5767 g of it, and 0.5767 ÷ 15.999 × 6.022 × 10²³ = 2.17 × 10²².'
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/flash/how-many-particles-are-in-one
  q: How many particles are in one mole?
  a: "6.022 × 10²³, to four significant figures."
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/flash/how-do-you-turn-grams-into
  q: How do you turn grams into moles, and moles into grams?
  a: Divide the grams by the molar mass to get moles. Multiply the moles by the molar mass to get grams.
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/flash/how-many-moles-of-ions-are
  q: How many moles of ions are in 1 mole of CaCl₂?
  a: "3 moles: 1 of Ca²⁺ and 2 of Cl⁻."
- id: general-chemistry/matter-atoms-and-nomenclature/inorganic-nomenclature-and-the-mole/flash/what-is-the-molar-mass-of
  q: What is the molar mass of nitrogen gas, if N is 14.007 u?
  a: "28.014 g/mol, because nitrogen gas is N₂."
```
