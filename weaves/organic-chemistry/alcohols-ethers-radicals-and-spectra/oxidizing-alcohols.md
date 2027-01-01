---
id: "4b230a21-5669-5bbf-bb4f-c9443d74647a"
slug: oxidizing-alcohols
title: Oxidize an alcohol to an aldehyde, a ketone or an acid
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Oxidize an alcohol to an aldehyde, a ketone or an acid

## In plain words

To oxidize an alcohol is to take two hydrogens away from it: the one on the oxygen and one on the carbon that holds the oxygen. The C−O bond then becomes a C=O. So the first question is how many hydrogens that carbon has. Think of them as coins it can pay with. A secondary alcohol has one coin. It pays, becomes a ketone, and is done. A tertiary alcohol has none, so nothing happens. A primary alcohol has two. It pays one and becomes an aldehyde, which has one coin left. Whether it pays that one too depends on water. With a dry reagent such as PCC it stops at the aldehyde. With chromic acid in water it goes on to the carboxylic acid.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - H on C−O
  - PCC
  - H₂CrO₄
  rows:
  - - two
    - aldehyde
    - acid
  - - one
    - ketone
    - ketone
  - - none
    - nothing
    - nothing
  focus:
  - 1
caption: 'Count the hydrogens on the carbon that holds the OH. Only the first row, the primary alcohol, depends on the reagent: PCC is used dry, and chromic acid, H₂CrO₄, in water.'
```

![Values compared in marked rows](./assets/diagrams/oxidizing-alcohols-picture-1.svg)

## Why it works

The oxidant first bonds to the oxygen of the OH and pushes its H off. Then a base takes an H from the carbon, the electrons of that C−H bond swing in to make the C=O, and the oxidant leaves with a pair of electrons. Without an H on the carbon, that last move has nothing to start from. An aldehyde has an H on its carbon but no OH for the oxidant to hold. Water supplies one: it adds to the C=O and gives RCH(OH)₂, called a **hydrate**. The hydrate has an OH and an H on one carbon, so it is oxidized in turn, to RCO₂H.

## The rule

Primary, RCH₂OH: PCC (pyridinium chlorochromate) or the Swern method gives the aldehyde, RCHO. Chromic acid, H₂CrO₄, in water gives the carboxylic acid, RCO₂H. So does permanganate, KMnO₄, once acid is added at the end. Secondary, R₂CHOH: each of these gives the ketone, R₂C=O. Tertiary, R₃COH: no reaction. No C−C bond is made or broken.

## How to do it

1. Mark the carbon that holds the OH, and count its hydrogens.
2. None: stop. One: write the ketone.
3. Two: ask whether water is present. A dry reagent gives the aldehyde. Chromic acid or permanganate in water gives the acid.
4. Treat each OH of a larger molecule on its own. That holds when the OH groups are too far apart to react with each other, and the problems of this lesson are worked that way.
5. Check that the number of carbons has not changed.

## Table

```quarry-table
head:
- Reagent
- Water present?
- RCH₂OH gives
- R₂CHOH gives
rows:
- - PCC in CH₂Cl₂
  - "no"
  - RCHO
  - R₂C=O
- - 'Swern: DMSO and (COCl)₂, then (CH₃CH₂)₃N'
  - "no"
  - RCHO
  - R₂C=O
- - H₂CrO₄, from Na₂Cr₂O₇ and H₂SO₄
  - "yes"
  - RCO₂H
  - R₂C=O
- - KMnO₄, then acid
  - "yes"
  - RCO₂H
  - R₂C=O
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/example
title: Two OH groups, two reagents
q: Hexane-1,5-diol is HO−CH₂CH₂CH₂CH₂−CH(OH)−CH₃. Take it that each OH reacts on its own. What forms (a) with enough PCC for both OH groups, and (b) with enough H₂CrO₄ in water?
steps:
- do: Carbon 1 holds an OH and two H atoms, so it is primary. Carbon 5 holds an OH and one H, so it is secondary.
  because: The hydrogens on the carbon with the OH decide what each end can do.
- do: '(a) PCC turns carbon 1 into CHO and carbon 5 into C=O: O=CH−CH₂CH₂CH₂−CO−CH₃.'
  because: PCC is used without water, so carbon 1 stops at the aldehyde.
