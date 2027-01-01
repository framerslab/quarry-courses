---
id: "6a386344-70aa-5328-a74e-f55a250b800c"
slug: motion-graphs-and-1d-kinematics
title: Motion graphs and 1D kinematics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Motion graphs and 1D kinematics

## In plain words

A graph shows a whole trip in one picture, once you know how to read it. Put time along the bottom and position up the side. A steep line means the position is changing fast, a flat line means standing still, and a line that falls means moving back. So the steepness, the slope, is the velocity. Now put velocity up the side instead. Its slope is the acceleration, and something new appears: the area under the line is the displacement. Drive at 20 m/s for 3 s and you cover 60 m, the area of a rectangle 20 tall and 3 wide. Describing motion this way, without asking what causes it, is called **kinematics**, and 1D means one dimension: motion along one line.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Velocity (m/s) against time (s)
    data:
      values:
      - t: 0
        v: 4
      - t: 6
        v: 16
    layer:
    - mark: area
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (s)
        "y":
          field: v
          type: quantitative
          title: Velocity (m/s)
          scale:
            domain:
            - 0
            - 18
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: v
          type: quantitative
    - mark: text
      data:
        values:
        - t: 3.6
          v: 4
          label: area = 60 m
        - t: 2.4
          v: 12
          label: slope 2 m/s²
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: v
          type: quantitative
        text:
          field: label
caption: The velocity climbs from 4 to 16 m/s in 6 s. The slope is 12 ÷ 6 = 2 m/s², and the shaded area is 10 × 6 = 60 m.
```

![Velocity (m/s) against time (s). Velocity (m/s) by Time (s). 4 at 0 and 16 at 6. Marked: area = 60 m and slope 2 m/s².](./assets/diagrams/motion-graphs-and-1d-kinematics-picture-1.svg)

## Why it works

Slope is rise over run, here [[Δx|Δt]] or [[Δv|Δt]]. On a straight line it is the same everywhere. On a curve, take it over a very short time, and it settles on the slope at that moment. For the area, cut the time into thin strips. In each strip the velocity hardly changes, so height times width is velocity times time, a small displacement, and the strips add up to all of it. With constant acceleration the velocity graph is a straight line from v_{0} to v, so the area is the average height times the width: Δx = [[1|2]](v_{0} + v)t. Put v = v_{0} + at into that, and Δx = v_{0}t + [[1|2]]at². For a ≠ 0, put t = [[v − v_{0}|a]] into the area instead, and v² = v_{0}² + 2aΔx.

## The rule

The slope of a position-time graph is the velocity. The slope of a velocity-time graph is the acceleration, and the area between that graph and the time axis is the displacement, counted as negative where the graph lies below the axis. While the acceleration a is constant: v = v_{0} + at, Δx = [[1|2]](v_{0} + v)t, Δx = v_{0}t + [[1|2]]at², and v² = v_{0}² + 2aΔx. Here v_{0} is the velocity at time 0, v is the velocity at time t, and Δx is the displacement between the two.

## How to do it

1. Choose a positive direction along the line, and give every displacement, velocity and acceleration the sign of its direction.
2. Check that the acceleration is constant. If it changes only at certain moments, cut the trip into stages in which it is constant. If it changes all the time, these equations do not fit, and you need the areas under the graphs.
3. List the five quantities v_{0}, v, a, t and Δx. Write in the three you know and mark the one you want.
4. Use the equation that leaves out the fifth quantity, the one you neither know nor want. No row leaves out v_{0}. If that is the one, use two of the equations together.
5. Solve, then check with a second equation or with the area under the velocity graph.

## Table

```quarry-table
head:
- Equation
- Leaves out
rows:
- - v = v_{0} + at
  - Δx
- - Δx = [[1|2]](v_{0} + v)t
  - a
- - Δx = v_{0}t + [[1|2]]at²
  - v
- - v² = v_{0}² + 2aΔx
  - t
```

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/example
title: A rowing boat picks up speed
q: A rowing boat moving at 3.5 m/s speeds up steadily to 5.5 m/s while it travels 45 m. Find its acceleration and the time this takes.
steps:
- do: 'Known: v_{0} = 3.5 m/s, v = 5.5 m/s, Δx = 45 m. Wanted first: a. Left out: t.'
  because: The table's row without t is v² = v_{0}² + 2aΔx.
- do: "5.5² = 3.5² + 2a × 45, so 30.25 − 12.25 = 90a and a = [[18|90]] = 0.20 m/s²."
  because: Subtract 12.25 from both sides and divide by 90.
- do: "45 = [[1|2]](3.5 + 5.5)t = 4.5t, so t = 10 s."
  because: The row without a uses only the numbers that were given.
a: |-
  a = 0.20 m/s²
  t = 10 s
check: v_{0} + at = 3.5 + 0.20 × 10 = 5.5 m/s, the final velocity.
```

