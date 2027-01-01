---
id: e4829fc4-6e42-5bbf-ae7d-8ce78479a0af
slug: building-and-breaking-ethers
title: Build ethers with an alkoxide, break them with acid
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Build ethers with an alkoxide, break them with acid

## In plain words

An ether is two carbon groups with an oxygen between them. To build one, let an alkoxide ion, RO⁻, attack a carbon that holds a leaving group. The oxygen takes the place of the halide by SN2. This is the **Williamson ether synthesis**. An ether with two different groups can be planned in two ways, because either half could bring the oxygen. It is like joining two train cars when only one of them has a hook that fits. An alkoxide is a strong base as well as a nucleophile, and at a crowded carbon it pulls off a hydrogen and makes an alkene. So let the crowded half bring the oxygen, and let the open half, methyl or primary, bring the halide.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A[R₃CO⁻ + CH₃I] -->|SN2| B[Ether]
      C[CH₃O⁻ + R₃CI] -->|E2| D[Alkene]
  title: One ether, two plans
caption: Both plans aim at R₃C−O−CH₃. In the upper one the crowded half brings the oxygen, and the ether forms. In the lower one the crowded half brings the iodide, and an alkene forms, since its neighboring carbons hold H.
```

![One ether, two plans. R₃CO⁻ + CH₃I leads to Ether (SN2). CH₃O⁻ + R₃CI leads to Alkene (E2).](./assets/diagrams/building-and-breaking-ethers-picture-1.svg)

## Why it works

In SN2 the crowding that matters is at the carbon that is attacked. The nucleophile meets it with a lone pair on oxygen, which stands clear of its own carbon groups. So a tertiary alkoxide can attack a methyl carbon, while a methoxide ion cannot reach a tertiary one. The strength of the base settles the rest. RO⁻ is strong enough to take a hydrogen from the carbon next to a C−X bond, and where SN2 is slow and a neighboring carbon holds an H, E2 usually wins. An ion from a phenol is a weaker base, so with it even some secondary halides give a fair amount of ether.

## The rule

RO⁻ + R′−X → R−O−R′ + X⁻, by SN2. The best R′ is methyl or an uncrowded primary group, and it may be allylic or benzylic. With a secondary R′, E2 is usually the main path, and with a tertiary R′ no ether forms this way. With a bulky RO⁻, choose an R′ with no H on the neighboring carbon, such as methyl or benzyl. HBr or HI breaks an ether: H⁺ goes on the oxygen, then the halide attacks a methyl or primary carbon by SN2, or a tertiary group leaves by SN1. A carbon of a benzene ring reacts in neither way.

## How to do it

1. Mark the oxygen and the two carbons bonded to it. Give each carbon its class.
2. Let the more crowded side keep the oxygen. That half starts as an alcohol or a phenol.
3. Choose the base: NaOH for a phenol, NaH or sodium metal for an alcohol.
4. Give the other half a leaving group: Br, I or OTs.
5. If both sides are secondary or tertiary, this method does not fit. A secondary or tertiary group can come from its alkene instead, with acid.

## Table

```quarry-table
head:
- Carbon with the halide
- Main result with RO⁻
- Use it?
rows:
- - methyl, CH₃−X
  - ether
  - yes, the best choice
- - primary and uncrowded, RCH₂−X
  - ether
  - yes, with a base that is not bulky
- - primary, next to C=C or a benzene ring
  - ether, fast
  - "yes"
- - secondary, R₂CH−X
  - mostly alkene
  - no, if the other plan is open
- - tertiary, R₃C−X
  - alkene, if a neighboring carbon holds an H
  - "no"
- - on a benzene ring
  - no SN2 at all
  - "no"
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/example
title: An ether on a crowded ring carbon
q: Plan a Williamson synthesis of 1-methoxy-1-methylcyclohexane, in which one ring carbon holds both a methyl group and the O−CH₃. What would the other plan give?
visual:
  kind: smiles
  params:
    smiles: COC1(C)CCCCC1
    formula: C8H16O
    name: The target ether
  caption: The oxygen stands between a CH₃ and a ring carbon that also holds a methyl group.
  given: true
steps:
- do: On one side of the oxygen is a tertiary ring carbon, and on the other a methyl carbon.
  because: The ring carbon is joined to two ring carbons and a methyl group. The CH₃ of the O−CH₃ is joined to no carbon.
- do: 'Let the ring keep the oxygen: 1-methylcyclohexan-1-ol and NaH give the alkoxide.'
  because: The crowded half brings the oxygen, and an alcohol needs a base stronger than NaOH.
- do: Add iodomethane, CH₃−I. The oxygen replaces the iodide.
  because: A methyl carbon is open to SN2, and it has no neighbor that could lose a hydrogen by E2.
