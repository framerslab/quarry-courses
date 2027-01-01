---
id: e7688bff-2fb6-5972-97de-ccd913529490
slug: e2-e1-and-mechanism-choice
title: E2, E1, and mechanism choice
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# E2, E1, and mechanism choice

## In plain words

A reagent that meets a carbon with a leaving group has a second choice. In place of attacking that carbon, it can pull a hydrogen off the carbon next door. The electrons of the C−H bond swing in between the two carbons, the leaving group goes, and a double bond is left. This is called **elimination**. When the hydrogen and the leaving group go in one move, it is **E2**. When the leaving group goes first and a weak base then takes a hydrogen from the carbon beside the charge, it is **E1**. So each swap has a rival: SN2 competes with E2, and SN1 with E1. Two questions settle most cases. What class of carbon holds the leaving group? And is the reagent a strong base?

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Only H₂O or ROH?] -->|yes| B[2° or 3°: SN1 and E1]
      A -->|no| C[Strong base?]
      C -->|no| D[Good nucleophile: SN2, but not at 3°]
      C -->|yes| E[Methyl, or 1° with a small base?]
      E -->|yes| F[SN2]
      E -->|no| G[E2, if a neighbor holds H]
  title: Three questions in a row
caption: ROH is an alcohol, 1° means a primary carbon, 2° a secondary one and 3° a tertiary one. At a tertiary carbon a good nucleophile that is a weak base has to wait for SN1 and E1, in a protic solvent. With water or an alcohol alone, an ordinary primary carbon hardly reacts at all.
```

![Three questions in a row. Only H₂O or ROH? leads to 2° or 3°: SN1 and E1 (yes) and Strong base? (no). Strong base? leads to Good nucleophile: SN2, but not at 3° (no) and Methyl, or 1° with a small base? (yes). Methyl, or 1° with a small base? leads to SN2 (yes) and E2, if a neighbor holds H (no).](./assets/diagrams/e2-e1-and-mechanism-choice-picture-1.svg)

## Why it works

Crowding at the carbon decides between a swap and an elimination. Carbon groups around the reacting carbon block its back side, but the hydrogens on the neighboring carbons stay on the outside, within reach. So a strong base meets a tertiary carbon, cannot get to it, and takes a hydrogen. At a primary carbon the back side is open and a small base attacks there instead. SN1 and E1 share their first and slow step, the loss of the leaving group. One cation feeds both, so the two products come together.

## The rule

E2: one step, rate = k[RX][base], and in all but rare cases the H points away from the leaving group. E1: the leaving group goes first, rate = k[RX], and a weak base then takes an H from a carbon beside the charge. A strong base in good concentration gives E2 where a neighboring carbon holds an H. A small one mostly swaps at a methyl or primary carbon instead. A weak base that is a good nucleophile gives SN2 where the carbon is open to it. With neither, the path at a secondary or tertiary carbon is SN1 and E1 together. These are the usual main paths. At a secondary carbon the solvent and the temperature can move the balance.

## How to do it

1. Name the class of the carbon that holds the leaving group.
2. Check the reagent's acid. If its pKa is above about 12, the reagent is a strong base.
3. If it is a strong base, check its size. tert-Butoxide, (CH₃)₃C−O⁻, is the usual bulky one.
4. If it is not, ask whether it is a good nucleophile. Most negative ions are; water and alcohols are not.
5. Read the path in the table.
6. For any elimination, check that a neighboring carbon holds an H. Without one, no alkene can form.

## Table

```quarry-table
head:
- Reagent (an elimination needs an H on a carbon next to the leaving group, or next to the cation)
- Primary
- Secondary
- Tertiary
rows:
- - 'Good nucleophile, weak base: I⁻, N₃⁻, CN⁻, HS⁻'
  - SN2
  - SN2
  - not SN2; in a protic solvent, SN1 and E1
- - 'Strong small base, concentrated: HO⁻, CH₃O⁻, CH₃CH₂O⁻'
  - mostly SN2
  - mostly E2
  - E2
- - 'Strong bulky base, concentrated: (CH₃)₃C−O⁻'
  - mostly E2
  - E2
  - E2
- - 'Weak nucleophile, weak base: H₂O, CH₃OH'
  - almost nothing, unless the carbon is next to a C=C or a benzene ring
  - SN1 and E1, slowly
  - SN1 and E1
