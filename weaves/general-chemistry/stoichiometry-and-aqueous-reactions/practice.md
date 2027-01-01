---
id: ec7f6977-95f9-5b0c-ad91-cea6d5109456
slug: practice
title: 'Stoichiometry and aqueous reactions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Stoichiometry and aqueous reactions: practice

## Worked examples

```quarry-examples
- id: general-chemistry/stoichiometry-and-aqueous-reactions/example/how-pure-is-a-piece-of-limestone
  title: How pure is a piece of limestone
  q: 'A 5.000 g piece of limestone is dissolved in acid, and 1.980 g of CO₂ (44.01 g/mol) is given off: CaCO₃(s) + 2 HCl(aq) → CaCl₂(aq) + H₂O(l) + CO₂(g). Nothing else in the stone gives off a gas. What percentage of the stone is CaCO₃ (100.09 g/mol)?'
  steps:
  - do: 'CO₂: 1.980 ÷ 44.01 = 0.04499 mol.'
    because: The gas is what was measured, so start from it.
  - do: 'CaCO₃: 0.04499 mol, which is 0.04499 × 100.09 = 4.503 g.'
    because: One CaCO₃ gives one CO₂.
  - do: '[[4.503 g|5.000 g]] × 100% = 90.06%.'
    because: The percentage compares the CaCO₃ with the whole stone.
  a: "90.06% CaCO₃"
  check: "5.000 g of pure CaCO₃ would give 5.000 ÷ 100.09 × 44.01 = 2.1985 g of CO₂, and 1.980 ÷ 2.1985 = 0.9006."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/example/the-salt-in-a-sample-of-brine
  title: The salt in a sample of brine
  q: In a laboratory, silver nitrate solution is added to 25.00 mL of a sodium chloride solution until no more solid forms. The dried AgCl (143.32 g/mol) weighs 0.5732 g. What was the molarity of the sodium chloride?
  steps:
  - do: Ag⁺(aq) + Cl⁻(aq) → AgCl(s).
    because: Na⁺ and NO₃⁻ are spectators.
  - do: 'AgCl: 0.5732 ÷ 143.32 = 0.003999 mol, so there was 0.003999 mol of Cl⁻.'
    because: Each AgCl holds one Cl⁻, and enough silver was added to catch all of it.
  - do: "0.003999 mol ÷ 0.02500 L = 0.1600 M."
    because: The chloride was in the 25.00 mL sample, and each NaCl gives one Cl⁻.
  a: "0.1600 M NaCl"
  check: 'Backward, with one more digit: 0.15998 M × 25.00 mL = 3.9995 mmol, and 0.0039995 mol × 143.32 g/mol ≈ 0.5732 g of AgCl.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/example/the-nail-that-gets-heavier
  title: The nail that gets heavier
  q: 'An iron nail stands in 150.0 mL of 0.0800 M CuSO₄ until all the copper ions have reacted: Fe(s) + Cu²⁺(aq) → Fe²⁺(aq) + Cu(s). All the copper sticks to the nail. How much heavier or lighter is the nail? (Fe 55.85 g/mol, Cu 63.55 g/mol)'
  steps:
  - do: 'Cu²⁺: 0.0800 mol/L × 0.1500 L = 0.0120 mol.'
    because: The copper ions run out, so they set the amount. The nail has iron to spare.
  - do: 'Iron lost: 0.0120 × 55.85 = 0.6702 g. Copper gained: 0.0120 × 63.55 = 0.7626 g.'
    because: One iron atom goes into the water for each copper atom that comes out.
  - do: "0.7626 − 0.6702 = 0.0924 g."
    because: The nail loses the iron and keeps the copper.
  a: The nail is 0.0924 g heavier.
  check: Each mole exchanged adds 63.55 − 55.85 = 7.70 g, and 0.0120 × 7.70 = 0.0924 g.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/example/an-eggshell-and-the-acid-it-leaves-behind
  title: An eggshell and the acid it leaves behind
  q: "0.500 g of dry eggshell is stirred, by someone in goggles, into 60.00 mL of 0.2000 M HCl. Its CaCO₃ (100.09 g/mol) reacts: CaCO₃(s) + 2 HCl(aq) → CaCl₂(aq) + H₂O(l) + CO₂(g). The CO₂ is driven off, and the acid left over then takes 27.50 mL of 0.1000 M NaOH. What percentage of the shell is CaCO₃, if nothing else in it reacts with the acid?"
  steps:
  - do: 'HCl at the start: 0.2000 M × 60.00 mL = 12.00 mmol.'
    because: Molarity times milliliters gives millimoles.
  - do: 'HCl left over: 0.1000 M × 27.50 mL = 2.750 mmol.'
    because: HCl and NaOH react one to one, so the base counts the acid that the shell did not use.
  - do: 'HCl used by the shell: 12.00 − 2.75 = 9.25 mmol, so CaCO₃ is 9.25 ÷ 2 = 4.625 mmol.'
    because: Each CaCO₃ uses two HCl.
  - do: "0.004625 mol × 100.09 g/mol = 0.4629 g, and [[0.4629|0.500]] × 100% = 92.6%."
    because: Compare the CaCO₃ with the whole shell.
  a: "92.6% CaCO₃"
  check: "4.625 mmol × 100.09 mg/mmol ≈ 462.9 mg, which is 92.6% of 500 mg. It uses 2 × 4.625 = 9.25 mmol of HCl, and with the 2.75 mmol left over that makes 12.00 mmol, the acid at the start."
```

