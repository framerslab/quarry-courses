---
id: "78f2d151-b71b-5d8e-a8e4-5ea5080d19b3"
slug: electric-flux-and-gauss-law
title: Electric flux and Gauss's law
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Electric flux and Gauss's law

## In plain words

Hold an open window frame in a steady wind. Most air passes through when the frame faces the wind, less when you tilt it, and none when it lies edge on. **Electric flux** is the same kind of count for a field and a surface: how much field passes through. No stuff moves here, but the counting works in the same way. Now take a closed surface, one with an inside and an outside, like a balloon. Count field that comes out as positive and field that goes in as negative. **Gauss's law** says that the total depends only on the net charge inside. The size and shape of the balloon make no difference, and neither does any charge outside it.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 5
    - 0
    - E
  - - 0
    - 0
    - 3.2
    - 2.4
    - normal
  guides:
  - - -1.8
    - 2.4
    - 1.8
    - -2.4
  angle:
  - - 0
    - 1
    - θ
caption: The dashed line is a flat surface seen edge on. Its normal is the arrow that stands square to it. The angle θ lies between the normal and the field E.
```

![E from (0, 0) to (5, 0). normal from (0, 0) to (3.2, 2.4). Dashed guides: (−1.8, 2.4) to (1.8, −2.4). Angle θ between E and normal.](./assets/diagrams/electric-flux-and-gauss-law-picture-1.svg)

## Why it works

Put a point charge Q at the center of a sphere of radius r. The field crosses the sphere head on, with the size [[kQ|r²]] everywhere, and the area is 4πr². Multiply, and r cancels: the flux is 4πkQ. For any other shape, cut space into thin cones that start at the charge. Along a cone the field falls as [[1|r²]] while its cross section grows as r², so any patch across the cone, near or far, tilted or not, catches the same flux. A cone from a charge outside goes in as often as it comes out, and the counts cancel. Fields add, so the rule holds for many charges.

## The rule

The **normal** is the line that stands square to a surface. For a flat surface of area A in a uniform field, the flux is Φ = EA cos θ. Φ is said phi, and θ is measured from the normal to the field. A flat surface has a normal on each side: pick one, because the other gives the flux the opposite sign. On a closed surface the normal points outward, and the total flux is Φ = [[Q_{enc}|ε_{0}]]. Q_{enc} is the net charge enclosed, and ε_{0} = [[1|4πk]] = 8.85 × 10^{−12} C²/(N·m²). The letter ε is said epsilon. Flux has the unit N·m²/C.

## How to do it

1. For one flat surface in a uniform field, pick the side its normal stands on, measure θ from that normal to the field, and use Φ = EA cos θ. If the field changes along the surface, cut it into small patches and add their flux.
2. For a closed surface, add the charges inside with their signs, leave out every charge outside, and divide by ε_{0}.
3. When the charge is spread out, count only the part inside the surface: the density times the volume if it is even, and the integral of ρ dV if it is not.
4. If one charge is alone and the faces of the surface are placed alike around it, each face gets the same share of the total.
5. If you know the flux and not the charge, turn the law around: Q_{enc} = ε_{0}Φ.

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/example
title: Beads in a paper bag
q: A closed paper bag holds three beads with +5.0 nC, −7.0 nC and +3.2 nC. A fourth bead with −8.0 nC lies next to the bag. What is the total flux out through the bag? What does it become when the −7.0 nC bead is taken out and laid beside the bag?
steps:
- do: Q_{enc} = 5.0 − 7.0 + 3.2 = +1.2 nC.
  because: Only the charges inside count, each with its sign. The fourth bead is outside.
- do: Φ = [[1.2 × 10^{−9}|8.85 × 10^{−12}]] = 1.4 × 10^{2} N·m²/C.
  because: The total flux is the charge inside divided by ε_{0}.
- do: Without the −7.0 nC bead, Q_{enc} = 5.0 + 3.2 = +8.2 nC and Φ = [[8.2 × 10^{−9}|8.85 × 10^{−12}]] = 9.3 × 10^{2} N·m²/C.
  because: Outside the bag, the bead adds nothing to the total.
a: "1.4 × 10^{2} N·m²/C out of the bag, and then 9.3 × 10^{2} N·m²/C"
check: The flux rose by 927 − 136 = 791 N·m²/C, and 7.0 × 10^{−9} ÷ (8.85 × 10^{−12}) = 791.
visual:
  kind: value_rows
  params:
    headings:
    - Bead
    - First
    - Then
    rows:
    - - "+5.0 nC"
      - inside
      - inside
    - - −7.0 nC
      - inside
      - outside
    - - "+3.2 nC"
      - inside
      - inside
    - - −8.0 nC
      - outside
      - outside
    focus:
    - 2
  caption: Only the beads inside the bag count. Taking the negative bead out raises the charge inside from +1.2 nC to +8.2 nC.
```

