---
id: da17759b-3eed-50d3-8081-94486d4580f9
slug: simple-harmonic-motion-and-resonance
title: Simple harmonic motion and resonance
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Simple harmonic motion and resonance

## In plain words

Tie a block to a spring on a smooth table, pull it out and let go. The spring pulls it back, it runs past the middle, and the spring, squeezed now, turns it around again on the other side. Pull it twice as far and the force back is twice as strong, so the longer trip goes faster, and each swing takes the same time. Motion under a force like that is called **simple harmonic motion**, SHM for short. The farthest it gets from the middle is the **amplitude**, and the time for one full cycle is the period. A real swing dies out as friction takes its energy. That is **damping**. Small pushes in step with the swing's own rhythm do the opposite and build it up. That is **resonance**. Every playground swing shows both.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Displacement from the middle (cm)
    data:
      values:
      - t: 0
        x: 8
      - t: 0.02
        x: 7.6
      - t: 0.04
        x: 6.6
      - t: 0.06
        x: 5
      - t: 0.08
        x: 2.9
      - t: 0.1
        x: 0.6
      - t: 0.12
        x: -1.8
      - t: 0.14
        x: -4
      - t: 0.16
        x: -5.9
      - t: 0.18
        x: -7.2
      - t: 0.2
        x: -7.9
      - t: 0.22
        x: -7.9
      - t: 0.24
        x: -7.2
      - t: 0.26
        x: -5.8
      - t: 0.28
        x: -3.9
      - t: 0.3
        x: -1.7
      - t: 0.32
        x: 0.7
      - t: 0.34
        x: 3
      - t: 0.36
        x: 5.1
      - t: 0.38
        x: 6.7
      - t: 0.4
        x: 7.7
      - t: 0.42
        x: 8
      - t: 0.44
        x: 7.6
      - t: 0.46
        x: 6.5
      - t: 0.48
        x: 4.9
      - t: 0.5
        x: 2.8
      - t: 0.52
        x: 0.4
      - t: 0.54
        x: -1.9
      - t: 0.56
        x: -4.2
      - t: 0.58
        x: -6
      - t: 0.6
        x: -7.3
      - t: 0.62
        x: -7.9
      - t: 0.64
        x: -7.9
      - t: 0.66
        x: -7.1
      - t: 0.68
        x: -5.7
      - t: 0.7
        x: -3.8
      - t: 0.72
        x: -1.6
      - t: 0.74
        x: 0.8
      - t: 0.76
        x: 3.1
      - t: 0.78
        x: 5.2
      - t: 0.8
        x: 6.8
      - t: 0.82
        x: 7.7
      - t: 0.84
        x: 8
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (s)
        "y":
          field: x
          type: quantitative
          title: Displacement (cm)
          scale:
            domain:
            - -10
            - 12
    - mark: text
      data:
        values:
        - t: 0.09
          x: 8
          label: A = 8 cm
        - t: 0.42
          x: 8.4
          label: T = 0.42 s
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: x
          type: quantitative
        text:
          field: label
