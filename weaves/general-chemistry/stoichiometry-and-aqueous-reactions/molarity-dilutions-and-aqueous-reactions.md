---
id: b06448ea-5b0e-5607-925b-1167c6e5ece3
slug: molarity-dilutions-and-aqueous-reactions
title: Molarity, dilutions, and dissolved ions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Molarity, dilutions, and dissolved ions

## In plain words

Stir a big spoonful of sugar into a cup of water, and the same spoonful into a pitcher. Both hold the same sugar, and the pitcher tastes weaker, because its sugar is spread through more liquid. What is dissolved, here the sugar, is the **solute**. The liquid it is dissolved in, here the water, is the **solvent**. Together they make a **solution**. How much solute a given amount of solution holds is its concentration. Chemists give it as the **molarity**: the moles of solute in each liter of solution. If the spoonful is 0.050 mol, and the cup ends up with 0.25 L of sweet water, that is 0.050 ÷ 0.25 = 0.20 mol in each liter, written 0.20 M. The pitcher, with 2.0 L, has 0.025 M. Know the molarity, and you can count out moles by measuring a volume.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Drink
  - Cup
  - Pitcher
  rows:
  - - Sugar
    - "0.050 mol"
    - "0.050 mol"
  - - Volume
    - "0.25 L"
    - "2.0 L"
  - - Molarity
    - "0.20 M"
    - "0.025 M"
  focus:
  - 3
caption: 'The same 0.050 mol of sugar in a cup and in a pitcher. The pitcher holds 8 times the volume, so its molarity is one eighth: 0.025 M against 0.20 M.'
```

![Values compared in marked rows](./assets/diagrams/molarity-dilutions-and-aqueous-reactions-picture-1.svg)

## Why it works

Counting the particles in a glass one by one is hopeless, and a volume can be read off a marked flask. Molarity joins the two: multiply it by a volume and you have moles, ready for the mole ratio of an equation. Adding water changes the volume and leaves the moles of solute where they were, so molarity × volume has the same value before and after a dilution. The definition says liters of solution, not liters of water, because the solute takes up room as well, and the total volume is what the line on a flask shows.

## The rule

Molarity = [[moles of solute|liters of solution]]. In letters, M = [[n|V]], so n = M × V and V = [[n|M]]. When only solvent is added, the moles do not change: M_{1}V_{1} = M_{2}V_{2}, with 1 for before and 2 for after. A salt that dissolves, comes apart completely and does not react further gives each ion in the number its formula shows: 0.10 M CaCl₂ is 0.10 M in Ca²⁺ and 0.20 M in Cl⁻.

## How to do it

1. Change milliliters to liters: divide by 1,000.
2. For a molarity, divide the moles of solute by the liters of solution.
3. For the moles in a solution, multiply its molarity by its liters.
4. For a dilution, use M_{1}V_{1} = M_{2}V_{2}. The two volumes need the same unit, and milliliters will do.
5. For the molarity of an ion, multiply by the number of that ion in the formula.
6. For a reaction, turn volume into moles, cross the mole ratio of the balanced equation, and turn moles into what the question asks.

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/example
title: A solution from a jar of crystals
q: You need 2.00 L of 0.0150 M magnesium sulfate. The jar holds Epsom salt, MgSO₄·7H₂O. The dot means that each MgSO₄ in the crystal comes with 7 water molecules, and the molar mass of the whole is 246.47 g/mol. What mass do you weigh out, and how do you finish the solution?
steps:
- do: 'Moles needed: 0.0150 mol/L × 2.00 L = 0.0300 mol.'
  because: Molarity times liters gives moles.
- do: 'Mass: 0.0300 mol × 246.47 g/mol = 7.39 g.'
  because: The water in the crystal is weighed along with the MgSO₄, so its mass belongs in the molar mass.
- do: Dissolve the crystals in about 1.5 L of water, then add water up to 2.00 L.
  because: The 2.00 L is the volume of the finished solution, not of the water you pour in.
a: "7.39 g of Epsom salt, dissolved and made up to 2.00 L"
check: 'Go backward: 7.39 g ÷ 246.47 g/mol ≈ 0.0300 mol, and 0.0300 mol ÷ 2.00 L = 0.0150 M.'
```

## The trap

Leaving a volume in milliliters. 0.150 M × 25.0 mL is not 3.75 mol. It is 0.150 mol/L × 0.0250 L = 0.00375 mol.

## Other ways to see it

