---
id: "7d904cc5-7320-5dbf-9023-a5c1a8550317"
slug: stress-strain-folds-and-faults
title: Stress, strain, folds, and faults
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Stress, strain, folds, and faults

## In plain words

Push the two ends of a rug together and it wrinkles. Bend a cold candy bar and it snaps. Rock does both. **Stress** is force spread over an area: a pull, a squeeze or a sideways drag on each patch of rock. **Strain** is the change of shape that follows. Cold rock near the surface tends to break, and a break along which the two sides have moved is a **fault**. Hot rock deep down tends to bend slowly without breaking, and its wrinkles are folds. A fold with the oldest layer in its core is an **anticline**, and one with the youngest layer in its core is a **syncline**. Standing upright, the first is an arch and the second a trough. Each kind of stress leaves its own kind of break or bend, so a rock face holds clues to how the crust was pushed or pulled long ago.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        "y": 22
      - x: 3.9
        "y": 24.8
      - x: 7.7
        "y": 27.5
      - x: 11.6
        "y": 30
    encoding:
      x:
        field: x
        type: quantitative
        title: Distance (m)
        scale:
          domain:
          - 0
          - 120
      "y":
        field: "y"
        type: quantitative
        title: Height (m)
        scale:
          domain:
          - 0
          - 40
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 62.7
          "y": 30
        - x: 68.2
          "y": 26.2
        - x: 73.6
          "y": 22.8
        - x: 79.1
          "y": 20.2
        - x: 84.5
          "y": 18.6
        - x: 90
          "y": 18
        - x: 95.5
          "y": 18.6
        - x: 100.9
          "y": 20.2
        - x: 106.4
          "y": 22.8
        - x: 111.8
          "y": 26.2
        - x: 117.3
          "y": 30
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 73.3
          "y": 30
        - x: 79.1
          "y": 27.2
        - x: 84.5
          "y": 25.6
        - x: 90
          "y": 25
        - x: 95.5
          "y": 25.6
        - x: 100.9
          "y": 27.2
        - x: 106.7
          "y": 30
    - mark: line
      data:
        values:
        - x: 48.4
          "y": 30
        - x: 53.5
          "y": 26.7
        - x: 58.6
          "y": 23
        - x: 63.7
          "y": 19.3
        - x: 68.8
          "y": 15.7
        - x: 74
          "y": 12.7
        - x: 79.1
          "y": 10.2
        - x: 84.2
          "y": 8.6
        - x: 89.3
          "y": 8
        - x: 94.4
          "y": 8.4
        - x: 99.5
          "y": 9.7
        - x: 104.7
          "y": 11.9
        - x: 109.8
          "y": 14.9
        - x: 114.9
          "y": 18.3
        - x: 120
          "y": 22
    - mark: text
      data:
        values:
        - x: 30
          "y": 18
          label: "1 oldest"
        - x: 64
          "y": 21
          label: "2"
        - x: 90
          "y": 10
          label: "2"
        - x: 90
          "y": 20
          label: "3"
        - x: 90
          "y": 26.2
          label: "4"
      encoding:
        text:
          field: label
    - mark: text
      data:
        values:
        - x: 30
          "y": 31
          label: anticline
        - x: 90
          "y": 31
          label: syncline
      encoding:
        text:
          field: label
    - mark: line
      data:
        values:
        - x: 0
          "y": 30
        - x: 120
          "y": 30
