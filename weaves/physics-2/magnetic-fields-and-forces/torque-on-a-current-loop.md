---
id: e0b09108-662a-5d05-8a19-a75cc43988cc
slug: torque-on-a-current-loop
title: Torque on a current loop
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Torque on a current loop

## In plain words

Picture a flat loop of wire with a magnetic field along its face, like wind along a wall. A current goes up one side and down the other, so one side is pushed forward and the other back. The pushes are equally strong, so they turn the loop, as two hands turn a steering wheel. They turn it until the field passes straight through. There the pushes only stretch or squeeze the loop, and the twist is gone. So a loop with a current behaves like a compass needle. Its **magnetic moment** says how strong a needle it is. The simplest kind of electric motor is such a loop, with its current reversed every half turn so that it never settles.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 5
    - 0
    - B
  - - 0
    - 0
    - 2.5
    - 4
    - μ
  guides:
  - - -2.4
    - 1.5
    - 2.4
    - -1.5
  angle:
  - - 0
    - 1
    - θ
caption: A flat loop seen from its edge, drawn as the dashed line. The arrow μ stands square to the loop, and θ is the angle between μ and the field. The field turns μ toward B.
```

![B from (0, 0) to (5, 0). μ from (0, 0) to (2.5, 4). Dashed guides: (−2.4, 1.5) to (2.4, −1.5). Angle θ between B and μ.](./assets/diagrams/torque-on-a-current-loop-picture-1.svg)

## Why it works

Take a rectangular coil of N turns with sides a and b, and let the sides a be at right angles to the field. Each side a feels the push NIaB, and the two pushes are opposite. If μ makes the angle θ with the field, the lines of the two pushes are b sin θ apart. The torque is one push times that distance: NIaB · b sin θ = NIAB sin θ, because ab is the area A. The pushes on the other two sides lie along one line and cancel. Any other flat coil can be cut into thin rectangles, so the formula holds for it too.

## The rule

A flat coil of N turns and area A that carries the current I has the magnetic moment μ = NIA, in A·m². Its arrow μ, a Greek letter said mew, points square to the coil. Curl the fingers of your right hand with the current, and the thumb shows μ. In a uniform field the coil feels no net force. The torque is τ = μB sin θ, where θ is the angle between μ and B, and it turns μ toward B. The potential energy is U = −μB cos θ, counted from zero at θ = 90°. As arrows, τ = μ × B.

## How to do it

1. Find the area of one turn in square meters.
2. Work out the magnetic moment: μ = NIA.
3. Find θ, the angle between the field and the arrow μ, which stands square to the coil. If the problem gives the angle between the field and the coil's flat face, take 90° minus that angle when μ leans along the field, and 90° plus it when μ leans against the field. The torque has the same size both times.
4. Torque: τ = μB sin θ, in N·m.
5. For the work needed to turn the coil slowly while its current stays the same, take U at the end minus U at the start.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/example
title: The coil of a small motor
q: A coil has 80 turns, each 5.0 cm by 3.0 cm, and carries 0.50 A in a uniform field of 0.20 T. It turns on an axle along its 5.0 cm direction, at right angles to the field. Find its magnetic moment, the largest torque on it, and the torque when its flat face makes an angle of 25° with the field.
steps:
- do: A = (0.050)(0.030) = 1.5 × 10^{−3} m².
  because: The area must be in square meters.
- do: μ = NIA = (80)(0.50)(1.5 × 10^{−3}) = 0.060 A·m².
  because: Every turn adds IA.
- do: 'Largest torque: μB = (0.060)(0.20) = 0.012 N·m.'
  because: sin θ is never larger than 1.
- do: θ = 90° − 25° = 65°, or 90° + 25° = 115° if μ leans against the field. Both have the same sine, so τ = 0.012 × sin 65° ≈ 0.0109 N·m.
  because: θ is measured from the line square to the coil, not from its face.
a: |-
  μ = 0.060 A·m²
  largest torque 0.012 N·m
  about 0.0109 N·m at 25°
check: 'By the pushes: each side of 5.0 cm feels 80 × 0.50 × 0.050 × 0.20 = 0.40 N. The two pushes are 0.030 × sin 65° ≈ 0.0272 m apart, and 0.40 × 0.0272 ≈ 0.0109 N·m. With the full 0.030 m between them the torque is 0.012 N·m, the largest one, and 0.012 ÷ 0.20 = 0.060 A·m², the moment.'
```