caption: A block on a spring, let go 8 cm from the middle. It is back where it started after 0.42 s, one period T, and again after 0.84 s.
```

![Displacement from the middle (cm). Displacement (cm) by Time (s). From 8 at 0 down to −7.9 at 0.2, level to −7.9 at 0.22, up to 8 at 0.42, down to −7.9 at 0.62, level to −7.9 at 0.64 and up to 8 at 0.84. Marked: A = 8 cm and T = 0.42 s.](./assets/diagrams/simple-harmonic-motion-and-resonance-picture-1.svg)

## Why it works

Let a point go around a circle of radius A, turning ω radians each second, and watch its shadow on a wall. The shadow is at x = A cos ωt. The point's acceleration is ω²A toward the center, and the shadow of that is −ω²A cos ωt, which is −ω²x. A mass on a spring has ma = −kx, so its acceleration is −[[k|m]]x. The two agree when ω² = [[k|m]]. So the mass moves exactly as the shadow does, and one cycle takes one turn of the circle: T = [[2π|ω]] = 2π√{[[m|k]]}. The amplitude A dropped out on the way.

## The rule

If the net force is F = −kx, with x measured from the resting place, then a = −ω²x with ω = √{[[k|m]]}, and x = A cos(ωt + φ). The angle φ fits the start: let go from rest at x = A, and φ = 0. The period is T = [[2π|ω]], and the frequency, the number of cycles each second, is f = [[1|T]] = [[ω|2π]]. The speed is greatest in the middle, v_{max} = ωA. The acceleration is largest in size at the ends, a_{max} = ω²A. Without friction the energy stays the same: [[1|2]]mv² + [[1|2]]kx² = [[1|2]]kA².

## How to do it

1. Find the resting place, where the net force is 0, and measure x from there. A mass that hangs from a spring rests lower down, and swings around that lower point with the same period.
2. Find ω: from √{[[k|m]]} if you know the spring, or from 2πf or [[2π|T]] if you know the timing.
3. For a speed at a certain place, use the energy. It gives v = ω√{A² − x²}.
4. For a position at a certain time, use x = A cos(ωt + φ), with the calculator set to radians.

## Table

```quarry-table
head:
- Place
- Speed
- Size of the acceleration
rows:
- - One end, x = A
  - "0"
  - ω²A, the greatest
- - Halfway, x = [[A|2]]
  - about 0.87ωA
  - '[[1|2]]ω²A'
- - The middle, x = 0
  - ωA, the greatest
  - "0"
- - The other end, x = −A
  - "0"
  - ω²A, the greatest
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/example
title: A block on a spring
q: A 0.40 kg block slides without friction on a spring of 90 N/m. It is pulled 8.0 cm from the middle and let go. Find its period, its greatest speed, and its speed 4.8 cm from the middle.
steps:
- do: ω = √{[[90|0.40]]} = √{225} = 15 rad/s, so T = [[2π|15]] ≈ 0.42 s.
  because: The spring and the mass fix ω. The 8.0 cm plays no part.
- do: v_{max} = ωA = 15 × 0.080 = 1.2 m/s.
  because: The amplitude is the distance at which it was let go, in meters.
- do: v = 15 × √{0.080² − 0.048²} = 15 × √{0.004096} = 15 × 0.064 = 0.96 m/s.
  because: The energy gives v = ω√{A² − x²}.
a: |-
  T ≈ 0.42 s
  v_{max} = 1.2 m/s
  v = 0.96 m/s at 4.8 cm
check: At 4.8 cm the spring holds [[1|2]](90)(0.048)² ≈ 0.104 J and the block [[1|2]](0.40)(0.96)² ≈ 0.184 J. Together that is 0.288 J, the same as [[1|2]](90)(0.080)². The greatest kinetic energy, [[1|2]](0.40)(1.2)², is 0.288 J as well, and [[2π|0.42]] ≈ 15 rad/s.
```

## The trap

Thinking that nothing happens at the ends, because the mass stands still there. The speed is 0, but the net force is at its largest there, and so is the acceleration. In the middle it is the other way around: full speed and no acceleration.

## Other ways to see it

```quarry-ways
- label: Twice as far, twice as fast
  text: Let the block of the picture go from 8 cm, and then again from 16 cm. After 0.02 s it is at 7.6 cm the first time and at 15.3 cm the second. After 0.06 s it is at 5.0 and 9.9 cm, and after 0.10 s at 0.6 and 1.1 cm. Within the rounding, the second number is always twice the first. So both times it gets to the middle at the same moment.
- label: As the shadow of a circle
  text: Look at a bicycle wheel from the side, edge on, while a reflector goes around on its spokes. You see the reflector only move back and forth, slowing at the ends and racing through the middle. That is SHM.
  visual:
    kind: unit_circle
    params:
      deg: 50
      coords: true
      label: P
    caption: P goes around at a steady rate. The point below it on the x axis, at cos θ, moves in SHM. Here the amplitude is 1.
