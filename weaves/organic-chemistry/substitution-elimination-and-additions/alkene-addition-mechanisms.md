---
id: "9cdd69d7-4d46-5e1f-b0d1-8c09cedaf97a"
slug: alkene-addition-mechanisms
title: Alkene addition mechanisms
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Alkene addition mechanisms

## In plain words

Two carbons joined by a double bond are like two people holding both hands. They can let go of one hold, and then each has a hand free for somebody new. That is what an alkene does in an addition: its second bond, the π bond, opens, and each of the two carbons takes a new partner. The π electrons are the weaker and more exposed pair, so the alkene acts as the nucleophile. When HBr adds, the π electrons first take the H⁺. One carbon gets the hydrogen, the other is left with a positive charge, and Br⁻ then joins it. Which carbon gets the H? The one that leaves the steadier carbocation behind. This is called **Markovnikov's rule**.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[CH₃−CH=CH₂ + H⁺] -->|H on the end| B[CH₃−CH⁺−CH₃]
      A -->|H inside| C[CH₃−CH₂−CH₂⁺]
      B -->|Br⁻| D[2-bromopropane]
      C --> E[hardly forms]
  title: HBr adds to propene
caption: H⁺ can join either carbon of the C=C. The left path makes a secondary cation, the right path a primary one, so nearly all of the propene goes left.
```

![HBr adds to propene. CH₃−CH=CH₂ + H⁺ leads to CH₃−CH⁺−CH₃ (H on the end) and CH₃−CH₂−CH₂⁺ (H inside). CH₃−CH⁺−CH₃ leads to 2-bromopropane (Br⁻). CH₃−CH₂−CH₂⁺ leads to hardly forms.](./assets/diagrams/alkene-addition-mechanisms-picture-1.svg)

## Why it works

The first step makes a cation, and its climb is the high one, so the path with the steadier cation is the faster path. Bromide then goes wherever the charge is. That puts Br on the carbon with more carbon groups. Two consequences follow from having a cation in the middle. It can shift, as in SN1, when a neighbor offers a better place. And it is flat, so bromide can join from either face; when this makes the only chiral center and nothing else in the mixture is chiral, both mirror-image forms appear in equal amounts.

## The rule

When H−X adds to an alkene through a cation, H goes to the carbon that leaves the steadier cation, and X joins the charged carbon. That is the other carbon of the C=C, unless the cation shifts first. Water adds the same way when a strong acid supplies the H⁺: water joins the cation and then loses an H⁺, which leaves OH. If the two possible cations are equally steady and lead to different products, expect a mixture.

## How to do it

1. Mark the two carbons of the C=C and count the carbon groups on each. The one with more is called the more substituted carbon.
2. Put H on one of them, then on the other, and compare the two cations.
3. Keep the steadier one and check its neighbors for a shift.
4. Join X⁻ to the charged carbon. For water, join H₂O and then take off an H⁺.
5. Look for a new chiral center. If there is one, draw both forms.

## Table

```quarry-table
head:
- Reagent
- Adds first
- Adds second
- X or OH ends on
rows:
- - HCl, HBr or HI
  - H⁺
  - the halide ion
  - the carbon of the steadier cation, most often the more substituted one, unless the cation shifts
- - water with a strong acid
  - H⁺
  - H₂O, which then loses H⁺
  - the carbon of the steadier cation, most often the more substituted one, unless the cation shifts
- - HBr with a peroxide
  - a bromine atom
  - H, taken from HBr
  - the less substituted carbon
```

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/example
title: Where does the bromine go?
q: HBr adds to 2-ethylbut-1-ene, CH₂=C(CH₂CH₃)₂, with no peroxide present. What is the product?
steps:
- do: H on the CH₂ end gives CH₃−C⁺(CH₂CH₃)₂, a tertiary cation. H on carbon 2 would give ⁺CH₂−CH(CH₂CH₃)₂, a primary one.
  because: These are the two ways for H⁺ to join the C=C.
- do: Keep the tertiary cation, and leave it where it is.
  because: It is the steadier of the two, and its neighbors are CH₃ and CH₂ groups, which offer nothing better.
- do: 'Bromide joins the charged carbon: CH₃−CBr(CH₂CH₃)₂.'
  because: The nucleophile goes to the positive charge.
a: "3-Bromo-3-methylpentane"
check: 'Name it from the product. The carbon with Br holds a methyl and two ethyl groups, so the longest chain runs through both ethyl groups: 2 + 1 + 2 = 5 carbons, a pentane with Br and CH₃ on carbon 3. With the methyl that makes 6 carbons, as many as the alkene has.'
visual:
  kind: smiles
  params:
    smiles: CCC(C)(Br)CC
    formula: C6H13Br
    name: "3-Bromo-3-methylpentane"
  caption: Br sits on the carbon with the most carbon groups. The methyl was the CH₂ end of the alkene.
```

