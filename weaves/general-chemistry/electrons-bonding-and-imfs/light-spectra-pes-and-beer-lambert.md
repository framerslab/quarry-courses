---
id: e98adc20-64d9-58c0-a95b-d92b974b62ff
slug: light-spectra-pes-and-beer-lambert
title: Light, spectra, PES, and Beer-Lambert
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Light, spectra, PES, and Beer-Lambert

## In plain words

How much dye is in a sports drink? Which gas is glowing in a sign? Light can answer both. Every kind of atom and molecule deals with light in its own way, so the light that comes out of a sample is a readout of what is inside it. This lesson reads matter three ways. A thin gas of single atoms, made to glow, gives off a few sharp colors, a **line spectrum**, and each color marks a jump between two energy levels of the atom. **Photoelectron spectroscopy** (PES) knocks electrons out of atoms with high-energy photons and sorts them by how tightly each was held. And a colored solution removes part of a beam of light: the **Beer-Lambert law** says that the absorbance, a measure of how much light is removed, grows in step with the concentration, so a light meter can measure molarity.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Absorbance against concentration
    description: A straight line through the origin. The absorbance is 0.150, 0.300 and 0.450 at concentrations of 0.020, 0.040 and 0.060 mM.
    data:
      values:
      - c: 0
        A: 0
      - c: 0.02
        A: 0.15
      - c: 0.04
        A: 0.3
      - c: 0.06
        A: 0.45
    layer:
    - mark: line
      encoding:
        x:
          field: c
          type: quantitative
          title: Concentration (mM)
        "y":
          field: A
          type: quantitative
          title: Absorbance A
    - mark: point
      encoding:
        x:
          field: c
          type: quantitative
        "y":
          field: A
          type: quantitative
caption: Three standard solutions, at 0.020, 0.040 and 0.060 mM, read A = 0.150, 0.300 and 0.450. They lie on one straight line through the origin with slope 7.5 per mM, so a reading of 0.360 belongs to 0.048 mM.
```

![Absorbance against concentration. Absorbance A by Concentration (mM). 0 at 0, 0.15 at 0.02, 0.3 at 0.04 and 0.45 at 0.06.](./assets/diagrams/light-spectra-pes-and-beer-lambert-picture-1.svg)

## Why it works

An electron held in an atom can have only certain energies, called levels. To move up, the atom must take in exactly the difference between two levels, and when it drops straight back by giving out light, that light is one photon with exactly that difference. Fixed levels mean fixed photon energies, and so fixed colors. PES uses the photoelectric effect on single atoms: the photon's energy minus the electron's kinetic energy is the energy that held the electron. Absorbance grows with concentration because more dissolved particles in the light's path means more chances for a photon to be absorbed.

## The rule

Line spectrum: the photon's energy equals the gap between two levels, hν = E_{upper} − E_{lower}. For hydrogen, E_{n} = −[[2.18 × 10⁻¹⁸ J|n²]] for n = 1, 2, 3 and so on. PES: binding energy = hν − KE. In the idealized spectra used here each peak is one group of electrons, and its height is proportional to the number of electrons in the group. Beer-Lambert law: A = εbc, where A is the absorbance, ε the molar absorptivity, b the path length through the solution and c the molarity. A graph of absorbance against concentration is a straight line through the origin, and its slope is ε · b.

## How to do it

1. Line spectrum: subtract the two level energies to get the photon's energy, then find the wavelength with λ = [[hc|E]].
2. PES: read the peaks from the highest binding energy, the electrons nearest the nucleus, to the lowest. For an atom past hydrogen in its lowest-energy arrangement, with photons strong enough to reach every electron, scale the heights so that the innermost peak, 1s, counts as 2, then add them to count the electrons. In a neutral atom that total is the atomic number.
3. Beer-Lambert with ε known: c = [[A|εb]].
4. Beer-Lambert with standard solutions: measure A for solutions of known c, find the slope of the line, then divide the unknown's A by the slope.
5. Measure every solution in the same cuvette at the same wavelength, so that ε and b stay fixed.

## Table

```quarry-table
head:
- What is measured
- What it tells you
- Rule
rows:
- - The colors a glowing gas gives off
  - The gaps between the atom's energy levels
  - hν = E_{upper} − E_{lower}
- - The kinetic energies and the numbers of electrons knocked out by photons
  - How tightly each group of electrons is held, and how many are in the group
  - binding energy = hν − KE
- - The light a solution removes
  - The concentration of the colored substance
  - A = εbc
