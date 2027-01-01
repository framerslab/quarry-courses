---
id: "0a54ef81-4491-52bb-a9e8-6634a77adb05"
slug: practice
title: 'Electrostatics and electric fields: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Electrostatics and electric fields: practice

## Worked examples

```quarry-examples
- id: physics-2/electrostatics-and-electric-fields/example/a-paper-dot-that-floats
  title: A paper dot that floats
  q: A wide plastic sheet is stretched out level and carries an even positive charge, with no other charges near. Take it as a sheet with no edges. A paper dot from a hole punch, with a mass of 2.0 mg and a charge of +0.30 nC, floats at rest a few centimeters above it. How strong is the field there? What is the charge density of the sheet? What happens if the dot is moved 1 cm higher and let go? Use g = 9.8 m/s².
  steps:
  - do: The weight of the dot is mg = (2.0 × 10^{−6} kg)(9.8 m/s²) = 1.96 × 10^{−5} N.
    because: "2.0 mg is 2.0 × 10^{−3} g, which is 2.0 × 10^{−6} kg."
  - do: The electric push is 1.96 × 10^{−5} N, straight up.
    because: The dot is at rest, so the two forces on it add to zero.
  - do: E = [[F|q]] = [[1.96 × 10^{−5}|3.0 × 10^{−10}]] = 6.5 × 10^{4} N/C, pointing up.
    because: The field is the force on each coulomb, and the charge of the dot is positive.
  - do: σ = 2ε_{0}E = 2(8.85 × 10^{−12})(6.53 × 10^{4}) = 1.2 × 10^{−6} C/m².
    because: This is E = [[σ|2ε_{0}]], the field of a wide sheet, solved for σ.
  - do: Moved 1 cm higher, the dot floats there too.
    because: The field of a sheet with no edges does not depend on the distance, so the push is the same as before and equals the weight.
  a: |-
    Field: 6.5 × 10^{4} N/C, pointing up.
    Sheet: +1.2 × 10^{−6} C/m².
    Moved a little higher, the dot stays where you let it go.
  check: 'Forward again: [[1.156 × 10^{−6}|2(8.85 × 10^{−12})]] = 6.53 × 10^{4} N/C, and 6.53 × 10^{4} × 3.0 × 10^{−10} = 1.96 × 10^{−5} N, the weight.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 6
        - 5
        - 6
        - 8
        - qE
      - - 6
        - 5
        - 6
        - 2
        - mg
      guides:
      - - 1
        - 1
        - 11
        - 1
      angle: []
    caption: The dashed line is the charged sheet seen edge on. The push of the field, qE, and the weight of the dot, mg, are equal and opposite.
- id: physics-2/electrostatics-and-electric-fields/example/between-two-long-threads
  title: Between two long threads
  q: Two long straight threads run side by side, 12 cm apart. One carries +10 nC on each meter and the other +30 nC on each meter. Find the field halfway between them. Then find the place between them where the field is zero.
  steps:
  - do: The field of a thread at the distance r is [[2kλ|r]], away from the thread.
    because: This is [[λ|2πε_{0}r]] with [[1|2πε_{0}]] = 2k, and both charges are positive.
  - do: Halfway, r = 0.060 m for both. The two fields are opposite, so E = [[2(8.99 × 10^{9})(30 × 10^{−9} − 10 × 10^{−9})|0.060]] = 6.0 × 10^{3} N/C, toward the weaker thread.
    because: Between the threads each field points away from its own thread, and the stronger one wins.
  - do: Let x be the distance in centimeters from the weaker thread to the place where the field is zero. There [[10|x]] = [[30|12 − x]].
    because: The factor 2k is the same on both sides and cancels, and so do the units.
  - do: "10(12 − x) = 30x, so 120 = 40x and x = 3.0 cm."
    because: Multiply both sides by x(12 − x).
  a: "6.0 × 10^{3} N/C halfway, pointing toward the weaker thread.\nThe field is zero 3.0 cm from the weaker thread, 9.0 cm from the stronger one."
  check: Halfway the stronger thread gives [[2k(30 × 10^{−9})|0.060]] = 8,990 N/C and the weaker one 2,997 N/C, and the difference is 5,993 N/C. At the other place the weaker thread gives [[2k(10 × 10^{−9})|0.030]] = 6.0 × 10^{3} N/C and the stronger one [[2k(30 × 10^{−9})|0.090]] = 6.0 × 10^{3} N/C, in opposite directions.
- id: physics-2/electrostatics-and-electric-fields/example/two-threads-that-point-at-a-corner
  title: Two threads that point at a corner
  q: One straight thread lies on the x axis from x = 5.0 cm to x = 20 cm and carries +2.0 nC, spread evenly. A second one lies on the y axis from y = 5.0 cm to y = 20 cm and carries −1.5 nC, spread evenly. Find the electric field at the origin.
  steps:
  - do: For a thread of length L with its near end at the distance a, on its own line, E = kλ([[1|a]] − [[1|a + L]]) = [[kQ|a(a + L)]].
    because: '[[1|a]] − [[1|a + L]] = [[L|a(a + L)]], and λL is the whole charge Q.'
  - do: The first thread gives [[(8.99 × 10^{9})(2.0 × 10^{−9})|(0.050)(0.20)]] = 1,798 N/C, pointing in the −x direction.
    because: Here a = 0.050 m and a + L = 0.20 m. The thread is positive, so its field points away from it.
  - do: The second thread gives [[(8.99 × 10^{9})(1.5 × 10^{−9})|(0.050)(0.20)]] = 1,349 N/C, pointing in the +y direction.
    because: The distances are the same. This thread is negative, so its field points toward it.
  - do: E = √{1,798² + 1,349²} = 2.2 × 10^{3} N/C.
    because: The two fields are at right angles, so they are the two parts of the total.
  a: "2.2 × 10^{3} N/C, pointing up and to the left, with parts of −1,798 N/C along x and +1,349 N/C along y"
  check: 'The charges are in the ratio 4 to 3 and the distances are equal, so the total is [[5|4]] of the first field: 1.25 × 1,798 = 2,248 N/C.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - -4
        - 0
        - "1st"
      - - 0
        - 0
        - 0
        - 3
        - "2nd"
      - - 0
        - 0
        - -4
        - 3
        - total
      guides:
      - - 1
        - -0.5
        - 4
        - -0.5
      - - 0.5
        - 1
        - 0.5
        - 4
      - - -4
        - 0
        - -4
        - 3
      - - -4
        - 3
        - 0
        - 3
      angle: []
    caption: The threads lie on the axes, where the dashed lines beside the axes mark them, not to scale. The field of the first thread (1st) points to the left, away from it. The field of the second (2nd) points up, toward it.
- id: physics-2/electrostatics-and-electric-fields/example/a-dipole-beside-a-long-thread
  title: A dipole beside a long thread
  q: 'A long thread carries +50 nC on each meter. A dipole made of −1.0 nC and +1.0 nC points straight away from the thread: its negative end is 4.0 cm from the thread, and its positive end 5.0 cm. Find the net force on the dipole. Does the field also twist it?'
  steps:
  - do: The field of the thread is [[2kλ|r]] = [[899|r]], with r in meters and the field in N/C.
    because: "2(8.99 × 10^{9})(50 × 10^{−9}) = 899."
  - do: At the negative end the field is [[899|0.040]] = 2.25 × 10^{4} N/C, so that end is pulled toward the thread with 2.25 × 10^{−5} N.
    because: F = qE, and a negative charge is pushed against the field.
  - do: At the positive end the field is [[899|0.050]] = 1.80 × 10^{4} N/C, so that end is pushed away with 1.80 × 10^{−5} N.
    because: A positive charge is pushed along the field, which points away from the thread.
  - do: The net force is 2.25 × 10^{−5} − 1.80 × 10^{−5} = 4.5 × 10^{−6} N, toward the thread.
    because: The two forces are opposite, and the near one is larger.
  - do: There is no twist.
    because: The dipole points along the field, so θ = 0° and sin 0° = 0.
  a: "4.5 × 10^{−6} N toward the thread, and no torque"
  check: The slope of [[899|r]] has the size [[899|r²]]. At the middle of the dipole, r = 0.045 m, the moment times the slope is (1.0 × 10^{−11})(4.44 × 10^{5}) = 4.4 × 10^{−6} N, close to the answer. The near end and the thread have opposite signs, so the pull wins. Both forces act along the one line through the charges, so nothing turns.
```

