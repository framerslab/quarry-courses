---
id: "7c538f43-8617-57fa-a7e0-c7bd4d9fa525"
slug: syn-and-anti-additions-and-ozonolysis
title: Syn and anti additions, and ozonolysis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Syn and anti additions, and ozonolysis

## In plain words

A double bond is flat, like a sheet of paper, so it has two faces. Two new groups can land on the same face, called **syn addition**, or on opposite faces, called **anti addition**. The way a reagent works decides which. Bromine, Br₂, first lays one bromine across both carbons on one face, in a three-membered ring called a **bromonium ion**. That face is now covered, so the second bromine comes in on the other. Hydrogen on a metal does the opposite: the alkene lies flat on the metal and takes both hydrogens from that side. Ozone, O₃, does something else again. It cuts the double bond right through and caps each end with an oxygen. This is called **ozonolysis**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Reagent
  - What it adds
  - Faces
  rows:
  - - Br₂
    - Br and Br
    - anti
  - - H₂ on Pd
    - H and H
    - syn
  - - OsO₄
    - OH and OH
    - syn
  - - RCO₃H
    - one O
    - syn
  focus:
  - 1
caption: Of these four, only bromine puts its two groups on opposite faces. A peroxy acid, RCO₃H, lays one oxygen across both carbons.
```

![Values compared in marked rows](./assets/diagrams/syn-and-anti-additions-and-ozonolysis-picture-1.svg)

## Why it works

The faces matter because the C=C cannot twist while the first bond forms. Groups that were cis on the alkene start out on one side, groups that were trans start out on opposite sides, and the reagent adds its own pattern on top. So when an addition makes two chiral centers, a cis alkene and its trans isomer give different stereoisomers from the same reagent. On a ring you can see the result directly: syn addition leaves the two new groups cis, and anti addition leaves them trans.

## The rule

Anti: Br₂ and Cl₂ in a solvent that does not join in, such as CH₂Cl₂, through a bridged ion. Syn: H₂ on palladium, platinum or nickel; OsO₄, which leads to two OH groups; a peroxy acid, which gives a three-membered ring with one oxygen, called an **epoxide**. Ozone, then dimethyl sulfide, (CH₃)₂S, turns each carbon of the C=C into a C=O: a ketone if it holds two carbon groups, an aldehyde if it holds one, and methanal, CH₂O, if it holds none.

## How to do it

1. Name what the reagent adds, and whether it works syn or anti.
2. On a ring, draw the two new groups cis for syn and trans for anti.
3. On a chain, draw the alkene flat and add the groups to the right faces. If that makes two chiral centers and the alkene had none, turn the new single bond and look for a mirror plane. If some position has one, the product is a single meso compound. If none has, it is a pair of mirror-image forms.
4. For ozone, rub out the C=C and write =O on each of its two carbons.
5. Count the carbons on both sides of the arrow.

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/example
title: One ring, three reagents
q: What does cyclopentene give (a) with Br₂, (b) with OsO₄ and the step that frees the diol, and (c) with ozone and then dimethyl sulfide?
steps:
- do: '(a) Two Br atoms, on opposite faces: trans.'
  because: The bromonium ion covers one face, so bromide joins from the other.
- do: '(b) Two OH groups, on one face: cis.'
  because: OsO₄ hands over both oxygens from one side.
- do: (c) The C=C is cut, and its two carbons become C=O. Each held one H and one carbon of the ring, so both are aldehydes.
  because: A carbon of the C=C with one carbon group gives an aldehyde. The ring opens, because both ends were in it.
a: |-
  (a) trans-1,2-Dibromocyclopentane, as both mirror-image forms
  (b) cis-Cyclopentane-1,2-diol, a meso compound
  (c) Pentanedial, OHC−CH₂−CH₂−CH₂−CHO
check: Each product keeps the ring's 5 carbons. In (b) a mirror plane runs between the two OH carbons; in (a) there is none, since one Br is up and the other down.
```

## The trap

Calling the product cis or trans from the word syn or anti alone. The words match on a ring, for the two new groups. On an open chain, draw the groups and turn the bond before you name anything.

## Other ways to see it

