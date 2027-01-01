---
id: "413a5596-58d2-55a2-9a6b-2af22487da97"
slug: contour-lines-and-topographic-maps
title: Contour lines and topographic maps
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Contour lines and topographic maps

## In plain words

Picture a hill standing in a lake. Let the water drop 10 meters at a time, and each time it stops, paint a line along the shore. Seen from the air, the lines are rings, one inside another, and every point on a ring is at the same height. Such a line on a map is a **contour line**, and a map that shows the shape of the land with them is a **topographic map**. The step in height from one line to the next is the **contour interval**. As a rule it is the same all over the map, and it is printed at the edge. Where the ground is steep you cross many lines in a short walk, so they crowd together. Where it is gentle they lie far apart.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 100
        "y": 0
      - x: 120
        "y": 74
      - x: 176
        "y": 141
      - x: 265
        "y": 194
      - x: 376
        "y": 228
      - x: 500
        "y": 240
      - x: 624
        "y": 228
      - x: 735
        "y": 194
      - x: 824
        "y": 141
      - x: 880
        "y": 74
      - x: 900
        "y": 0
    encoding:
      x:
        field: x
        type: quantitative
        title: West to east (m)
        scale:
          domain:
          - 0
          - 1000
      "y":
        field: "y"
        type: quantitative
        title: South to north (m)
        scale:
          domain:
          - -318
          - 318
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 150
          "y": 0
        - x: 165
          "y": 56
        - x: 207
          "y": 106
        - x: 274
          "y": 146
        - x: 357
          "y": 171
        - x: 450
          "y": 180
        - x: 543
          "y": 171
        - x: 626
          "y": 146
        - x: 693
          "y": 106
        - x: 735
          "y": 56
        - x: 750
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 200
          "y": 0
        - x: 210
          "y": 37
        - x: 238
          "y": 71
        - x: 282
          "y": 97
        - x: 338
          "y": 114
        - x: 400
          "y": 120
        - x: 462
          "y": 114
        - x: 518
          "y": 97
        - x: 562
          "y": 71
        - x: 590
          "y": 37
        - x: 600
          "y": 0
    - mark: line
      data:
        values:
        - x: 100
          "y": 0
        - x: 120
          "y": -74
        - x: 176
          "y": -141
        - x: 265
          "y": -194
        - x: 376
          "y": -228
        - x: 500
          "y": -240
        - x: 624
          "y": -228
        - x: 735
          "y": -194
        - x: 824
          "y": -141
        - x: 880
          "y": -74
        - x: 900
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 150
          "y": 0
        - x: 165
          "y": -56
        - x: 207
          "y": -106
        - x: 274
          "y": -146
        - x: 357
          "y": -171
        - x: 450
          "y": -180
        - x: 543
          "y": -171
        - x: 626
          "y": -146
        - x: 693
          "y": -106
        - x: 735
          "y": -56
        - x: 750
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 200
          "y": 0
        - x: 210
          "y": -37
        - x: 238
          "y": -71
        - x: 282
          "y": -97
        - x: 338
          "y": -114
        - x: 400
          "y": -120
        - x: 462
          "y": -114
        - x: 518
          "y": -97
        - x: 562
          "y": -71
        - x: 590
          "y": -37
        - x: 600
          "y": 0
    - mark: line
      data:
        values:
        - x: 250
          "y": 0
        - x: 255
          "y": 19
        - x: 269
          "y": 35
        - x: 291
          "y": 49
        - x: 319
          "y": 57
        - x: 350
          "y": 60
        - x: 381
          "y": 57
        - x: 409
          "y": 49
        - x: 431
          "y": 35
        - x: 445
          "y": 19
        - x: 450
          "y": 0
    - mark: text
      data:
        values:
        - x: 832
          "y": 0
          label: "110"
        - x: 682
          "y": 0
          label: "120"
      encoding:
        text:
          field: label
    - mark: text
      data:
        values:
        - x: 532
          "y": 0
          label: "130"
        - x: 385
          "y": -30
          label: "140"
      encoding:
        text:
          field: label
    - mark: line
      data:
        values:
        - x: 250
          "y": 0
        - x: 255
          "y": -19
        - x: 269
          "y": -35
        - x: 291
          "y": -49
        - x: 319
          "y": -57
        - x: 350
          "y": -60
        - x: 381
          "y": -57
        - x: 409
          "y": -49
        - x: 431
          "y": -35
        - x: 445
          "y": -19
        - x: 450
          "y": 0
