---
id: ac528821-2241-5a0a-b681-6d8bddf64e88
slug: lorentz-force-and-orbits
title: Lorentz force and orbits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Lorentz force and orbits

## In plain words

Hold a car's steering wheel at one angle on an empty lot, and the car drives in a circle. A steady magnetic field does that to a moving charge: it turns the charge, but it cannot speed it up or slow it down. Its push is always sideways, so no part of it runs along the path. In a **uniform field**, one that is the same everywhere, a charge that enters at right angles goes around in a circle. A faster charge makes a wider circle, yet needs the same time for each lap. If part of its motion runs along the field, that part goes on unchanged, and the path becomes a corkscrew. Add the push of an electric field, and both forces together are called the **Lorentz force**.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - -3
    - 3
    - -3
    - v
  - - 0
    - -3
    - 0
    - -1
    - F
  - - 3
    - 0
    - 3
    - 3
    - v
  - - 3
    - 0
    - 1
    - 0
    - F
  guides:
  - - 0
    - 0
    - 0
    - -3
  - - 0
    - 0
    - 3
    - 0
  angle: []
caption: One positive charge at two moments, a quarter of a lap apart. The field points into the page. The force F always points to the center of the circle, at (0, 0), and the velocity v always runs along the circle.
```

![v from (0, −3) to (3, −3). F from (0, −3) to (0, −1). v from (3, 0) to (3, 3). F from (3, 0) to (1, 0). Dashed guides: (0, 0) to (0, −3); (0, 0) to (3, 0).](./assets/diagrams/lorentz-force-and-orbits-picture-1.svg)

## Why it works

A force changes the kinetic energy only through its part along the motion. The magnetic force has no such part, so it does no work, and the speed stays the same. Now let a charge cross a uniform field at right angles. With q, v and B steady, the push is steady and stays in one plane. A push like that keeps a body on a circle. So the magnetic force does the job of the centripetal force: qvB = [[mv²|r]]. Solve for r, and you have r = [[mv|qB]]. One lap is 2πr long and takes [[2πr|v]]. Put in r, and the speed drops out: T = [[2πm|qB]].

## The rule

The Lorentz force is F = q(E + v × B). In the formulas for sizes that follow, q is the size of the charge. In a uniform field alone, a charge that moves at right angles to B goes around a circle of radius r = [[mv|qB]]. A lap takes T = [[2πm|qB]] at any speed. That makes f = [[1|T]] = [[qB|2πm]] laps each second, the **cyclotron frequency**. At an angle θ to the field, the radius is [[mv sin θ|qB]]. Each lap then carries the charge the distance v|cos θ|T along the field, the **pitch** of the corkscrew. These results hold for speeds far below the speed of light, 3.0 × 10^{8} m/s.

## How to do it

1. Split the velocity: v sin θ across the field and v cos θ along it. At right angles, all of it is across.
2. If a voltage sped the particle up from rest, find v first from [[1|2]]mv² = qΔV, where ΔV is the size of the voltage.
3. Set the magnetic force equal to the centripetal force, qvB = [[mv²|r]], where v is the part of the velocity across the field. Solve for what is asked: r, v, B or m.
4. For the time of a lap use T = [[2πm|qB]]. The speed is not needed.
5. To see which way the charge goes around, use the right-hand rule at one point of the path. The force points to the center.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/example
title: An electron in half a millitesla
q: An electron moves at 8.0 × 10^{6} m/s at right angles to a uniform field of 0.50 mT. Find the radius of its circle, the time for one lap and the number of laps each second. The electron has the mass 9.11 × 10^{−31} kg and a charge of size 1.60 × 10^{−19} C.
steps:
- do: qB = (1.60 × 10^{−19})(5.0 × 10^{−4}) = 8.0 × 10^{−23}.
  because: Both formulas have this product at the bottom, and 0.50 mT is 5.0 × 10^{−4} T.
- do: r = [[mv|qB]] = [[(9.11 × 10^{−31})(8.0 × 10^{6})|8.0 × 10^{−23}]] ≈ 0.091 m.
  because: The magnetic force does the job of the centripetal force.
- do: T = [[2πm|qB]] = [[2π(9.11 × 10^{−31})|8.0 × 10^{−23}]] ≈ 7.15 × 10^{−8} s.
  because: One lap is 2πr, and the speed drops out of [[2πr|v]].
- do: f = [[1|T]] ≈ 1.40 × 10^{7} laps each second.
  because: The number of laps in a second is one second divided by the time of a lap.
a: |-
  r ≈ 9.1 cm
  T ≈ 7.2 × 10^{−8} s
  f ≈ 1.4 × 10^{7} laps each second, or 14 MHz
check: 'Distance over time for one lap: 2π × 0.0911 ÷ (7.155 × 10^{−8}) ≈ 8.0 × 10^{6} m/s, the speed it came with. Laps each second times the time of one lap must be 1: 1.398 × 10^{7} × 7.155 × 10^{−8} ≈ 1.00.'
```