```

## Worked example

```quarry-example
title: An unknown from a calibration line
q: Three standard solutions of a food dye are measured in the same 1.00 cm cuvette. The table gives each concentration c and its absorbance A. A sports drink that contains the same dye, and nothing else that takes up this light, reads A = 0.360. Find the slope of the line, the dye's concentration in the drink, and ε.
visual:
  kind: fntable
  params:
    in: c (mM)
    out: A
    x:
    - 0.02
    - 0.04
    - 0.06
    "y":
    - 0.15
    - 0.3
    - 0.45
  caption: 'The three standards: 0.020, 0.040 and 0.060 mM read A = 0.150, 0.300 and 0.450.'
  given: true
steps:
- do: Slope = [[0.450 − 0.150|0.060 mM − 0.020 mM]] = [[0.300|0.040 mM]] = 7.5 mM⁻¹.
  because: Slope is the change in A divided by the change in c, read from the first and last columns of the table.
- do: 'Test the middle column: 7.5 mM⁻¹ × 0.040 mM = 0.300.'
  because: Beer-Lambert says A = (εb)c with nothing added, so every point must fit A = slope × c. The middle standard does.
- do: c = [[A|slope]] = [[0.360|7.5 mM⁻¹]] = 0.048 mM.
  because: The drink lies on the same line, so its absorbance divided by the slope is its concentration.
- do: ε = [[slope|b]] = [[7.5 mM⁻¹|1.00 cm]] = 7.5 mM⁻¹·cm⁻¹ = 7.5 × 10³ M⁻¹·cm⁻¹.
  because: The slope is εb. One mM is 10⁻³ M, so 1 mM⁻¹ is 10³ M⁻¹.
a: |-
  Slope: 7.5 mM⁻¹
  Concentration in the drink: 0.048 mM, which is 4.8 × 10⁻⁵ M
  ε = 7.5 × 10³ M⁻¹·cm⁻¹
check: "0.360 lies between the standards' 0.300 and 0.450, so the answer must lie between 0.040 and 0.060 mM, and 0.048 mM does. Forward: (7.5 × 10³ M⁻¹·cm⁻¹)(1.00 cm)(4.8 × 10⁻⁵ M) = 0.360."
id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/example
```

## The trap

Mixing up the two axes of a photoelectron spectrum. The position of a peak along the energy axis says how tightly its electrons are held. The height says how many there are. The matching slip with Beer-Lambert is to use the fraction of light that gets through as if it were A: half of the light getting through is A = 0.30, not 0.50.

## Other ways to see it

```quarry-ways
- label: As a staircase
  text: You can stand on step 2 or step 3 of a staircase, never on step 2.5. A ball that drops from step 3 to step 2 always loses the same amount of energy. In the same way every hydrogen atom whose electron drops from level 3 to level 2 gives out the same photon, so the gas shows a sharp line and not a smear of colors.
- label: As sunglasses
  text: 'Suppose one pair of plain gray sunglasses, not polarized, passes a tenth of the light of every color. Stack a second pair like it and, with reflections left out, a tenth of that tenth gets through: one hundredth. Each equal layer cuts the light by the same factor. Absorbance counts the layers, not the light: A = 1 for one pair and A = 2 for two. Doubling the concentration acts like doubling the layers, which is why A, and not the light itself, follows a straight line.'
```

## Going further

```quarry-parts
- title: 'Line spectra: the steps of an atom'
  plain: A sealed tube of thin hydrogen gas glows when a high voltage drives a current through it, which is work for trained hands. Spread that light with a prism and you see a few sharp lines, not a rainbow. Each line is one size of step down the atom's energy staircase. The levels are numbered n = 1, 2, 3 and so on from the lowest up. Their energies are negative because zero is set at an electron that has escaped from the atom.
  facts:
  - 'Hydrogen''s levels: E_{n} = −[[2.18 × 10⁻¹⁸ J|n²]]. That gives −21.80 × 10⁻¹⁹ J for n = 1, −5.450 × 10⁻¹⁹ J for n = 2 and −2.422 × 10⁻¹⁹ J for n = 3.'
  - 'Emission: the electron drops straight to a lower level and the atom gives out one photon. (An atom can also lose the energy in a collision, with no light.) Absorption: the atom takes in one photon and the electron rises.'
  - The drop from n = 3 to n = 2 releases (5.450 − 2.422) × 10⁻¹⁹ J = 3.028 × 10⁻¹⁹ J. Then λ = [[1.986 × 10⁻²⁵ J·m|3.028 × 10⁻¹⁹ J]] = 6.56 × 10⁻⁷ m = 656 nm, hydrogen's red line.
  - Every element has its own set of levels, so its lines identify it the way a fingerprint identifies a person.
  visual:
    kind: note
    params:
      lines:
      - E_{3} = −2.422 × 10⁻¹⁹ J
      - E_{2} = −5.450 × 10⁻¹⁹ J
      - E_{1} = −21.80 × 10⁻¹⁹ J
      - "3 → 2 releases 3.028 × 10⁻¹⁹ J: 656 nm"
    caption: Hydrogen's first three energy levels, highest on top. The drop from level 3 to level 2 releases 3.028 × 10⁻¹⁹ J as one red photon of 656 nm.
  example:
    title: Hydrogen's blue-green line
    q: In a hydrogen atom an electron drops from n = 4 to n = 2. Find the wavelength of the photon the atom gives out.
    steps:
    - do: E_{4} = −[[2.18 × 10⁻¹⁸ J|16]] = −1.3625 × 10⁻¹⁹ J, and E_{2} = −[[2.18 × 10⁻¹⁸ J|4]] = −5.450 × 10⁻¹⁹ J.
      because: The level formula, with n² = 16 and n² = 4.
    - do: Photon energy = E_{4} − E_{2} = (−1.3625 + 5.450) × 10⁻¹⁹ J = 4.0875 × 10⁻¹⁹ J.
      because: The atom loses the difference between the upper and the lower level, and the photon carries it away.
    - do: λ = [[hc|E]] = [[1.986 × 10⁻²⁵ J·m|4.0875 × 10⁻¹⁹ J]] = 4.86 × 10⁻⁷ m = 486 nm.
      because: E = [[hc|λ]], solved for λ.
    a: "486 nm, a blue-green line"
    check: The measured line is at 486.1 nm. The 4-to-2 step is bigger than the 3-to-2 step, so its wavelength must be shorter than 656 nm, and it is.
    id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/parts/line-spectra-the-steps-of-an-atom/example
