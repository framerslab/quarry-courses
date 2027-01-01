---
id: "6c6a131c-ca1f-5979-9ec2-f9be64425ce3"
slug: carbonyl-groups-told-apart
title: Tell the carbonyl groups apart by their neighbors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Tell the carbonyl groups apart by their neighbors

## In plain words

One small piece, a carbon joined to an oxygen by a double bond, turns up in a great many molecules, and what stands next to it changes what it is. A door works the same way: one door opens onto a street and another onto a cupboard. The piece C=O is called a **carbonyl**. Its carbon has two more bonds, so look at the two atoms on the other ends of them. A hydrogen there, beside a carbon or a second hydrogen, makes an aldehyde. Two carbons make a ketone. An OH makes a carboxylic acid. An O that leads on to another carbon makes an ester. A nitrogen makes an amide. The carbonyl and its neighbor are read together, as one group with one name.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: CCC(=O)OC
  formula: C4H8O2
  name: Methyl propanoate
caption: 'Methyl propanoate: the C=O carbon holds a carbon on one side and an O that leads to CH₃ on the other, so this is an ester.'
```

![Methyl propanoate](./assets/diagrams/carbonyl-groups-told-apart-picture-1.svg)

## Why it works

An oxygen or a nitrogen next to the C=O has a lone pair, and that pair is partly shared with the carbonyl. You will draw this sharing two lessons from now. It changes both partners. The OH of a carboxylic acid gives up its hydrogen far more readily than the OH of an alcohol, and the nitrogen of an amide is a much weaker base than the nitrogen of an amine. So the two behave as a unit. Splitting an acid into a ketone and an alcohol, or an amide into a ketone and an amine, predicts the wrong chemistry.

## The rule

R stands for any group joined through carbon. Look at the two atoms bonded to the C=O carbon besides the O of the C=O. An H, and a carbon or a second H: aldehyde, RCHO, or CH₂=O for the smallest one. Two carbons: ketone, RCOR′. An OH: carboxylic acid, RCO₂H. An O that leads to a carbon with no C=O of its own: ester, RCO₂R′. An N: amide, RCONH₂, RCONHR′ or RCONR′₂. In an acid, an ester or an amide the other neighbor is a carbon, or an H, as in HCO₂H and its esters and amides. A nitrile, RC≡N, has no C=O. It is learned with this family because its carbon, like the carbon of an acid, an ester or an amide, has three bonds to O or N.

## How to do it

1. Find each C=O in the drawing.
2. Put a finger on its carbon and name the two atoms at the other ends of its remaining bonds. A bond you cannot see goes to H.
3. Is one of them N? The group is an amide.
4. Is one of them O? Follow it. OH makes a carboxylic acid, and an O that goes on to a carbon with no C=O of its own makes an ester.
5. Neither? An H makes an aldehyde, and two carbons make a ketone.
6. Name the groups that are left, using each O and each N once.

## Table

```quarry-table
head:
- Group
- Beside the C=O carbon
- Example
rows:
- - Aldehyde
  - H, and a carbon or a second H
  - CH₃CHO, ethanal
- - Ketone
  - two carbons
  - CH₃COCH₃, propanone (acetone)
- - Carboxylic acid
  - OH
  - CH₃CO₂H, acetic acid
- - Ester
  - O that leads to a carbon with no C=O of its own
  - CH₃CO₂CH₃, methyl acetate
- - Amide
  - "N"
  - CH₃CONH₂, acetamide
- - Nitrile
  - 'no C=O: a C≡N'
  - CH₃CN, acetonitrile
```

## Worked example

```quarry-example
title: A nitrogen near a C=O, and not on it
q: Methyl anthranilate, a flavoring compound, is drawn here. Name every functional group, and say whether its nitrogen belongs to an amide.
visual:
  kind: smiles
  params:
    smiles: COC(=O)c1ccccc1N
    formula: C8H9NO2
    name: Methyl anthranilate
  caption: An aromatic ring with an NH₂ and, on the next ring carbon, a C=O.
  given: true
steps:
- do: The C=O carbon is bonded to a ring carbon and to an O. That O goes on to a line end, CH₃. The group is an ester.
  because: The O beside the C=O carbon leads to a carbon that has no C=O of its own.
- do: The N is bonded to a ring carbon, not to the C=O carbon. It is an amine.
  because: An amide has its N on the C=O carbon itself.
- do: The six-membered ring with a circle is an aromatic ring.
  because: The circle stands for three double bonds spread around the ring.
a: An ester, an amine and an aromatic ring; the nitrogen is not part of an amide
check: 'Every heteroatom is used once: both O atoms in the ester, the N in the amine. The count agrees with the formula: carbons 6 + 1 + 1 = 8, hydrogens 4 + 2 + 3 = 9.'
id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/example
```

## The trap

Naming the C=O first and its neighbor afterward, which turns one acid into a ketone plus an alcohol. Look at both neighbors of the C=O carbon before you say any name, and use each O and N once.

## Other ways to see it

```quarry-ways
- label: As an address
  text: C=O is the house number, and the neighbors are the street. The number alone does not find the house. Read the two atoms beside the C=O carbon first, then say the name.
- label: One frame, five neighbors
  text: 'Keep CH₃−C=O and change what fills the last place on the carbon. H: CH₃CHO, an aldehyde. CH₃: CH₃COCH₃, a ketone. OH: CH₃CO₂H, a carboxylic acid. OCH₃: CH₃CO₂CH₃, an ester. NH₂: CH₃CONH₂, an amide.'
```

## Common mistakes

```quarry-counter
- wrong: HCONH₂ has an H on its C=O carbon, so it is an aldehyde.
  why: The other neighbor is N, and an O or an N beside the C=O carbon decides the name first.
  right: HCONH₂, formamide, is an amide.
