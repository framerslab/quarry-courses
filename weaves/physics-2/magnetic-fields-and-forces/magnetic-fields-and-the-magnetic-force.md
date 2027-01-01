---
id: "76269320-b61e-58b4-84e7-e6125f48aa42"
slug: magnetic-fields-and-the-magnetic-force
title: Magnetic fields and the magnetic force
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Magnetic fields and the magnetic force

## In plain words

Tap a rolling ball from the side again and again, and its path bends. A magnetic field does that to a moving electric charge: it pushes sideways, and only while the charge moves. A **magnetic field** fills the space around a magnet or a current. At each point it has a strength and a direction. The direction is the way the north end of a small compass needle points there, if the needle can turn freely. A charge at rest feels no magnetic push. A charge that moves along the field feels none either. A charge that moves across the field is pushed, at right angles to its motion and at right angles to the field. The strength of the field is written B and measured in **teslas** (T).

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 5
    - 0
    - v
  - - 0
    - 0
    - 0
    - 3
    - F
  guides: []
  angle:
  - - 0
    - 1
    - "90°"
caption: The field B points into the page, away from you. A positive charge that moves to the right with velocity v is pushed toward the top of the page by the force F.
```

![v from (0, 0) to (5, 0). F from (0, 0) to (0, 3). Angle 90° between v and F.](./assets/diagrams/magnetic-fields-and-the-magnetic-force-picture-1.svg)

## Why it works

Experiments show all this and give B its meaning. Send charges through a field at different speeds and angles. Twice the charge or twice the speed doubles the push. The push is zero for motion along the field and largest straight across it, so only the velocity's part across the field, v sin θ, counts. Divide the push on a charge that crosses the field by the size of the charge and by v sin θ. What is left depends on the place alone: that is B. A field of one tesla pushes with 1 N on a charge of 1 C that flies straight across it at 1 m/s.

## The rule

A charge q moves at speed v, at the angle θ to a magnetic field B. The force on it has the size F = |q|vB sin θ. The bars mean the size of q without its sign. The force is at right angles to the velocity and to the field. As arrows, F = q(v × B), where × is the cross product from this unit's refresher. The **right-hand rule** gives the direction: fingers along v, curl them toward B, and the thumb shows the force on a positive charge. For a negative charge, turn the answer around. Units: 1 T = 1 N·s/(C·m) = 1 N/(A·m).

## How to do it

1. Find the angle θ between the velocity and the field, both drawn from one point. At 0° or 180° the force is zero, and you are done.
2. Work out the size: F = |q|vB sin θ, with the charge in coulombs, the speed in m/s and the field in teslas.
3. Hold your right hand flat with the fingers along v, curl them toward B, and read the direction off your thumb.
4. If the charge is negative, reverse that direction.
5. Check that your force is at right angles to v and to B.

## Table

```quarry-table
head:
- Where
- Field B
rows:
- - at the Earth's surface
  - "25 to 65 μT, depending on the place"
- - at a fridge magnet
  - about 1 mT
- - in many hospital scanners
  - "1.5 T"
```

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/example
title: A proton that flies east
q: A proton flies level toward the east at 3.0 × 10^{5} m/s. The magnetic field there is 0.25 T and points north. How large is the force on the proton, and which way does it point? What acceleration does it cause? A proton has the charge +1.60 × 10^{−19} C and the mass 1.67 × 10^{−27} kg.
steps:
- do: θ = 90°, so sin θ = 1.
  because: East and north are at right angles.
- do: F = (1.60 × 10^{−19})(3.0 × 10^{5})(0.25) = 1.2 × 10^{−14} N.
  because: The size is |q|vB sin θ.
- do: 'Direction: straight up.'
  because: Fingers of the right hand point east and curl toward the north, and the thumb points up. The proton is positive, so nothing is reversed.
- do: a = [[F|m]] = [[1.2 × 10^{−14}|1.67 × 10^{−27}]] ≈ 7.2 × 10^{12} m/s², upward.
  because: Newton's second law.
a: |-
  F = 1.2 × 10^{−14} N, straight up
  a ≈ 7.2 × 10^{12} m/s², straight up
check: 'Backward: [[1.2 × 10^{−14}|(1.60 × 10^{−19})(3.0 × 10^{5})]] = 0.25 T, the given field. Up is at right angles to east and to north, as it must be, and a screw that is turned from east toward north moves up, not down. The mass times the acceleration, 1.67 × 10^{−27} × 7.2 × 10^{12}, gives 1.2 × 10^{−14} N back. The proton''s weight is only 1.67 × 10^{−27} × 9.8 ≈ 1.6 × 10^{−26} N, so gravity plays no part here.'
```