caption: 'A contour map of one hill, seen from the air: rings at 110, 120, 130 and 140 m. The rings crowd together on the steep west side and spread out on the gentle east side.'
```

![South to north (m) by West to east (m). 8 lines make the drawing. Marked: 110, 120, 130 and 140.](./assets/diagrams/contour-lines-and-topographic-maps-picture-1.svg)

## Why it works

Two contour lines of different heights cannot cross on ordinary ground, since one spot cannot have two heights. They meet only where the ground is upright or hangs over. The bend at a stream has a reason too. A stream bed is lower than the banks beside it. Follow one height along a hillside until you reach the stream: to find ground that high in the bed, you must go farther up the valley. So the line runs up one bank, crosses, and comes back down the other. It draws a V whose point aims upstream.

## The rule

Every point on a contour line has the same height. **Gradient** = [[climb|level distance]], both in the same unit; times 100, it is a percent. Lines close together mean steep ground. Where contour lines cross a stream they make a V that points upstream.

## How to do it

1. Find the contour interval and the scale at the edge of the map.
2. Read the height of each of your two points from the lines. Between two lines, estimate.
3. Subtract the heights to get the climb.
4. Measure the distance on the map and multiply it by the scale number. On a 1:25,000 map, 1 cm stands for 25,000 cm, which is 250 m.
5. Divide the climb by the level distance, both in meters.
6. To see which way a stream flows, find the V's. The water runs away from their points.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/example
title: How steep is the trail?
q: On a 1:25,000 map with a contour interval of 10 m, a straight trail that climbs all the way starts on the 340 m line and ends on the 490 m line. On the map the two ends are 4.8 cm apart. What is the average gradient of the trail, in percent?
steps:
- do: 'Climb: 490 − 340 = 150 m.'
  because: The labels on the lines give the heights of the two ends.
- do: 'Level distance: 4.8 · 25,000 = 120,000 cm = 1,200 m.'
  because: Each centimeter on the map stands for 25,000 cm of ground, and 100 cm make a meter.
- do: 'Gradient: 150 ÷ 1,200 = 0.125 = 12.5%.'
  because: Both numbers are in meters, so the units cancel.
a: "12.5%"
check: The trail climbs 150 ÷ 10 = 15 intervals in 1,200 m, so on average the lines are 80 m apart, and 10 ÷ 80 = 0.125.
```

## The trap

Taking every bend for a stream. On a ridge, the high ground between two valleys, contour lines bend as well, but their points aim downhill. Read two heights before you decide: a point that aims at higher ground marks a valley, and a point that aims at lower ground marks a ridge.

## Other ways to see it

```quarry-ways
- label: From the side
  text: Look at the hill of the picture from the south. Its west side climbs from 110 to 140 m in 150 m of level distance. Its east side needs 450 m for the same climb. So the west side is three times as steep.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - x: 0
            "y": 100
          - x: 100
            "y": 110
          - x: 150
            "y": 120
          - x: 200
            "y": 130
          - x: 250
            "y": 140
          - x: 300
            "y": 146
          - x: 350
            "y": 147
          - x: 400
            "y": 145
          - x: 450
            "y": 140
          - x: 600
            "y": 130
          - x: 750
            "y": 120
          - x: 900
            "y": 110
          - x: 1000
            "y": 105
        encoding:
          x:
            field: x
            type: quantitative
            title: West to east (m)
          "y":
            field: "y"
            type: quantitative
            title: Height (m)
            scale:
              domain:
              - 100
              - 150
        layer:
        - mark: line
        - mark: point
          data:
            values:
            - x: 100
              "y": 110
            - x: 150
              "y": 120
            - x: 200
              "y": 130
            - x: 250
              "y": 140
            - x: 450
              "y": 140
            - x: 600
              "y": 130
            - x: 750
              "y": 120
            - x: 900
              "y": 110
    caption: The same hill from the south, with heights stretched to make it easier to see. Each dot is a place where the ground crosses a contour line.
- label: By counting lines
  text: 'Count the steps from line to line, not the lines. Start on one contour line and walk uphill to the sixth line after it: at an interval of 10 m that is 6 steps, a climb of 60 m. On level ground you can walk a long way and meet no line at all.'
```

