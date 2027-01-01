---
id: e1f20ccc-e401-562e-8a40-3339e5a222e1
slug: molecular-orbitals-and-bond-order
title: Molecular orbitals and bond order
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Molecular orbitals and bond order

## In plain words

Two hydrogen atoms that meet can stay together as H₂. Two helium atoms fly apart again. The reason is that some electrons in a molecule hold it together, and others work to pull it apart. The strength of a bond depends on the difference between the two groups. When two atoms join, their orbitals merge into **molecular orbitals**, which belong to the whole molecule. Two atomic orbitals that overlap well give two molecular orbitals. In the **bonding orbital** the electrons spend their time between the nuclei and glue them together. In the **antibonding orbital** they are mostly kept out of that space and work against the bond. Electrons fill these orbitals from the lowest energy up, two to an orbital, as they do in an atom. Then you count: bonding electrons minus antibonding electrons, divided by two, is the **bond order**.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - O₂, 12 valence electrons
  - σ*_{2p}   [ ]
  - π*_{2p}   [↑] [↑]
  - π_{2p}   [↑↓] [↑↓]
  - σ_{2p}   [↑↓]
  - σ*_{2s}   [↑↓]
  - σ_{2s}   [↑↓]
caption: The molecular orbitals of O₂, lowest energy at the bottom. The star marks an antibonding orbital. Bonding orbitals hold 2 + 2 + 4 = 8 electrons and antibonding orbitals hold 2 + 2 = 4. The last two electrons sit alone in two orbitals of equal energy.
```

## Why it works

Liquid oxygen poured between the poles of a strong magnet hangs there. (Only specialists show this: the liquid freezes skin at once, and things soaked in it burn fiercely.) A substance is drawn into a magnet like this, or **paramagnetic**, when it has unpaired electrons. The Lewis structure of O₂ pairs every electron, so it cannot explain what you see. Molecular orbitals can. The last two electrons of O₂ go into two antibonding orbitals of equal energy, and by Hund's rule they take one each, unpaired. The same count gives a bond order of 2, in agreement with the double bond of the Lewis structure.

## The rule

In the simple model for a molecule of two atoms, bond order = [[bonding electrons − antibonding electrons|2]]. A higher bond order between the same kinds of atom goes with a shorter, stronger bond, and a bond order of 0 means that no covalent bond forms. For two atoms of row 2, fill the valence orbitals in this order for O₂ and F₂: σ_{2s}, σ*_{2s}, σ_{2p}, π_{2p} (two orbitals), π*_{2p} (two orbitals), σ*_{2p}. For molecules up to N₂, π_{2p} comes before σ_{2p}. A star means antibonding. Taken one at a time, as in a gas, a molecule with unpaired electrons is paramagnetic.

## How to do it

1. Add up the valence electrons of both atoms, and adjust for a charge.
2. Fill the molecular orbitals from the bottom, 2 electrons in each. The two π_{2p} orbitals have equal energy, and so do the two π*_{2p}: put one electron in each before pairing.
3. Count the electrons in orbitals without a star, and those in orbitals with one.
4. Subtract and divide by 2.
5. Look for unpaired electrons. If there are any, the molecule is paramagnetic.

## Table

```quarry-table
head:
- Molecule
- Valence electrons
- Bonding
- Antibonding
- Bond order
- Unpaired
- Bond length
rows:
- - N₂
  - "10"
  - "8"
  - "2"
  - "3"
  - "0"
  - "110 pm"
- - O₂
  - "12"
  - "8"
  - "4"
  - "2"
  - "2"
  - "121 pm"
- - F₂
  - "14"
  - "8"
  - "6"
  - "1"
  - "0"
  - "141 pm"
```

## Worked example

```quarry-example
title: Oxygen, step by step
q: Fill the molecular orbitals of O₂. Find its bond order and say whether it is paramagnetic.
steps:
- do: 'Each oxygen brings 6 valence electrons: 12 in all.'
  because: Oxygen is [He] 2s² 2p⁴, and 2 + 4 = 6.