## The trap

Measuring θ from the surface itself. A sheet that lies along the field makes 0° with it, but its normal makes 90°, and cos 90° = 0: no field passes through. If a question gives the angle between the field and the surface, subtract it from 90° first. That gives the angle to the normal on the side where the field comes out.

## Other ways to see it

```quarry-ways
- label: As a count of field lines
  text: Leave out the rare line that runs into or out of a point where the field is zero. Every other field line starts on a positive charge or far away, and ends on a negative charge or far away. A line that only passes through, or that starts and ends inside, goes in as often as it comes out, so it adds nothing. A line that starts on a positive charge inside and runs off comes out once more than it goes in. A line that comes from outside and ends on a negative charge inside goes in once more than it comes out. So the lines out, minus the lines in, tell you the net charge inside.
- label: With numbers
  text: Put +1.0 nC at the center of a sphere 1 m in radius, and then of one 2 m in radius. The field at the larger sphere is one quarter as strong, and the area is four times as large. The flux is 113 N·m²/C both times.
  visual:
    kind: value_rows
    params:
      headings:
      - Radius
      - Field (N/C)
      - Area (m²)
      rows:
      - - "1 m"
        - "8.99"
        - "12.57"
      - - "2 m"
        - "2.2475"
        - "50.27"
      focus: []
    caption: 'For +1.0 nC at the center. Multiply across: 8.99 × 12.57 and 2.2475 × 50.27 both give 113 N·m²/C.'
- label: As books write it
  text: You will meet the law as ∮ E · dA = [[Q_{enc}|ε_{0}]]. Read it as an instruction. Cut the surface into small patches of area dA, take E cos θ dA for each, and add them all. The circle on the integral sign says that the surface is closed. A closed surface that you imagine for this purpose is called a **Gaussian surface**. Nothing solid has to be there.
```

## Common mistakes

```quarry-counter
- wrong: The total flux through this surface is zero, so there is no field on it.
  why: Field that enters on one side and leaves on the other adds to zero, however strong it is.
  right: A total flux of zero tells you that the net charge inside is zero, and nothing more.
- wrong: Moving a charge from the center of a closed box toward one wall changes the total flux.
  why: More flux goes through the near wall and less through the others, and the two changes cancel.
  right: The total is [[Q|ε_{0}]] wherever the charge sits, as long as it is inside.
```

## Tips

- Inside counts, outside cancels.
- k and ε_{0} hold the same information, because [[1|ε_{0}]] = 4πk. Use the one that makes your sum shorter.
- Where a charge has enough symmetry, this law gives the field itself with no adding of small pieces. The next lesson does that.

## Reminders

