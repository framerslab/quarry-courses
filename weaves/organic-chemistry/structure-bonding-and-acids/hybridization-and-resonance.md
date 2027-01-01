---
id: b91a3447-6da3-52c8-8744-334fd2e6bc5d
slug: hybridization-and-resonance
title: 'Hybridization and resonance: find the conjugated row'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Hybridization and resonance: find the conjugated row

## In plain words

In a bucket line, water travels only while each person stands within reach of the next, and one gap stops it. Electrons spread along a row of atoms in the same way. Every atom in the row has to offer a p orbital, and the p orbitals have to stand side by side. A row of three or more such atoms is **conjugated**. In buta-1,3-diene, CH₂=CH−CH=CH₂, every carbon is sp² and offers a p orbital, so the row is four carbons long. In penta-1,4-diene, CH₂=CH−CH₂−CH=CH₂, the middle CH₂ is sp³ and has no p orbital to offer, so the row is broken. A nitrogen or an oxygen next to a π bond can join the row with a lone pair.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: C=CC=C.C=CCC=C
caption: 'Left, buta-1,3-diene: four sp² carbons in a row, conjugated. Right, penta-1,4-diene: the sp³ corner in the middle breaks the row.'
```

![Chemical structure C=CC=C.C=CCC=C](./assets/diagrams/hybridization-and-resonance-picture-1.svg)

## Why it works

Electrons spread over more atoms have lower energy, and an atom with a lone pair gains from that only if the pair sits in a p orbital. So a nitrogen next to a C=O, which counts 4 and should be sp³, becomes sp² and flat instead. Formamide, HCONH₂, shows it. The three angles at its nitrogen, 121.6°, 120.0° and 118.5°, add up to about 360°, the mark of a flat atom. In ammonia they add up to 320°. The C−N bond of formamide is 1.350 Å long, against 1.471 Å in methylamine, because it is partly a double bond.

## The rule

Three or more atoms in a row that each offer a p orbital, side by side, are conjugated. An atom offers one if it has a π bond, if it has an empty p orbital (a carbon with a + charge), or if it stands next to such an atom and holds a lone pair in a p orbital that lines up with that atom's p orbital. A carbon with one unpaired electron in a p orbital joins a row in the same way, as a later unit shows. An atom that joins with a lone pair is sp²: leave that pair out of its count. An atom that already has a π bond in the row keeps its lone pair out of the row, in a hybrid orbital: sp² for the N of a C=N, sp for the N of a C≡N. Each atom joins the row with one p orbital, so an O that joins through a lone pair gives only one of its pairs.

## How to do it

1. Draw the hidden hydrogens and the lone pairs. Mark every atom that has a π bond, and every carbon with a + charge.
2. Look at the neighbors of the atoms you marked in the first step, and only of those. A neighbor with a lone pair and no π bond of its own gets a mark too.
3. Follow the marks. Three or more marked atoms in a row are conjugated if their p orbitals can line up. An sp³ carbon ends the row, and so does a carbon with a double bond on each side, as in CH₂=C=CH₂, because its two p orbitals stand at right angles.
4. Give each atom that joined with a lone pair sp². Count all the others the usual way.
5. To see where the electrons go, draw the resonance arrows along the row.

## Table

```quarry-table
head:
- Atom
- Neighbors + lone pairs
- In the row?
- Hybridization
rows:
- - N of CH₃NH₂
  - "3 + 1"
  - 'no: no π bond next to it'
  - sp³
- - N of HCONH₂
  - "3 + 1"
  - 'yes: its lone pair is next to C=O'
  - sp²
- - O of the OH in CH₃CO₂H
  - "2 + 2"
  - 'yes: one of its lone pairs joins'
  - sp²
- - N of pyridine, a benzene ring with N in place of one CH
  - "2 + 1"
  - yes, with its π bond; its lone pair is not
  - sp²
- - charged C of CH₂=CH−CH₂⁺
  - "3 + 0"
  - 'yes: its p orbital is empty'
  - sp²
