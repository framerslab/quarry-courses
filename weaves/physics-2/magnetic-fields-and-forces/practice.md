---
id: "0afe0412-b005-55e8-8498-06bc7b3d8467"
slug: practice
title: 'Magnetic fields and forces: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Magnetic fields and forces: practice

## Worked examples

```quarry-examples
- id: physics-2/magnetic-fields-and-forces/example/a-coil-that-hides-a-wire
  title: A coil that hides a wire
  q: A long straight wire runs up the page with 30 A. To its right, flat on the page, lies a round coil of 10 turns with a radius of 2.0 cm. Its center is 5.0 cm from the wire. Which current in the coil, and in which direction, makes the field at the center of the coil zero?
  steps:
  - do: 'The wire''s field at the center: B = 2 × 10^{−7} × [[30|0.050]] = 1.2 × 10^{−4} T, into the page.'
    because: Thumb up along the current, and the fingers go into the page on the right side of the wire.
  - do: The coil's field must be 1.2 × 10^{−4} T out of the page, so its current runs counterclockwise.
    because: The two fields have to be equal and opposite. Fingers counterclockwise, thumb toward you.
  - do: I = [[2RB|μ_{0}N]] = [[2(0.020)(1.2 × 10^{−4})|(4π × 10^{−7})(10)]] ≈ 0.38 A.
    because: Solve B = [[μ_{0}NI|2R]], the field at the center of N turns, for the current.
  a: about 0.38 A, counterclockwise
  check: 'Forward: (4π × 10^{−7})(10)(0.382) ÷ 0.040 ≈ 1.2 × 10^{−4} T. Counterclockwise makes it point toward you, and the wire''s field of the same size points away, so the two cancel.'
- id: physics-2/magnetic-fields-and-forces/example/an-electron-inside-a-coil
  title: An electron inside a coil
  q: A long solenoid with a radius of 5.0 cm has 1,500 turns on each meter and carries 0.80 A. Near the middle of the coil an electron starts on the axis and flies straight outward, toward the wall, at 6.0 × 10^{6} m/s. Does it reach the wall? Take 9.11 × 10^{−31} kg for its mass and 1.60 × 10^{−19} C for the size of its charge.
  steps:
  - do: B = μ_{0}nI = (4π × 10^{−7})(1,500)(0.80) ≈ 1.508 × 10^{−3} T, along the axis.
    because: This is the field inside a long solenoid, away from its ends.
  - do: r = [[mv|qB]] = [[(9.11 × 10^{−31})(6.0 × 10^{6})|(1.60 × 10^{−19})(1.508 × 10^{−3})]] ≈ 0.0227 m.
    because: The electron flies at right angles to the field, so its path is a circle.
  - do: The farthest point of the circle is 2r ≈ 4.5 cm from the axis.
    because: The circle passes through its starting point on the axis, and the point opposite is one diameter away.
  - do: "4.5 cm is less than 5.0 cm, so it turns back before the wall."
    because: The wall is 5.0 cm from the axis.
  a: No. It gets at most about 4.5 cm from the axis, and then it curves back.
  check: It would touch the wall if 2r were 5.0 cm. That needs B = [[2mv|q(0.050)]] ≈ 1.37 × 10^{−3} T, which the coil makes at about 0.72 A. At 0.80 A the field is stronger and the circle smaller.
- id: physics-2/magnetic-fields-and-forces/example/a-machine-with-a-steady-beat
  title: A machine with a steady beat
  q: In a cyclotron, protons circle inside two hollow half discs in a uniform field of 1.2 T. They start almost at rest near the center. Each time they cross the gap between the halves, a voltage of 20 kV speeds them up. The machine keeps it exactly in step with them all the way. The crossings take hardly any time, and between them only the magnetic field acts. The protons leave when their circle has a radius of 25 cm. Find their final speed and kinetic energy, the number of laps, and the time it all takes. A proton has 1.67 × 10^{−27} kg and 1.60 × 10^{−19} C.
  steps:
  - do: v = [[qBr|m]] = [[(1.60 × 10^{−19})(1.2)(0.25)|1.67 × 10^{−27}]] ≈ 2.87 × 10^{7} m/s.
    because: Solve r = [[mv|qB]] for the speed, with the last radius.
  - do: K = [[1|2]]mv² ≈ 6.9 × 10^{−13} J.
    because: All of it came from the voltage, because the magnetic field does no work.
  - do: Each crossing gives qΔV = (1.60 × 10^{−19})(20,000) = 3.2 × 10^{−15} J, so it takes [[6.9 × 10^{−13}|3.2 × 10^{−15}]] ≈ 216 crossings, or 108 laps.
    because: A proton crosses the gap twice in each lap.
  - do: One lap takes T = [[2πm|qB]] ≈ 5.5 × 10^{−8} s, so 108 laps take about 5.9 × 10^{−6} s.
    because: Far below the speed of light the lap time is the same for every speed, so slow and fast protons keep the same beat.
  a: |-
    v ≈ 2.9 × 10^{7} m/s
    K ≈ 6.9 × 10^{−13} J
    about 108 laps
    about 5.9 millionths of a second
  check: 'Without the speed: K = [[(qBr)²|2m]] = [[(4.8 × 10^{−20})²|3.34 × 10^{−27}]] ≈ 6.9 × 10^{−13} J. 108 laps with two gains of 3.2 × 10^{−15} J each make the same 6.9 × 10^{−13} J. The final speed is about a tenth of the speed of light, so these formulas, before any rounding, are off by less than 1%.'
```

