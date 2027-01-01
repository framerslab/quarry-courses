---
id: "1f0ae9ca-8108-5955-924e-43bd49558f1d"
slug: work-done-by-a-changing-force
title: Work done by a changing force
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/work-done-by-a-changing-force
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Work done by a changing force

## In plain words

Stretch a spring, and the first centimeter takes little effort, the next one more, and the one after that more again. The force changes while you move, and one multiplication cannot handle that. So cut the motion into steps so short that the force hardly changes during any of them. The work of one step is force times step, and all the steps together give the whole work. Now draw the force against the position. Each step is a thin strip under the graph, as tall as the force and as wide as the step. Side by side, the strips fill the space under the line. So the work of a changing force is an area, and for a spring that area is a triangle.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Pull (N) against stretch (m)
    data:
      values:
      - x: 0
        F: 0
      - x: 0.2
        F: 50
    layer:
    - mark: area
      encoding:
        x:
          field: x
          type: quantitative
          title: Stretch x (m)
        "y":
          field: F
          type: quantitative
          title: Pull (N)
          scale:
            domain:
            - 0
            - 60
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: F
          type: quantitative
    - mark: text
      data:
        values:
        - x: 0.14
          F: 12
          label: area = 5 J
        - x: 0.08
          F: 30
          label: slope 250 N/m
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: F
          type: quantitative
        text:
          field: label
caption: 'A spring that pulls back with 250 N for each meter of stretch. The work to stretch it by 0.20 m is the triangle: [[1|2]] × 0.20 × 50 = 5 J.'
```

![Pull (N) against stretch (m). Pull (N) by Stretch x (m). 0 at 0 and 50 at 0.2. Marked: area = 5 J and slope 250 N/m.](./assets/diagrams/work-done-by-a-changing-force-picture-1.svg)

## Why it works

With velocity, thin strips of velocity times time added up to a displacement. Here thin strips of force times distance add up to a work. An ideal spring stretched by x pulls back with the force kx, where k, the **spring constant**, tells how stiff it is. To stretch it slowly you pull with kx as well. That is a line through zero, and the triangle under it is x wide and kx tall, so your work is [[1|2]] × x × kx = [[1|2]]kx². The spring pulls the other way, so its own work is −[[1|2]]kx² on the way out and +[[1|2]]kx² on the way back.

## The rule

For motion in the +x direction, the work of a force F_{x} is the area between its graph and the x axis, counted as negative where the graph lies below the axis. An ideal spring, stretched or squeezed by x from its relaxed length, exerts F_{x} = −kx, with k in N/m. Moving its end slowly from x_{i} to x_{f} takes the work [[1|2]]kx_{f}² − [[1|2]]kx_{i}² from you, and the spring does the opposite work, W_{s} = [[1|2]]kx_{i}² − [[1|2]]kx_{f}².

## How to do it

1. Draw or read the graph with position along the bottom and force up the side.
2. Cut the space between the graph and the axis into rectangles and triangles, at each corner of the graph and at each point where it crosses the axis.
3. Work out each area in newtons times meters, which is joules, and make the ones below the axis negative. If the motion goes toward smaller x, turn all these signs around.
4. Add the areas. For your slow pull on a spring, that is [[1|2]]kx² at the end minus [[1|2]]kx² at the start. The spring's own work is the opposite.
5. If the graph shows the net force and the question asks for a speed, use the total in the work-energy theorem.

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/work-done-by-a-changing-force/example
title: Opening a screen door
q: The spring of a screen door has k = 180 N/m. It is already stretched by 0.10 m when the door is closed, and by 0.35 m when the door is wide open. How much work do you do on the spring when you open the door slowly?
steps:
- do: 'At the end: [[1|2]] × 180 × 0.35² = 90 × 0.1225 = 11.025 J.'
  because: This is the whole triangle from the relaxed length to 0.35 m.
- do: 'At the start: [[1|2]] × 180 × 0.10² = 90 × 0.0100 = 0.90 J.'
  because: This small triangle was already there when the door was closed.
- do: 'Your work: 11.025 − 0.90 ≈ 10.1 J.'
  because: The area between the two stretches is the large triangle minus the small one.
a: about 10.1 J
check: The spring's own pull climbs steadily from 180 × 0.10 = 18 N to 180 × 0.35 = 63 N. The average is 40.5 N, and over 0.25 m of stretch that is 40.5 × 0.25 ≈ 10.1 J.
```

