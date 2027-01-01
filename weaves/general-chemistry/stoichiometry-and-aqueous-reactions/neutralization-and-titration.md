---
id: d93e8bf2-d592-5441-8ab1-ab1e92118c5a
slug: neutralization-and-titration
title: Neutralization and titration
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Neutralization and titration

## In plain words

You do not know how many guests are in a hall, but you have a stack of 100 cups. Hand one to each guest until nobody is left without a cup, count the cups that are gone, and you know the number of guests. A **titration** counts particles this way. In water, an **acid** gives hydrogen ions, H⁺, and a **base** such as sodium hydroxide gives hydroxide ions, OH⁻. The two join to make water, and the reaction of an acid with a base is called **neutralization**. So you add a base of known molarity, drop by drop, until the last of the acid is used up. (Acids and bases burn skin and eyes, so people who titrate wear goggles.) The volume you added tells you how many moles of acid there were.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - NaOH added
    - "18.75 mL"
  - - × 0.1200 M
    - "2.250 mmol"
  - - ÷ 3
    - "0.7500 mmol"
  - - ÷ 10.00 mL
    - "0.07500 M"
caption: The titration of the worked example. The volume of base gives 2.250 mmol of OH⁻, a third of that is 0.7500 mmol of citric acid, and the 10.00 mL sample then has a molarity of 0.07500 M. One mmol is a thousandth of a mole.
```

![A calculation drawn in stages](./assets/diagrams/neutralization-and-titration-picture-1.svg)

## Why it works

With a strong base in the burette, neutralization makes a good counter because it is fast, it runs until almost nothing is left of the reactant in short supply, and its ratio is fixed: each OH⁻ takes one H⁺. The moment when acid and base have met in exactly the proportions of the balanced equation is the **equivalence point**. (An acid with two or three H⁺ can have such a point for each one, and not every one shows a sharp change. This lesson means the last, where every H⁺ the acid could give has been taken.) You cannot see it, so you add a few drops of an **indicator**. An indicator is a dye chosen to change color close to the equivalence point. An acid whose molecules can give two or three H⁺ uses up two or three OH⁻ each, so the balanced equation has to come first.

## The rule

For a strong acid and a strong base whose other ions stay dissolved, the net ionic equation is H⁺(aq) + OH⁻(aq) → H₂O(l). At the equivalence point, moles of H⁺ the acid could give = moles of OH⁻ added. Moles of H⁺ = molarity × volume of the acid × number of H⁺ from each molecule. Moles of OH⁻ = molarity × volume of the base × number of OH⁻ in its formula, for bases such as NaOH and Ba(OH)₂. A base without OH⁻, such as NH₃, counts by the H⁺ it takes up, one for each NH₃.

## How to do it

1. Write the balanced equation. It shows how many H⁺ the acid gives and how many OH⁻ the base holds.
2. Find the moles of the solution you know: molarity × volume in liters.
3. Use the mole ratio to get the moles of the other one.
4. Divide those moles by the volume of the other solution, in liters, for its molarity.
5. For a net ionic equation, write strong acids and strong bases as ions, leave weak ones whole, and cancel the spectators.

## Table

```quarry-table
head:
- Kind
- Common examples
- In an ionic equation
rows:
- - Strong acid
  - HCl, HBr, HI, HNO₃, HClO₄, and H₂SO₄ for its first H⁺
  - as ions
- - Weak acid
  - CH₃COOH (acetic acid), HF, H₂CO₃, H₃PO₄, citric acid
  - whole
- - Strong base
  - NaOH, KOH, Ca(OH)₂, Ba(OH)₂
  - as ions when marked (aq)
- - Weak base
  - NH₃ (ammonia)
  - whole
