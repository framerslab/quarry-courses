---
id: "7bc6666b-0b4f-51a4-9a41-2d4db8435204"
slug: chirality-and-rs-assignment
title: Tell R from S at a chiral center
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Tell R from S at a chiral center

## In plain words

Your two hands hold the same 27 bones in matching places (8 carpals, 5 metacarpals and 14 phalanges each), yet a right glove does not fit a left hand. Each hand is the mirror image of the other, and no turning makes them the same. Something that cannot be laid on its own mirror image so that every part matches is **chiral**, from the Greek word for hand. Molecules can be chiral too. The usual cause is one carbon joined to four different groups, which is called a **chiral center**, or stereocenter. Its four groups can be arranged in two ways, one the mirror image of the other. Chemists label the two ways **R** and **S**, by a procedure that anyone can repeat from a drawing.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Two mirror images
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
          - -4.2
          - 4.2
      "y":
        field: "y"
        type: quantitative
        title: 'wedge: near, dashed: far'
        scale:
          domain:
          - -2.46
          - 2.46
    layer:
    - mark: line
      data:
        values:
        - x: -2.1
          "y": -0.1
        - x: -3.1
          "y": -0.7
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: -2.1
          "y": -0.1
        - x: -1.68
          "y": 0.95
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 0
          "y": -1.9
        - x: 0
          "y": 1.9
    - mark: line
      data:
        values:
        - x: -2.1
          "y": -0.1
        - x: -1.1
          "y": -0.7
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 2.1
          "y": -0.1
        - x: 1.68
          "y": 0.95
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -2.1
          "y": -0.1
        - x: -2.64
          "y": 0.9
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -2.1
          "y": -0.1
        - x: -2.4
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
        - x: -2.64
          "y": 0.9
        - x: -2.4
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
        - x: 2.1
          "y": -0.1
        - x: 3.1
          "y": -0.7
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 2.1
          "y": -0.1
        - x: 1.1
          "y": -0.7
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 2.1
          "y": -0.1
        - x: 2.4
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
        - x: 2.1
          "y": -0.1
        - x: 2.64
          "y": 0.9
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 2.4
          "y": 1
        - x: 2.64
          "y": 0.9
    - mark: text
      data:
        values:
        - x: -3.42
          "y": -1.25
          t: CH₃
        - x: -0.78
          "y": -1.25
          t: CH₂OH
        - x: -2.65
          "y": 0.95
          t: Cl
        - x: -1.55
          "y": 0.95
          t: H
        - x: 3.42
          "y": -1.25
          t: CH₃
        - x: 0.78
          "y": -1.25
          t: CH₂OH
        - x: 2.65
          "y": 0.95
          t: Cl
        - x: 1.55
          "y": 0.95
          t: H
      encoding:
        text:
          field: t
caption: The two arrangements of 2-chloropropan-1-ol at carbon 2, on either side of a dotted mirror line. Each holds CH₃, CH₂OH, Cl on a wedge and H on a dash. No turning makes one match the other. The left one is R and the right one is S.
```

![Two mirror images. wedge: near, dashed: far by wedge: near, dashed: far. 13 lines make the drawing. Marked: CH₃, CH₂OH, Cl, H, CH₃, CH₂OH, Cl and H.](./assets/diagrams/chirality-and-rs-assignment-picture-1.svg)

## Why it works

Why four different groups? Suppose two of them are the same. Then a mirror can stand through the carbon and the other two groups, with the twins on either side of it, and the mirror image of that carbon's arrangement is the arrangement itself. Such a carbon is not a chiral center, whatever the rest of the molecule holds. Four different groups leave no place for such a mirror. The labels need a ranking that does not depend on who draws, so the rules use the atomic number, one fixed whole number for each element. They need a fixed point of view too, so group 4 always points away from you. R and S come from Latin rectus, right, and sinister, left.

## The rule

**Cahn-Ingold-Prelog ranking**, highest first:
1. Compare the atoms joined directly to the center. The higher atomic number ranks higher.
2. If two are equal, list the other atoms on each, three for a carbon, highest first, and compare the lists place by place. The first difference decides. If there is none, go one atom further out, along the higher branch first.
3. An atom at the end of a double bond is listed twice, at the end of a triple bond three times. A path round a ring ends where it comes back to an atom it has passed: list that atom once more, with nothing beyond it.
Two isotopes, such as H and deuterium (heavy hydrogen), have one atomic number. Only when atomic numbers tie all the way out does the heavier one rank higher.
**Label**: with group 4 pointing away from you, 1 to 2 to 3 clockwise is R, counterclockwise is S.

## How to do it

1. Find a carbon with four different groups. In a ring, treat the two directions around the ring as two groups and compare them.
2. Rank the four groups 1 to 4.
3. Look where group 4 points. On a dash: read 1 to 2 to 3 as drawn.
4. On a wedge: read 1 to 2 to 3 as drawn, then reverse the answer, because you are looking from the wrong side.
5. On a plain line: swap group 4 with the group on the dash, read, then reverse the answer, because one swap makes the mirror image.
6. Clockwise is R. Counterclockwise is S.

## Table

```quarry-table
head:
- Group, lowest rank first
- Atoms on its first carbon
rows:
- - CH₃
  - H, H, H
