---
id: f9d1dc72-ac68-5af7-8367-de8355b7eb0d
slug: moments-of-inertia-and-the-parallel-axis-theorem
title: Moments of inertia of common shapes and the parallel-axis theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Moments of inertia of common shapes and the parallel-axis theorem

## In plain words

A hoop and a solid disk can have the same mass and the same size, yet the hoop is harder to spin up, because all of its mass sits out at the rim. For any body, the moment of inertia is the mass times the average of r², where r runs over the distances of all its bits from the axis. In a thin hoop every bit is at distance R, so the average of r² is R². In a uniform disk the average comes out at half of that. The axis matters too. Of all parallel axes, the one through the center of mass has the smallest I. For an axis off to one side of it I is larger, by an amount the **parallel-axis theorem** gives in one line.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: I ÷ MR² about a central axis
    data:
      values:
      - shape: Ball
        c: 0.4
      - shape: Disk
        c: 0.5
      - shape: Shell
        c: 0.667
      - shape: Hoop
        c: 1
    mark: bar
    encoding:
      x:
        field: shape
        type: nominal
        title: Same mass, same radius
      "y":
        field: c
        type: quantitative
        title: I ÷ MR²
caption: For one mass and one radius, I is 0.40MR² for a solid ball, 0.50MR² for a disk, 0.67MR² for a thin hollow ball and 1.00MR² for a hoop. The farther out the mass lies, the taller the bar.
```

![I ÷ MR² about a central axis. I ÷ MR² by Same mass, same radius. Ball 0.4, Disk 0.5, Shell 0.667 and Hoop 1.](./assets/diagrams/moments-of-inertia-and-the-parallel-axis-theorem-picture-1.svg)

## Why it works

Put the center of mass at x = 0 and the new axis at x = d. A bit of mass m at (x, y) has squared distance (x − d)² + y² from the new axis, which is (x² + y²) − 2dx + d². Multiply by m and add over the whole body. The first group is I_{cm}. The middle one is −2dΣmx, and Σmx = 0 because the center of mass is at x = 0. The last is Md². So I = I_{cm} + Md². Since Md² is never negative, no parallel axis has a smaller I than the one through the center of mass.

## The rule

I = M · (average of r² over the body's mass). **Parallel-axis theorem**: I = I_{cm} + Md², where I_{cm} is taken about an axis through the center of mass and d is the perpendicular distance from it to a parallel axis. Moments of inertia about the same axis add. The table gives uniform shapes of mass M; the solid ball's [[2|5]] comes from adding thin shells with calculus.

## How to do it

1. Say where the axis is and which way it points.
2. Find the shape with that axis in the table. If it is there, use it.
3. If the axis is parallel to one in the table that passes through the center of mass, measure the distance d between them and add Md².
4. For a body made of parts, find every part's I about the one axis, then add. For a hole, subtract the I of the missing piece.
5. Check the size: I can never be more than M times the square of the farthest distance from the axis.

## Table

```quarry-table
head:
- Uniform body
- Axis
- I
rows:
- - Thin hoop or thin-walled pipe, radius R
  - its own axis, through the center
  - MR²
- - Solid disk or cylinder, radius R
  - its own axis, through the center
  - '[[1|2]]MR²'
- - Thin hollow ball, radius R
  - any line through the center
  - '[[2|3]]MR²'
- - Solid ball, radius R
  - any line through the center
  - '[[2|5]]MR²'
- - Thin rod, length L
  - across the rod, through its middle
  - '[[1|12]]ML²'
- - Thin rod, length L
  - across the rod, through one end
  - '[[1|3]]ML²'
