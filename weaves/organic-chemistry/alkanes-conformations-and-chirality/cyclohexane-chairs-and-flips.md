---
id: ac72248a-d486-5e9e-96bc-26343665ea90
slug: cyclohexane-chairs-and-flips
title: Draw a cyclohexane chair and flip it
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Draw a cyclohexane chair and flip it

## In plain words

A ring of six carbons can fold so that almost nothing in it is strained. Lift one end, lower the other, and from the side it looks like a lounge chair. This is the **chair conformation**. Each carbon in it has two bonds left for other groups. One stands straight up or straight down and is called **axial**. The other points outward, close to level, and is called **equatorial**. The chair can also snap into a second chair, a **ring flip**, in which the raised end goes down and the lowered end goes up. In a flip every axial group turns equatorial and every equatorial group turns axial, but a group on the upper face of the ring stays on the upper face.

## Picture

```quarry-visual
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
caption: The chair from the side, built from the ideal angles. The six axial bonds, a, point straight up or straight down in turn. The six equatorial bonds, e, point outward. Distances are in ångströms, Å; a carbon-carbon bond is about 1.5 Å long.
```

![A chair, seen from the side. distance (Å) by distance (Å). 18 lines make the drawing. Marked: a, e, a, e, a, e, a, e, a, e, a and e.](./assets/diagrams/cyclohexane-chairs-and-flips-picture-1.svg)

## Why it works

The chair pays almost nothing of either cost of the last lesson. Its angles are all close to 109.5°, so there is hardly any angle strain. Look along any bond of the ring as a Newman projection and the bonds stand 60° apart, staggered, so there is hardly any torsional strain. The flip only turns single bonds and breaks none. It passes a strained shape about 43 kJ/mol up, on the order of 100,000 times each second at room temperature. Up stays up because each carbon has one upper bond and one lower bond. The flip changes which of the two is axial. It moves no group from one to the other.

## The rule

On each carbon of a chair one bond points up and one points down. Axial bonds alternate around the ring: up, down, up, down, up, down. The equatorial bond of a carbon leans the opposite way from its axial bond.
A **ring flip** exchanges axial and equatorial on every carbon. It keeps up and down, so two groups on the same face (**cis**) stay cis, and two groups on opposite faces (**trans**) stay trans.

## How to do it

1. Draw two parallel lines that slant down to the right, the second a little lower and shifted to the right. Join their left ends with a V that points down and left, and their right ends with a V that points up and right. That is the ring.
2. Number the carbons in order around the ring.
3. At each corner that points up, draw the axial bond straight up. At each corner that points down, draw it straight down.
4. Draw each equatorial bond outward, leaning the other way from the axial bond. It runs parallel to the two ring bonds that begin one carbon away.
5. Place the groups: a wedge in the flat drawing means up, a dash means down. If the axial bond of that carbon points the way you need, the group is axial. If not, it is equatorial.
6. To flip, draw the other chair, keep each up or down, and exchange axial and equatorial.

## Table

```quarry-table
head:
- Carbon
- A group that is up, chair A
- The same group, chair B
rows:
- - "1"
  - axial
  - equatorial
- - "2"
  - equatorial
  - axial
- - "3"
  - axial
  - equatorial
- - "4"
  - equatorial
  - axial
- - "5"
  - axial
  - equatorial
- - "6"
  - equatorial
  - axial
```

## Worked example

```quarry-example
title: From a flat ring to two chairs
q: In the flat drawing of trans-2-methylcyclohexanol, carbon 1 has OH on a wedge and carbon 2 has CH₃ on a dash. Place both groups on chair A, where the axial bond of carbon 1 points up. Then flip.
steps:
- do: OH is up and CH₃ is down.
  because: A wedge comes toward you, the upper face. A dash goes away, the lower face.
- do: 'Carbon 1: its axial bond points up, so OH is axial.'
  because: The group needs the bond that points up, and here that is the axial one.
- do: 'Carbon 2: its axial bond points down, so CH₃ is axial as well.'
  because: Axial bonds alternate around the ring, and CH₃ needs the bond that points down.
- do: 'Flip: OH equatorial and up, CH₃ equatorial and down.'
  because: The flip exchanges axial and equatorial and leaves up and down alone.
a: |-
  Chair A: both groups axial.
  Chair B: both groups equatorial.
check: Use the table. An up group on carbon 1 is axial in chair A. An up group on carbon 2 would be equatorial there, so a down group on carbon 2 is axial. Both routes agree. In chair B the axial bond of carbon 1 points down and that of carbon 2 up, so OH, up, and CH₃, down, are both on equatorial bonds.
id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/example
```

## The trap

Moving a group from the upper face to the lower face when you draw the flipped chair. The axial bond on that carbon now points down, so it is tempting to hang the group there. An up group goes on the bond that points up, which is now the equatorial one.

## Other ways to see it

```quarry-ways
- label: As a globe
  text: 'Imagine the ring lying around the middle of a globe. The axial bonds run parallel to the axis, toward the poles: three north, three south, taking turns. The equatorial bonds point out around the equator. The names come from this picture.'
- label: As two labels on one group
  text: Give each group two labels. The first says up or down, and it never changes while the bonds hold. The second says axial or equatorial, and it changes with every flip. A common mistake with chairs is to let the first label change.
- label: As an umbrella in the wind
  text: A gust turns an umbrella inside out. No rib breaks and every rib keeps its place around the handle, yet each one now leans the other way. A ring flip does this to the bonds of the ring.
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
    caption: One CH₃ group before and after a ring flip. On the left it is axial and up. On the right it is equatorial and leans up. The H on the same carbon goes from equatorial to axial and points down both times. The ring is drawn in ångströms, Å, and the bonds to CH₃ and H are a sketch, not to scale.
```