```quarry-ways
- label: As paper and stickers
  text: Lay a strip of paper flat. Two stickers on the top side are a syn addition. One on the top and one on the underside are an anti addition. A bridge taped across the top leaves only the underside free, and that is what bromine does.
- label: As SN2 from the back
  text: In the bromonium ion each carbon holds the bridging bromine as its leaving group. Bromide attacks one of the two carbons from the side opposite the bridge, as in any SN2 step, and the bridge opens. So anti addition is the inversion you met in the first lesson, at work in a small ring.
```

## Going further

```quarry-parts
- title: Bromine in water
  plain: When bromine meets an alkene in water, the bromonium ion forms as before, but there is far more water around than bromide. So water opens the bridge. It attacks the more substituted carbon, because that carbon carries more of the positive charge, and it comes from the side opposite the bromine. After it loses an H⁺, one carbon holds OH and the other holds Br.
  facts:
  - OH ends on the more substituted carbon, and Br on the other.
  - OH and Br are anti.
  - The product is called a bromohydrin.
  example:
    id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/bromine-in-water/example
    title: Which carbon takes the OH?
    q: Bromine adds to 2-methylbut-1-ene, CH₂=C(CH₃)−CH₂−CH₃, in water. What is the product?
    steps:
    - do: The bromonium ion bridges carbons 1 and 2.
      because: The first bromine lies across both carbons of the C=C.
    - do: Water joins carbon 2, and Br stays on carbon 1.
      because: Carbon 2 holds two carbon groups and carbon 1 holds none, so carbon 2 carries more of the charge.
    a: "1-Bromo-2-methylbutan-2-ol, BrCH₂−C(OH)(CH₃)−CH₂−CH₃"
    check: 'Added in all: Br and OH. C₅H₁₀ becomes C₅H₁₁BrO. The OH is on the carbon with the two carbon groups, and Br on the CH₂ end.'
- title: Two OH groups, cis or trans
  plain: There are two ways to put an OH on each carbon of a C=C, and on a ring they give different products. Osmium tetroxide, OsO₄, hands over two oxygens from one face, so the two OH groups are cis. A peroxy acid makes an epoxide first. Then water with a little acid opens the three-membered ring from the back, as in SN2, so the two OH groups are trans.
  facts:
  - 'OsO₄, then a step that frees the product from osmium: syn, a cis diol on a ring.'
  - 'RCO₃H, then water and acid: anti overall, a trans diol on a ring.'
  example:
    id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/two-oh-groups-cis-or-trans/example
    title: A diol on a seven-membered ring
    q: Cycloheptene is to become trans-cycloheptane-1,2-diol. Which of the two routes does it?
    steps:
    - do: Trans on a ring means that the two OH groups are on opposite faces, so the addition has to be anti overall.
      because: The two carbons of the C=C are in the ring, and each new group is either above it or below it.
    - do: 'Take the epoxide route: a peroxy acid, then water with a little acid.'
      because: The epoxide covers one face, and water has to come in on the other.
    a: "1. RCO₃H, 2. H₂O with acid"
    check: OsO₄ would put both OH groups on one face and give the cis diol, the other isomer.
```

## Common mistakes

```quarry-counter
- wrong: Bromine and cyclohexene give the cis dibromide, because both atoms come from one Br₂ molecule.
  why: The two atoms do not land together. The first forms a bridge over one face, and the second comes as Br⁻ from the other.
  right: The product is trans-1,2-dibromocyclohexane, as both mirror-image forms.
- wrong: Ozone turns cyclopentene into two small molecules.
  why: Both ends of the double bond are in one ring, so cutting it opens the ring and leaves one chain.
  right: Cyclopentene gives one molecule, pentanedial.
```

## Tips

- Bromonium ions open from the back, and so do epoxides, so what comes in ends anti to the bridge.
- Number the ring carbons before you cut a ring with ozone, so that none gets lost.
- Ozone, bromine and osmium tetroxide are toxic, and hydrogen is explosive. Here you use them on paper.

## Reminders