## The trap

Drawing the force along the field, as you would for an electric field. A compass needle lines up with the field, so it is tempting to think that a charge is carried along it as well. The push on a moving charge is always across the field, never along it. If your force arrow has any part along B or along v, something went wrong.

## Other ways to see it

```quarry-ways
- label: With your right hand
  text: Point the fingers of your right hand along the motion. Turn your wrist until the fingers can curl toward the field. Your thumb then shows the push on a positive charge. An electron is negative, so it is pushed the opposite way.
  visual:
    kind: value_rows
    params:
      headings:
      - Motion
      - Field
      - Push
      rows:
      - - right
        - away
        - up
      - - right
        - toward
        - down
      - - up
        - away
        - left
      focus: []
    caption: The push on a positive charge. Up and down are on the page, away is into the page, and toward is out of it, to you. Try each row with your hand.
- label: With numbers
  text: Keep the charge, the speed and the field the same, and change only the angle between the motion and the field. Along the field there is no push. Straight across it the push is at its largest.
  visual:
    kind: fntable
    params:
      in: angle
      out: push
      x:
      - "0°"
      - "30°"
      - "60°"
      - "90°"
      "y":
      - "0"
      - "0.50"
      - "0.87"
      - "1"
    caption: The push as a part of the largest one. These numbers are the sines of the angles.
- label: Next to the electric force
  text: 'An electric field pushes every charge, moving or not: a positive one along the field, a negative one against it. For a magnetic field two more things matter: whether the charge moves, and how much of its motion runs across the field.'
  visual:
    kind: value_rows
    params:
      headings:
      - Charge
      - E pushes
      - B pushes
      rows:
      - - at rest
        - "yes"
        - "no"
      - - along B
        - "yes"
        - "no"
      - - across B
        - "yes"
        - "yes"
      focus:
      - 3
    caption: A charge at rest, moving along B and moving across B. Only the last one feels the magnetic field.
```

## Common mistakes

```quarry-counter
- wrong: A strong, steady magnetic field sets a charge at rest in motion.
  why: The force has the speed as a factor. With v = 0 it is zero, however large B is.
  right: An electric field can start a charge at rest. A steady magnetic field acts on it only once it moves.
- wrong: Twice the angle gives twice the push.
  why: The push follows the sine of the angle. From 30° to 60° the sine grows from 0.50 to 0.87, not to 1.
  right: Put the angle into sin θ, and never scale the force with the angle itself.
```

## Tips

- Put your pen down before you use the rule. If the right hand writes, the left hand does the pointing, and it gives the opposite direction.
- In books, a circle with a dot marks an arrow that points toward you, like the tip of a dart. A circle with a cross marks one that points away, like its tail.

## Reminders