```

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/example
title: The acid in a lemon drink
q: Citric acid, H₃C₆H₅O₇ (192.12 g/mol), gives up three H⁺ to a strong base. A 10.00 mL sample of a lemon drink takes 18.75 mL of 0.1200 M NaOH to reach the equivalence point where all three are used. Taking citric acid as the only acid in the drink, find its molarity and the grams of it in 1 L.
steps:
- do: H₃C₆H₅O₇(aq) + 3 NaOH(aq) → Na₃C₆H₅O₇(aq) + 3 H₂O(l).
  because: Three H⁺ need three OH⁻.
- do: 'NaOH added: 0.1200 mol/L × 0.01875 L = 0.002250 mol.'
  because: This is the solution whose molarity and volume are both known.
- do: 'Citric acid: 0.002250 mol × [[1|3]] = 0.0007500 mol.'
  because: One molecule of the acid uses up three NaOH.
- do: 'Molarity: 0.0007500 mol ÷ 0.01000 L = 0.07500 M. In 1 L that is 0.07500 mol × 192.12 g/mol = 14.41 g.'
  because: The acid was in the 10.00 mL sample, so divide by that volume and not by the volume of base.
a: "0.07500 M citric acid\n14.41 g in 1 L"
check: "1 L of the drink could give 3 × 0.07500 = 0.2250 mol of H⁺. The sample is one hundredth of a liter, so it could give 0.002250 mol, the same as the OH⁻ added."
```

## The trap

Setting the molarity times volume of the acid equal to that of the base when they do not react one to one. For the lemon drink that gives 0.2250 M citric acid, three times too much.

## Other ways to see it

```quarry-ways
- label: As equal counts
  text: "20 mL of an HCl solution can match 40 mL of an NaOH solution with half the molarity. The volumes differ, and the number of H⁺ and of OH⁻ is the same. A titration compares counts, not volumes."
- label: As ions
  text: Write HNO₃ and KOH as ions. H⁺, NO₃⁻, K⁺ and OH⁻ go in; water, K⁺ and NO₃⁻ come out. Cancel K⁺ and NO₃⁻, and H⁺ + OH⁻ → H₂O is left. Start from HCl and Ba(OH)₂, and you end at the same line.
```

## Common mistakes

```quarry-counter
- wrong: At the equivalence point the volumes of acid and base are equal.
  why: The point is reached when the moles of H⁺ and OH⁻ match. A small volume at a high molarity can match a large volume at a low molarity.
  right: 'Compare moles: molarity × volume, times the number of H⁺ or OH⁻.'
- wrong: Acetic acid with NaOH has the net ionic equation H⁺(aq) + OH⁻(aq) → H₂O(l).
  why: Acetic acid is a weak acid. Nearly all of it is whole molecules, and those are what the OH⁻ meets.
  right: CH₃COOH(aq) + OH⁻(aq) → CH₃COO⁻(aq) + H₂O(l).
```

## Tips

- In water a hydrogen ion is attached to a water molecule, so many books write H₃O⁺ for H⁺(aq). The counting is the same.
- Equivalence is a count of moles. The mixture need not be neutral at that point: a weak acid with a strong base ends slightly basic, and a later unit explains why.

## Reminders