- do: '(b) Chromic acid turns carbon 1 into CO₂H and carbon 5 into C=O: HO₂C−CH₂CH₂CH₂−CO−CH₃.'
  because: In water the aldehyde becomes a hydrate and is oxidized once more. The ketone has no H on its C=O carbon.
a: |-
  (a) 5-Oxohexanal
  (b) 5-Oxohexanoic acid
check: 'The diol is C₆H₁₄O₂. Each C=O costs two hydrogens, so (a) should be C₆H₁₀O₂, and it is. The acid has one more oxygen: C₆H₁₀O₃.'
```

## The trap

Stopping at the aldehyde with chromic acid in water, or going on to the acid with PCC. For a primary alcohol the reagent decides, so read it before you draw the product.

## Other ways to see it

```quarry-ways
- label: As bonds to oxygen
  text: Count the bonds from the carbon to oxygen. An alcohol has one, an aldehyde or a ketone two, a carboxylic acid three. Each oxidation adds one and removes a C−H bond, so a carbon without a C−H bond is at the end of its road.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "1 bond to O"
        - R−CH₂−OH
      - - "2 bonds to O"
        - R−CH=O
      - - "3 bonds to O"
        - R−CO₂H
    caption: A primary alcohol, its aldehyde and its acid. Each step up adds one bond to oxygen and takes one hydrogen from the carbon.
- label: By color
  text: Chromium in dichromate is orange, and after it has taken electrons it is green. A primary or secondary alcohol turns the orange solution green. A tertiary alcohol leaves it orange.
```

## Going further

```quarry-parts
- title: Thiols join in pairs
  plain: A thiol is oxidized at sulfur, not at carbon. A mild oxidant such as iodine takes the H from two S−H groups, and the two sulfur atoms bond to each other. The product is a **disulfide**, R−S−S−R. A reducing agent puts the hydrogens back and frees the two thiols. Your body uses this switch. The amino acid cysteine ends in CH₂−SH, and pairs of cysteines joined by S−S bonds help to hold many proteins, such as the keratin of hair, in shape.
  facts:
  - "2 R−SH + I₂ → R−S−S−R + 2 HI"
  - The carbons are not touched. The S−S bond is the only new bond in the disulfide.
  - An alcohol does not do this. Its O−H bond is much stronger, and an O−O bond is weak.
  visual:
    kind: smiles
    params:
      smiles: CCSSCC
      formula: C4H10S2
      name: Diethyl disulfide
    caption: Two molecules of ethanethiol, joined through their sulfur atoms after each has lost the H on S.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/thiols-join-in-pairs/example
    title: A mixture of two thiols
    q: Iodine is added to a mixture of methanethiol, CH₃SH, and ethanethiol, CH₃CH₂SH. Which disulfides can form?
    steps:
    - do: 'Each thiol can pair with one of its own kind: CH₃−S−S−CH₃ and CH₃CH₂−S−S−CH₂CH₃.'
      because: Any two S−H groups can join.
    - do: 'The two kinds can also pair with each other: CH₃−S−S−CH₂CH₃.'
      because: Nothing in the step tells the two thiols apart.
    a: 'Three: dimethyl disulfide, diethyl disulfide and ethyl methyl disulfide'
    check: 'Choose two partners from two kinds, with repeats allowed: M with M, E with E, M with E. That is 3.'
```

## Common mistakes

```quarry-counter
- wrong: Oxidation always adds an oxygen atom.
  why: RCH₂OH and RCHO each have one oxygen. What changed is that two hydrogens are gone and a C−O bond became a C=O.
  right: Follow the oxidation number of the carbon. In an alcohol it rises because a bond to H gives way to a bond to O. No oxygen atom has to come in for that.
- wrong: A stronger oxidant such as H₂CrO₄ turns a tertiary alcohol into a ketone.
  why: To make the C=O, the carbon would have to give up a bond to carbon, because it has no H.
  right: Under these conditions a tertiary alcohol does not react.