- do: 'Fill from the bottom: σ_{2s} takes 2, σ*_{2s} 2, σ_{2p} 2 and π_{2p} 4. That is 10. The last 2 go into the two π*_{2p} orbitals, one in each.'
  because: Two electrons fit in each orbital. The two π*_{2p} orbitals have equal energy, so Hund's rule keeps the electrons apart.
- do: 'Bonding: 2 + 2 + 4 = 8. Antibonding: 2 + 2 = 4. Bond order = [[8 − 4|2]] = 2.'
  because: The antibonding electrons are the ones in orbitals with a star, σ*_{2s} and π*_{2p}.
- do: Two electrons are unpaired, so O₂ is paramagnetic.
  because: A substance with unpaired electrons is drawn into a magnetic field.
a: |-
  Bond order 2
  Paramagnetic, with 2 unpaired electrons
check: 'The electrons add up: 8 + 4 = 12. The length fits too: O₂⁺, with one antibonding electron fewer and a bond order of 2.5, has a shorter bond, 112 pm against 121 pm in O₂.'
id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/example
```

## The trap

Dividing the number of bonding electrons by two and stopping there. O₂ has 8 bonding electrons, but its bond order is 2, not 4, because 4 antibonding electrons cancel half of them. Subtract first, then divide.

## Other ways to see it

```quarry-ways
- label: As waves on a pond
  text: 'Drop two stones in a pond. Where crest meets crest, the water rises higher. Where a crest meets a trough of the same size, it lies flat. Electrons in atoms behave as waves too. If the waves of two atoms add in the space between the nuclei, electrons gather there: a bonding orbital. If they cancel, that orbital has a flat place between the nuclei, called a node, where its electrons are never found: an antibonding orbital.'
- label: As a tally
  text: 'Give every bonding electron a plus and every antibonding electron a minus. In F₂ there are 8 pluses and 6 minuses, so 2 pluses are left over: one pair, one bond. In He₂ there would be 2 pluses and 2 minuses. Nothing is left over, and helium does not form He₂ molecules at ordinary conditions.'
```

## Common mistakes

```quarry-counter
- wrong: Adding an electron to a molecule always strengthens its bond.
  why: It depends on the orbital the electron enters. In O₂ the next open place is in π*_{2p}, an antibonding orbital.
  right: O₂⁻ has 8 bonding and 5 antibonding electrons, so its bond order is [[8 − 5|2]] = 1.5, weaker than in O₂.
- wrong: The Lewis structure of O₂ is useless, since it misses the unpaired electrons.
  why: It gives the right number of bonds. It cannot show electrons that are unpaired in two orbitals of equal energy.
  right: Use the Lewis structure for bonds and shapes, and molecular orbitals for magnetism and for bond orders such as 2.5.
```

## Tips

- Molecular orbitals of the inner 1s electrons can be left out for row 2. They hold 2 bonding and 2 antibonding electrons, which cancel.
- The change in the order of σ_{2p} and π_{2p} does not affect the bond order of N₂, because all three orbitals are full.
- A metal is the same idea with an enormous number of atoms. Their orbitals merge into bands of levels very close together in energy. In a metal there are empty levels right above the filled ones, so electrons can move into them and through the whole piece.

## Reminders

```quarry-remind
- skill: Shells, orbitals, and electron configurations
  text: An orbital holds at most two electrons, with opposite spins. Orbitals of equal energy each take one electron before any takes two.
- skill: Lewis, VSEPR, and hybridization
  text: σ orbitals lie along the line between the nuclei, and π orbitals lie on both sides of it.