```quarry-remind
- skill: Vector cross product and right-hand rule
  text: v × B has the size vB sin θ and stands at right angles to both arrows.
- skill: Newton's second law
  text: a = F ÷ m. A force of 6 N on 2 kg gives 3 m/s².
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/ladder/rung-1-two-electrons-without-a-push
  title: 'Rung 1: two electrons without a push'
  q: A field of 0.80 T points straight down. What is the magnetic force on an electron at rest, and on an electron that moves straight down?
  steps:
  - do: 'At rest: v = 0, so F = 0.'
    because: The speed is a factor in |q|vB sin θ.
  - do: 'Moving down: θ = 0° and sin 0° = 0, so F = 0.'
    because: The motion runs along the field, and no part of it runs across.
  a: zero in both cases
  check: Split each velocity into a part along the field and a part across it. The electron at rest has neither part. The one that moves straight down has only a part along the field. Nothing runs across, so neither of them is pushed.
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/ladder/rung-2-an-electron-that-flies-north
  title: 'Rung 2: an electron that flies north'
  q: An electron, with the charge −1.60 × 10^{−19} C, flies level toward the north at 6.0 × 10^{6} m/s. The field is 0.040 T and points straight up. Find the size and the direction of the force.
  steps:
  - do: F = (1.60 × 10^{−19})(6.0 × 10^{6})(0.040) = 3.84 × 10^{−14} N.
    because: North and up are at right angles, so sin θ = 1. The size of the charge goes in without its sign.
  - do: The right hand gives east for a positive charge.
    because: With the fingers along north and curled upward, the thumb points east.
  - do: The force on the electron points west.
    because: Its charge is negative, so the direction is reversed.
  a: "3.84 × 10^{−14} N toward the west"
  check: 'Backward: [[3.84 × 10^{−14}|(1.60 × 10^{−19})(0.040)]] = 6.0 × 10^{6} m/s, the given speed. West is at right angles to north and to up. A screw that is turned from north toward up moves east, and the minus sign of the charge turns that around.'
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/ladder/rung-3-a-slanted-path
  title: 'Rung 3: a slanted path'
  q: A proton moves at 2.0 × 10^{6} m/s through a field of 0.30 T. Its velocity makes an angle of 25° with the field. How large is the force? How large would it be if the proton went straight across the field?
  steps:
  - do: 'Straight across: (1.60 × 10^{−19})(2.0 × 10^{6})(0.30) = 9.6 × 10^{−14} N.'
    because: sin 90° = 1 gives the largest force.
  - do: 'At 25°: 9.6 × 10^{−14} × sin 25° ≈ 9.6 × 10^{−14} × 0.423 ≈ 4.1 × 10^{−14} N.'
    because: Only the part v sin θ runs across the field.
  a: |-
    about 4.1 × 10^{−14} N at 25°
    9.6 × 10^{−14} N straight across
  check: 'Straight across: [[9.6 × 10^{−14}|(1.60 × 10^{−19})(2.0 × 10^{6})]] = 0.30 T, the given field. At 25° the part of the velocity across the field is 2.0 × 10^{6} × 0.4226 ≈ 8.45 × 10^{5} m/s, and (1.60 × 10^{−19})(8.45 × 10^{5})(0.30) ≈ 4.1 × 10^{−14} N.'
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/ladder/rung-4-the-field-from-the-force
  title: 'Rung 4: the field from the force'
  q: A particle with the charge +1.60 × 10^{−19} C crosses a magnetic field at right angles at 1.5 × 10^{5} m/s. The force on it is 7.2 × 10^{−15} N. How strong is the field?
  steps:
  - do: 'Solve F = qvB for the field: B = [[F|qv]].'
    because: At right angles sin θ = 1, and the charge is positive. Dividing by the charge and the speed leaves B alone.
  - do: B = [[7.2 × 10^{−15}|(1.60 × 10^{−19})(1.5 × 10^{5})]] = [[7.2 × 10^{−15}|2.4 × 10^{−14}]] = 0.30 T.
    because: Multiply out the bottom first, then divide.
  a: "0.30 T"
  check: (1.60 × 10^{−19})(1.5 × 10^{5})(0.30) = 7.2 × 10^{−15} N.
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/ladder/rung-5-a-velocity-in-two-parts
  title: 'Rung 5: a velocity in two parts'
  q: A proton's velocity has a part of 3.0 × 10^{5} m/s toward the east and a part of 4.0 × 10^{5} m/s toward the north. The field is 0.20 T and points north. Find the force.
  steps:
  - do: The part toward the north gives no force.
    because: It runs along the field.
  - do: The part toward the east gives F = (1.60 × 10^{−19})(3.0 × 10^{5})(0.20) = 9.6 × 10^{−15} N.
    because: It runs straight across the field.
  - do: The force points straight up.
    because: Fingers east, curl toward the north, thumb up. The proton is positive.
  a: "9.6 × 10^{−15} N, straight up"
  check: 'The whole speed is √{3.0² + 4.0²} × 10^{5} = 5.0 × 10^{5} m/s, and the sine of its angle to the field is [[3.0|5.0]] = 0.60. Then (1.60 × 10^{−19})(5.0 × 10^{5})(0.20)(0.60) = 9.6 × 10^{−15} N. Put the fingers along the whole velocity, between east and north, and curl them toward the north: the thumb points up again.'
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/flash/a-positive-charge-moves-to-the
  q: A positive charge moves to the right through a field that points into the page. Which way is it pushed?
  a: Toward the top of the page.
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/flash/for-which-directions-of-motion-is
  q: For which directions of motion is the magnetic force on a charge zero?
  a: Along the field and straight against it, because sin 0° = sin 180° = 0.
- id: physics-2/magnetic-fields-and-forces/magnetic-fields-and-the-magnetic-force/flash/how-does-the-force-change-if
  q: How does the force change if the speed is doubled and the field is halved?
  a: Not at all, because 2 × [[1|2]] = 1 in |q|vB sin θ.
```