## The trap

Saying that the faster particle finishes its lap first. It has more way to go, by exactly the factor by which it is faster, so the two effects cancel. If your lap time holds a speed, you have stopped halfway: put r = [[mv|qB]] into [[2πr|v]], and v drops out.

## Other ways to see it

```quarry-ways
- label: With three speeds
  text: Send protons into a field of 0.10 T at one, two and three times the same speed. The circles grow with the speed. The time for a lap does not, because the longer way is covered faster by the same factor.
  visual:
    kind: value_rows
    params:
      headings:
      - Speed
      - Radius
      - Lap
      rows:
      - - "1 × 10⁵ m/s"
        - "1.0 cm"
        - "0.66 μs"
      - - "2 × 10⁵ m/s"
        - "2.1 cm"
        - "0.66 μs"
      - - "3 × 10⁵ m/s"
        - "3.1 cm"
        - "0.66 μs"
      focus: []
    caption: Protons in 0.10 T. The radius follows the speed. The lap time stays at 0.66 millionths of a second.
- label: As a contest
  text: The momentum mv says how hard the particle is to turn. The product qB, with q the size of the charge, says how hard the field turns it. The radius is the first divided by the second. More momentum gives a wider circle, and more charge or more field gives a tighter one.
- label: As a corkscrew
  text: Look along the field, and you see a charge going around in a circle. Look from the side, and you see that circle being carried along the field at a steady rate, like the thread of a screw. A charge that enters the field at a slant does both at once.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - v₁
      - - 0
        - 0
        - 0
        - 3
        - v₂
      - - 0
        - 0
        - 4
        - 3
        - v
      guides:
      - - 4
        - 0
        - 4
        - 3
      - - 0
        - 3
        - 4
        - 3
      angle:
      - - 0
        - 2
        - θ
    caption: The field points to the right. The part of v across it, v_{2} = v sin θ, goes around. The part along it, v_{1} = v cos θ, moves straight on.
```

## Common mistakes

```quarry-counter
- wrong: A stronger magnetic field makes a charge fly faster.
  why: A stronger field bends the path into a tighter circle. It does no work, so the kinetic energy stays the same.
  right: Electric fields can change the speed. Steady magnetic fields change only the direction.
- wrong: For a charge that enters at a slant, put the whole speed into r = [[mv|qB]].
  why: The part of the velocity along the field feels no force and does not go around.
  right: Use v sin θ for the radius and v cos θ for the motion along the field.
```

## Tips

- For motion across the field, remember the radius as momentum over qB: r = [[p|qB]]. Twice the momentum gives twice the radius.
- Draw the force at one point of the circle. If it does not point to the center, the sign of the charge or the hand is wrong.

## Reminders

