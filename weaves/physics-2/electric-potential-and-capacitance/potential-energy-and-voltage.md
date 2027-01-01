---
id: "57c54fc8-df64-5f9e-8b02-3ad72aed0a81"
slug: potential-energy-and-voltage
title: Potential energy and voltage
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Potential energy and voltage

## In plain words

Push two like charges together and you store energy. Let go, and you get it back as motion. That stored energy is **electric potential energy**. **Electric potential**, or voltage, is a number for each point in space: the potential energy that each coulomb of charge would have there. Its unit is the volt (V), one joule for each coulomb. Counted from zero far away, the potential 1 cm from a small bead with +1 nC is 900 V, and at 9 cm it is 100 V. Like the height on a map, it has no direction. So with several charges you add plain numbers, with their signs. With only electric forces at work, the potentials at a charge's start and end set the change in its energy of motion.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Potential around a +1 nC bead
    data:
      values:
      - r: 1
        V: 900
    layer:
    - mark: line
      data:
        values:
        - r: 0.95
          V: 947.4
        - r: 1
          V: 900
        - r: 1.1
          V: 818.2
        - r: 1.25
          V: 720
        - r: 1.5
          V: 600
        - r: 1.75
          V: 514.3
        - r: 2
          V: 450
        - r: 2.5
          V: 360
        - r: 3
          V: 300
        - r: 4
          V: 225
        - r: 5
          V: 180
        - r: 6
          V: 150
        - r: 7.5
          V: 120
        - r: 9
          V: 100
    - mark: point
      data:
        values:
        - r: 1
          V: 900
        - r: 9
          V: 100
    - mark: text
      data:
        values:
        - r: 1
          V: 900
          t: "900 V"
        - r: 9
          V: 100
          t: "100 V"
      encoding:
        text:
          field: t
          type: nominal
    encoding:
      x:
        field: r
        type: quantitative
        title: Distance r (cm)
        scale:
          domain:
          - 0
          - 10
      "y":
        field: V
        type: quantitative
        title: Potential V (V)
        scale:
          domain:
          - 0
          - 1000
caption: The potential is 900 V at 1 cm from the bead and 100 V at 9 cm. It falls as 1/r, more slowly than the field, which falls as 1/r².
```

![Potential around a +1 nC bead. Potential V (V) by Distance r (cm). From 947.4 at 0.95 down to 100 at 9. 900 at 1 and 100 at 9. Marked: 900 V and 100 V.](./assets/diagrams/potential-energy-and-voltage-picture-1.svg)

## Why it works

Bring a charge q_{2} from rest far away to rest at the distance r from a fixed charge q_{1}, against the electric force alone. At the distance s the push on it is [[kq_{1}q_{2}|s²]], so the work you do is ∫_{r}^{∞} [[kq_{1}q_{2}|s²]] ds = [[kq_{1}q_{2}|r]]. Moving along an arc around q_{1} takes no work, because the push is at a right angle to the arc. So every path costs the same, and the work is stored as potential energy. Divide it by q_{2}, and [[kq_{1}|r]] is left, a number that belongs to the place and not to q_{2}. Several charges each add their own energy, so their potentials add too.

## The rule

Two point charges a distance r apart have the potential energy U = [[kq_{1}q_{2}|r]], with the signs of the charges put in. U comes close to 0 as they move far apart. The potential at a point is V = [[U|q]], where U is the energy that a charge q has there. Point charges give V = Σ[[kq_{i}|r_{i}]], with their signs and with V = 0 far away. A charge q that moves through ΔV = V_{f} − V_{i} changes its potential energy by ΔU = q ΔV. If only electric forces do work on it, ΔK = −q ΔV. One electron-volt (eV) is the energy of a charge e that crosses 1 V, which is 1.60 × 10^{−19} J. The problems here use k = 9.0 × 10^{9} N·m²/C², which is 8.99 × 10^{9} rounded.

## How to do it

1. Write each charge with its sign. Here the sign goes into the formula. In the formulas for the size of a force or a field it did not.
2. Measure the distance r_{i} from each charge to the point. A distance is always positive.
3. Add the potentials [[kq_{i}|r_{i}]] as plain numbers. There are no parts along x and y.
4. For the energy of a group of charges, add [[kq_{i}q_{j}|r_{ij}]] over all pairs, and count each pair once.
5. For a speed, use [[1|2]]mv_{f}² = [[1|2]]mv_{i}² − q ΔV. If the right side comes out negative at the end or anywhere on the way, the charge does not get there. The formula holds while v is far below the speed of light.

## Table

```quarry-table
head:
- Quantity
- What it is
- For point charges
- Unit
rows:
- - Force F
  - An arrow
  - '[[kq_{1}q_{2}|r²]], with the sizes of the charges'
  - "N"
- - Field E
  - An arrow
  - '[[kq|r²]], with the size of the charge'
  - N/C, the same as V/m
- - Potential energy U
  - A number with a sign
  - '[[kq_{1}q_{2}|r]]'
  - J
