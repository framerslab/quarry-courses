---
id: b16d84c0-e36b-5140-8924-ff6dfdda770b
slug: percent-composition-and-empirical-formulas
title: Percent composition and chemical formulas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Percent composition and chemical formulas

## In plain words

You can find the formula of an unknown compound by weighing the elements in it. Suppose a laboratory reports that a compound is 46.7% silicon and 53.3% oxygen by mass. That list of shares is its **percent composition**. A formula counts atoms, so turn each mass into moles and compare: here there are two moles of oxygen for each mole of silicon, and the ratio is SiO₂. The simplest whole-number ratio of atoms in a compound is its **empirical formula**. For a compound made of molecules it may not be the whole answer. The gases C₂H₄ and C₄H₈ both reduce to CH₂. The **molecular formula** gives the real count in one molecule, and you need the molar mass to find it.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Per 100 g
    - "46.7 g, 53.3 g"
  - - ÷ molar mass
    - "1.66, 3.33"
  - - ÷ smallest
    - "1.00, 2.00"
  - - Formula
    - SiO₂
caption: 'Silicon first, oxygen second: masses become moles, and the moles divided by the smaller one show the ratio 1 to 2.'
```

![A calculation drawn in stages](./assets/diagrams/percent-composition-and-empirical-formulas-picture-1.svg)

## Why it works

Percentages by mass mix two things together: how many atoms there are and how heavy each kind is. Water is 88.8% oxygen by mass, yet only one of its three atoms is oxygen. Dividing each mass by the molar mass of its element removes the weight of the atoms and leaves the count, in moles. A ratio of moles is the same as a ratio of atoms. The ratio cannot tell CH₂ from C₂H₄, because doubling every count doubles every mass and leaves each percentage where it was.

## The rule

Percent by mass of an element = [[mass of that element in one mole of the compound|mass of one mole of the compound]] × 100%. **Empirical formula**: masses to moles, divide by the smallest, then clear any fractions. **Molecular formula**: multiply every small number in the empirical formula by k = [[molar mass of the compound|molar mass of the empirical formula]], which has to come out very close to a whole number.

## How to do it

1. Given percentages, imagine 100 g of the compound, so that each percentage becomes that many grams.
2. Divide each mass by the molar mass of single atoms of that element. Keep four digits.
3. Divide all the results by the smallest one.
4. If one of them is not close to a whole number, multiply all of them by the same small number, 2, 3, 4 or 5 and now and then 6 or more, until every one is.
5. If you know the molar mass, divide it by the molar mass of the empirical formula, and multiply every small number by the result.

## Table

```quarry-table
head:
- A result ending near
- is a number of
- so multiply everything by
rows:
- - ".50"
  - halves
  - "2"
- - ".33 or .67"
  - thirds
  - "3"
- - ".25 or .75"
  - quarters
  - "4"
- - ".20, .40, .60 or .80"
  - fifths
  - "5"
```

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/example
title: From percentages to a molecule
q: A white solid is 55.16% carbon, 8.10% hydrogen and 36.74% oxygen by mass, and its molar mass is 174.2 g/mol. What are its empirical and molecular formulas?
steps:
- do: 'In 100 g: C 55.16 ÷ 12.011 = 4.592 mol, H 8.10 ÷ 1.008 = 8.036 mol, O 36.74 ÷ 15.999 = 2.296 mol.'
  because: A formula counts atoms, so the masses have to become moles first.
- do: 'Divide by 2.296: C 2.00, H 3.50, O 1.00.'
  because: This sets the scarcest element to 1 and shows the others beside it.
- do: 'Multiply all three by 2: C 4, H 7, O 2. The empirical formula is C₄H₇O₂.'
  because: Half an atom is impossible, and 3.50 is seven halves.
- do: C₄H₇O₂ has a molar mass of 48.044 + 7.056 + 31.998 = 87.098 g/mol, and 174.2 ÷ 87.098 = 2.00.
  because: The real molecule has twice the mass, so it holds the pattern twice.
- do: 'Double every count: C₈H₁₄O₄.'
  because: The multiplier 2 applies to every small number in the formula.
a: |-
  Empirical formula: C₄H₇O₂
  Molecular formula: C₈H₁₄O₄
check: C₈H₁₄O₄ has M = 96.088 + 14.112 + 63.996 = 174.20 g/mol, and carbon is 96.088 ÷ 174.20 = 55.16% of it, as reported.
```

