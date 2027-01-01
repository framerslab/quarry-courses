---
id: dd3ca0e0-c50b-5d07-baec-1ceec0198840
slug: radical-selectivity-and-allylic-bromination
title: Which hydrogen does the radical take?
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Which hydrogen does the radical take?

## In plain words

Most alkanes have several kinds of hydrogen, and a halogen atom can take any of them. What you get is a mixture, and two things set the shares: how many hydrogens of a kind there are, and how readily one of them is taken. It is like a raffle. Some people hold more tickets, and some tickets count for more. A chlorine atom takes nearly any hydrogen it meets, so the numbers matter a good deal. A bromine atom is choosy. It prefers a tertiary hydrogen so strongly that one of them can outdo a dozen primary ones. This preference is called **selectivity**. A hydrogen next to a C=C or a benzene ring is taken more readily than any of these, and a reagent called NBS puts a bromine there.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Class of H
  - Cl•
  - Br•
  rows:
  - - primary
    - "1"
    - "1"
  - - secondary
    - "4"
    - "80"
  - - tertiary
    - "5"
    - "1,600"
  focus:
  - 3
caption: How fast one H of each class is taken, with a primary H counted as 1. The numbers are rounded, and they shift with temperature.
```

![Values compared in marked rows](./assets/diagrams/radical-selectivity-and-allylic-bromination-picture-1.svg)

## Why it works

Look at the step in which the H is taken. H−Cl is a strong bond, 431 kJ/mol, so for chlorine this step runs downhill in every class. The top of its climb comes early, when the C−H bond is hardly stretched and the new radical hardly there. H−Br is weaker, 366 kJ/mol, so for bromine the step runs uphill. The top comes late, when the radical has almost formed, and a steadier radical means a lower climb. The rule behind this is **Hammond's postulate**: the top of a climb resembles whichever end of the step is closer to it in energy.

## The rule

Take it that one halogen goes on. For each kind of H, weight = number of H × rate for one H. The share of the H taken at that place = its weight ÷ the sum of all the weights. In an alkane that is also the share of the product with the halogen there. Rates for primary, secondary and tertiary: about 1, 4 and 5 for Cl•, and about 1, 80 and 1,600 for Br•. NBS (N-bromosuccinimide) with light or a peroxide puts Br on an allylic or a benzylic carbon. An allylic radical has two ends, and Br can join at either one.

## How to do it

1. Sort the hydrogens into kinds. Hydrogens that change places when the molecule is turned over or mirrored are of one kind.
2. Count each kind and give it its class.
3. Multiply the count by the rate. Then divide each weight by the sum.
4. With Br₂ and light on an alkane, or with NBS on an alkene, look first for the hydrogen that wins: allylic or benzylic, and if there is none, tertiary.
5. If the radical is allylic, move its single electron to the other end of the row and write a second product.

## Table

```quarry-table
head:
- Class of H
- 'Cl• takes it: ΔH in kJ/mol'
- Rate with Cl•
- 'Br• takes it: ΔH in kJ/mol'
- Rate with Br•
rows:
- - primary, C−H 421
  - −10
  - "1"
  - "+55"
  - "1"
- - secondary, C−H 411
  - −20
  - "4"
  - "+45"
  - "80"
- - tertiary, C−H 400
  - −31
  - "5"
  - "+34"
  - "1,600"
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/example
title: One alkane, two halogens
q: "2,4-Dimethylpentane, (CH₃)₂CH−CH₂−CH(CH₃)₂, takes one halogen atom under light. Find the share of each product (a) with Cl₂ and (b) with Br₂."
visual:
  kind: smiles
  params:
    smiles: CC(C)CC(C)C
    formula: C7H16
    name: "2,4-Dimethylpentane"
  caption: The left half is the mirror image of the right half.
  given: true
steps:
- do: 'There are three kinds of hydrogen: 12 primary on the four CH₃ groups, 2 secondary on carbon 3, and 2 tertiary on carbons 2 and 4.'
  because: The two halves mirror each other, so carbons 2 and 4 are alike, and so are all four CH₃ groups.
