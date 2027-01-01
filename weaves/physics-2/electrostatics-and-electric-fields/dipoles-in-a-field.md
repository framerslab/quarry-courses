---
id: c1f9abe6-0cf2-5639-aaaa-ce9d1f1b0e89
slug: dipoles-in-a-field
title: A dipole in an electric field
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# A dipole in an electric field

## In plain words

Put a dipole in an electric field, and the field twists it. The positive end is pushed along the field, and the negative end is pushed against it. If the field is the same at both ends, the two pushes are equal and opposite. They cannot move the dipole as a whole, but they turn it toward the direction of the field, as a compass needle is turned toward north. Once the dipole points along the field, the twist is zero. Turning it away again takes work, so the lined-up position is the one with the lowest energy. If the field is stronger at one end than at the other, the pushes do not match, and the dipole is pulled along as well.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - -2
    - -1.5
    - 2
    - 1.5
    - p
  - - 2
    - 1.5
    - 5
    - 1.5
    - on +q
  - - -2
    - -1.5
    - -5
    - -1.5
    - on −q
  guides:
  - - -2
    - -1.5
    - 2
    - -1.5
  - - 2
    - -1.5
    - 2
    - 1.5
  angle: []
caption: The field points to the right. The arrow p runs from the negative end of the dipole to the positive end. The pushes on +q and on −q are equal and opposite, and they turn p toward the field. The upright dashed line, d sin θ long, is the distance between the lines of the two pushes.
```

![p from (−2, −1.5) to (2, 1.5). on +q from (2, 1.5) to (5, 1.5). on −q from (−2, −1.5) to (−5, −1.5). Dashed guides: (−2, −1.5) to (2, −1.5); (2, −1.5) to (2, 1.5).](./assets/diagrams/dipoles-in-a-field-picture-1.svg)

## Why it works

Each end feels a push of size qE. The pushes act along two parallel lines, d sin θ apart, where θ is the angle between the dipole and the field. Together they have a turning effect, a torque, equal to one push times the distance between the lines: qE · d sin θ = pE sin θ. The energy comes from the work of the field. When the dipole turns from 90° to an angle θ, its ends shift along the field by d cos θ in all, so the field does the work qE · d cos θ = pE cos θ. The potential energy falls by that amount.

## The rule

Let a dipole with the moment p lie at the angle θ to a field E that is the same everywhere. It feels no net force. It feels a torque of size τ = pE sin θ (τ is said tau), which turns p toward E. Its potential energy is U = −pE cos θ, counted from zero at θ = 90°.

## How to do it

1. Find p = qd, and draw it as an arrow from −q to +q.
2. Measure θ between that arrow and the field.
3. For the twist, use τ = pE sin θ. It turns the arrow toward the field by the shorter way.
4. For the work you do to turn the dipole slowly, take U at the end minus U at the start.
5. If the field is not the same at both ends, find the force qE at each end, and add the two with their directions.

## Table

```quarry-table
head:
- Angle θ
- Torque
- Energy U
- After a small tilt
rows:
- - "0°, along the field"
  - "0"
  - −pE, the lowest
  - It turns back
- - "90°, across the field"
  - pE, the largest
  - "0"
  - It keeps turning toward the field
- - "180°, against the field"
  - "0"
  - +pE, the highest
  - It turns farther away
```

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/example
title: Turning a dipole against the field
q: A light plastic stick has a bead at each end, 3.0 cm apart, with charges of +4.0 nC and −4.0 nC. It sits at 60° to a uniform field of 2.5 × 10^{4} N/C. How large is the torque on it? How much work does it take to turn it slowly from there until it points straight against the field?
steps:
- do: p = qd = (4.0 × 10^{−9} C)(0.030 m) = 1.2 × 10^{−10} C·m.
  because: The dipole moment is one charge times the distance between the two.
- do: pE = (1.2 × 10^{−10})(2.5 × 10^{4}) = 3.0 × 10^{−6} N·m.
  because: Both the torque and the energy are this number times a sine or a cosine.
- do: τ = pE sin 60° = 3.0 × 10^{−6} × 0.866 = 2.6 × 10^{−6} N·m.
  because: "60° is the angle between the dipole and the field."
- do: At the start U = −pE cos 60° = −1.5 × 10^{−6} J. At the end U = −pE cos 180° = +3.0 × 10^{−6} J.
  because: Against the field means θ = 180°, and cos 180° = −1.
- do: The work is 3.0 × 10^{−6} − (−1.5 × 10^{−6}) = 4.5 × 10^{−6} J.
  because: Turned slowly, the stick gains no speed, so all the work goes into its potential energy.
a: |-
  Torque: 2.6 × 10^{−6} N·m, turning the stick toward the field.
  Work: 4.5 × 10^{−6} J.
check: Along the field the ends shift by 0.030(cos 60° − cos 180°) = 0.045 m in all, against pushes of (4.0 × 10^{−9})(2.5 × 10^{4}) = 1.0 × 10^{−4} N. The work is 1.0 × 10^{−4} × 0.045 = 4.5 × 10^{−6} J. The lines of the two pushes are 0.030 sin 60° = 0.026 m apart, and 1.0 × 10^{−4} × 0.026 = 2.6 × 10^{−6} N·m.
```