- do: The other plan is sodium methoxide with 1-bromo-1-methylcyclohexane. It gives an alkene, mostly 1-methylcyclohexene, and no ether.
  because: The carbon with Br is tertiary. SN2 is closed, and methoxide is a strong base, so E2 takes over.
a: "1-Methylcyclohexan-1-ol with NaH, then iodomethane. The other plan gives 1-methylcyclohexene."
check: 'The pieces add up: C₇H₁₃O from the alcohol and CH₃ from iodomethane make C₈H₁₆O, the formula of the target. In the other plan C₇H₁₃Br less HBr is C₇H₁₂, and 1-methylcyclohexene has that formula.'
```

## The trap

Rubbing out the wrong C−O bond. A plan with methoxide and a tertiary halide looks right on paper, and it gives an alkene. Look at the carbon that holds the halide before anything else.

## Other ways to see it

```quarry-ways
- label: As a question of reach
  text: The attacking oxygen has to touch the back of the carbon. At CH₃−I there is only hydrogen in the way. At (CH₃)₃C−I three methyl groups stand there, and the hydrogens on those methyl groups are the first thing the oxygen meets. So it takes one of them.
- label: By erasing a bond
  text: Draw the ether and rub out one of its two C−O bonds. Write O⁻ on the half that keeps the oxygen, and a halogen on the other half. Do the same with the other bond. Then compare the two carbons that got the halogen and keep the plan with the less crowded one, if SN2 is open at that carbon. If it is open at neither, this method does not make the ether.
```

## Going further

```quarry-parts
- title: Break an ether with HBr or HI
  plain: Ethers resist bases, but hot concentrated HBr or HI breaks them. The acid puts an H⁺ on the oxygen. Now an alcohol can leave in place of an alkoxide, and an alcohol is a weak base. The rest is familiar. At a methyl or primary carbon the halide ion attacks from behind, by SN2. A tertiary group leaves first as a cation, by SN1, and picks up the halide afterward. With an excess of acid, an ordinary alcohol that is set free becomes a halide too.
  facts:
  - R−O−R′ + HX → R−X + R′−OH. With more HX an ordinary alcohol becomes R′−X too. A phenol does not.
  - 'One side methyl or primary and the other an ordinary secondary group: the halide ends on the less crowded side.'
  - 'One side tertiary: the C−O bond on that side breaks, and its group ends as the halide, or loses an H⁺ and ends as an alkene.'
  - 'One side a benzene ring and the other an alkyl group: the ring side ends as a phenol and goes no further.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Add H⁺
        - R−OH⁺−R′
      - - X⁻ attacks
        - R−X + R′−OH
    caption: 'Breaking an ether by SN2: the oxygen takes an H⁺, and then the halide ion pushes an alcohol out.'
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/break-an-ether-with-hbr-or/example
    title: An ether with a ring on one side
    q: Ethoxybenzene, C₆H₅−O−CH₂CH₃, is heated with an excess of HBr. What are the products?
    steps:
    - do: The oxygen takes an H⁺.
      because: That turns the leaving group into a neutral molecule.
    - do: Bromide attacks the CH₂ of the ethyl group and pushes out phenol.
      because: The CH₂ is primary and open. The ring carbon can be attacked neither from behind nor through a cation.
    - do: The phenol stays as it is, even with HBr left over.
      because: Its C−O bond is again a bond to a ring carbon.
    a: Bromoethane, CH₃CH₂Br, and phenol, C₆H₅OH
    check: 'C₈H₁₀O + HBr = C₂H₅Br + C₆H₆O: 8 carbons, 11 hydrogens, 1 bromine and 1 oxygen on each side.'
```

## Common mistakes

```quarry-counter
- wrong: To make a tert-butyl ether, use tert-butyl bromide, because SN1 works at tertiary carbons.
  why: An alkoxide is a strong base. At a tertiary carbon it takes a neighboring hydrogen by E2 long before a cation could form.
  right: Use tert-butoxide, (CH₃)₃C−O⁻, with iodomethane or another halide that has no hydrogen to lose by E2.
```

## Tips

- Crowded side: oxygen. Open side: halogen.
- Heating a primary alcohol with a little H₂SO₄ also joins two molecules through an oxygen, but it is a clean route only when both halves are the same, as in diethyl ether.
- Many of the substances in this lesson are hazardous, and not all of them are named here. 1-Bromobutane and 1-iodopropane catch fire, and their vapors irritate the lungs. Diethyl ether catches fire very readily, and many ethers left in contact with air slowly form peroxides that can explode. The methyl halides used here are poisons that evaporate easily, and (bromomethyl)benzene is a tear gas that injures eyes and lungs. Sodium hydroxide, sodium alkoxides, HBr and HI burn skin and eyes. Phenol burns too, and it poisons through the skin. NaH and sodium react violently with water and alcohols and set hydrogen free. That is why this course keeps all of them on paper.

## Reminders

```quarry-remind
- skill: E2, E1, and mechanism choice
  text: A small strong base mostly swaps at a primary carbon and mostly eliminates at a secondary one. At a tertiary carbon it only eliminates.
