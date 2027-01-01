---
id: "01822b93-ee7c-5bc7-8de5-3b5dbcc62813"
slug: overview
title: Matter, atoms, and nomenclature
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - matter-measurement-and-sig-figs
  - dimensional-analysis-and-density
  - atomic-structure-isotopes-and-mass-spec
  - naming-ionic-compounds
  - naming-molecules-and-acids
  - inorganic-nomenclature-and-the-mole
  - percent-composition-and-empirical-formulas
---

# Matter, atoms, and nomenclature

## The story

Chemistry starts with two skills: saying exactly what a substance is, and saying exactly how much of it there is. This unit begins with measurement, so that every number carries the right unit and the right number of digits. It then goes inside the atom to its protons, neutrons and electrons, and shows how a mass spectrum reveals the isotopes behind an average atomic mass. Next come the names and formulas of ionic compounds, molecules and acids. The unit ends with the mole, which turns grams into numbers of particles and turns a table of percentages into a formula.

## In picture-book words

```quarry-eli5
text: |-
  A hardware store sells nails by weight. Nobody counts 300 of them. The clerk knows that one nail weighs 8 grams, puts 2,400 grams on the scale, and hands you the bag. Weighing is a way of counting when you know the weight of one piece.

  Chemists do the same with atoms, which are far too small to count by hand, or to see without a special microscope. They need to know what one atom of each kind weighs, and they need a very large counting unit, because even a pinch of anything holds more atoms than you could count in a million lifetimes.

  The store has labels on its drawers too, so that you go home with the right nails. Names and formulas are the labels of chemistry. This unit covers the scale, the pieces, the labels and the count, in that order.
visual:
  kind: stage_tiles
  params:
    stages:
    - - On the scale
      - "2,400 g"
    - - One nail
      - "8 g"
    - - "2,400 ÷ 8"
      - "300 nails"
  caption: The weight of all the nails divided by the weight of one is the number of nails.
```

## The plan

```quarry-plan
know:
- 'Multiplying and dividing: the fewest significant figures decide. Adding and subtracting: the last place that every number reaches decides.'
- The prefixes kilo 10³, centi 10⁻², milli 10⁻³, micro 10⁻⁶ and nano 10⁻⁹.
- Protons = Z, neutrons = A − Z, electrons = Z − charge.
- The common polyatomic ions with their charges, and which metals need a Roman numeral.
- Prefixes count atoms in molecules. Charges fix the numbers in ionic compounds.
- n = [[m|M]], and one mole is 6.022 × 10²³ particles.
rebuild:
- A conversion factor. Start from an equality such as 1 L = 1,000 mL and put the unit you want to remove on the opposite side of the line.
- An average atomic mass. It is a total mass divided by a number of atoms, so weight each isotope by its share.
- The formula of an ionic compound. Take the fewest ions whose charges add to zero.
- An empirical formula. Masses to moles, divide by the smallest, clear the fractions.
sheet:
- d = [[m|V]], and 1 mL = 1 cm³.
- Temperature in kelvins = temperature in °C + 273.15.
- Average atomic mass = the sum of (fraction × isotope mass).
- Number of particles N = n × 6.022 × 10²³.
- Molecular formula = k × empirical formula, with k = [[molar mass of the compound|molar mass of the empirical formula]].
- 'Average atomic masses: read them from a periodic table. Do not learn them.'
devices:
- -ate goes with -ic and has more oxygen. -ite goes with -ous and has less.
- 'Cat has a t, and t looks like a plus sign: a cation is positive.'
- 'For a formula from masses, four words in order: grams, moles, smallest, whole.'
```

## Refreshers