## The trap

Measuring θ from the wrong end of the dipole. The moment points from −q to +q. Turn that arrow around by mistake and θ becomes 180° − θ: the size of the torque comes out right, but it turns the wrong way, and the energy has the wrong sign.

## Other ways to see it

```quarry-ways
- label: As a hanging weight
  text: A weight on a stiff rod is lowest when it hangs straight down and highest when it is balanced straight up. In both places nothing turns it. Tilt it a little from the bottom and it swings back. Tilt it a little from the top and it falls away. A dipole behaves in the same way, with "along the field" in place of "down".
  visual:
    kind: graph
    params:
      fn: cos
      A: -1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.2832
      yr:
      - -1.4
      - 1.4
      marks: []
      points:
      - - 0
        - -1
        - along
      - - 3.1416
        - 1
        - against
      - - 6.2832
        - -1
        - along
    caption: 'The energy U of a dipole, in units of pE, through one full turn. The angle is in radians: π is 180°. The energy is lowest along the field and highest against it.'
- label: As two hands on a wheel
  text: 'Push the top of a wheel to the right and the bottom to the left, equally hard. The wheel spins, and its center stays where it is. The farther apart the lines of the two pushes are, the stronger the turn. For a dipole those lines are d sin θ apart: all of d when it lies across the field, and nothing when it lies along it.'
```

## Going further

```quarry-parts
- title: In an uneven field
  plain: 'Near a charged ball the field is stronger on the side that faces the ball. A dipole that is free to turn swings about the direction of the field there until friction stops it along the field. Then the end with the sign opposite to the ball''s is the near one. That end is pulled harder than the far end is pushed, and the dipole is drawn toward the ball. The sign of the ball does not matter, because the dipole turns to suit it. A dipole held the other way around is pushed off. This finishes the story of the scrap of paper: the comb makes a dipole of the scrap, and then pulls it in.'
  facts:
  - For a dipole lined up with the field, the net force is q times the difference between the fields at its two ends. It points toward the stronger field.
  - For a short dipole lined up with a field along x, this is close to F = p[[dE|dx]], the moment times the slope of the field.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 4
        - 0
        - 1
        - 0
        - on −q
      - - 6
        - 0
        - 7.33
        - 0
        - on +q
      guides:
      - - 0
        - -1
        - 0
        - 1
      - - 4
        - -1
        - 4
        - 1
      - - 6
        - -1
        - 6
        - 1
      angle: []
    caption: A positive ball sits at 0. The negative end of the dipole is at 4 and the positive end at 6. The pull on the near end is more than twice the push on the far end, so the dipole is drawn toward the ball.
```

## Common mistakes

```quarry-counter
- wrong: A uniform field drags a dipole along with it.
  why: The dipole's two charges are equal and opposite, so the two pushes add to zero wherever it points.
  right: A uniform field only turns it. A net force needs a field that differs between the two ends.
- wrong: The torque is zero at 180°, so a dipole stays there as safely as at 0°.
  why: At 180° the smallest tilt brings a torque that turns the dipole farther from 180°.
  right: Both are balance points, but only 0° is a stable one.
```

## Tips

- Sine for the twist, cosine for the energy.
- Check the units of pE: C·m times N/C is N·m. For a torque it stays N·m, and for an energy it is called a joule.

## Reminders

