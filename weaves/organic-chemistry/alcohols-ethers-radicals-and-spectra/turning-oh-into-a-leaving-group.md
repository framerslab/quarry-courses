---
id: "06967919-6d51-5eb5-a4b7-e87c8e6fefa2"
slug: turning-oh-into-a-leaving-group
title: Turn OH into a group that leaves
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Turn OH into a group that leaves

## In plain words

The OH of an alcohol does not leave by itself. If it did, it would go as hydroxide, HO⁻, and that is a strong base, which makes it a poor leaving group. Think of a guest who will not go until somebody brings a coat. Chemists have two kinds of coat. The first is a strong acid. It puts an H⁺ on the oxygen, and what goes then is water, H₂O, which leaves well. The second trades the H of the O−H for a larger group that takes the oxygen along. The best known is the tosyl group, written Ts. Tosyl chloride, TsCl, turns R−OH into R−OTs, called a **tosylate**. What leaves later is TsO⁻, a very weak base.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - It leaves as
  - Its acid
  - pKa
  rows:
  - - HO⁻
    - H₂O
    - "14"
  - - H₂O
    - H₃O⁺
    - "0"
  - - TsO⁻
    - TsOH
    - below 0
  - - Br⁻
    - HBr
    - about −9
  focus:
  - 2
  - 3
  - 4
caption: 'The three marked rows leave well, because each is a weak base: its acid has a pKa of 0 or less. Hydroxide, in the first row, does not.'
```

![Values compared in marked rows](./assets/diagrams/turning-oh-into-a-leaving-group-picture-1.svg)

## Why it works

A good leaving group is a weak base, so look at the acid it belongs to. HO⁻ belongs to water, pKa 14. Water belongs to H₃O⁺, pKa 0, and TsO⁻ to a sulfonic acid whose pKa is below 0. The same C−O bond breaks each time. What changes is how well the group that goes can keep the pair of electrons. Water keeps it because the oxygen already carries a positive charge, and TsO⁻ because three oxygens share the negative one. PBr₃ and SOCl₂ work on the same plan: phosphorus or sulfur bonds to the oxygen first, and a halide ion then attacks the carbon.

## The rule

HCl, HBr or HI: R−OH → R−X + H₂O. Methyl and ordinary primary alcohols react by SN2 as a rule, tertiary ones by SN1, and secondary ones often by SN1, so watch for a shift. A primary alcohol reacts only slowly with HCl alone. TsCl with pyridine, a weak base that mops up the HCl: R−OH → R−OTs, with the arrangement at carbon kept. At a methyl, primary or secondary carbon a good nucleophile that is a weak base can then replace OTs by SN2, with inversion. A strong base often makes an alkene at a secondary one. PBr₃ gives R−Br, and SOCl₂ with pyridine gives R−Cl. For primary and secondary alcohols both invert the carbon and avoid a shift.

## How to do it

1. Find the class of the alcohol, and see whether the carbon with the OH is chiral.
2. For a tertiary alcohol use HX. SN2 is closed there.
3. For a primary or secondary alcohol that must not shift, use PBr₃, SOCl₂ with pyridine, or the tosylate.
4. For a nucleophile that acid would spoil, such as CN⁻ or NH₃, make the tosylate first and add the nucleophile in a second step without acid.
5. Count the SN2 steps at the carbon. Each one turns its arrangement over.

## Table

```quarry-table
head:
- Reagent
- What leaves
- Product
- At the carbon
rows:
- - HBr (or HCl, HI)
  - H₂O
  - 'R−X: Br, Cl or I, to match the acid'
  - 'ordinary primary: SN2. Tertiary, and often secondary: through a cation'
- - TsCl, pyridine
  - nothing leaves the carbon
  - R−OTs
  - arrangement kept
- - PBr₃
  - an oxygen held by phosphorus
  - R−Br
  - 'primary and secondary: inverted, no shift'
- - SOCl₂, pyridine
  - SO₂ and Cl⁻
  - R−Cl
  - 'primary and secondary: inverted, no shift'
- - H₂SO₄ and heat
  - H₂O and an H⁺
  - alkene
  - a C=C forms
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/example
title: Cyanide in the place of OH
q: (S)-Hexan-2-ol is treated with TsCl and pyridine, and then with sodium cyanide, NaCN, in DMSO. (a) Is the tosylate R or S? (b) Is the nitrile, CH₃CH₂CH₂CH₂−CH(CN)−CH₃, R or S?
steps:
- do: With TsCl the oxygen of the alcohol bonds to sulfur and loses its H. The C−O bond is not touched.
  because: The oxygen is the nucleophile in this step, and the bond that breaks is O−H.
- do: The groups on carbon 2 rank O, butyl, methyl, H before and after, so the tosylate is S.
  because: The arrangement and the ranks are both unchanged.
