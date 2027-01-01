---
id: "0a18696e-69ea-5d20-8b71-5fe0717189f3"
slug: enantiomers-meso-and-fischer
title: Compare molecules with several chiral centers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Compare molecules with several chiral centers

## In plain words

Butane-2,3-diol, CH₃CH(OH)CH(OH)CH₃, has two chiral centers, the two carbons that hold OH. Each can be R or S, so you can write four versions: RR, SS, RS and SR. Are they four compounds? Molecules like these, joined in the same order but arranged differently in space, are **stereoisomers**. Take any two and compare them label by label. If every label differs, they are mirror images, enantiomers. If some labels differ and some match, they are not mirror images and are called **diastereomers**. There is one surprise. When the two halves of a molecule carry the same groups, as they do here, its RS version is its own mirror image, as a face is. Such a **meso compound** has chiral centers and yet is not chiral as a whole. A **Fischer projection**, a drawing of the chain as crosses, lets you see that symmetry at once.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Butane-2,3-diol, three forms
    width: 242
    height: 142
    data:
      values: []
    encoding:
      x:
        field: x
        type: quantitative
        title: side arms come toward you
        scale:
          domain:
          - -5.28
          - 5.28
      "y":
        field: "y"
        type: quantitative
        title: side arms come toward you
        scale:
          domain:
          - -3.6
          - 2.6
    layer:
    - mark: line
      data:
        values:
        - x: -3.3
          "y": 1.6
        - x: -3.3
          "y": -1.6
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -4.1
          "y": 0.65
        - x: -2.5
          "y": 0.65
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -4.1
          "y": -0.65
        - x: -2.5
          "y": -0.65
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
          "y": 1.6
        - x: 0
          "y": -1.6
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -0.8
          "y": 0.65
        - x: 0.8
          "y": 0.65
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -0.8
          "y": -0.65
        - x: 0.8
          "y": -0.65
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 3.3
          "y": 1.6
        - x: 3.3
          "y": -1.6
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 2.5
          "y": 0.65
        - x: 4.1
          "y": 0.65
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 2.5
          "y": -0.65
        - x: 4.1
          "y": -0.65
    - mark:
        type: text
        dy: 4
      data:
        values:
        - x: -3.3
          "y": 2.2
          t: CH₃
        - x: -3.3
          "y": -2.2
          t: CH₃
        - x: -4.52
          "y": 0.65
          t: HO
        - x: -2.08
          "y": 0.65
          t: H
        - x: -4.52
          "y": -0.65
          t: H
        - x: -2.08
          "y": -0.65
          t: OH
        - x: -3.3
          "y": -3.1
          t: (2R,3R)
        - x: 0
          "y": 2.2
          t: CH₃
        - x: 0
          "y": -2.2
          t: CH₃
        - x: -1.22
          "y": 0.65
          t: H
        - x: 1.22
          "y": 0.65
          t: OH
        - x: -1.22
          "y": -0.65
          t: HO
        - x: 1.22
          "y": -0.65
          t: H
        - x: 0
          "y": -3.1
          t: (2S,3S)
        - x: 3.3
          "y": 2.2
          t: CH₃
        - x: 3.3
          "y": -2.2
          t: CH₃
        - x: 2.08
          "y": 0.65
          t: HO
        - x: 4.52
          "y": 0.65
          t: H
        - x: 2.08
          "y": -0.65
          t: HO
        - x: 4.52
          "y": -0.65
          t: H
        - x: 3.3
          "y": -3.1
          t: meso (2R,3S)
      encoding:
        text:
          field: t
