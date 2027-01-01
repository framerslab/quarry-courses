---
id: b5983a84-59f3-5da9-abd9-1461acdeb2af
slug: locating-an-earthquake-from-p-and-s-waves
title: Locating an earthquake from P and S waves
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Locating an earthquake from P and S waves

## In plain words

Two runners leave together, and one is faster. The farther the finish line, the bigger the gap between them when they arrive. From that gap alone you could work out the length of the race. An earthquake sends off its P-waves and S-waves at the same moment, and the P-waves are faster. An instrument that records shaking, a **seismograph**, draws the P-wave first and the S-wave some seconds later. The gap between the two is the **S-P time**, and it gives the distance to the earthquake. It says nothing about direction. For a shallow earthquake, the place could be anywhere on a circle around the station. Circles from two stations as a rule cross at two points. A third circle picks one of them.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: -90
        "y": 0
      - x: -87
        "y": 23
      - x: -78
        "y": 45
      - x: -64
        "y": 64
      - x: -45
        "y": 78
      - x: -23
        "y": 87
      - x: 0
        "y": 90
      - x: 23
        "y": 87
      - x: 45
        "y": 78
      - x: 54
        "y": 72
      - x: 64
        "y": 64
      - x: 78
        "y": 45
      - x: 87
        "y": 23
      - x: 90
        "y": 0
    encoding:
      x:
        field: x
        type: quantitative
        title: East (km)
        scale:
          domain:
          - -100
          - 278
      "y":
        field: "y"
        type: quantitative
        title: North (km)
        scale:
          domain:
          - -95
          - 146
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 36
          "y": 0
        - x: 38
          "y": 23
        - x: 43
          "y": 46
        - x: 51
          "y": 67
        - x: 54
          "y": 72
        - x: 63
          "y": 87
        - x: 78
          "y": 105
        - x: 95
          "y": 121
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: -8
          "y": 124
        - x: -3
          "y": 107
        - x: 7
          "y": 93
        - x: 21
          "y": 82
        - x: 37
          "y": 74
        - x: 54
          "y": 72
        - x: 71
          "y": 74
        - x: 87
          "y": 82
        - x: 101
          "y": 93
        - x: 111
          "y": 107
        - x: 116
          "y": 124
    - mark: line
      data:
        values:
        - x: -90
          "y": 0
        - x: -87
          "y": -23
        - x: -78
          "y": -45
        - x: -64
          "y": -64
        - x: -45
          "y": -78
        - x: -23
          "y": -87
        - x: 0
          "y": -90
        - x: 23
          "y": -87
        - x: 45
          "y": -78
        - x: 54
          "y": -72
        - x: 64
          "y": -64
        - x: 78
          "y": -45
        - x: 87
          "y": -23
        - x: 90
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 36
          "y": 0
        - x: 37
          "y": -20
        - x: 41
          "y": -40
        - x: 48
          "y": -59
        - x: 54
          "y": -72
        - x: 57
          "y": -77
        - x: 68
          "y": -94
    - mark: point
      data:
        values:
        - x: 0
          "y": 0
        - x: 189
          "y": 0
        - x: 54
          "y": 135
        - x: 54
          "y": 72
    - mark: text
      data:
        values:
        - x: 0
          "y": 2
          label: A
        - x: 189
          "y": 2
          label: B
        - x: 66
          "y": 124
          label: C
        - x: 6
          "y": 46
          label: epicenter ↗
      encoding:
        text:
          field: label
    width: 378
    height: 241