## Traps

```quarry-traps
- Using the coefficients of an equation on grams. Turn grams into moles first.
- Changing a subscript to make an equation balance. That names a different substance.
- Calling the reactant with the fewest grams or the fewest moles the limiting one. Divide moles by the coefficient first.
- Forgetting the 2 in moles of H = 2 × moles of H₂O.
- Multiplying a molarity by milliliters and reading the result as moles. It is millimoles.
- Using M_{1}V_{1} = M_{2}V_{2} for a reaction. It holds for a dilution.
- Splitting a solid or a weak acid into ions in an ionic equation.
```

## Quick checks

```quarry-quick
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/balance-fe2o3-co-fe
  q: Balance Fe₂O₃ + CO → Fe + CO₂.
  a: Fe₂O₃ + 3 CO → 2 Fe + 3 CO₂. Each CO takes away one O, and Fe₂O₃ has three.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/a-compound-of-carbon-and-hydrogen
  q: A compound of carbon and hydrogen burns to 0.30 mol of CO₂ and 0.30 mol of H₂O. What is its empirical formula?
  a: CH₂, because 0.30 mol of C goes with 2 × 0.30 = 0.60 mol of H.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/2-co-o2-2
  q: "2 CO + O₂ → 2 CO₂. With 3 mol of CO and 1 mol of O₂, which one limits?"
  a: O₂, because 1 ÷ 1 = 1 is less than 3 ÷ 2 = 1.5.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/water-is-added-to-50-ml
  q: Water is added to 50 mL of a 1.2 M solution until the volume is 200 mL. What is the new molarity?
  a: "0.30 M, because the volume is 4 times as large, and 1.2 ÷ 4 = 0.30."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/which-ions-are-spectators-when-k2so4-aq
  q: Which ions are spectators when K₂SO₄(aq) and Ba(NO₃)₂(aq) are mixed?
  a: K⁺ and NO₃⁻. Ba²⁺ and SO₄²⁻ form solid BaSO₄.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/how-many-millimoles-of-oh-neutralize
  q: How many millimoles of OH⁻ neutralize 10.0 mL of 0.200 M HBr?
  a: "2.00 mmol, because 0.200 × 10.0 = 2.00 mmol of H⁺, and each takes one OH⁻."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/what-is-the-oxidation-number-of
  q: What is the oxidation number of chromium in Cr₂O₇²⁻?
  a: "+6, because 2 × Cr + 7 × (−2) = −2 gives 2 × Cr = +12."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/quick/the-atoms-of-clo-2
  q: The atoms of ClO⁻ + 2 H⁺ → Cl⁻ + H₂O are balanced. How many electrons does it need, and on which side?
  a: "2 e⁻ on the left, because the charge is −1 + 2 = +1 on the left and −1 on the right."
```
