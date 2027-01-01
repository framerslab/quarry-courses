---
id: "23c6d19d-b103-59b9-ad64-7c38364e65c9"
slug: formulas-from-combustion-analysis
title: Formulas from combustion analysis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Formulas from combustion analysis

## In plain words

After a picnic, the bin can tell you what was eaten: one wrapper for every sandwich, one for every pair of cookies. Chemists can find a formula the same way. An instrument built for the job burns a weighed sample in a stream of oxygen. Every carbon atom leaves in a molecule of CO₂, and every two hydrogen atoms leave in a molecule of H₂O. Catch both and weigh them, and you know how much carbon and hydrogen the sample held. If it held only carbon, hydrogen and oxygen, the rest of its mass was oxygen. This is **combustion analysis**, and it leads to the **empirical formula**, the smallest whole-number ratio of the atoms.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      S[Sample] --> B[Burn it]
      B --> C[CO₂: all C]
      B --> H[H₂O: all H]
  title: Combustion analysis
caption: One sample, two products to weigh. The CO₂ holds all of its carbon and the H₂O holds all of its hydrogen.
```

![Combustion analysis. Sample leads to Burn it. Burn it leads to CO₂: all C and H₂O: all H.](./assets/diagrams/formulas-from-combustion-analysis-picture-1.svg)

## Why it works

The oxygen in the CO₂ and the H₂O comes partly from the sample and partly from the gas it burned in, so the products cannot tell you how much oxygen the sample held. Carbon and hydrogen have one source only, the sample. That is why you find those two first and get the oxygen by subtraction. Dividing by the smallest number of moles then turns the amounts into a ratio, and a formula is a ratio of atoms.

## The rule

When the sample has burned completely, moles of C = moles of CO₂ = [[mass of CO₂|44.01 g/mol]]. Moles of H = 2 × moles of H₂O = 2 × [[mass of H₂O|18.02 g/mol]]. For a sample of C, H and O only, mass of O = mass of sample − mass of C − mass of H. Divide the moles of each element by the smallest of them, and clear any fraction by multiplying, to get the empirical formula.

## How to do it

1. Turn the mass of CO₂ into moles. The moles of C are the same number.
2. Turn the mass of H₂O into moles and double it. That is the number of moles of H.
3. Turn the moles of C and of H into grams, and subtract both from the mass of the sample. What is left is oxygen. If it is no larger than the error of the weighings, no oxygen was found, and the next steps go on without it.
4. Turn the grams of oxygen into moles.
5. Divide every number of moles by the smallest one. If a result is not close to a whole number, multiply all of them by the same small number: 2 for .5, 3 for .33 or .67, 4 for .25 or .75, 5 for .2, .4, .6 or .8.
6. If the molar mass is known, divide it by the mass of the empirical formula. The result says how many times the empirical formula fits into the molecule.

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/example
title: The scent of thyme
q: Thymol, which gives thyme its scent, holds only carbon, hydrogen and oxygen. Burning 0.4507 g of it gives 1.320 g of CO₂ and 0.3783 g of H₂O. Find its empirical formula.
steps:
- do: 'Carbon: 1.320 g ÷ 44.01 g/mol = 0.02999 mol of CO₂, so 0.02999 mol of C.'
  because: Each CO₂ holds one carbon atom.
- do: 'Hydrogen: 2 × 0.3783 g ÷ 18.02 g/mol = 0.04199 mol of H.'
  because: Each H₂O holds two hydrogen atoms.
- do: 'Grams: 0.02999 × 12.01 = 0.3602 g of C and 0.04199 × 1.008 = 0.0423 g of H. Oxygen: 0.4507 − 0.3602 − 0.0423 = 0.0482 g, which is 0.0482 ÷ 16.00 = 0.00301 mol.'
  because: Only C, H and O were present, so the mass that is left over is oxygen.
- do: 'Divide by 0.00301: C is 9.96, H is 13.95, O is 1.00. The formula is C₁₀H₁₄O.'
  because: The ratio of moles is the ratio of atoms. With no rounding on the way the same 9.96 and 13.95 come out. Small errors in the weighings explain why 9.96 is not exactly 10.
a: C₁₀H₁₄O
check: C₁₀H₁₄O has a molar mass of 150.2 g/mol, so 0.4507 g is 0.003001 mol. It should give 10 × 0.003001 × 44.01 = 1.321 g of CO₂ and 7 × 0.003001 × 18.02 = 0.3785 g of H₂O. Both are within 0.1% of the weighings, which rounding and measuring error explain.
```