```quarry-remind
- skill: Torque
  text: 'Torque is the turning effect of a force: its size times the distance from the pivot to the line along which it acts. 2 N along a line 3 m from the pivot gives 6 N·m.'
- skill: Electric fields and dipoles
  text: The moment of charges +q and −q a distance d apart is p = qd, pointing from −q to +q.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/ladder/rung-1-the-largest-twist
  title: 'Rung 1: the largest twist'
  q: A dipole with p = 5.0 × 10^{−11} C·m sits in a uniform field of 8.0 × 10^{3} N/C. What is the largest torque it can feel, and at which angles is the torque zero?
  steps:
  - do: The largest torque is pE = (5.0 × 10^{−11})(8.0 × 10^{3}) = 4.0 × 10^{−7} N·m, at θ = 90°.
    because: The sine is never larger than 1, and sin 90° = 1.
  - do: The torque is zero at θ = 0° and at θ = 180°.
    because: 'sin 0° = 0 and sin 180° = 0: the two pushes act along one line.'
  a: "4.0 × 10^{−7} N·m at 90°. It is zero at 0° and at 180°."
  check: Charges of ±5.0 nC held 1.0 cm apart have this p. Each push is (5.0 × 10^{−9})(8.0 × 10^{3}) = 4.0 × 10^{−5} N. At 90° the lines of the pushes are 0.010 m apart, and 4.0 × 10^{−5} × 0.010 = 4.0 × 10^{−7} N·m. At 0° and at 180° they are one line, so nothing turns.
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/ladder/rung-2-back-to-the-charge
  title: 'Rung 2: back to the charge'
  q: At 30° to a uniform field of 6.0 × 10^{4} N/C, a dipole feels a torque of 9.0 × 10^{−7} N·m. Its charges are 5.0 mm apart. How large is each charge?
  steps:
  - do: p = [[τ|E sin θ]] = [[9.0 × 10^{−7}|(6.0 × 10^{4})(0.50)]] = 3.0 × 10^{−11} C·m.
    because: Solve τ = pE sin θ for p, with sin 30° = 0.50.
  - do: q = [[p|d]] = [[3.0 × 10^{−11}|5.0 × 10^{−3}]] = 6.0 × 10^{−9} C.
    because: p = qd, and 5.0 mm is 5.0 × 10^{−3} m.
  a: "6.0 nC: one charge of +6.0 nC and one of −6.0 nC"
  check: Each push is (6.0 × 10^{−9})(6.0 × 10^{4}) = 3.6 × 10^{−4} N, and their lines are 5.0 mm × 0.50 = 2.5 × 10^{−3} m apart. The product is 9.0 × 10^{−7} N·m.
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/ladder/rung-3-one-water-molecule
  title: 'Rung 3: one water molecule'
  q: A water molecule has the dipole moment 6.2 × 10^{−30} C·m. How far apart would charges of +e and −e have to be to give this moment? How much work turns the molecule from along a field of 1.0 × 10^{6} N/C to straight against it?
  steps:
  - do: d = [[p|e]] = [[6.2 × 10^{−30}|1.60 × 10^{−19}]] = 3.9 × 10^{−11} m.
    because: p = qd, with q = e.
  - do: The work is U(180°) − U(0°) = pE − (−pE) = 2pE.
    because: cos 180° = −1 and cos 0° = 1.
  - do: "2pE = 2(6.2 × 10^{−30})(1.0 × 10^{6}) = 1.2 × 10^{−23} J."
    because: C·m times N/C is N·m, which is a joule of work.
  a: "3.9 × 10^{−11} m apart, less than the width of an atom.\nWork: 1.2 × 10^{−23} J."
  check: Each charge e feels (1.60 × 10^{−19})(1.0 × 10^{6}) = 1.6 × 10^{−13} N. Turned right around, the two ends shift by 2d = 7.8 × 10^{−11} m along the field in all, and the product is 1.2 × 10^{−23} J.
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/ladder/rung-4-pulled-toward-a-bead
  title: 'Rung 4: pulled toward a bead'
  q: A small bead carries +40 nC. A dipole with charges of −2.0 nC and +2.0 nC, 2.0 cm apart, lies on a line through the bead, with its negative end 10 cm from the bead and its positive end 12 cm from it. Find the net force on the dipole. What changes if the bead carries −40 nC and the dipole has turned to suit?
  steps:
  - do: The pull on the negative end is [[(8.99 × 10^{9})(40 × 10^{−9})(2.0 × 10^{−9})|0.10²]] = 7.19 × 10^{−5} N, toward the bead.
    because: Unlike signs pull together.
  - do: The push on the positive end is [[(8.99 × 10^{9})(40 × 10^{−9})(2.0 × 10^{−9})|0.12²]] = 4.99 × 10^{−5} N, away from the bead.
    because: Like signs push apart, and this end is farther off.
  - do: The net force is 7.19 × 10^{−5} − 4.99 × 10^{−5} = 2.2 × 10^{−5} N, toward the bead.
    because: The two forces act along one line, in opposite directions.
  - do: With a negative bead and the dipole turned around, the net force is the same.
    because: The near end is then the positive one, so each pair of signs is unlike or like as before, at the same distances.
  a: "2.2 × 10^{−5} N toward the bead, in both cases"
  check: The field of the bead is [[kQ|r²]], and its slope has the size [[2kQ|r³]]. At the dipole's middle, r = 0.11 m, p times this slope is (4.0 × 10^{−11}) × [[2(8.99 × 10^{9})(40 × 10^{−9})|0.11³]] = 2.2 × 10^{−5} N. In both cases the near end and the bead have opposite signs, so the stronger force is the pull.
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/flash/what-net-force-does-a-uniform
  q: What net force does a uniform field put on a dipole?
  a: None. The two pushes are equal and opposite, so the field only turns the dipole.
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/flash/in-which-position-does-a-dipole
  q: In which position does a dipole have its lowest energy, and how large is it?
  a: Along the field, at θ = 0°, where U = −pE.
- id: physics-2/electrostatics-and-electric-fields/dipoles-in-a-field/flash/why-is-a-dipole-drawn-toward
  q: Why is a dipole that is free to turn drawn toward a charged ball, whatever the ball's sign?
  a: When its swings have died away, its opposite end is nearer to the ball, and the near end sits in the stronger field.
```