```quarry-refresh
id: general-chemistry/matter-atoms-and-nomenclature/refresh/scientific-notation-and-powers-of-ten
title: Scientific notation and powers of ten
plain: 'Scientific notation writes a positive number as a first part, at least 1 and less than 10, times a power of ten. 52,000 is 5.2 × 10⁴, because moving the point four places right in 5.2 gives 52,000. A small number has a negative power: 0.0031 is 3.1 × 10⁻³, because moving the point three places left in 3.1 gives 0.0031.'
why: Chemistry uses numbers such as 0.00000000000000000000007308 and 602,200,000,000,000,000,000,000. Nobody can count those zeros without a slip. A power of ten records once how far the decimal point moves, and then you add or subtract the powers instead of handling the zeros.
steps:
- 'The problem: work out (4.0 × 10⁵) × (6.0 × 10⁻²).'
- 'Multiply the first parts: 4.0 × 6.0 = 24. Powers of ten can be handled on their own, because the order of multiplying does not matter.'
- 'Add the powers: 5 + (−2) = 3, so the product is 24 × 10³.'
- "24 is not between 1 and 10. Write it as 2.4 × 10¹ and join the powers: 2.4 × 10⁴."
- 'Check without powers: 400,000 × 0.060 = 24,000, which is 2.4 × 10⁴.'
tryit:
- id: general-chemistry/matter-atoms-and-nomenclature/refresh/scientific-notation-and-powers-of-ten/try/write-0-000806-in-scientific-notation
  q: Write 0.000806 in scientific notation.
  a: "8.06 × 10⁻⁴. The point moves four places to the left in 8.06."
- id: general-chemistry/matter-atoms-and-nomenclature/refresh/scientific-notation-and-powers-of-ten/try/divide-9-0-10-by-3-0
  q: Divide 9.0 × 10²² by 3.0 × 10²³.
  a: "0.30. 9.0 ÷ 3.0 = 3.0, and 22 − 23 = −1, so the answer is 3.0 × 10⁻¹."
visual:
  kind: fntable
  params:
    in: power
    out: value
    x:
    - "10²"
    - "10¹"
    - "10⁰"
    - "10⁻¹"
    - "10⁻²"
    "y":
    - "100"
    - "10"
    - "1"
    - "0.1"
    - "0.01"
  caption: Each step to the right divides by ten and lowers the power by one, straight through 10⁰ = 1.
counter:
- wrong: "0.0045 = 4.5 × 10³."
  why: "4.5 × 10³ is 4,500. A positive power makes a number larger."
  right: "0.0045 = 4.5 × 10⁻³. A positive number below 1 has a negative power."
tips:
- Multiplying adds the powers, and dividing subtracts them.
- 'On a calculator use the EE or EXP key: 6.022 EE 23. Typing × 10 ^ separately invites errors when you divide.'
```

```quarry-refresh
id: general-chemistry/matter-atoms-and-nomenclature/refresh/percents-and-weighted-averages
title: Percents and weighted averages
plain: 'A percentage is a fraction with 100 underneath: 35% is [[35|100]], or 0.35. To take 35% of something, multiply it by 0.35. A weighted average uses such fractions to average groups of different sizes: multiply each value by the fraction of the whole that has it, then add.'
why: In a plain average every value counts once. If 9 people pay 10 dollars and 1 person pays 30, the plain average of the two prices is 20, but almost everyone paid 10. The total paid was 120 dollars by 10 people, so the average payment was 12. Weighting by fractions gives this directly.
steps:
- 'The problem: 80% of the eggs in a crate have a mass of 60 g and 20% have a mass of 70 g. What is the average mass of an egg?'
- 'Turn the percentages into fractions: 0.80 and 0.20. They add to 1, so every egg is covered.'
- 'Multiply each mass by its fraction: 0.80 × 60 = 48 and 0.20 × 70 = 14.'
- 'Add: 48 + 14 = 62 g.'
- 'Check with 10 eggs: 8 × 60 + 2 × 70 = 620 g, and 620 ÷ 10 = 62 g.'
tryit:
- id: general-chemistry/matter-atoms-and-nomenclature/refresh/percents-and-weighted-averages/try/what-is-12-of-250-g
  q: What is 12% of 250 g?
  a: "30 g, because 0.12 × 250 = 30."
- id: general-chemistry/matter-atoms-and-nomenclature/refresh/percents-and-weighted-averages/try/a-quarter-of-the-bricks-in
  q: A quarter of the bricks in a wall have a mass of 4 kg and the rest have a mass of 2 kg. What is the average mass of a brick?
  a: "2.5 kg, because 0.25 × 4 + 0.75 × 2 = 1 + 1.5."
visual:
  kind: value_rows
  params:
    headings:
    - Mass
    - Fraction
    - Product
    rows:
    - - "60 g"
      - "0.80"
      - "48 g"
    - - "70 g"
      - "0.20"
      - "14 g"
    - - Total
      - "1.00"
      - "62 g"
    focus:
    - 3
  caption: 'Each mass times its fraction, then the products added: the average egg is 62 g, nearer to the common 60 g.'
counter:
- wrong: "80% at 60 g and 20% at 70 g average to 65 g."
  why: "65 is halfway, which is right only when the two groups are the same size."
  right: "0.80 × 60 + 0.20 × 70 = 62 g."
tips:
- The fractions have to add to 1. Check that before you multiply.
```

## Vocabulary