```quarry-remind
- skill: Enantiomers, meso, and Fischer
  text: A molecule with chiral centers and a mirror plane is the same as its mirror image, so it is one meso compound and not a pair.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/ladder/rung-1-two-hydrogens
  title: 'Rung 1: two hydrogens'
  q: "1-Ethyl-2-methylcyclopentene takes up H₂ on palladium. Are the ethyl and methyl groups of the product cis or trans?"
  steps:
  - do: Both hydrogens join from one face, say the bottom.
    because: The alkene lies on the metal and takes them from that side.
  - do: Ethyl and methyl are both pushed to the top.
    because: Each carbon of the old C=C has one place below and one above, and H has taken the one below.
  a: 'Cis: cis-1-ethyl-2-methylcyclopentane'
  check: Adding from the top puts both groups at the bottom, which is also cis. The two results are mirror images.
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/ladder/rung-2-cut-and-cap
  title: 'Rung 2: cut and cap'
  q: What do you get from 2-methylpent-2-ene, (CH₃)₂C=CH−CH₂−CH₃, with ozone and then dimethyl sulfide?
  steps:
  - do: 'Cut between carbons 2 and 3: a piece of 3 carbons and a piece of 3 carbons.'
    because: Carbon 2 brings its two methyl groups, and carbon 3 brings its ethyl group.
  - do: 'Cap both ends with =O: (CH₃)₂C=O and O=CH−CH₂−CH₃.'
    because: Carbon 2 holds two carbon groups, so it gives a ketone. Carbon 3 holds one and an H, so it gives an aldehyde.
  a: Propanone (acetone) and propanal
  check: "3 + 3 = 6 carbons, as many as the alkene has. The carbon with two methyl groups has become the ketone, and the one with an H the aldehyde."
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/ladder/rung-3-from-pieces-to-alkene
  title: 'Rung 3: from the pieces to the alkene'
  q: An alkene C₇H₁₄ gives propanal, CH₃−CH₂−CHO, and butan-2-one, CH₃−CO−CH₂−CH₃, with ozone and then dimethyl sulfide. What is the alkene?
  steps:
  - do: 'Take off the two O atoms and join the two C=O carbons by a C=C: CH₃−CH₂−CH=C(CH₃)−CH₂−CH₃.'
    because: Each C=O carbon was one end of the double bond.
  - do: Name it. The longest chain with the C=C has 6 carbons, the C=C starts at carbon 3, and the methyl is on carbon 3 as well.
    because: From either end the C=C has number 3, and the methyl gets the lower number, 3 and not 4, from the end near it.
  a: "3-Methylhex-3-ene"
  check: The pieces have 3 and 4 carbons, and 3 + 4 = 7. The E and the Z form give the same two pieces, so ozone cannot tell them apart.
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/ladder/rung-4-meso-or-mirror-images
  title: 'Rung 4: meso, or a pair of mirror images'
  q: Br₂ adds to trans-hex-3-ene. Is the 3,4-dibromohexane a meso compound or a pair of mirror-image forms? And what comes from cis-hex-3-ene?
  steps:
  - do: Draw trans-hex-3-ene flat on a page, its C=C running up the page, with ethyl on the left of carbon 3 and on the right of carbon 4. Add one Br above the page and one below it.
    because: Bromine adds anti.
  - do: Turn carbon 4 half a turn about the new single bond. Both Br atoms are now above the page, both ethyl groups on the left and both H atoms on the right.
    because: A half turn takes a group from below to above and from right to left. The C−C bond is single now, so it can turn.
  - do: The two halves mirror each other, so the product is meso.
    because: A mirror plane runs across the middle of the bond between carbons 3 and 4.
  - do: Start from the cis alkene and the ethyl groups end on opposite sides when both Br atoms are above. No plane is left.
    because: Only one thing was changed, the side of one ethyl group, and that breaks the match.
  a: The trans alkene gives the meso compound. The cis alkene gives a pair of mirror-image forms in equal amounts.
  check: In letters, the first is (3R,4S). The second is (3R,4R) with (3S,4S). A meso compound with two like centers always carries one R and one S.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/flash/why-does-bromine-add-anti
  q: Why does bromine add anti?
  a: The bromonium ion covers one face, so bromide has to come in from the other.
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/flash/which-reagents-give-a-cis-diol
  q: Which reagents give a cis diol on a ring, and which a trans diol?
  a: 'Cis: OsO₄ and the step that frees the diol. Trans: a peroxy acid, then water with acid.'
- id: organic-chemistry/substitution-elimination-and-additions/syn-and-anti-additions-and-ozonolysis/flash/what-does-ozone-followed-by-dimethyl
  q: What does ozone, followed by dimethyl sulfide, make of a C=C carbon with two carbon groups?
  a: A ketone. With one carbon group and an H, it makes an aldehyde.
```
