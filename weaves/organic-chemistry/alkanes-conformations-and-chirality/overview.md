---
id: "8a9989e3-8b1b-5ee9-8683-b34f15bd9234"
slug: overview
title: Alkanes, chairs, and chirality
version: "1.0.0"
contentType: reference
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
  lessons:
  - iupac-naming-and-newmans
  - strain-in-a-twisting-chain
  - ring-strain-in-small-rings
  - cyclohexane-chairs-and-flips
  - substituents-on-a-chair
  - chirality-and-rs-assignment
  - optical-rotation-and-mixtures
  - enantiomers-meso-and-fischer
---

# Alkanes, chairs, and chirality

## The story

Paper is flat and molecules are not. This unit treats them as solid objects that twist. It opens with the name of an alkane and the view down one of its bonds, then counts what a twist costs and what it costs to close a ring. Two lessons follow on cyclohexane: how its ring folds into a chair, and which chair wins when the ring carries groups. The last three are about handedness: carbons with four different groups and their labels R and S, the way such molecules turn polarized light, and how to compare molecules that have several of these carbons.

## In picture-book words

```quarry-eli5
text: |-
  Picture a toy snake made of short sticks joined by swivels. You can twist it at every swivel without breaking it. In some positions the little arms on two neighboring joints stand in each other's gaps, and it rests there. In others they line up and crowd, and it springs back. Chains of carbon atoms do the same.

  Now close six sticks into a loop. Force it flat on the table and it strains. Let go, and one end pops up and the other dips down, like a lounge chair. Rings of six carbons take that shape.

  Last, take one joint with four arms, each a different color, and build a second one as its mirror image. Turn them as you like: the colors never line up on both. They are a left hand and a right hand. Many molecules come in such pairs, and your nose and your body can tell the two apart.
visual:
  kind: vega_lite
  params:
    spec:
      title: Cyclohexane from the side
      width: 242
      height: 142
      data:
        values: []
      encoding:
        x:
          field: x
          type: quantitative
          title: distance (Å)
          scale:
            domain:
            - -2.6
            - 2.6
        "y":
          field: "y"
          type: quantitative
          title: distance (Å)
          scale:
            domain:
            - -1.53
            - 1.53
      layer:
      - mark: line
        data:
          values:
          - x: 1.42
            "y": 0.32
          - x: 0.49
            "y": 0.18
      - mark: text
        data:
          values: []
      - mark: text
        data:
          values: []
      - mark: line
        data:
          values:
          - x: 0.49
            "y": 0.18
          - x: -0.93
            "y": 0.58
      - mark: text
        data:
          values: []
      - mark: text
        data:
          values: []
      - mark: line
        data:
          values:
          - x: -0.93
            "y": 0.58
          - x: -1.42
            "y": -0.32
      - mark: text
        data:
          values: []
      - mark: text
        data:
          values: []
      - mark: line
        data:
          values:
          - x: -1.42
            "y": -0.32
          - x: -0.49
            "y": -0.18
      - mark: text
        data:
          values: []
      - mark: text
        data:
          values: []
      - mark: line
        data:
          values:
          - x: -0.49
            "y": -0.18
          - x: 0.93
            "y": -0.58
      - mark: text
        data:
          values: []
      - mark: text
        data:
          values: []
      - mark: line
        data:
          values:
          - x: 0.93
            "y": -0.58
          - x: 1.42
            "y": 0.32
      - mark: text
        data:
          values:
          - x: 1.62
            "y": 0.36
            t: "1"
          - x: 0.56
            "y": -0.27
            t: "2"
          - x: -1.06
            "y": 0.62
            t: "3"
          - x: -1.62
            "y": -0.76
            t: "4"
          - x: -0.56
            "y": -0.14
            t: "5"
          - x: 1.06
            "y": -1.03
            t: "6"
        encoding:
          text:
            field: t
  caption: 'The ring of cyclohexane from the side, with its six carbons numbered. It is folded like a lounge chair: one end up, the other end down. Distances are in ångströms, Å.'
```

## The plan

```quarry-plan
know:
- The parent is the longest carbon chain, numbered from the end that gives the lower number at the first difference.
- Staggered is low and eclipsed is high. Anti is 180°, gauche is 60°.
- A ring flip exchanges axial and equatorial and keeps up and down.
- 'Rank by atomic number, point group 4 away from you, read 1 to 2 to 3: clockwise is R, counterclockwise is S.'
- 'All labels opposite: enantiomers, unless the halves mirror each other with R in one and S in the other, which is one meso compound. One of two opposite: diastereomers.'
rebuild:
- Butane's strain in each staggered and eclipsed shape. Rebuild it by listing the pairs that face each other, or that stand 60° apart, and adding their costs.
- Which 1,2, 1,3 and 1,4 rings can have both groups equatorial. Rebuild it from axial bonds that alternate up and down.
- The shares of two enantiomers from the ee. Rebuild them by splitting what is not in excess into two equal halves.
sheet:
- 'Costs in kJ/mol. Facing: H and H 4.0, H and CH₃ 6.0, CH₃ and CH₃ 11. At 60°: CH₃ and CH₃ 3.8.'
- 'A-values in kJ/mol: Cl 2.1, CH₃ 7.3, CH₂CH₃ 7.5, isopropyl 9.2, tert-butyl 20.5.'
- Ratio of two shapes at 25 °C = e^{gap/2.48}, with the gap in kJ/mol.
- '[α] = [[α|l · c]], with l in dm and c in g/mL.'
- At most 2^{n} stereoisomers from n chiral centers, when nothing else in the molecule adds any.
devices:
- 'Gauche is French for awkward: elbow to elbow.'
- Axial like an axis, equatorial like the equator.
- Steer right for R.
- 'Fischer: arms forward, spine back.'
```