```

## Tips

- Count the hydrogens on the C−OH carbon: two, one, none. That gives you aldehyde or acid, ketone, nothing.
- Many of the substances in this lesson are hazardous, and not all of them are named here. Chromium(VI) compounds are poisonous and can cause cancer, which is one reason why chemists often choose the Swern method, which has no chromium. Permanganate burns skin and eyes and feeds a fire. Dichloromethane, CH₂Cl₂, gives off a poisonous vapor and may cause cancer. Here you use all of them on paper.
- The Swern reagents react violently if they are not kept cold, and they give off carbon monoxide, a poison without smell. Iodine burns skin and eyes, and small thiols are poisons that evaporate and burn readily. All of this stays on paper.

## Reminders

```quarry-remind
- skill: Tell the carbonyl groups apart by their neighbors
  text: An H beside the C=O carbon makes an aldehyde, two carbons a ketone, and an OH a carboxylic acid.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/ladder/rung-1-an-alcohol-on-a-ring
  title: 'Rung 1: an alcohol on a ring'
  q: Cyclopentanol is treated with PCC. What is the product, and would H₂CrO₄ give a different one?
  steps:
  - do: The carbon with the OH is joined to two ring carbons, so it holds one H.
    because: 'Four bonds: OH, two C, one H.'
  - do: It loses that H and the H of the OH and becomes C=O.
    because: A secondary alcohol gives a ketone.
  a: Cyclopentanone, with either reagent
  check: C₅H₁₀O less two H is C₅H₈O, which is cyclopentanone. Its C=O carbon has no H left, so water makes no difference.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/ladder/rung-2-work-backward
  title: 'Rung 2: work backward'
  q: You want 3-methylbutanal, (CH₃)₂CH−CH₂−CHO. Which alcohol and which reagent do you choose?
  steps:
  - do: 'Turn the CHO back into CH₂OH: (CH₃)₂CH−CH₂−CH₂OH.'
    because: An aldehyde comes from the primary alcohol with the same carbons.
  - do: Choose PCC or the Swern method.
    because: Both are dry, so the oxidation stops at the aldehyde.
  a: "3-Methylbutan-1-ol with PCC, or by the Swern method"
  check: 'Run it forward: the CH₂OH loses two hydrogens and becomes CHO. The carbon count is 5 on both sides.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/ladder/rung-3-three-unlabeled-bottles
  title: 'Rung 3: three unlabeled bottles'
  q: Three bottles hold pentan-1-ol, pentan-3-ol and 2-methylbutan-2-ol, all C₅H₁₂O. A drop from each goes into orange dichromate with acid. Bottle A turns it green, and the product is an acid. Bottle B turns it green, and the product is not an acid. Bottle C leaves it orange. Which is which?
  steps:
  - do: C is 2-methylbutan-2-ol.
    because: It is tertiary, with no H on the carbon that holds the OH.
  - do: A is pentan-1-ol.
    because: It is primary, and in water it goes on to pentanoic acid.
  - do: B is pentan-3-ol.
    because: It is secondary and stops at pentan-3-one.
  a: |-
    A: pentan-1-ol
    B: pentan-3-ol
    C: 2-methylbutan-2-ol
  check: 'Count the hydrogens on each carbon with OH: 2, 1 and 0. They match acid, ketone and no reaction.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/ladder/rung-4-count-the-electrons
  title: 'Rung 4: count the electrons'
  q: "0.30 mol of butan-1-ol is oxidized to butanoic acid. Each chromium starts as Cr(VI) and ends as Cr(III). How many moles of Cr(VI) are used up?"
  steps:
  - do: The carbon goes from one bond to oxygen to three.
    because: Each bond to oxygen gained in place of a C−H bond costs the carbon two electrons.
  - do: So each alcohol molecule gives up 4 electrons, and 0.30 mol gives up 1.2 mol of electrons.
    because: Two bonds times two electrons is 4, and 0.30 · 4 = 1.2.
  - do: Each Cr takes 3 electrons, so 1.2 ÷ 3 = 0.40 mol of Cr(VI).
    because: From +6 to +3 is a gain of three electrons.
  a: "0.40 mol of Cr(VI)"
  check: The balanced equation has 3 alcohols to 4 chromiums, and 0.30 · [[4|3]] = 0.40.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/flash/which-two-hydrogens-leave-when-an
  q: Which two hydrogens leave when an alcohol is oxidized?
  a: The one on the oxygen and one on the carbon that holds the oxygen.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/flash/a-primary-alcohol-with-pcc-and
  q: 'A primary alcohol with PCC, and with chromic acid in water: what forms?'
  a: The aldehyde with PCC. The carboxylic acid with chromic acid in water.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/oxidizing-alcohols/flash/two-thiols-meet-a-mild-oxidant
  q: Two thiols meet a mild oxidant such as iodine. What forms?
  a: A disulfide, R−S−S−R.
```
