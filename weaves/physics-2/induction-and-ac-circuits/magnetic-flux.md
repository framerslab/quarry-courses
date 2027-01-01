---
id: "73ca927c-e6f7-56e4-a9f6-f53af9f466fa"
slug: magnetic-flux
title: Magnetic flux
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/magnetic-flux
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Magnetic flux

## In plain words

Hold a hoop out in heavy rain that falls straight down. How much rain goes through it depends on three things: how hard it rains, how large the hoop is, and how you tilt it. Held flat, the hoop catches the most. Held on edge, it catches nothing. A magnetic field does not fall like rain, but you can count how much of it goes through a loop of wire in the same way. That count is the **magnetic flux** through the loop: the strength of the field, times the area, times a factor for the tilt. It is worth a lesson of its own because of what comes next. When the flux through a closed loop of wire changes, a current runs in it, with no battery.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 2
    - 0
    - 8
    - 0
    - "n"
  - - 2
    - 0
    - 6
    - 3
    - B
  guides:
  - - 2
    - -3
    - 2
    - 3
  - - 6
    - 3
    - 6
    - 0
  angle:
  - - 0
    - 1
    - θ
caption: The loop is seen from its edge, as the dashed upright line, and n is its normal. Of a field B of 5 units, 4 units point along the normal, straight through the loop. So cos θ = 0.8, and the flux is 0.8 of the largest it could be.
```

![n from (2, 0) to (8, 0). B from (2, 0) to (6, 3). Dashed guides: (2, −3) to (2, 3); (6, 3) to (6, 0). Angle θ between n and B.](./assets/diagrams/magnetic-flux-picture-1.svg)

## Why it works

Split the field into two parts. One, B cos θ, points along the normal and goes straight through the loop. The other, B sin θ, runs along the loop's face and goes through nothing, so it does not count. That leaves B cos θ for each square meter, and A square meters of it.

If the field differs from place to place, cut the area into pieces so small that the field is the same all over each one. Find the flux of each piece and add them up. That sum is an integral.

## The rule

For a flat loop of area A in a uniform field B, the flux is Φ = BA cos θ. The angle θ lies between the field and the loop's **normal**, the line at a right angle to its face. The unit is the **weber**: 1 Wb = 1 T·m². In an uneven field Φ = ∫ B cos θ dA. The normal can point out of either face. Choose one and keep it: field that goes through along it counts as positive, and field that goes through against it as negative. If each of the N turns of a coil holds the same flux Φ, the **flux linkage** of the coil is NΦ.

## How to do it

1. Choose a normal and keep it for the whole problem.
2. Find θ between the field and the normal. If the question gives the angle between the field and the loop's face, subtract it from 90°. That is the angle to the normal on the side where the field comes out. Along the other normal the flux has the same size and a minus sign.
3. Write the area in square meters, and count only the part that lies in the field.
4. In a uniform field, multiply: Φ = BA cos θ. For a coil, multiply by N as well to get the flux linkage.
5. In an uneven field, cut the loop into strips along which B and θ stay the same, write dΦ = B cos θ dA for one strip, and integrate.

## Table

```quarry-table
head:
- Angle θ from the normal
- How the loop stands
- Flux
rows:
- - "0°"
  - face on to the field
  - BA, the greatest
- - "60°"
  - tilted
  - '[[1|2]]BA'
- - "90°"
  - edge on to the field
  - "0"
- - "120°"
  - tilted past the edge
  - −[[1|2]]BA
- - "180°"
  - turned over
  - −BA
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/magnetic-flux/example
title: A frame in the Earth's field
q: An aluminum frame, 0.90 m by 0.60 m, lies flat on a workbench. At that place the Earth's field is 5.0 × 10^{−5} T. It points north and 64° below the horizontal. Find the flux through the frame. Then find it when the frame hangs flat on a wall that faces north.
steps:
- do: A = 0.90 × 0.60 = 0.54 m².
  because: The area is the same in both places. Only the tilt changes.
- do: On the bench, take the normal straight down. Then θ = 90° − 64° = 26°, and Φ = 5.0 × 10^{−5} × 0.54 × cos 26° ≈ 2.4 × 10^{−5} Wb.
  because: The 64° is measured from the horizontal, so 26° is left between the field and straight down.
- do: On the wall, take the normal toward the north. Then θ = 64°, and Φ = 5.0 × 10^{−5} × 0.54 × cos 64° ≈ 1.2 × 10^{−5} Wb.
  because: The normal of a frame on this wall is horizontal, and the field dips 64° below it.
