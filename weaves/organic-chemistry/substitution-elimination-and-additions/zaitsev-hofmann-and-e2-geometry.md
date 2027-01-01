---
id: a7190889-6c86-582d-b4f0-c085577006f7
slug: zaitsev-hofmann-and-e2-geometry
title: Zaitsev, Hofmann, and E2 geometry
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Zaitsev, Hofmann, and E2 geometry

## In plain words

A leaving group often has hydrogens on more than one neighboring carbon, and those carbons can lead to different alkenes. Count the carbon groups on the double bond. With a small base, the alkene with the most groups is usually the main product. This is called **Zaitsev's rule**. A bulky base is like a hand in a thick glove. It cannot reach into the crowded middle, so it takes a hydrogen at the outside edge and gives the alkene with the fewest groups, called the **Hofmann product**. E2 also sets a condition of direction. In all but rare cases the hydrogen and the leaving group point opposite ways along the bond between their carbons, an arrangement called **anti-periplanar**. A hydrogen that cannot reach that position is nearly always out of play.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Which H is taken?] -->|small base| B[H on the neighbor with more carbon groups]
      A -->|bulky base| C[H on the neighbor with fewer carbon groups]
      B --> D[most groups on C=C]
      C --> E[fewest groups on C=C]
      D --> F[Zaitsev]
      E --> G[Hofmann]
  title: Two alkenes from one halide
caption: The size of the base mostly decides which hydrogen goes, among those that E2 can reach, and so how many carbon groups end up on the double bond.
```

![Two alkenes from one halide. Which H is taken? leads to H on the neighbor with more carbon groups (small base) and H on the neighbor with fewer carbon groups (bulky base). H on the neighbor with more carbon groups leads to most groups on C=C. H on the neighbor with fewer carbon groups leads to fewest groups on C=C. most groups on C=C leads to Zaitsev. fewest groups on C=C leads to Hofmann.](./assets/diagrams/zaitsev-hofmann-and-e2-geometry-picture-1.svg)

## Why it works

Carbon groups steady a double bond, much as they steady a cation. Measured heats of formation, where lower means steadier, put 2-methylbut-2-ene, with three groups, about 6 kJ/mol below 2-methylbut-1-ene, with two. The double bond is partly made at the top of the E2 climb, so the steadier alkene usually forms faster as well, unless the base cannot reach its hydrogen. The direction rule comes from orbitals. The electrons of the C−H bond flow into the antibonding orbital of the C−X bond, and the two line up best when H and X point opposite ways. With H and X on the same side the groups on the two carbons are eclipsed, so that path is much slower and shows only in rigid molecules that cannot turn.

## The rule

Small strong base: mostly the more substituted alkene, meaning the one with more carbon groups on its C=C, and usually trans ahead of cis. Bulky base: mostly the less substituted alkene. E2 goes through H and X anti-periplanar wherever the molecule can reach that shape, and every case in this unit can. On a cyclohexane ring that means neighboring carbons with both H and X axial, one up and one down. E1 has no such condition and mostly follows Zaitsev's rule.

## How to do it

1. Mark the carbon that holds X and each neighboring carbon that holds at least one H.
2. Draw the alkene that each of those neighbors would give, and count the carbon groups on its C=C.
3. Choose by the base: the most groups for a small one, the fewest for a bulky one.
4. Check the direction. On a chain, turn the bond until H and X point opposite ways.
5. On a cyclohexane ring, draw the chair with X axial and look for an axial H on each neighbor. Cross out the alkene of a neighbor that has none.

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/example
title: The ring has the last word
q: trans-1-Bromo-2-ethylcyclohexane reacts with sodium ethoxide by E2. Zaitsev's rule points to 1-ethylcyclohexene. Is that what forms?
steps:
- do: Draw the chair with Br axial on carbon 1, pointing up.
  because: On this ring, E2 needs the leaving group axial.
- do: On carbon 2 the axial place points down. The ethyl group is trans to Br, so it points down and fills that place. The H of carbon 2 is equatorial.
  because: Axial places alternate up and down around the ring, and trans means on opposite faces.
- do: On carbon 6 the axial place also points down, and an H is in it.
  because: Carbon 6 is a CH₂ group, so it has one axial H and one equatorial H.
- do: The base takes that H, and the double bond forms between carbons 1 and 6.
  because: It is the only hydrogen that points opposite to Br.
a: No. E2 gives 3-ethylcyclohexene.
check: 'Try the cis isomer. Its ethyl group points up on carbon 2 and is equatorial, so an axial H is free there, and E2 gives mostly 1-ethylcyclohexene. The base is the same, so the shape made the difference. For the name, number the product from its C=C: old carbon 6 is 1, old carbon 1 is 2, and the ethyl group is on 3.'
visual:
  kind: smiles
  params:
    smiles: CCC1CCCC=C1
    formula: C8H14
    name: "3-Ethylcyclohexene"
  caption: The double bond lies on the side of carbon 1 that is away from the ethyl group.
```