caption: Folded layers under ground worn flat at 30 m. Layer 1, the oldest, reaches the ground in the middle of the anticline. In the middle of the syncline lies a sliver of layer 4, the youngest, above the dotted line.
```

![Height (m) by Distance (m). 5 lines make the drawing. Marked: 1 oldest, 2, 2, 3, 4, anticline and syncline.](./assets/diagrams/stress-strain-folds-and-faults-picture-1.svg)

## Why it works

A squeeze shortens the crust, and near the surface rock gets shorter by stacking up or wrinkling. A pull lengthens it, and there rock gets longer by letting blocks drop. So the shape points back to the stress. When continents collide, the squeeze lasts for tens of millions of years: slabs ride over one another, layers fold, and a mountain range rises. An episode of mountain building like this is an **orogeny**. Wear a fold flat and its ages point back as well. An arch lifts old layers into the middle, and a trough keeps the youngest layers there.

## The rule

Where the crust is stretched (**tension**, a pull), **normal faults** form: the hanging wall moves down. Where it is shortened (**compression**, a squeeze), folds and **reverse faults** form: the hanging wall moves up. A reverse fault with a **dip**, its slope below level, of 45° or less is called a **thrust fault** here. The line at 45° is a convention. Where two blocks are dragged past each other (**shear**), **strike-slip faults** form. These are the three pure motions, and a real fault can mix them. Cross an upright fold that is worn flat, at a right angle to its length: the oldest layer lies in the middle if it is an anticline, and the youngest if it is a syncline.

## How to do it

1. Bent or broken? If a layer curves on without a gap, it is folded. If it stops at a break and goes on at another place across the break, it is faulted. A layer can also thin out or be worn away, so look for the break itself.
2. For a sloping fault, find the block that lies over the slope. That is the hanging wall.
3. Scratches that run up and down the slope of the fault show that the blocks slid that way. Then compare one level layer on both sides. Hanging wall lower: normal. Hanging wall higher: reverse, or thrust at 45° or less.
4. If a road or a stream is shifted sideways, stand on one side and look across. The far side has moved to your right (right-lateral) or to your left (left-lateral).
5. For an upright fold worn flat, walk across it and compare ages: oldest in the middle, anticline; youngest in the middle, syncline.
6. Name the stress last: pull, squeeze or drag.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/example
title: An ash layer in two pieces
q: The picture shows a quarry wall seen from the south. A fault slopes down to the east at 60°. Scratches on the fault run straight down its slope. A level white ash layer meets it at a height of 212 m on the west side and at 187 m on the east side. Which side is the hanging wall, what kind of fault is it, what stress made it, and how far did the layer drop?
visual:
  kind: vega_lite
  given: true
  params:
    spec:
      data:
        values:
        - x: 0
          "y": 212
        - x: 50
          "y": 212
      encoding:
        x:
          field: x
          type: quantitative
          title: West to east (m)
          scale:
            domain:
            - 0
            - 120
        "y":
          field: "y"
          type: quantitative
          title: Height (m)
          scale:
            domain:
            - 160
            - 236
      layer:
      - mark: line
      - mark:
          type: line
          strokeDash:
          - 5
          - 3
        data:
          values:
          - x: 36.1
            "y": 236
          - x: 80
            "y": 160
      - mark: text
        data:
          values:
          - x: 20
            "y": 212
            label: ash, 212 m
          - x: 98
            "y": 187
            label: ash, 187 m
          - x: 86
            "y": 166
            label: fault
        encoding:
          text:
            field: label
      - mark: line
        data:
          values:
          - x: 64.4
            "y": 187
          - x: 120
            "y": 187
      width: 242
      height: 154
  caption: The quarry wall, drawn to scale. The dashed line is the fault, sloping down to the east at 60°. The solid lines are the two pieces of the ash layer.
steps:
- do: The east side is the hanging wall.
  because: The fault slopes down to the east, so the rock over the slope is the rock on the east.
- do: The hanging wall moved down.
  because: 'The same layer is lower in the east: 187 m against 212 m.'
- do: So it is a normal fault, made by a pull.
  because: A hanging wall drops when the crust is stretched and room opens under it.
- do: The layer dropped 212 − 187 = 25 m.
  because: The drop is the difference in height of one layer across the fault.
a: The east side is the hanging wall. It is a normal fault made by tension, and the layer dropped 25 m.
check: 'Undo the motion: slide the east block back up the slope by 25 m of height, and the two pieces of ash meet at 212 m. The blocks end up closer together, so the fault did stretch the crust.'
```

## The trap