a: |-
  On the bench: about 2.4 × 10^{−5} Wb
  On the wall: about 1.2 × 10^{−5} Wb
check: The two answers are the two parts of one field, at a right angle to each other. So √{2.43² + 1.18²} ≈ 2.70 should be BA in units of 10^{−5} Wb, and 5.0 × 0.54 = 2.70.
```

## The trap

Putting the angle to the loop's face into Φ = BA cos θ. The formula wants the angle to the normal. If a field makes 20° with the face, it is close to running along it, so the flux must be small: cos 70° ≈ 0.34, not cos 20° ≈ 0.94.

## Other ways to see it

```quarry-ways
- label: As field lines
  text: Draw the field as lines, closer together where it is stronger. The flux goes with the number of lines that pass through the loop. A line that only runs along the loop's face does not count. A line that goes in and comes back out through the same loop cancels itself.
- label: As the loop's shadow
  text: Shine a light along the field, onto a screen that stands face on to it. A tilted loop throws a narrower shadow. Up to θ = 90° its area is A cos θ, and the flux is the full field B times that shadow. Past 90° the field comes through from the other side. The shadow then gives the size of the flux, and the sign is minus.
```

## Common mistakes

```quarry-counter
- wrong: The whole loop is inside a strong field, so the flux through it is large.
  why: If the field runs along the loop's face, none of it goes through.
  right: The strength, the area and the tilt all count. Edge on, the flux is 0, however strong the field is.
- wrong: Flux is an arrow that points the way the field does.
  why: Flux is a number. Its sign says only whether the field goes through along the normal you chose or against it.
  right: Say which way the normal points, then give the flux with its sign.
```

## Tips

- Before you calculate, look along the field and ask how large the loop appears. A thin sliver means a small flux.
- 1 cm² is 10^{−4} m². Forgetting this makes the flux ten thousand times too large.

## Reminders

```quarry-remind
- skill: Electric flux and Gauss's law
  text: Electric flux through a flat surface was EA cos θ, with θ from the normal. Magnetic flux is the same count with B in the place of E.
- skill: Biot-Savart and parallel wires
  text: At the distance r from a long straight wire the field is B = [[μ_{0}I|2πr]], and it runs in circles around the wire.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/magnetic-flux/ladder/rung-1-face-on
  title: 'Rung 1: face on'
  q: A ring of radius 10 cm stands face on to a field of 0.25 T. Find the flux through it.
  steps:
  - do: A = πr² = π × 0.10² ≈ 0.0314 m².
    because: "10 cm is 0.10 m. Change to meters before you square."
  - do: Φ = 0.25 × 0.0314 × 1 ≈ 7.9 × 10^{−3} Wb.
    because: Face on, the field runs along the normal, so cos θ = 1.
  a: About 7.9 × 10^{−3} Wb
  check: "0.0314 m² is about a thirtieth of a square meter, and a thirtieth of 0.25 is about 0.008."
- id: physics-2/induction-and-ac-circuits/magnetic-flux/ladder/rung-2-the-angle-to-the-face
  title: 'Rung 2: the angle to the face'
  q: A coil has 120 turns, each with an area of 8.0 cm². A field of 0.30 T makes an angle of 30° with the face of the coil. Find the flux through one turn and the flux linkage.
  steps:
  - do: θ = 90° − 30° = 60°.
    because: The 30° is measured from the face, and the formula wants the angle from the normal.
  - do: Φ = 0.30 × 8.0 × 10^{−4} × 0.50 = 1.2 × 10^{−4} Wb.
    because: "8.0 cm² is 8.0 × 10^{−4} m², and cos 60° = 0.50."
  - do: NΦ = 120 × 1.2 × 10^{−4} = 0.0144 Wb.
    because: The same field goes through all 120 turns.
  a: |-
    Φ = 1.2 × 10^{−4} Wb
    NΦ ≈ 0.014 Wb
  check: Face on, one turn would hold 0.30 × 8.0 × 10^{−4} = 2.4 × 10^{−4} Wb. At this tilt it holds half of that. All 120 turns have 0.096 m², and 0.30 × 0.096 × 0.50 = 0.0144 Wb.
