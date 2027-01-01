---
id: adbb5f19-2591-59ff-a9dd-1bbd19901196
slug: overview
title: Stoichiometry and aqueous reactions
version: "1.0.0"
contentType: reference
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
  lessons:
  - balancing-equations-and-stoichiometry
  - formulas-from-combustion-analysis
  - limiting-reactants-and-percent-yield
  - molarity-dilutions-and-aqueous-reactions
  - precipitation-and-net-ionic-equations
  - neutralization-and-titration
  - oxidation-numbers-and-redox-reactions
  - redox-equations-from-half-reactions
---

# Stoichiometry and aqueous reactions

## The story

This unit turns a chemical equation into amounts. It starts with balancing and with the walk from grams of one substance to grams of another. It then runs that walk backward, to find a formula from what a sample leaves when it burns, and asks what happens when one reactant runs out first. The second half moves into water: molarity and dilution, solids that form when two solutions meet, acids and bases counted by titration, and reactions that pass electrons from one atom to another.

## In picture-book words

```quarry-eli5
text: |-
  A pancake recipe says that 2 cups of flour and 3 eggs make 8 pancakes. You can double it or halve it, and one look in the cupboard tells you which ingredient will run out first. A chemical equation is a recipe of that kind, with molecules in place of cups and eggs.

  Molecules are far too small to count one by one, so chemists weigh them. The mole is the link: it is a fixed number of particles, and for each substance that many particles weigh a known number of grams. Grams become moles, the recipe is applied to the moles, and the moles become grams again.

  Many reactions happen in water. If the label on a bottle says how many moles are in each liter, then measuring out a volume is another way of counting. With that you can find how much is dissolved in an unknown solution, the amount of solid that will form, and the number of electrons that change hands.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Weigh
      - grams of A
    - - ÷ molar mass
      - moles of A
    - - × mole ratio
      - moles of B
    - - × molar mass
      - grams of B
  caption: 'The walk that runs through the whole unit: from grams of A to moles of A, across to moles of B, and back to grams of B.'
```

## The plan

```quarry-plan
know:
- The coefficients of an equation count particles and moles, never grams.
- The limiting reactant has the smallest value of [[moles|coefficient]].
- Percent yield = [[actual yield|theoretical yield]] × 100%.
- Molarity = [[moles of solute|liters of solution]], so moles = molarity × liters.
- In an ionic equation, split strong electrolytes marked (aq) and nothing else.
- Oxidation is a loss of electrons, and reduction is a gain.
rebuild:
- 'The dilution formula. Rebuild it from one fact: added water does not change the moles of solute.'
- A net ionic equation. Rebuild it by writing out every ion and canceling what is on both sides.
- The oxygen in a combustion analysis, for a sample of C, H and O alone. Rebuild it as the mass of the sample that carbon and hydrogen do not explain.
- The ratio in a redox equation. Rebuild it by matching the electrons lost with the electrons gained.
sheet:
- If all of A reacts, mass of B = [[mass of A|molar mass of A]] × [[coefficient of B|coefficient of A]] × molar mass of B.
- Moles of C = moles of CO₂, and moles of H = 2 × moles of H₂O.
- M_{1}V_{1} = M_{2}V_{2}, for a dilution only.
- 'Strong acids: HCl, HBr, HI, HNO₃, HClO₄, H₂SO₄ for its first H⁺.'
- The solubility table and the table of oxidation numbers.
- 'A half-reaction in acid: other atoms, H₂O, H⁺, e⁻, in that order.'
devices:
- 'OIL RIG: Oxidation Is Loss, Reduction Is Gain.'
- Down to moles, across the ratio, back up to grams.
- 'Same on both sides: cancel it.'
```

## Refreshers