- skill: Alcohols, ethers, and epoxides
  text: A phenol loses its H⁺ to NaOH. An alcohol needs a much stronger base, such as NaH or sodium metal.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/ladder/rung-1-write-the-product
  title: 'Rung 1: write the product'
  q: Sodium methoxide, CH₃O⁻ Na⁺, reacts with 1-bromobutane. What is the main product?
  steps:
  - do: The carbon with Br is primary.
    because: It is joined to one carbon.
  - do: 'The oxygen takes the place of Br: CH₃−O−CH₂CH₂CH₂CH₃.'
    because: A small strong base mostly swaps at a primary carbon.
  a: "1-Methoxybutane"
  check: 'Read the name back: methoxy is CH₃O−, and it sits on carbon 1 of a four-carbon chain, which is CH₃−O−CH₂CH₂CH₂CH₃. The by-product is NaBr.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/ladder/rung-2-start-from-a-phenol
  title: 'Rung 2: start from a phenol'
  q: Phenol and 1-iodopropane are at hand. Is NaOH strong enough for the first step, and what ether forms?
  steps:
  - do: K = 10^{14 − 10} = 10^{4}, so NaOH turns phenol almost fully into phenoxide.
    because: Water, the acid formed, has pKa 14, and phenol has pKa 10.
  - do: 'Phenoxide replaces the iodide: C₆H₅−O−CH₂CH₂CH₃.'
    because: The carbon with I is primary.
  a: Yes. The product is propoxybenzene, C₆H₅−O−CH₂CH₂CH₃.
  check: Try it the other way round, propoxide with iodobenzene. The I sits on a ring carbon, which SN2 cannot reach, so only the first plan works.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/ladder/rung-3-choose-the-cut
  title: 'Rung 3: choose the cut'
  q: The target is C₆H₅−CH₂−O−CH(CH₃)₂. Name the alcohol and the bromide of the better plan.
  steps:
  - do: On one side the oxygen is bonded to a CH₂ next to a benzene ring, a primary carbon. On the other side it is bonded to a CH with two methyl groups, a secondary one.
    because: Count the carbons joined to each.
  - do: 'Keep the oxygen on the secondary side: propan-2-ol and NaH.'
    because: The crowded half brings the oxygen.
  - do: 'Give the other side the bromide: C₆H₅−CH₂−Br.'
    because: A primary carbon next to a ring reacts fast by SN2, and it has no neighboring sp³ carbon with an H, so E2 is not possible.
  a: Propan-2-ol, with NaH, and then (bromomethyl)benzene, C₆H₅CH₂Br
  check: The other plan would put Br on the secondary carbon, and the strong base would turn much of it into propene.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/ladder/rung-4-a-chain-bites-its-tail
  title: 'Rung 4: a chain bites its tail'
  q: "5-Bromopentan-1-ol, HO−(CH₂)₅−Br, is treated with NaH in a dilute solution. The product has no Br and no OH. What is it?"
  steps:
  - do: NaH takes the H⁺ and leaves ⁻O−(CH₂)₅−Br.
    because: Hydride is strong enough for an alcohol.
  - do: The oxygen attacks the carbon with Br at the other end of the same molecule.
    because: In a dilute solution its own far end is closer than another molecule, and the carbon is primary.
  - do: A ring closes with five CH₂ groups and one O.
    because: 'Every atom of the chain is in the ring: 5 + 1 = 6.'
  a: A six-membered cyclic ether, C₅H₁₀O, called tetrahydropyran (oxane)
  check: C₅H₁₁BrO less HBr is C₅H₁₀O. A ring with no double bond and five carbons has 10 hydrogens, two on each carbon.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/flash/williamson-ether-synthesis
  q: Williamson ether synthesis
  a: Let an alkoxide ion, RO⁻, attack a carbon that holds a leaving group. The oxygen takes the place of the halide by SN2.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/flash/an-ether-has-a-tertiary-and
  q: An ether has a tertiary and a methyl side. Which half brings the oxygen?
  a: The tertiary one. The crowded half brings the oxygen, and the open half brings the halide.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/building-and-breaking-ethers/flash/hbr-breaks-a-methyl-ether-of
  q: HBr breaks a methyl ether of a phenol. What forms?
  a: CH₃Br and the phenol. A carbon of a benzene ring reacts neither by SN2 nor by SN1.
```