```quarry-ways
- label: As a concentration that does not depend on how much you pour
  text: 'A 0.20 M solution has 0.20 mol in a whole liter, 0.10 mol in half a liter and 0.020 mol in 100 mL. Pour out as much as you like: the amount changes, and the molarity stays 0.20 M.'
  visual:
    kind: fntable
    params:
      in: Volume (L)
      out: Moles
      x:
      - 0.1
      - 0.25
      - 0.5
      - 1
      "y":
      - 0.02
      - 0.05
      - 0.1
      - 0.2
      eval:
      - 0.25
    caption: Moles in different volumes of a 0.20 M solution. The cup, 0.25 L, holds 0.05 mol.
- label: As a conversion factor
  text: "0.20 M is the fraction [[0.20 mol|1 L]]. It turns liters into moles. Upside down, [[1 L|0.20 mol]], it turns moles into liters."
- label: As a rectangle
  text: Draw a rectangle with the volume as its width and the molarity as its height. Its area is the moles of solute. Adding water makes the rectangle wider and lower and leaves the area as it was. That is a dilution.
```

## Going further

```quarry-parts
- title: What is in the water
  plain: When a salt dissolves, water molecules surround its ions and carry them off one by one. Sodium, potassium, calcium and iron salts that dissolve release free ions, such as Na⁺, K⁺, Ca²⁺ and Fe²⁺. Free ions let the water carry an electric current, so a solute that gives ions is called an **electrolyte**.
  facts:
  - 'Strong electrolyte: practically all of it is ions. Examples are salts that dissolve, strong acids such as HCl, and strong bases such as NaOH.'
  - 'Weak electrolyte: only part of it is ions, at everyday concentrations a small part, and the rest is whole molecules. Examples are acetic acid, the acid of vinegar, and ammonia.'
  - 'Nonelectrolyte: whole molecules only, no ions. Examples are sugar and ethanol.'
  visual:
    kind: value_rows
    params:
      headings:
      - Solute
      - Ions
      - Current
      rows:
      - - NaCl
        - all
        - strong
      - - Acetic acid
        - few
        - weak
      - - Sugar
        - none
        - as water
      focus: []
    caption: 'Three solutions of the same molarity, tested in the same way. Salt is a strong electrolyte, acetic acid a weak one, and sugar a nonelectrolyte: its solution carries no more current than the water alone.'
- title: Making up a solution
  plain: To make a solution of known molarity, weigh the solute and dissolve it in less water than you need. Let it come back to room temperature. Then add water until the solution reaches a line that marks the final volume, and mix it well. A flask with such a line is a volumetric flask.
  facts:
  - Do not measure out the final volume of water and drop the solute in. The solute changes the volume, so the total misses the line.
  - 'Diluting a concentrated acid, one with a high molarity, is different. Add the acid slowly to most of the water, stirring, and never pour water into the acid: the mixing gives off heat, and water that lands on the acid can boil at once and throw acid out.'
```

## Common mistakes

```quarry-counter
- wrong: To dilute 25 mL of stock to 500 mL, add 500 mL of water.
  why: That makes about 525 mL. The 500 mL is the total.
  right: Add water until the solution reaches 500 mL, which takes about 475 mL of it.
- wrong: M_{1}V_{1} = M_{2}V_{2} works for any two solutions that react.
  why: It says that the moles of one solute stay the same. In a reaction two different solutes meet, and the equation may ask for two moles of one to one mole of the other.
  right: Find moles with n = M × V, then use the mole ratio.
- wrong: "0.10 M Na₂SO₄ is 0.10 M in Na⁺."
  why: Each formula gives two Na⁺ and one SO₄²⁻.
  right: It is 0.20 M in Na⁺ and 0.10 M in SO₄²⁻.
```

## Tips

- Molarity times milliliters gives millimoles, written mmol. One mmol is 0.001 mol, and the mole ratio works for mmol as it does for mol.
- The letter M does two jobs. In a formula such as n = M × V it stands for the molarity, and after a number, as in 0.20 M, it is the unit mol/L. Read the unit aloud as moles per liter.

## Reminders