Naming a fault by which side of a shifted layer stands higher before you have found the hanging wall. A layer that stands higher on the east means a normal fault if the fault slopes down to the west, and a reverse fault if it slopes down to the east. Find the block over the slope first, and compare one layer on both sides, not the height of the ground.

## Other ways to see it

```quarry-ways
- label: As a miner in a tunnel
  text: 'Most faults slope. Picture a tunnel dug along the slope of one. The rock over your head, where you would hang a lamp, is the **hanging wall**. The rock under your feet is the footwall. Every sloping fault has both, whichever side has moved. Name the fault by what the hanging wall did, next to the footwall: down, up or sideways.'
  visual:
    kind: value_rows
    params:
      headings:
      - Fault
      - Stress
      - Block
      rows:
      - - Normal
        - pull
        - drops
      - - Reverse
        - squeeze
        - rises
      - - Strike-slip
        - drag
        - slides
      focus: []
    caption: 'For a sloping fault, what the hanging wall does hints at the stress: it drops under a pull, rises under a squeeze, and slides sideways under a drag. An upright fault has no hanging wall.'
- label: By making room
  text: 'Pull two blocks apart and the block that leans on the slope slides down into the space: the crust gets longer, and that is a normal fault. Squeeze them and the same block has to ride up the slope: the crust gets shorter, and that is a reverse fault. Drag one past the other and nothing rises or falls: that is a strike-slip fault. Deep down, the weight of the rock above squeezes from every side. There a pull means that the squeeze from the sides is weaker than that weight, and a squeeze means that it is stronger.'
- label: Break or bend
  text: 'At first rock is springy, or elastic: let go and it returns to its shape. Past its limit it either snaps, which is called brittle, or flows into a new shape, which is called ductile. Heat, the squeeze of deep burial and slow pushing all favor flowing. In much continental crust the change comes some 10 to 15 km down, which is why most earthquakes there start above that depth.'
```

## Common mistakes

```quarry-counter
- wrong: An anticline is a hill and a syncline is a valley.
  why: The names describe the bend in the layers. Rivers and ice shape the ground later, and a syncline of hard rock can end up as a ridge.
  right: 'Go by the layers: oldest in the core, anticline; youngest in the core, syncline.'
- wrong: A dome, layers pushed up in the shape of an upside-down bowl, has the youngest rock in its middle.
  why: The middle is lifted most. Where such a dome has been worn flat, the cut goes down to the deepest layer there, and deeper means older.
  right: Worn flat, a dome shows its oldest rock in the middle. A basin, a bowl the right way up, shows its youngest there.
- wrong: Stress and strain are two words for one thing.
  why: Stress is the push, force over area. Strain is how much the shape changes. Rock can be under great stress and hardly change at all.
  right: Stress is the cause and strain is the result.
```

## Tips

- Anticline: an A-shaped arch, with ancient rock in the middle.
- Hang a lamp on the hanging wall and put your feet on the footwall.
- Bands that repeat in mirror order hint at a fold. Bands that repeat in the same order hint at a fault that has brought them up twice. Check the slopes of the layers, and look for a break.

## Reminders

