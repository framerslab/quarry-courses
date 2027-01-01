---
id: "44b64206-0dc3-5e94-8555-6de861bfa770"
slug: precipitation-and-net-ionic-equations
title: Precipitation and net ionic equations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Precipitation and net ionic equations

## In plain words

Two guests who came to a party with different friends leave together, and everyone else stays. Two salt solutions can do the same when you mix them. Each brings its own ions. If an ion from one bottle and an ion from the other make a compound that hardly dissolves in water, the two leave the solution as a solid, called a **precipitate**. The ions that stay dissolved and take no part are **spectator ions**. Leave them out, and you have the **net ionic equation**, which shows only what changes. Mix calcium chloride with sodium carbonate, and chalk forms: Ca²⁺(aq) + CO₃²⁻(aq) → CaCO₃(s).

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Ion
  - Before
  - After
  rows:
  - - Ca²⁺
    - in water
    - in solid
  - - CO₃²⁻
    - in water
    - in solid
  - - Na⁺
    - in water
    - in water
  - - Cl⁻
    - in water
    - in water
  focus:
  - 1
  - 2
caption: Solutions of CaCl₂ and Na₂CO₃ are mixed. The marked ions, Ca²⁺ and CO₃²⁻, leave the water as solid CaCO₃. Na⁺ and Cl⁻ are in the water before and after, so they are spectators.
```

![Values compared in marked rows](./assets/diagrams/precipitation-and-net-ionic-equations-picture-1.svg)

## Why it works

In a solution of a salt that dissolves, each ion moves on its own. Water with sodium chloride in it and water with sodium nitrate in it hold the same sodium ions. So what matters is which ions are present, not which bottle they came from. Which pairs of ions form a solid is found by experiment, and the table collects the results. Ions that look the same on both sides of the arrow have not reacted, so taking them away loses nothing about the change.

## The rule

Three equations describe the same reaction. The **molecular equation** shows whole formulas. The **complete ionic equation** shows every strong electrolyte marked (aq) as separate ions and leaves solids, liquids, gases and weak electrolytes whole. The **net ionic equation** is what remains when the ions that are the same on both sides are canceled. In each of them the atoms and the total charge match on the two sides.

## How to do it

1. List the ions in each solution.
2. Pair the positive ion of each solution with the negative ion of the other, and look up both new pairs in the table.
3. If both pairs are soluble, no solid forms. If a pair is insoluble, expect a solid at the strengths used in this lesson, near 0.1 M. A solid forms only when the mixture holds more of the two ions than the water can keep dissolved, so very dilute solutions can stay clear. (A few pairs react in another way, such as Al³⁺ with CO₃²⁻, but none in this lesson.) Write its formula so that the charges add up to zero, and mark it (s).
4. Write the molecular equation and balance it.
5. Split every strong electrolyte marked (aq) into ions, multiplying by coefficients and subscripts.
6. Cancel what is the same on both sides. If the coefficients left share a factor, divide by it. Check the atoms and the charge.

## Table

```quarry-table
head:
- Ion
- Its compounds are
- Exceptions to know
rows:
- - Na⁺, K⁺, NH₄⁺
  - soluble
  - very few, and none in this unit
- - NO₃⁻
  - soluble
  - none among common salts
- - Cl⁻, Br⁻, I⁻
  - soluble
  - insoluble or nearly so with Ag⁺, Pb²⁺ and Hg₂²⁺, the mercury(I) ion, a pair of atoms
- - SO₄²⁻
  - soluble
  - insoluble with Ba²⁺, Sr²⁺ and Pb²⁺; dissolves a little with Ca²⁺ and Ag⁺
- - OH⁻
  - insoluble
  - soluble with Li⁺, Na⁺, K⁺, Rb⁺, Cs⁺, Sr²⁺ and Ba²⁺; dissolves a little with Ca²⁺; with NH₄⁺ it makes NH₃ and water, and no solid
- - CO₃²⁻, PO₄³⁻
  - insoluble
  - soluble with Na⁺, K⁺, Rb⁺, Cs⁺ and NH₄⁺