## The trap

Rounding a ratio too early. From ordinary weighings, 1.98 or 2.03 is most likely a 2 with a little measuring error in it. 1.50, 1.33 and 1.25 are fractions, and rounding them gives the formula of another compound. Multiply first, and round only when every number is close to whole.

## Other ways to see it

```quarry-ways
- label: As bolts and washers
  text: A bag holds 500 g of bolts at 50 g each and 40 g of washers at 2 g each. By mass the bag is nearly all bolts. By count it is 10 bolts and 20 washers, two washers for each bolt. The masses had to be divided by the mass of one piece before the pattern showed.
- label: As a reduced fraction
  text: If a survey says that half the players in a room are left-handed, there may be 1 of 2, 5 of 10 or 20 of 40. An empirical formula is like the half. The molar mass is like being told how many people are in the room.
```

## Common mistakes

```quarry-counter
- wrong: A compound that is half sulfur and half oxygen by mass is SO.
  why: Equal masses are not equal counts. A sulfur atom has about twice the mass of an oxygen atom, so the same mass holds half as many.
  right: "50.0 ÷ 32.06 = 1.56 mol of S and 50.0 ÷ 15.999 = 3.13 mol of O: one to two, SO₂."
- wrong: C₈H₁₄O₄ should be reduced to C₄H₇O₂, because a formula uses the smallest numbers.
  why: Reducing gives the empirical formula. It loses the number of atoms in the molecule.
  right: Both are true of the same compound. C₄H₇O₂ is the ratio, and C₈H₁₄O₄ is the molecule.
```

## Tips

- Add the percentages before you start. If they fall short of 100% and only one element is missing, the rest is that element.
- Work the formula you found back into percentages. It takes a minute and catches almost every slip.

## Reminders

