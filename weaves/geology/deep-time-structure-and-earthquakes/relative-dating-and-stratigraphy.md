---
id: "766dfa45-07c2-5c63-ad09-c1edb2e63ace"
slug: relative-dating-and-stratigraphy
title: Relative dating and stratigraphy
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Relative dating and stratigraphy

## In plain words

Drop each day's newspaper on a pile and the oldest ends up at the bottom. Layers of sand and mud settle the same way, so a stack of rock layers that nobody has turned over is a record in order, oldest first. Putting events in order, without saying how many years ago they happened, is called **relative dating**. Geologists call the layers **strata**, and the study of them stratigraphy. Layers are not the only clue. A crack that cuts through a layer came after it, and a pebble inside a layer is older than the layer. Where erosion wore rock away before new layers covered it, the buried surface is an **unconformity**: a gap in the record.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        "y": 30
      - x: 100
        "y": 30
    encoding:
      x:
        field: x
        type: quantitative
        title: Distance (m)
        scale:
          domain:
          - 0
          - 100
      "y":
        field: "y"
        type: quantitative
        title: Height (m)
        scale:
          domain:
          - 0
          - 50
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 0
          "y": 24
        - x: 40
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 20
          "y": 30
        - x: 70
          "y": 0
    - mark: line
      data:
        values:
        - x: 0
          "y": 39
        - x: 100
          "y": 39
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 50
          "y": 30
        - x: 100
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 80
          "y": 30
        - x: 100
          "y": 18
    - mark: line
      data:
        values:
        - x: 0
          "y": 48
        - x: 100
          "y": 48
    - mark: text
      data:
        values:
        - x: 20
          "y": 40.5
          label: younger, level
        - x: 82
          "y": 31.5
          label: worn surface
        - x: 27
          "y": 14
          label: older
        - x: 57
          "y": 13
          label: tilted
      encoding:
        text:
          field: label