```quarry-remind
- skill: Electric fields and dipoles
  text: The field of a point charge has the size [[kQ|r²]], and it points straight away from a positive charge.
- skill: Fields of spread-out charge
  text: 'An even density times a size gives a charge: 2.0 nC/m³ times 3 m³ is 6.0 nC.'
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/ladder/rung-1-a-tilted-sheet
  title: 'Rung 1: a tilted sheet'
  q: A flat sheet of paper, 0.20 m by 0.15 m, is held in a uniform field of 300 N/C. The paper itself makes an angle of 30° with the field. What is the flux through it, with the normal on the side where the field comes out?
  steps:
  - do: θ = 90° − 30° = 60°.
    because: θ is measured from the normal, which is square to the paper.
  - do: A = 0.20 × 0.15 = 0.030 m².
    because: The sheet is a rectangle.
  - do: Φ = (300)(0.030)(0.50) = 4.5 N·m²/C.
    because: Φ = EA cos θ, and cos 60° = 0.50.
  a: "4.5 N·m²/C"
  check: Facing the field, the paper would catch 300 × 0.030 = 9.0 N·m²/C. Tilted, it catches half.
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/ladder/rung-2-an-empty-box
  title: 'Rung 2: an empty box'
  q: A closed box in the shape of a cube has edges of 10 cm. It sits in a uniform field of 500 N/C that points to the right, square to its left and right faces. Find the flux through each face, and the total.
  steps:
  - do: 'Right face: Φ = (500)(0.010) = +5.0 N·m²/C.'
    because: The area is 0.10² = 0.010 m², and the outward normal points along the field.
  - do: 'Left face: Φ = −5.0 N·m²/C.'
    because: Here the outward normal points against the field, and cos 180° = −1. The field goes in.
  - do: 'The other four faces: 0 each.'
    because: Their normals are at 90° to the field.
  - do: 'Total: +5.0 − 5.0 = 0.'
    because: The faces add with their signs.
  a: "+5.0 through the right face, −5.0 through the left, 0 through the other four, and 0 in total, all in N·m²/C"
  check: 'By square centimeters: on the right face each of the 100 lets 500 × 10^{−4} = 0.050 N·m²/C out, 5.0 in all, and as much goes in on the left. The other four faces lie along the field, so nothing passes through them. A uniform field comes from charges outside the box. Nothing is inside, so Gauss''s law gives 0 in all.'
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/ladder/rung-3-one-face-of-six
  title: 'Rung 3: one face of six'
  q: A bead with +5.31 nC hangs at the exact center of a closed cardboard cube, with no other charges near. What is the flux through one face? What can you say if the bead moves straight toward that face?
  steps:
  - do: The total flux is [[5.31 × 10^{−9}|8.85 × 10^{−12}]] = 600 N·m²/C.
    because: The cube is a closed surface with the bead inside.
  - do: One face gets [[600|6]] = 100 N·m²/C.
    because: Seen from the center, all six faces are placed alike, so they share the total equally.
  - do: With the bead moved closer, that face gets more than 100 N·m²/C. The total stays at 600.
    because: The near face now covers a wider part of all the directions around the bead, and the charge inside is the same.
  a: "100 N·m²/C at first, and more after the move. Gauss's law alone does not say how much more."
  check: "6 × 100 × (8.85 × 10^{−12}) = 5.31 × 10^{−9} C. With the bead almost touching the face, close to half of all directions lead through that face. It then gets close to 300 N·m²/C, more than 100."
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/ladder/rung-4-the-charge-in-a-block-of-air
  title: 'Rung 4: the charge in a block of air'
  q: In a charged cloud of dust the field points to the right everywhere and grows from left to right. Imagine a block 20 cm long from left to right, whose left and right faces have an area of 0.12 m² each. At the left face the field is 200 N/C, and at the right face it is 260 N/C. Find the charge in the block and its density, taken as even.
  steps:
  - do: The flux out through the right face is 260 × 0.12 = 31.2 N·m²/C. Through the left face it is −200 × 0.12 = −24.0 N·m²/C.
    because: The field leaves on the right and enters on the left. It runs along the other four faces.
  - do: Φ = 31.2 − 24.0 = 7.2 N·m²/C, so Q_{enc} = ε_{0}Φ = (8.85 × 10^{−12})(7.2) = 6.4 × 10^{−11} C.
    because: This is Gauss's law, solved for the charge.
  - do: The volume is 0.12 × 0.20 = 0.024 m³, so ρ = [[6.37 × 10^{−11}|0.024]] = 2.7 × 10^{−9} C/m³.
    because: An even density is the charge divided by the volume.
  a: About +64 pC in the block, or 2.7 × 10^{−9} C/m³
  check: 'More field leaves than enters, so the charge inside must be positive. Backward: (2.655 × 10^{−9})(0.20) ÷ (8.85 × 10^{−12}) = 60 N/C, the rise from 200 to 260.'
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/flash/from-which-line-is-the-angle
  q: From which line is the angle in Φ = EA cos θ measured?
  a: From the normal, the line that stands square to the surface.
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/flash/a-balloon-around-a-charge-doubles
  q: A balloon around a charge doubles in radius. What happens to the total flux through it?
  a: Nothing. The total depends only on the charge inside.
- id: physics-2/electrostatics-and-electric-fields/electric-flux-and-gauss-law/flash/the-field-goes-into-a-closed
  q: The field goes into a closed surface everywhere and comes out nowhere. What does that tell you?
  a: The total flux is negative, so the net charge inside is negative.
```
