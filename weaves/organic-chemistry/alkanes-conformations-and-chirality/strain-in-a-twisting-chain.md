---
id: d7759a10-558a-55c4-a1c3-5baca09c47f3
slug: strain-in-a-twisting-chain
title: Add up the strain in a twisting chain
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Add up the strain in a twisting chain

## In plain words

Turn the front carbon of ethane while the back carbon stays put. Each shape the molecule passes through is called a **conformation**. When each front bond stands in a gap between back bonds, the shape is **staggered**, and its energy is lowest. When each front bond covers a back bond, the shape is **eclipsed**, and it costs about 12 kJ/mol more. That cost of bonds lining up is **torsional strain**. Butane has a CH₃ group on each middle carbon, so a second cost appears: two bulky groups pressed close together push each other away. That is **steric strain**. With the CH₃ groups on opposite sides, 180° apart, staggered butane is **anti**. With them side by side, 60° apart, it is **gauche**.

## Picture

```quarry-visual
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
caption: 'Butane along its middle bond in three shapes: anti with the CH₃ groups 180° apart, gauche at 60°, and eclipsed at 0° with the back bonds drawn about 18° off so that you can see them. The numbers on the edges only mark the grid.'
```

![Butane, down the middle bond. solid: front, dashed: back by solid: front, dashed: back. 24 lines make the drawing. Marked: CH₃, H, H, H, CH₃, H, anti, 180°, CH₃, H, H, CH₃, H, H, gauche, 60°, CH₃, H, H, eclipsed, 0°, CH₃, H and H.](./assets/diagrams/strain-in-a-twisting-chain-picture-1.svg)

## Why it works

A bond is a pair of electrons, and two bonds that face each other hold their electrons close together, so they repel. Staggered bonds also gain a little: electrons in a bond on one carbon spread slightly toward the far side of the bond opposite. Chemists debate how much each effect counts. The size of the cost is measured, so the sums below do not depend on that debate. Steric strain has a plainer cause: two filled electron clouds pushed into the same space repel each other strongly, and CH₃ is a much larger cloud than H.

## The rule

For a chain whose bond carries only H and CH₃ groups, strain is close to the sum of these costs, in kJ/mol.
Facing pairs, in an eclipsed shape: H and H 4.0, H and CH₃ 6.0, CH₃ and CH₃ 11.
Pairs 60° apart, in a staggered shape: CH₃ and CH₃ 3.8, any pair with an H 0.
The **barrier** to one turn is the strain at the top of the hill it crosses minus the strain of the valley it starts from. The barrier to a full rotation is the strain of the highest shape minus the strain of the lowest. The costs are rounded, so a sum is an estimate.

## How to do it

1. Draw the Newman projection along the bond that turns.
2. Decide whether the shape is staggered or eclipsed.
3. Eclipsed: list the three facing pairs. Staggered: list each pair of CH₃ groups that is 60° apart.
4. Look up each pair in the list of costs and add.
5. To compare two shapes, subtract the smaller sum from the larger.

## Table

```quarry-table
head:
- Butane, angle between CH₃ groups
- Shape
- Pairs
- Strain, kJ/mol
rows:
- - "0°"
  - eclipsed
  - CH₃ on CH₃, H on H twice
  - "11 + 4 + 4 = 19"
- - "60°"
  - gauche
  - CH₃ beside CH₃
  - "3.8"
- - "120°"
  - eclipsed
  - CH₃ on H twice, H on H
  - "6 + 6 + 4 = 16"
- - "180°"
  - anti
  - none
  - "0"
```

## Worked example

```quarry-example
title: A chain with a crowded end
q: Look along the bond from carbon 2 to carbon 3 of 2,2-dimethylbutane. Estimate the barrier to rotation.
steps:
- do: Front carbon 2 holds CH₃, CH₃ and CH₃. Back carbon 3 holds CH₃, H and H.
  because: The molecule is (CH₃)₃CCH₂CH₃, and each carbon shows its three other groups.
- do: 'Staggered: the back CH₃ stands in a gap between two front CH₃ groups, 60° from each. Strain 3.8 + 3.8 = 7.6.'
  because: All three gaps are alike, because all three front groups are CH₃. No choice of gap avoids this.
- do: 'Eclipsed: one CH₃ on CH₃ and two CH₃ on H. Strain 11 + 6 + 6 = 23.'
  because: Three front groups cover three back groups.
- do: 'Barrier: 23 − 7.6 = 15.4.'
  because: A barrier runs from the valley the molecule sits in to the top of the hill.
a: About 15 kJ/mol
check: 'Go from ethane, one swap at a time. The three front CH₃ groups change H on H (4) into CH₃ on H (6) three times: 12 becomes 18, and the valley stays at 0. The back CH₃ then changes one 6 into 11 and lifts the valley to 7.6: 18 + 5 − 7.6 = 15.4.'
id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/example
```