caption: An angular unconformity from the side. The dashed and dotted layers were laid down level, tilted, and worn flat at 30 m. The level layers on top came last.
```

![Height (m) by Distance (m). 7 lines make the drawing. Marked: younger, level, worn surface, older and tilted.](./assets/diagrams/relative-dating-and-stratigraphy-picture-1.svg)

## Why it works

Each rule rests on what has to be there first. Sediment needs a surface to land on, so the floor is older than what covers it. Fine grains that sink through quiet water cover the floor evenly, in wide and nearly level sheets. You cannot cut or bake a rock that does not exist yet, and a pebble cannot be buried before it breaks loose. None of this needs a clock, which is why geologists knew the order of Earth's main groups of layers long before anyone could measure the age of a rock in years.

## The rule

In an unbroken stack of layers that is the right way up, lower is older. A fault, a dike or an erosion surface is younger than everything it cuts (**cross-cutting relationships**) and older than the first layer that was laid down across it. A fragment is older than the rock that holds it (**inclusions**).

## How to do it

1. Check which way was up. Grains in many layers get finer upward, and mud cracks narrow downward.
2. List the layers from the lowest to the highest.
3. Put each fault and dike after the youngest rock it cuts and before the oldest layer that was laid down across its worn top.
4. Put tilting and folding after the youngest layer that is tilted and before the oldest level layer that was laid down on the worn edges of the tilted ones.
5. Put each erosion surface after everything it cuts and before the layer that lies on it.
6. Go back over the list and test it against each contact in turn. Where no contact settles two events, say so.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/example
title: Eight events in one cliff
q: The picture shows a sea cliff. Sandstone lies on granite; it is not baked, and its lowest part holds rounded pebbles of that granite. Shale lies on the sandstone. A fault has shifted all three by 8 m. A basalt dike runs up through all three and crosses the fault without a break. A level erosion surface cuts off the shale, the fault and the dike, and gravel lies on it that holds pebbles worn from this dike. List the events, oldest first.
visual:
  kind: vega_lite
  given: true
  params:
    spec:
      data:
        values:
        - x: 0
          "y": 46
        - x: 100
          "y": 46
      encoding:
        x:
          field: x
          type: quantitative
          title: Distance (m)
          scale:
            domain:
            - 0
            - 100
        "y":
          field: "y"
          type: quantitative
          title: Height (m)
          scale:
            domain:
            - 0
            - 50
      layer:
      - mark: line
      - mark:
          type: line
          strokeDash:
          - 5
          - 3
        data:
          values:
          - x: 42
            "y": 0
          - x: 42.01
            "y": 18.1
      - mark:
          type: line
          strokeDash:
          - 2
          - 2
        data:
          values:
          - x: 13.2
            "y": 0
          - x: 63.2
            "y": 38
      - mark: line
        data:
          values:
          - x: 0
            "y": 38
          - x: 100
            "y": 38
      - mark:
          type: line
          strokeDash:
          - 5
          - 3
        data:
          values:
          - x: 42
            "y": 21.9
          - x: 42.01
            "y": 38
      - mark:
          type: line
          strokeDash:
          - 2
          - 2
        data:
          values:
          - x: 18.2
            "y": 0
          - x: 68.2
            "y": 38
      - mark: line
        data:
          values:
          - x: 0
            "y": 10
          - x: 26.4
            "y": 10
      - mark: text
        data:
          values:
          - x: 12
            "y": 39
            label: gravel
        encoding:
          text:
            field: label
      - mark: text
        data:
          values:
          - x: 88
            "y": 21
            label: sandstone
        encoding:
          text:
            field: label
      - mark: line
        data:
          values:
          - x: 31.4
            "y": 10
          - x: 42
            "y": 10
      - mark: text
        data:
          values:
          - x: 12
            "y": 27
            label: shale
        encoding:
          text:
            field: label
      - mark: text
        data:
          values:
          - x: 75
            "y": 6
            label: granite
        encoding:
          text:
            field: label
      - mark: line
        data:
          values:
          - x: 42
            "y": 18
          - x: 100
            "y": 18
      - mark: text
        data:
          values:
          - x: 12
            "y": 13
            label: sandstone
        encoding:
          text:
            field: label
      - mark: text
        data:
          values:
          - x: 36
            "y": 32
            label: fault
        encoding:
          text:
            field: label
      - mark: line
        data:
          values:
          - x: 0
            "y": 22
          - x: 42
            "y": 22
      - mark: text
        data:
          values:
          - x: 33
            "y": 1
            label: granite
        encoding:
          text:
            field: label
      - mark: text
        data:
          values:
          - x: 26
            "y": 16
            label: dike →
        encoding:
          text:
            field: label
      - mark: line
        data:
          values:
          - x: 42
            "y": 30
          - x: 52.7
            "y": 30
      - mark: text
        data:
          values:
          - x: 88
            "y": 32
            label: shale
        encoding:
          text:
            field: label
      - mark: text
        data:
          values:
          - x: 85
            "y": 39
            label: worn surface
        encoding:
          text:
            field: label
      - mark: line
        data:
          values:
          - x: 57.7
            "y": 30
          - x: 100
            "y": 30
  caption: The cliff from the side. The dashed upright line at 42 m is the fault, and the pair of dotted lines is the dike. The older lines stop at the dike because the dike cuts them. The level line at 38 m is the erosion surface.
steps:
- do: 'Start at the bottom: granite, then erosion, then sandstone, then shale.'
  because: The sandstone lies on worn granite and holds rounded pieces of it, so the granite was already laid bare when the sand came. It did not push in from below later. Shale lies on the sandstone, so it is younger.
- do: Next comes the fault.
  because: It shifts the granite, the sandstone and the shale, so all three were there when it moved.
- do: After the fault comes the dike.
  because: The dike crosses the fault without a break. Had the fault moved later, it would have shifted the dike too.
- do: Last come erosion and then gravel.
  because: The erosion surface cuts the shale, the fault and the dike, and the gravel lies on that surface with pieces of the dike in it.
a: Granite, erosion, sandstone, shale, fault, basalt dike, erosion, gravel. The two erosion surfaces are unconformities; the lower one, on granite, is a nonconformity.
check: 'Read the contacts one by one: sandstone on worn granite, shale on sandstone, fault through shale, dike across the fault, erosion across the dike, gravel on the erosion surface. Each contact puts one event after the one before it in the list, so no other order of these eight events fits.'
```

## The trap

Calling the lowest layer the oldest without checking which way was up. Where mountains form, folds can roll a stack right over, and then the oldest layer lies on top. Look at the grains and the mud cracks before you trust the pile.

## Other ways to see it

