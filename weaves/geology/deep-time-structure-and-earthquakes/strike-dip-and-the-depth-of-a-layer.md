---
id: aff06dae-21ef-55fd-8661-08ee0b8049c5
slug: strike-dip-and-the-depth-of-a-layer
title: Strike, dip, and the depth of a layer
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Strike, dip, and the depth of a layer

## In plain words

Picture a cat on a pitched roof. Walking along it at one height, the cat neither climbs nor drops. A quarter turn, and it faces straight down the steepest way, the way rain runs. A tilted layer of rock has the same two directions. The compass direction of a layer's level line is the **strike**. The angle between level ground and the layer's steepest way down is the **dip**. Give both, and say which side it slopes toward, and the tilt of the layer is fixed. Then you can work out what you cannot see: how deep the layer lies under a farm down the slope, and how thick it is, from the width of the band it makes on the ground.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        "y": 0
      - x: 400
        "y": 0
    encoding:
      x:
        field: x
        type: quantitative
        title: Distance east (m)
        scale:
          domain:
          - 0
          - 400
      "y":
        field: "y"
        type: quantitative
        title: Height (m)
        scale:
          domain:
          - -225
          - 30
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
          "y": 0
        - x: 400
          "y": -186.5
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 300
          "y": 0
        - x: 300.01
          "y": -139.9
    - mark: text
      data:
        values:
        - x: 118
          "y": -40
          label: "25°"
        - x: 150
          "y": 3
          label: "300 m"
        - x: 300
          "y": 3
          label: farm
        - x: 343
          "y": -80
          label: "140 m"
        - x: 100
          "y": -150
          label: top of sandstone
      encoding:
        text:
          field: label
    width: 242
    height: 154
caption: The well of the worked example, drawn to scale. The dashed line is the top of the sandstone, dipping 25° to the east. Under the farm, 300 m east, it lies about 140 m down.
```

![Height (m) by Distance east (m). Solid line: 0 at 0 and 0 at 400. Dashed line: 0 at 0 and −186.5 at 400. Dotted line: 0 at 300 and −139.9 at 300.01. Marked: 25°, 300 m, farm, 140 m and top of sandstone.](./assets/diagrams/strike-dip-and-the-depth-of-a-layer-picture-1.svg)

## Why it works

A tilted flat surface has only one level direction, and the steepest way down always runs at a right angle to it. That is why two angles and a side are enough. Depth comes from a right triangle. Walk a distance d over level ground, straight down the dip, and stop. From there straight down to the layer is the depth z, and the layer is the long sloping side. The angle back at the start is the dip θ, so tan θ = [[z|d]]. The ground cuts the layer at a slant, so the band is wider than the layer is thick; sin θ takes the slant out.

## The rule

Take level ground and a layer with flat, parallel faces and one dip θ, more than 0° and less than 90°. Its top lies at depth z = d · tan θ, where d is the level distance over the ground from the place where the top reaches the surface, measured in the direction of dip. If its band on level ground is w wide, measured the same way, its true thickness is w · sin θ.

## How to do it

1. Find the strike: the direction of a level line on the layer.
2. Turn a quarter turn from the strike, toward the side where the layer goes down. That is the direction of dip.
3. Measure the dip, the angle below level in that direction, from 0° to 90°.
4. For depth, measure from the outcrop, the place where the top of the layer reaches the surface, to your spot, straight down the dip only. Multiply by tan θ.
5. For thickness, measure the width of the band in the same direction. Multiply by sin θ.
6. Look at the size of the answer. At 45° the depth equals the distance. At a smaller dip it is less.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/example
title: How deep must the well go?
q: A sandstone that holds water strikes north and dips 25° to the east. The ground is level. On the ground the sandstone makes a band 26 m wide from west to east, and a farm lies 300 m due east of the band's east edge. How deep must the farm's well go to reach the top of the sandstone, and how thick is the sandstone?
steps:
- do: The farm lies straight down the dip, so d = 300 m.
  because: The layer goes down toward the east, and the farm is due east. The band's east edge is the top of the sandstone, because the layers above it reach the ground farther east.
- do: 'Depth: z = 300 · tan 25° ≈ 300 · 0.4663 ≈ 139.9 m.'
  because: Depth is the side opposite the dip, and distance is the side next to it.
- do: 'Thickness: 26 · sin 25° ≈ 26 · 0.4226 ≈ 11.0 m.'
  because: The band is the long side of a small right triangle, and the thickness is the side opposite the dip.
a: About 140 m down; the sandstone is about 11 m thick
check: 'The other way around: 139.9 ÷ 300 ≈ 0.466, the tangent of 25°, and 11.0 ÷ 26 ≈ 0.423, the sine of 25°.'
```

## The trap

Using the straight-line distance to your spot when part of it runs along the strike. Along the strike the layer gets no deeper. Split the walk into a part down the dip and a part along the strike, and put only the first into z = d · tan θ.

## Other ways to see it