## Refreshers

```quarry-refresh
id: organic-chemistry/alkanes-conformations-and-chirality/refresh/tetrahedral-wedges-and-dashes
title: Read wedges and dashes
plain: A carbon with four single bonds points them at the corners of a tetrahedron, a pyramid with a triangle for its base. The bonds are about 109.5° apart. Paper is flat, so chemists use three kinds of line. A plain line lies in the page. A solid wedge comes out toward you. A dashed line goes away behind the page.
why: Two molecules can differ only in which group is near you and which is far. Drawn with plain lines alone, they would look the same.
steps:
- 'The problem: a carbon has CH₃ and CH₂OH on plain lines, Cl on a wedge and H on a dash. Where is each group?'
- The plain lines put CH₃ and CH₂OH in the page.
- The wedge puts Cl in front of the page.
- The dash puts H behind the page.
- 'Check: two in the page, one in front and one behind make four bonds, which is all that carbon has.'
tryit:
- q: A flat ring has a CH₃ on a wedge at one carbon and a CH₃ on a dash at the next. Are they on the same face of the ring?
  a: No. The wedge is on the face toward you, and the dash is on the far face. Chemists call that trans. Two on the same face are cis.
  id: organic-chemistry/alkanes-conformations-and-chirality/refresh/tetrahedral-wedges-and-dashes/try/a-flat-ring-has-a-ch3
- q: You turn a drawing over like a pancake. What does a wedge become?
  a: A dash, because the side that faced you now faces away.
  id: organic-chemistry/alkanes-conformations-and-chirality/refresh/tetrahedral-wedges-and-dashes/try/you-turn-a-drawing-over-like
counter:
- wrong: A wedge is a stronger bond than a plain line.
  why: The three kinds of line show direction only. All of them are ordinary single bonds.
  right: 'Wedge: toward you. Dash: away from you. Plain: in the page.'
tips:
- In a careful drawing the two plain lines are neighbors, and the wedge and the dash are on the other side of the carbon.
visual:
  kind: vega_lite
  params:
    spec:
      title: Four bonds of one carbon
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
            t: "1"
          - x: 1.32
            "y": -1.02
            t: "2"
          - x: -0.55
            "y": 1.18
            t: "3"
          - x: 0.55
            "y": 1.18
            t: "4"
        encoding:
          text:
            field: t
  caption: Four bonds of one carbon. Bonds 1 and 2 are plain lines and lie in the page. Bond 3 is a wedge, drawn here in outline, and comes toward you. Bond 4 is dashed and goes behind the page. The numbers on the edges only mark the grid.
```

```quarry-refresh
id: organic-chemistry/alkanes-conformations-and-chirality/refresh/counting-atomic-numbers-for-priority
title: Atomic numbers you will rank by
plain: 'The atomic number of an element is the number of protons in its nucleus, and it is the element''s place in the periodic table. Ten of them cover almost every molecule in this unit: H 1, C 6, N 7, O 8, F 9, P 15, S 16, Cl 17, Br 35, I 53.'
why: A ranking that everyone must agree on needs a number that does not depend on the drawing. Every atom of an element has the same atomic number, so it serves.
steps:
- 'The problem: put S, N, Cl and C in order, highest atomic number first.'
- 'Write the numbers: S 16, N 7, Cl 17, C 6.'
- 'Sort them: 17, 16, 7, 6.'
- 'Read off the elements: Cl, S, N, C.'
- 'Check with the table: Cl stands right after S in the third row, and N right after C in the second.'
tryit:
- q: Which has the higher atomic number, O or P?
  a: P, 15 against 8. A lower row of the table beats a higher one.
  id: organic-chemistry/alkanes-conformations-and-chirality/refresh/counting-atomic-numbers-for-priority/try/which-has-the-higher-atomic-number
- q: Put F, I and Br in order, highest first.
  a: I 53, Br 35, F 9.
  id: organic-chemistry/alkanes-conformations-and-chirality/refresh/counting-atomic-numbers-for-priority/try/put-f-i-and-br-in
counter:
- wrong: O ranks above S because oxygen pulls harder on electrons.
  why: The ranking looks at the atomic number and at nothing else.
  right: S, 16, ranks above O, 8.
tips:
- Lower row first. Inside a row, further right is higher.
visual:
  kind: value_rows
  params:
    headings:
    - Row of table
    - Highest first
    rows:
    - - fifth
      - I 53
    - - fourth
      - Br 35
    - - third
      - Cl 17 S 16 P 15
    - - second
      - F 9 O 8 N 7 C 6
    focus: []
  caption: The atomic numbers in ranking order, from the fifth row of the periodic table up to the second. Hydrogen, 1, comes after all of them.
```