## The trap

Drawing the ring flat and picking the alkene with the most groups. Draw the chair first, put the leaving group axial, and see which neighbors have an axial H to give.

## Other ways to see it

```quarry-ways
- label: With measured numbers
  text: Three alkenes share the formula C₄H₈ and differ only in where the double bond is and how its groups lie. A lower heat of formation means a steadier molecule. The alkene with two groups in trans positions is lowest, about 10 kJ/mol below the one with a single group.
  visual:
    kind: value_rows
    params:
      headings:
      - Alkene
      - Groups
      - kJ/mol
      rows:
      - - but-1-ene
        - "1"
        - −0.6
      - - cis
        - "2"
        - −7.7
      - - trans
        - "2"
        - −10.8
      focus:
      - 3
    caption: cis and trans are the two forms of but-2-ene. Groups counts the carbon groups on the C=C, and the last column is the heat of formation of the gas, from the NIST Chemistry WebBook.
- label: As two clock hands
  text: Look straight along the bond between the two carbons. If the leaving group on the front carbon points to 12 o'clock, the hydrogen on the back carbon points to 6 o'clock in an anti-periplanar E2. On an open chain the bond can usually turn far enough for a neighboring hydrogen to get there. In a ring it often cannot.
```

## Common mistakes

```quarry-counter
- wrong: tert-Butoxide always gives an alkene with one group on its C=C.
  why: A base can only choose among the hydrogens that are there. In 3-bromopentane every neighboring H leads to pent-2-ene.
  right: A bulky base favors the less substituted alkene when the halide offers a choice.
```

## Tips

- Say it as a picture: glove outside, bare hand inside.
- On a ring, check both neighbors of the carbon with X. If neither has an axial H opposite, that chair cannot react by E2.

## Reminders