- - Potential V
  - A number with a sign
  - '[[kq|r]]'
  - V, the same as J/C
```

## Worked example

```quarry-example
id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/example
title: A proton falls through 500 V
q: A proton (mass 1.67 × 10^{−27} kg, charge +1.60 × 10^{−19} C) starts from rest at a metal plate at +500 V and crosses a vacuum to a plate at 0 V. Find its final kinetic energy in electron-volts and in joules, and its final speed.
steps:
- do: ΔV = V_{f} − V_{i} = 0 − 500 = −500 V, so ΔK = −q ΔV = −(+e)(−500 V) = +500 eV.
  because: Only the electric force does work in the vacuum. The charge is positive and the potential falls, so the proton speeds up.
- do: K = 500 × 1.60 × 10^{−19} J = 8.00 × 10^{−17} J.
  because: It starts from rest, so all of its kinetic energy is ΔK. A speed in m/s needs joules and kilograms.
- do: v = √{[[2K|m]]} = √{[[1.60 × 10^{−16}|1.67 × 10^{−27}]]} = 3.10 × 10^{5} m/s.
  because: Solve K = [[1|2]]mv² for v. This is about a thousandth of the speed of light, so the formula holds.
a: |-
  Kinetic energy: 500 eV, which is 8.00 × 10^{−17} J.
  Speed: 3.10 × 10^{5} m/s.
check: 'Back from the speed, with one more digit: [[1|2]](1.67 × 10^{−27})(3.095 × 10^{5})² = 8.00 × 10^{−17} J, and 8.00 × 10^{−17} ÷ (1.60 × 10^{−19}) = 500 eV. That is 500 J for each coulomb of the charge e, as 500 V says.'
visual:
  kind: stage_tiles
  params:
    stages:
    - - Fall in V
      - "500 V"
    - - Energy gained
      - "500 eV"
    - - Final speed
      - "310 km/s"
  caption: The proton falls through 500 V. That gives it 500 eV of kinetic energy and a speed of 310 km/s.
```

## The trap

Leaving out the sign of a charge in V = Σ[[kq|r]], or looking for the x and y parts of a potential. A potential has a sign but no direction. So each charge goes in with its sign, and there is nothing to split.

## Other ways to see it

```quarry-ways
- label: Numbers add, arrows combine
  text: Halfway between +q and −q, each at the distance r, the two fields point the same way, from plus to minus. They add up to twice the field of one charge. The two potentials are +[[kq|r]] and −[[kq|r]], and they add up to 0.
  visual:
    kind: value_rows
    params:
      headings:
      - Halfway
      - Field
      - Potential
      rows:
      - - From +q
        - E, to −q
        - +V
      - - From −q
        - E, to −q
        - −V
      - - Sum
        - "2E, to −q"
        - "0"
      focus:
      - 3
    caption: Halfway between +q and −q the two fields point the same way and add. The two potentials have opposite signs and cancel.
- label: Which way a charge goes by itself
  text: Let a charge go from rest at a place where the field is not 0, with only the electric force on it. It starts in the direction in which its potential energy qV falls. For a positive charge that is toward lower potential. For an electron q is negative, so qV falls when V rises, and it starts toward higher potential.
- label: You choose where zero is
  text: 'Add 100 V to the potential at every point. Each difference ΔV stays as it was, and so do the field and every motion. That is why people can choose the zero that suits them: far away for point charges, or the ground for the wiring of a house.'
- label: Two levels for a bit
  text: A computer chip uses voltage as a signal. In a chip that runs on 3.3 V, a wire near 0 V stands for one state of a bit and a wire near 3.3 V for the other. The two levels are far enough apart that small disturbances do not turn one into the other.
```

## Common mistakes

```quarry-counter
- wrong: V = 0 at a point, so the field is 0 there too.
  why: Halfway between +q and −q the potential is 0, and the field is strong.
  right: The field depends on how V changes from place to place, not on the value of V at one point.
- wrong: For three charges, add the energy of 1 with 2, and then the energy of 2 with 1 as well.
  why: Those two are one pair, and its energy is there once.
  right: 'Count each pair once: three charges make 3 pairs, and four charges make 6.'
```

## Tips

- A distance never carries a sign. The sign of U or V comes from the charges.
- A particle with the charge +e or −e that crosses 500 V changes its kinetic energy by 500 eV. It gains that much if it is positive and V falls, or negative and V rises. Otherwise it loses it.

## Reminders

```quarry-remind
- skill: Conservative work and energy
  text: The work of the electric force is W = −ΔU = −q ΔV.
- skill: Charge and Coulomb's law
  text: The potential energy of two charges, [[kq_{1}q_{2}|r]], falls as [[1|r]]. The force between them falls as [[1|r²]].
