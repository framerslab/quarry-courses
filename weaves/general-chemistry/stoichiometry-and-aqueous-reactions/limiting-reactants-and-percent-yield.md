---
id: "41c7c04c-bab1-55e3-a16e-329262429beb"
slug: limiting-reactants-and-percent-yield
title: Limiting reactants and percent yield
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Limiting reactants and percent yield

## In plain words

A flashlight takes 3 batteries. With 5 flashlights and 12 batteries you can light 4 of them. The batteries run out, although there were more batteries than flashlights, and one flashlight is left dark. Reactants behave the same way. The one that runs out first is the **limiting reactant**, and what is left of the others is **in excess**. The limiting reactant sets the most product you could get, the **theoretical yield**. What you collect and weigh, the **actual yield**, is usually less: some product sticks to the glass, some starting material goes into other reactions, or the reaction stops short. The **percent yield** is the actual yield as a percentage of the theoretical yield.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Count
  - Before
  - After
  rows:
  - - Batteries
    - "12"
    - "0"
  - - Dark
    - "5"
    - "1"
  - - Lit
    - "0"
    - "4"
  focus:
  - 1
caption: Batteries, dark flashlights and lit flashlights. Twelve batteries light four flashlights. The marked batteries reach 0 first, so they are the limit, and one dark flashlight is in excess.
```

![Values compared in marked rows](./assets/diagrams/limiting-reactants-and-percent-yield-picture-1.svg)

## Why it works

The equation fixes the proportions, not the amounts you pour in. While every reactant is present the reaction can go on. When one is gone it stops, whatever is left of the rest. So the reactant that allows the fewest batches sets the amount of product. (This takes the reaction as running until one reactant is gone, with no other reaction beside it.) That need not be the one with the smallest mass or the fewest moles, because reactants are used up in different amounts: in WO₃ + 3 H₂ → W + 3 H₂O, three moles of hydrogen go for every mole of WO₃.

## The rule

For each reactant work out [[moles you have|its coefficient]]. The smallest result marks the limiting reactant. (If two share the smallest result, both run out together.) Theoretical yield = moles of limiting reactant × [[coefficient of product|coefficient of limiting reactant]] × molar mass of product. It is the mass you would get if the limiting reactant were used up completely, with no losses. Percent yield = [[actual yield|theoretical yield]] × 100%.

## How to do it

1. Balance the equation, and turn every given amount into moles.
2. Divide the moles of each reactant by its coefficient. The smallest result belongs to the limiting reactant.
3. From the moles of the limiting reactant, and no other, find the moles and then the mass of product. That is the theoretical yield.
4. For a leftover, find how many moles of the other reactant were used, and subtract them from the moles you had.
5. For the percent yield, divide the actual yield by the theoretical yield, both in the same unit, and multiply by 100%.

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/example
title: Tungsten for a lamp filament
q: 'In a factory, tungsten metal is made by heating tungsten oxide in hydrogen: WO₃(s) + 3 H₂(g) → W(s) + 3 H₂O(g). A batch starts with 50.0 g of WO₃ (231.84 g/mol) and 1.20 g of H₂ (2.016 g/mol). The limiting reactant is used up, some metal is lost in handling, and 34.0 g of W (183.84 g/mol) is collected. Find the limiting reactant, the theoretical yield, the percent yield and the mass of the other reactant left over.'
steps:
- do: 'Moles: 50.0 ÷ 231.84 = 0.2157 mol of WO₃, and 1.20 ÷ 2.016 = 0.5952 mol of H₂.'
  because: The equation compares moles, so both masses have to become moles.
- do: 'Batches: 0.2157 ÷ 1 = 0.2157 for WO₃, and 0.5952 ÷ 3 = 0.1984 for H₂. Hydrogen limits.'
  because: "0.1984 is the smaller result, although there are more moles of hydrogen than of WO₃."
- do: 'Theoretical yield: 0.5952 mol H₂ × [[1 mol W|3 mol H₂]] = 0.1984 mol W, and 0.1984 × 183.84 = 36.47 g, which is 36.5 g.'
  because: The product is worked out from the limiting reactant alone.
- do: 'Percent yield: [[34.0 g|36.47 g]] × 100% = 93.2%.'
  because: Actual over theoretical, with the extra digit kept until the end.
- do: 'Left over: 0.2157 − 0.1984 = 0.0173 mol of WO₃, and 0.0173 × 231.84 = 4.0 g.'
  because: One mole of WO₃ goes for each mole of W. The subtraction leaves only two digits that can be trusted.
a: |-
  Limiting reactant: H₂
  Theoretical yield: 36.5 g of W
  Percent yield: 93.2%
  Left over: 4.0 g of WO₃
check: The batch starts with 50.0 + 1.20 = 51.2 g. After the reaction there are 36.47 g of W, 0.5952 × 18.02 = 10.73 g of water and 4.0 g of WO₃, which is 51.2 g. And 93.2% of 36.47 g is 34.0 g, the metal collected.
```