## The trap

Multiplying the last force by the whole distance. For a spring that starts relaxed that gives kx × x = kx², which is twice too much. The pull is kx only at the very end. All the way there it was smaller.

## Other ways to see it

```quarry-ways
- label: By the average
  text: 'Stretch a relaxed spring by 0.20 m, until you pull with 50 N. Your pull climbed steadily from 0 to 50 N, so on average it was 25 N. The work is the average force times the distance: 25 N × 0.20 m = 5 J.'
- label: Twice the stretch, four times the work
  text: Double the stretch and the triangle becomes twice as wide and also twice as tall, so its area is four times as large. With k = 250 N/m, the first 0.20 m costs 5 J, and the first 0.40 m costs 20 J.
  visual:
    kind: fntable
    params:
      in: stretch (m)
      out: work (J)
      x:
      - "0"
      - "0.1"
      - "0.2"
      - "0.3"
      - "0.4"
      "y":
      - "0"
      - "1.25"
      - "5"
      - "11.25"
      - "20"
    caption: '[[1|2]] × 250 × x² for each stretch x.'
```

## Common mistakes

```quarry-counter
- wrong: Stretching a spring from x_{i} to x_{f} takes [[1|2]]k(x_{f} − x_{i})².
  why: That treats the spring as if it were relaxed at x_{i}. With k = 100 N/m, from 0.10 m to 0.30 m it gives 2 J, but the pull runs from 10 N to 30 N, and 20 N on average over 0.20 m is 4 J.
  right: 'Square each stretch first, then subtract: [[1|2]]kx_{f}² − [[1|2]]kx_{i}².'
- wrong: Squeezing a spring takes negative work from you, because x is negative.
  why: x is squared, and your push points the way the end of the spring moves.
  right: Squeezing an ideal spring by 0.05 m takes the same positive work as stretching it by 0.05 m.
```

## Tips

- You can count on the average of the first and the last force only where the graph between them is a straight line. For any other shape, use the area.
- Check the unit of the area: newtons up the side times meters along the bottom is joules.

## Reminders

