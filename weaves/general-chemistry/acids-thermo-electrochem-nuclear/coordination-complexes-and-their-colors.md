---
id: "74534aae-4ec8-53f6-bc89-712ecb8bc9cb"
slug: coordination-complexes-and-their-colors
title: Coordination complexes and their colors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Coordination complexes and their colors

## In plain words

A copper ion in water is never alone. Water molecules gather around it, each lending a pair of electrons from its oxygen atom, and a small cluster forms with the metal in the middle, like a hub with its spokes. Chemists call the cluster a **coordination complex**, or a complex ion if it carries a charge. Each molecule or ion that lends a pair is called a **ligand**. The number of atoms bonded to the metal in this way is the **coordination number**, most often 6 or 4. The blue of copper sulfate solution is the color of a complex, and the iron that carries oxygen in your blood sits in one. Change the ligands around the same metal and the color often changes with them.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      F[5 d orbitals] --> U[2 raised]
      F --> L[3 lower]
  title: Six ligands split the d orbitals
caption: With six ligands around it at the corners of an octahedron, a metal ion has two of its d orbitals raised above the other three. The gap between the two groups is Δ. If the d orbitals are partly filled, the complex may absorb light of about that energy, and the rest is the color you see.
```

![Six ligands split the d orbitals. 5 d orbitals leads to 2 raised and 3 lower.](./assets/diagrams/coordination-complexes-and-their-colors-picture-1.svg)

## Why it works

In many complexes the color comes from the metal's five d orbitals. In a free ion all five have the same energy. In an octahedral complex six ligands come in along three axes, so the two orbitals that point straight at them are raised more than the three that point between them. The gap, written Δ, often matches the energy of visible light. An electron takes in light of that energy to jump the gap, and your eye gets the colors that are left. A different ligand opens a different gap. If the d orbitals are all empty or all full, no such jump is possible, and the complex is usually colorless.

## The rule

Coordination number = the number of ligand atoms bonded to the metal. Charge of the complex = oxidation state of the metal + the charges of its ligands. In a formula, square brackets hold the metal and its ligands. Ions outside the brackets are counterions, and when the salt dissolves in water they come away from the complex. In the simplest picture, where the light lifts one electron across the gap, a complex that absorbs most strongly at wavelength λ has the gap Δ = [[N_{A}hc|λ]] for a mole, which is 119,600 kJ·nm/mol divided by λ in nanometers.

## How to do it

1. Separate the brackets from what stands outside. The outside ions tell you the charge of the complex, because the whole salt is neutral.
2. Count the atoms bonded to the metal: one for each simple ligand, two for each en, six for EDTA⁴⁻ when it grips with all six. That sum is the coordination number.
3. Oxidation state of the metal = charge of the complex − the charges of the ligands.
4. For the d electrons on a transition metal ion, take the metal's group number in the periodic table and subtract the oxidation state.
5. For the color, if one absorption stands out, find the color that is absorbed and take the one opposite to it. For the gap, if that absorption is a d electron jumping up, divide 119,600 by its wavelength in nanometers.

## Table

```quarry-table
head:
- Ligand
- Name in a complex
- Charge
- Atoms it bonds with
rows:
- - H₂O
  - aqua
  - "0"
  - "1 (O)"
- - NH₃
  - ammine
  - "0"
  - "1 (N)"
- - CO
  - carbonyl
  - "0"
  - "1 (C)"
- - Cl⁻
  - chlorido
  - −1
  - "1"
- - CN⁻
  - cyanido
  - −1
  - "1 (usually C)"
- - en, ethylenediamine
  - ethylenediamine
  - "0"
  - "2 (both N)"
- - EDTA⁴⁻
  - ethylenediaminetetraacetato, or EDTA
  - −4
  - up to 6 (2 N and 4 O)
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/example
title: Taking a formula apart
q: 'A dark green chromium salt contains [Cr(H₂O)₄Cl₂]Cl. Find (a) the coordination number, (b) the charge of the complex, (c) the oxidation state of chromium, and (d) the moles of AgCl that form right away when AgNO₃ is added in excess to a fresh solution of 0.010 mol of it. (Stay on paper: silver nitrate burns skin and eyes.)'
visual:
  kind: value_rows
  params:
    headings:
    - In brackets
    - Charge
    - Bonds
    rows:
    - - "4 H₂O"
      - "0"
      - "4"
    - - "2 Cl⁻"
      - −2
      - "2"
    - - Cr
      - "+3"
      - ""
    - - Total
      - "+1"
      - "6"
    focus:
    - 4
  caption: The charges add up to +1 and the bonded atoms to 6.