- title: 'PES: counting electrons by how tightly they are held'
  plain: 'Shine photons of one known, high energy on a gas of atoms and measure how fast each ejected electron flies out. A slow electron was held tightly: most of the photon''s energy went into freeing it. The results are drawn as peaks. A peak''s position is the binding energy of one group of electrons. In an idealized spectrum, the kind drawn here, its height tells how many electrons are in that group. In a real one the count takes some correcting.'
  facts:
  - Binding energy = hν − KE. This is the photoelectric equation with the binding energy in the place of the work function.
  - Binding energies are often given for a mole of atoms, in MJ/mol. 1 MJ is 10⁶ J.
  - 'Read one peak: with photons of 120.0 MJ/mol, an electron that flies out with 36.0 MJ/mol was held by 120.0 − 36.0 = 84.0 MJ/mol. That is the first of the three peaks of neon in the picture.'
  - The peak with the highest binding energy belongs to the electrons closest to the nucleus. In every atom past hydrogen, in its lowest state, that innermost group holds 2 electrons, and the other heights are scaled from it.
  - All electrons of one group are held almost equally tightly. The next lesson gives the groups their names.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Neon's photoelectron spectrum
        description: Three bars. At 84.0 MJ/mol the height is 2 electrons, at 4.68 MJ/mol it is 2 electrons, and at 2.08 MJ/mol it is 6 electrons.
        data:
          values:
          - peak: "84.0"
            electrons: 2
          - peak: "4.68"
            electrons: 2
          - peak: "2.08"
            electrons: 6
        mark: bar
        encoding:
          x:
            field: peak
            type: nominal
            sort: null
            title: Binding energy (MJ/mol)
          "y":
            field: electrons
            type: quantitative
            title: Electrons
    caption: 'Neon''s three peaks. From the most tightly held electrons to the least: 2 electrons at 84.0 MJ/mol, 2 at 4.68 and 6 at 2.08, which is 10 electrons in all.'
  example:
    title: Naming an element from its peaks
    q: The idealized photoelectron spectrum of a gas of single, neutral atoms has five peaks. Scaled so that the innermost peak stands for its 2 electrons, the heights from the highest binding energy to the lowest are 2, 2, 6, 2 and 5. Which element is it?
    steps:
    - do: 'Add the heights: 2 + 2 + 6 + 2 + 5 = 17 electrons.'
      because: Each height counts the electrons in one group, and every electron of the atom is in some group.
    - do: 'A neutral atom with 17 electrons has 17 protons, so its atomic number is 17: chlorine.'
      because: In a neutral atom the electrons equal the protons in number, and the proton count names the element.
    a: Chlorine, Cl
    check: 'The first three heights, 2, 2 and 6, match neon''s whole spectrum. Chlorine has neon''s 10 electrons and 7 more: 10 + 7 = 17.'
    id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/parts/pes-counting-electrons-by-how-tightly-they-are-held/example