## The trap

Placing the X first. The H⁺ joins first and decides everything, and X follows the charge. Draw the cation, look for a shift, and only then add X.

## Other ways to see it

```quarry-ways
- label: As a rule of thumb
  text: The carbon that already has more hydrogens gets the new one. In propene, CH₃−CH=CH₂, the end carbon has two and the middle one has one, so the end carbon becomes CH₃. The rich get richer.
- label: As two cations side by side
  text: Ignore the rule and draw both outcomes for propene. H on the end carbon leaves the charge on a carbon with two carbon groups. H on the middle carbon leaves it on a carbon with one. The steadier cation usually needs the lower climb, so it forms faster. This version also works where counting hydrogens misleads.
- label: As a trade in bonds
  text: An addition gives up one π bond and one bond of the reagent, and gets two σ bonds back. The two new bonds are stronger in sum than the two old ones. That is why additions of HBr to alkenes run downhill.
```

## Going further

```quarry-parts
- title: HBr with a peroxide
  plain: A peroxide, RO−OR, has a weak bond between its oxygens. With heat or light that bond splits evenly, and one of the pieces pulls a hydrogen atom from HBr. That sets a bromine atom free, a particle with one unpaired electron. Now the order of events is turned around. The bromine atom meets the alkene before any hydrogen does. It joins the less substituted carbon, because the unpaired electron is then left on the more substituted one, which bears it better. That carbon takes H from another HBr, and a new bromine atom goes on to the next alkene. The unit on radicals looks at such chains closely.
  facts:
  - Br ends on the less substituted carbon. This is called anti-Markovnikov.
  - No carbocation forms, so the shifts of the cation path do not happen.
  - It works for HBr alone. With HCl and with HI, one of the two repeating steps runs uphill, and the chain dies out.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Br atom joins
        - the end carbon
      - - Left behind
        - one electron
      - - H from HBr
        - Br atom is free
    caption: The two repeating steps of the chain on an alkene with a CH₂ end. The bromine atom set free in the last tile starts again at the first.
  example:
    id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/hbr-with-a-peroxide/example
    title: The same alkene, the other carbon
    q: HBr adds to 2-ethylbut-1-ene, CH₂=C(CH₂CH₃)₂, in the presence of a peroxide. What is the product?
    steps:
    - do: The bromine atom joins the CH₂ end and leaves the unpaired electron on carbon 2.
      because: Carbon 2 then has three carbon groups to steady that electron. The other choice would leave it on carbon 1, with one.
    - do: 'Carbon 2 takes an H from HBr: BrCH₂−CH(CH₂CH₃)₂.'
      because: This step ends the addition and sets the next bromine atom free.
    a: "3-(Bromomethyl)pentane, BrCH₂−CH(CH₂CH₃)₂"
    check: Without a peroxide the same alkene gives 3-bromo-3-methylpentane, as the lesson's worked example shows. Both products are C₆H₁₃Br, and only the place of Br differs. The name takes the longest chain, the 5 carbons that run through both ethyl groups, and counts CH₂Br as a group on carbon 3.
```

## Common mistakes

```quarry-counter
- wrong: HCl with a peroxide puts Cl on the end carbon, as HBr does.
  why: With HCl, taking H from the reagent runs uphill, because the H−Cl bond is too strong. The chain stops, and the usual path through a cation takes over.
  right: Only HBr adds the other way around with a peroxide.
- wrong: Markovnikov's rule gives one product for every alkene.
  why: In pent-2-ene, both carbons of the C=C have one carbon group, so both possible cations are secondary.
  right: HBr gives a mixture of 2-bromopentane and 3-bromopentane. The rule decides only when one cation is steadier than the other.
```

## Tips

- Look for ROOR over the arrow before you place Br. It is the one small word that changes the carbon.
- Draw both cations every time. It takes ten seconds and replaces three rules.
- Organic peroxides can explode when warmed or struck, and HBr is a corrosive gas. Follow this chain on paper only.