```

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/example
title: A green solid
q: 'Solutions of nickel(II) nitrate, Ni(NO₃)₂, and potassium hydroxide, KOH, are mixed. (On paper: nickel salts are poisonous, and potassium hydroxide burns skin.) Does a solid form? Write the molecular, the complete ionic and the net ionic equation.'
steps:
- do: 'New pairs: Ni²⁺ with OH⁻, and K⁺ with NO₃⁻. Ni(OH)₂ is insoluble and KNO₃ is soluble, so solid Ni(OH)₂ forms.'
  because: In the table hydroxides are insoluble with a few exceptions, and nickel is not one of them.
- do: 'Molecular: Ni(NO₃)₂(aq) + 2 KOH(aq) → Ni(OH)₂(s) + 2 KNO₃(aq).'
  because: Ni²⁺ needs two OH⁻ to bring its charge to zero, so two KOH are needed.
- do: 'Complete ionic: Ni²⁺(aq) + 2 NO₃⁻(aq) + 2 K⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s) + 2 K⁺(aq) + 2 NO₃⁻(aq).'
  because: The three compounds marked (aq) are strong electrolytes. The solid stays whole.
- do: 'Net ionic: Ni²⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s).'
  because: "2 K⁺ and 2 NO₃⁻ stand on both sides, so they cancel."
a: |-
  Yes: solid nickel(II) hydroxide forms.
  Ni(NO₃)₂(aq) + 2 KOH(aq) → Ni(OH)₂(s) + 2 KNO₃(aq)
  Ni²⁺(aq) + 2 NO₃⁻(aq) + 2 K⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s) + 2 K⁺(aq) + 2 NO₃⁻(aq)
  Ni²⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s)
check: In the net ionic equation the charge on the left is 2 + 2 × (−1) = 0, and the solid has no charge. Each side has 1 Ni, 2 O and 2 H.
```

## The trap

Splitting the solid. CaCO₃(s) stays whole in every equation, because its ions are held together in the crystal. Split only the strong electrolytes marked (aq).

## Other ways to see it

```quarry-ways
- label: As actors and audience
  text: The spectator ions sit in the room before the play and after it, and nothing happens to them. The net ionic equation is the cast list.
- label: With other bottles
  text: Take calcium nitrate in place of calcium chloride, and potassium carbonate in place of sodium carbonate. The same white solid forms, and the net ionic equation is the same, letter for letter. Only the spectators have changed.
```

## Common mistakes

```quarry-counter
- wrong: Ag⁺(aq) + CO₃²⁻(aq) → AgCO₃(s).
  why: The charge on the left is 1 − 2 = −1, and a solid salt has no charge.
  right: "2 Ag⁺(aq) + CO₃²⁻(aq) → Ag₂CO₃(s)."
- wrong: Mixing NaCl(aq) and KNO₃(aq) gives Na⁺(aq) + NO₃⁻(aq) → NaNO₃(aq).
  why: All four ions are free before the mixing and free after it. Everything cancels.
  right: There is no reaction, and no net ionic equation to write.
```

## Tips

- Insoluble means that very little dissolves, not that nothing does. A later unit measures how little.
- Na⁺, K⁺, NH₄⁺ and NO₃⁻ are the usual spectators when a solid forms.

## Reminders