```quarry-remind
- skill: Balancing equations and stoichiometry
  text: 'The mole ratio of the balanced equation sits in the middle of every reaction between solutions: volume to moles, across the ratio, and moles to the answer.'
- skill: Limiting reactants and percent yield
  text: When two solutions meet and you know the molarity and the volume of both, find the moles of each and test which one limits.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/ladder/rung-1-a-bottle-and-a-glass
  title: 'Rung 1: a bottle and a glass'
  q: A 1.5 L bottle holds 0.30 mol of dissolved sugar. What is the molarity, and how many moles are in a 0.20 L glass poured from it?
  steps:
  - do: 'Molarity: 0.30 mol ÷ 1.5 L = 0.20 M.'
    because: Moles of solute over liters of solution.
  - do: 'The glass: 0.20 mol/L × 0.20 L = 0.040 mol.'
    because: The glass has the same molarity as the bottle.
  a: "0.20 M\n0.040 mol"
  check: The bottle fills 1.5 ÷ 0.20 = 7.5 glasses, and 7.5 × 0.040 = 0.30 mol, all of the sugar.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/ladder/rung-2-a-dilution
  title: 'Rung 2: a dilution'
  q: A stock bottle holds 5.00 M salt solution. How do you make 500.0 mL of 0.250 M solution from it?
  steps:
  - do: "5.00 M × V_{1} = 0.250 M × 500.0 mL."
    because: The moles of salt you take from the stock are the moles in the new solution.
  - do: V_{1} = [[0.250 × 500.0|5.00]] = 25.0 mL.
    because: Divide both sides by 5.00 M.
  - do: Measure 25.0 mL of stock and add water until the total is 500.0 mL.
    because: "500.0 mL is the volume after the water is in."
  a: "25.0 mL of stock, made up to 500.0 mL with water"
  check: The volume grows 500.0 ÷ 25.0 = 20 times, and the molarity falls 5.00 ÷ 0.250 = 20 times.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/ladder/rung-3-one-ion-from-two-salts
  title: 'Rung 3: one ion from two salts'
  q: "100.0 mL of 0.120 M CaCl₂ is mixed with 200.0 mL of 0.0900 M NaCl. No solid forms, and the volumes add. What is the molarity of Cl⁻ in the mixture?"
  steps:
  - do: 'From CaCl₂: 0.120 × 0.1000 × 2 = 0.0240 mol of Cl⁻.'
    because: Each CaCl₂ gives two Cl⁻.
  - do: 'From NaCl: 0.0900 × 0.2000 = 0.0180 mol of Cl⁻.'
    because: Each NaCl gives one Cl⁻.
  - do: (0.0240 + 0.0180) mol ÷ 0.3000 L = 0.140 M.
    because: All the Cl⁻ now shares the total volume.
  a: "0.140 M Cl⁻"
  check: Before mixing, Cl⁻ was 0.240 M in one solution and 0.0900 M in the other. There is twice as much of the second, and (0.240 + 2 × 0.0900) ÷ 3 = 0.140.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/ladder/rung-4-a-volume-from-a-reaction
  title: 'Rung 4: a volume from a reaction'
  q: Limescale in a kettle is mostly calcium carbonate. What volume of 0.150 M HCl, an acid to handle in goggles, uses up 1.25 g of CaCO₃ (100.09 g/mol)? CaCO₃(s) + 2 HCl(aq) → CaCl₂(aq) + H₂O(l) + CO₂(g)
  steps:
  - do: "1.25 g ÷ 100.09 g/mol = 0.01249 mol of CaCO₃."
    because: The solid is known by its mass, so its moles come from its molar mass.
  - do: "0.01249 mol × [[2 mol HCl|1 mol CaCO₃]] = 0.02498 mol of HCl."
    because: The equation asks for two HCl for each CaCO₃.
  - do: V = 0.02498 mol ÷ 0.150 mol/L = 0.167 L, or 167 mL.
    because: Moles divided by molarity gives liters.
  a: "167 mL"
  check: 'Go backward from the rounded answer: 0.167 L × 0.150 mol/L = 0.02505 mol of HCl, and half of that is 0.012525 mol of CaCO₃. 0.012525 mol × 100.09 g/mol = 1.254 g, which is 1.25 g to three figures.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/0-10-mol-of-solute-in-0-40
  q: "0.10 mol of solute in 0.40 L of solution: what is the molarity?"
  a: "0.25 M, because 0.10 ÷ 0.40 = 0.25."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/how-many-moles-are-in-20-0
  q: How many moles are in 20.0 mL of a 0.500 M solution?
  a: "0.0100 mol, because 0.500 × 0.0200 = 0.0100."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/what-stays-the-same-when-you
  q: What stays the same when you add water to a solution?
  a: The moles of solute.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/is-sugar-an-electrolyte
  q: Is sugar an electrolyte?
  a: No. It dissolves as whole molecules and gives no ions.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/what-is-the-molarity-of-no3
  q: What is the molarity of NO₃⁻ in 0.25 M Al(NO₃)₃?
  a: "0.75 M, because each formula gives three NO₃⁻."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/solute
  q: solute
  a: What is dissolved, here the sugar, is the solute.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/molarity-dilutions-and-aqueous-reactions/flash/solvent
  q: solvent
  a: The liquid it is dissolved in, here the water, is the solvent.
```