caption: Fischer projections of butane-2,3-diol. (2R,3R) and (2S,3S) are enantiomers, with the OH groups on opposite sides. In the meso compound, (2R,3S), both OH groups are on one side, and the upper half mirrors the lower half.
```

![Butane-2,3-diol, three forms. side arms come toward you by side arms come toward you. 9 lines make the drawing. Marked: CH₃, CH₃, HO, H, H, OH, (2R,3R), CH₃, CH₃, H, OH, HO, H, (2S,3S), CH₃, CH₃, HO, H, HO, H and meso (2R,3S).](./assets/diagrams/enantiomers-meso-and-fischer-picture-1.svg)

## Why it works

Two enantiomers have the same distances between all their atoms, so in surroundings that are not chiral they melt and dissolve alike. Two diastereomers do not: some atoms that are near in one are far apart in the other. So their melting points and solubilities usually differ, and they can often be separated by ordinary means. Chemists use this to pull a racemic mixture apart. They join both enantiomers to one pure enantiomer of a helper. The products differ at one end only, which makes them diastereomers. These are separated, and then the helper is taken off again.

## The rule

A molecule whose only source of stereoisomers is n chiral centers has at most 2^{n} of them, and fewer when there is a meso form.
All labels opposite: **enantiomers**, unless the two are one meso compound. Some opposite and some equal: **diastereomers**. All equal: the same compound. This holds for two chiral centers, and for more of them along one chain whose ends differ.
Fischer projection: side arms come toward you, upright bonds go away. A half turn in the page, 180°, keeps the molecule. A quarter turn, or lifting it off the page and turning it over, gives a drawing of the mirror image.

## How to do it

1. Check that both molecules have the same atoms joined in the same order. If not, they are not stereoisomers, and the labels cannot be compared. With one formula they are constitutional isomers.
2. Give each chiral center its R or S, and write the labels of the two molecules one under the other.
3. Compare center by center: all opposite, some opposite, or none.
4. If the labels are all opposite, look for a meso form: do the two halves carry the same groups, with R in one and S in the other? Then the two drawings are one compound.
5. To label a Fischer projection, rank the groups. If group 4 is on a side arm, read 1 to 2 to 3 and reverse the answer. If it is on the upright line, read it as drawn.

## Table

```quarry-table
head:
- Labels of two molecules
- Halves differ
- Halves carry the same groups
rows:
- - RR and SS
  - enantiomers
  - enantiomers
- - RS and SR
  - enantiomers
  - one meso compound
- - RR and RS
  - diastereomers
  - diastereomers
- - Stereoisomers in all
  - "4"
  - "3"
```

## Worked example

```quarry-example
title: Every stereoisomer of hexane-3,4-diol
q: Hexane-3,4-diol is CH₃CH₂CH(OH)CH(OH)CH₂CH₃. How many stereoisomers does it have, and how are they related?
steps:
- do: 'Carbons 3 and 4 are chiral centers. The most there can be is 2² = 4: RR, SS, RS, SR.'
  because: Each holds OH, H, CH₂CH₃ and the other half of the molecule.
- do: RS and SR are one compound, and it is meso.
  because: The halves carry the same groups. Read RS from the other end of the chain and it says SR, which is also its mirror image. So the molecule is its own mirror image.
- do: RR and SS are enantiomers.
  because: Every label differs, and reading from the other end does not turn RR into SS.
- do: The meso compound is a diastereomer of both RR and SS.
  because: One label matches and one differs.
a: "3 stereoisomers: a pair of enantiomers, (3R,4R) and (3S,4S), and one meso compound, (3R,4S)"
check: 'Draw Fischer projections. Both OH on the same side: a mirror line fits between carbons 3 and 4, one compound. OH groups on opposite sides: no mirror line, and two drawings, left over right and right over left. 1 + 2 = 3.'
id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/example
```

## The trap

Turning a Fischer projection by a quarter turn. The side arms point toward you and the upright bonds away, so a quarter turn trades near for far. For one center the drawing then shows the mirror image. Turn it by 180°, or leave it.

## Other ways to see it

```quarry-ways
- label: As two light switches
  text: 'Each chiral center is a switch with two settings, R and S. Turn every switch over and you have the mirror image: the enantiomer, or the same compound again if it is meso. With two switches, turn over one and leave the other, and you have a diastereomer. With n switches there are 2 · 2 · 2 and so on, n times, settings, and not every setting has to be a different compound.'
- label: As a person seen from the front
  text: In a drawing of a person seen from the front, the left half and the right half are mirror images of each other, so the whole looks the same in a mirror. Meso butane-2,3-diol is built like that. One half is R, the other half is S, and the whole matches its own mirror image, so it cannot turn the light.