## The trap

Using one of the four equations across a change of acceleration. They hold only while a is constant. If a train speeds up and then cruises, treat each stage by itself, and let the last velocity of one stage be the first velocity of the next.

## Other ways to see it

```quarry-ways
- label: Read the graph as a story
  text: 'Follow this position graph from left to right. For 4 s the line climbs from 0 to 8 m: moving forward at 2 m/s. For 3 s it is flat: standing still at the 8 m mark. For 2 s it falls 6 m: coming back at 3 m/s, so the velocity is −3 m/s.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Position (m) against time (s)
        data:
          values:
          - t: 0
            x: 0
          - t: 4
            x: 8
          - t: 7
            x: 8
          - t: 9
            x: 2
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (s)
          "y":
            field: x
            type: quantitative
            title: Position (m)
            scale:
              domain:
              - 0
              - 10
    caption: 'Up, flat, down: 2 m/s for 4 s, 0 for 3 s, then −3 m/s for 2 s.'
- label: Down by slopes, back by areas
  text: 'Slopes take you from position to velocity to acceleration. Areas take you back: the area under acceleration is the change of velocity, and the area under velocity is the change of position. An area gives only a change. To know the velocity itself you also need the velocity at the start, and to know the position itself you need the position at the start.'
- label: With the middle value
  text: 'When velocity climbs steadily from 4 to 16 m/s in 6 s, it spends as much time below 10 m/s as above it. The trip covers the same distance as a steady 10 m/s: 10 × 6 = 60 m.'
```

## Common mistakes

```quarry-counter
- wrong: The position graph slopes down, so the object is slowing down.
  why: The slope is the velocity. A straight line that falls has one constant negative velocity.
  right: The object is moving in the negative direction. Where the falling line is straight, its speed is steady.
- wrong: Where two position graphs cross, the two objects have the same velocity.
  why: Crossing means the same position at the same time. The velocity is in the slope.
  right: They have the same velocity at a moment when the two graphs are equally steep in the same direction.
```

## Tips

- Look for numbers hidden in words: "from rest" means v_{0} = 0, and "comes to a stop" means v = 0.
- Check an area by its unit: m/s times s is m, so an area under velocity is a length.

## Reminders

