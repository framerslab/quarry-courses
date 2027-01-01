---
id: "432f78a2-a837-5f3c-9c0e-6896c03d7b80"
slug: practice
title: 'Electrons, bonding, and IMFs: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Electrons, bonding, and IMFs: practice

## Worked examples

```quarry-examples
- title: The light that ionizes sodium
  q: The first ionization energy of sodium is 496 kJ/mol. What is the longest wavelength of light whose photons can each remove an electron from a sodium atom in a gas, and in which region of the spectrum does it lie?
  steps:
  - do: 'For one atom: [[496,000 J/mol|6.022 × 10²³ mol⁻¹]] = 8.236 × 10⁻¹⁹ J.'
    because: One photon acts on one atom, so the energy for a mole is divided by the number of atoms in a mole. 496 kJ is 496,000 J.
  - do: λ = [[hc|E]] = [[1.986 × 10⁻²⁵ J·m|8.236 × 10⁻¹⁹ J]] = 2.41 × 10⁻⁷ m = 241 nm.
    because: The longest wavelength belongs to the photon with the least energy that will do.
  - do: "241 nm is shorter than 380 nm, so it is ultraviolet."
    because: Visible light ends at about 380 nm on the violet side.
  a: "241 nm, in the ultraviolet"
  check: "241 nm is 2.41 × 10⁻⁷ m, and 1.986 × 10⁻²⁵ ÷ (2.41 × 10⁻⁷) = 8.24 × 10⁻¹⁹ J. For a mole that is 8.24 × 10⁻¹⁹ × 6.022 × 10²³ ≈ 496,000 J, the given 496 kJ."
  id: general-chemistry/electrons-bonding-and-imfs/example/the-light-that-ionizes-sodium
- title: A dye that was too dark to read
  q: A dye solution is too dark for the instrument. You put 5.00 mL of it in a flask and add water up to 50.0 mL. In a 1.00 cm cuvette the diluted solution reads A = 0.384. The dye has ε = 9.60 × 10³ M⁻¹·cm⁻¹. What is the molarity of the original solution?
  steps:
  - do: 'Diluted: c = [[A|εb]] = [[0.384|(9.60 × 10³ M⁻¹·cm⁻¹)(1.00 cm)]] = 4.00 × 10⁻⁵ M.'
    because: The instrument saw the diluted solution, so the Beer-Lambert law gives that concentration.
  - do: The dilution is [[50.0 mL|5.00 mL]] = 10.0 times.
    because: The same amount of dye now fills ten times the volume.
  - do: 'Original: 10.0 × 4.00 × 10⁻⁵ M = 4.00 × 10⁻⁴ M.'
    because: The original is ten times as concentrated as the diluted solution.
  a: "4.00 × 10⁻⁴ M"
  check: Undiluted it would read A = (9.60 × 10³)(1.00)(4.00 × 10⁻⁴) = 3.84. Only about one photon in 7,000 would get through, which is why it was too dark.
  id: general-chemistry/electrons-bonding-and-imfs/example/a-dye-that-was-too-dark-to-read
- title: From a spectrum to a liquid
  q: The idealized photoelectron spectrum of an element has peaks of heights 2, 2, 6, 2 and 3, from the highest binding energy to the lowest. One atom of the element forms single bonds to three chlorine atoms. Name the element, find the shape, the hybridization and the polarity of the molecule, and list the forces between its molecules.
  steps:
  - do: "2 + 2 + 6 + 2 + 3 = 15 electrons: phosphorus, 1s² 2s² 2p⁶ 3s² 3p³. The molecule is PCl₃."
    because: In a neutral atom the electrons equal the atomic number.
  - do: 'Valence electrons: 5 + 3 × 7 = 26. Three bonds use 6 and the chlorines take 18, leaving 2, one lone pair on P.'
    because: Outer atoms are filled first, and what is left goes on the central atom.
  - do: "3 bonded atoms and 1 lone pair make 4 domains: trigonal pyramidal, sp³, with angles under 109.5°."
    because: Four domains point to the corners of a tetrahedron, and the lone pair is left out of the name.
  - do: The P–Cl bonds are polar, 3.16 − 2.19 = 0.97, and all three point to one side, so PCl₃ is polar. Between molecules there are dispersion forces and dipole-dipole forces.
    because: The pulls of a pyramid do not cancel. There is no H, so there are no hydrogen bonds.
  a: |-
    Phosphorus; the molecule is PCl₃
    Trigonal pyramidal, sp³, polar
    Dispersion and dipole-dipole forces
  check: 'Element 15 is phosphorus, with 5 valence electrons. Three go into bonds and two make the lone pair, so there are 4 domains and three atoms to one side of P. That side is δ−, so the pulls do not cancel. The formal charges are 0: 5 − 2 − 3 for P and 7 − 6 − 1 for each Cl.'
  id: general-chemistry/electrons-bonding-and-imfs/example/from-a-spectrum-to-a-liquid
- title: One formula, two substances
  q: Trimethylamine, (CH₃)₃N, and propylamine, CH₃CH₂CH₂NH₂, have the same formula, C₃H₉N. One boils at about 2 °C and the other at about 49 °C. Which is which? What are the shape and the hybridization at nitrogen in each?
  steps:
  - do: 'In both molecules nitrogen makes three single bonds and keeps one lone pair: 4 domains, trigonal pyramidal, sp³.'
    because: Nitrogen has 5 valence electrons. Three are in bonds, and two make the lone pair.
  - do: Propylamine has two H atoms on N, so its molecules form hydrogen bonds with one another. In trimethylamine every H is on carbon, so its molecules cannot.
    because: To give a hydrogen bond of the usual kind, the H must be bonded to N, O or F.
  - do: Propylamine boils at about 49 °C and trimethylamine at about 2 °C.
    because: The formulas are the same, so the electrons are equal in number, and hydrogen bonding makes the difference. The longer chain also has more contact.
  a: |-
    Trimethylamine: about 2 °C
    Propylamine: about 49 °C
    Nitrogen is trigonal pyramidal and sp³ in both
  check: Only CH₃CH₂CH₂NH₂ shows H on N, two of them, so only it can give hydrogen bonds, and it boils 47 degrees higher. In both, nitrogen has 3 bonds and 1 lone pair, 3 + 1 = 4 domains, which is sp³ and a pyramid.
  id: general-chemistry/electrons-bonding-and-imfs/example/one-formula-two-substances
```