```

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/example
title: A slat hung from a hole
q: A thin, uniform wooden slat of mass 1.2 kg is 0.80 m long. It swings about a nail through a small hole 0.20 m from one end, with the nail at right angles to the slat. Find its moment of inertia about the nail.
steps:
- do: 'About the middle: I_{cm} = [[1|12]]ML² = [[1|12]] · 1.2 · 0.80² = 0.064 kg·m².'
  because: The slat is a uniform thin rod, and its center of mass is its middle.
- do: 'Distance between the axes: d = 0.40 − 0.20 = 0.20 m.'
  because: The middle is 0.40 m from the end and the hole is 0.20 m from that end.
- do: Md² = 1.2 · 0.20² = 0.048 kg·m².
  because: This is the extra for moving the axis off the center of mass.
- do: I = 0.064 + 0.048 = 0.112 kg·m².
  because: I = I_{cm} + Md².
a: "0.112 kg·m²"
check: 'Cut the slat at the nail into rods of 0.20 m (0.30 kg) and 0.60 m (0.90 kg), each turning about its end: [[1|3]] · 0.30 · 0.20² + [[1|3]] · 0.90 · 0.60² = 0.004 + 0.108 = 0.112 kg·m².'
```

## The trap

Using I = I_{cm} + Md² between two axes when neither passes through the center of mass. From one end of a rod to the other, adding ML² to [[1|3]]ML² gives [[4|3]]ML², yet by symmetry both ends have [[1|3]]ML². Go through the center: first back to I_{cm}, then out to the new axis.

## Other ways to see it

```quarry-ways
- label: The disk, cut into rings of equal area
  text: 'Cut a uniform disk into many thin rings of equal area, so that each holds the same mass. The area inside radius r is πr², so from ring to ring the value of r² climbs in equal steps, from 0 at the center to R² at the rim. The average of evenly spaced values is halfway along: [[1|2]]R². So I = [[1|2]]MR².'
- label: The thin hollow ball, by symmetry
  text: Every bit of a thin spherical shell has x² + y² + z² = R². No direction is special, so x², y² and z² have the same average, [[1|3]]R². The squared distance from the z-axis is x² + y², whose average is [[2|3]]R². So I = [[2|3]]MR².
- label: The rod, cut in half
  text: 'About one end, a uniform thin rod must have I = kML² for some number k, the same for every such rod. About its middle it is two half rods turning about their ends: 2 · k · [[M|2]] · ([[L|2]])² = [[k|4]]ML². The parallel-axis theorem with d = [[L|2]] says that k = [[k|4]] + [[1|4]], so k = [[1|3]]. That gives [[1|3]]ML² about an end and [[1|12]]ML² about the middle.'
```

## Common mistakes

```quarry-counter
- wrong: Two wheels with the same mass and the same radius must have the same moment of inertia.
  why: I depends on where the mass lies between the axis and the rim.
  right: A hoop has MR² and a uniform disk has [[1|2]]MR².
- wrong: A rod about its end has I = [[1|12]]ML² + ML².
  why: The distance from the middle of the rod to its end is half of the length.
  right: d = [[L|2]], so I = [[1|12]]ML² + [[1|4]]ML² = [[1|3]]ML².
```

## Tips

- Divide your answer by the mass. The result is the average of r², and it must lie between the smallest and the largest r² in the body.
- The length of a cylinder along its axis does not matter: a coin and a log both have [[1|2]]MR².

## Reminders