## The trap

Forgetting that each H₂O holds two hydrogen atoms. Leaving out the 2 loses half of the hydrogen, and the missing grams then turn up as oxygen, so two parts of the formula come out wrong.

## Other ways to see it

```quarry-ways
- label: With one molecule
  text: 'Burn one molecule of C₃H₈ in your head. Its 3 carbon atoms make 3 CO₂, and its 8 hydrogen atoms make 4 H₂O. Now run it backward: 3 CO₂ mean 3 C, and 4 H₂O mean 2 × 4 = 8 H.'
- label: As a budget
  text: The mass of the sample is a fixed budget, spent on carbon, hydrogen and oxygen. Two of the three amounts come from the weighings, so the third is whatever is left of the budget.
```

## Common mistakes

```quarry-counter
- wrong: "1.320 g of CO₂ means that the sample held 1.320 g of carbon."
  why: Most of the mass of CO₂ is oxygen. Only 12.01 g in every 44.01 g is carbon.
  right: "1.320 ÷ 44.01 × 12.01 = 0.3602 g of carbon."
- wrong: A ratio of 1 to 1.5 rounds to 1 to 2.
  why: Careful weighings are not off by that much. 1.5 is the fraction [[3|2]].
  right: 'Multiply both by 2: the ratio is 2 to 3.'
```

## Tips

- The grams of C and H together can never be more than the grams of the sample.
- Keep at least four digits until you read off the ratio. Rounding 1.33 to 1.3 hides a ratio of 4 to 3.
- The subtraction gives oxygen only when nothing else is in the sample. Nitrogen, sulfur or chlorine has to be measured in a separate test.

## Reminders