```quarry-remind
- skill: Molarity in millimoles
  text: Molarity × milliliters = millimoles, and millimoles ÷ milliliters = molarity. 0.1000 M × 34.50 mL = 3.450 mmol.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/ladder/rung-1-a-weak-acid-in-ions
  title: 'Rung 1: a weak acid in ions'
  q: Write the net ionic equation for acetic acid, CH₃COOH(aq), with NaOH(aq).
  steps:
  - do: 'Acetic acid stays whole: CH₃COOH(aq). NaOH is written Na⁺(aq) + OH⁻(aq).'
    because: Acetic acid is weak, so most of it is whole molecules. NaOH is a strong base.
  - do: The products are H₂O(l) and dissolved NaCH₃COO, written Na⁺(aq) + CH₃COO⁻(aq).
    because: Salts of sodium dissolve and come apart into ions.
  - do: 'Cancel Na⁺: CH₃COOH(aq) + OH⁻(aq) → CH₃COO⁻(aq) + H₂O(l).'
    because: Na⁺ is the same on both sides.
  a: CH₃COOH(aq) + OH⁻(aq) → CH₃COO⁻(aq) + H₂O(l)
  check: The charge is −1 on each side, and each side has 2 C, 5 H and 3 O.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/ladder/rung-2-one-to-one
  title: 'Rung 2: one to one'
  q: "20.00 mL of a nitric acid solution, HNO₃, takes 34.50 mL of 0.1000 M KOH to reach the equivalence point. What is the molarity of the acid?"
  steps:
  - do: 'KOH: 0.1000 M × 34.50 mL = 3.450 mmol. HNO₃: 3.450 mmol.'
    because: HNO₃ + KOH → KNO₃ + H₂O is one to one.
  - do: "3.450 mmol ÷ 20.00 mL = 0.1725 M."
    because: Millimoles over milliliters is the same as moles over liters.
  a: "0.1725 M HNO₃"
  check: The base took 34.50 ÷ 20.00 = 1.725 times the volume of the acid, so the molarity of the acid is 1.725 times 0.1000 M.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/ladder/rung-3-a-base-with-two-oh
  title: 'Rung 3: a base with two OH⁻'
  q: What volume of 0.0500 M Ba(OH)₂ neutralizes 30.0 mL of 0.0800 M HCl?
  steps:
  - do: 'HCl: 0.0800 M × 30.0 mL = 2.40 mmol of H⁺, so 2.40 mmol of OH⁻ is needed.'
    because: Each OH⁻ takes one H⁺.
  - do: 'Ba(OH)₂: 2.40 ÷ 2 = 1.20 mmol.'
    because: Each Ba(OH)₂ brings two OH⁻.
  - do: "1.20 mmol ÷ 0.0500 M = 24.0 mL."
    because: Millimoles divided by molarity gives milliliters.
  a: "24.0 mL"
  check: The base is 0.100 M in OH⁻. 0.100 × 24.0 = 2.40 mmol, equal to the H⁺.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/ladder/rung-4-something-left-over
  title: 'Rung 4: something left over'
  q: "40.0 mL of 0.150 M HCl is mixed with 25.0 mL of 0.100 M Ba(OH)₂, and the volumes add. Which is left over, H⁺ or OH⁻, and what is its molarity?"
  steps:
  - do: 'H⁺: 0.150 × 40.0 = 6.00 mmol. OH⁻: 2 × 0.100 × 25.0 = 5.00 mmol.'
    because: Each Ba(OH)₂ gives two OH⁻.
  - do: "6.00 − 5.00 = 1.00 mmol of H⁺ is left."
    because: They react one to one, and OH⁻ runs out first.
  - do: "1.00 mmol ÷ 65.0 mL = 0.0154 M."
    because: The H⁺ that is left is spread through the total volume.
  a: H⁺ is left over, at 0.0154 M
  check: 'Count the charge in the mixture: 1.00 mmol of H⁺ and 2.50 mmol of Ba²⁺ make 1.00 + 5.00 = 6.00 positive, and 6.00 mmol of Cl⁻ is negative.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/flash/what-is-the-net-ionic-equation
  q: What is the net ionic equation for HCl(aq) with KOH(aq)?
  a: H⁺(aq) + OH⁻(aq) → H₂O(l).
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/flash/what-is-the-equivalence-point-of
  q: equivalence point
  a: The moment when acid and base have met in exactly the proportions of the balanced equation is the equivalence point.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/flash/how-many-moles-of-naoh-neutralize
  q: How many moles of NaOH neutralize 1 mol of H₂SO₄?
  a: "2 mol, because each H₂SO₄ gives up two H⁺ to a strong base."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/neutralization-and-titration/flash/indicator
  q: indicator
  a: An indicator is a dye chosen to change color close to the equivalence point.
```
