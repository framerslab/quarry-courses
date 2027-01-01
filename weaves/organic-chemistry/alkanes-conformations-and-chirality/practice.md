---
id: "3c936b50-aef2-59a6-9a7c-0dc58984149b"
slug: practice
title: 'Alkanes, chairs, and chirality: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Alkanes, chairs, and chirality: practice

## Worked examples

```quarry-examples
- title: Name a molecule in full, with its label
  q: The picture shows one carbon of a branched alkane. CH₂CH₃ is at the lower left and CH₂CH₂CH₂CH₃ at the lower right on plain lines, CH₃ is on a wedge and H on a dash. Give the full name, with R or S.
  steps:
  - do: 'The longest chain runs through both lower groups: 2 + 1 + 4 = 7 carbons, heptane.'
    because: The central carbon belongs to the path, and going through CH₃ would make the path shorter.
  - do: 'Count from the ethyl side: CH₃ hangs on carbon 3. From the other side it would be 5. The name is 3-methylheptane.'
    because: The branch gets the lower number.
  - do: 'Rank: CH₂CH₂CH₂CH₃ and CH₂CH₃ both start C, H, H. One carbon further out, butyl has C, H, H and ethyl has H, H, H. So butyl 1, ethyl 2, CH₃ 3, H 4.'
    because: When two lists are equal, go one atom further out.
  - do: 'H is on the dash. Lower right, lower left, top runs clockwise: R.'
    because: Group 4 already points away from you.
  a: (R)-3-Methylheptane
  check: 'Swap butyl and ethyl in the drawing. Now lower left, lower right, top runs counterclockwise, S. One swap must give the mirror image, so the drawing you were given is R. The name has 7 + 1 = 8 carbons, as the drawing has: 1 + 2 + 4 + 1. And 3 is lower than 5.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: One carbon and its four groups
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: 'wedge: near, dashed: far'
            scale:
              domain:
              - -2.6
              - 2.6
          "y":
            field: "y"
            type: quantitative
            title: 'wedge: near, dashed: far'
            scale:
              domain:
              - -1.53
              - 1.53
        layer:
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: -1
              "y": -0.6
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0
              "y": 0
            - x: 0.42
              "y": 1.05
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: 1
              "y": -0.6
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: -0.54
              "y": 1
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: -0.3
              "y": 1.1
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.54
              "y": 1
            - x: -0.3
              "y": 1.1
        - mark: text
          data:
            values:
            - x: -1.32
              "y": -1.02
              t: CH₂CH₃
            - x: 1.32
              "y": -1.02
              t: CH₂CH₂CH₂CH₃
            - x: -0.55
              "y": 1.18
              t: CH₃
            - x: 0.55
              "y": 1.18
              t: H
          encoding:
            text:
              field: t
    caption: One carbon with CH₂CH₃ and CH₂CH₂CH₂CH₃ in the page, CH₃ on a wedge toward you and H on a dash behind the page.
    given: true
  id: organic-chemistry/alkanes-conformations-and-chirality/example/name-a-molecule-in-full-with-its-label
- title: Everything about 1,3-dimethylcyclohexane
  q: How many stereoisomers does 1,3-dimethylcyclohexane have, and which one holds the least strain?
  steps:
  - do: Carbons 1 and 3 are chiral centers. At most 2² = 4 stereoisomers.
    because: From carbon 1, one way round the ring reaches the other CH₃ after one CH₂ group, and the other way after three. The two ways differ.
  - do: 'cis: a mirror through carbons 2 and 5 lays carbon 1 on carbon 3. The cis isomer is meso, one compound.'
    because: Both CH₃ groups are on one face, so the two halves of the ring match.
  - do: 'trans: one CH₃ is up and one is down, and no mirror fits. There are two, (1R,3R) and (1S,3S), a pair of enantiomers.'
    because: The mirror through carbons 2 and 5 would lay an up group on a down group.
  - do: 'Strain: in the cis isomer both CH₃ groups can be equatorial, sum 0. In each trans isomer one is always axial, sum 7.3 kJ/mol.'
    because: The axial bonds of carbons 1 and 3 point the same way.
  a: "3 stereoisomers: one meso compound, cis, and two enantiomers, trans.\nThe cis isomer holds less strain, by about 7.3 kJ/mol."
  check: 'The mirror through carbons 2 and 5 also fits the chair with both CH₃ groups equatorial, so the shape that wins has the symmetry that makes the compound meso. Each CH₃ can be up or down, which makes four ways. The two with both on one face are the one cis compound, and the two with opposite faces are the trans pair: 1 + 2 = 3.'
  id: organic-chemistry/alkanes-conformations-and-chirality/example/everything-about-1-3-dimethylcyclohexane
- title: How much of one hand to add
  q: You have 10.0 g of a racemic mixture and a bottle of its pure (+) enantiomer. How many grams must you add to reach 60% ee?
  steps:
  - do: Call the added mass x. The mixture then holds 5.0 + x g of (+) and 5.0 g of (−), in all 10.0 + x g.
    because: A racemic mixture is half and half.
  - do: ee = [[(5.0 + x) − 5.0|10.0 + x]] = [[x|10.0 + x]] = 0.60.
    because: The ee is the difference of the two shares. The part from the racemic mixture cancels.
  - do: x = 6.0 + 0.60x, so 0.40x = 6.0 and x = 15.
    because: Multiply both sides by 10.0 + x, then collect x on one side.
  a: "15 g"
  check: 'Then (+) is 20 g and (−) is 5 g: 80% and 20%, and 80 − 20 = 60.'
  id: organic-chemistry/alkanes-conformations-and-chirality/example/how-much-of-one-hand-to-add
```

