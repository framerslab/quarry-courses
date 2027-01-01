---
id: "6cb1b5aa-e198-556e-ad9b-d93afcee78c0"
slug: hybrid-orbitals-sigma-and-pi-bonds
title: Match sp³, sp² and sp atoms to their shapes and bonds
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Match sp³, sp² and sp atoms to their shapes and bonds

## In plain words

Tie four long balloons together at their knots and they push one another apart until they point as far from each other as they can. Pairs of electrons around an atom do the same. Each atom bonded to a carbon takes one direction, and so does each lone pair. Four directions make angles of about 109.5°, toward the corners of a pyramid on a three-sided base. Three lie flat, 120° apart. Two point opposite ways, 180° apart. The regions that hold an atom's electrons are its orbitals, and each one that points in one of these directions is a mixture called a **hybrid orbital**. The mixture for four directions is named sp³, for three sp², and for two sp.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Directions
  - Hybrid
  - Angle
  rows:
  - - "4"
    - sp³
    - "109.5°"
  - - "3"
    - sp²
    - "120°"
  - - "2"
    - sp
    - "180°"
  focus: []
caption: 'Count one direction for each bonded atom and one for each lone pair: 4 gives sp³, 3 gives sp² and 2 gives sp. A lone pair shared with a π bond or an empty p orbital next to it is an exception, two lessons from here.'
```

![Values compared in marked rows](./assets/diagrams/hybrid-orbitals-sigma-and-pi-bonds-picture-1.svg)

## Why it works

Carbon's outer shell has one 2s orbital, which is round, and three 2p orbitals at right angles to one another. None of these matches the 109.5° measured in methane. Mixing them does. One s with all three p gives four sp³ orbitals. One s with two p gives three sp² and leaves one p. One s with one p gives two sp and leaves two p. A hybrid orbital that points straight at a neighbor makes a **sigma bond**, written σ, and one that points at no neighbor holds a lone pair. A leftover p orbital stands at a right angle to the hybrids. When the next atom has one too, the two can overlap side by side, and a pair of electrons shared in them is a **pi bond**, written π.

## The rule

For a carbon, a nitrogen or an oxygen, add the atoms bonded to it and its lone pairs. 4: sp³, about 109.5°, one quarter s. 3: sp², flat, about 120°, one third s. 2: sp, a straight line, 180°, one half s. A single bond is one σ bond. A double bond is one σ and one π. A triple bond is one σ and two π. Hybridization is a model made to fit measured shapes, so the angles are a guide: lone pairs and large groups shift them by a few degrees. The count has exceptions. The main one, a lone pair shared with a π bond or an empty p orbital next to it, has its own lesson, two lessons from here.

## How to do it

1. Put back the hidden hydrogens and the lone pairs.
2. Count the atoms bonded to the atom you are looking at. A neighbor joined by a double or a triple bond counts once.
3. Add its lone pairs.
4. Read the result: 4 is sp³, 3 is sp², 2 is sp.
5. To count bonds, take one σ for every pair of bonded atoms, then one π for each double bond and two for each triple bond.

## Table

```quarry-table
head:
- Measured in
- Carbon
- H−C−C angle
- C to C
- C to H
rows:
- - Ethane, CH₃−CH₃
  - sp³
  - "110.9°"
  - "1.536 Å"
  - "1.091 Å"
- - Ethene, CH₂=CH₂
  - sp²
  - "121.2°"
  - "1.339 Å"
  - "1.086 Å"
- - Ethyne, HC≡CH
  - sp
  - "180°"
  - "1.203 Å"
  - "1.063 Å"
```

## Worked example

```quarry-example
title: Every carbon and every bond
q: Pent-1-en-4-yne is CH₂=CH−CH₂−C≡CH. Give the hybridization of each carbon, then count the σ bonds and the π bonds.
steps:
- do: 'Carbons 1 and 2, the C=C pair, are each bonded to three atoms: sp².'
  because: Carbon 1 holds two H and one C. Carbon 2 holds one H and two C. Neither has a lone pair.
- do: 'Carbon 3 is bonded to four atoms: sp³. Carbons 4 and 5, the C≡C pair, are each bonded to two atoms: sp.'
  because: The partner in a triple bond counts once.
- do: 'σ bonds: 4 between carbons and 6 to hydrogens, 10 in all.'
  because: Every pair of bonded atoms has one σ bond.
- do: 'π bonds: 1 in the double bond and 2 in the triple bond, 3 in all.'
  because: What a double or triple bond has beyond its σ bond is π.
a: sp², sp², sp³, sp, sp; 10 σ bonds and 3 π bonds
check: 'Count electrons: 5 · 4 + 6 · 1 = 26, which is 13 pairs. No atom has a lone pair, and 10 + 3 = 13. Pentane, with single bonds only, holds 12 hydrogens. Here 6 are missing, 2 for each π bond, so there are 3. The neighbors, counted from carbon 1, are 3, 3, 4, 2 and 2, which gives the five hybridizations.'
id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/example
```

## The trap

Counting bonds instead of neighbors. The carbon of a C=O has four bonds and only three neighbors, so it is sp², not sp³.

## Other ways to see it

```quarry-ways
- label: By counting pi bonds
  text: 'For a neutral carbon with four bonds there is a shortcut. No pi bond: sp³. One pi bond: sp². Two pi bonds, in a triple bond or in two double bonds: sp.'
  visual:
    kind: smiles
    params:
      smiles: C=CCC#C
      formula: C5H6
    caption: 'Starting at the double bond: two sp² carbons, one sp³ carbon, then two sp carbons in a straight line.'