caption: Rung 3 drawn to scale. The circle around A (solid) and part of the circle around B (dashed) cross at two points. The circle around C (dotted) passes through only one of them, (54, 72).
```

![North (km) by East (km). 0 at 0, 0 at 189, 135 at 54 and 72 at 54. 5 lines make the drawing. Marked: A, B, C and epicenter ↗.](./assets/diagrams/locating-an-earthquake-from-p-and-s-waves-picture-1.svg)

## Why it works

A P-wave takes [[d|6.0]] seconds and an S-wave [[d|3.6]]. Subtract, and the gap is d · ([[1|3.6]] − [[1|6.0]]) = [[d|9]]. The moment the earthquake began cancels, because it is the same for both waves. That is why nobody has to know it to find the distance. The station's clock has to run at the right speed, but for this it need not show the right time. The distance runs from the station to the focus. When the focus is shallow and the station is far away, that is nearly the distance to the epicenter on the map. When the focus is deep, it is longer.

## The rule

Take steady speeds along one path, v_{P} for P-waves and v_{S} for S-waves. A station at distance d then records a gap Δt = d · ([[1|v_{S}]] − [[1|v_{P}]]). So d = Δt ÷ ([[1|v_{S}]] − [[1|v_{P}]]). At 6.0 and 3.6 km/s this is d = 9Δt, with d in kilometers and Δt in seconds. Three stations that do not lie on one line fix the epicenter.

## How to do it

1. Read the arrival times of the P-wave and the S-wave from the record.
2. Subtract them to get the S-P time.
3. Turn it into a distance: with the speeds used here, 9 km for each second.
4. On a map, draw a circle around the station. If the depth of the focus is small next to that distance d, the radius is about d. If the focus lies at a known depth h, the radius is √{d² − h²}.
5. On a grid, a point x to the east and y to the north of a station lies √{x² + y²} away. That is the rule of Pythagoras: in a right triangle, the square of the long side is the sum of the squares of the other two.
6. Do the same for two more stations. The epicenter is where all three circles meet.
7. To find when the earthquake began, divide the distance by the P-wave speed and go back that long from the P-wave's arrival. For this the clock must show the right time.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/example
title: How far, and when?
q: A seismograph records a P-wave at 10:14:08 and the S-wave at 10:14:25. With speeds of 6.0 km/s and 3.6 km/s, how far away was the earthquake, and when did it begin?
steps:
- do: 'The gap: 25 − 8 = 17 s.'
  because: Both arrivals fall in the same minute, so subtract the seconds.
- do: 'Distance: 17 · 9 = 153 km.'
  because: At these speeds each second of gap stands for 9 km.
- do: The P-wave traveled for 153 ÷ 6.0 = 25.5 s.
  because: Time is distance over speed.
- do: "10:14:08 minus 25.5 s is 10:13:42.5."
  because: The wave left when the earthquake began.
a: "153 km away; it began at 10:13:42.5"
check: 'Use the other wave: 153 ÷ 3.6 = 42.5 s, and 10:14:25 minus 42.5 s is also 10:13:42.5.'
```

## The trap

Multiplying the gap by the speed of the P-wave. A gap of 17 s does not mean that the wave traveled for 17 s, so 17 · 6.0 = 102 km is wrong. The gap is how much longer the S-wave took. Divide it by the difference of 1 over the speeds, or use 9 km a second at 6.0 and 3.6 km/s.

## Other ways to see it

```quarry-ways
- label: As a rate
  text: Take 6.0 km/s for P-waves and 3.6 km/s for S-waves. Over 9 km the P-wave needs 1.5 s and the S-wave 2.5 s, so the gap is 1 s. Over 18 km it is 2 s. Every further 9 km adds 1 s, so the distance is 9 km for each second of gap.
- label: On a graph
  text: Plot travel time against distance, with the same two speeds all the way. Both waves give straight lines from the origin, and the line for the S-wave is steeper because it is slower. The height between the lines is the S-P time, and it widens evenly with distance.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - km: 0
            s: 0
          - km: 180
            s: 30
        encoding:
          x:
            field: km
            type: quantitative
            title: Distance (km)
          "y":
            field: s
            type: quantitative
            title: Travel time (s)
        layer:
        - mark: line
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - km: 0
              s: 0
            - km: 180
              s: 50
        - mark: text
          data:
            values:
            - km: 140
              s: 12
              label: P-wave
            - km: 90
              s: 30
              label: S-wave
            - km: 163
              s: 33
              label: gap 20 s
          encoding:
            text:
              field: label
    caption: 'At 180 km the P-wave (solid) has taken 30 s and the S-wave (dashed) 50 s: a gap of 20 s, and 20 · 9 = 180.'
```

## Common mistakes

```quarry-counter
- wrong: One station can give the epicenter, because it gives the distance.
  why: A distance without a direction is a whole circle of places.
  right: Use three stations that do not lie on one line.
- wrong: The rate of 9 km for each second works at any distance.
  why: Beyond a few hundred kilometers the waves dive deep, where rock is stiffer and both waves run faster.
  right: Use the rate for nearby earthquakes, in rock with these two speeds. For far ones, seismologists read the distance from tables of measured travel times.
```

## Tips

- Check a distance by going forward: divide it by each speed and subtract. The gap should come back.
- Three circles that miss a common point can have several causes: errors in the arrival times, speeds that do not fit the rock, or a focus far below the ground.

## Reminders

