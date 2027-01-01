---
id: c9b30816-2aa3-5648-82ed-619dcaf878ac
slug: practice
title: 'Matter, atoms, and nomenclature: practice'
version: "1.0.0"
contentType: exercise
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
---

# Matter, atoms, and nomenclature: practice

## Worked examples

```quarry-examples
- id: general-chemistry/matter-atoms-and-nomenclature/example/the-thickness-of-a-coat-of-varnish
  title: The thickness of a coat of varnish
  q: A tin holds 0.500 L of varnish and covers exactly 8 m² of floor with an even wet coat. How thick is the coat, in micrometers?
  steps:
  - do: 'Plan: volume = area × thickness, so thickness = [[volume|area]].'
    because: The coat is a very flat box with an area of 8 m².
  - do: "0.500 L × [[1,000 cm³|1 L]] × ([[1 m|100 cm]])³ = 5.00 × 10⁻⁴ m³."
    because: 'The area is in square meters, so the volume has to be in cubic meters. The length factor is cubed: 100³ = 10⁶.'
  - do: '[[5.00 × 10⁻⁴ m³|8 m²]] = 6.25 × 10⁻⁵ m.'
    because: m³ divided by m² leaves m, a length.
  - do: "6.25 × 10⁻⁵ m × [[1 µm|10⁻⁶ m]] = 62.5 µm."
    because: Micro means 10⁻⁶. The area is given as exact, so 0.500 L sets three significant figures.
  a: "62.5 µm"
  check: 'Go back: 62.5 × 10⁻⁶ m × 8 m² = 5.00 × 10⁻⁴ m³, which is 500 cm³, or 0.500 L.'
- id: general-chemistry/matter-atoms-and-nomenclature/example/molecules-in-a-dropper-of-glycerol
  title: Molecules in a dropper of glycerol
  q: Glycerol, C₃H₈O₃, is a syrupy liquid with a density of 1.26 g/mL. How many molecules are in 1.50 mL of it?
  steps:
  - do: "1.50 mL × [[1.26 g|1 mL]] = 1.89 g."
    because: Moles come from a mass, and density turns the volume into one.
  - do: M = 3(12.011) + 8(1.008) + 3(15.999) = 92.094 g/mol.
    because: Add every atom in the formula.
  - do: "1.89 g × [[1 mol|92.094 g]] = 0.02052 mol."
    because: Grams cancel. An extra digit is kept for the next step.
  - do: "0.02052 mol × 6.022 × 10²³ per mole = 1.24 × 10²² molecules."
    because: Moles cancel, and the volume and the density have three significant figures.
  a: "1.24 × 10²² molecules"
  check: One molecule has an average mass of 92.094 ÷ (6.022 × 10²³) = 1.529 × 10⁻²² g, and 1.89 g ÷ (1.529 × 10⁻²² g) = 1.24 × 10²².
- id: general-chemistry/matter-atoms-and-nomenclature/example/which-metal-is-in-the-oxide
  title: Which metal is in the oxide?
  q: A metal X always forms X³⁺ ions. Its oxide is 47.07% oxygen by mass. Which metal is it, and what are the formula and the name of the oxide?
  steps:
  - do: X³⁺ and O²⁻ make X₂O₃.
    because: Two 3+ and three 2− both come to 6.
  - do: One mole of X₂O₃ holds 3 × 15.999 = 47.997 g of oxygen, so its molar mass is 47.997 ÷ 0.4707 = 101.97 g/mol.
    because: The oxygen is 47.07% of the whole, so the whole is the oxygen divided by 0.4707.
  - do: The two X together are 101.97 − 47.997 = 53.97 g, so one X is 26.99 g/mol.
    because: What is not oxygen is metal, and the formula has two metal atoms.
  - do: The closest metal is aluminum, 26.982 g/mol. The oxide is Al₂O₃, aluminum oxide.
    because: Aluminum is always 3+, which fits, and it needs no numeral.
  a: |-
    Aluminum
    Al₂O₃, aluminum oxide
  check: Al₂O₃ has M = 53.964 + 47.997 = 101.961 g/mol, and 47.997 ÷ 101.961 = 47.07% oxygen.
- id: general-chemistry/matter-atoms-and-nomenclature/example/a-sour-solid-from-percentages-and-a-peak
  title: A sour solid, from percentages and a peak
  q: The compound that makes green apples sour is 35.83% carbon, 4.51% hydrogen and 59.66% oxygen by mass. In a mass spectrum, the peak of its whole molecules, as 1+ ions, is at m/z 134. What is its molecular formula?
  steps:
  - do: 'In 100 g: C 35.83 ÷ 12.011 = 2.983 mol, H 4.51 ÷ 1.008 = 4.474 mol, O 59.66 ÷ 15.999 = 3.729 mol.'
    because: Masses become moles, using the mass of single atoms.
  - do: 'Divide by 2.983: C 1.00, H 1.50, O 1.25.'
    because: Carbon is the scarcest, so it becomes 1.
  - do: 'Multiply by 4: C 4, H 6, O 5. The empirical formula is C₄H₆O₅.'
    because: Multiplying by 2 clears 1.50 and leaves 2.50. Quarters need 4.
  - do: C₄H₆O₅ has a mass of 48.044 + 6.048 + 79.995 = 134.087 u, and the peak is at 134, so the multiplier k is 1.
    because: For a 1+ ion, m/z is close to the mass of the molecule in u, close enough to tell one empirical formula from two.
  a: C₄H₆O₅, the same as the empirical formula
  check: Carbon in C₄H₆O₅ is 48.044 ÷ 134.087 = 35.83%, and oxygen is 79.995 ÷ 134.087 = 59.66%.
```