```

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/example
title: Three reagents, two bromides
q: Name the main path and the main product of each. (a) Bromocyclopentane and sodium azide in DMF. (b) Bromocyclopentane and sodium ethoxide in ethanol. (c) 1-Bromo-1-methylcyclopentane in methanol, with nothing added.
steps:
- do: (a) The carbon is secondary. Azide is a good nucleophile and a weak base, so the path is SN2.
  because: HN₃ has pKa about 4.7, far below 12, and DMF leaves the ion free to attack.
- do: (b) The carbon is secondary and ethoxide is a strong base, so the path is mostly E2.
  because: Ethanol has pKa about 16. At a secondary carbon the hydrogens next door are easier to reach than the back of the carbon.
- do: (c) The carbon is tertiary and methanol is a weak base and a weak nucleophile, so the path is SN1 with E1 beside it.
  because: The back side is closed and nothing here can pull off an H by force, so bromide has to leave first.
a: |-
  (a) SN2: azidocyclopentane
  (b) E2: cyclopentene
  (c) SN1: 1-methoxy-1-methylcyclopentane, with some 1-methylcyclopentene from E1
check: 'Ask of each whether a strong base is present: no, yes, no. The one case with a strong base is the one whose main product is an alkene. Of the other two, (a) has a carbon open at the back and a good nucleophile, and (c) has neither.'
```

## The trap

Treating every negative ion as a strong base. Azide, cyanide and iodide are negative and are good nucleophiles, but their acids have pKa values below 10, so at a secondary carbon they mostly swap.

## Other ways to see it

```quarry-ways
- label: As a grid
  text: Two questions give four names. Does the leaving group go in the same step, or first? Does the reagent end up on the carbon, or with a hydrogen? The letters S and E give the outcome, and the digit gives the number of particles in the slow step.
  visual:
    kind: value_rows
    params:
      headings:
      - Result
      - in one step
      - X leaves first
      rows:
      - - a swap
        - SN2
        - SN1
      - - a C=C
        - E2
        - E1
      focus: []
    caption: 'Each column shares its way of losing the leaving group: together with the rest, or before it. Each row shares its kind of product.'
- label: With pKa numbers
  text: Look up the acid of the reagent. Methanol has pKa about 15.5 and water about 15.7, so CH₃O⁻ and HO⁻ are strong bases. HN₃ has pKa about 4.7, H₂S about 7 and HCN about 9.2, so N₃⁻, HS⁻ and CN⁻ are weaker bases that make good nucleophiles. A pKa of about 12 is a workable line between the two groups.
- label: By what heat does
  text: 'Compare one mixture at two temperatures, on paper: the warmer one usually gives the larger share of alkene. Look at the place where the two paths part. For SN2 and E2 that is the one step of each, and for SN1 and E1 it is what the cation does next. There the climb to the alkene is usually the higher of the two, and heat helps more with a higher climb. In a laboratory, warm ethanol or methanol gives off vapor that catches fire.'
```

## Common mistakes

```quarry-counter
- wrong: A secondary bromide and sodium ethoxide give mostly the ether, because ethoxide is a good nucleophile.
  why: Ethoxide is a strong base as well, and at a secondary carbon a neighboring H is easier to reach than the back of the carbon.
  right: The main product is the alkene. For a swap at a secondary carbon, use a good nucleophile that is a weak base.
- wrong: A strong bulky base turns any alkyl halide into an alkene.
  why: The carbon next to the one with the leaving group has to hold an H. In bromomethane there is no neighboring carbon, and in 1-bromo-2,2-dimethylpropane the neighbor holds only carbon groups.
  right: Look for an H on a neighboring carbon before you draw a C=C.
```

## Tips

- Ask about the base first. It settles most cases in one question.
- SN1 and E1 share one cation, so where you draw one product, expect some of the other.
- Sodium cyanide and sodium azide are strong poisons. Their reactions in this lesson are for paper only, as in the first lesson.

## Reminders

