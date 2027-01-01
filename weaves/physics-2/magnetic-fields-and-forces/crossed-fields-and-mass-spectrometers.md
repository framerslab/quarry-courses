---
id: ca2b39d0-d795-5cd4-b2e3-9f81fb423805
slug: crossed-fields-and-mass-spectrometers
title: Crossed fields and mass spectrometers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Crossed fields and mass spectrometers

## In plain words

A beam of **ions**, atoms with a charge, flies toward a narrow slit, and only those near one speed get through. Two fields in front of the slit do the sorting. The electric push is the same at every speed. The magnetic push grows with the speed and points the other way. A slow ion feels mostly the electric push and bends one way. A fast one feels mostly the magnetic push and bends the other way. At one speed in between, the pushes cancel and nothing bends. This is a **velocity selector**. Behind the slit the ions enter a second magnetic field. At one speed and one charge, the heavier ones swing around in wider half circles. That is how a **mass spectrometer** sorts atoms by mass.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 4
    - 0
    - v
  - - 0
    - 0
    - 0
    - 3
    - F₁
  - - 0
    - 0
    - 0
    - -3
    - F₂
  guides: []
  angle: []
caption: A positive ion in a velocity selector. The magnetic field points into the page and the electric field points down. At the right speed the magnetic push F_{1} = qvB and the electric push F_{2} = qE are equally strong, and the ion flies straight on.
```

![v from (0, 0) to (4, 0). F₁ from (0, 0) to (0, 3). F₂ from (0, 0) to (0, −3).](./assets/diagrams/crossed-fields-and-mass-spectrometers-picture-1.svg)

## Why it works

Both pushes act across the path, so an ion flies straight on only if they cancel: qE = qvB. The charge drops out, and v = [[E|B]]. For a negative charge both pushes turn around together, so the balance holds for it too. Behind the slit the electric field is gone, and only the second magnetic field, B_{2}, acts. All the ions now have the same speed, so the radius [[mv|qB_{2}]] differs only through m and q. After half a circle an ion lands a distance 2r from the slit. Ions with the same charge land farther away the heavier they are.

## The rule

Let E, B and the path be at right angles to each other, with the two pushes opposite. Then an ion goes straight through at the speed v = [[E|B]], whatever its mass and its charge. In the formulas that follow, q is the size of the charge. Behind the slit lies a field B_{2} at right angles to the path. There an ion lands at the distance d = 2r = [[2mv|qB_{2}]] from the slit. Two ions of equal charge whose masses differ by Δm land Δd = [[2v Δm|qB_{2}]] apart. The masses of atoms are given in atomic mass units: 1 u = 1.66 × 10^{−27} kg.

## How to do it

1. Find the speed that the selector lets through: v = [[E|B]], with the fields inside the selector.
2. Change the mass from u to kilograms.
3. Find the radius behind the slit: r = [[mv|qB_{2}]], with the second field.
4. Double it to get the landing distance d.
5. If a voltage sets the speed instead of a selector, start from [[1|2]]mv² = qΔV, with the sizes of the charge and of the voltage. Ions of equal charge and different mass then have different speeds.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/example
title: Two kinds of magnesium
q: Some magnesium atoms have the mass 23.985 u and others 25.983 u. Ions of both, each with the charge +1.60 × 10^{−19} C, fly through a selector with E = 4.5 × 10^{4} N/C and B = 0.30 T, and then into a field B_{2} = 0.50 T. How far from the slit does each kind land? Use 1 u = 1.6605 × 10^{−27} kg.
steps:
- do: v = [[E|B]] = [[4.5 × 10^{4}|0.30]] = 1.5 × 10^{5} m/s.
  because: Only at this speed do the two pushes cancel.
- do: The masses are 23.985 u ≈ 3.983 × 10^{−26} kg and 25.983 u ≈ 4.314 × 10^{−26} kg.
  because: The formula for the radius needs kilograms.
- do: 'Lighter: d = [[2(3.983 × 10^{−26})(1.5 × 10^{5})|(1.60 × 10^{−19})(0.50)]] ≈ 0.1494 m.'
  because: The landing distance is twice the radius [[mv|qB_{2}]].
- do: 'Heavier: d = [[2(4.314 × 10^{−26})(1.5 × 10^{5})|(1.60 × 10^{−19})(0.50)]] ≈ 0.1618 m.'
  because: Only the mass has changed.
a: about 14.94 cm and 16.18 cm, so the two kinds land about 1.24 cm apart
check: 'At one speed and one charge the distances stand in the ratio of the masses: 0.1618 ÷ 0.1494 ≈ 1.083, and 25.983 ÷ 23.985 ≈ 1.083. By the rule for the gap, Δm = 1.998 u ≈ 3.318 × 10^{−27} kg gives Δd = [[2(1.5 × 10^{5})(3.318 × 10^{−27})|(1.60 × 10^{−19})(0.50)]] ≈ 0.0124 m.'
```