- label: As arms and a spine
  text: 'In each cross of a Fischer projection the side arms reach out toward you and the upright line leans away. Think of someone about to hug you: arms forward, spine back.'
```

## Common mistakes

```quarry-counter
- wrong: A molecule with chiral centers is always chiral.
  why: In a meso compound one half is the mirror image of the other, so the whole matches its own mirror image.
  right: (2R,3S)-Butane-2,3-diol has two chiral centers, is not chiral, and does not turn polarized light.
- wrong: cis- and trans-1,3-Dimethylcyclohexane are enantiomers, because they differ only in space.
  why: The mirror image of a cis ring is a cis ring. Both groups stay on one face together.
  right: They are diastereomers, with different boiling points.
```

## Tips

- Before you write 2^{n}, compare the two ends of the molecule. Different ends: no meso form. Equal ends: look for one.
- A meso form can hide in a twisted drawing. Turn one half until the equal groups stand side by side, and the mirror line appears.
- In a Fischer projection the longest carbon chain runs from top to bottom, with carbon 1 at the top.

## Reminders

```quarry-remind
- skill: Tell R from S at a chiral center
  text: Rank the four groups, point number 4 away from you, and read 1 to 2 to 3. Each center gets one label, and two molecules can then be compared label by label.
- skill: Read a mixture from the light it turns
  text: Enantiomers turn polarized light by equal angles in opposite directions.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: compare labels'
  q: How is (2R,3R)-2-chloro-3-methylpentane related to (2S,3S) and to (2R,3S)?
  steps:
  - do: '(2R,3R) and (2S,3S): both labels differ, so they are enantiomers.'
    because: The mirror image turns every R into S. The halves are not alike, so no meso form can interfere.
  - do: '(2R,3R) and (2R,3S): carbon 2 matches and carbon 3 differs, so they are diastereomers.'
    because: A mirror would have changed both.
  a: |-
    (2S,3S): enantiomer
    (2R,3S): diastereomer
  check: 'Reflect (2R,3R): every center turns over, which gives (2S,3S) and not (2R,3S). So the first is the enantiomer and the second is not.'
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/ladder/rung-1-compare-labels
- title: 'Rung 2: read a Fischer projection'
  q: A Fischer projection has COOH at the top, CH₃ at the bottom, NH₂ on the left arm and H on the right arm. Is the center R or S?
  steps:
  - do: 'Ranks: NH₂ 1, COOH 2, CH₃ 3, H 4.'
    because: N beats C. Of the two carbons, O, O, O beats H, H, H.
  - do: 'Left, top, bottom: clockwise as drawn.'
    because: From the left over the top and on around to the bottom runs with the clock.
  - do: 'Reverse it: S.'
    because: H is on a side arm, and side arms come toward you.
  a: S
  check: Swap NH₂ and H. Then right, top, bottom runs counterclockwise, which reverses to R. One swap gives the mirror image, so the first drawing is S.
  visual:
    kind: vega_lite
    params:
      spec:
        title: A Fischer projection
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: side arms come toward you
            scale:
              domain:
              - -2.9
              - 2.9
          "y":
            field: "y"
            type: quantitative
            title: side arms come toward you
            scale:
              domain:
              - -1.7
              - 1.7
        layer:
        - mark: line
          data:
            values:
            - x: 0
              "y": 0.95
            - x: 0
              "y": -0.95
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.8
              "y": 0
            - x: 0.8
              "y": 0
        - mark:
            type: text
            dy: 4
          data:
            values:
            - x: 0
              "y": 1.32
              t: COOH
            - x: 0
              "y": -1.32
              t: CH₃
            - x: -1.22
              "y": 0
              t: H₂N
            - x: 1.22
              "y": 0
              t: H
          encoding:
            text:
              field: t
    caption: A Fischer projection with COOH at the top, CH₃ at the bottom, NH₂ on the left arm and H on the right arm. The carbon itself sits where the lines cross.
    given: true
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/ladder/rung-2-read-a-fischer-projection
- title: 'Rung 3: find the mirror line'
  q: In a Fischer projection of butane-2,3-diol both OH groups are on the left. Label the two centers and say whether the molecule is chiral.
  steps:
  - do: 'Carbon 2, the upper one: OH 1, carbon 3 is 2, CH₃ is 3, H is 4. Left, bottom, top runs counterclockwise. H is on an arm, so reverse: R.'
    because: Carbon 3 lists O, C, H and beats CH₃ with H, H, H.
  - do: 'Carbon 3, the lower one: OH 1, carbon 2 is 2, CH₃ is 3. Left, top, bottom runs clockwise. Reverse: S.'
    because: Seen from carbon 3, the other half of the molecule lies above.
  - do: A mirror line between carbons 2 and 3 lays the upper half on the lower half.
    because: Both halves have OH on the left, H on the right and CH₃ at the end.
  a: (2R,3S), a meso compound, not chiral
  check: Equal groups and opposite labels in the two halves are the sign of a meso compound, and the mirror line shows the same thing.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Meso butane-2,3-diol
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: side arms come toward you
            scale:
              domain:
              - -4.26
              - 4.26
          "y":
            field: "y"
            type: quantitative
            title: side arms come toward you
            scale:
              domain:
              - -2.5
              - 2.5
        layer:
        - mark: line
          data:
            values:
            - x: 0
              "y": 1.6
            - x: 0
              "y": -1.6
        - mark: text
          data:
            values: []
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: -2
              "y": 0
            - x: 2
              "y": 0
        - mark: line
          data:
            values:
            - x: -0.7
              "y": 0.8
            - x: 0.7
              "y": 0.8
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.7
              "y": -0.8
            - x: 0.7
              "y": -0.8
        - mark:
            type: text
            dy: 4
          data:
            values:
            - x: 0
              "y": 2.1
              t: CH₃
            - x: 0
              "y": -2.1
              t: CH₃
            - x: -1.12
              "y": 0.8
              t: HO
            - x: 1.12
              "y": 0.8
              t: H
            - x: -1.12
              "y": -0.8
              t: HO
            - x: 1.12
              "y": -0.8
              t: H
            - x: 2.6
              "y": 0
              t: mirror
          encoding:
            text:
              field: t
    caption: Butane-2,3-diol with both OH groups on the left. The dotted mirror line between carbons 2 and 3 lays one half on the other.
    given: false
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/ladder/rung-3-find-the-mirror-line
- title: 'Rung 4: three chiral centers'
  q: "2,3,4-Trichlorohexane is CH₃CHClCHClCHClCH₂CH₃. How many stereoisomers does it have? For any one of them, how many of the others are diastereomers?"
  steps:
  - do: 'Carbons 2, 3 and 4 are chiral centers: 2³ = 8 stereoisomers.'
    because: Each holds Cl, H and two different carbon groups.
  - do: No meso form takes any away.
    because: One end is CH₃ and the other is CH₂CH₃, so the two halves can never match.
  - do: Take one of the 8. One of the others is its enantiomer. 8 − 1 − 1 = 6 are diastereomers.
    because: Only the version with all three labels opposite is the mirror image.
  a: "8 stereoisomers, in 4 pairs of enantiomers. Each has 6 diastereomers."
  check: 'Count by labels that differ from yours: exactly one differs in 3 ways, exactly two in 3 ways, all three in 1 way. 3 + 3 = 6 diastereomers and 1 enantiomer.'
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/ladder/rung-4-three-chiral-centers
```

## Flash cards

```quarry-flash
- q: Two stereoisomers differ in some labels and agree in others. What are they?
  a: Diastereomers. They are not mirror images, and their properties usually differ.
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/flash/two-stereoisomers-differ-in-some-labels
- q: What makes a compound meso?
  a: It has chiral centers and still matches its own mirror image, most often because one half mirrors the other.
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/flash/what-makes-a-compound-meso
- q: In a Fischer projection, which bonds come toward you?
  a: The side arms. The upright bonds go away from you.
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/flash/in-a-fischer-projection-which-bonds
- q: At most how many stereoisomers can four chiral centers give, when nothing else in the molecule adds any?
  a: "16, because 2 · 2 · 2 · 2 = 16."
  id: organic-chemistry/alkanes-conformations-and-chirality/enantiomers-meso-and-fischer/flash/at-most-how-many-stereoisomers-do
```