```quarry-refresh
id: general-chemistry/stoichiometry-and-aqueous-reactions/refresh/moles-from-mass-and-formula-subscripts
title: Moles from mass and formula subscripts
plain: The molar mass is the number of grams in one mole. Divide the grams you have by it, and you know how many moles you have. A subscript in the formula then says how many moles of one atom or ion come with each mole of the whole substance.
why: One mole of CaCl₂ is a fixed number of formula units, and each unit holds one Ca²⁺ and two Cl⁻. So there are twice as many Cl⁻ as units, and twice as many moles of Cl⁻ as moles of CaCl₂.
steps:
- 'The problem: how many moles of Cl⁻ are in 11.10 g of CaCl₂ (110.98 g/mol)?'
- 'Divide by the molar mass, so that grams cancel: [[11.10 g|110.98 g/mol]] = 0.1000 mol of CaCl₂.'
- 'Read the subscript: each CaCl₂ holds 2 Cl⁻.'
- 'Multiply: 0.1000 mol × 2 = 0.2000 mol of Cl⁻.'
- 'Check with the charges: 0.1000 mol of Ca²⁺ carries 0.2000 mol of positive charge, and 0.2000 mol of Cl⁻ carries the same amount of negative charge.'
tryit:
- id: general-chemistry/stoichiometry-and-aqueous-reactions/refresh/moles-from-mass-and-formula-subscripts/try/how-many-moles-of-oxygen-atoms
  q: How many moles of oxygen atoms are in 1.5 mol of CO₂?
  a: "3.0 mol, because each CO₂ holds 2 O atoms."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/refresh/moles-from-mass-and-formula-subscripts/try/how-many-moles-of-nh4-are
  q: How many moles of NH₄⁺ are in 0.25 mol of (NH₄)₂SO₄?
  a: "0.50 mol, because the 2 outside the bracket counts two NH₄⁺ in each formula."
visual:
  kind: stage_tiles
  params:
    stages:
    - - CaCl₂
      - "11.10 g"
    - - ÷ 110.98 g/mol
      - "0.1000 mol"
    - - × 2
      - "0.2000 mol Cl⁻"
  caption: Grams of CaCl₂ to moles of CaCl₂ first, then the subscript 2 gives the moles of Cl⁻.
counter:
- wrong: "0.1000 mol of CaCl₂ holds 0.1000 mol of Cl⁻."
  why: That counts the formula units, not the ions inside them.
  right: It holds 0.2000 mol of Cl⁻ and 0.1000 mol of Ca²⁺.
tips:
- 'Write what the moles are moles of: mol CaCl₂ and mol Cl⁻ are two different amounts.'
```

```quarry-refresh
id: general-chemistry/stoichiometry-and-aqueous-reactions/refresh/proportional-scaling-and-unit-ratios
title: Proportional scaling and unit ratios
plain: When two amounts always go together in the same ratio, you can find one from the other with a fraction. Write the ratio with its units, put the unit you want on top, and multiply. The unit you started with cancels.
why: The ratio 3 L white to 2 L blue says how much white goes with a given amount of blue. Dividing by the blue gives the white for 1 L of blue, 1.5 L, and multiplying by the blue you have gives the total.
steps:
- 'The problem: a paint is mixed from 3 L of white for every 2 L of blue. How much white goes with 7 L of blue?'
- 'Write the ratio with the unit you want on top: [[3 L white|2 L blue]].'
- 'Multiply: 7 L blue × [[3 L white|2 L blue]] = 10.5 L white.'
- 'Check: 10.5 ÷ 7 = 1.5 and 3 ÷ 2 = 1.5, the same ratio.'
tryit:
- id: general-chemistry/stoichiometry-and-aqueous-reactions/refresh/proportional-scaling-and-unit-ratios/try/5-screws-hold-2-shelves-how
  q: "5 screws hold 2 shelves. How many screws hold 6 shelves?"
  a: "15, because 6 × [[5|2]] = 15."
- id: general-chemistry/stoichiometry-and-aqueous-reactions/refresh/proportional-scaling-and-unit-ratios/try/write-45-0-ml-in-liters
  q: Write 45.0 mL in liters.
  a: "0.0450 L, because 45.0 mL × [[1 L|1,000 mL]] = 0.0450 L."
visual:
  kind: fntable
  params:
    in: Blue (L)
    out: White (L)
    x:
    - 2
    - 4
    - 6
    - 7
    "y":
    - 3
    - 6
    - 9
    - 10.5
    eval:
    - 7
  caption: Every column has the ratio 3 to 2. Under 7 L of blue stands 10.5 L of white.
counter:
- wrong: "7 L of blue is 5 L more than 2 L, so add 5 L to the white as well: 3 + 5 = 8 L."
  why: A ratio is kept by multiplying, not by adding. 8 ÷ 7 is about 1.14, not 1.5.
  right: "7 × [[3|2]] = 10.5 L."
tips:
- If the unit you started with does not cancel, the fraction is upside down.
```

## Vocabulary