```quarry-remind
- skill: SN2 and SN1 substitution
  text: SN2 and E2 each have two particles in their single step. SN1 and E1 share a slow first step, the loss of the leaving group.
- skill: Cyclohexane chairs and flips
  text: On a cyclohexane ring, the H and the leaving group point opposite ways only when both are axial, so a chair flip may have to bring the leaving group into an axial place first.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/ladder/rung-1-an-open-carbon
  title: 'Rung 1: an open carbon'
  q: "1-Chlorohexane reacts with sodium cyanide in DMSO. Name the path and the product."
  steps:
  - do: The carbon is primary, and cyanide is a good nucleophile and not a strong base.
    because: HCN has pKa about 9.2, below the line at 12.
  - do: The path is SN2, and CN takes the place of Cl.
    because: The back of a primary carbon is open.
  a: SN2, giving heptanenitrile, CH₃(CH₂)₅−CN
  check: 'The nitrile carbon counts in the name: 6 carbons from the chain and 1 from cyanide make 7, so heptane.'
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/ladder/rung-2-small-base-bulky-base
  title: 'Rung 2: small base, bulky base'
  q: "1-Bromohexane reacts (a) with sodium methoxide and (b) with potassium tert-butoxide. What is the main product of each?"
  steps:
  - do: (a) Methoxide is small, so at a primary carbon it mostly swaps.
    because: Oxygen can reach the open back side.
  - do: (b) tert-Butoxide is bulky, so it takes a hydrogen from carbon 2.
    because: Its three methyl groups keep it from the back of carbon 1, while the hydrogens next door are on the outside.
  a: |-
    (a) 1-Methoxyhexane, by SN2
    (b) Hex-1-ene, by E2
  check: Methanol and tert-butyl alcohol both have pKa values well above 12, so both ions are strong bases. What sends (b) to the alkene is the size of the base.
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/ladder/rung-3-a-tertiary-carbon-twice
  title: 'Rung 3: a tertiary carbon, twice'
  q: "3-Chloro-3-ethylpentane reacts (a) with sodium ethoxide in ethanol and (b) with ethanol alone. Give the path and the products of each."
  steps:
  - do: '(a) The carbon is tertiary and ethoxide is a strong base: E2.'
    because: SN2 is closed, and hydrogens are within reach on three neighboring carbons.
  - do: 'The three ethyl groups are alike, so one alkene forms: 3-ethylpent-2-ene.'
    because: Taking an H from any of the three CH₂ groups gives the same molecule.
  - do: '(b) Ethanol alone is a weak base and a weak nucleophile: SN1 and E1.'
    because: Chloride leaves first, and the cation then either takes on ethanol or loses an H⁺.
  a: |-
    (a) E2: 3-ethylpent-2-ene
    (b) SN1: 3-ethoxy-3-ethylpentane, and E1: 3-ethylpent-2-ene
  check: The same alkene appears in both. The ether appears only in (b), where no strong base is there to take the hydrogen first.
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/ladder/rung-4-which-elimination-was-it
  title: 'Rung 4: which elimination was it'
  q: A tertiary bromide gives an alkene in two experiments. In the first, doubling the base does nothing to the rate, and doubling the bromide doubles it. In the second, doubling both makes the rate 4 times as large. Which experiment is E2, and which is E1?
  steps:
  - do: 'First experiment: rate = k[RX].'
    because: The base has no effect, so it is not in the slow step. That is E1.
  - do: 'Second experiment: rate = k[RX][base].'
    because: "2 · 2 = 4, so both concentrations count. That is E2."
  - do: So the first experiment is E1 and the second is E2.
    because: 'Each rate law names the particles of its slow step: the bromide alone, or the bromide with the base.'
  a: The second is E2, and the first is E1.
  check: Under rate = k[RX], doubling both would make the rate only 2 times as large, so the second experiment cannot be E1. Under rate = k[RX][base], doubling the base alone would double the rate, so the first cannot be E2.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/flash/write-the-rate-laws-of-e2
  q: Write the rate laws of E2 and E1.
  a: 'E2: rate = k[RX][base]. E1: rate = k[RX].'
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/flash/which-kind-of-base-turns-a
  q: Which kind of base turns a primary halide with an H on the next carbon mostly into an alkene?
  a: A strong bulky base, such as tert-butoxide. A small one mostly swaps by SN2.
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/flash/why-does-heat-favor-elimination-over
  q: Why does heat favor elimination over substitution?
  a: Where the two paths part, the climb to the alkene is usually the higher one, and heat helps more with a higher climb.
- id: organic-chemistry/substitution-elimination-and-additions/e2-e1-and-mechanism-choice/flash/what-does-a-tertiary-halide-give
  q: What does a tertiary halide give with methanol alone?
  a: Usually the methyl ether from SN1, with some alkene from E1 if a neighboring carbon holds an H.
```