```quarry-ways
- label: As a pile
  text: 'Three rules for layers go back to a book Nicolaus Steno published in 1669, so they are called Steno''s laws. **Superposition**: in a stack that has not been turned over, each layer is younger than the one under it. **Original horizontality**: most sediment settles in nearly level sheets, so a steep tilt of a whole stack was most likely added later. **Lateral continuity**: a sheet runs on sideways until it thins out or meets a barrier, so layers on two sides of a valley may once have been one. The same rock, the same fossils and the same place in the order speak for it, though one layer can change its rock and its fossils from place to place.'
- label: As scars and scraps
  text: 'A cut is younger than what it cuts. That holds for a **fault** (a break along which the two sides have moved) and for a **dike** (a sheet of once-molten rock that runs across layers). A sill is a sheet squeezed in between two layers. Molten rock also bakes the rock it touches, so whatever is baked was there first. A scrap is older than what holds it: a pebble had to break off its parent rock before a new layer could bury it.'
- label: As missing pages
  text: An unconformity gets its name from the rock below it and from how that rock lies against the layers above. Lower layers that meet the upper ones at an angle, because they were tilted or folded and worn off first, make an **angular unconformity**. Layers under other layers that lie parallel to them, with a stretch of time missing between the two, make a **disconformity**, which is hard to spot because the pages on both sides of the gap look alike. Granite or metamorphic rock under layers makes a **nonconformity**.
  visual:
    kind: value_rows
    params:
      headings:
      - Name
      - Rock below
      rows:
      - - Angular
        - tilted layers
      - - Disconformity
        - parallel layers
      - - Nonconformity
        - granite, gneiss
      focus:
      - 1
    caption: 'Look under the gap to name it. At Siccar Point in Scotland the lower layers stand almost on end: an angular unconformity.'
```

## Strategy

```quarry-strategy
title: What does this contact say?
steps:
- 'Take one contact at a time: two rocks that touch, or a break and a rock.'
- Ask the questions in order and write down which side is older.
- Join the small answers into one list.
flow:
- ask: Does one of them cut across the other?
  "yes": The one that cuts is younger.
  "no": Go on.
- ask: Does one hold pieces of the other?
  "yes": The pieces are from the older rock.
  "no": Go on.
- ask: Is the lower rock an igneous one, and is the upper rock baked where the two touch?
  "yes": The lower rock was molten and pushed in later, so it is younger.
  "no": 'If both are layers of sediment and the right way up, the lower one is older. If the lower rock was once molten, look for a worn surface or for pieces of it in the upper rock: either one makes it older. With no such sign this contact does not settle the order.'
```

## Common mistakes

```quarry-counter
- wrong: Sandstone that lies on granite is always the younger of the two.
  why: Granite starts as molten rock that pushes in from below. If it came up under sandstone that was already there, the granite is the younger rock.
  right: Look at the contact. Baked sandstone means the granite came later. Pebbles of that granite in the sandstone mean the granite came first.
- wrong: An unconformity stands for a time when nothing happened.
  why: Layers may have been laid down during the gap and then stripped off again, along with part of what was under them. Only the record is missing.
  right: It stands for time that the rocks at this place do not record. Layers of that age may be found somewhere else.
```

## Tips

- Baked below, with an old open-air skin on top: a lava flow. Baked on both sides: a sheet squeezed in later.
- Two events that never touch may have no order you can prove. Saying so is part of the answer.
- Thin sloping lines inside a single layer of sandstone formed on the front of a ripple or a dune. They do not mean that the layer itself was tilted.

## Reminders