```quarry-vocab
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/coefficient
  term: coefficient
  plain: The number in front of a formula in a chemical equation. It says how many of that particle, or how many moles of it, take part.
  like: The 3 in a recipe that says 3 eggs.
  example: In 2 H₂O₂ → 2 H₂O + O₂ the coefficients are 2, 2 and 1.
  visual:
    kind: note
    params:
      lines:
      - "2 H₂O₂ → 2 H₂O + O₂"
      - 'coefficients: 2, 2 and 1'
    caption: The large numbers in front are the coefficients. No number means 1.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/stoichiometry
  term: stoichiometry
  pronunciation: stoy-kee-OM-uh-tree
  plain: Working out how much of each substance reacts or forms, from the balanced equation.
  like: Working out the shopping list for 40 pancakes from a recipe for 8.
  example: From 4 Li + O₂ → 2 Li₂O, 8 mol of Li gives 4 mol of Li₂O.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Li
        - "8 mol"
      - - × 2 ÷ 4
        - "4 mol Li₂O"
    caption: In 4 Li + O₂ → 2 Li₂O, 2 mol of Li₂O form for every 4 mol of Li, so 8 mol of Li gives 4 mol of Li₂O.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/mole-ratio
  term: mole ratio
  plain: The ratio of the coefficients of two substances in a balanced equation. It turns moles of one into moles of the other.
  like: Three batteries to every flashlight.
  example: In 4 Li + O₂ → 2 Li₂O the mole ratio of Li₂O to Li is [[2|4]].
  visual:
    kind: fntable
    params:
      in: mol Li
      out: mol Li₂O
      x:
      - 4
      - 6
      - 8
      "y":
      - 2
      - 3
      - 4
    caption: Every column has the ratio 2 to 4.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/combustion-analysis
  term: combustion analysis
  plain: Finding a formula by burning a weighed sample and weighing the CO₂ and H₂O it gives.
  like: Counting wrappers to learn what was eaten.
  example: "0.024 mol of CO₂ and 0.036 mol of H₂O mean 0.024 mol of C and 0.072 mol of H."
  visual:
    kind: note
    params:
      lines:
      - "1 CO₂ shows 1 C"
      - "1 H₂O shows 2 H"
      - the rest of the mass is O
    caption: What each product tells you about a sample of C, H and O.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/limiting-reactant
  term: limiting reactant
  plain: The reactant that runs out first and so sets how much product can form.
  like: The batteries, when you have too few for your flashlights.
  example: With 6 mol of Li and 2 mol of O₂ in 4 Li + O₂ → 2 Li₂O, lithium limits.
  visual:
    kind: value_rows
    params:
      headings:
      - Moles
      - Before
      - After
      rows:
      - - Li
        - "6"
        - "0"
      - - O₂
        - "2"
        - "0.5"
      - - Li₂O
        - "0"
        - "3"
      focus:
      - 1
    caption: Lithium reaches 0 while 0.5 mol of O₂ is left, so lithium limits.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/theoretical-yield
  term: theoretical yield
  plain: The most product the limiting reactant could give if all of it reacted and nothing was lost.
  like: The number of cookies the dough should make, before anyone eats the dough.
  example: "6 mol of Li in 4 Li + O₂ → 2 Li₂O gives at most 3 mol of Li₂O."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Li, the limit
        - "6 mol"
      - - × 2 ÷ 4
        - "3 mol Li₂O"
    caption: 'The theoretical yield is worked out from the limiting reactant: 6 mol of Li gives at most 3 mol of Li₂O.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/percent-yield
  term: percent yield
  plain: The product you collected as a percentage of the theoretical yield.
  like: 'A test score: points earned out of points possible.'
  example: "34.0 g collected out of 40.0 g possible is 85.0%."
  visual:
    kind: note
    params:
      lines:
      - '[[34.0 g|40.0 g]] × 100% = 85.0%'
    caption: Actual yield over theoretical yield, times 100%.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/molarity
  term: molarity
  pronunciation: moh-LAR-ih-tee
  plain: The moles of solute in each liter of solution. Its unit, mol/L, is written M.
  like: How strong a drink is, whatever the size of the glass.
  example: "0.10 mol in 0.40 L of solution is 0.25 M."
  visual:
    kind: note
    params:
      lines:
      - M = [[moles of solute|liters of solution]]
      - '[[0.10 mol|0.40 L]] = 0.25 M'
    caption: Moles over liters of the finished solution.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/electrolyte
  term: electrolyte
  pronunciation: ih-LEK-truh-lite
  plain: A solute that gives ions in water, so that the solution carries an electric current.
  like: A crowd of messengers who can move, each carrying a charge.
  example: NaCl is a strong electrolyte, acetic acid is a weak one, and sugar is not an electrolyte.
  visual:
    kind: value_rows
    params:
      headings:
      - Kind
      - In water
      - Example
      rows:
      - - Strong
        - all ions
        - NaCl
      - - Weak
        - few ions
        - vinegar
      - - None
        - no ions
        - sugar
      focus: []
    caption: The larger the share of the solute that is ions, the stronger the electrolyte. The weak one in vinegar is acetic acid.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/precipitate
  term: precipitate
  pronunciation: prih-SIP-ih-tut
  plain: A solid that forms when ions from two solutions make a compound that hardly dissolves in water.
  like: Two guests from different groups who leave the party together.
  example: Ca²⁺ and CO₃²⁻ meet in water and leave it as solid CaCO₃.
  visual:
    kind: note
    params:
      lines:
      - Ca²⁺(aq) + CO₃²⁻(aq) → CaCO₃(s)
      - (s) marks the precipitate
    caption: Two dissolved ions become one solid.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/spectator-ion
  term: spectator ion
  plain: An ion that is dissolved before and after a reaction and takes no part in it.
  like: Someone in the audience while the actors are on stage.
  example: When CaCl₂(aq) and Na₂CO₃(aq) are mixed, Na⁺ and Cl⁻ are spectators.
  visual:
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
      - 3
      - 4
    caption: 'The marked ions, Na⁺ and Cl⁻, are the same before and after: they are the spectators.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/net-ionic-equation
  term: net ionic equation
  plain: An equation for a reaction in water that shows only the ions and substances that change.
  like: The cast list of a play, without the audience.
  example: Ni²⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s).
  visual:
    kind: note
    params:
      lines:
      - split into ions
      - cancel the spectators
      - Ni²⁺(aq) + 2 OH⁻(aq) → Ni(OH)₂(s)
    caption: What is left after the spectators cancel.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/neutralization
  term: neutralization
  plain: The reaction of an acid with a base. When both are strong, H⁺ and OH⁻ join to make water.
  like: Two halves of a ticket that fit together.
  example: HNO₃(aq) + KOH(aq) → KNO₃(aq) + H₂O(l).
  visual:
    kind: note
    params:
      lines:
      - H⁺(aq) + OH⁻(aq) → H₂O(l)
      - one to one
    caption: 'A strong acid with a strong base: each OH⁻ takes one H⁺.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/titration
  term: titration
  pronunciation: ty-TRAY-shun
  plain: Measuring an unknown amount by adding a solution of known molarity until the reaction is, as nearly as you can see, complete.
  like: Handing out counted cups until every guest has one.
  example: "3.450 mmol of KOH used up means 3.450 mmol of HNO₃ was there."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - KOH added
        - "34.50 mL"
      - - × 0.1000 M
        - "3.450 mmol"
      - - HNO₃, 1 to 1
        - "3.450 mmol"
    caption: The volume of KOH, the known solution, gives the millimoles of HNO₃, the unknown one.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/oxidation
  term: oxidation
  plain: A loss of electrons. The oxidation number of the atom goes up.
  like: Paying money out.
  example: 'Fe → Fe²⁺ + 2 e⁻: iron goes from 0 to +2.'
  visual:
    kind: note
    params:
      lines:
      - Fe → Fe²⁺ + 2 e⁻
      - "0 up to +2"
    caption: 'Oxidation Is Loss: the electrons are on the right.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/reduction
  term: reduction
  plain: A gain of electrons. The oxidation number of the atom goes down.
  like: Taking money in.
  example: 'Cu²⁺ + 2 e⁻ → Cu: copper goes from +2 to 0.'
  visual:
    kind: note
    params:
      lines:
      - Cu²⁺ + 2 e⁻ → Cu
      - "+2 down to 0"
    caption: 'Reduction Is Gain: the electrons are on the left.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/oxidation-number
  term: oxidation number
  plain: The charge an atom would have if the electrons of every bond belonged to the atom that pulls on them harder.
  like: An account that shows who paid and who was paid.
  example: In MnO₄⁻ each O is −2 and Mn is +7, because 7 − 8 = −1.
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      notation: false
      marks:
      - - -2
        - −2
      - - -2
        - H₂S
      - - 0
        - "0"
      - - 0
        - S
      - - 4
        - "4"
      - - 4
        - SO₂
      - - 6
        - "6"
      - - 6
        - SO₄²⁻
    caption: 'The oxidation number of sulfur in four formulas: −2, 0, +4 and +6.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/term/half-reaction
  term: half-reaction
  plain: 'One half of a redox reaction, written with its electrons: either the loss or the gain.'
  like: One page of a two-page account, the money out or the money in.
  example: Ni²⁺ + 2 e⁻ → Ni is the half that gains.
  visual:
    kind: note
    params:
      lines:
      - Al → Al³⁺ + 3 e⁻
      - Ni²⁺ + 2 e⁻ → Ni
    caption: 'The two halves of one reaction: aluminum loses electrons and nickel ions gain them.'
```