## Traps

```quarry-traps
- Putting a wavelength in nanometers into c = λν or E = [[hc|λ]]. Change it to meters first.
- Reading the height of a peak in a photoelectron spectrum as how tightly the electrons are held. The height counts them, and the position gives the hold.
- Taking electrons out of 3d before 4s when a transition metal forms a positive ion.
- Leaving the charge of an ion out of the electron count of a Lewis structure, or adding it with the wrong sign.
- Naming a molecule's shape from its domains, with the lone pairs counted in.
- Calling a molecule polar because its bonds are polar, without asking whether the pulls cancel.
- Saying that covalent bonds break when a liquid boils.
```

## Quick checks

```quarry-quick
- q: The wavelength of light becomes three times as long. What happens to the energy of one photon?
  a: It falls to one third, because E = [[hc|λ]].
  id: general-chemistry/electrons-bonding-and-imfs/quick/the-wavelength-of-light-becomes-three
- q: A neutral atom's idealized photoelectron spectrum has peaks of heights 2, 2, 6 and 1, from the highest binding energy down. Which element is it?
  a: Sodium. 2 + 2 + 6 + 1 = 11 electrons, and sodium has atomic number 11.
  id: general-chemistry/electrons-bonding-and-imfs/quick/a-neutral-atom-s-photoelectron-spectrum-has
- q: A solution reads A = 0.25 in a cuvette 1 cm wide. What does it read in one 2 cm wide?
  a: "0.50. In A = εbc the path length b has doubled."
  id: general-chemistry/electrons-bonding-and-imfs/quick/a-solution-reads-a-0-25
- q: What is the electron configuration of Fe³⁺? Iron is [Ar] 4s² 3d⁶.
  a: '[Ar] 3d⁵. The two 4s electrons leave first, then one from 3d.'
  id: general-chemistry/electrons-bonding-and-imfs/quick/what-is-the-electron-configuration-of
- q: Which is larger, S or S²⁻?
  a: S²⁻. It has the same 16 protons but two more electrons, which repel one another.
  id: general-chemistry/electrons-bonding-and-imfs/quick/which-is-larger-s-or-s2
- q: What is the formal charge of nitrogen in NH₄⁺, where it has four bonds and no lone pair?
  a: "+1, because 5 − 0 − 4 = 1. It is the charge of the whole ion."
  id: general-chemistry/electrons-bonding-and-imfs/quick/what-is-the-formal-charge-of
- q: The central oxygen of ozone, O₃, has two bonded atoms and one lone pair. What are its shape and hybridization?
  a: Bent and sp². There are three domains, so the angle is a little under 120°.
  id: general-chemistry/electrons-bonding-and-imfs/quick/the-central-oxygen-of-ozone-o3
- q: Ammonia, NH₃, and methane, CH₄, have nearly the same mass. Which boils at the higher temperature?
  a: Ammonia. It has H on N, so its molecules form hydrogen bonds. Methane has dispersion forces only.
  id: general-chemistry/electrons-bonding-and-imfs/quick/ammonia-nh3-and-methane-ch4-have
```