## Traps

```quarry-traps
- Taking the straight row of a formula for the longest chain.
- Adding branch numbers to choose a direction. The first difference decides.
- Counting one facing pair in an eclipsed shape. There are always three.
- Letting an up group become a down group when the ring flips.
- Ranking groups by total mass instead of atom by atom from the center.
- Reading R as (+) or S as (−). The label comes from a drawing and the sign from an instrument.
- Counting 2^{n} stereoisomers without looking for a meso form.
```

## Quick checks

```quarry-quick
- q: Name CH₃CH(CH₃)CH₂CH₂CH(CH₃)CH₂CH₃.
  a: "2,5-Dimethylheptane. The longest chain has 7 carbons, and 2,5 is lower than 3,6."
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/name-ch3ch-ch3-ch2ch2ch-ch3-ch2ch3
- q: Which staggered shape of butane has no steric strain?
  a: Anti, with the CH₃ groups 180° apart.
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/which-staggered-shape-of-butane-has
- q: 'Cyclopropane or cyclobutane: which holds more strain for each CH₂ group?'
  a: 'Cyclopropane: 115 ÷ 3 is about 38 kJ/mol, against about 27 for cyclobutane, 109 ÷ 4.'
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/cyclopropane-or-cyclobutane-which-holds-more
- q: In one chair the axial bond of carbon 1 points up. A group on carbon 2 is down. Axial or equatorial?
  a: Axial. Axial bonds alternate, so the one on carbon 2 points down.
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/in-one-chair-the-axial-bond
- q: "1-Bromo-3-methylcyclohexane: can both groups be equatorial in the cis or in the trans isomer?"
  a: In the cis isomer. Two steps apart, the axial bonds point the same way, so groups on one face are both axial or both equatorial.
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/1-bromo-3-methylcyclohexane-can-both-groups-be-equatorial
- q: Which ranks higher, CH₂OH or C(CH₃)₃?
  a: CH₂OH. Its list is O, H, H, and O beats the C of C, C, C at the first place.
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/which-ranks-higher-ch2oh-or-c-ch3-3
- q: A sample is 85% (S) and 15% (R). What is its ee?
  a: "70% in favor of (S), because 85 − 15 = 70."
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/a-sample-is-85-s-and
- q: Two stereoisomers have the labels (2R,3S,4R) and (2S,3R,4S). How are they related, if the ends of the molecule differ?
  a: They are enantiomers. All three labels are opposite.
  id: organic-chemistry/alkanes-conformations-and-chirality/quick/two-stereoisomers-have-the-labels-2r-3s-4r
```