## The trap

Picking the reactant with the smallest mass or the fewest moles. The tungsten batch has almost three times as many moles of hydrogen as of WO₃, and hydrogen is the limit all the same, because each WO₃ needs three H₂.

## Other ways to see it

```quarry-ways
- label: As batches
  text: One batch uses up exactly the amounts in the equation. Divide the moles you have by the coefficient, and you see how many batches each reactant allows. The reactant that allows the fewest is the limit.
- label: As two forecasts
  text: Work out the product twice, once from each reactant, as if the other were endless. Only the smaller forecast can come true. The larger one would need more of the other reactant than you have.
- label: As before, change and after
  text: Write the moles before the reaction, the change, and the moles after it. The changes always follow the coefficients. In the worked example they are −0.1984 for WO₃, −0.5952 for H₂ and +0.1984 for W, a ratio of 1 to 3 to 1.
  visual:
    kind: value_rows
    params:
      headings:
      - Moles
      - Before
      - After
      rows:
      - - WO₃
        - "0.2157"
        - "0.0173"
      - - H₂
        - "0.5952"
        - "0"
      - - W
        - "0"
        - "0.1984"
      focus:
      - 2
    caption: The tungsten batch of the worked example. The marked reactant, hydrogen, ends at 0, so it limits, and 0.0173 mol of WO₃ is left.
```

## Common mistakes

```quarry-counter
- wrong: "10.0 g of magnesium and 10.0 g of nitrogen are equal amounts, so nothing is left over."
  why: Equal grams are not equal moles, and the equation asks for 3 mol of Mg to 1 mol of N₂.
  right: The magnesium runs out and 6.2 g of nitrogen is left.
- wrong: A percent yield of 108% means that the reaction went better than planned.
  why: A reaction cannot make more than its theoretical yield. The extra mass is something else, often water or solvent in a product that was not dry, or an error in a weighing.
  right: Dry the product, purify it and weigh it again.
```

## Tips

- Work out a leftover in moles, and turn it into grams at the very end.
- To check a limiting reactant, ask how much of the other reactant it needs. You should have at least that much.

## Reminders