```quarry-ways
- label: As a book half in water
  text: 'Hold a closed book tilted in a basin of water. The waterline across the cover is level: that is the strike. A drop let go higher up on the cover runs down to the waterline and meets it at a right angle: that is the direction of dip. Lay the book flatter and the dip shrinks toward 0°. Stand it upright and the dip is 90°.'
- label: As a map symbol
  text: 'On a map, a tilted layer is marked by a long line with a short tick on it, like a flattened T. The long line runs along the strike. The tick points down the dip, and the number beside it is the dip in degrees. A line running north and south with a tick on its east side and the number 25 says: strike north, dip 25° to the east.'
```

## Common mistakes

```quarry-counter
- wrong: A layer whose band on the ground is 40 m wide is 40 m thick.
  why: That is true only when the layer stands upright, at a dip of 90°. A slant cut always shows more than the thickness.
  right: At a dip of 30° the thickness is 40 · sin 30° = 20 m, half the width of the band.
- wrong: A layer that dips 0° has a strike, like any other.
  why: On a level layer every direction is level, so no single line can be called the strike.
  right: A level layer is marked as level. Strike needs a tilt.
```

## Tips

- Strike is the waterline; dip is the way the water runs.
- A layer that is neither level nor upright needs a side with its dip. A strike of north with a dip of 25° could slope east or west.

## Reminders

```quarry-remind
- skill: Tangent and sine in a right triangle
  text: tan θ is the side opposite θ over the side next to it. sin θ is the opposite side over the longest side.
- skill: Stress, strain, folds, and faults
  text: Faults have a strike and a dip too. A thrust fault is a reverse fault that dips 45° or less.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/ladder/rung-1-read-the-symbol
  title: 'Rung 1: read the symbol'
  q: A map symbol has its long line running from east to west, a tick on the south side and the number 40. What are the strike and the dip, and which way would a ball roll on that layer?
  steps:
  - do: 'Strike: east to west. Dip: 40° to the south.'
    because: The long line is the strike, and the tick points down the dip.
  - do: A ball rolls south.
    because: It takes the steepest way down, and that is the direction of dip.
  a: Strike east to west, dip 40° to the south; the ball rolls south
  check: South is a quarter turn from the east to west line, as the direction of dip must be.
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/ladder/rung-2-from-band-to-thickness
  title: 'Rung 2: from band to thickness'
  q: A limestone dips 15°. Measured straight down the dip on level ground, its band is 58 m wide. How thick is the limestone?
  steps:
  - do: Use thickness = w · sin θ.
    because: The ground cuts the layer at a slant, so the band is wider than the layer is thick.
  - do: "58 · sin 15° ≈ 58 · 0.2588 ≈ 15.0 m."
    because: Put in the width and the dip.
  a: About 15 m
  check: "15.0 ÷ 58 ≈ 0.259, the sine of 15°. At a dip this gentle the band is nearly four times as wide as the layer is thick."
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/ladder/rung-3-find-the-dip-from-a-borehole
  title: 'Rung 3: find the dip from a borehole'
  q: The top of a coal layer reaches the surface at a stream. A borehole (a narrow drilled hole) 250 m away, straight down the dip on level ground, meets the top of the coal at a depth of 91 m. What is the dip?
  steps:
  - do: tan θ = 91 ÷ 250 = 0.364.
    because: 'Turn z = d · tan θ around: the tangent is depth over distance.'
  - do: θ ≈ 20°.
    because: "20° is the angle whose tangent is 0.364. The calculator's tan^{−1} key, set to degrees, finds it."
  a: The coal dips about 20°
  check: "250 · tan 20° ≈ 250 · 0.3640 = 91 m."
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/ladder/rung-4-a-well-that-is-not-straight-down-the-dip
  title: 'Rung 4: a well that is not straight down the dip'
  q: A layer strikes north and dips 10° to the east under level ground. From the place where its top reaches the surface you walk 400 m east and then 300 m north to a well site. How deep is the top of the layer there?
  steps:
  - do: Count the 400 m east.
    because: East is straight down the dip, so the layer gets deeper as you go.
  - do: Leave out the 300 m north.
    because: North is along the strike. The layer stays at one depth in that direction.
  - do: z = 400 · tan 10° ≈ 400 · 0.1763 ≈ 70.5 m.
    because: Only the part of the walk down the dip goes into the formula.
  a: About 71 m
  check: "70.5 ÷ tan 10° ≈ 400 m, the walk to the east. The 300 m along the strike add no depth. The straight line of 500 m would give 88 m, which is too deep."
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/flash/strike
  q: strike
  a: The compass direction of a layer's level line
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/flash/dip
  q: dip
  a: The angle between level ground and the layer's steepest way down
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/flash/a-layer-dips-45-to-the
  q: The top of a layer dips 45° to the east. How deep is it 80 m east of its outcrop, under level ground?
  a: "80 m. The tangent of 45° is 1, so depth equals distance."
- id: geology/deep-time-structure-and-earthquakes/strike-dip-and-the-depth-of-a-layer/flash/you-walk-along-the-strike-of
  q: You walk along the strike of a layer, over level ground. Does it get deeper under you?
  a: No. Along the strike it stays at one depth.
```