```quarry-remind
- skill: Empirical and molecular formulas
  text: The empirical formula has the smallest whole numbers; the molecular formula counts the atoms of a real molecule. C₆H₁₂O₆ has the empirical formula CH₂O.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/ladder/rung-1-starting-from-moles
  title: 'Rung 1: starting from moles'
  q: A compound of carbon and hydrogen burns to 0.024 mol of CO₂ and 0.036 mol of H₂O. What is its empirical formula?
  steps:
  - do: 'C: 0.024 mol. H: 2 × 0.036 = 0.072 mol.'
    because: One C to a CO₂, two H to an H₂O.
  - do: "0.072 ÷ 0.024 = 3, so the formula is CH₃."
    because: Dividing by the smaller number shows 3 hydrogen atoms for each carbon atom.
  a: CH₃
  check: Two CH₃ units hold 2 C and 6 H, which make 2 CO₂ and 3 H₂O. And 0.024 to 0.036 is 2 to 3.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/ladder/rung-2-starting-from-grams
  title: 'Rung 2: starting from grams'
  q: Limonene, from orange peel, holds only carbon and hydrogen. Burning 0.5000 g of it gives 1.615 g of CO₂ and 0.5289 g of H₂O. Find its empirical formula.
  steps:
  - do: 'C: 1.615 ÷ 44.01 = 0.03670 mol. H: 2 × 0.5289 ÷ 18.02 = 0.05870 mol.'
    because: Grams of each product to moles, and two H for each H₂O.
  - do: "0.05870 ÷ 0.03670 = 1.60, so C to H is 1 to 1.6."
    because: Divide by the smaller number of moles.
  - do: 'Multiply both by 5: 5 to 8. The formula is C₅H₈.'
    because: "1.6 is too far from 2 to be a rounding error, and 5 × 1.6 = 8 is whole."
  a: C₅H₈
  check: C₅H₈ has 8 ÷ 5 = 1.6 H for each C, the ratio that was measured. And the carbon, 1.615 g × [[12.01|44.01]], is 0.4407 g, and the hydrogen, 0.5289 g × [[2 × 1.008|18.02]], is 0.0592 g. Together that is 0.4999 g, the whole sample within the error of the weighings, so no oxygen was found.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/ladder/rung-3-oxygen-by-subtraction
  title: 'Rung 3: oxygen by subtraction'
  q: Succinic acid, first made from amber, holds carbon, hydrogen and oxygen only. Burning 0.2952 g of it gives 0.4401 g of CO₂ and 0.1351 g of H₂O. Find its empirical formula.
  steps:
  - do: 'C: 0.4401 ÷ 44.01 = 0.01000 mol, which is 0.1201 g. H: 2 × 0.1351 ÷ 18.02 = 0.01499 mol, which is 0.0151 g.'
    because: Find the two elements that have only one source.
  - do: 'O: 0.2952 − 0.1201 − 0.0151 = 0.1600 g, which is 0.1600 ÷ 16.00 = 0.01000 mol.'
    because: What is left of the sample's mass is oxygen.
  - do: 'C to H to O is 1 to 1.5 to 1. Multiply by 2: C₂H₃O₂.'
    because: Half an atom makes no sense in a formula, and doubling clears the half.
  a: C₂H₃O₂
  check: C₂H₃O₂ has a mass of 59.04 g/mol, and 24.02 of it is carbon, 40.7%, and 32.00 is oxygen, 54.2%. In the sample 0.1201 ÷ 0.2952 = 40.7% and 0.1600 ÷ 0.2952 = 54.2%.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/ladder/rung-4-from-the-empirical-to-the-molecular-formula
  title: 'Rung 4: from the empirical to the molecular formula'
  q: The molar mass of succinic acid is 118.1 g/mol, and its empirical formula is C₂H₃O₂. Find its molecular formula, and write the balanced equation for its burning.
  steps:
  - do: "118.1 ÷ 59.04 = 2.00, so the molecule is 2 × C₂H₃O₂ = C₄H₆O₄."
    because: The mass of the empirical formula fits into the molar mass twice.
  - do: "4 C give 4 CO₂ and 6 H give 3 H₂O. Oxygen on the right: 8 + 3 = 11. The acid brings 4, so O₂ brings 7 atoms: [[7|2]] O₂."
    because: Balance C and H first and O₂ last.
  - do: 'Double everything: 2 C₄H₆O₄ + 7 O₂ → 8 CO₂ + 6 H₂O.'
    because: This clears the fraction.
  a: |-
    C₄H₆O₄
    2 C₄H₆O₄ + 7 O₂ → 8 CO₂ + 6 H₂O
  check: "2 × 59.04 ≈ 118.1 g/mol, the given molar mass. Left: 8 C, 12 H and 8 + 14 = 22 O. Right: 8 C, 12 H and 16 + 6 = 22 O."
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/flash/a-combustion-analysis-gives-0-15-mol
  q: A combustion analysis gives 0.15 mol of H₂O. How many moles of H did the sample hold?
  a: "0.30 mol, because each H₂O holds two H atoms."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/flash/how-do-you-find-the-oxygen
  q: How do you find the oxygen in a sample of C, H and O?
  a: 'By subtraction: mass of the sample minus mass of C minus mass of H.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/formulas-from-combustion-analysis/flash/why-can-the-co2-not-tell
  q: Why can the CO₂ not tell you how much oxygen the sample held?
  a: Part of its oxygen came from the gas the sample burned in.
```