```quarry-remind
- skill: The quadratic formula
  text: at² + bt + c = 0 has the solutions t = [[−b ± √{b² − 4ac}|2a]]. There a, b and c are the numbers in the equation, and a is not the acceleration.
- skill: Position, velocity and acceleration
  text: A constant acceleration a is the change of velocity each second, so after t seconds it has added at to v_{0}.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/ladder/rung-1-read-a-slope
  title: 'Rung 1: read a slope'
  q: A position-time graph is a straight line from (2 s, 15 m) to (8 s, 3 m). What is the velocity?
  steps:
  - do: 'Rise: 3 − 15 = −12 m. Run: 8 − 2 = 6 s.'
    because: End minus start, up the side and along the bottom.
  - do: 'Slope: [[−12 m|6 s]] = −2 m/s.'
    because: The slope of a position-time graph is the velocity.
  a: −2 m/s
  check: The line falls, so the velocity must be negative. 15 + (−2) × 6 = 3.
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/ladder/rung-2-area-above-and-below
  title: 'Rung 2: area above and below'
  q: A cart's velocity falls in a straight line from +6 m/s at 0 s to −3 m/s at 6 s, and passes 0 at 4 s. Find its displacement and the distance it covers.
  steps:
  - do: 'Above the axis: a triangle 4 s wide and 6 m/s tall, area [[1|2]] × 4 × 6 = 12 m.'
    because: Positive velocity, so this area counts as positive.
  - do: 'Below the axis: a triangle 2 s wide and 3 m/s deep, area [[1|2]] × 2 × 3 = 3 m, counted as −3 m.'
    because: 'Negative velocity: the cart is coming back.'
  - do: 'Displacement: 12 − 3 = +9 m. Distance: 12 + 3 = 15 m.'
    because: A displacement keeps the signs, and a distance adds the sizes.
  a: |-
    Displacement: +9 m
    Distance: 15 m
  check: a = [[−3 − 6|6]] = −1.5 m/s², and v_{0}t + [[1|2]]at² = 36 − 27 = 9 m. The same sum at 4 s gives 24 − 12 = 12 m, where the cart turns. It ends 3 m back from there, so it covers 12 + 3 = 15 m.
  visual:
    kind: graph
    params:
      fn: line
      m: -1.5
      c: 6
      xr:
      - 0
      - 6
      yr:
      - -4
      - 7
      points:
      - - 0
        - 6
        - "6 m/s"
      - - 4
        - 0
        - "4 s"
      - - 6
        - -3
        - −3 m/s
    caption: 'Velocity against time: above the axis until 4 s, below it after.'
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/ladder/rung-3-a-stop-in-a-given-distance
  title: 'Rung 3: a stop in a given distance'
  q: A freight elevator rising at 2.4 m/s has 1.8 m left in which to stop. What constant acceleration does that take, and how long does the stop last?
  steps:
  - do: 'Up is positive. Known: v_{0} = 2.4 m/s, v = 0, Δx = 1.8 m. Left out: t.'
    because: Stopping means the final velocity is 0.
  - do: "0 = 2.4² + 2a × 1.8, so a = −[[5.76|3.6]] = −1.6 m/s²."
    because: "2.4² = 5.76 and 2 × 1.8 = 3.6."
  - do: "1.8 = [[1|2]](2.4 + 0)t = 1.2t, so t = 1.5 s."
    because: The average velocity of the stop is half of 2.4 m/s.
  a: −1.6 m/s², for 1.5 s
  check: "2.4 + (−1.6) × 1.5 = 2.4 − 2.4 = 0."
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/ladder/rung-4-two-answers
  title: 'Rung 4: two answers'
  q: A skateboarder rolls onto a long ramp at 3.0 m/s. On the ramp the acceleration is −0.80 m/s² all the time, with up the ramp positive. When is she 5.0 m up the ramp?
  steps:
  - do: "5.0 = 3.0t − 0.40t², which is 0.40t² − 3.0t + 5.0 = 0."
    because: The final velocity is neither known nor wanted, so use Δx = v_{0}t + [[1|2]]at².
  - do: t = [[3.0 ± √{9.0 − 8.0}|0.80]], so t = 2.5 s or t = 5.0 s.
    because: The quadratic formula, with 4 × 0.40 × 5.0 = 8.0.
  - do: At 2.5 s her velocity is 3.0 − 2.0 = +1.0 m/s. At 5.0 s it is 3.0 − 4.0 = −1.0 m/s.
    because: v = v_{0} + at. She passes the point going up, and again rolling back down.
  a: |-
    At 2.5 s on the way up
    At 5.0 s on the way down
  check: 'At 2.5 s: 7.5 − 2.5 = 5.0 m. At 5.0 s: 15.0 − 10.0 = 5.0 m.'
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/ladder/rung-5-a-trip-in-three-stages
  title: 'Rung 5: a trip in three stages'
  q: Two metro stations are 900 m apart. A train leaves one from rest at 1.2 m/s² for 15 s, runs at a constant velocity, then slows at 0.90 m/s² to stop at the other. How long does the trip take?
  steps:
  - do: 'Stage 1: v = 1.2 × 15 = 18 m/s, and Δx = [[1|2]](0 + 18) × 15 = 135 m.'
    because: From rest means v_{0} = 0.
  - do: 'Stage 3: 0 = 18² + 2(−0.90)Δx gives Δx = [[324|1.8]] = 180 m, in a time of [[18|0.90]] = 20 s.'
    because: It starts at 18 m/s and ends at 0.
  - do: 'Stage 2: 900 − 135 − 180 = 585 m at 18 m/s takes [[585|18]] = 32.5 s.'
    because: What is left of the distance is covered at constant velocity.
  - do: 'Total: 15 + 32.5 + 20 = 67.5 s.'
    because: The stages follow one another.
  a: "67.5 s"
  check: 'The velocity graph is one trapezoid with parallel sides of 67.5 s and 32.5 s and a height of 18 m/s: [[1|2]](67.5 + 32.5) × 18 = 900 m.'
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/flash/on-a-velocity-time-graph-what-do
  q: On a velocity-time graph, what do the slope and the area give you?
  a: The slope is the acceleration. The area between the graph and the time axis is the displacement, negative below the axis.
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/flash/you-know-v-0-v-and-a
  q: You know v_{0}, v and a constant acceleration a that is not 0, and nobody mentions time. Which equation gives the displacement?
  a: v² = v_{0}² + 2aΔx, the one that leaves out t.
- id: physics-1/kinematics-and-vectors/motion-graphs-and-1d-kinematics/flash/when-do-the-four-constant-acceleration-equations
  q: When do the four constant-acceleration equations fail?
  a: When the acceleration changes during the interval. If it is constant in each of a few stages, use them on one stage at a time.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: lines
  params:
    m: 2
    b: 4
  caption: 'Read x as time and y as velocity: the slope m is the acceleration, and b is the velocity at the start.'
```

![graph](./assets/diagrams/motion-graphs-and-1d-kinematics-picture-2.svg)