## The trap

Pricing only the pair you notice. In butane at 0° the two CH₃ groups face each other and cost 11, but two H and H pairs face each other as well. An eclipsed shape always has three facing pairs, so its strain is 11 + 4 + 4 = 19.

## Other ways to see it

```quarry-ways
- label: As a line of people
  text: 'Three people stand in front of three others for a photograph. If the front row stands in the gaps, everyone has room: staggered. If each stands in front of another, they crowd: eclipsed. Now give one person in each row a large backpack. Even when all stand in gaps, the two backpacks can be next to each other and rub: gauche. Put them at opposite ends and they are clear of each other: anti.'
- label: As hills and valleys
  text: Plot the energy against the angle and you get a landscape. Staggered shapes lie in the valleys, eclipsed shapes on the hilltops. Molecules sit in the valleys nearly all the time and cross the hills in a flash. At room temperature butane does that billions of times each second.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Butane as it twists (kJ/mol)
        data:
          values:
          - deg: 0
            kJ: 19
          - deg: 10
            kJ: 18
          - deg: 20
            kJ: 15.3
          - deg: 30
            kJ: 11.6
          - deg: 40
            kJ: 7.8
          - deg: 50
            kJ: 5
          - deg: 60
            kJ: 3.8
          - deg: 70
            kJ: 4.5
          - deg: 80
            kJ: 6.8
          - deg: 90
            kJ: 10
          - deg: 100
            kJ: 13.2
          - deg: 110
            kJ: 15.5
          - deg: 120
            kJ: 16
          - deg: 130
            kJ: 14.6
          - deg: 140
            kJ: 11.6
          - deg: 150
            kJ: 7.7
          - deg: 160
            kJ: 3.8
          - deg: 170
            kJ: 1
          - deg: 180
            kJ: 0
          - deg: 190
            kJ: 1
          - deg: 200
            kJ: 3.8
          - deg: 210
            kJ: 7.7
          - deg: 220
            kJ: 11.6
          - deg: 230
            kJ: 14.6
          - deg: 240
            kJ: 16
          - deg: 250
            kJ: 15.5
          - deg: 260
            kJ: 13.2
          - deg: 270
            kJ: 10
          - deg: 280
            kJ: 6.8
          - deg: 290
            kJ: 4.5
          - deg: 300
            kJ: 3.8
          - deg: 310
            kJ: 5
          - deg: 320
            kJ: 7.8
          - deg: 330
            kJ: 11.6
          - deg: 340
            kJ: 15.3
          - deg: 350
            kJ: 18
          - deg: 360
            kJ: 19
        encoding:
          x:
            field: deg
            type: quantitative
            title: angle between the CH₃ (°)
            scale:
              domain:
              - 0
              - 360
          "y":
            field: kJ
            type: quantitative
            title: strain (kJ/mol)
            scale:
              domain:
              - 0
              - 24
        layer:
        - mark: line
        - mark: point
          data:
            values:
            - deg: 0
              kJ: 19
            - deg: 60
              kJ: 3.8
            - deg: 120
              kJ: 16
            - deg: 180
              kJ: 0
            - deg: 240
              kJ: 16
            - deg: 300
              kJ: 3.8
            - deg: 360
              kJ: 19
        - mark: text
          data:
            values:
            - deg: 60
              kJ: 0.4
              t: gauche
            - deg: 180
              kJ: 1.6
              t: anti
            - deg: 300
              kJ: 0.4
              t: gauche
            - deg: 120
              kJ: 16.8
              t: "16"
            - deg: 240
              kJ: 16.8
              t: "16"
            - deg: 22
              kJ: 19
              t: "19"
            - deg: 338
              kJ: 19
              t: "19"
          encoding:
            text:
              field: t
    caption: Butane's strain against the angle between its two CH₃ groups. Anti at 180° is lowest, the gauche valleys at 60° and 300° lie at 3.8 kJ/mol, and the hills stand at 16 and 19 kJ/mol.
- label: As a price list
  text: Every pair of groups that touches has a price. Eclipsed shapes always have three facing pairs, so you pay three prices. Staggered shapes pay nothing for facing, and pay 3.8 for each CH₃ and CH₃ pair that is 60° apart. Add the prices and you have an estimate of the strain.
```

## Common mistakes

```quarry-counter
- wrong: Gauche butane is staggered, so it has no strain.
  why: Staggering removes the torsional strain only. Two CH₃ groups at 60° press on each other.
  right: Gauche butane has about 3.8 kJ/mol of steric strain. Anti butane has none.
- wrong: A barrier of 12 kJ/mol means that ethane cannot turn at room temperature.
  why: Collisions hand out more energy than that again and again. The barrier slows the turning and does not stop it.
  right: Ethane turns past its barrier tens of billions of times each second at room temperature.
```

## Tips