```quarry-refresh
title: From an energy gap to a share of molecules
plain: 'When molecules switch back and forth between two shapes and the mixture has settled, more of them have the shape with the lower energy. The gap, taken as free energy for one mole, fixes the ratio: ratio = e^{gap/RT}, where RT is 2.48 kJ/mol at 25 °C. No gap gives a ratio of 1, half and half. A gap of 20 kJ/mol gives a ratio of about 3,200. The ratio compares one shape with one shape. If two shapes share an energy, each has its own share.'
why: This is the rule ΔG° = −RT ln K from general chemistry, solved for K. With R = 8.314 J/(mol·K) and T = 298.15 K, RT is 2,479 J/mol. The gap stands in an exponent, so a small gap already moves the ratio a long way.
steps:
- 'The problem: shape B lies 5.0 kJ/mol above shape A at 25 °C. What share of the molecules has shape A?'
- 'Divide the gap by RT: 5.0 ÷ 2.48 = 2.02.'
- 'Take e to that power: e^{2.02} = 7.5. So there are 7.5 molecules of A for each one of B.'
- 'Turn the ratio into a share: [[7.5|7.5 + 1]] = 0.88, or 88%.'
- 'Check: B has [[1|8.5]] = 0.12, or 12%, and 88 + 12 = 100.'
tryit:
- q: Two shapes have the same energy. What share does each have?
  a: "50%. The gap is 0, e^{0} = 1, and [[1|1 + 1]] = 0.50."
  id: organic-chemistry/alkanes-conformations-and-chirality/refresh/from-an-energy-gap-to-a-share-of-molecules/try/two-shapes-have-the-same-energy
- q: The gap is 10.0 kJ/mol. What share has the lower shape at 25 °C?
  a: About 98%. 10.0 ÷ 2.48 = 4.03, e^{4.03} = 56, and 56 ÷ 57 = 0.98.
  id: organic-chemistry/alkanes-conformations-and-chirality/refresh/from-an-energy-gap-to-a-share-of-molecules/try/the-gap-is-10-0-kj-mol-what
counter:
- wrong: Twice the gap gives twice the ratio.
  why: The gap is in the exponent, so doubling it squares the ratio.
  right: "5.0 kJ/mol gives 7.5, and 10.0 kJ/mol gives 7.5 · 7.5, about 56."
tips:
- At 25 °C each 5.7 kJ/mol multiplies the ratio by 10.
visual:
  kind: vega_lite
  params:
    spec:
      title: Share of the lower shape (%)
      data:
        values:
        - g: 0
          p: 50
        - g: 0.5
          p: 55
        - g: 1
          p: 60
        - g: 1.5
          p: 64.7
        - g: 2
          p: 69.1
        - g: 2.5
          p: 73.3
        - g: 3
          p: 77
        - g: 3.5
          p: 80.4
        - g: 4
          p: 83.4
        - g: 4.5
          p: 86
        - g: 5
          p: 88.3
        - g: 5.5
          p: 90.2
        - g: 6
          p: 91.8
        - g: 6.5
          p: 93.2
        - g: 7
          p: 94.4
        - g: 7.5
          p: 95.4
        - g: 8
          p: 96.2
        - g: 8.5
          p: 96.9
        - g: 9
          p: 97.4
        - g: 9.5
          p: 97.9
        - g: 10
          p: 98.3
        - g: 10.5
          p: 98.6
        - g: 11
          p: 98.8
        - g: 11.5
          p: 99
        - g: 12
          p: 99.2
        - g: 12.5
          p: 99.4
        - g: 13
          p: 99.5
        - g: 13.5
          p: 99.6
        - g: 14
          p: 99.6
        - g: 14.5
          p: 99.7
        - g: 15
          p: 99.8
      encoding:
        x:
          field: g
          type: quantitative
          title: energy gap (kJ/mol)
          scale:
            domain:
            - 0
            - 15
        "y":
          field: p
          type: quantitative
          title: share of the lower shape (%)
          scale:
            domain:
            - 40
            - 104
      layer:
      - mark: line
      - mark: point
        data:
          values:
          - g: 0
            p: 50
          - g: 5
            p: 88.3
          - g: 10
            p: 98.3
      - mark: text
        data:
          values:
          - g: 1.2
            p: 46
            t: "50%"
          - g: 5.9
            p: 80
            t: "88%"
          - g: 10
            p: 88
            t: "98%"
        encoding:
          text:
            field: t
  caption: 'The share of the lower shape at 25 °C against the energy gap: 50% with no gap, 88% at 5 kJ/mol and 98% at 10 kJ/mol.'
id: organic-chemistry/alkanes-conformations-and-chirality/refresh/from-an-energy-gap-to-a-share-of-molecules
```

## Vocabulary

