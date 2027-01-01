---
id: c46da9e1-de43-5bad-8cfa-a997afba2b86
slug: electrophilic-aromatic-substitution
title: Electrophilic aromatic substitution
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Electrophilic aromatic substitution

## In plain words

Six friends sit at a round table. When a seventh squeezes in, nobody takes the table apart. One of the others gets up and leaves the seat to the newcomer. Benzene treats a newcomer in the same way. An alkene would open its double bond and keep both halves of Br₂. Benzene would lose its closed loop, worth about 150 kJ/mol, so it trades instead. The newcomer bonds to a ring carbon first, and then the hydrogen on that carbon leaves as H⁺. The newcomer has to be a strong electrophile, written E⁺, because the electrons of the ring are held well. The trade is called **electrophilic aromatic substitution**, or EAS.

## Picture

```quarry-visual
kind: smiles
params:
  smiles: BrC1[CH+]C=CC=C1.BrC1C=C[CH+]C=C1.BrC1C=CC=C[CH+]1
  name: One ion, drawn three times
caption: After Br has joined, one ring carbon holds both Br and a hidden H. The + charge is shared by the three carbons that are next to it or straight across.
```

![One ion, drawn three times](./assets/diagrams/electrophilic-aromatic-substitution-picture-1.svg)

## Why it works

How do we know that the hydrogen leaves after the slow step? Deuterium, written D, is hydrogen with twice the mass, and a C−D bond is harder to break than a C−H bond. If that bond broke in the slow step, C₆D₆ would react more slowly than C₆H₆. For nitration the two rates are nearly the same. So that bond does not break in the slow step. Put this together with the ion between, and the picture is: E⁺ arrives first, which costs the ring its loop and is slow as a rule. Losing the hydrogen comes afterward and is fast, because it gives the loop back.

## The rule

Step 1, slow: a π pair of the ring bonds to E⁺. The carbon that took E keeps its H and becomes sp³. The + charge is shared by three carbons, the two next to it and the one straight across. This cation is the **arenium ion**.
Step 2, fast: a base takes the H⁺ from that same carbon, and the electrons of the C−H bond go back into the loop.
Sum: C₆H₆ + E⁺ → C₆H₅−E + H⁺.

## How to do it

1. Find E⁺. Ask what the acid or the metal halide does to the other reagent: it pulls something off and leaves a strong electrophile.
2. Draw an arrow from a π bond of the ring to E⁺. Put E on one carbon, keep the H there, and put + on a carbon next to it.
3. Move the + with one arrow at a time to draw the other two structures.
4. Take H⁺ off the carbon that holds E, and draw the C−H pair going back into the ring.
5. Check that the product has one H fewer and one E more than the ring you began with.

## Table

```quarry-table
head:
- Reaction
- Reagents
- What acts as E⁺
- New group
rows:
- - Halogenation
  - Br₂ with FeBr₃, or Cl₂ with FeCl₃
  - Br₂ or Cl₂, stretched by the iron halide until one end is positive
  - Br or Cl
- - Nitration
  - HNO₃ with H₂SO₄
  - NO₂⁺, left when HNO₃ takes H⁺ and loses water
  - NO₂
- - Sulfonation
  - SO₃ with H₂SO₄
  - SO₃, or SO₃ with an H⁺ on it
  - SO₃H
- - Friedel-Crafts alkylation
  - R−Cl with AlCl₃
  - R⁺, or R−Cl held by AlCl₃
  - R (alkyl)
- - Friedel-Crafts acylation
  - R−CO−Cl with AlCl₃, then water
  - R−C≡O⁺
  - CO−R
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/example
title: One nitro group on a ring with two CH₃ groups
q: "1,4-Dimethylbenzene is treated with HNO₃ and H₂SO₄, and one NO₂ goes on. Find E⁺, show the two steps, and say how many different products can form."
steps:
- do: H₂SO₄ gives H⁺ to the OH of HNO₃. Water leaves, and NO₂⁺ is left.
  because: OH leaves only as water, as in the reactions of alcohols.
- do: A π pair of the ring bonds to the N of NO₂⁺, and one N=O pair moves onto its O. That ring carbon holds H and NO₂, and the ring has a + charge.
  because: This is step 1. It is the slow one, because the ring gives up its closed loop.
- do: A base, water or HSO₄⁻, takes the H⁺ from that carbon.
  because: This is step 2. The pair goes back into the ring, and the loop is whole again.
- do: The ring has four free places, carbons 2, 3, 5 and 6. Each stands next to one carbon with a CH₃, and two steps from the other one.
  because: Flip or turn the ring, and any one of them falls on any other.
a: |-
  E⁺ is NO₂⁺. It joins a ring carbon, and then that carbon loses its H⁺.
  One product: 1,4-dimethyl-2-nitrobenzene
check: C₈H₁₀ + HNO₃ = C₈H₉NO₂ + H₂O. One H is gone from the ring and one NO₂ has come.
visual:
  kind: smiles
  params:
    smiles: Cc1ccc(C)c([N+](=O)[O-])c1
    formula: C8H9NO2
    name: "1,4-Dimethyl-2-nitrobenzene"
  caption: NO₂ has taken the place of one of four equal hydrogens.
```