```

## Practice ladder

```quarry-ladder
- id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/ladder/1
  title: 'Rung 1: two charges on a line'
  q: A charge of +4.0 nC sits at x = 0 and a charge of −6.0 nC at x = 0.50 m. Find the potential at x = 0.20 m, with V = 0 far away. Use k = 9.0 × 10^{9} N·m²/C².
  steps:
  - do: The distances are r_{1} = 0.20 m and r_{2} = 0.50 − 0.20 = 0.30 m.
    because: A distance is positive on either side of a charge.
  - do: V = [[(9.0 × 10^{9})(4.0 × 10^{−9})|0.20]] + [[(9.0 × 10^{9})(−6.0 × 10^{−9})|0.30]] = 180 − 180 = 0 V.
    because: Potentials add as numbers, each with the sign of its charge.
  a: "0 V"
  check: 'Leave out k: 4.0 ÷ 0.20 = 20 and 6.0 ÷ 0.30 = 20, so the two terms are equal in size and opposite in sign. The field there is not zero, because both charges push a positive charge to the right.'
- id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/ladder/2
  title: 'Rung 2: the energy of three charges'
  q: 'Three charges sit at the corners of a triangle with sides of 0.30 m: +2.0 µC, +2.0 µC and −3.0 µC. Find the electric potential energy of the group, counted from zero when all three are far apart. Use k = 9.0 × 10^{9} N·m²/C².'
  steps:
  - do: 'The two positive charges: U_{12} = [[(9.0 × 10^{9})(2.0 × 10^{−6})(2.0 × 10^{−6})|0.30]] = +0.12 J.'
    because: 'Like signs make a positive energy: you have to push the two together.'
  - do: 'Each positive charge with the negative one: U_{13} = U_{23} = [[(9.0 × 10^{9})(2.0 × 10^{−6})(−3.0 × 10^{−6})|0.30]] = −0.18 J.'
    because: Unlike signs make a negative energy, and all the sides are equal.
  - do: U = 0.12 − 0.18 − 0.18 = −0.24 J.
    because: Three charges make three pairs, and each counts once.
  a: −0.24 J. To pull all three far apart, from rest to rest, takes 0.24 J of work.
  check: 'Take out the common factor: [[9.0 × 10^{9}|0.30]] = 3.0 × 10^{10}, and (3.0 × 10^{10})(4 − 6 − 6) × 10^{−12} = −0.24 J.'
- id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/ladder/3
  title: 'Rung 3: an electron past three grids'
  q: Three wire grids stand in a row in a vacuum tube, and the potential changes evenly from each grid to the next. The first is at −11 V, the second at +9 V and the third at −6 V. An electron (mass 9.11 × 10^{−31} kg) starts from rest at the first grid, moves straight along the row and passes through the openings. Does it reach the third grid? Find its speed at the second grid, and at the third if it gets there.
  steps:
  - do: Measure each change from the start at −11 V. At the second grid ΔV = 9 − (−11) = +20 V, so K_{2} = −(−e)(20 V) = 20 eV. At the third ΔV = −6 − (−11) = +5 V, so K_{3} = 5 eV.
    because: ΔK = −q ΔV, and the charge of the electron is negative, so K rises when V rises.
  - do: It reaches the third grid.
    because: On the whole way V stays above the −11 V of the start, so K never falls back to 0.
  - do: 'v = √{[[2K|m]]} with K in joules: v_{2} = √{[[2(20)(1.60 × 10^{−19})|9.11 × 10^{−31}]]} = 2.65 × 10^{6} m/s and v_{3} = √{[[2(5)(1.60 × 10^{−19})|9.11 × 10^{−31}]]} = 1.33 × 10^{6} m/s.'
    because: "1 eV = 1.60 × 10^{−19} J. Both speeds are below one hundredth of the speed of light, so the formula holds."
  a: |-
    Yes, it reaches the third grid.
    Speed at the second grid: 2.65 × 10^{6} m/s.
    Speed at the third grid: 1.33 × 10^{6} m/s.
  check: 'From the second grid to the third the potential falls by 15 V, so the electron loses 15 eV, and 20 − 5 = 15. Its energy falls to a quarter, so its speed halves: 2.65 ÷ 2 = 1.325.'
```

## Flash cards

```quarry-flash
- id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/flash/1
  q: What is one volt in joules and coulombs?
  a: 'One joule for each coulomb: 1 V = 1 J/C.'
- id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/flash/2
  q: An electron is let go from rest with only the electric force on it. Does it start toward higher or toward lower potential?
  a: Toward higher potential. Its charge is negative, so its energy qV falls as V rises.
- id: physics-2/electric-potential-and-capacitance/potential-energy-and-voltage/flash/3
  q: How many joules is one electron-volt?
  a: "1.60 × 10^{−19} J, the charge e times 1 V."
```

## More pictures

```quarry-visuals
- kind: explorer
  name: transformations
  params:
    fn: recip
    a: 3
    b: 1
    h: 0
    k: 0
  caption: The curve y = a/x has the shape of V = kq/r. Slide a to change the size and the sign of the charge. Read the right half only, because a distance is positive.
```

![graph](./assets/diagrams/potential-energy-and-voltage-picture-2.svg)