- label: At the bottom of a valley
  text: Near its lowest point, almost every smooth energy curve looks like the parabola [[1|2]]kx². So a thing that rests in a stable place, with one way to move, swings very nearly in SHM when it is nudged a little and friction is small. A bridge or a guitar string has several patterns in which it can swing, and each pattern by itself swings like this.
```

## Going further

```quarry-parts
- title: The pendulum
  plain: A small weight on a string of length L swings through a low arc. Moved a distance x along the arc, it is pulled back along the arc with mg sin θ. For a small angle in radians, sin θ is very close to θ, and θ = [[x|L]], so the pull back is close to [[mg|L]]x. That is a spring's law, with [[mg|L]] in the place of k.
  facts:
  - ω = √{[[mg/L|m]]} = √{[[g|L]]}, so T = 2π√{[[L|g]]}. The mass cancels.
  - The formula is for small swings. Let go at 15°, a pendulum takes 0.4% longer than the formula says. Let go at 45°, it takes 4% longer.
  - A solid body that swings from a pivot through small angles has T = 2π√{[[I|mgd]]}, where I is its moment of inertia about the pivot and d is the distance from the pivot to its center of mass.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/parts/the-pendulum/example
    title: A pendulum made to measure
    q: How long must a pendulum be to swing once, there and back, in 1.6 s?
    steps:
    - do: T² = 4π²[[L|g]], so L = [[gT²|4π²]].
      because: Square both sides to free L from the root.
    - do: L ≈ [[9.8 × 1.6²|39.48]] ≈ [[25.09|39.48]] ≈ 0.64 m.
      because: "4π² ≈ 39.48."
    a: About 0.64 m
    check: "2π√{[[0.6355|9.8]]} ≈ 2π × 0.2546 ≈ 1.60 s."
- title: Damping
  plain: 'Friction and drag take energy out of every swing, so the amplitude shrinks. With light damping, the mass swings through the middle many times, a little less far each time. With heavy damping a mass let go from rest creeps back and never swings through. Between the two lies critical damping: for a mass let go from rest, the quickest way back that does not swing past the middle. The shock absorbers of a car are there to damp its bounce after a bump.'
  facts:
  - If the drag is a force −bv, damping is critical when b = 2√{mk}. Below that the mass swings, and above it the mass creeps.
  - The energy goes as A². When the amplitude falls to 90%, the energy falls to 0.90² = 81%.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Let go at 1, with three dampings
        data:
          values:
          - t: 0
            x: 1
          - t: 0.25
            x: 0.88
          - t: 0.5
            x: 0.59
          - t: 0.75
            x: 0.21
          - t: 1
            x: -0.16
          - t: 1.25
            x: -0.43
          - t: 1.5
            x: -0.56
          - t: 1.75
            x: -0.55
          - t: 2
            x: -0.41
          - t: 2.25
            x: -0.2
          - t: 2.5
            x: 0.01
          - t: 2.75
            x: 0.2
          - t: 3
            x: 0.3
          - t: 3.25
            x: 0.33
          - t: 3.5
            x: 0.27
          - t: 3.75
            x: 0.16
          - t: 4
            x: 0.04
          - t: 4.25
            x: -0.08
          - t: 4.5
            x: -0.16
          - t: 4.75
            x: -0.19
          - t: 5
            x: -0.17
          - t: 5.5
            x: -0.05
          - t: 6
            x: 0.07
        layer:
        - mark: line
          encoding:
            x:
              field: t
              type: quantitative
              title: Time (s)
            "y":
              field: x
              type: quantitative
              title: Displacement
              scale:
                domain:
                - -0.7
                - 1.1
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - t: 0
              x: 1
            - t: 0.5
              x: 0.74
            - t: 1
              x: 0.41
            - t: 1.5
              x: 0.2
            - t: 2
              x: 0.09
            - t: 2.5
              x: 0.04
            - t: 3
              x: 0.02
            - t: 4
              x: 0
            - t: 6
              x: 0
          encoding:
            x:
              field: t
              type: quantitative
            "y":
              field: x
              type: quantitative
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - t: 0
              x: 1
            - t: 0.5
              x: 0.85
            - t: 1
              x: 0.69
            - t: 1.5
              x: 0.56
            - t: 2
              x: 0.45
            - t: 2.5
              x: 0.37
            - t: 3
              x: 0.3
            - t: 4
              x: 0.2
            - t: 5
              x: 0.13
            - t: 6
              x: 0.09
          encoding:
            x:
              field: t
              type: quantitative
            "y":
              field: x
              type: quantitative
        - mark: text
          data:
            values:
            - t: 3.35
              x: 0.45
              label: light
            - t: 1.95
              x: 0.64
              label: heavy
            - t: 1.75
              x: 0.2
              label: critical
          encoding:
            x:
              field: t
              type: quantitative
            "y":
              field: x
              type: quantitative
            text:
              field: label
    caption: One mass and spring with three amounts of drag. Light damping (solid) swings, heavy damping (dotted) creeps, and critical damping (dashed) settles soonest without passing the middle.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/parts/damping/example
    title: A swing that shrinks
    q: Each swing of a lamp on a cord reaches 90% as far as the swing before. After how many swings does it reach less than half as far as at the start?
    steps:
    - do: After n swings the amplitude is 0.90^{n} of the first one.
      because: Every swing multiplies it by 0.90.
    - do: "0.90^{6} ≈ 0.53 and 0.90^{7} ≈ 0.48."
      because: Multiply on until the result falls below 0.50.
    a: After 7 swings
    check: "0.90^{7} = 0.90^{6} × 0.90 ≈ 0.5314 × 0.90 ≈ 0.478, below 0.50, and 0.5314 is above it."