```quarry-remind
- skill: Formulas from charges
  text: 'The charges in a compound add up to zero: one Ni²⁺ needs two OH⁻, so the formula is Ni(OH)₂.'
- skill: Limiting reactants
  text: Divide the moles of each reactant by its coefficient. The smallest result limits.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/ladder/rung-1-solid-or-no-solid
  title: 'Rung 1: solid or no solid'
  q: 'On paper, because barium chloride is poisonous: which of these mixtures gives a solid, (a) NaNO₃(aq) with KCl(aq), or (b) MgSO₄(aq) with BaCl₂(aq)?'
  steps:
  - do: (a) The new pairs are NaCl and KNO₃. Both are soluble, so nothing happens.
    because: Compounds of Na⁺ and K⁺ dissolve.
  - do: (b) The new pairs are MgCl₂ and BaSO₄. BaSO₄ is insoluble, so a solid forms.
    because: Barium is one of the exceptions in the sulfate row.
  a: |-
    (a) no solid
    (b) solid BaSO₄
  check: (a) Na⁺ with Cl⁻ and K⁺ with NO₃⁻ are both in soluble rows, with no exception. (b) Ba²⁺ is an exception in the sulfate row, and the charges 2 and −2 of the solid add up to zero.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/ladder/rung-2-a-ratio-that-is-not-one-to-one
  title: 'Rung 2: a ratio that is not one to one'
  q: Write the net ionic equation for mixing silver nitrate, AgNO₃(aq), and sodium carbonate, Na₂CO₃(aq).
  steps:
  - do: The new pairs are Ag⁺ with CO₃²⁻ and Na⁺ with NO₃⁻. The carbonate is insoluble, and its formula is Ag₂CO₃.
    because: Two Ag⁺ balance the charge of one CO₃²⁻.
  - do: "2 AgNO₃(aq) + Na₂CO₃(aq) → Ag₂CO₃(s) + 2 NaNO₃(aq)."
    because: The solid needs two Ag⁺, so two AgNO₃.
  - do: 'Split, and cancel 2 Na⁺ and 2 NO₃⁻: 2 Ag⁺(aq) + CO₃²⁻(aq) → Ag₂CO₃(s).'
    because: Sodium and nitrate ions stay dissolved throughout.
  a: "2 Ag⁺(aq) + CO₃²⁻(aq) → Ag₂CO₃(s)"
  check: 'Charge: 2 × 1 − 2 = 0 on the left, and 0 for the solid. Atoms: 2 Ag, 1 C and 3 O on each side.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/ladder/rung-3-how-much-solid
  title: 'Rung 3: how much solid'
  q: On paper again, 25.0 mL of 0.320 M Ni(NO₃)₂ is mixed with 75.0 mL of 0.140 M KOH. What mass of Ni(OH)₂ (92.71 g/mol) forms? Use Ni²⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s).
  steps:
  - do: 'Ni²⁺: 0.320 M × 25.0 mL = 8.00 mmol. OH⁻: 0.140 M × 75.0 mL = 10.5 mmol.'
    because: Molarity times milliliters gives millimoles.
  - do: "8.00 ÷ 1 = 8.00 and 10.5 ÷ 2 = 5.25. OH⁻ limits, and 5.25 mmol of Ni(OH)₂ forms."
    because: Each Ni(OH)₂ takes two OH⁻.
  - do: "0.00525 mol × 92.71 g/mol = 0.487 g."
    because: "5.25 mmol is 0.00525 mol."
  a: "0.487 g of Ni(OH)₂"
  check: "5.25 mmol of solid takes 2 × 5.25 = 10.5 mmol of OH⁻, all there was, and 5.25 of the 8.00 mmol of Ni²⁺. And 0.487 g ÷ 92.71 g/mol = 0.00525 mol."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/ladder/rung-4-what-stays-dissolved
  title: 'Rung 4: what stays dissolved'
  q: In rung 3, 25.0 mL of 0.320 M Ni(NO₃)₂ and 75.0 mL of 0.140 M KOH gave 5.25 mmol of solid Ni(OH)₂. The final volume is 100.0 mL. Find the molarity of each ion left in the water, taking the solid as completely undissolved.
  steps:
  - do: 'Ni²⁺: 2.75 mmol ÷ 100.0 mL = 0.0275 M. OH⁻: practically none.'
    because: The OH⁻ ran out, and 8.00 − 5.25 = 2.75 mmol of Ni²⁺ is left.
  - do: 'K⁺: 10.5 mmol ÷ 100.0 mL = 0.105 M.'
    because: KOH brought one K⁺ with each OH⁻, and K⁺ is a spectator.
  - do: 'NO₃⁻: 2 × 8.00 = 16.0 mmol, and 16.0 ÷ 100.0 = 0.160 M.'
    because: Each Ni(NO₃)₂ brought two NO₃⁻.
  a: |-
    Ni²⁺ 0.0275 M
    K⁺ 0.105 M
    NO₃⁻ 0.160 M
    OH⁻ practically 0
  check: 'A solution has no charge overall. Positive: 2 × 2.75 + 10.5 = 16.0 mmol of charge. Negative: 16.0 mmol. They match.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/flash/what-is-a-precipitate
  q: What is a precipitate?
  a: A solid that forms when ions from two solutions make a compound that hardly dissolves.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/flash/what-is-a-spectator-ion
  q: What is a spectator ion?
  a: An ion that stays dissolved and takes no part in the reaction.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/flash/write-the-net-ionic-equation-for
  q: Write the net ionic equation for Pb(NO₃)₂(aq) with Na₂SO₄(aq).
  a: Pb²⁺(aq) + SO₄²⁻(aq) → PbSO₄(s).
- id: general-chemistry/stoichiometry-and-aqueous-reactions/precipitation-and-net-ionic-equations/flash/which-substances-do-you-split-into
  q: Which substances do you split into ions in a complete ionic equation?
  a: Strong electrolytes marked (aq), and nothing else.
```