```quarry-vocab
- term: Newman projection
  plain: A drawing of a molecule seen straight along one bond. The front atom is the point where its three other bonds meet. The back atom is a circle, with its bonds starting at the rim.
  like: Sighting along a pencil at the hand that holds it.
  example: Along the bond from carbon 2 to carbon 3 of butane, each carbon shows CH₃, H and H.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Butane, seen down C2 to C3
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: 'solid: front, dashed: back'
            scale:
              domain:
              - -2.9
              - 2.9
          "y":
            field: "y"
            type: quantitative
            title: 'solid: front, dashed: back'
            scale:
              domain:
              - -1.7
              - 1.7
        layer:
        - mark: line
          data:
            values:
            - x: -0.5
              "y": 0
            - x: -0.48
              "y": 0.13
            - x: -0.43
              "y": 0.25
            - x: -0.35
              "y": 0.35
            - x: -0.25
              "y": 0.43
            - x: -0.13
              "y": 0.48
            - x: 0
              "y": 0.5
            - x: 0.13
              "y": 0.48
            - x: 0.25
              "y": 0.43
            - x: 0.35
              "y": 0.35
            - x: 0.43
              "y": 0.25
            - x: 0.48
              "y": 0.13
            - x: 0.5
              "y": 0
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0.43
              "y": 0.25
            - x: 1
              "y": 0.58
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.5
              "y": 0
            - x: -0.48
              "y": -0.13
            - x: -0.43
              "y": -0.25
            - x: -0.35
              "y": -0.35
            - x: -0.25
              "y": -0.43
            - x: -0.13
              "y": -0.48
            - x: 0
              "y": -0.5
            - x: 0.13
              "y": -0.48
            - x: 0.25
              "y": -0.43
            - x: 0.35
              "y": -0.35
            - x: 0.43
              "y": -0.25
            - x: 0.48
              "y": -0.13
            - x: 0.5
              "y": 0
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0
              "y": -0.5
            - x: 0
              "y": -1.15
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: 0
              "y": 1.15
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.43
              "y": 0.25
            - x: -1
              "y": 0.58
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: 1
              "y": -0.57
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
            - x: -1
              "y": -0.58
        - mark: text
          data:
            values:
            - x: 0
              "y": 1.22
              t: CH₃
            - x: 1.26
              "y": -0.95
              t: H
            - x: -1.26
              "y": -0.95
              t: H
            - x: 1.26
              "y": 0.5
              t: H
            - x: 0
              "y": -1.68
              t: CH₃
            - x: -1.26
              "y": 0.5
              t: H
          encoding:
            text:
              field: t
    caption: Butane along its middle bond. Solid bonds are in front, dashed bonds behind.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/newman-projection
- term: conformation
  plain: One of the shapes a molecule passes through as its single bonds turn. No bond breaks on the way from one conformation to another.
  like: One person standing, sitting or stretching.
  example: Staggered ethane and eclipsed ethane are two conformations of one molecule.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Ethane, two ways to stand
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: 'solid: front, dashed: back'
            scale:
              domain:
              - -3.6
              - 3.6
          "y":
            field: "y"
            type: quantitative
            title: 'solid: front, dashed: back'
            scale:
              domain:
              - -2.11
              - 2.11
        layer:
        - mark: line
          data:
            values:
            - x: -2.3
              "y": 0.2
            - x: -2.28
              "y": 0.33
            - x: -2.23
              "y": 0.45
            - x: -2.15
              "y": 0.55
            - x: -2.05
              "y": 0.63
            - x: -1.93
              "y": 0.68
            - x: -1.8
              "y": 0.7
            - x: -1.67
              "y": 0.68
            - x: -1.55
              "y": 0.63
            - x: -1.45
              "y": 0.55
            - x: -1.37
              "y": 0.45
            - x: -1.32
              "y": 0.33
            - x: -1.3
              "y": 0.2
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -1.37
              "y": 0.45
            - x: -0.8
              "y": 0.78
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -2.3
              "y": 0.2
            - x: -2.28
              "y": 0.07
            - x: -2.23
              "y": -0.05
            - x: -2.15
              "y": -0.15
            - x: -2.05
              "y": -0.23
            - x: -1.93
              "y": -0.28
            - x: -1.8
              "y": -0.3
            - x: -1.67
              "y": -0.28
            - x: -1.55
              "y": -0.23
            - x: -1.45
              "y": -0.15
            - x: -1.37
              "y": -0.05
            - x: -1.32
              "y": 0.07
            - x: -1.3
              "y": 0.2
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -1.8
              "y": -0.3
            - x: -1.8
              "y": -0.95
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -1.8
              "y": 0.2
            - x: -1.8
              "y": 1.35
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -2.23
              "y": 0.45
            - x: -2.8
              "y": 0.78
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -1.8
              "y": 0.2
            - x: -0.8
              "y": -0.37
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 1.9
              "y": 0.69
            - x: 2.04
              "y": 1.32
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -1.8
              "y": 0.2
            - x: -2.8
              "y": -0.38
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 2.17
              "y": -0.13
            - x: 2.65
              "y": -0.57
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 1.3
              "y": 0.2
            - x: 1.32
              "y": 0.33
            - x: 1.37
              "y": 0.45
            - x: 1.45
              "y": 0.55
            - x: 1.55
              "y": 0.63
            - x: 1.67
              "y": 0.68
            - x: 1.8
              "y": 0.7
            - x: 1.93
              "y": 0.68
            - x: 2.05
              "y": 0.63
            - x: 2.15
              "y": 0.55
            - x: 2.23
              "y": 0.45
            - x: 2.28
              "y": 0.33
            - x: 2.3
              "y": 0.2
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 1.32
              "y": 0.05
            - x: 0.71
              "y": -0.16
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 1.3
              "y": 0.2
            - x: 1.32
              "y": 0.07
            - x: 1.37
              "y": -0.05
            - x: 1.45
              "y": -0.15
            - x: 1.55
              "y": -0.23
            - x: 1.67
              "y": -0.28
            - x: 1.8
              "y": -0.3
            - x: 1.93
              "y": -0.28
            - x: 2.05
              "y": -0.23
            - x: 2.15
              "y": -0.15
            - x: 2.23
              "y": -0.05
            - x: 2.28
              "y": 0.07
            - x: 2.3
              "y": 0.2
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 1.8
              "y": 0.2
            - x: 1.8
              "y": 1.35
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 1.8
              "y": 0.2
            - x: 2.8
              "y": -0.37
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 1.8
              "y": 0.2
            - x: 0.8
              "y": -0.38
        - mark: text
          data:
            values:
            - x: -1.8
              "y": 1.37
              t: H
            - x: -0.54
              "y": -0.81
              t: H
            - x: -3.06
              "y": -0.81
              t: H
            - x: -0.54
              "y": 0.64
              t: H
            - x: -1.8
              "y": -1.53
              t: H
            - x: -3.06
              "y": 0.64
              t: H
            - x: 1.8
              "y": 1.37
              t: H
            - x: 3.06
              "y": -0.81
              t: H
            - x: 0.54
              "y": -0.81
              t: H
            - x: 2.1
              "y": 1.34
              t: ""
            - x: 2.88
              "y": -1.05
              t: ""
            - x: 0.42
              "y": -0.53
              t: ""
            - x: -1.8
              "y": -2.03
              t: staggered
            - x: 1.8
              "y": -2.03
              t: eclipsed
          encoding:
            text:
              field: t
    caption: 'Two conformations of ethane: staggered on the left, eclipsed on the right.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/conformation
- term: torsional strain
  plain: The extra energy a molecule holds when bonds on neighboring atoms line up with each other instead of standing in each other's gaps.
  like: Two gears pressed together tooth on tooth.
  example: Eclipsed ethane lies about 12 kJ/mol above staggered ethane.
  visual:
    kind: value_rows
    params:
      headings:
      - Ethane
      - Angle
      - kJ/mol
      rows:
      - - staggered
        - "60°"
        - "0"
      - - eclipsed
        - "0°"
        - "12"
      focus:
      - 2
    caption: Lining up three pairs of C-H bonds costs ethane about 12 kJ/mol.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/torsional-strain
- term: steric strain
  plain: The extra energy of two groups that are pressed closer together than their electron clouds allow.
  like: Two people squeezed into one seat.
  example: Gauche butane lies about 3.8 kJ/mol above anti butane, because its two CH₃ groups press on each other.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Butane, down the middle bond
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: 'solid: front, dashed: back'
            scale:
              domain:
              - -5.8
              - 5.8
          "y":
            field: "y"
            type: quantitative
            title: 'solid: front, dashed: back'
            scale:
              domain:
              - -3.4
              - 3.4
        layer:
        - mark: line
          data:
            values:
            - x: -4.55
              "y": 0.35
            - x: -4.53
              "y": 0.49
            - x: -4.48
              "y": 0.62
            - x: -4.39
              "y": 0.74
            - x: -4.28
              "y": 0.83
            - x: -4.14
              "y": 0.88
            - x: -4
              "y": 0.9
            - x: -3.86
              "y": 0.88
            - x: -3.73
              "y": 0.83
            - x: -3.61
              "y": 0.74
            - x: -3.52
              "y": 0.62
            - x: -3.47
              "y": 0.49
            - x: -3.45
              "y": 0.35
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -3.52
              "y": 0.62
            - x: -2.96
              "y": 0.95
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -4.55
              "y": 0.35
            - x: -4.53
              "y": 0.21
            - x: -4.48
              "y": 0.08
            - x: -4.39
              "y": -0.04
            - x: -4.28
              "y": -0.13
            - x: -4.14
              "y": -0.18
            - x: -4
              "y": -0.2
            - x: -3.86
              "y": -0.18
            - x: -3.73
              "y": -0.13
            - x: -3.61
              "y": -0.04
            - x: -3.52
              "y": 0.08
            - x: -3.47
              "y": 0.21
            - x: -3.45
              "y": 0.35
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -4
              "y": -0.2
            - x: -4
              "y": -0.85
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -4
              "y": 0.35
            - x: -4
              "y": 1.55
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -4.48
              "y": 0.62
            - x: -5.04
              "y": 0.95
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -4
              "y": 0.35
            - x: -2.96
              "y": -0.25
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0.18
              "y": 0.62
            - x: 0.74
              "y": 0.95
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -4
              "y": 0.35
            - x: -5.04
              "y": -0.25
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.3
              "y": -0.2
            - x: -0.3
              "y": -0.85
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.85
              "y": 0.35
            - x: -0.83
              "y": 0.49
            - x: -0.78
              "y": 0.62
            - x: -0.69
              "y": 0.74
            - x: -0.57
              "y": 0.83
            - x: -0.44
              "y": 0.88
            - x: -0.3
              "y": 0.9
            - x: -0.16
              "y": 0.88
            - x: -0.02
              "y": 0.83
            - x: 0.09
              "y": 0.74
            - x: 0.18
              "y": 0.62
            - x: 0.23
              "y": 0.49
            - x: 0.25
              "y": 0.35
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.78
              "y": 0.62
            - x: -1.34
              "y": 0.95
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.85
              "y": 0.35
            - x: -0.83
              "y": 0.21
            - x: -0.78
              "y": 0.08
            - x: -0.69
              "y": -0.04
            - x: -0.57
              "y": -0.13
            - x: -0.44
              "y": -0.18
            - x: -0.3
              "y": -0.2
            - x: -0.16
              "y": -0.18
            - x: -0.02
              "y": -0.13
            - x: 0.09
              "y": -0.04
            - x: 0.18
              "y": 0.08
            - x: 0.23
              "y": 0.21
            - x: 0.25
              "y": 0.35
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 3.87
              "y": 0.87
            - x: 4.07
              "y": 1.49
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.3
              "y": 0.35
            - x: -0.3
              "y": 1.55
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 4.07
              "y": -0.06
            - x: 4.5
              "y": -0.54
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.3
              "y": 0.35
            - x: 0.74
              "y": -0.25
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 3.16
              "y": 0.24
            - x: 2.53
              "y": 0.1
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.3
              "y": 0.35
            - x: -1.34
              "y": -0.25
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 3.15
              "y": 0.35
            - x: 3.17
              "y": 0.49
            - x: 3.22
              "y": 0.62
            - x: 3.31
              "y": 0.74
            - x: 3.43
              "y": 0.83
            - x: 3.56
              "y": 0.88
            - x: 3.7
              "y": 0.9
            - x: 3.84
              "y": 0.88
            - x: 3.98
              "y": 0.83
            - x: 4.09
              "y": 0.74
            - x: 4.18
              "y": 0.62
            - x: 4.23
              "y": 0.49
            - x: 4.25
              "y": 0.35
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 3.15
              "y": 0.35
            - x: 3.17
              "y": 0.21
            - x: 3.22
              "y": 0.08
            - x: 3.31
              "y": -0.04
            - x: 3.43
              "y": -0.13
            - x: 3.56
              "y": -0.18
            - x: 3.7
              "y": -0.2
            - x: 3.84
              "y": -0.18
            - x: 3.98
              "y": -0.13
            - x: 4.09
              "y": -0.04
            - x: 4.18
              "y": 0.08
            - x: 4.23
              "y": 0.21
            - x: 4.25
              "y": 0.35
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 3.7
              "y": 0.35
            - x: 3.7
              "y": 1.55
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 3.7
              "y": 0.35
            - x: 4.74
              "y": -0.25
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 3.7
              "y": 0.35
            - x: 2.66
              "y": -0.25
        - mark: text
          data:
            values:
            - x: -4
              "y": 1.51
              t: CH₃
            - x: -2.6
              "y": -0.92
              t: H
            - x: -5.4
              "y": -0.92
              t: H
            - x: -2.6
              "y": 0.7
              t: H
            - x: -4
              "y": -1.73
              t: CH₃
            - x: -5.4
              "y": 0.7
              t: H
            - x: -4
              "y": -2.96
              t: anti, 180°
            - x: -0.3
              "y": 1.51
              t: CH₃
            - x: 1.1
              "y": -0.92
              t: H
            - x: -1.7
              "y": -0.92
              t: H
            - x: 1.1
              "y": 0.7
              t: CH₃
            - x: -0.3
              "y": -1.73
              t: H
            - x: -1.7
              "y": 0.7
              t: H
            - x: -0.3
              "y": -2.96
              t: gauche, 60°
            - x: 3.7
              "y": 1.51
              t: CH₃
            - x: 5.1
              "y": -0.92
              t: H
            - x: 2.3
              "y": -0.92
              t: H
            - x: 4.2
              "y": 1.44
              t: ""
            - x: 4.78
              "y": -1.31
              t: ""
            - x: 2.12
              "y": -0.44
              t: ""
            - x: 3.7
              "y": -2.96
              t: eclipsed, 0°
            - x: 4.68
              "y": 1.16
              t: CH₃
            - x: 5.05
              "y": -1.41
              t: H
            - x: 1.98
              "y": -0.16
              t: H
          encoding:
            text:
              field: t
    caption: The CH₃ groups of butane far apart in the anti shape, close in the gauche shape and closest at 0°.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/steric-strain
- term: angle strain
  plain: The extra energy of bond angles forced away from the angle an atom prefers, about 109.5° for a carbon with four single bonds.
  like: A bent spring that wants to open.
  example: The corners of the triangle in cyclopropane are 60°.
  visual:
    kind: smiles
    params:
      smiles: C1CC1
      formula: C3H6
      name: Cyclopropane
    caption: 'Cyclopropane: a triangle of carbons with corners of 60°.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/angle-strain
- term: chair conformation
  plain: The folded shape of a ring of six carbons in which every angle is close to 109.5° and the bonds are staggered all the way round, so it holds almost no strain.
  like: A lounge chair with a back rest, a seat and a foot rest.
  example: At room temperature nearly every cyclohexane molecule is a chair.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Cyclohexane from the side
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -2.6
              - 2.6
          "y":
            field: "y"
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -1.53
              - 1.53
        layer:
        - mark: line
          data:
            values:
            - x: 1.42
              "y": 0.32
            - x: 0.49
              "y": 0.18
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0.49
              "y": 0.18
            - x: -0.93
              "y": 0.58
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.93
              "y": 0.58
            - x: -1.42
              "y": -0.32
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -1.42
              "y": -0.32
            - x: -0.49
              "y": -0.18
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.49
              "y": -0.18
            - x: 0.93
              "y": -0.58
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0.93
              "y": -0.58
            - x: 1.42
              "y": 0.32
        - mark: text
          data:
            values:
            - x: 1.62
              "y": 0.36
              t: "1"
            - x: 0.56
              "y": -0.27
              t: "2"
            - x: -1.06
              "y": 0.62
              t: "3"
            - x: -1.62
              "y": -0.76
              t: "4"
            - x: -0.56
              "y": -0.14
              t: "5"
            - x: 1.06
              "y": -1.03
              t: "6"
          encoding:
            text:
              field: t
    caption: Six ring carbons in a chair. Corners 1, 3 and 5 are up, and corners 2, 4 and 6 are down.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/chair-conformation
- term: axial
  plain: Pointing straight up or straight down from the ring, parallel to the line through its middle.
  like: The direction of the poles on a globe.
  example: A chair has six axial bonds, and they point up and down in turn.
  visual:
    kind: vega_lite
    params:
      spec:
        title: An axial CH₃ and its neighbors
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -3.3
              - 3.3
          "y":
            field: "y"
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -1.94
              - 1.94
        layer:
        - mark: line
          data:
            values:
            - x: 1.42
              "y": -0.03
            - x: 0.49
              "y": -0.17
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 1.42
              "y": -0.03
            - x: 1.42
              "y": 1.02
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0.49
              "y": -0.17
            - x: -0.93
              "y": 0.23
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.93
              "y": 0.23
            - x: -0.93
              "y": 1.28
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.93
              "y": 0.23
            - x: -1.42
              "y": -0.67
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.49
              "y": -0.53
            - x: -0.49
              "y": 0.52
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -1.42
              "y": -0.67
            - x: -0.49
              "y": -0.53
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -0.49
              "y": -0.53
            - x: 0.93
              "y": -0.93
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0.93
              "y": -0.93
            - x: 1.42
              "y": -0.03
        - mark: text
          data:
            values:
            - x: 1.42
              "y": 1.02
              t: CH₃
            - x: -0.93
              "y": 1.29
              t: H
            - x: -0.49
              "y": 0.53
              t: H
          encoding:
            text:
              field: t
    caption: 'Three axial bonds on the upper face, side by side: one to CH₃ and two to H. The lengths of the three are a sketch, not to scale.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/axial
- term: equatorial
  plain: Pointing outward from the rim of the ring, close to its middle plane.
  like: The belt of the equator around a globe.
  example: The CH₃ group of methylcyclohexane is equatorial in about 95% of the molecules at 25 °C.
  visual:
    kind: vega_lite
    params:
      spec:
        title: A chair, seen from the side
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -3.8
              - 3.8
          "y":
            field: "y"
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -2.23
              - 2.23
        layer:
        - mark: line
          data:
            values:
            - x: 1.42
              "y": 0.32
            - x: 0.49
              "y": 0.18
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 1.42
              "y": 0.32
            - x: 1.42
              "y": 1.37
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: 1.42
              "y": 0.32
            - x: 2.44
              "y": 0.03
        - mark: line
          data:
            values:
            - x: 0.49
              "y": 0.18
            - x: -0.93
              "y": 0.58
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0.49
              "y": 0.18
            - x: 0.49
              "y": -0.87
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: 0.49
              "y": 0.18
            - x: 0.85
              "y": 0.83
        - mark: line
          data:
            values:
            - x: -0.93
              "y": 0.58
            - x: -1.42
              "y": -0.32
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.93
              "y": 0.58
            - x: -0.93
              "y": 1.63
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: -0.93
              "y": 0.58
            - x: -1.59
              "y": 0.48
        - mark: line
          data:
            values:
            - x: -1.42
              "y": -0.32
            - x: -0.49
              "y": -0.18
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -1.42
              "y": -0.32
            - x: -1.42
              "y": -1.37
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: -1.42
              "y": -0.32
            - x: -2.44
              "y": -0.03
        - mark: line
          data:
            values:
            - x: -0.49
              "y": -0.18
            - x: 0.93
              "y": -0.58
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -0.49
              "y": -0.18
            - x: -0.49
              "y": 0.87
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: -0.49
              "y": -0.18
            - x: -0.85
              "y": -0.83
        - mark: line
          data:
            values:
            - x: 0.93
              "y": -0.58
            - x: 1.42
              "y": 0.32
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0.93
              "y": -0.58
            - x: 0.93
              "y": -1.63
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: 0.93
              "y": -0.58
            - x: 1.59
              "y": -0.48
        - mark: text
          data:
            values:
            - x: 1.42
              "y": 1.33
              t: a
            - x: 2.7
              "y": -0.35
              t: e
            - x: 0.49
              "y": -1.43
              t: a
            - x: 0.94
              "y": 0.69
              t: e
            - x: -0.93
              "y": 1.6
              t: a
            - x: -1.76
              "y": 0.16
              t: e
            - x: -1.42
              "y": -1.93
              t: a
            - x: -2.7
              "y": -0.25
              t: e
            - x: -0.49
              "y": 0.84
              t: a
            - x: -0.94
              "y": -1.29
              t: e
            - x: 0.93
              "y": -2.19
              t: a
            - x: 1.76
              "y": -0.75
              t: e
          encoding:
            text:
              field: t
    caption: Axial bonds are marked a, and equatorial bonds are marked e.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/equatorial
- term: A-value
  plain: The energy by which a cyclohexane ring with one group favors the chair that has the group equatorial over the chair that has it axial.
  like: What you would pay to move out of the cramped room.
  example: "7.3 kJ/mol for CH₃ and 20.5 kJ/mol for tert-butyl."
  visual:
    kind: vega_lite
    params:
      spec:
        title: One group, before and after a flip
        width: 242
        height: 142
        data:
          values: []
        encoding:
          x:
            field: x
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -5
              - 5
          "y":
            field: "y"
            type: quantitative
            title: distance (Å)
            scale:
              domain:
              - -2.93
              - 2.93
        layer:
        - mark: line
          data:
            values:
            - x: -1.28
              "y": 0.62
            - x: -2.21
              "y": 0.48
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: -1.28
              "y": 0.62
            - x: -1.28
              "y": 1.67
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: -1.28
              "y": 0.62
            - x: -0.26
              "y": 0.33
        - mark: line
          data:
            values:
            - x: -2.21
              "y": 0.48
            - x: -3.63
              "y": 0.88
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 3.32
              "y": 0.13
            - x: 3.32
              "y": -0.91
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - x: 3.32
              "y": 0.13
            - x: 4.34
              "y": 0.54
        - mark: line
          data:
            values:
            - x: -3.63
              "y": 0.88
            - x: -4.12
              "y": -0.02
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -4.12
              "y": -0.02
            - x: -3.19
              "y": 0.12
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -3.19
              "y": 0.12
            - x: -1.77
              "y": -0.28
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: -1.77
              "y": -0.28
            - x: -1.28
              "y": 0.62
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 3.32
              "y": 0.13
            - x: 2.39
              "y": 0.96
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 2.39
              "y": 0.96
            - x: 0.97
              "y": 0.4
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0.97
              "y": 0.4
            - x: 0.48
              "y": 0.47
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 0.48
              "y": 0.47
            - x: 1.41
              "y": -0.36
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 1.41
              "y": -0.36
            - x: 2.83
              "y": 0.2
        - mark: text
          data:
            values: []
        - mark: text
          data:
            values: []
        - mark: line
          data:
            values:
            - x: 2.83
              "y": 0.2
            - x: 3.32
              "y": 0.13
        - mark: text
          data:
            values:
            - x: -1.28
              "y": 1.54
              t: CH₃
            - x: 0
              "y": -0.14
              t: H
            - x: 4.6
              "y": 0.25
              t: CH₃
            - x: 3.32
              "y": -1.57
              t: H
            - x: -2.5
              "y": -2.29
              t: axial, up
            - x: 2.1
              "y": -2.29
              t: equatorial, up
          encoding:
            text:
              field: t
    caption: 'The two chairs that an A-value compares: the group axial on the left, equatorial on the right. The bonds to CH₃ and H are a sketch, not to scale.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/a-value
- term: chiral center
  aliases:
  - stereocenter
  - chirality center
  plain: A carbon atom joined to four different groups, so that trading any two of them gives the mirror-image arrangement.
  like: A hub with four spokes of four colors.
  example: Carbon 2 of 2-chloropropan-1-ol holds Cl, CH₂OH, CH₃ and H.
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
    caption: 'Four different groups on one carbon: Cl, CH₂OH, CH₃ and H.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/chiral-center
- term: enantiomers
  plain: Two molecules that are mirror images of each other and cannot be laid one on the other so that every part matches.
  like: A left glove and a right glove.
  example: (R)- and (S)-2-chloropropan-1-ol.
  visual:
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
    caption: Two enantiomers on either side of a mirror line.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/enantiomers
- term: racemic mixture
  aliases:
  - racemate
  plain: A mixture of equal amounts of two enantiomers. It does not turn polarized light.
  like: A bin with as many left gloves as right gloves.
  example: "5 g of (R) with 5 g of (S) is racemic, whatever the compound."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "50% (+)"
        - "+23.1° · 0.50"
      - - "50% (−)"
        - −23.1° · 0.50
      - - Sum
        - "0°"
    caption: 'Half of the sample turns the light one way and half turns it back: the sum is 0°.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/racemic-mixture
- term: enantiomeric excess
  plain: The share of the major enantiomer minus the share of the minor one, in percent. Written ee.
  like: 'The lead in an election: the winner''s percent minus the loser''s.'
  example: "80% (S) and 20% (R) make 60% ee."
  visual:
    kind: value_rows
    params:
      headings:
      - Major
      - Minor
      - ee
      rows:
      - - "50%"
        - "50%"
        - "0%"
      - - "75%"
        - "25%"
        - "50%"
      - - "80%"
        - "20%"
        - "60%"
      - - "100%"
        - "0%"
        - "100%"
      focus:
      - 3
    caption: The ee is the difference of the two shares.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/enantiomeric-excess
- term: stereoisomers
  plain: Molecules whose atoms are joined in the same order but arranged differently in space. In this unit the word is kept for differences that turning single bonds cannot undo.
  like: Two jackets of the same pieces, one buttoning left, one right.
  example: cis- and trans-1,3-dimethylcyclohexane.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Stereoisomers] --> B{Mirror images?}
          B -->|Yes| C[Enantiomers]
          B -->|No| D[Diastereomers]
      title: Two kinds of stereoisomers
    caption: Take two different stereoisomers of one molecule. If they are mirror images they are enantiomers. If not, they are diastereomers.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/stereoisomers
- term: diastereomers
  plain: Stereoisomers that are not mirror images of each other. Their melting points and other properties usually differ.
  like: Two keys cut from one blank, alike in some notches and not in others.
  example: (2R,3R)- and (2R,3S)-butane-2,3-diol.
  visual:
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
    caption: The third drawing is a diastereomer of the first and of the second.
  id: organic-chemistry/alkanes-conformations-and-chirality/term/diastereomers
- term: meso compound
  plain: A stereoisomer that has chiral centers and yet matches its own mirror image, most often because one half mirrors the other.
  like: 'A face: two mirrored halves, and a whole that looks alike in a mirror.'
  example: (2R,3S)-Butane-2,3-diol.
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
    caption: 'Both OH groups on one side: the mirror line lays the upper half on the lower half.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/meso-compound
- term: Fischer projection
  plain: A drawing of a carbon chain as crosses, one for each chiral center. The side arms come toward you, and the upright line goes away from you.
  like: 'Someone about to hug you: arms forward, spine back.'
  example: Two OH groups on the same side of a symmetric chain show a meso compound.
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
    caption: 'One chiral center as a cross: NH₂ and H on the arms, COOH above and CH₃ below.'
  id: organic-chemistry/alkanes-conformations-and-chirality/term/fischer-projection
```