```quarry-remind
- skill: Newton's laws and free-body diagrams
  text: The spring force is F = −kx. The minus sign says that the spring always pushes or pulls back toward its relaxed length.
- skill: Work and the work-energy theorem
  text: W_{net} = K_{f} − K_{i} holds for changing forces too, once their work is found as an area.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/ladder/rung-1-a-steady-push-that-fades
  title: 'Rung 1: a steady push that fades'
  q: A crew pushes a stalled cart with 300 N for the first 4.0 m. Then they ease off, and the push falls in a straight line to 0 at the 10 m mark. How much work do they do?
  steps:
  - do: 'The rectangle: 300 × 4.0 = 1,200 J.'
    because: The force is constant over the first 4.0 m.
  - do: 'The triangle: [[1|2]] × 6.0 × 300 = 900 J.'
    because: From 4.0 m to 10 m is 6.0 m, and the force falls from 300 N to 0.
  - do: 'Together: 2,100 J.'
    because: The two areas lie side by side.
  a: "2,100 J"
  check: 'The space is one trapezoid with parallel sides of 10 m and 4 m and a height of 300 N: [[1|2]] × (10 + 4) × 300 = 2,100 J.'
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/ladder/rung-2-a-spring-lets-go
  title: 'Rung 2: a spring lets go'
  q: A spring with k = 800 N/m is squeezed by 0.060 m and then pushes a 0.20 kg puck, at rest at first, across a smooth level table. How fast is the puck when the spring is back at its relaxed length?
  steps:
  - do: 'The spring''s work: [[1|2]] × 800 × 0.060² − 0 = 400 × 0.0036 = 1.44 J.'
    because: W_{s} = [[1|2]]kx_{i}² − [[1|2]]kx_{f}², and x_{f} = 0. The spring pushes along the motion, so the work is positive.
  - do: "1.44 = [[1|2]] × 0.20 × v_{f}², so v_{f}² = 14.4."
    because: The spring is the only force that does work, and the puck starts at rest.
  - do: v_{f} ≈ 3.79 m/s.
    because: √{14.4} ≈ 3.79.
  a: about 3.79 m/s
  check: 'The push falls steadily from 800 × 0.060 = 48 N to 0, so it averages 24 N, and 24 × 0.060 = 1.44 J. For the speed: [[1|2]] × 0.20 × 3.79² ≈ 1.44 J.'
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/ladder/rung-3-the-next-squeeze
  title: 'Rung 3: the next squeeze'
  q: Squeezing a relaxed spring by 0.040 m takes 3.2 J. What is its spring constant, and how much work does it take to squeeze it 0.040 m further?
  steps:
  - do: "3.2 = [[1|2]]k × 0.040², so k = [[2 × 3.2|0.0016]] = 4,000 N/m."
    because: Solve W = [[1|2]]kx² for k.
  - do: 'From relaxed to 0.080 m: [[1|2]] × 4,000 × 0.080² = 12.8 J.'
    because: The stretch or squeeze in the formula always counts from the relaxed length.
  - do: 'The second part alone: 12.8 − 3.2 = 9.6 J.'
    because: Subtract the work already done.
  a: |-
    k = 4,000 N/m
    9.6 J, three times the first part
  check: During the second part the force climbs from 160 N to 320 N. The average is 240 N, and 240 × 0.040 = 9.6 J.
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/ladder/rung-4-where-is-it-fastest
  title: 'Rung 4: where is it fastest'
  q: A 4.0 kg trolley passes x = 0 at 3.0 m/s, moving toward +x. The graph shows the net force on it. Where is it fastest, how fast is it there, and how fast is it at x = 7 m?
  visual:
    kind: vega_lite
    given: true
    params:
      spec:
        title: Net force (N) against position (m)
        data:
          values:
          - x: 0
            F: 8
          - x: 3
            F: 8
          - x: 7
            F: -8
        layer:
        - mark: line
          encoding:
            x:
              field: x
              type: quantitative
              title: Position x (m)
            "y":
              field: F
              type: quantitative
              title: Net force (N)
              scale:
                domain:
                - -10
                - 10
        - mark: rule
          data:
            values:
            - F: 0
          encoding:
            "y":
              field: F
              type: quantitative
    caption: "8 N up to x = 3 m, then a straight line down through 0 at x = 5 m to −8 N at x = 7 m."
  steps:
  - do: It is fastest at x = 5 m.
    because: Up to there the net force points forward and adds kinetic energy. After it the force points backward.
  - do: 'From 0 to 5 m: 8 × 3 + [[1|2]] × 2 × 8 = 24 + 8 = 32 J.'
    because: A rectangle and a triangle, both above the axis.
  - do: 'K at 5 m: [[1|2]] × 4.0 × 3.0² + 32 = 18 + 32 = 50 J, so v = √{[[2 × 50|4.0]]} = 5.0 m/s.'
    because: The area under the net force is the net work.
  - do: 'From 5 to 7 m: −[[1|2]] × 2 × 8 = −8 J. So K = 42 J and v = √{21} ≈ 4.58 m/s.'
    because: This triangle lies below the axis.
  a: |-
    Fastest at x = 5 m, at 5.0 m/s
    At x = 7 m: about 4.58 m/s
  check: The whole area from 0 to 7 m is 24 + 8 − 8 = 24 J, and 18 + 24 = 42 J.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/flash/what-does-the-area-under-a
  q: What does the area under a graph of force against position give?
  a: The work of that force, for motion in the +x direction. Area below the axis counts as negative.
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/flash/how-much-work-does-it-take
  q: How much work does it take to stretch an ideal spring by x from its relaxed length?
  a: '[[1|2]]kx².'
- id: physics-1/work-energy-and-power/work-done-by-a-changing-force/flash/a-relaxed-spring-is-stretched-by
  q: A relaxed spring is stretched by 1 cm, then by 1 cm more. How does the work for the second centimeter compare with the first?
  a: 'It is three times as large: the whole 2 cm takes four times the work of the first centimeter.'
```

## More pictures

```quarry-visuals
- kind: explorer
  name: lines
  params:
    m: 2
    b: 0
  caption: 'Read x as the stretch and y as the force of your pull. The slope m is the spring constant: a stiffer spring has a steeper line. Leave b at 0, because a relaxed spring needs no pull.'
```

![graph](./assets/diagrams/work-done-by-a-changing-force-picture-2.svg)