## Reminders

```quarry-remind
- skill: E2, E1, and mechanism choice
  text: Elimination makes a C=C, and addition uses one up. Done one after the other, they can move a group along a chain.
- skill: Enantiomers, meso, and Fischer
  text: When neither the alkene nor the reagent is chiral, new chiral centers come as equal amounts of mirror-image forms, unless the product has a mirror plane and is a single meso compound.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/ladder/rung-1-the-end-of-a-chain
  title: 'Rung 1: the end of a chain'
  q: HCl adds to but-1-ene, CH₂=CH−CH₂−CH₃. What forms?
  steps:
  - do: H goes to carbon 1 and leaves the charge on carbon 2, a secondary cation.
    because: H on carbon 2 would leave a primary cation on carbon 1.
  - do: Chloride joins carbon 2 from either face.
    because: The cation is flat.
  a: "2-Chlorobutane, as equal amounts of its two mirror-image forms"
  check: Carbon 2 holds H, Cl, methyl and ethyl, four different groups, so it is a chiral center. Nothing in the mixture is chiral, so neither form is favored.
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/ladder/rung-2-water-in-acid
  title: 'Rung 2: water in acid'
  q: Water adds to 2-methylbut-2-ene, (CH₃)₂C=CH−CH₃, with a strong acid present. Which alcohol forms?
  steps:
  - do: 'H⁺ goes to carbon 3 and leaves the charge on carbon 2: (CH₃)₂C⁺−CH₂−CH₃.'
    because: That cation is tertiary. The other choice, a charge on carbon 3, is secondary.
  - do: Water joins carbon 2 and then loses an H⁺.
    because: Oxygen brings the pair of electrons. Losing H⁺ makes the product neutral and gives the acid back.
  a: "2-Methylbutan-2-ol, (CH₃)₂C(OH)−CH₂−CH₃"
  check: 'The acid''s H⁺ is used in the first step and returned in the last, so the sum is alkene + water: C₅H₁₀ + H₂O = C₅H₁₂O. The OH is on the carbon with two methyl groups, where the tertiary cation had its charge.'
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/ladder/rung-3-a-shift-on-the-way
  title: 'Rung 3: a shift on the way'
  q: HCl adds to 3-methylpent-1-ene, CH₂=CH−CH(CH₃)−CH₂−CH₃. What is the main product?
  steps:
  - do: H goes to carbon 1 and leaves a secondary cation on carbon 2.
    because: A charge on carbon 1 would be primary.
  - do: The H of carbon 3 moves to carbon 2, and the charge lands on carbon 3.
    because: Carbon 3 is joined to three carbons, so the new cation is tertiary.
  - do: Chloride joins carbon 3.
    because: That is where the charge now is.
  a: "3-Chloro-3-methylpentane, with a smaller share of 2-chloro-3-methylpentane"
  check: Both products are C₆H₁₃Cl. The smaller share comes from cations that chloride caught before they shifted.
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/ladder/rung-4-work-backward
  title: 'Rung 4: work backward'
  q: Two alkenes add HBr to give 2-bromo-2-methylbutane, (CH₃)₂CBr−CH₂−CH₃, with no shift. Which two?
  steps:
  - do: 'Take off Br to find the cation: (CH₃)₂C⁺−CH₂−CH₃.'
    because: Br joined last, at the charged carbon.
  - do: 'Take an H from a neighbor of the charged carbon and close a C=C there. From a CH₃: 2-methylbut-1-ene. From the CH₂: 2-methylbut-2-ene.'
    because: The H that was added sits on a carbon next to the charge.
  a: "2-Methylbut-1-ene and 2-methylbut-2-ene"
  check: Run both forward. Each gives a choice between this tertiary cation and a primary or a secondary one, so both lead here.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/flash/in-the-addition-of-hx-what
  q: In the addition of HX to an alkene, what decides which carbon gets the H?
  a: The steadier cation. H goes to the carbon that leaves it behind.
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/flash/what-does-a-peroxide-change-when
  q: What does a peroxide change when HBr adds to an alkene?
  a: Br ends on the less substituted carbon, because a bromine atom adds first.
- id: organic-chemistry/substitution-elimination-and-additions/alkene-addition-mechanisms/flash/when-does-hbr-give-a-mixture
  q: When does HBr give a mixture of two bromides from one alkene, with no shift?
  a: When the two possible cations are equally steady and lead to different bromides, as in pent-2-ene.
```
