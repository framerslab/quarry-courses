---
id: "9a16cd72-28b6-59eb-b25a-c346320b729f"
slug: nucleophiles-electrophiles-and-arrow-moves
title: Follow electrons from nucleophile to electrophile
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Follow electrons from nucleophile to electrophile

## In plain words

Most reactions in this course begin when something with electrons to spare meets something short of them. Think of a full cup and an empty one: the pouring goes one way. The giver is called a **nucleophile**. It offers a lone pair or a π bond. The taker is called an **electrophile**. It has an atom with a + charge, or with a small share of one, written δ+, and that atom can take a pair. A curved arrow runs from the giver's pair to the taker's atom, and the pair becomes the new bond. When the atom that takes it is an H, you have met this already: the giver is then called a base, and the move is a proton transfer.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Move
  - Arrow starts at
  rows:
  - - Proton transfer
    - lone pair or π
  - - Attack
    - lone pair or π
  - - Leaving
    - σ bond
  - - Shift
    - C−H or C−C
  focus: []
caption: The four moves and the pair where the first arrow starts. Attack is nucleophilic attack, Leaving is the loss of a leaving group, and Shift is rearrangement.
```

![Values compared in marked rows](./assets/diagrams/nucleophiles-electrophiles-and-arrow-moves-picture-1.svg)

## Why it works

Opposite charges attract, so a pair of electrons is drawn to an atom that is partly positive. A carbon becomes one when it is bonded to a more electronegative atom, as in C=O or C−Cl: the shared electrons sit closer to the O or the Cl, and the carbon is left δ+. If that carbon already has eight electrons, it cannot take a pair unless it gives one up, so a second arrow moves a bond away in the same step. Count the electrons on the atom under attack, and you know whether one arrow is enough or two are needed.

## The rule

A **Lewis base** gives an electron pair, and a **Lewis acid** accepts one. A nucleophile is a Lewis base that forms a new bond, most often to carbon, and an electrophile is the Lewis acid it bonds to. Four moves, alone or together, build most of the reactions in which electrons move in pairs: proton transfer, nucleophilic attack, loss of a leaving group, and rearrangement. A **leaving group** is an atom or group that goes away with the pair of the bond that held it. Every arrow starts at a pair, and the total charge is the same before and after a step.

## How to do it

1. Mark the lone pairs, the charges, and δ+ at the less electronegative end of each polar bond.
2. Name the pair that will be given and the atom that will take it.
3. Draw the arrow from the pair to that atom.
4. Count the electrons there. An H has room for two, and a C, N or O has room for eight. If the atom was full, draw a second arrow that moves one of its bonds away, onto a neighbor or into the next bond.
5. Draw the product, work out the formal charges, and check that the total charge has not changed.

## Table

```quarry-table
head:
- Move
- Arrows
- Example
rows:
- - Proton transfer
  - 'two: a pair of the base, most often a lone pair, to H, and the H−A bond to A'
  - CH₃O⁻ + CH₃CO₂H → CH₃OH + CH₃CO₂⁻
- - Nucleophilic attack
  - one to the electron-poor atom, and a second one if that atom is full
  - HO⁻ + CH₂=O → HO−CH₂−O⁻
- - Loss of a leaving group
  - 'one: the bond to the atom that leaves'
  - (CH₃)₃C−Br → (CH₃)₃C⁺ + Br⁻
- - Rearrangement
  - 'one: a C−H or C−C bond next to a C⁺, moving over to it'
  - rung 4 of this lesson
```

## Worked example

```quarry-example
title: Two moves in a row
q: On paper, hydroxide ion, HO⁻, reacts with methanal, CH₂=O, in water, and the product is HO−CH₂−OH. Name the nucleophile and the electrophile of the first step, and name the two moves.
steps:
- do: 'HO⁻ is the giver: it has lone pairs and a − charge. The carbon of CH₂=O is the taker: it is δ+.'
  because: The O of the C=O pulls the shared electrons toward itself.
- do: First move, nucleophilic attack. One arrow runs from a lone pair of HO⁻ to the carbon. A second runs from the C=O π bond to its O. The result is HO−CH₂−O⁻.
  because: The carbon had eight electrons, so it gives up the π pair as it takes the new one.
- do: Second move, proton transfer. A lone pair on O⁻ takes an H from water, and the pair of that O−H bond stays on the water's O. The result is HO−CH₂−OH and HO⁻.
  because: The O⁻ is a base, and water can give it a proton.
a: |-
  HO⁻ is the nucleophile and CH₂=O the electrophile
  The moves are nucleophilic attack, then proton transfer
check: The total charge is −1 before, −1 after the attack and −1 after the proton transfer. Hydroxide comes back at the end, so it is not used up. In the first step HO⁻ trades a lone pair for a bond, so it is the giver.
id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/example
```

## The trap

Drawing the arrow from the H of an acid to the base. The proton does move that way, but the arrow follows electrons: it starts at an electron pair of the base, most often a lone pair, and points at the H.

## Other ways to see it

```quarry-ways
- label: By where to look
  text: 'Look for a likely giver first: a negative charge, a lone pair on O, N, S or a halogen, or a C=C. Then look for a likely taker: a carbon with a + charge, a carbon bonded to O, N or a halogen, or an H on O, N or a halogen. These marks find the candidates. Whether a pair reacts depends on both partners.'
- label: As one ion with two jobs
  text: HO⁻ that takes an H is a base, and the same HO⁻ that bonds to a carbon is a nucleophile. The two jobs are judged in different ways. A base is judged by how far the proton transfer goes, which pKa tells you. A nucleophile is judged by how fast it attacks. A strong base is often a fast nucleophile, but not always.
