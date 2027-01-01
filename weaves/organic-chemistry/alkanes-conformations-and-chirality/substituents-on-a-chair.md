---
id: efd4844f-a406-5d51-9464-8e3b5a82b6b1
slug: substituents-on-a-chair
title: Find the better chair for a ring with groups
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Find the better chair for a ring with groups

## In plain words

A group on a cyclohexane ring has two homes, an axial one and an equatorial one, and the flipping ring moves it back and forth. One home is cramped. An axial group stands over the ring next to two other axial bonds on the same face, two carbons away on each side. Whatever sits on those bonds, even an H, is pressed against it. This crowding is called a **1,3-diaxial interaction**. The equatorial home faces open space. So in a ring with one group, more molecules have the group equatorial at any moment. The energy gap between the two homes is the group's **A-value**: 7.3 kJ/mol for CH₃, and 20.5 kJ/mol for the bulky group (CH₃)₃C, called tert-butyl.

## Picture

```quarry-visual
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
caption: An axial CH₃ group and the two axial H atoms on the same face, on the carbons two steps away on each side. All three bonds point straight up, side by side. The ring is drawn in ångströms, Å, and the three axial bonds are a sketch, not to scale.
```

![An axial CH₃ and its neighbors. distance (Å) by distance (Å). 9 lines make the drawing. Marked: CH₃, H and H.](./assets/diagrams/substituents-on-a-chair-picture-1.svg)

## Why it works

The price list of butane predicts the A-value of CH₃. An axial CH₃ makes two gauche pairs with carbons of the ring, 2 · 3.8 = 7.6 kJ/mol, and the measured value is 7.3. Shape matters as well as size. An isopropyl group, (CH₃)₂CH, can turn so that its small H faces the ring, and its A-value is only 9.2. A tert-butyl group has three CH₃ groups and no H to turn inward. One CH₃ always points in over the ring, so its A-value jumps to 20.5, and the group is almost never axial.

## The rule

For each chair, add the A-values of the axial groups. The chair with the smaller sum is favored, and the gap is the difference of the sums.
At 25 °C, ratio = e^{gap/2.48} with the gap in kJ/mol, and the share of the favored chair is [[ratio|ratio + 1]].
Both groups can be equatorial in **trans-1,2**, **cis-1,3** and **trans-1,4** rings. In cis-1,2, trans-1,3 and cis-1,4 rings one group is always axial.
The sums are estimates. They leave out contact between the groups themselves, and A-values shift a little with temperature and solvent.

## How to do it

1. Place the groups on one chair, up or down as the drawing or the words cis and trans say.
2. Write axial or equatorial beside each group, then write the opposite for the other chair.
3. Add the A-values of the axial groups in each chair.
4. Choose the chair with the smaller sum, and subtract to get the gap.
5. Turn the gap into shares with the ratio rule if you are asked how much of each there is.
6. Check whether two groups are axial on the same face. Then they press on each other, and that chair is far worse than its sum.

## Table

```quarry-table
head:
- Group
- A-value, kJ/mol
- Equatorial at 25 °C
rows:
- - F
  - "1.5"
  - "65%"
- - Cl
  - "2.1"
  - "70%"
- - OCH₃
  - "3.1"
  - "78%"
- - CH₃
  - "7.3"
  - "95%"
- - CH₂CH₃
  - "7.5"
  - "95%"
- - CH(CH₃)₂, isopropyl
  - "9.2"
  - "98%"
- - C(CH₃)₃, tert-butyl
  - "20.5"
  - more than 99.9%
```

## Worked example

```quarry-example
title: Two groups that compete
q: In trans-1-isopropyl-3-methylcyclohexane one group is axial in each chair. Which chair is favored, and what share of the molecules has it at 25 °C? The A-values are 9.2 kJ/mol for isopropyl and 7.3 for CH₃.
steps:
- do: 'One chair: isopropyl equatorial, CH₃ axial. Sum 7.3.'
  because: On carbons 1 and 3 the axial bonds point the same way, so two groups on opposite faces cannot both be axial or both be equatorial.
- do: 'The other chair: isopropyl axial, CH₃ equatorial. Sum 9.2.'
  because: The flip exchanges both groups.
- do: 'Gap: 9.2 − 7.3 = 1.9 kJ/mol, in favor of equatorial isopropyl.'
  because: The smaller sum wins, and the gap is the difference.
- do: 'Ratio: e^{1.9/2.48} = e^{0.766} = 2.15. Share: [[2.15|2.15 + 1]] = 0.68.'
  because: The ratio rule turns a gap in energy into a ratio of amounts.
a: The chair with isopropyl equatorial and CH₃ axial, held by about 68% of the molecules
check: The other chair holds 1 ÷ 3.15 = 0.32, and 0.68 + 0.32 = 1. A small gap should leave plenty of both, and it does.
id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/example
```

## The trap

Deciding by the words cis and trans alone. For two alkyl groups, trans is usually the better isomer for 1,2 and 1,4 rings, but for 1,3 rings it is cis. Draw one chair and look which groups can be equatorial together.

## Other ways to see it

```quarry-ways
- label: As seats on a bus
  text: The equatorial seat is on the aisle, with room for your legs. The axial seat is by the window behind two other passengers. A child does not mind much. A tall adult with a suitcase takes the aisle seat almost every time. The A-value measures how much a group minds.
- label: As butane inside the ring
  text: Look along the ring bond from carbon 1 to carbon 2. An axial CH₃ on carbon 1 stands 60° from ring carbon 3, and that is gauche butane again. Look the other way round, from carbon 1 to carbon 6, and it stands 60° from carbon 5. Two gauche pairs. An equatorial CH₃ stands 180° from both, which is anti.
```

## Common mistakes