```quarry-remind
- skill: Weathering, soils, and sediments
  text: 'Mud cracks show which way was up when a layer formed, because they narrow downward. Most graded beds show it too: as a rule their grains get finer upward.'
- skill: Earth's origin and geobiology
  text: The Paleozoic, Mesozoic and Cenozoic eras are stretches of the layered record that were put in order by the rules of this lesson. Mass extinctions, sudden losses of many kinds of living things, mark the two boundaries between them.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/ladder/rung-1-one-dike
  title: 'Rung 1: one dike'
  q: A quarry wall shows limestone at the bottom, coal on it and sandstone on top, all level and the right way up. A dike cuts the limestone and the coal. The sandstone lies across the worn top of the dike and is not baked. When did the dike form?
  steps:
  - do: The dike is younger than the coal.
    because: It cuts the coal, so the coal was there first.
  - do: The dike is older than the sandstone.
    because: The sandstone lies across the dike's worn top and was never heated by it.
  a: After the coal and before the sandstone, with some erosion in between
  check: 'Full order: limestone, coal, dike, erosion, sandstone. Nothing in the list cuts a rock that comes after it.'
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/ladder/rung-2-flow-or-sill
  title: 'Rung 2: lava flow or sill'
  q: A level sheet of basalt lies between mudstone below and sandstone above. The mudstone is baked where it touches the basalt. The sandstone is not baked, and its lowest part holds lumps of basalt. The top of the basalt has a wrinkled skin and burst gas bubbles, as lava has when it sets in the open air. Did the basalt flow over the ground as lava, or was it squeezed in between the two layers as a sill?
  steps:
  - do: The mudstone was there before the basalt.
    because: It is baked, so it was there to be heated.
  - do: The sandstone came after the basalt.
    because: It is not baked, and pieces of basalt inside it had to break off a rock that was already solid.
  - do: 'So the basalt cooled at the surface before any sand arrived: a lava flow.'
    because: The wrinkled skin formed in the open air. A sill sets under rock that is already there, so it has no such skin, and it bakes the rock above it as well.
  a: 'A lava flow. Order: mudstone, basalt, sandstone.'
  check: Test the other answer. Suppose it was a sill, and erosion later stripped off the rock above it. Then sand could settle on it unbaked and pick up lumps of it, but the top would have no skin from the open air. The skin decides.
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/ladder/rung-3-layers-on-end
  title: 'Rung 3: layers standing on end'
  q: In a road cut the layers stand almost upright. Walking from west to east through any one layer, the grains go from coarse sand to fine mud. Old mud cracks, now filled with sand, are wide on their east side and come to a point on their west side. On which side of the road cut are the oldest layers?
  steps:
  - do: In each layer the west side was the bottom.
    because: When a muddy current slows, the heavy coarse grains settle first and the fine mud settles last, on top.
  - do: The mud cracks agree.
    because: Mud dries from its upper face, so a crack is widest at the top and narrows downward. The points face west, so west was down.
  - do: The oldest layers are on the west side.
    because: Down used to be west, and in the stack as it was laid down, lower is older.
  a: The west side
  check: 'Tip the stack back so that west is at the bottom: every layer now has coarse grains below fine ones and cracks that narrow downward, as new sediment does.'
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/ladder/rung-4-an-order-the-rocks-do-not-settle
  title: 'Rung 4: an order the rocks do not settle'
  q: Shale, sandstone and limestone, listed from the bottom up and known to be the right way up, are tilted by 20°. A fault shifts all three. Level gravel lies across their worn edges, and neither the gravel nor the worn surface under it is tilted or shifted. What order can you give, and what can you not?
  steps:
  - do: Shale, sandstone, limestone.
    because: Superposition, in layers that are the right way up.
  - do: The tilting and the fault both come after the limestone and before the erosion.
    because: Both affect the limestone, and neither affects the worn surface or the gravel that lies on it.
  - do: Leave the tilting and the fault as a tie.
    because: 'Tilted first and broken later, or broken first and tilted later: both leave what is described here, and no contact between the two decides.'
  a: Shale, sandstone, limestone; then tilting and the fault, in an order these facts do not settle; then erosion; then gravel
  check: Write both full lists. Each one passes every contact in the question, so two orders fit and the question cannot choose.
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/flash/relative-dating
  q: relative dating
  a: Putting events in order, without saying how many years ago they happened
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/flash/a-dike-cuts-shale-but-not
  q: A dike cuts shale but not the limestone that lies across its worn top. Where does the dike go in the order?
  a: After the shale and before the limestone.
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/flash/which-is-older-a-pebble-or
  q: Which is older, a pebble or the layer that holds it?
  a: The pebble. It broke off its parent rock before the layer buried it.
- id: geology/deep-time-structure-and-earthquakes/relative-dating-and-stratigraphy/flash/what-lies-under-an-angular-unconformity
  q: What lies under an angular unconformity?
  a: Layers that were tilted or folded and worn off before the upper ones were laid down, so that the two sets meet at an angle.
```