- skill: Matter, units, and significant figures
  text: "1 pm, a picometer, is 10⁻¹² m. A bond of 110 pm is 1.10 × 10⁻¹⁰ m long."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the smallest cases'
  q: Two hydrogen atoms bring 2 electrons, and two helium atoms bring 4. In both cases the 1s orbitals give one bonding and one antibonding orbital. Find the bond orders of H₂ and He₂.
  steps:
  - do: 'H₂: both electrons go into the bonding orbital. Bond order = [[2 − 0|2]] = 1.'
    because: The bonding orbital has the lower energy and room for two.
  - do: 'He₂: 2 electrons are bonding and 2 antibonding. Bond order = [[2 − 2|2]] = 0.'
    because: The bonding orbital is full after two, so the other two go into the antibonding orbital.
  a: |-
    H₂: 1
    He₂: 0, so no covalent bond
  check: Hydrogen is found as H₂ and helium as single atoms.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/ladder/rung-1-the-smallest-cases
- title: 'Rung 2: a full set of stars'
  q: Find the bond order of F₂. Is it paramagnetic?
  steps:
  - do: "7 + 7 = 14 electrons. After the first 10, as in O₂, the last 4 go into π*_{2p}, 2 in each orbital."
    because: Four electrons fill the two π*_{2p} orbitals.
  - do: Bonding 8, antibonding 2 + 4 = 6. Bond order = [[8 − 6|2]] = 1. All electrons are paired, so F₂ is not paramagnetic.
    because: Every orbital that is used holds two electrons.
  a: Bond order 1, not paramagnetic
  check: The Lewis structure F–F also has one bond.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/ladder/rung-2-a-full-set-of-stars
- title: 'Rung 3: an odd number of electrons'
  q: Nitrogen monoxide, NO, has 5 + 6 = 11 valence electrons. Use the same orbitals to find its bond order and the number of unpaired electrons.
  steps:
  - do: 'The first 10 electrons fill σ_{2s}, σ*_{2s}, σ_{2p} and the two π_{2p}: 8 bonding and 2 antibonding.'
    because: This is the same filling as for the 10 electrons of N₂.
  - do: 'The 11th goes into π*_{2p}: 3 antibonding in all. Bond order = [[8 − 3|2]] = 2.5, with 1 unpaired electron.'
    because: π*_{2p} is the next orbital up, and one electron there has no partner.
  a: Bond order 2.5, with 1 unpaired electron
  check: "2.5 lies between N₂, with one electron fewer and bond order 3, and O₂, with one more and bond order 2."
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/ladder/rung-3-an-odd-number-of-electrons
- title: 'Rung 4: which electron leaves'
  q: Take one electron from N₂ to make N₂⁺, and one from O₂ to make O₂⁺. What happens to each bond order?
  steps:
  - do: 'N₂ has 8 bonding and 2 antibonding electrons, and its highest filled orbital is a bonding one. N₂⁺ has 7 and 2: [[7 − 2|2]] = 2.5, down from 3.'
    because: The electron at the highest energy leaves first, and here it was helping the bond.
  - do: 'O₂ has 8 and 4, and its highest electrons are in π*_{2p}. O₂⁺ has 8 and 3: [[8 − 3|2]] = 2.5, up from 2.'
    because: The electron that leaves was working against the bond.
  a: |-
    N₂: 3 falls to 2.5, a weaker bond
    O₂: 2 rises to 2.5, a stronger bond
  check: The highest filled orbital of N₂ has no star and the highest of O₂ has one, so N₂ loses a bonding electron and O₂ an antibonding one. The differences are 7 − 2 = 5 and 8 − 3 = 5, and half of 5 is 2.5 in both.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/ladder/rung-4-which-electron-leaves
```

## Flash cards

```quarry-flash
- q: How do you find a bond order from molecular orbitals?
  a: Subtract the antibonding electrons from the bonding electrons and divide by 2.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/flash/how-do-you-find-a-bond
- q: What does O₂ do near a strong magnet, and why?
  a: It is drawn in, because it has two unpaired electrons.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/flash/what-does-o2-do-near-a
- q: Where are the electrons of an antibonding orbital seldom found?
  a: In the space between the two nuclei, so they work against the bond.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/flash/where-are-the-electrons-of-an
- q: What does a bond order of 0 tell you?
  a: No covalent bond forms between the two atoms.
  id: general-chemistry/electrons-bonding-and-imfs/molecular-orbitals-and-bond-order/flash/what-does-a-bond-order-of
```