```quarry-remind
- skill: Uniform circular motion
  text: A body on a circle of radius r at speed v needs a force of size [[mv²|r]] toward the center.
- skill: Potential energy and voltage
  text: A charge q that is sped up by a voltage ΔV gains the kinetic energy qΔV. An electron gains 1.60 × 10^{−17} J from 100 V.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/ladder/rung-1-three-times-the-speed
  title: 'Rung 1: three times the speed'
  q: Two protons circle in the same uniform field, both at right angles to it. The second is three times as fast as the first. Compare the radii and the times for one lap.
  steps:
  - do: The radius of the second is 3 times as large.
    because: v stands at the top of [[mv|qB]], and everything else is the same.
  - do: The lap times are equal.
    because: T = [[2πm|qB]] holds no speed.
  a: three times the radius, the same lap time
  check: Three times the radius is three times the way around. At three times the speed it takes the same time.
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/ladder/rung-2-one-electron-short-or-two
  title: 'Rung 2: one electron short, or two'
  q: Two atoms of the same kind fly into a uniform field at right angles, at the same speed. One has lost a single electron and the other has lost two. Count their masses as equal, and compare their radii and lap times.
  steps:
  - do: The radius of the second is half as large.
    because: An atom that has lost two electrons carries twice the charge, and the charge stands at the bottom of [[mv|qB]]. The mass of an electron is so small beside the atom's that both masses count as equal.
  - do: The lap of the second takes half as long.
    because: The charge stands at the bottom of [[2πm|qB]] too.
  a: half the radius and half the lap time
  check: At the same speed twice the charge is pushed twice as hard, and [[mv²|r]] is twice as large when r is halved. Half the way around at the same speed takes half the time.
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/ladder/rung-3-sped-up-by-a-voltage
  title: 'Rung 3: sped up by a voltage'
  q: An ion has the mass 1.2 × 10^{−26} kg and the charge +1.60 × 10^{−19} C. It starts from rest and is sped up by a voltage of 900 V. Then it enters a field of 0.15 T at right angles. What is the radius of its path?
  steps:
  - do: '[[1|2]]mv² = qΔV gives v = √{[[2(1.60 × 10^{−19})(900)|1.2 × 10^{−26}]]} = √{2.4 × 10^{10}} ≈ 1.55 × 10^{5} m/s.'
    because: The electric field does the speeding up. The energy the ion gains is its charge times the voltage.
  - do: r = [[(1.2 × 10^{−26})(1.549 × 10^{5})|(1.60 × 10^{−19})(0.15)]] ≈ 0.077 m.
    because: 'The magnetic field does the turning: r = [[mv|qB]].'
  a: about 7.7 cm
  check: 'Put v into r first: r = [[1|B]]√{[[2mΔV|q]]} = [[1|0.15]]√{1.35 × 10^{−4}} ≈ [[0.01162|0.15]] ≈ 0.077 m.'
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/ladder/rung-4-a-corkscrew
  title: 'Rung 4: a corkscrew'
  q: A proton (1.67 × 10^{−27} kg) enters a uniform field of 0.040 T at 2.0 × 10^{5} m/s. Its velocity makes an angle of 35° with the field. Find the radius and the pitch of its corkscrew path.
  steps:
  - do: 'Across the field: 2.0 × 10^{5} × sin 35° ≈ 1.147 × 10^{5} m/s. Along it: 2.0 × 10^{5} × cos 35° ≈ 1.638 × 10^{5} m/s.'
    because: Only the part across the field is turned.
  - do: r = [[(1.67 × 10^{−27})(1.147 × 10^{5})|(1.60 × 10^{−19})(0.040)]] ≈ 0.030 m.
    because: The circle belongs to the part across the field.
  - do: T = [[2π(1.67 × 10^{−27})|6.4 × 10^{−21}]] ≈ 1.64 × 10^{−6} s.
    because: The lap time does not depend on the speed or on the angle.
  - do: 'Pitch: 1.638 × 10^{5} × 1.64 × 10^{−6} ≈ 0.27 m.'
    because: During one lap the proton moves on along the field at a steady rate.
  a: |-
    radius about 3.0 cm
    pitch about 27 cm
  check: Backward from the radius, [[qBr|m]] = [[(6.4 × 10^{−21})(0.02993)|1.67 × 10^{−27}]] ≈ 1.147 × 10^{5} m/s, the part across the field. Seen along the field, one lap is a circle 2πr ≈ 0.188 m long. The pitch divided by that should be [[cos 35°|sin 35°]] ≈ 1.43, and 0.269 ÷ 0.188 ≈ 1.43.
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/ladder/rung-5-reading-a-track
  title: 'Rung 5: reading a track'
  q: In a particle detector the field is 0.80 T and points straight at you. A particle with a charge of size 1.60 × 10^{−19} C crosses it at right angles and leaves a track that bends clockwise with a radius of 0.35 m. Is its charge positive or negative, and what is its momentum?
  steps:
  - do: Take a point where the particle moves to the right. Clockwise means that the track bends down there.
    because: One point is enough to find the direction of the force.
  - do: The right hand gives down for a positive charge, so the charge is positive.
    because: Fingers point right and curl toward you, and the thumb points down. That is the way the track bends.
  - do: p = mv = qBr = (1.60 × 10^{−19})(0.80)(0.35) ≈ 4.5 × 10^{−20} kg·m/s.
    because: Multiply r = [[mv|qB]] by qB.
  a: |-
    positive
    about 4.5 × 10^{−20} kg·m/s
  check: '[[p|qB]] = [[4.48 × 10^{−20}|1.28 × 10^{−19}]] = 0.35 m, the radius of the track. A negative charge that moves to the right would be pushed up there, and its track would bend counterclockwise.'
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/flash/how-much-work-does-a-steady
  q: How much work does a steady magnetic field do on a moving charge, and why?
  a: None. Its force is always at right angles to the motion.
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/flash/at-the-same-speed-an-ion
  q: At the same speed, an ion circles in a field twice as strong. How do the radius and the lap time compare?
  a: Both are half as large, because B stands at the bottom of [[mv|qB]] and of [[2πm|qB]].
- id: physics-2/magnetic-fields-and-forces/lorentz-force-and-orbits/flash/what-path-does-a-charge-follow
  q: What path does a charge follow in a uniform field if it enters at 90°, at 0° and at 40° to the field?
  a: A circle at 90°, a straight line at 0°, and a corkscrew at 40°.
```