- do: Cyanide attacks carbon 2 from the side opposite OTs and turns the arrangement over.
  because: The carbon is secondary, cyanide is a good nucleophile, and DMSO is aprotic, so the swap is SN2.
- do: The groups now rank CN, butyl, methyl, H, in the same order as before, so S becomes R.
  because: The carbon of CN holds three bonds to N, and N beats the C and H atoms on the butyl carbon.
a: |-
  (a) S
  (b) R. The product is (R)-2-methylhexanenitrile.
check: 'Count the turns at carbon 2: none with TsCl, one with cyanide. One turn gives the mirror-image arrangement, and since the ranks did not trade places, the letter changes once.'
```

## The trap

Adding the nucleophile and the strong acid together. Acid makes the OH ready to leave, but it also puts an H⁺ on a basic nucleophile such as NH₃, and NH₄⁺ has no lone pair left to attack with.

## Other ways to see it

```quarry-ways
- label: As a question about bonds
  text: Ask which bond breaks in each step. When a tosylate is made, the O−H bond breaks and the C−O bond is left alone, so nothing changes at the carbon. When the tosylate meets a nucleophile in an SN2 step, the C−O bond breaks and the arrangement at the carbon turns over.
- label: As two routes on a map
  text: With HBr, H⁺ joins the oxygen first. At a primary carbon bromide then pushes the water out. At a tertiary carbon, and often at a secondary one, water leaves first, and the cation that is left may shift. PBr₃, or a tosylate that a good nucleophile swaps by SN2, gets there with no cation.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[R−OH] -->|HBr| B[R−OH₂⁺]
          A -->|TsCl| C[R−OTs]
          B --> D[may shift]
          C --> E[no shift]
      title: Two ways to make OH leave
    caption: 'Left: acid makes water the leaving group, and a tertiary carbon, and often a secondary one, then forms a cation that may shift. Right: the tosylate is swapped by SN2, with no shift.'
- label: By counting turns
  text: Each SN2 at a carbon turns its arrangement over once. TsCl gives no turn, PBr₃ gives one, and a swap on the tosylate gives one. An odd number of turns leaves the mirror-image arrangement, and an even number restores the first.
```

## Going further

```quarry-parts
- title: 'Take water out: dehydration'
  plain: 'Heat a secondary or tertiary alcohol with a little concentrated sulfuric acid, and it loses water and becomes an alkene. The start is the same as with HBr: the OH takes an H⁺ and leaves as water. But no good nucleophile is there to join the cation. Water takes a hydrogen from a neighboring carbon instead, and a C=C forms. This is E1, and it runs the addition of water to an alkene backward.'
  facts:
  - Tertiary alcohols react most readily, then secondary, then primary.
  - The alkene with more carbon groups on the C=C is usually the main product.
  - The cation may shift before it loses the hydrogen.
  - Heat, and taking the alkene off as it forms, pull the reaction forward. Much water pushes it back.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Add H⁺
        - R−OH₂⁺
      - - Water leaves
        - R⁺
      - - H⁺ leaves
        - C=C
    caption: Three steps from a secondary or tertiary alcohol to an alkene. The H⁺ comes back at the end, so the acid is a catalyst.
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/take-water-out-dehydration/example
    title: Which alkene?
    q: "3-Methylpentan-3-ol, CH₃CH₂−C(OH)(CH₃)−CH₂CH₃, is heated with a little H₂SO₄. Which alkene is the main product?"
    steps:
    - do: Water leaves and carbon 3 becomes a tertiary cation.
      because: It is joined to a methyl group and two ethyl groups.
    - do: A hydrogen can go from a CH₂ of an ethyl group or from the methyl group.
      because: Both kinds of carbon stand next to the charge.
    - do: Losing it from a CH₂ gives CH₃CH=C(CH₃)CH₂CH₃, with three carbon groups on the C=C. Losing it from the methyl group gives CH₂=C(CH₂CH₃)₂, with two.
      because: Count the carbons joined to the two carbons of the C=C.
    a: "3-Methylpent-2-ene"
    check: C₆H₁₄O less H₂O is C₆H₁₂, and both alkenes have that formula. On the C=C, 3-methylpent-2-ene has three carbon groups and its rival two.
```

## Common mistakes

```quarry-counter
- wrong: TsCl turns an R alcohol into an S tosylate.
  why: The carbon keeps all four of its bonds. The oxygen trades its H for Ts.
  right: The arrangement is kept in this step. It turns over in the next one, when the nucleophile attacks the carbon.
- wrong: HBr always puts Br on the carbon that held the OH.
  why: A tertiary alcohol, and often a secondary one, passes through a cation, and a hydrogen or a methyl group may move over before bromide arrives.
  right: Draw the cation and look at its neighbors. At a primary or secondary carbon you can use PBr₃ instead, which has no cation.