```

## Common mistakes

```quarry-counter
- wrong: A nucleophile always has a negative charge.
  why: What it needs is a pair to give.
  right: NH₃, H₂O and CH₂=CH₂ are neutral, and all three can act as nucleophiles.
- wrong: NH₄⁺ has its + charge on N, so a lone pair attacks the N.
  why: The N has four bonds and eight electrons, so it has no room for a pair.
  right: 'The lone pair takes an H⁺ from it: NH₄⁺ acts as an acid.'
```

## Tips

- Phile means loving. A nucleophile looks for a positive nucleus, and an electrophile looks for electrons.
- Tail at a pair, head at an atom or a bond. If your tail has no pair under it, the arrow is wrong.
- The arrows here move two electrons each. Reactions that move one electron at a time use a half-headed arrow and come later in the course.
- HCl, BF₃ and methanal harm the skin, the eyes and the lungs. Here they are worked on paper only.

## Reminders

```quarry-remind
- skill: Polar bonds
  text: Shared electrons sit closer to the more electronegative atom. In C−Cl, the Cl is δ− and the C is δ+.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one arrow is enough'
  q: Dimethyl ether, CH₃OCH₃, and BF₃ join to form (CH₃)₂O−BF₃. Which is the Lewis base, how many arrows are needed, and what are the formal charges on O and B?
  steps:
  - do: B in BF₃ has three bonds and no lone pair, so 6 electrons. The O has two lone pairs.
    because: B has 3 valence electrons and spends all of them on three bonds.
  - do: The ether is the Lewis base. One arrow runs from a lone pair on O to B.
    because: B has room for a pair, so nothing has to leave.
  - do: 'O: 6 − 2 − 3 = +1. B: 3 − 0 − 4 = −1.'
    because: Valence electrons − unshared electrons − bonds.
  a: The ether is the Lewis base; one arrow; +1 on O and −1 on B
  check: "+1 and −1 add up to 0, the total charge of the two neutral molecules, and B now has eight electrons."
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/ladder/rung-1-one-arrow-is-enough
- title: 'Rung 2: a proton changes hands'
  q: Methylamine, CH₃NH₂, reacts with HCl. Describe the arrows and give the products.
  steps:
  - do: 'First arrow: from the lone pair on N to the H of HCl.'
    because: The pair is given to the H, which is δ+.
  - do: 'Second arrow: from the H−Cl bond to Cl.'
    because: An H has room for two electrons only, so its old bond has to go.
  a: 'CH₃NH₃⁺ and Cl⁻, by two arrows: lone pair on N to H, and H−Cl bond to Cl'
  check: 'The direction is right: HCl has pKa about −8, and CH₃NH₃⁺ has pKa about 10.6, so the products are favored.'
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/ladder/rung-2-a-proton-changes-hands
- title: 'Rung 3: a leaving group leaves'
  q: The ion (CH₃)₂CH−OH₂⁺ falls apart into water and a carbon ion. Describe the arrow, and give the formal charge of the O and of the middle carbon before and after.
  steps:
  - do: One arrow, from the C−O bond to the O.
    because: The water leaves with the pair of the bond that held it.
  - do: 'The O: 6 − 2 − 3 = +1 before, and 6 − 4 − 2 = 0 after.'
    because: Its shared pair has become a lone pair.
  - do: 'The carbon: 4 − 0 − 4 = 0 before, and 4 − 0 − 3 = +1 after.'
    because: It has lost a bond and gained no lone pair.
  a: One arrow, from the C−O bond to the O. The O goes from +1 to 0, and the carbon goes from 0 to +1; the products are H₂O and (CH₃)₂CH⁺
  check: The total charge is +1 before and +1 after. Water is neutral, so the + has to be on the carbon ion.
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/ladder/rung-3-a-leaving-group-leaves
- title: 'Rung 4: a hydrogen moves with its pair'
  q: In the left ion, the hydrogen on the ring carbon beside the CH⁺ moves over, together with the pair of its C−H bond. Show that the right ion is the result.
  visual:
    kind: smiles
    params:
      smiles: C[CH+]C1CCCCC1.CC[C+]2CCCCC2
    caption: Left, the + charge is on the CH beside the ring. Right, it is on a carbon of the ring.
    given: true
  steps:
  - do: The arrow starts at the C−H bond of the ring carbon and points to the CH⁺.
    because: The pair goes to the carbon that lacks electrons, and the H goes with it.
  - do: The CH⁺ gains an H and a pair, so it becomes CH₂ with no charge.
    because: 'It has four bonds now: 4 − 0 − 4 = 0.'
  - do: The ring carbon has lost a bond, so it has three bonds and a + charge.
    because: "4 − 0 − 3 = +1."
  a: 'CH⁺ becomes CH₂, and the ring carbon beside it becomes C⁺: the ion on the right'
  check: 'Hydrogens on the left: 3 + 1 + 1 + 10 = 15. On the right: 3 + 2 + 0 + 10 = 15. Both ions are C₈H₁₅⁺.'
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/ladder/rung-4-a-hydrogen-moves-with-its
```

## Flash cards

```quarry-flash
- q: What does an electrophile do?
  a: It takes an electron pair, at an atom with a + charge or a δ+.
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/flash/what-does-an-electrophile-do
- q: What does a leaving group take with it?
  a: The electron pair of the bond that held it.
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/flash/what-does-a-leaving-group-take
- q: Name the four moves in which electrons travel in pairs.
  a: Proton transfer, nucleophilic attack, loss of a leaving group and rearrangement.
  id: organic-chemistry/structure-bonding-and-acids/nucleophiles-electrophiles-and-arrow-moves/flash/name-the-four-moves-in-which
```