- title: 'Beer-Lambert: absorbance and concentration'
  plain: A spectrophotometer sends light of one wavelength through a solution and compares the light that goes in with the light that comes out. The solution sits in a small clear container, usually 1.00 cm wide, called a cuvette. The instrument reports the **absorbance**, A. The pure solvent in the same cuvette is read first and set to A = 0. The more colored particles the beam meets, the higher A climbs, and the climb is a straight line.
  facts:
  - A = log([[I_{0}|I]]), the base-10 logarithm of the light that comes through the pure solvent over the light that comes through the solution. A = 1 means one tenth of the light gets through, and A = 2 means one hundredth.
  - A = εbc. The molar absorptivity ε says how strongly this substance absorbs this wavelength, in M⁻¹·cm⁻¹. The path length b is in cm, and c is the molarity. Some books write a in place of ε.
  - 'A has no unit: M⁻¹·cm⁻¹ times cm times M leaves a pure number.'
  - The straight line holds for dilute solutions. At high concentrations real solutions bend away from it.
  visual:
    kind: note
    params:
      lines:
      - A = εbc
      - c = [[A|εb]]
      - 'A = 0: as much light as through the solvent'
      - 'A = 1: one tenth of that'
      - 'A = 2: one hundredth of that'
    caption: The Beer-Lambert law, the same law solved for the concentration, and what three values of the absorbance mean for the light.
  example:
    title: Molarity from one reading
    q: A dye has ε = 1.20 × 10⁴ M⁻¹·cm⁻¹ at the wavelength used. In a 1.00 cm cuvette, a solution of the dye reads A = 0.540. What is its molarity?
    steps:
    - do: c = [[A|εb]] = [[0.540|(1.20 × 10⁴ M⁻¹·cm⁻¹)(1.00 cm)]].
      because: A = εbc, with both sides divided by εb.
    - do: c = 4.50 × 10⁻⁵ M.
      because: "0.540 ÷ 1.20 = 0.450, and dividing by 10⁴ gives 0.450 × 10⁻⁴ = 4.50 × 10⁻⁵. The cm cancel, and 1 ÷ M⁻¹ is M."
    a: "4.50 × 10⁻⁵ M"
    check: (1.20 × 10⁴ M⁻¹·cm⁻¹)(1.00 cm)(4.50 × 10⁻⁵ M) = 0.540.
    id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/parts/beer-lambert-absorbance-and-concentration/example
```

## Common mistakes

```quarry-counter
- wrong: Doubling the concentration always halves the light that gets through.
  why: The absorbance doubles, not the light. From A = 0.30 to A = 0.60 the light that gets through does fall from 50% to 25%, but from A = 1 to A = 2 it falls from 10% to 1%.
  right: Double the concentration and A doubles. Do the arithmetic with A, the quantity on the straight line.
- wrong: The tallest peak of a photoelectron spectrum belongs to the electrons that are held most tightly.
  why: Height counts electrons. Neon's tallest peak, 6 electrons, has the lowest binding energy, 2.08 MJ/mol.
  right: 'Read tightness from the position: neon''s most tightly held electrons are the 2 at 84.0 MJ/mol.'
```

## Tips

- Hydrogen's visible lines all end on n = 2. Drops to n = 1 are bigger steps, and their photons are ultraviolet.
- In a PES problem add the scaled heights first. For a neutral atom the total is the atomic number.
- Rinse the cuvette with a little of the solution you are about to measure. Leftover water would dilute the sample and lower A.

## Reminders

```quarry-remind
- skill: Waves, photons, and the photoelectric effect
  text: A photon's energy and wavelength are tied by E = [[hc|λ]], with hc = 1.986 × 10⁻²⁵ J·m. For the fastest electrons the photoelectric equation KE = hν − φ, turned around, is φ = hν − KE.
- skill: Molarity and aqueous reactions
  text: Molarity M is moles of solute in each liter of solution, and 1 mM = 10⁻³ M.
```

## Flash cards

```quarry-flash
- q: In an idealized photoelectron spectrum, what does the height of a peak tell you?
  a: The relative number of electrons in that group. The position, not the height, tells how tightly they are held.
  id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/flash/in-a-photoelectron-spectrum-what-does
- q: What does each letter in A = εbc stand for?
  a: A is the absorbance, ε the molar absorptivity, b the path length in cm and c the molarity.
  id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/flash/what-does-each-letter-in-a
- q: A solution reads A = 1. What fraction of the light gets through?
  a: One tenth, because A = log([[I_{0}|I]]) and the logarithm of 10 is 1.
  id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/flash/a-solution-reads-a-1
- q: Why does a glowing gas of one element give sharp lines and not a rainbow?
  a: Its atoms have fixed energy levels, so the photons they give out have only the energies of the gaps between levels.
  id: general-chemistry/electrons-bonding-and-imfs/light-spectra-pes-and-beer-lambert/flash/why-does-a-glowing-gas-of
```