```quarry-remind
- skill: Relative dating and stratigraphy
  text: 'Once you know which layers are older, you can name a fold that has been worn flat: oldest in the middle is an anticline, youngest in the middle is a syncline.'
- skill: Metamorphic rocks and P-T facies
  text: Deep burial heats rock and squeezes it from all sides. The same rock that snaps near the surface can bend and flow down there.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/ladder/rung-1-name-it-from-the-motion
  title: 'Rung 1: name it from the motion'
  q: A fault slopes down to the west at 30°. The rock on its west side has moved straight up the slope and now stands 4 m higher. Name the fault and the stress.
  steps:
  - do: The west side is the hanging wall.
    because: The fault slopes down to the west, so the rock over the slope is on the west.
  - do: It moved up, so the fault is a reverse fault, and at 30° it is a thrust fault.
    because: A thrust fault is a reverse fault that dips 45° or less.
  a: A thrust fault, made by compression
  check: A hanging wall that rides up a slope ends over ground it did not cover before, so the crust got shorter. That takes a squeeze.
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/ladder/rung-2-a-shifted-canal
  title: 'Rung 2: a shifted canal'
  q: 'A straight canal ran north and crossed a fault that runs east to west. After an earthquake you stand on the south side and look north along the canal: the far part now starts 6 m to your left, at the same height as before. Name the fault. What does someone on the north side see, looking south?'
  steps:
  - do: The sides slid past each other, so it is a strike-slip fault, and it is left-lateral.
    because: Seen from the south side, the far side moved to the left.
  - do: The north side moved west, so next to it the south side moved east. Looking south, east is on the left.
    because: Turning around swaps left and right, and the other block moved the other way. The two swaps cancel.
  a: A left-lateral strike-slip fault. The person on the north side also sees the far part shifted 6 m to the left.
  check: Lay two sheets of paper edge to edge, slide them, and look from each side in turn. The far sheet has moved the same way both times.
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/ladder/rung-3-a-fold-worn-flat
  title: 'Rung 3: a fold worn flat'
  q: Walking east over level ground you cross bands of rock that run north and south. They are 380, 400, 430, 400 and 380 million years old. No fault is found, and no layer is upside down. Name the fold. Which way do the layers slope on its west side?
  steps:
  - do: The oldest band, 430, is in the middle, and the others repeat in mirror order.
    because: With no fault and no layer upside down, mirror order points to a fold, and the middle band tells which kind.
  - do: It is an anticline.
    because: An arch lifts the deepest, oldest layer highest, so wearing the arch flat lays that layer bare in the middle.
  - do: On the west side the layers slope down to the west.
    because: In an arch both sides slope away from the middle.
  a: An anticline; on its west side the layers slope down to the west
  check: 'Go west from the middle. The layers slope down that way, so ever higher and younger layers reach the ground: 430, then 400, then 380, as in the question.'
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/ladder/rung-4-old-rock-on-top
  title: 'Rung 4: old rock on top'
  q: A drill goes down through limestone 500 million years old and then into shale 440 million years old. Graded layers show that both are the right way up. Between them lies a band of crushed rock that slopes at 20°, with scratches that run up and down the slope. Before this fault moved, both rocks lay in level, unbroken layers, and nothing else has folded or broken them. How can older rock lie on younger rock?
  steps:
  - do: Rule out a stack rolled over by folding.
    because: In a stack turned upside down the graded layers would be upside down too, and they are not.
  - do: The band of crushed rock is a fault, and along it the limestone was carried up and over the shale.
    because: Rock is ground up where two blocks slide past each other. Laid down in order, the older rock was below. It is now above and the right way up, so it was moved there as a slab.
  - do: 'Older rock pushed up over younger rock means that the hanging wall moved up: a thrust fault.'
    because: The drill passed through the hanging wall first. Its rock is the older, and in level layers older rock starts out deeper. So it came from deeper down and moved up the slope. So the fault is a reverse fault, and at 20°, less than 45°, it is a thrust fault.
  a: A thrust fault pushed the older limestone up and over the shale. The stress was compression.
  check: Superposition is not broken. It speaks of layers as they were laid down, and a fault moved these afterward.
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/flash/orogeny
  q: orogeny
  a: An episode of mountain building
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/flash/the-hanging-wall-moved-down-which
  q: The hanging wall moved down. Which fault, and which stress?
  a: A normal fault, made by tension (a pull).
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/flash/what-makes-a-reverse-fault-a
  q: What makes a reverse fault a thrust fault?
  a: A dip of 45° or less.
- id: geology/deep-time-structure-and-earthquakes/stress-strain-folds-and-faults/flash/a-fold-worn-flat-shows-its
  q: An upright fold worn flat shows its youngest layer in the middle. Which fold is it?
  a: A syncline. A trough keeps the youngest layers in the middle.
```