- - CH₂CH₃
  - C, H, H
- - CH(CH₃)₂
  - C, C, H
- - C(CH₃)₃
  - C, C, C
- - CH₂OH
  - O, H, H
- - CHO, an aldehyde
  - O, O, H
- - COOH, an acid
  - O, O, O
- - CH₂Cl
  - Cl, H, H
```

## Worked example

```quarry-example
title: One center from start to label
q: 'The picture shows carbon 2 of 2-chloropropan-1-ol: CH₃ at the lower left and CH₂OH at the lower right on plain lines, Cl on a wedge, H on a dash. Is it R or S?'
steps:
- do: The four groups are Cl, CH₂OH, CH₃ and H. All are different.
  because: Only then is the carbon a chiral center.
- do: 'Direct atoms: Cl 17, C 6, C 6, H 1. So Cl is 1 and H is 4.'
  because: The higher atomic number ranks higher.
- do: 'Break the tie: CH₂OH has O, H, H and CH₃ has H, H, H. So CH₂OH is 2 and CH₃ is 3.'
  because: At the first place, O beats H.
- do: 'H is on the dash, so read as drawn: Cl at the top, CH₂OH at the lower right, CH₃ at the lower left. That runs clockwise.'
  because: With group 4 behind the page you are already looking from the right side.
a: R
check: Use the thumb. Point your right thumb away from you, into the page, the way H points. Your fingers curl clockwise as you see them, from Cl to CH₂OH to CH₃. Right hand, so R.
visual:
  kind: vega_lite
  params:
    spec:
      title: "2-Chloropropan-1-ol, carbon 2"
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
            t: CH₃
          - x: 1.32
            "y": -1.02
            t: CH₂OH
          - x: -0.55
            "y": 1.18
            t: Cl
          - x: 0.55
            "y": 1.18
            t: H
        encoding:
          text:
            field: t
  caption: Carbon 2 of 2-chloropropan-1-ol. CH₃ and CH₂OH lie in the page, Cl is on a wedge toward you, and H is on a dash behind the page.
  given: true
id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/example
```

## The trap

Reading the direction while group 4 points at you and forgetting to reverse it. The same arrow runs clockwise from the front and counterclockwise from the back, like the hands of a clock seen through a glass wall.

## Other ways to see it

```quarry-ways
- label: With your thumb
  text: Point a thumb the way the group of rank 4 points, away from the center. Curl your fingers. If the fingers of your right hand run from 1 to 2 to 3, the center is R. If you need your left hand for that, it is S. This works however the drawing is turned.
- label: As a steering wheel
  text: Let the bond to group 4 be the steering column, running away from you into the dashboard. Groups 1, 2 and 3 sit on the rim. Going from 1 to 2 to 3, do you steer right or left? Right is R. Left is S.
- label: By counting swaps
  text: Trade any two groups on a chiral center and you have its mirror image. Trade another two and you are back. So one swap turns R into S, and two swaps change nothing. You can always swap group 4 to the back, read the label, and reverse it.
```

## Common mistakes

```quarry-counter
- wrong: CH₂CH₂Br outranks OH because it is heavier.
  why: The comparison starts at the atom joined to the center and stops at the first difference. Here that is C against O.
  right: OH outranks CH₂CH₂Br, because 8 is higher than 6.
- wrong: Carbon 1 of methylcyclohexane is a chiral center, because it holds CH₃, H and two ring carbons.
  why: Going round the ring clockwise and counterclockwise you meet the same atoms in the same order. Those two groups are the same.
  right: A ring carbon is a chiral center only if the two ways round the ring differ, as at carbon 3 of 3-methylcyclohexene.
```

## Tips

- Look for carbons that hold no more than one H. CH₂ and CH₃ can never be chiral centers.
- Turn your steering wheel to the right for R.
- Write the ranks 1 to 4 on the drawing before you look at any direction, and draw the arrow from 1 to 2 to 3 without passing through 4.

## Reminders

```quarry-remind
- skill: Atomic numbers you will rank by
  text: H 1, C 6, N 7, O 8, F 9, P 15, S 16, Cl 17, Br 35, I 53.