- label: By the share of s
  text: An s orbital puts more of its electrons right at the nucleus than a p orbital of the same shell does, and holds them more tightly. The larger the share of s in a hybrid orbital, the more tightly the bond's electrons are held and the shorter the bond. In the table, the C−H distance falls from 1.091 Å to 1.063 Å as the share of s climbs from one quarter to one half. One Å is 10^{−10} m.
```

## Common mistakes

```quarry-counter
- wrong: The oxygen in water has two bonds, so it is sp and the molecule is straight.
  why: 'Its two lone pairs take directions as well: 2 + 2 = 4.'
  right: The oxygen is sp³, and water is bent.
- wrong: The two bonds in C=C are the same kind of bond.
  why: One is made by hybrid orbitals that point straight at each other, and the other by p orbitals that stand side by side.
  right: One is σ and one is π. Turning one end of C=C would pull the p orbitals out of line and break the π bond, so a C=C does not turn the way a C−C does.
```

## Tips

- The small number in sp³ or sp² counts the p orbitals in the mixture, so sp³ is one s and three p.
- A carbon with a + charge and three atoms bonded to it has no lone pair. It counts 3, so it is sp² and flat, with an empty p orbital.

## Reminders

```quarry-remind
- skill: Electron groups and shape (VSEPR)
  text: Groups of electrons repel one another and settle as far apart as they can. A bonded atom is one group, whatever the bond, and a lone pair is one group.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a lone pair takes a direction'
  q: What is the hybridization of the nitrogen in ammonia, NH₃, and about what angle do you expect between its bonds?
  steps:
  - do: 'The N is bonded to three H and has one lone pair: 3 + 1 = 4.'
    because: A lone pair takes a direction of its own.
  - do: "4 means sp³, so expect angles near 109.5°."
    because: Four directions spread out like four balloons.
  a: sp³, with angles near 109.5°
  check: The measured angle is 106.7°. The lone pair takes a little more room than a bond, so it presses the bonds slightly together.
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/ladder/rung-1-a-lone-pair-takes-a-direction
- title: 'Rung 2: both ends of a C=O'
  q: In methanal, CH₂=O, give the hybridization of the C and of the O.
  steps:
  - do: 'The C is bonded to three atoms and has no lone pair: 3, so sp².'
    because: The O counts once, although the bond is double.
  - do: 'The O is bonded to one atom and has two lone pairs: 1 + 2 = 3, so sp².'
    because: A neutral O with two bonds has two lone pairs.
  a: Both are sp²
  check: 'An sp² carbon is flat, so its three angles should add up to 360°. Measured: 116.1° between the two H, and 121.9° between each H and the O. 116.1 + 121.9 + 121.9 = 359.9.'
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/ladder/rung-2-both-ends-of-a-c-o
- title: 'Rung 3: two double bonds on one carbon'
  q: Propadiene is CH₂=C=CH₂. Give the hybridization of its middle carbon, and count the σ and the π bonds of the molecule.
  steps:
  - do: 'The middle carbon is bonded to two atoms and has no lone pair: 2, so sp.'
    because: Each double bond leads to one neighbor.
  - do: 'σ: 4 C−H and 2 C−C make 6. π: one in each double bond makes 2.'
    because: Each double bond is one σ and one π.
  a: sp; 6 σ bonds and 2 π bonds
  check: "3 · 4 + 4 · 1 = 16 electrons, which is 8 pairs, and 6 + 2 = 8. The sp carbon spends its two leftover p orbitals on two π bonds, one to each side."
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/ladder/rung-3-two-double-bonds-on-one-carbon
- title: 'Rung 4: single bonds of different lengths'
  q: Ethane is CH₃−CH₃, propene is CH₃−CH=CH₂ and propyne is CH₃−C≡CH. Each has a CH₃ joined to a carbon by a single bond. Put those three single bonds in order, longest first.
  steps:
  - do: 'Name the carbon that each CH₃ is bonded to: sp³ in ethane, sp² in propene, sp in propyne.'
    because: It has 4, 3 and 2 neighbors in turn.
  - do: 'The share of s on that carbon climbs: one quarter, one third, one half.'
    because: One s is mixed with three, two and one p orbitals.
  - do: So the bond gets shorter from ethane to propene to propyne.
    because: More s holds the shared electrons more tightly.
  a: Ethane, then propene, then propyne
  check: The measured lengths are 1.536 Å, 1.488 Å and 1.460 Å.
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/ladder/rung-4-single-bonds-of-different-lengths
```

## Flash cards

```quarry-flash
- q: Which hybridization goes with angles of about 120°?
  a: sp², for an atom with three directions, which lie flat.
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/flash/which-hybridization-goes-with-angles-of
- q: What does a triple bond contain?
  a: One σ bond and two π bonds.
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/flash/what-does-a-triple-bond-contain
- q: How large is the share of s in an sp orbital?
  a: One half. It is one third in sp² and one quarter in sp³.
  id: organic-chemistry/structure-bonding-and-acids/hybrid-orbitals-sigma-and-pi-bonds/flash/how-large-is-the-share-of
```