steps:
- do: (a) 4 + 2 = 6.
  because: Four water molecules and two Cl⁻ stand inside the brackets, and each bonds through one atom.
- do: (b) +1.
  because: One Cl⁻ stands outside, and the salt is neutral.
- do: (c) +1 − [4(0) + 2(−1)] = +3.
  because: Charge of the complex minus the charges of the ligands.
- do: (d) 0.010 mol.
  because: Only the free Cl⁻ meets Ag⁺ at once. The two inside the brackets are held by the chromium.
a: |-
  (a) 6
  (b) +1
  (c) +3
  (d) 0.010 mol
check: 'Add up the whole salt: +3 for chromium, 0 for water, −2 for the inner chlorides and −1 for the outer one make 0. Each unit has one free Cl⁻, and one Ag⁺ takes one Cl⁻, so 0.010 mol of the salt gives 0.010 mol of AgCl.'
```

## The trap

Counting the ions outside the brackets. In [Cr(H₂O)₄Cl₂]Cl three chlorides are written and only two are bonded to chromium. The coordination number is 6, not 7.

## Other ways to see it

```quarry-ways
- label: As Lewis acid and base
  text: The metal ion accepts electron pairs, so it is a Lewis acid. The ligands give the pairs, so they are Lewis bases. A complex is what forms when a metal and its ligands meet, and each of its bonds is a shared pair that came from the ligand's side.
- label: As a grip
  text: Some ligands hold on in one place, like a finger. Others have two or more atoms that can give a pair, and they close around the metal like a claw. Such a ligand is called chelating, from the Greek word for claw. Ethylenediamine, written en, grips with its two nitrogen atoms.
  visual:
    kind: smiles
    params:
      smiles: NCCN
      formula: C2H8N2
      name: Ethylenediamine (en)
    caption: Ethylenediamine has a nitrogen at each end, and each nitrogen has a lone pair to give. One en fills two places around the metal.
```

## Going further

```quarry-parts
- title: Common shapes
  plain: The coordination number goes a long way toward fixing the shape, because the ligands keep out of one another's way.
  facts:
  - "2: a straight line, as in [Ag(NH₃)₂]⁺."
  - "4: a tetrahedron, as in [Zn(NH₃)₄]²⁺, or a flat square, as in [PtCl₄]²⁻."
  - "6: an octahedron, as in [Co(NH₃)₆]³⁺, with ligands above, below and on four sides."
- title: The color taken and the color seen
  plain: White light holds all the colors. Take one out and the eye sees roughly its opposite on the color wheel.
  facts:
  - 'Red taken (around 700 nm): green to blue-green seen.'
  - 'Orange taken (around 610 nm): blue seen.'
  - 'Yellow taken (around 580 nm): violet seen.'
  - 'Green taken (around 520 nm): red to purple seen.'
  - 'Blue taken (around 470 nm): orange seen.'
  - 'Violet taken (around 410 nm): yellow seen.'
```

## Common mistakes

```quarry-counter
- wrong: '[Fe(en)₃]³⁺ has coordination number 3, because it has three ligands.'
  why: The coordination number counts bonded atoms, and each en brings two.
  right: "3 × 2 = 6."
- wrong: A complex that absorbs blue light looks blue.
  why: The absorbed light never reaches your eye.
  right: It looks orange, roughly the opposite of blue.
- wrong: Every complex is colored.
  why: This kind of color needs a d electron to move and room for it in a higher d orbital.
  right: Zn²⁺ has ten d electrons, all five orbitals full, and its complexes with water or ammonia are colorless.
```

## Tips

- Work from the outside in: counterions, charge of the complex, ligands, metal.
- Some colors have another source. The purple of permanganate, MnO₄⁻, comes from electrons that jump from oxygen to manganese, not across Δ.
- A chelating ligand usually holds a metal far more tightly than separate ligands that bond through the same number of similar atoms.

## Reminders

```quarry-remind
- skill: Acids, bases, and the pH scale
  text: A Lewis acid accepts an electron pair and a Lewis base gives one. No proton has to move.