- do: (a) The weights are 12 × 1 = 12, 2 × 4 = 8 and 2 × 5 = 10. The sum is 30.
  because: Chlorine's rates are 1, 4 and 5.
- do: The shares are 12 ÷ 30 = 40%, 8 ÷ 30 ≈ 27% and 10 ÷ 30 ≈ 33%.
  because: Each weight is divided by the sum.
- do: (b) The weights are 12, 2 × 80 = 160 and 2 × 1,600 = 3,200. The sum is 3,372, and the shares are about 0.4%, 5% and 95%.
  because: Bromine's rates are 1, 80 and 1,600.
a: |-
  (a) 1-Chloro-2,4-dimethylpentane 40%, 3-chloro-2,4-dimethylpentane 27%, 2-chloro-2,4-dimethylpentane 33%
  (b) 2-Bromo-2,4-dimethylpentane about 95%, 3-bromo-2,4-dimethylpentane about 5%, and very little 1-bromo-2,4-dimethylpentane
check: The three kinds add up to 12 + 2 + 2 = 16 hydrogens, as in C₇H₁₆. In (a), one tertiary hydrogen gets 33.3 ÷ 2 ≈ 16.7% and one primary hydrogen 40 ÷ 12 ≈ 3.3%, a ratio of 5, as it should be. In (b), 94.9 ÷ 2 ≈ 47.4% and 0.356 ÷ 12 ≈ 0.03%, a ratio of 1,600.
```

## The trap

Drawing an allylic radical once and putting Br on that carbon alone. Move the single electron to the other end of the row and ask for the second product. Only when the two ends are alike, as in cyclohexene, is there one.

## Other ways to see it

```quarry-ways
- label: As a raffle with numbers
  text: "2-Methylpropane has nine primary hydrogens and one tertiary one. With chlorine the weights are 9 × 1 and 1 × 5, so the single tertiary hydrogen wins 5 times out of 14, about 36%. With bromine the weights are 9 and 1,600, and it wins more than 99 times out of 100."
  visual:
    kind: vega_lite
    params:
      spec:
        title: Share of the product, in percent
        data:
          values:
          - h: primary H
            s: 64
            x: Cl₂
          - h: tertiary H
            s: 36
            x: Cl₂
          - h: primary H
            s: 0.6
            x: Br₂
          - h: tertiary H
            s: 99.4
            x: Br₂
        mark: bar
        encoding:
          x:
            field: h
            type: nominal
            title: The H that is replaced
          "y":
            field: s
            type: quantitative
            title: Percent
          color:
            field: x
            type: nominal
          xOffset:
            field: x
            type: nominal
    caption: "2-Methylpropane. Chlorine: 64% at the nine primary hydrogens and 36% at the tertiary one. Bromine: more than 99% at the tertiary one."
- label: As two mountain walks
  text: Each step is a walk over a pass into the next valley. For chlorine and the three classes of H in the table, the next valley lies lower, and the pass is close to the start, so the walker hardly feels which valley is ahead. For bromine the next valley lies higher, and the pass is close to it. A deeper valley then has a clearly lower pass.