## The trap

Putting the angle between the field and the flat face of the coil into sin θ. When the field runs along the face, that angle is 0°, and sin 0° would give no torque, exactly where the torque is largest. Always turn the given angle into the one between the field and the line square to the coil.

## Other ways to see it

```quarry-ways
- label: By the tilt of the loop
  text: Turn the loop in steps, and measure the angle between its flat face and the field. The twist is largest when the field runs along the face. It is zero when the field goes straight through.
  visual:
    kind: fntable
    params:
      in: face to field
      out: torque
      x:
      - "0°"
      - "30°"
      - "60°"
      - "90°"
      "y":
      - "1"
      - "0.87"
      - "0.50"
      - "0"
    caption: The torque as a part of the largest one. The angle here is the one to the face. In the formula θ is 90° minus it, or 90° plus it when μ leans against the field. Both give a torque of the same size.
- label: Next to the electric dipole
  text: 'An electric dipole in an electric field turns by the same rule. Put μ in place of p and B in place of E, and every formula carries over: the twist, the energy, and the lined-up position with the lowest energy.'
  visual:
    kind: value_rows
    params:
      headings:
      - Dipole in E
      - Loop in B
      rows:
      - - p = qd
        - μ = NIA
      - - τ = pE sin θ
        - τ = μB sin θ
      - - U = −pE cos θ
        - U = −μB cos θ
      focus: []
    caption: The moment, the torque and the potential energy, side by side.
```

## Common mistakes

```quarry-counter
- wrong: A uniform field pulls a loop toward the magnet.
  why: In a uniform field the pushes on all parts of a closed loop add to zero.
  right: It only turns the loop. To pull it along as well, the field must change from place to place, in strength or in direction.
- wrong: A turning coil stops the moment μ points along the field, because the torque is zero there.
  why: Zero torque means that the rate of turning does not change at that moment. The coil is already turning, so it swings past.
  right: It swings back and forth about that direction until friction brings it to rest. The simplest motor uses the swing to get past the point where its current is reversed.
```

## Tips

- Units help: A·m² times T is N·m, because 1 T = 1 N/(A·m).
- To make a stronger coil you can use more turns, more current or a larger area. All three count equally in NIA.

## Reminders