```quarry-counter
- wrong: Two equatorial groups cannot be cis.
  why: Equatorial says how a bond leans, and cis says which face it is on. On carbons 1 and 3 both equatorial bonds lean to the same face.
  right: In cis-1,3-dimethylcyclohexane both CH₃ groups are equatorial in the favored chair.
- wrong: The heavier group always takes the equatorial place.
  why: Crowding depends on size and shape close to the ring, not on mass. Br is far heavier than CH₃, but its bond to carbon is longer, which holds it away from the axial H atoms.
  right: 'Compare A-values: about 2 kJ/mol for Br and 7.3 for CH₃, so CH₃ takes the equatorial place first.'
```

## Tips

- Count the steps between the two carbons. Two steps apart: their axial bonds match. One or three steps apart: they are opposite.
- If the ring carries tert-butyl, put it equatorial first. The other groups follow from that.
- An A-value of 5.7 kJ/mol would mean ten molecules equatorial for each one axial at 25 °C.

## Reminders

```quarry-remind
- skill: Draw a cyclohexane chair and flip it
  text: Up groups stay up in a flip. Only axial and equatorial change places.
- skill: Add up the strain in a twisting chain
  text: Two CH₃ groups 60° apart are gauche and cost about 3.8 kJ/mol. At 180° they are anti and cost nothing.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one group'
  q: What share of chlorocyclohexane molecules has Cl equatorial at 25 °C? The A-value of Cl is 2.1 kJ/mol.
  steps:
  - do: 'Sums: 0 with Cl equatorial, 2.1 with Cl axial. Gap 2.1.'
    because: Only axial groups count.
  - do: 'Ratio: e^{2.1/2.48} = e^{0.85} = 2.3. Share: 2.3 ÷ 3.3 = 0.70.'
    because: Use the ratio rule.
  a: About 70%
  check: The table gives 70% for Cl.
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/ladder/rung-1-one-group
- title: 'Rung 2: cis against trans'
  q: Which has less strain in its better chair, cis- or trans-1-ethyl-4-methylcyclohexane, and by how much? The A-values are 7.5 kJ/mol for CH₂CH₃ and 7.3 for CH₃.
  steps:
  - do: 'trans: both groups can be equatorial. Sum 0.'
    because: The axial bonds of carbons 1 and 4 point opposite ways, so groups on opposite faces are both axial or both equatorial.
  - do: 'cis: one group is always axial. The better choice is CH₃. Sum 7.3.'
    because: "7.3 for CH₃ is a little less than 7.5 for CH₂CH₃."
  - do: "7.3 − 0 = 7.3."
    because: Each compound is judged by its better chair.
  a: The trans compound, by about 7.3 kJ/mol
  check: The chairs of the cis compound have sums of 7.3 and 7.5, and neither reaches 0.
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/ladder/rung-2-cis-against-trans
- title: 'Rung 3: a group that locks the ring'
  q: In cis-1-tert-butyl-4-chlorocyclohexane, where does the Cl sit, and how sure is that at 25 °C? The A-values are 20.5 kJ/mol for tert-butyl and 2.1 for Cl.
  steps:
  - do: 'One group is always axial in cis-1,4. Sums: 2.1 with Cl axial, 20.5 with tert-butyl axial.'
    because: In each chair only the axial group pays.
  - do: 'Gap: 20.5 − 2.1 = 18.4. Ratio: e^{18.4/2.48} = e^{7.4}, about 1,700.'
    because: The ratio is a power, so a large gap leaves almost none of the other chair.
  a: Cl is axial in more than 99.9% of the molecules, because tert-butyl holds the equatorial place
  check: "1 ÷ 1,700 is about 0.06%, which is the share left with Cl equatorial."
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/ladder/rung-3-a-group-that-locks-the-ring
- title: 'Rung 4: three groups'
  q: A ring has tert-butyl up on carbon 1, CH₃ up on carbon 3 and CH₃ down on carbon 5. Describe the favored chair and give its sum. The A-values are 20.5 kJ/mol for tert-butyl and 7.3 for CH₃.
  steps:
  - do: 'Chair A, with the axial bonds of carbons 1, 3 and 5 pointing up: tert-butyl axial, CH₃ on carbon 3 axial, CH₃ on carbon 5 equatorial.'
    because: An up group is axial there and a down group is equatorial.
  - do: 'Chair B: tert-butyl equatorial, CH₃ on carbon 3 equatorial, CH₃ on carbon 5 axial. Sum 7.3.'
    because: The flip exchanges all three.
  - do: Chair A has a sum of 20.5 + 7.3 = 27.8, and in truth more.
    because: Its two axial groups stand on the same face and press on each other, which the sum leaves out.
  a: 'Chair B: tert-butyl and the CH₃ on carbon 3 equatorial, the CH₃ on carbon 5 axial, sum 7.3 kJ/mol'
  check: 'No chair can reach 0: carbons 3 and 5 are a 1,3 pair with groups on opposite faces, and a trans-1,3 pair always has one axial group. Chair B pays for the CH₃ on carbon 5 alone, 7.3, against 27.8 for chair A.'
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/ladder/rung-4-three-groups
```

## Flash cards

```quarry-flash
- q: What crowds an axial group on carbon 1 when it is the only group on the ring?
  a: The axial bonds on carbons 3 and 5, which stand on the same face, and the H atoms on them.
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/flash/what-crowds-an-axial-group-on
- q: What does an A-value tell you?
  a: The energy gap between the chair with the group axial and the chair with it equatorial.
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/flash/what-does-an-a-value-tell-you
- q: Which disubstituted rings can have both groups equatorial?
  a: trans-1,2, cis-1,3 and trans-1,4.
  id: organic-chemistry/alkanes-conformations-and-chirality/substituents-on-a-chair/flash/which-disubstituted-rings-can-have-both
```