```

## Going further

```quarry-parts
- title: NBS, bromine in small doses
  plain: Bromine can meet an alkene in two ways. It can add to the C=C, as you saw in the unit on additions. Or its atoms can take an allylic hydrogen and run a chain. Addition goes faster the more Br₂ there is, and the chain gets by on very little. NBS keeps the amount small. Each HBr that the chain makes reacts with one NBS and gives one Br₂ back. So the molecule keeps a C=C, and Br ends on an allylic carbon. The allylic radical shares its electron between two carbons, so the C=C can end one place over.
  facts:
  - NBS + HBr → succinimide + Br₂
  - The solvent is one with little polarity, so that ions do not form readily.
  - Next to a benzene ring it works in the same way. Br goes on the side chain, and the ring keeps its three double bonds.
  visual:
    kind: smiles
    params:
      smiles: O=C1CCC(=O)N1Br
      formula: C4H4BrNO2
      name: NBS
    caption: N-Bromosuccinimide holds one Br on nitrogen, and hands it out a little at a time.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/nbs-bromine-in-small-doses/example
    title: Which carbon of the side chain?
    q: Propylbenzene, C₆H₅−CH₂CH₂CH₃, is treated with NBS and light. Where does the bromine go?
    steps:
    - do: The hydrogens on the CH₂ next to the ring are benzylic, and Br• takes one of them.
      because: Their C−H bond costs less than any other in the molecule.
    - do: The radical C₆H₅−CH•−CH₂CH₃ takes Br from Br₂.
      because: Br at a ring carbon would break up the ring's own set of double bonds, so it stays on the side chain.
    a: 'On the carbon next to the ring: C₆H₅−CHBr−CH₂CH₃, (1-bromopropyl)benzene'
    check: C₉H₁₂ loses H and gains Br, which gives C₉H₁₁Br. The product drawn has 5 + 1 + 2 + 3 = 11 hydrogens.
```

## Common mistakes

```quarry-counter
- wrong: The steadiest radical always leads to the main product.
  why: With chlorine the rates are so close together that numbers can win. In 2-methylpropane the nine primary hydrogens take 64% of the chlorine.
  right: Expect it of bromine. For chlorine, work out number × rate for each kind.
- wrong: A secondary radical shifts to a tertiary one, as a cation does.
  why: A cation has an empty orbital that takes in the moving pair. The orbital of a radical already holds one electron, so there is no room for a pair.
  right: A hydrogen or a methyl group does not hop to the next carbon in a simple radical. Br ends on the carbon that lost the H, or at the other end of an allylic row.
```

## Tips

- To put one Br on an alkane, look for a single tertiary hydrogen. Chlorine is of use when all the hydrogens are alike, as in cyclohexane.
- A carbon radical is flat, or so nearly flat that it flips in no time. Br₂ can come from either side, so a new chiral center forms in both arrangements, in equal amounts when the molecule has no other chiral center.
- Many of the substances in this lesson are hazardous, and not all of them are named here. Chlorine and bromine are poisons, NBS burns skin and eyes and feeds a fire, and peroxides can catch fire or explode. The reactions of this lesson stay on paper.

## Reminders

```quarry-remind
- skill: Free-radical chain reactions
  text: The H is taken in the first propagation step, so that step decides which radical forms, and with it where the halogen can go. Its ΔH is the energy of the C−H bond minus that of the H−X bond.