```quarry-remind
- skill: Earthquakes, seismic waves, and magnitude
  text: The focus is where the slip starts. The epicenter is the point on the surface straight above it.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/ladder/rung-1-from-gap-to-distance
  title: 'Rung 1: from gap to distance'
  q: The S-wave arrives 5 s after the P-wave. How far away is the focus, at 6.0 and 3.6 km/s?
  steps:
  - do: Each second of gap stands for 9 km.
    because: '[[1|3.6]] − [[1|6.0]] = [[10|36]] − [[6|36]] = [[4|36]] = [[1|9]] second for each kilometer.'
  - do: "5 · 9 = 45 km."
    because: Multiply the gap by the distance that one second stands for.
  a: "45 km"
  check: "45 ÷ 6.0 = 7.5 s and 45 ÷ 3.6 = 12.5 s, and 12.5 − 7.5 = 5 s."
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/ladder/rung-2-other-speeds
  title: 'Rung 2: other speeds'
  q: In a region of harder rock the speeds are 8.0 km/s for P-waves and 4.5 km/s for S-waves. A station records a gap of 14 s. How far away was the earthquake?
  steps:
  - do: '[[1|4.5]] − [[1|8.0]] = [[8.0 − 4.5|4.5 · 8.0]] = [[3.5|36]] s for each kilometer.'
    because: The 9 was worked out from 6.0 and 3.6 km/s. New speeds need the rate worked out again.
  - do: d = 14 ÷ [[3.5|36]] = 14 · [[36|3.5]] = 144 km.
    because: Dividing by a fraction is multiplying by it upside down.
  a: "144 km"
  check: "144 ÷ 8.0 = 18 s and 144 ÷ 4.5 = 32 s, and 32 − 18 = 14 s."
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/ladder/rung-3-three-circles-on-a-grid
  title: 'Rung 3: three circles on a grid'
  q: 'On a map with a grid in kilometers, east first and north second, station A stands at (0, 0), B at (189, 0) and C at (54, 135). They record gaps of 10 s, 17 s and 7 s. The waves travel at 6.0 and 3.6 km/s, and the focus is so shallow that its depth can be left out. Which is the epicenter: (54, 72), (54, −72) or neither?'
  steps:
  - do: 'Distances: A 90 km, B 153 km, C 63 km.'
    because: "9 km for each second of gap."
  - do: 'From A to either point: √{54² + 72²} = √{8,100} = 90. From B: √{135² + 72²} = √{23,409} = 153.'
    because: The square of the long side is the sum of the squares of the other two. Both points are 54 km east of A and 189 − 54 = 135 km west of B, and 72 km north or south of the line from A to B. So both lie on both circles.
  - do: 'From C to (54, 72): 135 − 72 = 63. From C to (54, −72): 135 + 72 = 207.'
    because: C lies due north of both points, so the distance is a plain difference in the second number.
  - do: The epicenter is (54, 72).
    because: Only there is C 63 km away.
  a: (54, 72)
  check: 'Go forward from (54, 72): distances of 90, 153 and 63 km give gaps of 10, 17 and 7 s, as recorded.'
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/ladder/rung-4-a-focus-far-down
  title: 'Rung 4: a focus far down'
  q: The earthquake of rung 1, 45 km from the station, turns out to have its focus 36 km down. How far from the station is the epicenter?
  steps:
  - do: 'Draw a right triangle: the depth of 36 km straight down, the distance to the epicenter level along the ground, and the 45 km as the long side.'
    because: The epicenter is straight above the focus, so the right angle sits there.
  - do: √{45² − 36²} = √{2,025 − 1,296} = √{729} = 27 km.
    because: 'Pythagoras: the square of the long side is the sum of the squares of the other two.'
  a: "27 km"
  check: "27² + 36² = 729 + 1,296 = 2,025 = 45²."
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/flash/s-p-time
  q: S-P time
  a: The gap between the two arrivals, the P-wave and the S-wave. It gives the distance to the earthquake.
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/flash/a-gap-of-12-s-at
  q: A gap of 12 s, at 6.0 and 3.6 km/s. How far away?
  a: "108 km, because 12 · 9 = 108."
- id: geology/deep-time-structure-and-earthquakes/locating-an-earthquake-from-p-and-s-waves/flash/why-does-it-take-three-stations
  q: Why does it take three stations to find an epicenter?
  a: One gives a circle. Two circles as a rule cross at two points. A third station that is not in line with the first two picks one of them.
```