## The trap

Mixing up the two magnetic fields. The speed comes from E and B inside the selector. The radius comes from B_{2} behind the slit. If a problem gives two fields, write next to each number where it acts before you put it into a formula.

## Other ways to see it

```quarry-ways
- label: As two lines that cross
  text: Plot both pushes against the speed. The electric push is a level line. The magnetic push is a line that climbs from zero. They cross once, and the speed at the crossing is the one that goes straight through.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Push on an ion with charge e
        data:
          values:
          - v: 0
            F: 7.2
            push: electric
          - v: 3
            F: 7.2
            push: electric
          - v: 0
            F: 0
            push: magnetic
          - v: 1.5
            F: 7.2
            push: magnetic
          - v: 3
            F: 14.4
            push: magnetic
        mark: line
        encoding:
          x:
            field: v
            type: quantitative
            title: Speed (10⁵ m/s)
          "y":
            field: F
            type: quantitative
            title: Push (10⁻¹⁵ N)
          color:
            field: push
            type: nominal
    caption: For the charge 1.60 × 10⁻¹⁹ C, E = 45,000 N/C and B = 0.30 T the lines cross at 1.5 × 10⁵ m/s. There both pushes are 7.2 × 10⁻¹⁵ N.
- label: Why the charge and the mass do not matter
  text: An ion with twice the charge is pushed twice as hard by both fields, so the balance stays. A heavier ion takes longer to bend, but when the pushes cancel there is nothing to bend it. So the selector picks a speed, not a kind of ion.
```

## Common mistakes

```quarry-counter
- wrong: Behind the slit every ion has exactly the speed [[E|B]].
  why: An ion that is a little too slow or too fast bends only a little, and every slit has some width.
  right: A narrow slit passes a small range of speeds around [[E|B]]. A narrower slit passes a smaller range.
- wrong: An ion that flies straight through crossed fields feels no force from either.
  why: Both fields push on it. The pushes are equal in size and opposite in direction.
  right: The net force is zero. Switch one field off, and the ion bends at once.
```

## Tips

- Slower than [[E|B]] bends the way of the electric push, faster bends the way of the magnetic push.
- Check the units of [[E|B]]: N/C divided by N·s/(C·m) is m/s, a speed.

## Reminders