```

## Tips

- Both methods work on the oxygen and leave the carbon for the next step.
- Many of the substances in this lesson are hazardous, and not all of them are named here. TsCl, PBr₃, SOCl₂ and concentrated acids burn skin and lungs. Pyridine catches fire readily and is harmful when it is breathed in or gets on the skin. Sodium cyanide and sodium azide are strong poisons, and acid sets free HCN or HN₃ from them. In this course all of them stay on paper.

## Reminders

```quarry-remind
- skill: Carbocation stability and shifts
  text: 'A secondary cation next to a carbon that would bear the charge better trades places with it: an H or a methyl group moves over with its pair.'
- skill: Zaitsev, Hofmann, and E2 geometry
  text: When an elimination has a choice, count the carbon groups on each possible C=C. With a small base, or by E1, the one with more groups leads.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/ladder/rung-1-salt-or-acid
  title: 'Rung 1: salt or acid'
  q: Ethanol with sodium bromide, NaBr, gives nothing. Ethanol with hydrogen bromide, HBr, gives bromoethane when it is heated. What does the acid add that the salt lacks?
  steps:
  - do: With NaBr, bromide would have to push out HO⁻.
    because: The OH is as it was, and HO⁻ is a strong base.
  - do: With HBr, the oxygen first takes an H⁺ and becomes −OH₂⁺. Bromide then pushes out water.
    because: Water is a weak base and leaves well.
  a: An H⁺ on the oxygen, which makes water the leaving group
  check: 'Look at the reverse. Bromoethane and HO⁻ do react, to ethanol and Br⁻: the stronger base, HO⁻, pushes out the weaker one, Br⁻. Without acid, Br⁻ would have to push out HO⁻, and it cannot. With acid, what leaves is water.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/ladder/rung-2-one-turn
  title: 'Rung 2: one turn'
  q: (R)-Pentan-2-ol reacts with PBr₃. Is the 2-bromopentane that forms R or S?
  steps:
  - do: PBr₃ replaces the OH by one SN2 step, so the arrangement turns over once.
    because: Phosphorus holds the oxygen, and Br⁻ comes in from behind.
  - do: Before, the ranks are O, propyl, methyl, H. After, they are Br, propyl, methyl, H.
    because: The new group ranks first, as the old one did.
  a: S
  check: 'The same order of ranks and one turn give the other letter: R becomes S.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/ladder/rung-3-one-alcohol-two-bromides
  title: 'Rung 3: one alcohol, two bromides'
  q: "2-Methylpentan-3-ol, (CH₃)₂CH−CH(OH)−CH₂CH₃, gives one bromide as the main product with HBr and a different one with PBr₃. Name both."
  steps:
  - do: With HBr, water leaves and carbon 3 becomes a secondary cation.
    because: The alcohol is secondary and crowded, so the acid path runs through a cation.
  - do: The H on carbon 2 moves over to carbon 3 with its pair, and the charge moves to carbon 2. Bromide joins there.
    because: Carbon 2 holds three carbons, so the new cation is tertiary.
  - do: With PBr₃, bromide replaces the OH on carbon 3 by SN2.
    because: No cation forms, so nothing can shift.
  a: |-
    HBr: 2-bromo-2-methylpentane
    PBr₃: 3-bromo-2-methylpentane
  check: Both are C₆H₁₃Br, with the same skeleton. Only the carbon that holds Br differs.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/ladder/rung-4-plan-the-turns
  title: 'Rung 4: plan the turns'
  q: You have (R)-4-phenylbutan-2-ol, C₆H₅−CH₂CH₂−CH(OH)−CH₃, and want an azide, −N₃, where the OH is. Plan one route to the S azide and one to the R azide.
  steps:
  - do: S means one turn, because N ranks first on carbon 2, as O did. Use TsCl and pyridine, which gives the R tosylate, and then NaN₃ in DMSO.
    because: The first step keeps the arrangement and the second turns it over.
  - do: R means two turns. Use PBr₃, which gives the S bromide, and then NaN₃ in DMSO.
    because: Both steps are SN2, and two turns bring back the first arrangement.
  a: |-
    S: TsCl and pyridine, then NaN₃
    R: PBr₃, then NaN₃
  check: One turn is odd, so R becomes S. Two turns are even, so R comes back. The ranks are N, O or Br, then the chain with the ring, then CH₃, then H each time, so the letter follows the turns.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/flash/why-does-the-oh-of-an
  q: Why does the OH of an alcohol not leave by itself?
  a: It would go as hydroxide, HO⁻, and that is a strong base, which makes it a poor leaving group.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/flash/what-does-tscl-do-to-the
  q: What does TsCl do to the arrangement at the carbon?
  a: Nothing. The O−H bond breaks and the C−O bond is left alone.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/turning-oh-into-a-leaving-group/flash/a-secondary-alcohol-must-become-a
  q: A secondary alcohol must become a bromide without a shift. Which reagent?
  a: PBr₃. It works by SN2 and has no cation, so nothing shifts and the carbon is inverted.
```