```quarry-remind
- skill: Molar mass of single atoms
  text: Use 15.999 g/mol for oxygen here, not 31.998. A formula counts O atoms, whatever molecules oxygen gas is made of.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/ladder/rung-1-from-a-formula-to-a-percentage
  title: 'Rung 1: from a formula to a percentage'
  q: What percentage of the mass of calcium fluoride is fluorine?
  steps:
  - do: 'CaF₂: M = 40.078 + 2 × 18.998 = 78.074 g/mol.'
    because: One Ca²⁺ needs two F⁻.
  - do: '[[37.996|78.074]] × 100% = 48.667%.'
    because: The part is the mass of both fluorines, and the whole is the molar mass.
  a: "48.667%"
  check: Calcium is 40.078 ÷ 78.074 = 51.333%, and 48.667% + 51.333% = 100%.
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/ladder/rung-2-from-two-weighings
  title: 'Rung 2: from two weighings'
  q: 'From a laboratory notebook, and not to be tried at home, because hot sulfur burns and gives off a choking gas: 2.500 g of copper is heated with sulfur until no more reacts, and the extra sulfur is driven off. The black solid left weighs 3.131 g. What is its empirical formula, and what is its name?'
  steps:
  - do: 'Sulfur taken up: 3.131 − 2.500 = 0.631 g.'
    because: The solid holds all the copper, and the gain in mass is sulfur.
  - do: 'Cu: 2.500 ÷ 63.546 = 0.03934 mol. S: 0.631 ÷ 32.06 = 0.01968 mol.'
    because: The masses need not add to 100 g. Any masses from one sample will do.
  - do: 'Divide by 0.01968: Cu 2.00, S 1.00, so Cu₂S.'
    because: Two copper atoms go with each sulfur atom.
  - do: 'One S²⁻ is balanced by two copper ions, so each is Cu⁺: copper(I) sulfide.'
    because: Copper has more than one common ion, so the name states the charge.
  a: Cu₂S, copper(I) sulfide
  check: In Cu₂S copper is 127.092 ÷ 159.152 = 79.86% by mass, and here it is 2.500 ÷ 3.131 = 79.85%.
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/ladder/rung-3-clearing-a-third
  title: 'Rung 3: clearing a third'
  q: An oxide of manganese is 72.03% manganese and 27.97% oxygen by mass. What is its empirical formula?
  steps:
  - do: 'In 100 g: Mn 72.03 ÷ 54.938 = 1.311 mol, O 27.97 ÷ 15.999 = 1.748 mol.'
    because: Masses to moles.
  - do: 'Divide by 1.311: Mn 1.00, O 1.33.'
    because: The smaller number becomes 1.
  - do: 'Multiply both by 3: Mn 3, O 4. The formula is Mn₃O₄.'
    because: "1.33 is close to four thirds. Rounding it to 1 would throw away a quarter of the oxygen."
  a: Mn₃O₄
  check: M = 164.814 + 63.996 = 228.810 g/mol, and 164.814 ÷ 228.810 = 72.03% manganese.
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/ladder/rung-4-a-molecule-and-its-name
  title: 'Rung 4: a molecule and its name'
  q: A yellow liquid is 47.49% sulfur and 52.51% chlorine by mass, with a molar mass of 135.0 g/mol. What are its molecular formula and its name?
  steps:
  - do: 'In 100 g: S 47.49 ÷ 32.06 = 1.481 mol, Cl 52.51 ÷ 35.45 = 1.481 mol. The empirical formula is SCl.'
    because: Equal moles mean one atom of each.
  - do: SCl has a molar mass of 32.06 + 35.45 = 67.51 g/mol, and 135.0 ÷ 67.51 = 2.00.
    because: The molecule holds the pattern twice.
  - do: The molecule is S₂Cl₂, disulfur dichloride.
    because: The question gives it as a molecule, and it is made of two nonmetals, so prefixes give the counts.
  a: S₂Cl₂, disulfur dichloride
  check: "2 × 32.06 + 2 × 35.45 = 135.02 g/mol, and 64.12 ÷ 135.02 = 47.49% sulfur."
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/ladder/rung-5-weighing-what-a-flame-leaves
  title: 'Rung 5: weighing what a flame leaves'
  q: A liquid contains only carbon, hydrogen and oxygen. When 1.000 g of it burns completely in air, all its carbon ends up in 1.735 g of CO₂ and all its hydrogen in 0.947 g of H₂O. Some of the oxygen in those two comes from the air. What is its empirical formula?
  steps:
  - do: 'C: 1.735 ÷ 44.009 = 0.03942 mol, which is 0.03942 × 12.011 = 0.4735 g.'
    because: Each CO₂ holds one carbon, and every carbon came from the liquid.
  - do: 'H: 2 × 0.947 ÷ 18.015 = 0.10513 mol, which is 0.10513 × 1.008 = 0.1060 g.'
    because: Each H₂O holds two hydrogens.
  - do: 'O: 1.000 − 0.4735 − 0.1060 = 0.4205 g, which is 0.4205 ÷ 15.999 = 0.02628 mol.'
    because: Oxygen from the air is in the CO₂ and the H₂O too, so the liquid's own oxygen has to be found by subtraction.
  - do: 'Divide by 0.02628: C 1.50, H 4.00, O 1.00. Multiply by 2: C₃H₈O₂.'
    because: "1.50 is three halves, so doubling clears it."
  a: C₃H₈O₂
  check: C₃H₈O₂ has M = 36.033 + 8.064 + 31.998 = 76.095 g/mol. One gram of it is 0.013141 mol, which gives 3 × 0.013141 × 44.009 = 1.735 g of CO₂ and 4 × 0.013141 × 18.015 = 0.947 g of H₂O.
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/flash/what-is-the-first-step-from
  q: What is the first step from masses to a formula?
  a: Divide each mass by the molar mass of single atoms of that element, because a formula counts atoms.
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/flash/the-mole-ratio-comes-out-as
  q: The mole ratio comes out as 1 to 2.67. What do you do?
  a: 'Multiply both by 3, because 2.67 is close to eight thirds: 3 to 8.'
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/flash/what-do-you-need-besides-the
  q: What do you need, besides the empirical formula, to find the molecular formula?
  a: The molar mass.
- id: general-chemistry/matter-atoms-and-nomenclature/percent-composition-and-empirical-formulas/flash/what-is-the-empirical-formula-of
  q: What is the empirical formula of N₂O₄?
  a: 'NO₂: divide both counts by 2.'
```