- skill: Draw a cyclohexane chair and flip it
  text: A ring flip leaves every group on its own face, so a chiral center in a ring keeps its R or S label through the flip.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: is there a chiral center'
  q: Which has a chiral center, 3-methylpentane or 3-methylhexane?
  steps:
  - do: "3-Methylpentane, carbon 3: CH₂CH₃, CH₂CH₃, CH₃, H. Two groups are the same."
    because: Carbon 3 is in the middle of five, so both arms are ethyl.
  - do: "3-Methylhexane, carbon 3: CH₂CH₃, CH₂CH₂CH₃, CH₃, H. All four differ."
    because: One arm is ethyl and the other is propyl.
  a: "3-Methylhexane, at carbon 3"
  check: 'No other carbon of either molecule can qualify: each of them holds at least two H atoms. On carbon 3 of 3-methylhexane count the carbons of the arms: 2, 3, 1 and none, all different.'
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/ladder/rung-1-is-there-a-chiral-center
- title: 'Rung 2: a ranking with ties'
  q: 'Rank these four groups on one carbon: CHO, CH₂Cl, OCH₃, CH₃.'
  steps:
  - do: OCH₃ is 1.
    because: Its direct atom is O, 8. The other three start with C, 6.
  - do: 'Lists on the three carbons: CH₂Cl has Cl, H, H. CHO has O, O, H. CH₃ has H, H, H.'
    because: In CHO the C=O bond counts O twice.
  - do: CH₂Cl is 2, CHO is 3, CH₃ is 4.
    because: 'The first place decides: Cl 17, then O 8, then H 1. The second O of CHO is never reached.'
  a: OCH₃, then CH₂Cl, then CHO, then CH₃
  check: 'Read the first differences once more: O above C at the center, then Cl above O above H at the first place of the three lists. Do not add up a list. The rule compares places, not sums.'
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/ladder/rung-2-a-ranking-with-ties
- title: 'Rung 3: group 4 comes toward you'
  q: Carbon 1 of 1-bromo-1-chloropropane has Br at the lower left and Cl at the lower right on plain lines, H on a wedge and CH₂CH₃ on a dash. Is it R or S?
  steps:
  - do: 'Ranks: Br 1, Cl 2, CH₂CH₃ 3, H 4.'
    because: Atomic numbers 35, 17, 6 and 1.
  - do: 'As drawn, from lower left to lower right to the top: counterclockwise.'
    because: Along the bottom from left to right, then up, runs against the clock.
  - do: 'Reverse it: clockwise, so R.'
    because: H is on the wedge, so you are looking from the side of group 4.
  a: R
  check: Swap H and CH₂CH₃. H is now on the dash, and the reading, lower left to lower right to top, is counterclockwise, S. One swap makes the mirror image, so the drawing you were given is R.
  visual:
    kind: vega_lite
    params:
      spec:
        title: "1-Bromo-1-chloropropane, C1"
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
              t: Br
            - x: 1.32
              "y": -1.02
              t: Cl
            - x: -0.55
              "y": 1.18
              t: H
            - x: 0.55
              "y": 1.18
              t: CH₂CH₃
          encoding:
            text:
              field: t
    caption: Carbon 1 of 1-bromo-1-chloropropane. Br and Cl lie in the page, H is on a wedge toward you, and CH₂CH₃ is on a dash behind the page.
    given: true
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/ladder/rung-3-group-4-comes-toward-you
- title: 'Rung 4: group 4 lies in the page'
  q: Carbon 2 of butan-2-amine has H at the lower left and NH₂ at the lower right on plain lines, CH₂CH₃ on a wedge and CH₃ on a dash. Is it R or S?
  steps:
  - do: 'Ranks: NH₂ 1, CH₂CH₃ 2, CH₃ 3, H 4.'
    because: N is 7. The two carbons tie, and C, H, H beats H, H, H.
  - do: Swap H with CH₃, the group on the dash. Now H is behind the page and CH₃ is at the lower left.
    because: The label is read with group 4 pointing away.
  - do: 'Read the swapped drawing: lower right, top, lower left. That is counterclockwise, S.'
    because: From the right over the top to the left runs against the clock.
  - do: 'Reverse it: the drawing you were given is R.'
    because: One swap made the mirror image.
  a: R
  check: 'Swap a different pair afterward, NH₂ and CH₂CH₃, and read again: top, lower right, lower left is clockwise, R. Two swaps leave the label as it was at the start, so R stands.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Butan-2-amine, carbon 2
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
              t: H
            - x: 1.32
              "y": -1.02
              t: NH₂
            - x: -0.55
              "y": 1.18
              t: CH₂CH₃
            - x: 0.55
              "y": 1.18
              t: CH₃
          encoding:
            text:
              field: t
    caption: Carbon 2 of butan-2-amine. H and NH₂ lie in the page, CH₂CH₃ is on a wedge toward you, and CH₃ is on a dash behind the page.
    given: true
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/ladder/rung-4-group-4-lies-in-the-page
```

## Flash cards

```quarry-flash
- q: What makes a carbon a chiral center?
  a: It is joined to four different groups.
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/flash/what-makes-a-carbon-a-chiral
- q: Which ranks higher, CHO or CH₂OH, and why?
  a: CHO. Its carbon lists O, O, H because the double bond counts twice, and CH₂OH lists O, H, H.
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/flash/which-ranks-higher-cho-or-ch2oh
- q: Group 4 is on a wedge and 1 to 2 to 3 looks clockwise. Which label?
  a: S. You are looking from the side of group 4, so reverse the reading.
  id: organic-chemistry/alkanes-conformations-and-chirality/chirality-and-rs-assignment/flash/group-4-is-on-a-wedge
```