- title: Driving and resonance
  plain: Now push and pull the mass to and fro at a rate you choose, with a force that rises and falls like a sine curve. With some friction it settles, after a while, into swinging at your rate and not at its own. How far it swings depends on how close the two rates are. Near its own rate, the **natural frequency**, each push adds energy to the motion already there, and a weak push makes a large swing. The swing stops growing when friction takes out as much energy in each cycle as the pushes put in.
  facts:
  - The natural frequency is f_{0} = [[1|2π]]√{[[k|m]]}.
  - With light damping the peak is tall, narrow and very close to f_{0}. More damping makes it lower and wider, and moves it to a slightly lower rate. With a great deal of damping no peak is left.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Amplitude against push rate
        data:
          values:
          - r: 0.2
            a: 1.04
          - r: 0.4
            a: 1.19
          - r: 0.6
            a: 1.54
          - r: 0.7
            a: 1.89
          - r: 0.8
            a: 2.54
          - r: 0.85
            a: 3.07
          - r: 0.9
            a: 3.82
          - r: 0.95
            a: 4.68
          - r: 1
            a: 5
          - r: 1.05
            a: 4.28
          - r: 1.1
            a: 3.29
          - r: 1.15
            a: 2.52
          - r: 1.2
            a: 2
          - r: 1.3
            a: 1.36
          - r: 1.4
            a: 1
          - r: 1.6
            a: 0.63
          - r: 1.8
            a: 0.44
          - r: 2
            a: 0.33
        layer:
        - mark: line
          encoding:
            x:
              field: r
              type: quantitative
              title: Push rate ÷ natural rate
            "y":
              field: a
              type: quantitative
              title: Amplitude
              scale:
                domain:
                - 0
                - 5.8
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - r: 0.2
              a: 1.03
            - r: 0.4
              a: 1.13
            - r: 0.6
              a: 1.32
            - r: 0.8
              a: 1.55
            - r: 0.9
              a: 1.59
            - r: 1
              a: 1.5
            - r: 1.1
              a: 1.31
            - r: 1.2
              a: 1.1
            - r: 1.4
              a: 0.75
            - r: 1.6
              a: 0.53
            - r: 1.8
              a: 0.39
            - r: 2
              a: 0.3
          encoding:
            x:
              field: r
              type: quantitative
            "y":
              field: a
              type: quantitative
        - mark: text
          data:
            values:
            - r: 1.4
              a: 4
              label: light damping
            - r: 1
              a: 0.3
              label: more damping
          encoding:
            x:
              field: r
              type: quantitative
            "y":
              field: a
              type: quantitative
            text:
              field: label
    caption: The same push at different rates, with light damping (solid) and more damping (dashed). The side axis counts how many times farther the mass moves than the same force, held steady, would move it.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/parts/driving-and-resonance/example
    title: The washing machine that walks
    q: The tub of a washing machine, 65 kg with its load, hangs on springs that act together like one spring of 2.6 × 10^{4} N/m. The load is lumped to one side, so the turning drum pushes the tub once each turn. The damping is light. Near what spin rate does the tub shake the most?
    steps:
    - do: ω = √{[[2.6 × 10^{4}|65]]} = √{400} = 20 rad/s.
      because: This is the tub's own rate on its springs.
    - do: f_{0} = [[20|2π]] ≈ 3.2 turns each second, or 20 × 60 ÷ 2π ≈ 190 turns a minute.
      because: One push a turn, so the pushes come at the natural frequency when the drum turns at that rate. With light damping the shaking is greatest very near it.
    a: Near 190 turns a minute
    check: T = 2π√{[[65|26,000]]} = 2π × 0.0500 ≈ 0.314 s, and 60 ÷ 0.314 ≈ 191. On its way up to full speed the drum passes this rate, which is when the machine rattles.