- wrong: CH₃CO₂CH₂CH₃ holds an ether, because one of its O atoms sits between two carbons.
  why: One of those two carbons is the C=O carbon.
  right: It holds one group, an ester, and both O atoms belong to it.
```

## Tips

- In the smallest acid, ester or amide, H can stand in the place of the R on the C=O carbon: HCO₂H is a carboxylic acid.
- CHO at the end of a condensed formula is an aldehyde. An alcohol at the end of a chain is CH₂OH.
- A C=O with a halogen beside it, with an O that joins it to a second C=O, or with an O or N on both sides as in urea, H₂NCONH₂, has a name of its own and is not in this table.

## Reminders

```quarry-remind
- skill: Hidden hydrogens
  text: A neutral carbon holds 4 − b hydrogens. A C=O carbon drawn at the end of a chain, with nothing else on it, has 3 bonds drawn, so it holds 1.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: at the end of a chain'
  q: A zigzag of four carbons ends in =O. Is this an aldehyde or a ketone?
  visual:
    kind: smiles
    params:
      smiles: CCCC=O
    caption: Four carbons, the last one joined to O by a double bond.
    given: true
  steps:
  - do: The C=O carbon has one other bond drawn, to a carbon.
    because: It is the last corner of the chain.
  - do: "2 + 1 = 3 bonds are drawn, so one hydrogen is hidden there."
    because: A neutral carbon has four bonds.
  a: An aldehyde, CH₃CH₂CH₂CHO
  check: A ketone needs a carbon on both sides of the C=O carbon, so its C=O is never at the end of a chain.
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/ladder/rung-1-at-the-end-of-a-chain
- title: 'Rung 2: one formula, two molecules'
  q: Both molecules have the formula C₄H₈O₂. Name the functional groups of each.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)CCO.CCCC(=O)O
    caption: 'Two molecules, C₄H₈O₂ each: in the left one the OH is two carbons away from the C=O carbon, in the right one it is on it.'
    given: true
  steps:
  - do: 'Left: the C=O carbon stands between two carbons, so it is a ketone. The OH is on a CH₂ farther along, so it is an alcohol.'
    because: The OH is not on the C=O carbon, so the two groups are separate.
  - do: 'Right: the OH is on the C=O carbon, so the two together are a carboxylic acid.'
    because: Neighbors of the C=O carbon are read with it.
  a: |-
    Left: a ketone and an alcohol
    Right: a carboxylic acid
  check: 'Hydrogens on the left: 3 + 2 + 2 + 1 = 8. On the right: 3 + 2 + 2 + 1 = 8. The formula is the same, so only the arrangement differs. Read the neighbors once more: on the left the C=O carbon holds two carbons, and on the right it holds one carbon and an OH.'
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/ladder/rung-2-one-formula-two-molecules
- title: 'Rung 3: a nitrogen with no hydrogen'
  q: DEET, used in insect repellents, is drawn here. Which group holds its nitrogen, and why is no hydrogen written on the N?
  visual:
    kind: smiles
    params:
      smiles: CCN(CC)C(=O)c1cccc(C)c1
      formula: C12H17NO
      name: DEET
    caption: A nitrogen with three bonds to carbon, one of them to the carbon of a C=O.
    given: true
  steps:
  - do: One of the three carbons on N is the carbon of the C=O, so the group is an amide.
    because: An N on the C=O carbon makes an amide, whatever else the N holds.
  - do: 'The N has three bonds: one to the C=O carbon and two to CH₂ groups.'
    because: A neutral nitrogen has three bonds, so none is left for a hydrogen.
  a: An amide of the form RCONR′₂; its N already has three bonds to carbon
  check: 'Carbons: 4 in the two CH₂CH₃ groups, 1 in the C=O, 6 in the ring and 1 on it make 12. Hydrogens: 10 + 4 + 3 = 17. That is C₁₂H₁₇NO, with none on N.'
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/ladder/rung-3-a-nitrogen-with-no-hydrogen
- title: 'Rung 4: two members of the family'
  q: Name the two functional groups in this molecule and give its formula.
  visual:
    kind: smiles
    params:
      smiles: CCOC(=O)CC#N
    caption: A C=O with an O beside it on the left, and a triple bond to N on the right.
    given: true
  steps:
  - do: The C=O carbon holds a CH₂ and an O that leads to CH₂CH₃, so it is an ester. Both O atoms belong to it.
    because: The O beside the C=O carbon goes on to a carbon.
  - do: The C≡N is a nitrile.
    because: Its carbon has three bonds to N and one to the chain.
  - do: 'Carbons: CH₃, CH₂, C=O, CH₂ and C≡N, 5 in all. Hydrogens: 3 + 2 + 2 = 7.'
    because: The carbons of the C=O and the C≡N already have four bonds.
  a: An ester and a nitrile; C₅H₇NO₂
  check: 'Take ethyl acetate, CH₃CO₂CH₂CH₃, which is C₄H₈O₂, and trade one H for CN: C₅H₇NO₂. Both O atoms are in the ester and the N is in the nitrile.'
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/ladder/rung-4-two-members-of-the-family
```

## Flash cards

```quarry-flash
- q: What is a carbonyl?
  a: 'The piece C=O: a carbon joined to an oxygen by a double bond.'
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/flash/what-is-a-carbonyl
- q: 'A C=O carbon with a carbon on each side: which group is it?'
  a: A ketone.
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/flash/a-c-o-carbon-with-a
- q: How does an ester differ from a carboxylic acid?
  a: In an ester, the O beside the C=O carbon leads on to a carbon. In the acid, it holds an H.
  id: organic-chemistry/structure-bonding-and-acids/carbonyl-groups-told-apart/flash/how-does-an-ester-differ-from
```