- id: physics-2/induction-and-ac-circuits/magnetic-flux/ladder/rung-3-turned-over
  title: 'Rung 3: turned over'
  q: A loop of 0.015 m² lies face on in a field of 0.60 T. You turn it over, so that its other face meets the field. By how much does the flux through it change?
  steps:
  - do: 'Before: Φ = 0.60 × 0.015 × cos 0° = +0.0090 Wb.'
    because: Take the normal along the field at the start.
  - do: 'After: Φ = 0.60 × 0.015 × cos 180° = −0.0090 Wb.'
    because: The normal belongs to the loop and turns with it. It now points against the field.
  - do: The change is −0.0090 − 0.0090 = −0.018 Wb.
    because: A change is the end minus the start.
  a: By −0.018 Wb, with the normal along the field at the start. In size that is twice the flux it held.
  check: Halfway, on edge, the flux is 0. Each half of the turn takes away 0.0090 Wb.
- id: physics-2/induction-and-ac-circuits/magnetic-flux/ladder/rung-4-partly-in-the-field
  title: 'Rung 4: partly in the field'
  q: Between the poles of a wide magnet the field is 0.80 T everywhere, and outside the gap it is close to 0. A square loop, 12 cm on a side, is pushed all the way into the gap, face on to the field and one edge first. Write the flux when the loop is x meters inside, and find it at x = 5.0 cm and at x = 12 cm.
  steps:
  - do: The part in the field is a rectangle x long and 0.12 m wide, so A = 0.12x.
    because: Outside the gap there is no field to count.
  - do: Φ = 0.80 × 0.12x = 0.096x, for x up to 0.12 m.
    because: The loop is face on, so cos θ = 1.
  - do: At x = 0.050 m, Φ = 4.8 × 10^{−3} Wb. At x = 0.12 m, Φ ≈ 1.15 × 10^{−2} Wb.
    because: Put in x in meters. After 12 cm the whole loop is inside, and the flux stops growing.
  a: |-
    Φ = 0.096x in webers, for x up to 0.12 m
    4.8 × 10^{−3} Wb at 5.0 cm
    1.15 × 10^{−2} Wb at 12 cm
  check: All of the loop has 0.12² = 0.0144 m², and 0.80 × 0.0144 ≈ 0.0115 Wb. At 5.0 cm [[5|12]] of it is inside, and [[5|12]] × 0.0115 ≈ 0.0048 Wb.
- id: physics-2/induction-and-ac-circuits/magnetic-flux/ladder/rung-5-an-uneven-field
  title: 'Rung 5: an uneven field'
  q: A long straight cable carries 30 A. A flat rectangular frame lies in one plane with it. Two of its sides run along the cable and are 0.25 m long. The nearer one is 2.0 cm from the cable and the farther one 10 cm. Find the flux through the frame.
  steps:
  - do: At the distance r from the cable, B = [[μ_{0}I|2πr]], straight through the frame.
    because: The field of a long wire runs in circles around it, so in the frame's plane it points at a right angle to that plane.
  - do: A strip along the cable, 0.25 m long and dr wide, has dΦ = [[μ_{0}I|2πr]] × 0.25 dr.
    because: All of the strip is at the same distance, so B is the same all along it.
  - do: Φ = [[μ_{0}I|2π]] × 0.25 × ∫ [[dr|r]] from 0.020 to 0.10 = [[μ_{0}I|2π]] × 0.25 × ln 5.
    because: The integral of [[1|r]] is ln r, and ln 0.10 − ln 0.020 = ln 5.
  - do: Φ = 2.0 × 10^{−7} × 30 × 0.25 × 1.609 ≈ 2.4 × 10^{−6} Wb.
    because: '[[μ_{0}|2π]] is 2.0 × 10^{−7} T·m/A.'
  a: About 2.4 × 10^{−6} Wb
  check: Halfway across, 6.0 cm from the cable, the field is 1.0 × 10^{−4} T. Times 0.020 m² that gives 2.0 × 10^{−6} Wb. The true value is about a fifth larger, because the field close to the cable is much stronger.
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/magnetic-flux/flash/between-which-two-directions-is-the
  q: Between which two directions is the angle θ in Φ = BA cos θ?
  a: Between the field and the loop's normal, the line at a right angle to its face.
- id: physics-2/induction-and-ac-circuits/magnetic-flux/flash/what-is-one-weber-in-teslas
  q: What is one weber in teslas and meters?
  a: "1 Wb = 1 T·m²."
- id: physics-2/induction-and-ac-circuits/magnetic-flux/flash/a-loop-face-on-to-a
  q: A loop face on to a field is turned over. How does its flux change?
  a: It goes from +BA to −BA, a change of 2BA in size.
```