```quarry-remind
- skill: Center of mass and rocket thrust
  text: 'The center of mass is at x = [[Σmx|M]]: 1 kg at 0 m and 3 kg at 4 m balance at [[12|4]] = 3 m.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/ladder/rung-1-read-the-table
  title: 'Rung 1: read the table'
  q: A thin hoop and a uniform solid disk each have mass 1.5 kg and radius 0.40 m. Find the moment of inertia of each about its own central axis.
  steps:
  - do: 'Hoop: MR² = 1.5 · 0.40² = 1.5 · 0.16 = 0.24 kg·m².'
    because: All of the hoop's mass is at distance R.
  - do: 'Disk: [[1|2]]MR² = 0.12 kg·m².'
    because: The average of r² over a disk is [[1|2]]R².
  a: |-
    Hoop 0.24 kg·m²
    Disk 0.12 kg·m²
  check: 'Divide by the mass to get the average of r²: [[0.24|1.5]] = 0.16 m², which is R², and [[0.12|1.5]] = 0.08 m², which is half of it.'
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/ladder/rung-2-a-body-made-of-parts
  title: 'Rung 2: a body made of parts'
  q: A mallet has a uniform handle of mass 0.40 kg and length 0.30 m, with a small 0.80 kg head at one end. Treat the handle as a thin rod and the head as a point. Find I about an axis across the bare end of the handle, and about a parallel axis through the head.
  steps:
  - do: 'About the bare end, the handle: [[1|3]] · 0.40 · 0.30² = 0.012 kg·m².'
    because: It is a rod turning about its end.
  - do: 'About the bare end, the head: 0.80 · 0.30² = 0.072 kg·m². Together: 0.084 kg·m².'
    because: The head is a point at r = 0.30 m, and moments of inertia about one axis add.
  - do: 'About the head: 0.012 + 0 = 0.012 kg·m².'
    because: The handle again turns about its end, and the head has r = 0.
  a: "0.084 kg·m² about the bare end\n0.012 kg·m² about the head"
  check: 'The center of mass is [[0.40 · 0.15 + 0.80 · 0.30|1.2]] = 0.25 m from the bare end. Take 1.2 · 0.25² = 0.075 from 0.084 to get I_{cm} = 0.009, then add 1.2 · 0.05² = 0.003 for the head''s axis: 0.012 kg·m².'
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/ladder/rung-3-a-ring-on-a-hook
  title: 'Rung 3: a ring on a hook'
  q: A towel ring is a thin hoop of mass 0.25 kg and radius 0.10 m. It hangs over a hook and swings in its own plane. Find its moment of inertia about the hook.
  steps:
  - do: 'About its center: I_{cm} = MR² = 0.25 · 0.10² = 0.0025 kg·m².'
    because: The axis through the hook, at right angles to the ring, is parallel to the ring's own axis.
  - do: d = R = 0.10 m, so Md² = 0.0025 kg·m².
    because: The hook touches the rim, one radius from the center.
  - do: I = 0.0025 + 0.0025 = 0.0050 kg·m².
    because: I = I_{cm} + Md² = 2MR².
  a: "0.0050 kg·m²"
  check: The average of r² would be [[0.0050|0.25]] = 0.020 m². Pair each bit of the ring with the bit straight across from it. The hook and the pair make a right triangle whose long side is 0.20 m, so the two values of r² add up to 0.040 m² and average 0.020 m².
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/ladder/rung-4-a-disk-with-a-hole
  title: 'Rung 4: a disk with a hole'
  q: A uniform disk of radius 0.30 m has mass 9.0 kg. A round hole of radius 0.10 m is then cut through it, with the hole's center 0.15 m from the disk's center. Find the moment of inertia of what is left about the disk's own axis.
  steps:
  - do: 'Whole disk: [[1|2]] · 9.0 · 0.30² = 0.405 kg·m².'
    because: Start from the full shape.
  - do: 'Mass cut out: 9.0 · ([[0.10|0.30]])² = 1.0 kg.'
    because: Mass goes with area, and the hole has one ninth of the area.
  - do: 'The piece cut out, about the disk''s axis: [[1|2]] · 1.0 · 0.10² + 1.0 · 0.15² = 0.005 + 0.0225 = 0.0275 kg·m².'
    because: The piece is a small disk whose center is 0.15 m from the axis.
  - do: 'What is left: 0.405 − 0.0275 = 0.3775 kg·m².'
    because: The whole is the piece plus the rest, so subtract.
  a: About 0.38 kg·m²
  check: 'Put the piece back: 0.3775 + 0.0275 = 0.405 kg·m², the whole disk. Now 8.0 kg is left, so the average of r² is [[0.3775|8.0]] ≈ 0.047 m². The full disk had 0.045 m². It rose a little, as it should, because the mass removed had a smaller average, 0.0275 m².'
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/flash/what-does-the-parallel-axis-theorem-say
  q: What does the parallel-axis theorem say?
  a: I = I_{cm} + Md², for an axis parallel to one through the center of mass and a distance d from it.
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/flash/which-has-the-larger-moment-of
  q: Which has the larger moment of inertia about its middle, a hoop or a uniform disk of the same mass and radius, and by what factor?
  a: 'The hoop, by a factor of 2: MR² against [[1|2]]MR².'
- id: physics-1/rotation-equilibrium-and-solids/moments-of-inertia-and-the-parallel-axis-theorem/flash/of-all-axes-in-one-direction
  q: Of all axes in one direction, which gives a body its smallest moment of inertia?
  a: The one through its center of mass, because every other adds Md².
```