## The trap

Leaving the H off the carbon that took E. In the arenium ion that carbon holds both, and it has no share of the charge, because it is sp³. The + sits on the carbons next to it and straight across.

## Other ways to see it

```quarry-ways
- label: As two hills
  text: 'The first hill is high: the ring gives up its loop to bond with E⁺. The second is low: H⁺ falls off and the loop comes back. As a rule the high hill sets the rate. That is why a stronger electrophile speeds EAS up and a better base hardly matters.'
- label: Next to an alkene
  text: Both an alkene and benzene give a π pair to E⁺, and both are left with a + charge. Then their paths part. In the alkene's cation a nucleophile joins the charge, and that is an addition. In benzene's cation an H⁺ leaves, because that brings the loop back.
```

## Going further

```quarry-parts
- title: 'Friedel-Crafts: joining carbon to a ring'
  plain: The last two rows of the table make C−C bonds, so they are the ones that build skeletons. Alkylation puts on an alkyl group in one operation, and it has two faults. The cation can shift before the ring meets it. And the product reacts faster than benzene, because an alkyl group feeds electrons to the ring, so a second and a third group may follow. Acylation puts on a C=O with a chain behind it, and it has neither fault. The ion R−C≡O⁺ is steadied by its oxygen and does not shift. The C=O of the product pulls electrons from the ring, so the reaction stops after one group.
  facts:
  - A C=O next to a benzene ring can be turned into CH₂ afterward, with zinc amalgam and HCl (the Clemmensen reduction) or with hydrazine, H₂N−NH₂, a strong base and heat (the Wolff-Kishner reduction). Amalgam holds mercury, and hydrazine is a poison that can explode, so both stay on paper.
  - Acylation followed by that reduction puts on an alkyl chain that has not shifted.
  - Both Friedel-Crafts reactions fail on a ring with a strong puller such as NO₂, and on a ring with NH₂, which binds the AlCl₃.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - R−CO−Cl
        - with AlCl₃
      - - R−CO on ring
        - one, unshifted
      - - Reduce C=O
        - R−CH₂ on ring
    caption: The detour by way of a ketone puts a chain on the ring in the shape you chose.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/friedel-crafts-joining-carbon-to-a-ring/example
    title: Keep the branch where you want it
    q: You want 2-methylpropylbenzene, C₆H₅−CH₂−CH(CH₃)₂. What does benzene give with 1-chloro-2-methylpropane and AlCl₃, and which route gives the target?
    steps:
    - do: 'The direct way: as Cl leaves, the H of the CH carbon moves over with its pair, and the charge lands on a tertiary carbon, (CH₃)₃C⁺.'
      because: A primary cation is so poor that the shift happens as the chloride goes.
    - do: 'The ring bonds to that carbon: C₆H₅−C(CH₃)₃, tert-butylbenzene. That is not the target.'
      because: The ring joins the carbon that has the charge.
    - do: 'The detour: 2-methylpropanoyl chloride, (CH₃)₂CH−CO−Cl, and AlCl₃ give C₆H₅−CO−CH(CH₃)₂.'
      because: The ion (CH₃)₂CH−C≡O⁺ has its charge steadied by oxygen and does not shift.
    - do: Reduce the C=O to CH₂.
      because: C₆H₅−CO−CH(CH₃)₂ becomes C₆H₅−CH₂−CH(CH₃)₂.
    a: The direct way gives mostly tert-butylbenzene, and some rings take a second group. The target needs acylation with 2-methylpropanoyl chloride, then reduction of the C=O.
    check: 'Both hydrocarbons are C₁₀H₁₄, so the formula cannot tell them apart. The place of the ring can: on a carbon with no H in one, on a CH₂ in the other.'
```

## Common mistakes

```quarry-counter
- wrong: Br₂ alone turns benzene into bromobenzene.
  why: Br₂ is too weak an electrophile for a ring that gives up its loop in the first step.
  right: FeBr₃ holds one end of Br₂ and makes the other end positive. With that help the reaction runs.
- wrong: Chlorobenzene and AlCl₃ can put a second benzene ring on benzene, as chloroethane puts on an ethyl group.
  why: A cation on a ring carbon of its own, C₆H₅⁺, is far too unstable to form this way.
  right: The carbon with the halogen has to be an sp³ carbon, or the C=O carbon of an acyl chloride.
```

## Tips

- Count hydrogens. EAS removes one H for every group it puts on.
- Sulfonation runs backward in hot dilute acid. So SO₃H can hold a place on the ring for a while and be taken off later.
- Benzene can cause cancer. Br₂, Cl₂, HNO₃, H₂SO₄, SO₃ and AlCl₃ burn skin and lungs, and a nitration can run away with heat. In this course all of them stay on paper.

## Reminders