```quarry-vocab
- id: general-chemistry/matter-atoms-and-nomenclature/term/matter
  term: matter
  plain: Anything that has mass and takes up space.
  like: Everything you could put in a box, the air in the box included.
  example: Water, air, a coin and a cake are matter. Light and sound are not.
  visual:
    kind: value_rows
    params:
      headings:
      - Matter
      - Not matter
      rows:
      - - water
        - light
      - - air
        - sound
      - - a coin
        - heat
      focus: []
    caption: Water, air and a coin have mass and take up space. Light, sound and heat do not.
- id: general-chemistry/matter-atoms-and-nomenclature/term/significant-figures
  term: significant figures
  plain: The digits of a number that its measurement supports. Zeros in front do not count, because they only place the decimal point.
  like: The part of a blurry photo that you can in fact read.
  example: "0.00830 m has three: 8, 3 and the final 0."
  visual:
    kind: value_rows
    params:
      headings:
      - Reading
      - Figures
      rows:
      - - "70.2 kg"
        - "3"
      - - "0.0702 kg"
        - "3"
      - - "70.20 kg"
        - "4"
      focus: []
    caption: Zeros in front add nothing. A final zero after the decimal point adds one.
- id: general-chemistry/matter-atoms-and-nomenclature/term/conversion-factor
  term: conversion factor
  plain: A fraction whose top and bottom are equal amounts in different units, so that multiplying by it changes the unit and not the amount.
  like: Changing a banknote for coins of the same total.
  example: '[[1,000 mL|1 L]] turns 0.75 L into 750 mL.'
  visual:
    kind: note
    params:
      lines:
      - "1 L = 1,000 mL"
      - "0.75 L × [[1,000 mL|1 L]] = 750 mL"
    caption: Liters stand on the top and on the bottom, so they cancel.
- id: general-chemistry/matter-atoms-and-nomenclature/term/dimensional-analysis
  term: dimensional analysis
  plain: Working a problem by lining up conversion factors so that every unit cancels except the one you want.
  like: Planning a trip by its changes of train, so that each train starts where the last one stopped.
  example: L → mL → g → kg finds the mass of a bottle of oil from its volume.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Start
        - "2.0 h"
      - - × 60 min/h
        - "120 min"
      - - × 60 s/min
        - "7,200 s"
    caption: Hours cancel, then minutes, and seconds are left.
- id: general-chemistry/matter-atoms-and-nomenclature/term/density
  term: density
  plain: 'The mass of one unit of volume of a material: mass divided by volume.'
  like: How tightly a suitcase is packed, whatever its size.
  example: "23 g of oil that fills 25 mL has a density of 23 ÷ 25 = 0.92 g/mL."
  visual:
    kind: note
    params:
      lines:
      - d = [[m|V]]
      - m = d × V
      - V = [[m|d]]
    caption: One relation, solved for each of its three letters.
- id: general-chemistry/matter-atoms-and-nomenclature/term/atomic-number
  term: atomic number
  plain: The number of protons in an atom's nucleus, written Z. It decides which element the atom is.
  like: 'The number on a house: change it and you are at another house.'
  example: Every atom with Z = 37 is rubidium.
  visual:
    kind: value_rows
    params:
      headings:
      - Element
      - Protons
      rows:
      - - krypton
        - "36"
      - - rubidium
        - "37"
      - - strontium
        - "38"
      focus:
      - 2
    caption: One proton more or less is a different element.
- id: general-chemistry/matter-atoms-and-nomenclature/term/isotope
  term: isotope
  aliases:
  - isotopes
  plain: One of the kinds of atom of an element. Isotopes of an element have the same number of protons and different numbers of neutrons.
  like: The same model of suitcase, one with an extra book inside.
  example: Rubidium-85 has 48 neutrons and rubidium-87 has 50. Both have 37 protons.
  visual:
    kind: value_rows
    params:
      headings:
      - Isotope
      - Protons
      - Neutrons
      rows:
      - - Rb-85
        - "37"
        - "48"
      - - Rb-87
        - "37"
        - "50"
      focus: []
    caption: The protons match. The neutrons do not.
- id: general-chemistry/matter-atoms-and-nomenclature/term/ion
  term: ion
  plain: An atom, or a group of joined atoms, with a charge because it has lost or gained electrons. A positive ion is a cation and a negative ion is an anion.
  like: A bank account that has gone above or below zero.
  example: Ba²⁺ is a barium atom that has lost two electrons.
  visual:
    kind: value_rows
    params:
      headings:
      - Symbol
      - Protons
      - Electrons
      rows:
      - - Ba
        - "56"
        - "56"
      - - Ba²⁺
        - "56"
        - "54"
      - - S
        - "16"
        - "16"
      - - S²⁻
        - "16"
        - "18"
      focus: []
    caption: Barium loses two electrons and sulfur gains two. The protons stay as they were.
- id: general-chemistry/matter-atoms-and-nomenclature/term/mass-spectrometry
  term: mass spectrometry
  aliases:
  - mass spectrum
  - mass spectrometer
  plain: 'A way to weigh atoms and molecules: turn them into ions, sort the ions by mass divided by charge, and chart how many there are of each.'
  like: A coin sorter that drops each kind of coin into its own tube.
  example: The mass spectrum of rubidium has a tall peak at 85 and a shorter one at 87.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Mass spectrum of rubidium
        data:
          values:
          - mz: "85"
            share: 72.17
          - mz: "87"
            share: 27.83
        mark: bar
        encoding:
          x:
            field: mz
            type: nominal
            title: m/z
          "y":
            field: share
            type: quantitative
            title: Share of the atoms (%)
    caption: With ions of 1+, where a peak stands gives the mass, and how tall it is gives the share.
- id: general-chemistry/matter-atoms-and-nomenclature/term/polyatomic-ion
  term: polyatomic ion
  plain: A group of atoms joined together that carries one charge as a unit and keeps its own name.
  like: A family that travels on one ticket.
  example: Ammonium, NH₄⁺, and sulfate, SO₄²⁻, make (NH₄)₂SO₄.
  visual:
    kind: smiles
    params:
      smiles: '[O-]S(=O)(=O)[O-]'
      formula: SO4(2-)
      name: Sulfate ion
    caption: One sulfur atom joined to four oxygen atoms, with a charge of 2− for the whole group.
- id: general-chemistry/matter-atoms-and-nomenclature/term/mole
  term: mole
  plain: 'A counting unit: exactly 6.02214076 × 10²³ particles, which may be atoms, molecules, ions or formula units.'
  like: A dozen, for things as small as atoms.
  example: One mole of calcium atoms has a mass of 40.078 g.
  visual:
    kind: fntable
    params:
      in: moles of H₂O
      out: grams
      x:
      - 0.5
      - 1
      - 2
      - 3
      "y":
      - "9.01"
      - "18.02"
      - "36.03"
      - "54.05"
    caption: Each mole of water adds 18.015 g. The masses are rounded to the hundredths.
- id: general-chemistry/matter-atoms-and-nomenclature/term/avogadro-constant
  term: Avogadro constant
  plain: The number of particles per mole, 6.022 × 10²³ per mole, written N_{A}. It turns moles into a count.
  like: The 12 in "12 eggs per dozen".
  example: "0.10 mol of helium is 0.10 × 6.022 × 10²³ = 6.0 × 10²² atoms."
  visual:
    kind: note
    params:
      lines:
      - N = n × N_{A}
      - "0.10 mol → 6.0 × 10²² atoms"
    caption: Moles times particles per mole gives particles.
- id: general-chemistry/matter-atoms-and-nomenclature/term/molar-mass
  term: molar mass
  plain: The mass of one mole of a substance, in grams per mole. Add the atomic masses of every atom in the formula.
  like: The weight printed on a full box of screws.
  example: 'CO₂: 12.011 + 2 × 15.999 = 44.009 g/mol.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "1 × C"
        - "12.011"
      - - "2 × O"
        - "31.998"
      - - CO₂
        - "44.009 g/mol"
    caption: One carbon and two oxygens add up to the molar mass of carbon dioxide.
- id: general-chemistry/matter-atoms-and-nomenclature/term/percent-composition
  term: percent composition
  plain: The share of a compound's mass that belongs to each of its elements, as percentages that add to 100%.
  like: The list of ingredients by weight on a packet.
  example: Water is 11.2% hydrogen and 88.8% oxygen by mass.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Water, by mass
        data:
          values:
          - element: hydrogen
            percent: 11.2
          - element: oxygen
            percent: 88.8
        mark: bar
        encoding:
          x:
            field: element
            type: nominal
            title: Element
          "y":
            field: percent
            type: quantitative
            title: Percent of the mass
    caption: Oxygen is one atom in three and 88.8% of the mass.
- id: general-chemistry/matter-atoms-and-nomenclature/term/empirical-formula
  term: empirical formula
  plain: The formula with the simplest whole-number ratio of the atoms in a compound.
  like: A fraction in lowest terms.
  example: C₂H₄ and C₄H₈ have the same empirical formula, CH₂.
  visual:
    kind: value_rows
    params:
      headings:
      - Molecular
      - Empirical
      rows:
      - - C₂H₄
        - CH₂
      - - C₄H₈
        - CH₂
      - - N₂O₄
        - NO₂
      - - H₂O
        - H₂O
      focus: []
    caption: Different molecules can share an empirical formula. When the counts share no factor, the two formulas are the same.
- id: general-chemistry/matter-atoms-and-nomenclature/term/molecular-formula
  term: molecular formula
  plain: The formula with the true number of each kind of atom in one molecule. It is a whole-number multiple of the empirical formula.
  like: The number of people at each table, when you had only been told the ratio.
  example: Empirical formula SCl with molar mass 135.0 g/mol means S₂Cl₂.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Molar mass
        - "135.0 g/mol"
      - - ÷ mass of SCl
        - "135.0 ÷ 67.51"
      - - Multiplier k
        - "2"
      - - Molecule
        - S₂Cl₂
    caption: The molar mass divided by the molar mass of SCl is 2, so the molecule holds the pattern twice.
```