- Gauche is French for awkward: elbow to elbow. Anti means opposite.
- Draw the back bonds of an eclipsed shape 10° to 20° off, or the front bonds hide them.
- Each turn of 60° takes you from a valley to a hill or from a hill to a valley.

## Reminders

```quarry-remind
- skill: Name an alkane and look down one bond
  text: In a Newman projection the point with three bonds is the front carbon, and the circle with three bonds from its rim is the back carbon.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: propane'
  q: Propane is CH₃CH₂CH₃. Estimate the barrier to turning one of its carbon-carbon bonds.
  steps:
  - do: 'One carbon shows H, H, H. The other shows CH₃, H, H. Staggered: strain 0.'
    because: Only one CH₃ is in the view, so no two CH₃ groups can be side by side.
  - do: 'Eclipsed: H on H twice and H on CH₃ once. Strain 4 + 4 + 6 = 14.'
    because: Three facing pairs.
  a: About 14 kJ/mol
  check: Ethane has 4 + 4 + 4 = 12. Trading one H for CH₃ adds 2, which gives 14.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/ladder/rung-1-propane
- title: 'Rung 2: from a valley to the next hill'
  q: A butane molecule sits in its gauche valley. How much energy does it need to pass the hill at 120° and reach the anti shape?
  steps:
  - do: 'Start: gauche, 3.8. Hill: 16.'
    because: Both sums are in the table.
  - do: "16 − 3.8 = 12.2."
    because: The climb is counted from where the molecule is, and it starts above zero.
  a: About 12 kJ/mol
  check: Coming back the climb is the full 16, because anti lies at 0. The two climbs differ by 3.8, the height of the gauche valley.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/ladder/rung-2-from-a-valley-to-the-next-hill
- title: 'Rung 3: which gap is best'
  q: In 2-methylbutane, carbon 2 shows CH₃, CH₃, H and carbon 3 shows CH₃, H, H. Which staggered shapes have the least strain, and how much is it?
  steps:
  - do: 'Put the CH₃ of carbon 3 in the gap between the two CH₃ groups: 60° from both, strain 7.6.'
    because: Two gauche pairs at 3.8 each.
  - do: 'Put it in a gap between CH₃ and H: 60° from one CH₃ and 180° from the other, strain 3.8.'
    because: One gauche pair, and the anti pair costs nothing.
  - do: There are two gaps between CH₃ and H, one on each side of the H.
    because: The front carbon has three gaps, and only one of them lies between the two CH₃ groups.
  a: The two shapes with the back CH₃ beside the H, at 3.8 kJ/mol each
  check: The three gaps give 7.6, 3.8 and 3.8. None gives 0, so this molecule always holds some steric strain.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/ladder/rung-3-which-gap-is-best
- title: 'Rung 4: how much butane is anti'
  q: Estimate the share of butane molecules that are anti at 25 °C. The gap to gauche is 3.8 kJ/mol, RT is 2.48 kJ/mol, and there are two gauche shapes, one on each side.
  steps:
  - do: For each anti molecule, one gauche shape holds e^{−3.8/2.48} = e^{−1.53} = 0.216 molecules.
    because: This is the rule ratio = e^{gap/RT} from the unit's refresher, turned over because gauche is the higher shape.
  - do: Two gauche shapes hold 2 · 0.216 = 0.432.
    because: The CH₃ groups can be 60° apart to the left or to the right, with the same strain.
  - do: 'Share of anti: [[1|1 + 0.432]] = 0.70.'
    because: One part anti out of 1.432 parts in all.
  a: About 70% anti and 30% gauche
  check: Each gauche shape has 0.216 ÷ 1.432 = 15%, and 70 + 15 + 15 = 100.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/ladder/rung-4-how-much-butane-is-anti
```

## Flash cards

```quarry-flash
- q: What is the difference between torsional strain and steric strain?
  a: Torsional strain comes from bonds that line up, even between two H atoms. Steric strain comes from groups pressed too close together.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/flash/what-is-the-difference-between-torsional
- q: 'Two CH₃ groups in a staggered shape: which angles are gauche and anti?'
  a: Gauche is 60° and anti is 180°.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/flash/two-ch3-groups-in-a-staggered
- q: How many facing pairs does an eclipsed shape have?
  a: Three, one for each bond of the front carbon.
  id: organic-chemistry/alkanes-conformations-and-chirality/strain-in-a-twisting-chain/flash/how-many-facing-pairs-does-an
```

## More pictures

```quarry-visuals
- kind: vega_lite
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
  caption: Ethane staggered and eclipsed. In the eclipsed drawing each dashed back bond carries an H too and is turned about 12°, or the front bonds would hide it.
```

![Ethane, two ways to stand. solid: front, dashed: back by solid: front, dashed: back. 16 lines make the drawing. Marked: H, H, H, H, H, H, H, H, H, staggered and eclipsed.](./assets/diagrams/strain-in-a-twisting-chain-picture-2.svg)