```quarry-remind
- skill: Carbocation shifts
  text: An H or a CH₃ next to a cation moves over, with its pair of electrons, when that leaves a steadier cation.
- skill: Aromaticity
  text: A flat ring with a p orbital on every atom and 4n + 2 electrons in them is aromatic. An sp³ atom in the ring breaks the loop.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/ladder/rung-1-addition-or-trade
  title: 'Rung 1: addition or trade?'
  q: Cyclohexene and benzene each meet Cl₂, the benzene with FeCl₃ added. What does each give?
  steps:
  - do: 'Cyclohexene adds both Cl atoms, on opposite faces: trans-1,2-dichlorocyclohexane.'
    because: It gives up one π bond and gets two σ bonds, and it has no loop to lose.
  - do: 'Benzene trades one H for Cl: chlorobenzene and HCl.'
    because: The trade keeps the loop.
  a: |-
    Cyclohexene: trans-1,2-dichlorocyclohexane
    Benzene: chlorobenzene, with HCl beside it
  check: 'The addition uses up both Cl atoms, C₆H₁₀Cl₂. In the trade one Cl goes on the ring and the other leaves with the H: C₆H₅Cl + HCl.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/ladder/rung-2-an-electrophile-from-an-alkene
  title: 'Rung 2: an electrophile from an alkene'
  q: Benzene, cyclohexene and a strong acid give one product with the formula C₁₂H₁₆. What is it?
  steps:
  - do: The acid's H⁺ joins cyclohexene and leaves a secondary cation, C₆H₁₁⁺.
    because: It is the first step of an alkene addition.
  - do: A π pair of benzene bonds to that cation, and then the ring loses H⁺.
    because: A carbocation is an electrophile, so it can serve as E⁺.
  a: Cyclohexylbenzene
  check: C₆H₆ + C₆H₁₀ = C₁₂H₁₆. The H⁺ used at the start comes back at the end, so the acid is a catalyst.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/ladder/rung-3-heavy-hydrogen
  title: 'Rung 3: heavy hydrogen'
  q: Benzene is left for a long time with a very large excess of D₂SO₄, sulfuric acid whose hydrogens are deuterium. What becomes of it, and why?
  steps:
  - do: D⁺ is the electrophile. It joins a carbon of the ring, which now holds H and D.
    because: D⁺ behaves as H⁺ does.
  - do: A base takes either H⁺ or D⁺ from that carbon. When H⁺ goes, one D has come in.
    because: Either loss gives the loop back.
  - do: This repeats at all six carbons.
    because: There is far more D⁺ than H⁺ in the mixture, so in the end nearly every place holds D.
  a: Nearly all of it becomes C₆D₆, benzene with deuterium in all six places. Each place trades its H for D again and again, and D is in large excess.
  check: Suppose the mixture holds 999 D for each H, and the ring takes either one alike. Then in the end each place holds D about 999 times in 1,000, and all six hold D in about 99.4 of 100 molecules, because 0.999 multiplied by itself six times is 0.994.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/ladder/rung-4-a-chain-that-reaches-back
  title: 'Rung 4: a chain that reaches back'
  q: "4-Phenylbutanoyl chloride, C₆H₅−CH₂CH₂CH₂−CO−Cl, is treated with AlCl₃. The product is C₁₀H₁₀O. What is it?"
  steps:
  - do: AlCl₃ takes Cl⁻ and leaves C₆H₅−CH₂CH₂CH₂−C≡O⁺.
    because: This is E⁺ for an acylation.
  - do: The chain bends around. A π pair of the benzene ring, at the place beside the chain, bonds to the carbon of C≡O⁺, and one C≡O pair moves onto O.
    because: Drawn as R−C⁺=O, the ion shows that this carbon is the poor one. Two ring carbons, three CH₂ carbons and the C=O carbon close to a ring of six, which has little strain.
  - do: H⁺ leaves, and the benzene ring has its loop back.
    because: This is step 2.
  a: 'A ketone with two rings that share a side: the benzene ring and a ring of six with the C=O next to it'
  check: C₁₀H₁₁ClO − HCl = C₁₀H₁₀O. The new ring holds 2 + 3 + 1 = 6 carbons.
  visual:
    kind: smiles
    params:
      smiles: O=C1CCCc2ccccc12
      formula: C10H10O
      name: The product
    caption: The C=O and the chain hold on to two neighboring carbons of the benzene ring.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/flash/why-does-benzene-trade-an-h
  q: Why does benzene trade an H for E⁺ and not add to it as an alkene does?
  a: A trade gives the closed loop back. An addition would lose it, at a cost of about 150 kJ/mol.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/flash/what-is-the-electrophile-in-the
  q: What is the electrophile in the nitration of benzene?
  a: NO₂⁺, made from HNO₃ and H₂SO₄.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/electrophilic-aromatic-substitution/flash/which-friedel-crafts-reaction-does-not
  q: Which Friedel-Crafts reaction does not shift and stops after one group?
  a: Acylation, R−CO−Cl with AlCl₃.
```