```quarry-remind
- skill: Cyclohexane chairs and flips
  text: Axial places alternate up and down around the ring. A chair flip turns axial into equatorial, and a group that was up stays up.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/ladder/rung-1-one-halide-two-bases
  title: 'Rung 1: one halide, two bases'
  q: "2-Bromo-2-methylpentane reacts by E2 (a) with sodium ethoxide and (b) with potassium tert-butoxide. What is the main alkene of each?"
  steps:
  - do: The neighbors of carbon 2 are two methyl groups and the CH₂ of carbon 3.
    because: Each holds at least one H.
  - do: A methyl H gives 2-methylpent-1-ene, with 2 groups on its C=C. An H of carbon 3 gives 2-methylpent-2-ene, with 3.
    because: In the first, carbon 2 holds a methyl and a propyl group. In the second, it holds two methyl groups and carbon 3 holds an ethyl group.
  - do: The small base gives the alkene with 3 groups, and the bulky base the one with 2.
    because: tert-Butoxide reaches the outer methyl hydrogens more readily than those of carbon 3.
  a: |-
    (a) 2-Methylpent-2-ene
    (b) 2-Methylpent-1-ene
  check: 'Both alkenes are C₆H₁₂, the bromide C₆H₁₃Br less HBr. The groups on the C=C tell them apart: 3 for the small base, 2 for the bulky one.'
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/ladder/rung-2-cis-or-trans
  title: 'Rung 2: cis or trans'
  q: "3-Bromopentane reacts with sodium ethoxide by E2. How many alkenes form, and which is the main one?"
  steps:
  - do: Carbons 2 and 4 are alike, so the double bond is in pent-2-ene either way.
    because: Bromine is in the middle of the chain.
  - do: Pent-2-ene has a cis and a trans form, so there are 2 alkenes.
    because: Each carbon of its C=C holds one H and one carbon group.
  - do: The trans form leads.
    because: Its methyl and ethyl groups lie on opposite sides, out of each other's way.
  a: Two alkenes, with trans-pent-2-ene ahead of cis-pent-2-ene
  check: Zaitsev's rule cannot choose here, since both have 2 groups on the C=C. The choice between cis and trans is all that is left. In but-2-ene the measured heats put trans below cis too.
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/ladder/rung-3-shape-in-shape-out
  title: 'Rung 3: shape in, shape out'
  q: Look at (2S,3R)-2-bromo-3-methylpentane along the bond from carbon 2, in front, to carbon 3, behind. Turn it so that Br points up and the H of carbon 3 points down. In front, CH₃ is then at the lower left and H at the lower right. Behind, ethyl is at the upper left and CH₃ at the upper right. The base takes the H of carbon 3. Is the alkene E or Z?
  steps:
  - do: Br is up and H is down, so they are anti-periplanar and E2 can take this H.
    because: Twelve o'clock and six o'clock point opposite ways.
  - do: 'As the double bond forms, the groups on the left stay together on one side: CH₃ from the front carbon and ethyl from the back one.'
    because: Each carbon flattens and its groups swing into one plane without crossing over.
  - do: 'Rank the groups on each carbon: CH₃ above H on carbon 2, and ethyl above CH₃ on carbon 3. The two higher ones are on the same side.'
    because: E or Z compares the higher-ranked group of each carbon.
  a: 'Z: the product is (Z)-3-methylpent-2-ene.'
  check: The (2S,3S) isomer has its ethyl and CH₃ on carbon 3 traded. Ethyl is then at the upper right, away from the front CH₃, and the alkene is E. Two shapes in, two shapes out.
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/ladder/rung-4-a-ring-that-cannot-flip
  title: 'Rung 4: a ring held in one chair'
  q: "1-tert-Butyl-3-chlorocyclohexane has a cis and a trans form. A tert-butyl group is so large that it stays equatorial. Which form gives an alkene faster with sodium ethoxide?"
  steps:
  - do: On carbons 1 and 3 the axial places point the same way, for instance both up.
    because: 'Axial places alternate: up on 1, down on 2, up on 3.'
  - do: In the cis form both groups are on the same face, so both are axial or both are equatorial. With tert-butyl equatorial, Cl is equatorial.
    because: Two groups on the same face of carbons 1 and 3 take the same kind of place.
  - do: In the trans form one is axial and one equatorial. With tert-butyl equatorial, Cl is axial.
    because: Opposite faces on carbons 1 and 3 need different kinds of place.
  - do: Only the trans form has its leaving group axial in its comfortable chair.
    because: E2 on the ring needs an axial leaving group and an axial H beside it, and carbons 2 and 4 both have one.
  a: The trans form
  check: To react by E2, the cis form would first have to flip into a chair with tert-butyl axial, and very few of its molecules are in that chair at any moment.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/flash/how-must-h-and-the-leaving
  q: How must H and the leaving group sit on a cyclohexane ring for E2?
  a: On neighboring carbons, both axial, one up and one down.
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/flash/which-alkene-does-a-small-base
  q: Which alkene does a small base favor, and which does a bulky base favor?
  a: 'Small: the one with the most carbon groups on its C=C. Bulky: the one with the fewest.'
- id: organic-chemistry/substitution-elimination-and-additions/zaitsev-hofmann-and-e2-geometry/flash/does-e1-need-h-and-the
  q: Does E1 need H and the leaving group to point opposite ways?
  a: No. The leaving group is gone before the H is taken.
```