## Traps

```quarry-traps
- Forgetting to turn the force around for an electron. Or turning it around for a current in a wire, where the direction of the current has already taken care of the sign.
- Putting the whole speed into r = [[mv|qB]] when the charge enters at a slant.
- Taking the angle between the field and the flat face of a coil as the θ in τ = NIAB sin θ.
- Using the total number of turns N in B = μ_{0}nI, or the turns on a meter n in the formula for a toroid.
- Counting a current that lies outside your circle when you use Ampere's law.
- Leaving centimeters or millimeters in a formula with μ_{0}. Every length goes in as meters.
- Multiplying a coil's field by μ_{r} without asking whether the iron's part of the answer stays below about 2.2 T, the most that iron can add.
```

## Quick checks

```quarry-quick
- id: physics-2/magnetic-fields-and-forces/quick/a-proton-and-an-electron-enter
  q: A proton and an electron enter the same uniform field at right angles, at the same speed. Which one makes the wider circle, and how do the directions compare?
  a: The proton, about 1,800 times wider, because its mass is that many times larger. They go around in opposite directions, because their charges have opposite signs.
- id: physics-2/magnetic-fields-and-forces/quick/a-field-pushes-a-wire-down
  q: A field pushes a wire down. The current and the field are both reversed. Which way is the wire pushed now?
  a: Down again. Each reversal turns the force around, and two reversals cancel.
- id: physics-2/magnetic-fields-and-forces/quick/in-a-velocity-selector-both-fields
  q: In a velocity selector both fields are doubled. Which speed goes straight through now?
  a: The same as before, because [[2E|2B]] = [[E|B]].
- id: physics-2/magnetic-fields-and-forces/quick/a-round-coil-is-unwound-and
  q: A round coil is unwound, and the same wire is wound again with half the radius, so it has twice the turns. The current stays the same. What happens to its magnetic moment?
  a: 'It is halved: twice the turns, but a quarter of the area.'
- id: physics-2/magnetic-fields-and-forces/quick/a-wire-forms-a-half-circle
  q: A wire forms a half circle of radius 6.0 cm around P, and its straight ends lie on a line through P. It carries 3.0 A. How strong is the field at P?
  a: About 16 μT, half of [[μ_{0}I|2R]] = 31 μT. The straight ends add nothing.
- id: physics-2/magnetic-fields-and-forces/quick/two-long-wires-10-cm-apart
  q: Two long wires 10 cm apart carry 15 A each, in opposite directions. How strong is the field halfway between them?
  a: "120 μT. Each gives 2 × 10^{−7} × [[15|0.050]] = 60 μT, and with opposite currents the two add there."
- id: physics-2/magnetic-fields-and-forces/quick/which-field-is-stronger-inside-a
  q: 'Which field is stronger: inside a long coil with 2,000 turns on a meter and 0.50 A, or 1.0 cm from a long wire with 50 A?'
  a: The coil's. It gives 4π × 10^{−7} × 1,000 ≈ 1.3 mT, and the wire gives 1.0 mT.
- id: physics-2/magnetic-fields-and-forces/quick/inside-a-thick-wire-the-field
  q: Inside a long solid wire with its current spread evenly, the field 2.0 mm from the center is 0.60 mT. How strong is it 3.0 mm from the center, if that is inside the wire as well?
  a: "0.90 mT, because there the field is in step with the distance from the center."
```