```quarry-remind
- skill: Balancing equations and stoichiometry
  text: The coefficients give the mole ratio. In 4 Li + O₂ → 2 Li₂O, moles of Li₂O = moles of Li × [[2|4]].
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/ladder/rung-1-moles-are-given
  title: 'Rung 1: moles are given'
  q: 'Lithium burns in oxygen: 4 Li + O₂ → 2 Li₂O. You have 6.0 mol of Li and 2.0 mol of O₂. Which one limits, and how many moles of Li₂O can form?'
  steps:
  - do: 'Batches: 6.0 ÷ 4 = 1.5 for Li, and 2.0 ÷ 1 = 2.0 for O₂. Lithium limits.'
    because: Lithium allows fewer batches.
  - do: 'Li₂O: 6.0 mol Li × [[2|4]] = 3.0 mol.'
    because: Two Li₂O form for every four Li.
  a: |-
    Lithium limits
    3.0 mol of Li₂O
  check: Making 3.0 mol of Li₂O takes 1.5 mol of O₂. There were 2.0 mol, so there was enough, with 0.5 mol left over.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/ladder/rung-2-equal-masses
  title: 'Rung 2: equal masses'
  q: "10.0 g of magnesium (24.31 g/mol) is heated in a closed furnace with 10.0 g of nitrogen (28.01 g/mol): 3 Mg + N₂ → Mg₃N₂. What mass of Mg₃N₂ (100.93 g/mol) can form?"
  steps:
  - do: 'Moles: 10.0 ÷ 24.31 = 0.4114 mol of Mg, and 10.0 ÷ 28.01 = 0.3570 mol of N₂.'
    because: Equal grams are not equal moles.
  - do: 'Batches: 0.4114 ÷ 3 = 0.1371 for Mg, and 0.3570 ÷ 1 = 0.3570 for N₂. Magnesium limits.'
    because: Three moles of Mg go into each batch.
  - do: "0.1371 mol of Mg₃N₂ × 100.93 g/mol = 13.8 g."
    because: One mole of Mg₃N₂ forms in each batch.
  a: "13.8 g of Mg₃N₂"
  check: The nitrogen used is 0.1371 × 28.01 ≈ 3.84 g, so 6.16 g is left. 13.84 g of product and 6.16 g of nitrogen make 20.0 g, the mass at the start.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/ladder/rung-3-from-a-yield-back-to-a-starting-mass
  title: 'Rung 3: from a yield back to a starting mass'
  q: 'Lime is made by roasting limestone: CaCO₃ → CaO + CO₂. A kiln runs at a 92.0% yield. What mass of CaCO₃ (100.09 g/mol) has to go in to collect 25.0 g of CaO (56.08 g/mol)?'
  steps:
  - do: 'Theoretical yield: 25.0 g ÷ 0.920 = 27.17 g of CaO.'
    because: The 25.0 g collected is only 92.0% of what must form on paper, so aim higher.
  - do: "27.17 ÷ 56.08 = 0.4845 mol of CaO, which takes 0.4845 mol of CaCO₃."
    because: The coefficients are 1 and 1.
  - do: "0.4845 mol × 100.09 g/mol = 48.5 g."
    because: Turn moles of CaCO₃ into grams.
  a: "48.5 g of CaCO₃"
  check: 'Forward: 48.5 ÷ 100.09 × 56.08 = 27.17 g of CaO at best, and 92.0% of 27.17 g is 25.0 g.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/ladder/rung-4-two-steps-in-a-row
  title: 'Rung 4: two steps in a row'
  q: A dye is made in two steps, A → B and B → C, one mole to one mole in each. The first step has a yield of 80.0% and the second of 75.0%. How many moles of C come from 0.500 mol of A, and what is the yield overall?
  steps:
  - do: 'After step 1: 0.500 × 0.800 = 0.400 mol of B.'
    because: One mole of A could give one mole of B, and 80.0% of it is collected.
  - do: 'After step 2: 0.400 × 0.750 = 0.300 mol of C.'
    because: The second step starts from the B you have, not from the B you hoped for.
  - do: 'Overall: 0.300 ÷ 0.500 = 0.600, or 60.0%.'
    because: The most you could get from 0.500 mol of A is 0.500 mol of C.
  a: "0.300 mol of C\n60.0% overall"
  check: "0.800 × 0.750 = 0.600. The yields of steps in a row multiply. They do not average."
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/flash/how-do-you-spot-the-limiting
  q: How do you spot the limiting reactant?
  a: Divide the moles of each reactant by its coefficient. The smallest result marks it.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/flash/the-theoretical-yield-is-40-0-g
  q: The theoretical yield is 40.0 g and the actual yield is 34.0 g. What is the percent yield?
  a: "85.0%, because 34.0 ÷ 40.0 = 0.850."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/limiting-reactants-and-percent-yield/flash/n2-3-h2-2
  q: 'N₂ + 3 H₂ → 2 NH₃. Which limits: 2 mol of N₂ or 5 mol of H₂?'
  a: H₂, because 5 ÷ 3 = 1.67 is less than 2 ÷ 1 = 2.
```