- skill: Light, spectra, PES, and Beer-Lambert
  text: A photon carries E = hc ÷ λ, so shorter wavelengths carry more energy.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/ladder/rung-1-a-small-complex
  title: 'Rung 1: a small complex'
  q: Find the coordination number and the oxidation state of silver in [Ag(NH₃)₂]⁺.
  steps:
  - do: 'Two NH₃, each bonding through one N: coordination number 2.'
    because: Count the bonded atoms.
  - do: Silver is +1 − 2(0) = +1.
    because: Ammonia is neutral, so the whole charge belongs to the metal.
  a: Coordination number 2, silver +1
  check: "+1 + 2(0) = +1, the charge of the complex."
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/ladder/rung-2-a-ligand-that-grips-twice
  title: 'Rung 2: a ligand that grips twice'
  q: Find the coordination number, the oxidation state and the number of d electrons of nickel (group 10) in [Ni(en)₂(H₂O)₂]²⁺.
  steps:
  - do: "2 × 2 + 2 × 1 = 6."
    because: Each en bonds through two nitrogens, each water through one oxygen.
  - do: Nickel is +2.
    because: Both kinds of ligand are neutral, so the charge of the complex is the charge of the nickel.
  - do: "10 − 2 = 8 d electrons."
    because: Group number minus oxidation state.
  a: Coordination number 6, nickel +2, 8 d electrons
  check: There are four ligands but six bonded atoms. Counting ligands would give the wrong number.
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/ladder/rung-3-write-the-formula
  title: 'Rung 3: write the formula'
  q: A complex ion has cobalt in the +3 state, bonded to four ammonia molecules and two chloride ions. Nitrate, NO₃⁻, is the counterion. Write the formula of the salt.
  steps:
  - do: 'Charge of the complex: +3 + 4(0) + 2(−1) = +1.'
    because: Metal plus ligands.
  - do: 'One NO₃⁻ balances it: [Co(NH₃)₄Cl₂]NO₃.'
    because: The salt has to be neutral, and the counterion goes outside the brackets.
  a: '[Co(NH₃)₄Cl₂]NO₃'
  check: The coordination number is 4 + 2 = 6, common for cobalt(III), and +1 − 1 = 0.
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/ladder/rung-4-from-color-to-energy
  title: 'Rung 4: from color to energy'
  q: A complex gets its color from one d electron that jumps the gap Δ. It absorbs most strongly at 510 nm. Roughly what color does it look, and how large is its gap Δ? With new ligands the strongest absorption moves to 475 nm. Did the gap grow or shrink?
  steps:
  - do: "510 nm is green light, so the complex looks red to purple."
    because: You see roughly the opposite of what is absorbed.
  - do: Δ = 119,600 ÷ 510 = 235 kJ/mol.
    because: The light's energy fits the gap, and a mole of photons carries N_{A}hc ÷ λ.
  - do: 'New gap: 119,600 ÷ 475 = 252 kJ/mol, so it grew.'
    because: A shorter wavelength carries more energy.
  a: Red to purple; 235 kJ/mol; the gap grew, to 252 kJ/mol
  check: 'By SI units: (6.022 × 10²³)(6.626 × 10⁻³⁴)(2.998 × 10⁸) ÷ (510 × 10⁻⁹) ≈ 2.35 × 10⁵ J/mol.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/flash/what-is-a-ligand
  q: What is a ligand?
  a: A molecule or ion that lends an electron pair to a metal.
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/flash/what-is-the-coordination-number-of
  q: What is the coordination number of the metal in [Co(en)₂Cl₂]⁺?
  a: "6: two atoms from each en and one from each Cl⁻."
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/flash/what-is-the-oxidation-state-of
  q: What is the oxidation state of iron in [Fe(CN)₆]⁴⁻?
  a: "+2, because −4 − 6(−1) = +2."
- id: general-chemistry/acids-thermo-electrochem-nuclear/coordination-complexes-and-their-colors/flash/why-are-the-complexes-of-zn2
  q: Why are the complexes of Zn²⁺ with water or ammonia colorless?
  a: All five d orbitals are full, so no electron can jump between them.
```