```quarry-remind
- skill: Lorentz force and orbits
  text: At right angles to a uniform field a charge goes around a circle of radius r = [[mv|qB]].
- skill: Electric fields
  text: The electric push on a charge q is qE. A positive charge is pushed along E, a negative one against it.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/ladder/rung-1-set-the-selector
  title: 'Rung 1: set the selector'
  q: A selector has an electric field of 2.4 × 10^{4} N/C. Which magnetic field lets ions through at 6.0 × 10^{4} m/s?
  steps:
  - do: 'Solve v = [[E|B]] for the field: B = [[E|v]].'
    because: The wanted speed and E are known.
  - do: B = [[2.4 × 10^{4}|6.0 × 10^{4}]] = 0.40 T.
    because: The powers of ten cancel.
  a: "0.40 T"
  check: For each coulomb the electric push is 2.4 × 10^{4} N and the magnetic one is 6.0 × 10^{4} × 0.40 = 2.4 × 10^{4} N.
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/ladder/rung-2-an-ion-that-is-too-slow
  title: 'Rung 2: an ion that is too slow'
  q: A selector has an electric field of 2.4 × 10^{4} N/C that points down and a magnetic field of 0.40 T that points into the page. Ions go straight through at 6.0 × 10^{4} m/s. A positive ion comes in from the left at 3.0 × 10^{4} m/s. Compare the two pushes. Which way does the ion bend?
  steps:
  - do: The magnetic push is half of the electric push.
    because: qvB grows with the speed, and this ion has half of the balanced speed 6.0 × 10^{4} m/s. The electric push qE does not depend on the speed.
  - do: The magnetic push points up and the electric push points down.
    because: Fingers right, curl into the page, thumb up. A positive ion is pushed along E.
  - do: The ion bends down.
    because: The electric push is the larger one.
  a: The electric push is twice the magnetic one, and the ion bends down.
  check: For each coulomb the electric push is 2.4 × 10^{4} N down and the magnetic one is 3.0 × 10^{4} × 0.40 = 1.2 × 10^{4} N up, half as much. At 9.0 × 10^{4} m/s the magnetic push would be 3.6 × 10^{4} N, and the ion would bend up.
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/ladder/rung-3-weigh-an-unknown-ion
  title: 'Rung 3: weigh an unknown ion'
  q: Ions with the charge +1.60 × 10^{−19} C leave a selector at 1.2 × 10^{5} m/s and enter a field of 0.60 T. They land 22 cm from the slit. What is their mass in atomic mass units?
  steps:
  - do: 'Solve d = [[2mv|qB_{2}]] for the mass: m = [[qB_{2}d|2v]].'
    because: Everything else in the formula is known.
  - do: m = [[(1.60 × 10^{−19})(0.60)(0.22)|2(1.2 × 10^{5})]] = 8.8 × 10^{−26} kg.
    because: The distance goes in as 0.22 m.
  - do: m = [[8.8 × 10^{−26}|1.66 × 10^{−27}]] ≈ 53 u.
    because: One atomic mass unit is 1.66 × 10^{−27} kg.
  a: about 53 u
  check: 'Radius: [[(8.8 × 10^{−26})(1.2 × 10^{5})|(1.60 × 10^{−19})(0.60)]] = 0.11 m, and twice that is 0.22 m.'
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/ladder/rung-4-one-voltage-in-place-of-one-speed
  title: 'Rung 4: one voltage in place of one speed'
  q: The two kinds of magnesium ion from the worked example have the masses 3.983 × 10^{−26} kg and 4.314 × 10^{−26} kg and the charge +1.60 × 10^{−19} C. They start from rest and are sped up by the same voltage, 2,000 V. Then they enter a field of 0.40 T at right angles. Which radius does each have, and how far apart do they land after half a circle?
  steps:
  - do: From [[1|2]]mv² = qΔV and r = [[mv|qB]] follows r = [[1|B]]√{[[2mΔV|q]]}.
    because: The first gives v = √{[[2qΔV|m]]}. Put it into the second and draw everything under the root.
  - do: 'Lighter: r = [[1|0.40]]√{[[2(3.983 × 10^{−26})(2,000)|1.60 × 10^{−19}]]} ≈ 0.0789 m.'
    because: The mass is that of the 23.985 u ion.
  - do: 'Heavier: r = [[1|0.40]]√{[[2(4.314 × 10^{−26})(2,000)|1.60 × 10^{−19}]]} ≈ 0.0821 m.'
    because: The mass is that of the 25.983 u ion.
  - do: They land 2(0.0821 − 0.0789) = 0.0064 m apart.
    because: Each lands two radii from the slit.
  a: "7.89 cm and 8.21 cm\nabout 6.4 mm apart"
  check: 'In two steps the lighter ion has v = √{[[2qΔV|m]]} ≈ 1.268 × 10^{5} m/s, and [[mv|qB]] ≈ 0.0789 m. The radius grows with the square root of the mass: √{25.983 ÷ 23.985} ≈ 1.041, and 0.0821 ÷ 0.0789 ≈ 1.041. At one shared speed the ratio would be 1.083. Here the heavier ion is also slower, and that narrows the gap.'
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/ladder/rung-5-charge-over-mass
  title: 'Rung 5: charge over mass'
  q: A beam of unknown particles goes straight through crossed fields of 1.2 × 10^{4} N/C and 1.0 mT. With the electric field switched off, the same magnetic field bends the beam into a circle of radius 6.8 cm. Find the size of a particle's charge divided by its mass. Could the particles be electrons?
  steps:
  - do: v = [[E|B]] = [[1.2 × 10^{4}|1.0 × 10^{−3}]] = 1.2 × 10^{7} m/s.
    because: The beam went straight, so the pushes were equal.
  - do: '[[q|m]] = [[v|Br]] = [[1.2 × 10^{7}|(1.0 × 10^{−3})(0.068)]] ≈ 1.76 × 10^{11} C/kg.'
    because: Solve r = [[mv|qB]] for the charge over the mass, with q the size of the charge.
  - do: For an electron, [[1.60 × 10^{−19}|9.11 × 10^{−31}]] ≈ 1.76 × 10^{11} C/kg.
    because: Divide its known charge by its known mass and compare.
  a: about 1.76 × 10^{11} C/kg, the value for electrons
  check: 'Forward: [[1.2 × 10^{7}|(1.76 × 10^{11})(1.0 × 10^{−3})]] ≈ 0.068 m, the radius. A proton would give [[1.60 × 10^{−19}|1.67 × 10^{−27}]] ≈ 9.6 × 10^{7} C/kg, almost two thousand times less. The sign of the charge shows in the way the beam bends.'
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/flash/crossed-fields-of-9-000-n
  q: 'Crossed fields of 9,000 N/C and 0.15 T: which speed goes straight through?'
  a: "6.0 × 10^{4} m/s, because 9,000 ÷ 0.15 = 60,000."
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/flash/why-does-a-velocity-selector-work
  q: Why does a velocity selector work for negative ions as well?
  a: Both pushes turn around together, so they cancel at the same speed.
- id: physics-2/magnetic-fields-and-forces/crossed-fields-and-mass-spectrometers/flash/two-ions-leave-a-selector-one
  q: Two ions leave a selector. One has 10% more mass, and the charges are equal. How do their landing distances compare?
  a: The heavier one lands 10% farther from the slit, because d = [[2mv|qB_{2}]].
```