## Common mistakes

```quarry-counter
- wrong: Lines that are close together mean high ground.
  why: Spacing shows how fast the height changes, not how much of it there is. A plateau at 3,000 m can have hardly any lines.
  right: Close lines mean steep ground. Read the labels for the height.
- wrong: The V of a contour line shows the way the water runs.
  why: The line has to go up the valley to find ground as high as the banks.
  right: The V points upstream, and the water runs the other way.
```

## Tips

- Keep both numbers of a gradient in the same unit before you divide.
- Rings with short ticks on the inner side mark a hollow: the ground inside is lower.

## Reminders

```quarry-remind
- skill: Strike, dip, and the depth of a layer
  text: 'Strike is the direction of a level line on a tilted layer. A contour line is a level line on the ground: follow it and you stay at one height.'
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/ladder/rung-1-between-two-lines
  title: 'Rung 1: between two lines'
  q: A cabin stands halfway between the 620 m line and the 640 m line on an even slope. About how high is it? What is the contour interval, if these are neighboring lines?
  steps:
  - do: Halfway between 620 and 640 is 630 m.
    because: On an even slope, half the distance is half the climb.
  - do: The interval is 640 − 620 = 20 m.
    because: It is the step from one line to the next.
  a: About 630 m; the interval is 20 m
  check: "630 is 10 m higher than the lower line and 10 m lower than the upper one. The map itself promises only that the cabin is between 620 and 640 m."
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/ladder/rung-2-which-way-does-the-stream-flow
  title: 'Rung 2: which way does the stream flow?'
  q: The contour lines for 200, 210 and 220 m cross a stream and make V's that point west. Which way does the water flow, and on which side is the 220 m line?
  steps:
  - do: Upstream is west.
    because: The V's of contour lines at a stream point upstream.
  - do: So the water flows east, and the 220 m line is the one farthest west.
    because: Water runs from high to low, so the highest line is upstream.
  a: East; the 220 m line is on the west
  check: 'Follow the water eastward: 220, 210, 200. It goes down all the way.'
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/ladder/rung-3-the-top-of-a-hill
  title: 'Rung 3: the top of a hill'
  q: The innermost ring on a hill is labeled 480 m, and the contour interval is 20 m. How high can the top be?
  steps:
  - do: The top is higher than 480 m.
    because: The ground inside the innermost ring of a hill rises above it.
  - do: It is no higher than 500 m.
    because: If the ground rose above 500 m, the map would show a 500 m ring. A top at exactly 500 m would touch that height at a single point, which makes no ring.
  a: Above 480 m and no higher than 500 m
  check: A top at 499 m has no ring above 480 m. A top at 501 m has a small ring at 500 m around it.
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/ladder/rung-4-a-road-with-a-limit
  title: 'Rung 4: a road with a limit'
  q: A road may climb at most 6%. It has to go from the 150 m line to the 240 m line. On a 1:20,000 map, how long must the road be at least, measured on the map?
  steps:
  - do: 'Climb: 240 − 150 = 90 m.'
    because: Subtract the heights.
  - do: 'Level distance: 90 ÷ 0.06 = 1,500 m.'
    because: Gradient is climb over distance, so distance is climb over gradient.
  - do: 'On the map: 150,000 cm ÷ 20,000 = 7.5 cm.'
    because: "1,500 m is 150,000 cm, and each centimeter on the map stands for 20,000 cm."
  a: At least 7.5 cm
  check: "7.5 cm on the map is 1,500 m of ground, and 90 ÷ 1,500 = 0.06. If the two lines are closer than that, the road has to cross the slope at a slant or bend back and forth."
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/flash/contour-interval
  q: contour interval
  a: The step in height from one line to the next
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/flash/what-do-contour-lines-that-crowd
  q: What do contour lines that crowd together mean?
  a: 'Steep ground: the height changes a lot in a short distance.'
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/flash/contour-v-s-at-a-stream
  q: Contour V's at a stream point north. Which way does the water run?
  a: South. The V's point upstream.
- id: geology/deep-time-structure-and-earthquakes/contour-lines-and-topographic-maps/flash/a-path-climbs-30-m-over
  q: A path climbs 30 m over 600 m of level distance. What is its gradient?
  a: "5%, because 30 ÷ 600 = 0.05."
```