```

## Worked example

```quarry-example
title: How far does the row reach?
q: "4-Aminobut-3-en-2-one is drawn here. Which atoms form one conjugated row, what is the hybridization of the nitrogen, and which atom gains a negative charge when the lone pair on N moves into the row and the arrows are carried on to its far end? Number the carbons 1 to 4 from the left."
visual:
  kind: smiles
  params:
    smiles: CC(=O)C=CN
    name: "4-Aminobut-3-en-2-one"
  caption: 'From the left: a line end (carbon 1), a C=O (carbon 2), a C=C (carbons 3 and 4) and NH₂.'
  given: true
steps:
- do: Mark O and carbon 2 for the C=O, and carbons 3 and 4 for the C=C.
  because: Both atoms of a π bond offer a p orbital.
- do: Mark N. Leave carbon 1 out.
  because: N has a lone pair, no π bond of its own, and stands next to carbon 4. Carbon 1 is a CH₃ with four σ bonds.
- do: The row is O, C2, C3, C4, N. The nitrogen is bonded to three atoms and its pair is in a p orbital, so it is sp².
  because: A lone pair in the row is left out of the count.
- do: 'Arrows: the pair on N becomes C=N, the C=C pair moves to between carbons 3 and 2, and the C=O pair moves onto O.'
  because: Each carbon that takes a pair passes one on, so none goes above eight electrons.
a: |-
  O, C2, C3, C4 and N form one row of five atoms
  The nitrogen is sp²
  The oxygen gains the negative charge
check: 'Formal charges after the arrows: N has 5 − 0 − 4 = +1 and O has 6 − 6 − 1 = −1. The total is 0, as before. In this drawing N has three neighbors and no lone pair, which counts 3: sp². The arrows ran from N over carbons 4, 3 and 2 to O, which is the whole row of five.'
id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/example
```

## The trap

Giving the nitrogen of an amide sp³ because it has three neighbors and a lone pair. Look one atom farther: the pair is next to a C=O, so it sits in a p orbital, and the nitrogen is sp² and flat.

## Other ways to see it

```quarry-ways
- label: As dominoes
  text: Stand dominoes in a line, all facing the same way, and a push at one end reaches the other. Turn one domino sideways and the push stops there. A p orbital turned to a right angle stops the electrons in the same way, and a small twist weakens the overlap, so the atoms of a conjugated row tend to lie in one plane.
- label: By testing with arrows
  text: Not sure whether a lone pair is in the row? Try to draw its resonance arrow. In formamide, HCONH₂, the pair on N can become C=N while the C=O pair moves onto O, so the pair is in the row. In methylamine, CH₃NH₂, no arrow can be drawn, so the pair stays at home on an sp³ nitrogen.
```

## Common mistakes

```quarry-counter
- wrong: Two double bonds in one molecule are always conjugated.
  why: An sp³ carbon between them has no p orbital to offer.
  right: Two double bonds with one single bond between them are conjugated if their p orbitals can stand side by side, as in CH₂=CH−CH=CH₂. Farther apart, they need a p orbital on every atom between them as well.
- wrong: Both lone pairs of the OH oxygen in CH₃CO₂H join the row.
  why: The oxygen has one p orbital to put side by side with the C=O. Its second pair is in an sp² orbital that points out of the way.
  right: One pair joins, and one stays out.
```

## Tips

- A row can begin and end at O, N or a carbon with a + charge, not only at a C=C.
- A nitrogen that has joined a row with its lone pair is flat, or nearly so: its three angles add up to about 360°.

## Reminders

```quarry-remind
- skill: Hybridization from VSEPR
  text: 'The hybridization of an atom matches the shape VSEPR gives it: 4 electron groups sp³, 3 groups sp², 2 groups sp.'