- skill: Carbocation stability and shifts
  text: Carbon groups steady a carbon that is short of electrons. The order tertiary, secondary, primary, methyl holds for cations and for radicals.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/ladder/rung-1-count-the-kinds
  title: 'Rung 1: count the kinds'
  q: "3-Methylpentane, CH₃CH₂−CH(CH₃)−CH₂CH₃, takes one chlorine atom. How many products can form that differ in which carbon holds the Cl?"
  steps:
  - do: The two ends of the chain are alike, so carbons 1 and 5 are one kind, with 6 H. Carbons 2 and 4 are another, with 4 H.
    because: Read the chain from the right and it is the same chain.
  - do: The H on carbon 3 is a third kind, and the CH₃ on carbon 3 a fourth.
    because: Neither can change places with any other group.
  a: Four
  check: 'Name the four products: 1-chloro-3-methylpentane, 2-chloro-3-methylpentane, 3-chloro-3-methylpentane and 3-(chloromethyl)pentane. All four differ. The hydrogens are all counted: 6 + 4 + 1 + 3 = 14, as in C₆H₁₄.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/ladder/rung-2-from-shares-back-to-a
  title: 'Rung 2: from shares back to a rate'
  q: Suppose that 2,2-dimethylbutane, (CH₃)₃C−CH₂−CH₃, and chlorine give 40% of the secondary chloride and 60% of the two primary chlorides together. How much faster does Cl• take one secondary hydrogen than one primary hydrogen?
  steps:
  - do: There are 2 secondary hydrogens and 9 + 3 = 12 primary ones.
    because: The CH₂ is secondary. The four CH₃ groups are primary.
  - do: For one hydrogen the shares are 40 ÷ 2 = 20 and 60 ÷ 12 = 5.
    because: Dividing by the count takes the numbers out and leaves the rate.
  - do: "20 ÷ 5 = 4."
    because: The rate is stated with one primary hydrogen as 1.
  a: "4 times as fast"
  check: 'Go forward again: 12 × 1 = 12 and 2 × 4 = 8, a sum of 20. The shares are 60% and 40%.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/ladder/rung-3-a-radical-with-two-ends
  title: 'Rung 3: a radical with two ends'
  q: Hept-1-ene, CH₂=CH−CH₂−CH₂CH₂CH₂CH₃, is treated with NBS and light. Which bromides can form, told apart by the place of the Br and of the C=C?
  steps:
  - do: The allylic hydrogens are the two on carbon 3.
    because: Carbon 3 is the only sp³ carbon next to the C=C.
  - do: Without one of them, the radical is CH₂=CH−CH•−C₄H₉ ↔ •CH₂−CH=CH−C₄H₉.
    because: The π bond and the single electron share a row of three carbons.
  - do: Br joins carbon 3 or carbon 1.
    because: Each end carries part of the single electron.
  a: "3-Bromohept-1-ene and 1-bromohept-2-ene"
  check: Both are C₇H₁₃Br, one H less than hept-1-ene and one Br more. In both, the carbon with Br stands next to the C=C.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/ladder/rung-4-two-ends-on-a-ring
  title: 'Rung 4: two ends on a ring'
  q: "3,3-Dimethylcyclohexene has its C=C between carbons 1 and 2, and two CH₃ groups on carbon 3. Which bromides does it give with NBS and light?"
  visual:
    kind: smiles
    params:
      smiles: CC1(C)CCCC=C1
      formula: C8H14
      name: "3,3-Dimethylcyclohexene"
    caption: The carbon with the two CH₃ groups is carbon 3.
    given: true
  steps:
  - do: Carbons 3 and 6 stand next to the C=C. Carbon 3 has no hydrogen, so the radical forms on carbon 6.
    because: Carbon 3 already has four bonds to carbon.
  - do: 'Move the single electron: carbon 6 joins the C=C, now between carbons 6 and 1, and the dot is on carbon 2.'
    because: The row is carbon 6, carbon 1 and carbon 2.
  - do: Br on carbon 6 gives 6-bromo-3,3-dimethylcyclohex-1-ene. Br on carbon 2, next to the two CH₃ groups, gives 3-bromo-4,4-dimethylcyclohex-1-ene.
    because: For the second name the count starts at the new C=C, so old carbon 2 becomes carbon 3.
  a: "6-Bromo-3,3-dimethylcyclohex-1-ene and 3-bromo-4,4-dimethylcyclohex-1-ene"
  check: Both are C₈H₁₃Br. In the second one, Br and the two CH₃ groups are on neighboring carbons, as they must be if Br joined the old carbon 2.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/flash/how-do-you-find-the-share
  q: How do you find the share of each product in a radical halogenation?
  a: For each kind of H, weight = number of H × rate for one H. Share = its weight ÷ the sum of all the weights. That holds for an alkane that takes one halogen.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/flash/why-is-br-choosier-than-cl
  q: Why is Br• choosier than Cl•?
  a: For bromine the step runs uphill. The top comes late, when the radical has almost formed, and a steadier radical means a lower climb.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/radical-selectivity-and-allylic-bromination/flash/what-does-nbs-with-light-do
  q: What does NBS with light do to an alkene?
  a: It puts Br on an allylic carbon and keeps a C=C in the molecule, sometimes one place over.
```