## Traps

```quarry-traps
- Leaving nC, µC or cm in a formula that holds k or ε_{0}. The answer comes out wrong by a power of ten.
- Adding the sizes of forces or fields that point in different directions. Add their x parts and their y parts instead.
- Taking the direction of the field for the direction of the force on a negative charge. That force points against the field.
- Using [[kQ|r²]] close to a long or wide object. It holds for point charges, and outside a ball or a round shell whose charge is spread evenly around its center.
- Measuring the angle of the flux from the surface. It is measured from the normal.
- Putting the whole charge into Gauss's law. Only the charge inside the imagined surface counts.
- Reading a total flux of zero as a field of zero.
```

## Quick checks

```quarry-quick
- id: physics-2/electrostatics-and-electric-fields/quick/a-neutral-glass-rod-is-rubbed
  q: A neutral glass rod is rubbed with a neutral silk cloth and ends up with +4.8 nC. What charge does the silk have, and which of the two gained electrons?
  a: The silk has −4.8 nC. It gained the electrons, because the total stays at zero and extra electrons make an object negative.
- id: physics-2/electrostatics-and-electric-fields/quick/two-point-charges-push-each-other
  q: Two point charges push each other with 60 µN. Both charges are doubled, and so is the gap. What is the force now?
  a: "60 µN. The charges multiply the force by 2 × 2 = 4, and the gap divides it by 2² = 4."
- id: physics-2/electrostatics-and-electric-fields/quick/a-charge-of-2-0-nc
  q: A charge of −2.0 nC feels a force of 8.0 µN to the right. What is the electric field at that place?
  a: "4.0 × 10^{3} N/C to the left. The size is 8.0 µN ÷ 2.0 nC, and a negative charge is pushed against the field."
- id: physics-2/electrostatics-and-electric-fields/quick/two-equal-rings-stand-face-to
  q: Two equal rings stand face to face on one axis. Each carries the same positive charge, spread evenly. What is the field on the axis, halfway between them?
  a: Zero. Each ring pushes away from itself along the axis, and at the halfway point the two fields are equal and opposite.
- id: physics-2/electrostatics-and-electric-fields/quick/a-dipole-lies-straight-across-a
  q: A dipole lies straight across a uniform field and is let go. Which way does it turn at first, and does its potential energy rise or fall?
  a: It turns toward the direction of the field, and its potential energy falls from 0 toward −pE.
- id: physics-2/electrostatics-and-electric-fields/quick/a-closed-surface-holds-one-point
  q: A closed surface holds one point charge of +6 nC and one of −6 nC, a little way apart, and nothing else. What is the total flux out of it? Is the field on it zero?
  a: 'The total flux is 0, because the net charge inside is 0. The field is not zero: some of it comes out near the positive charge and goes back in near the negative one.'
- id: physics-2/electrostatics-and-electric-fields/quick/beside-a-long-charged-thread-the
  q: Beside a long charged thread the field is 900 N/C at a distance of 2 cm. What is it at 6 cm, if both places are far from the ends?
  a: "300 N/C. The field of a long line falls as [[1|r]], so three times the distance leaves one third."
- id: physics-2/electrostatics-and-electric-fields/quick/a-metal-block-carries-1-nc
  q: A metal block carries +1 nC. In a closed hole inside it hangs a bead with +5 nC that touches nothing. How much charge is on the wall of the hole, and how much on the outside of the block?
  a: −5 nC on the wall, to cancel the bead, and +6 nC on the outside, because the two must add up to the block's own +1 nC.
```