## Traps

```quarry-traps
- Letting an exact number, such as 1,000 mL in 1 L or 3 counted scoops, cut the digits of an answer.
- 'Using 100 cm = 1 m once for a volume. A volume needs the factor three times: 1 m³ = 10⁶ cm³.'
- Changing the protons when an ion forms. A charge counts electrons lost or gained.
- Taking the small number after a metal for its charge. The charge comes from the anions.
- Leaving the prefixes off a molecule that needs them, such as N₂O₄, or giving an ionic compound the prefixes and leaving out the charge.
- Using 15.999 g/mol for oxygen gas, which is O₂ and has a molar mass of 31.998 g/mol.
- Reading mass percentages as a ratio of atoms. Go through moles first.
```

## Quick checks

```quarry-quick
- id: general-chemistry/matter-atoms-and-nomenclature/quick/a-scale-shows-1-060-kg
  q: A scale shows 1.060 kg. How many significant figures is that, and how do you write it in grams in scientific notation without losing any?
  a: Four, and 1.060 × 10³ g. Written as 1,060 g, the final zero would be unclear.
- id: general-chemistry/matter-atoms-and-nomenclature/quick/a-cube-of-wood-is-10-0
  q: A cube of wood is 10.0 cm along each edge and has a mass of 6.40 × 10² g. What is its density?
  a: "0.640 g/cm³. Its volume is 10.0³ = 1.00 × 10³ cm³, and 6.40 × 10² ÷ (1.00 × 10³) = 0.640."
- id: general-chemistry/matter-atoms-and-nomenclature/quick/which-has-more-neutrons-tin-120
  q: 'Which has more neutrons: tin-120 (50 protons) or iodine-127 (53 protons)?'
  a: Iodine-127, with 127 − 53 = 74. Tin-120 has 120 − 50 = 70.
- id: general-chemistry/matter-atoms-and-nomenclature/quick/silver-is-51-8-silver-107
  q: 'Silver is 51.8% silver-107 and 48.2% silver-109. Estimate from the mass numbers: is its average atomic mass a little below or a little above 108 u?'
  a: 'A little below: 0.518 × 107 + 0.482 × 109 = 107.96. The two are almost equally common, and the lighter one has the edge. A periodic table gives 107.87 u.'
- id: general-chemistry/matter-atoms-and-nomenclature/quick/name-cr-o-and-n-o
  q: Name Cr₂O₃ and N₂O₃.
  a: Chromium(III) oxide and dinitrogen trioxide. Chromium is a metal with more than one common ion, so its charge is given. Nitrogen and oxygen are nonmetals, so the atoms are counted.
- id: general-chemistry/matter-atoms-and-nomenclature/quick/the-anion-clo-is-called-hypochlorite
  q: The anion ClO⁻ is called hypochlorite. What are the name and the formula of its acid?
  a: Hypochlorous acid, HClO. The ending -ite becomes -ous, and one H⁺ cancels the charge 1−.
- id: general-chemistry/matter-atoms-and-nomenclature/quick/which-holds-more-atoms-10-g
  q: 'Which holds more atoms: 10 g of helium or 10 g of copper?'
  a: 'Helium. Its atoms are lighter, so more of them make up 10 g: about 2.5 mol (10 ÷ 4.0026), against about 0.16 mol of copper (10 ÷ 63.546).'
- id: general-chemistry/matter-atoms-and-nomenclature/quick/a-compound-has-the-empirical-formula
  q: A compound has the empirical formula CH₂O and a molar mass of 90.08 g/mol. What is its molecular formula?
  a: C₃H₆O₃. CH₂O has a molar mass of 30.026 g/mol, and 90.08 ÷ 30.026 = 3.00.
```