```

## Common mistakes

```quarry-counter
- wrong: A wider swing takes longer.
  why: The force grows in step with the distance, so the extra distance is covered at extra speed.
  right: In SHM the period depends on m and k, or on L and g for a pendulum with small swings, never on the amplitude.
- wrong: Resonance takes a strong push.
  why: What counts is the timing. A weak push in step adds a little energy on every cycle.
  right: Push at the natural frequency, and even a small force builds a large swing if the damping is light.
```

## Tips

- Use ω, in radians each second, in x = A cos ωt, ωA and ω²A. If a question gives f in hertz, multiply by 2π first.
- Stiffer means quicker, and heavier means slower. Check that your formula says so.

## Reminders

```quarry-remind
- skill: Potential energy and energy curves
  text: A spring stretched or squeezed by x stores [[1|2]]kx², and pulls back toward the bottom of that curve.
- skill: Uniform circular motion and turns
  text: A point that turns ω radians each second on a circle of radius A has the speed ωA and the acceleration ω²A toward the center.
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/ladder/rung-1-from-a-count-to-omega
  title: 'Rung 1: from a count to ω'
  q: A buoy bobs up and down 15 times a minute. Find its period, its frequency and ω.
  steps:
  - do: T = 60 s ÷ 15 = 4.0 s, and f = [[1|4.0]] = 0.25 Hz.
    because: One hertz, 1 Hz, is one cycle each second.
  - do: ω = 2πf = 2π × 0.25 ≈ 1.57 rad/s.
    because: One cycle is a full turn of the circle, 2π radians.
  a: |-
    T = 4.0 s
    f = 0.25 Hz
    ω ≈ 1.57 rad/s
  check: '[[2π|1.57]] ≈ 4.0 s.'
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/ladder/rung-2-change-two-things
  title: 'Rung 2: change two things'
  q: A block on a spring is replaced by one 2.25 times as heavy, and the new block is let go 3 times as far from the middle. What happens to the period, and what happens to the energy?
  steps:
  - do: The period is multiplied by √{2.25} = 1.5.
    because: T = 2π√{[[m|k]]}. The amplitude does not appear in it.
  - do: The energy is multiplied by 3² = 9.
    because: E = [[1|2]]kA². The mass does not appear in it.
  a: |-
    The period is 1.5 times as long
    The energy is 9 times as large
  check: The greatest speed ωA is multiplied by [[3|1.5]] = 2, so [[1|2]]mv² is multiplied by 2.25 × 4 = 9.
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/ladder/rung-3-time-a-spring-to-measure-it
  title: 'Rung 3: time a spring to measure it'
  q: A 0.30 kg bag bounces on a spring and makes 5 full cycles in 4.0 s. How stiff is the spring?
  steps:
  - do: T = 4.0 ÷ 5 = 0.80 s.
    because: Timing several cycles and dividing gives a steadier value than timing one.
  - do: T² = 4π²[[m|k]], so k = [[4π²m|T²]] ≈ [[39.48 × 0.30|0.64]] ≈ 18.5 N/m.
    because: Square the formula for the period and solve for k.
  a: About 18.5 N/m
  check: √{[[18.5|0.30]]} ≈ 7.85 rad/s, and [[2π|7.85]] ≈ 0.80 s.
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/ladder/rung-4-no-mass-no-spring-constant
  title: 'Rung 4: no mass, no spring constant'
  q: Hung on a spring, a mass comes to rest with the spring stretched by 6.2 cm. You pull it a little lower and let go. What is its period?
  steps:
  - do: At rest, k × 0.062 = mg, so [[m|k]] = [[0.062|g]].
    because: The spring's pull balances the weight.
  - do: T = 2π√{[[0.062|9.8]]} ≈ 2π × 0.0795 ≈ 0.50 s.
    because: The period needs only the ratio of m to k.
  a: About 0.50 s
  check: 'Try a mass of 1.0 kg: k = [[9.8|0.062]] ≈ 158 N/m, and 2π√{[[1.0|158]]} ≈ 0.50 s.'
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/ladder/rung-5-a-bucket-on-a-deck
  title: 'Rung 5: a bucket on a deck'
  q: In a swell, the deck of a small boat rises and falls in SHM, once every 2.0 s. An empty bucket stands on it. How far above and below its middle must the deck move before the bucket begins to lift off?
  steps:
  - do: The bucket lifts off when the deck accelerates downward faster than g.
    because: Only gravity pulls the bucket down. The deck can push it, but not pull it.
  - do: The deck's greatest downward acceleration is ω²A, at the top. So the limit is ω²A = g.
    because: The acceleration points toward the middle and is greatest at the ends.
  - do: ω = [[2π|2.0]] = π ≈ 3.14 rad/s, and A = [[9.8|π²]] ≈ [[9.8|9.87]] ≈ 0.99 m.
    because: One cycle is 2π radians, and it takes 2.0 s.
  a: About 1.0 m, which is 2.0 m from the lowest to the highest point
  check: "9.87 × 0.993 ≈ 9.8 m/s². A slower swell would need a larger amplitude, as you would expect."
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/flash/you-double-the-mass-of-a
  q: You double the mass of a pendulum's bob. What happens to its period?
  a: Nothing. T = 2π√{[[L|g]]} has no mass in it.
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/flash/in-shm-where-is-the-speed
  q: In SHM, where is the speed greatest, and where is the acceleration greatest?
  a: The speed is greatest in the middle. The acceleration is largest in size at the two ends.
- id: physics-1/gravity-waves-fluids-and-heat/simple-harmonic-motion-and-resonance/flash/a-driven-swing-stops-growing-at
  q: A driven swing stops growing at resonance. What sets its final size?
  a: Damping. The swing grows until friction takes out as much energy in each cycle as the pushes put in.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: sinusoid
  params:
    a: 2
    b: 1
    c: 0
    d: 0
  caption: 'Read x as time and y as displacement from the middle. Change the amplitude A: the waves grow taller and the period stays the same. Change ω, and the period changes.'
```

![graph](./assets/diagrams/simple-harmonic-motion-and-resonance-picture-2.svg)