- skill: Hidden hydrogens and lone pairs
  text: 'Put back what a skeletal structure leaves out before you move an arrow: a carbon with four σ bonds has no room for another pair.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: two rings'
  q: Both rings have the formula C₆H₈ and two C=C bonds. In which one are the double bonds conjugated?
  visual:
    kind: smiles
    params:
      smiles: C1=CC=CCC1.C1=CCC=CC1
    caption: Two rings of six carbons, each with two double bonds in different places.
    given: true
  steps:
  - do: 'Left ring: one single bond separates the two double bonds, so four sp² carbons stand in a row.'
    because: Each of the four offers a p orbital.
  - do: 'Right ring: on both sides, a CH₂ stands between the double bonds.'
    because: A CH₂ with four σ bonds is sp³ and offers no p orbital.
  a: The left ring
  check: Four atoms marked in a row on the left; two separate pairs on the right, and a pair is too short to count as a row.
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/ladder/rung-1-two-rings
- title: 'Rung 2: two nitrogens in one molecule'
  q: This molecule has two nitrogens. Give the hybridization of each.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)NCCN
    caption: An NH next to a C=O, two more corners, and an NH₂ at the end.
    given: true
  steps:
  - do: 'The NH stands next to the C=O, so its lone pair joins the row: sp².'
    because: It has a lone pair and no π bond, and its neighbor has a π bond.
  - do: 'The NH₂ stands next to a CH₂. It counts 3 + 1 = 4: sp³.'
    because: An sp³ carbon offers no p orbital, so there is no row to join.
  a: The NH next to the C=O is sp². The NH₂ at the end is sp³.
  check: Try the arrows. The pair on the NH can become C=N while the C=O pair moves onto O. For the NH₂, the next carbon already has four σ bonds, so no arrow fits.
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/ladder/rung-2-two-nitrogens-in-one-molecule
- title: 'Rung 3: two nitrogens in one ring'
  q: In imidazole one nitrogen has a double bond and the other holds an H. In which kind of orbital does each nitrogen keep its lone pair?
  visual:
    kind: smiles
    params:
      smiles: C1=CN=CN1
      formula: C3H4N2
      name: Imidazole
    caption: 'A flat ring of five atoms: one C=C, one C=N, and an NH.'
    given: true
  steps:
  - do: 'The N of the C=N counts 2 atoms + 1 lone pair = 3: sp². Its p orbital is in the π bond, so its lone pair is in an sp² orbital, in the plane of the ring.'
    because: An atom joins the row with one p orbital, and this one is taken.
  - do: The NH has no π bond of its own and stands next to atoms that have one. Its lone pair is in a p orbital, and it is sp² too.
    because: It joins the row with its lone pair.
  a: |-
    The N of the C=N: an sp² orbital in the plane of the ring
    The NH: a p orbital that is part of the row
  check: This predicts that a proton added to imidazole goes to the N of the C=N, whose pair is free, and it does.
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/ladder/rung-3-two-nitrogens-in-one-ring
- title: 'Rung 4: a bond that resists turning'
  q: The C−N bond of formamide, HCONH₂, resists turning. The C−N bond of methylamine, CH₃NH₂, turns with little effort. Explain the difference.
  steps:
  - do: In formamide the lone pair on N sits in a p orbital that stands side by side with the p orbitals of the C=O.
    because: N is next to a π bond, so it joins the row.
  - do: Turning the NH₂ by 90° puts that p orbital at a right angle to the others, and the overlap is lost.
    because: Side-by-side overlap needs p orbitals that point the same way.
  - do: In methylamine the C−N bond is a σ bond alone, and turning leaves it as it is.
    because: A σ bond lies along the line between the two atoms.
  a: Turning formamide's C−N bond breaks the conjugation, which costs energy. Methylamine has no conjugation to lose.
  check: 'The lengths agree: 1.350 Å in formamide, partly a double bond, and 1.471 Å in methylamine, a plain single bond.'
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/ladder/rung-4-a-bond-that-resists-turning
```

## Flash cards

```quarry-flash
- q: What makes a row of atoms conjugated?
  a: Three or more atoms in a row each offer a p orbital, and the p orbitals stand side by side.
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/flash/what-makes-a-row-of-atoms
- q: What is the hybridization of the nitrogen in CH₃CONH₂?
  a: sp², because its lone pair is in a p orbital next to the C=O.
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/flash/what-is-the-hybridization-of-the
- q: Why is penta-1,4-diene, CH₂=CH−CH₂−CH=CH₂, not conjugated?
  a: Its middle CH₂ is sp³ and has no p orbital to offer.
  id: organic-chemistry/structure-bonding-and-acids/hybridization-and-resonance/flash/why-is-penta-1-4-diene-ch2-ch-ch2-ch-ch2
```