## Common mistakes

```quarry-counter
- wrong: A ring flip turns a cis compound into the trans compound.
  why: To go from cis to trans you would have to break a bond and make it again on the other face. A flip breaks nothing.
  right: After a flip a cis compound is the same cis compound in its other chair.
- wrong: All six axial bonds point up.
  why: Neighboring corners of a chair point opposite ways, and each axial bond follows its corner.
  right: Three axial bonds point up and three point down, in turn.
```

## Tips

- Axial: along the axis. Equatorial: around the equator.
- A good sketch has three pairs of parallel ring bonds. If yours has not, the equatorial bonds will come out wrong.
- Check a flip by reading only the words up and down. They must match the first chair.

## Reminders

```quarry-remind
- skill: Measure the strain of a ring
  text: A flat hexagon would have corners of 120°, too wide for a carbon with four single bonds. Folding brings them to about 109.5°.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one group'
  q: In chair A the axial bond of carbon 1 points up. A group on carbon 3 is down. Is it axial or equatorial?
  steps:
  - do: Carbon 3 has its axial bond pointing up, like carbon 1.
    because: The axial bonds alternate, so carbons 1, 3 and 5 match.
  - do: 'The group is down, so it is on the other bond: equatorial.'
    because: Each carbon has one bond up and one bond down.
  a: Equatorial
  check: The table lists an up group on carbon 3 as axial, so a down group there is the opposite.
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/ladder/rung-1-one-group
- title: 'Rung 2: two groups on one face'
  q: cis-1,2-Dichlorocyclohexane has both Cl atoms up. Describe both chairs.
  steps:
  - do: 'Chair A: Cl on carbon 1 is axial, Cl on carbon 2 is equatorial.'
    because: Both are up. The axial bond is up on carbon 1 and down on carbon 2.
  - do: 'Chair B: Cl on carbon 1 is equatorial, Cl on carbon 2 is axial.'
    because: The flip exchanges the two kinds on every carbon.
  a: Each chair has one axial and one equatorial Cl, and both stay up
  check: 'Two flips must bring back the start: axial and equatorial, then equatorial and axial, then axial and equatorial again.'
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/ladder/rung-2-two-groups-on-one-face
- title: 'Rung 3: across the ring'
  q: Can the two groups of a cis-1,4 ring ever be equatorial at the same time?
  steps:
  - do: 'Chair A, both groups up: axial on carbon 1, equatorial on carbon 4.'
    because: Carbon 4 is three steps from carbon 1, an odd number, so its axial bond points the other way.
  - do: 'Chair B: equatorial on carbon 1, axial on carbon 4.'
    because: The flip exchanges both.
  a: No. One is axial and one is equatorial in each chair.
  check: 'With both groups down, chair A gives equatorial on carbon 1 and axial on carbon 4. The pattern is the same: one of each.'
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/ladder/rung-3-across-the-ring
- title: 'Rung 4: three groups'
  q: Carbons 1, 3 and 5 of a ring each carry a CH₃ group, all on the upper face. Describe both chairs and say which one is crowded.
  steps:
  - do: 'Chair A: all three are axial and stand side by side above the ring.'
    because: The axial bonds of carbons 1, 3 and 5 all point up.
  - do: 'Chair B: all three are equatorial.'
    because: The flip exchanges all of them at once.
  - do: Chair A is crowded.
    because: Three CH₃ groups share the space over one face, while in chair B they point away from each other.
  a: Chair A has three axial CH₃ groups and is crowded. Chair B has three equatorial ones.
  check: The groups are up in both chairs, so this is one compound in two shapes and not two compounds. In chair A the axial bonds of carbons 1, 3 and 5 point up, where the groups are, and in chair B they point down.
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/ladder/rung-4-three-groups
```

## Flash cards

```quarry-flash
- q: What does a ring flip change, and what does it keep?
  a: It exchanges axial and equatorial on every carbon. It keeps up and down, so cis stays cis and trans stays trans.
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/flash/what-does-a-ring-flip-change
- q: Which way do the axial bonds of carbons 1 to 6 point?
  a: 'They alternate: up, down, up, down, up, down, or the other way round in the flipped chair.'
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/flash/which-way-do-the-axial-bonds
- q: Why does a chair have almost no torsional strain?
  a: Along every ring bond the neighboring bonds are staggered, 60° apart.
  id: organic-chemistry/alkanes-conformations-and-chirality/cyclohexane-chairs-and-flips/flash/why-does-a-chair-have-no
```

## More pictures

```quarry-visuals
- kind: vega_lite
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
  caption: The same ring with its carbons numbered. Corners 1, 3 and 5 point up, and corners 2, 4 and 6 point down.
```

![Cyclohexane from the side. distance (Å) by distance (Å). 6 lines make the drawing. Marked: 1, 2, 3, 4, 5 and 6.](./assets/diagrams/cyclohexane-chairs-and-flips-picture-2.svg)