```quarry-remind
- skill: Torque and moment of inertia
  text: Two equal and opposite pushes F whose lines are a distance s apart give the torque Fs.
- skill: Wires in a magnetic field and the Hall effect
  text: A side of length a at right angles to the field feels IaB, and N turns feel N times as much.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/ladder/rung-1-a-round-coil
  title: 'Rung 1: a round coil'
  q: A round coil of 200 turns has a radius of 1.0 cm and carries 0.15 A. What is its magnetic moment?
  steps:
  - do: A = πr² = π(0.010)² ≈ 3.14 × 10^{−4} m².
    because: Each turn is a circle.
  - do: μ = NIA = (200)(0.15)(3.14 × 10^{−4}) ≈ 9.4 × 10^{−3} A·m².
    because: The shape does not matter, only the area.
  a: about 9.4 × 10^{−3} A·m²
  check: "200 turns with 0.15 A count like one turn with 30 A, and 30 × 3.14 × 10^{−4} ≈ 9.4 × 10^{−3}."
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/ladder/rung-2-three-positions
  title: 'Rung 2: three positions'
  q: The largest torque on a coil is 0.030 N·m. How large is the torque when the field makes an angle of 0°, 40° and 90° with the coil's flat face?
  steps:
  - do: Let μ lean along the field. Then the angles θ are 90°, 50° and 0°.
    because: θ is counted from the line square to the coil, so it is 90° minus the given angle. If μ leans against the field, the angles are 90°, 130° and 180°, and their sines are the same.
  - do: The torques are 0.030 sin 90° = 0.030, 0.030 sin 50° ≈ 0.023 and 0.030 sin 0° = 0 N·m.
    because: "0.030 N·m is μB."
  a: "0.030 N·m, about 0.023 N·m and zero"
  check: The first position has the field along the face, where the pushes have the longest lever. In the second the lever is cos 40° ≈ 0.77 of that, and 0.77 × 0.030 ≈ 0.023. In the last the field goes straight through, and the twist is gone.
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/ladder/rung-3-the-work-of-turning-a-coil
  title: 'Rung 3: the work of turning a coil'
  q: A coil with μ = 0.060 A·m² sits in a uniform field of 0.20 T with θ = 30°. Its current stays the same. How much work does it take to turn it slowly, from rest to rest, to θ = 150°?
  steps:
  - do: μB = (0.060)(0.20) = 0.012 J.
    because: Both energies are this number times a cosine.
  - do: 'Start: U = −0.012 cos 30° ≈ −0.0104 J. End: U = −0.012 cos 150° ≈ +0.0104 J.'
    because: U = −μB cos θ, and cos 150° is negative.
  - do: 'Work: 0.0104 − (−0.0104) ≈ 0.021 J.'
    because: The coil is at rest at both ends, so all the work goes into its potential energy.
  a: about 0.021 J
  check: 'By the torque, with θ in radians: ∫ 0.012 sin θ dθ from [[π|6]] to [[5π|6]], which is 30° to 150°, gives 0.012 (cos 30° − cos 150°) = 0.012 × 1.732 ≈ 0.021 J. That is less than 2μB = 0.024 J, the work for the whole way from 0° to 180°.'
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/ladder/rung-4-a-coil-that-lifts-its-edge
  title: 'Rung 4: a coil that lifts its edge'
  q: A square coil of 40 turns, 6.0 cm on a side, has a mass of 24 g. It lies flat on a table, and one of its sides is held by a hinge. A level field of 0.25 T runs at right angles to the hinge. Which current begins to lift the opposite side, and which way must the field push on that side?
  steps:
  - do: 'Weight''s torque about the hinge: (0.024)(9.8)(0.030) ≈ 7.06 × 10^{−3} N·m.'
    because: The weight acts at the middle of the coil, 3.0 cm from the hinge.
  - do: 'Field''s torque: τ = NIAB = I(40)(3.6 × 10^{−3})(0.25) = 0.036I.'
    because: The field runs along the face of the coil, so θ = 90° and sin θ = 1.
  - do: "0.036I = 7.06 × 10^{−3} gives I ≈ 0.196 A."
    because: At this current the two torques balance, and a little more lifts the side. The current must run the way around that makes the field push the free side up.
  a: about 0.20 A, running the way around that pushes the free side up
  check: Only the free side has a lever about the hinge. It feels 40 × 0.196 × 0.060 × 0.25 = 0.1176 N straight up, 6.0 cm from the hinge, and 0.1176 × 0.060 ≈ 7.06 × 10^{−3} N·m.
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/ladder/rung-5-the-power-of-the-motor
  title: 'Rung 5: the power of the motor'
  q: The motor coil of the worked example has μB = 0.012 J. A switch on the axle reverses its current each time μ points along the field, so the torque always acts the same way. The coil makes 20 turns each second. How much work does the field's torque do in one turn, and what is the power?
  steps:
  - do: In half a turn μ swings from against the field to along it. The potential energy falls from +μB to −μB, so the torque does the work 2μB = 0.024 J.
    because: The work done by the torque is the drop in U.
  - do: In a full turn it does 2 × 0.024 = 0.048 J.
    because: The switch reverses the current, so μ points against the field again and the next half turn repeats the first. The supply that drives the current gives this energy, because a magnetic force does no work on a moving charge.
  - do: P = 0.048 × 20 = 0.96 W.
    because: Power is the work done each second.
  a: "0.048 J in a turn\n0.96 W"
  check: The average of sin θ over half a turn is 2 ÷ π ≈ 0.637, so the average torque is 0.00764 N·m. Times 2π · 20 ≈ 125.7 rad/s, that is about 0.96 W.
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/flash/when-is-the-torque-on-a
  q: 'When is the torque on a loop at its largest: with the field along its flat face, or straight through it?'
  a: With the field along its flat face. Then μ is at 90° to the field.
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/flash/a-coil-of-50-turns-and
  q: A coil of 50 turns and 0.010 m² carries 2.0 A. What is its magnetic moment?
  a: "1.0 A·m², because 50 × 2.0 × 0.010 = 1.0."
- id: physics-2/magnetic-fields-and-forces/torque-on-a-current-loop/flash/in-which-position-has-a-loop
  q: In which position has a loop in a field the lowest potential energy?
  a: With μ along the field, where U = −μB.
```
