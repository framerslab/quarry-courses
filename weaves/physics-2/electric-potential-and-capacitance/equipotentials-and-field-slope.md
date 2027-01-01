---
id: "38947538-19e7-5936-8fa7-99a5048883e3"
slug: equipotentials-and-field-slope
title: Equipotentials and field slope
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Equipotentials and field slope

## In plain words

On a hiking map, lines join the places of equal height. A map of potential has such lines too, and in space they are surfaces. On an **equipotential surface** the potential is the same at each point. Take two wide, flat metal plates 4 cm apart, one at 100 V and one at 0 V. Between them the equipotential surfaces are flat sheets, and the potential falls by 25 V for each centimeter. The electric field is the steepness of that fall: 25 V for each centimeter, or 2,500 V/m. It points straight downhill, from higher potential to lower, and it crosses each equipotential surface at a right angle. Where the surfaces for equal steps lie close together, the field is strong.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 8
    - 5
    - 8
    - 1
    - E
  - - 8
    - 5
    - 2
    - 5
    - step
  guides:
  - - 1
    - 8
    - 12
    - 8
  - - 1
    - 5
    - 12
    - 5
  - - 1
    - 2
    - 12
    - 2
  angle:
  - - 0
    - 1
    - "90°"
caption: The dashed lines are the surfaces at 75 V, 50 V and 25 V, from the top down, seen edge on. A step along one of them is at a right angle to the field E, so it does not change the potential.
```

![E from (8, 5) to (8, 1). step from (8, 5) to (2, 5). Dashed guides: (1, 8) to (12, 8); (1, 5) to (12, 5); (1, 2) to (12, 2). Angle 90° between E and step.](./assets/diagrams/equipotentials-and-field-slope-picture-1.svg)

## Why it works

Carry a charge q a tiny step dx along x, in a field whose part along x is E_{x}. The field does the work qE_{x} dx, and the potential energy falls by that much: q dV = −qE_{x} dx. Divide by q dx: E_{x} is minus the slope of V along x. Add up the steps instead, and you get the change of potential between two points. So V and E hold the same information, and you can use whichever is quicker to find. Along an equipotential surface dV = 0, so the field has no part along it. It stands at a right angle to the surface.

## The rule

From the field of charges at rest to the potential: V_{B} − V_{A} = −∫_{A}^{B} E · dr, the same along every path. Here E · dr means the part of E along the small step dr, times dr. For a step d along a uniform field, ΔV = −Ed. From the potential to the field: E_{x} = −[[dV|dx]], with y and z held fixed, and E_{y} and E_{z} in the same way. Where there is a field, it crosses the equipotential surface at a right angle and points toward lower potential. A conductor whose charges are at rest is at one potential throughout.

## How to do it

1. To get V from a field you know, add up −E · dr from a place where V is known to your point. Only the part of E along each step counts. For a ball or a point charge that place can be far away, with V = 0. For an endless line or sheet it must be at a finite distance.
2. Go region by region. The potential has no jump at a charged surface, even where the field has one.
3. To get the field from a formula for V, take the slope along each axis with the other coordinates held fixed, and change the sign.
4. On a map of equipotentials, draw the field at right angles to the lines, from higher potential to lower.
5. To estimate the size of the field between two neighboring lines, divide the size of the voltage step by the shortest distance between them.

## Table

```quarry-table
head:
- Where
- Field
- Potential
rows:
- - In a uniform field along +x
  - E_{x} = E_{0}
  - V = V_{0} − E_{0}x, where V_{0} is the value at x = 0
- - Outside a lone metal ball (r ≥ R)
  - '[[kQ|r²]], outward if Q is positive'
  - V = [[kQ|r]], with V = 0 far away
- - Inside a lone metal ball (r < R)
  - "0"
  - V = [[kQ|R]], the value at its surface
- - Between two long metal cylinders on one axis (a < r < b), with λ on each meter of the inner one
  - '[[λ|2πε_{0}r]], outward if λ is positive'
  - V(a) − V(b) = [[λ|2πε_{0}]] ln([[b|a]])
```

## Worked example

```quarry-example
id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/example
title: Field and force from two probe readings
q: A voltage probe is moved across the gap between two wide, flat metal plates, and its reading falls along a straight line. It reads 78 V at 1.0 cm from the left plate and 22 V at 5.0 cm from it. Find the electric field in the gap. Then find the electric force on a speck of dust there that carries five extra electrons.
steps:
- do: The slope of V is [[22 V − 78 V|0.050 m − 0.010 m]] = [[−56 V|0.040 m]] = −1,400 V/m.
  because: A straight line has one slope, so two readings are enough. With the distances in meters the slope comes out in V/m.
- do: E_{x} = −[[dV|dx]] = +1,400 V/m. The field points to the right.
  because: The field is minus the slope of the potential, so it points from higher potential to lower.
- do: The speck has the charge q = −5(1.60 × 10^{−19} C) = −8.00 × 10^{−19} C, so F_{x} = qE_{x} = (−8.00 × 10^{−19} C)(1,400 N/C) = −1.12 × 10^{−15} N.
  because: Extra electrons make the speck negative, so the force points left, against the field and toward higher potential. 1 V/m is the same as 1 N/C.
a: |-
  Field: 1,400 V/m to the right.
  Force: 1.12 × 10^{−15} N to the left.
check: 'Back from the field to the potential: over 0.040 m to the right ΔV = −(1,400 V/m)(0.040 m) = −56 V, and 78 − 56 = 22 V, the second reading. The work to carry the speck over that step comes out the same in two ways: (1.12 × 10^{−15} N)(0.040 m) = 4.48 × 10^{−17} J and (8.00 × 10^{−19} C)(56 V) = 4.48 × 10^{−17} J.'
visual:
  kind: graph
  params:
    fn: line
    m: -14
    c: 92
    xr:
    - 0
    - 6
    yr:
    - 0
    - 100
    marks:
    - slope
    points:
    - - 1
      - 78
      - (1 cm, 78 V)
    - - 5
      - 22
      - (5 cm, 22 V)
  caption: Potential in volts against distance in centimeters. The line falls 14 V for each centimeter, which is 1,400 V for each meter.
```

## The trap

Taking V = 0 inside a lone charged metal ball because E = 0 there. No field means no slope, so the potential does not change from point to point. It keeps the value it has at the surface, which is [[kQ|R]] when V = 0 far away.

## Other ways to see it

```quarry-ways
- label: As position and velocity
  text: Velocity is the slope of a graph of position, and the area under the velocity gives the change of position. Field and potential are such a pair, with a minus sign. The field is minus the slope of V, and the area under the field is −ΔV.
- label: With numbers
  text: A map shows lines for 10 V, 20 V and 30 V. The first two are 1 mm apart, and the next two 4 mm. In the first gap the field is about 10 V ÷ 0.001 m = 10,000 V/m, and in the second about 10 V ÷ 0.004 m = 2,500 V/m.
  visual:
    kind: value_rows
    params:
      headings:
      - Gap
      - Step
      - Field (V/m)
      rows:
      - - "1 mm"
        - "10 V"
        - "10,000"
      - - "4 mm"
        - "10 V"
        - "2,500"
      focus:
      - 1
    caption: The same voltage step across a gap four times as wide means one quarter of the field.
- label: Around a loop
  text: Carry a charge around any closed loop near charges at rest, and the field does no work in all. What it gives on one part of the loop it takes back on another. If it did not, the potential could not have one value at each point.
```

## Common mistakes

```quarry-counter
- wrong: The 10 V surface and the 20 V surface can cross.
  why: At a point where they crossed, the potential would have two values at once.
  right: Surfaces of different potential never meet. For equal steps of potential, they lie closest where the field is strongest.
- wrong: E_{x} = [[dV|dx]], without the minus sign.
  why: Then the field would point uphill, toward higher potential.
  right: E_{x} = −[[dV|dx]]. Check that your arrow points from higher potential to lower.
```

## Tips

- 1 V/m is the same as 1 N/C, because 1 V = 1 J/C = 1 N·m/C.
- Join two metal balls that stand far apart with a long thin wire, and charge flows until both are at one potential. Then [[q_{1}|R_{1}]] = [[q_{2}|R_{2}]], very nearly. The larger ball holds more charge, but the field is stronger at the smaller one. That is a rough picture of why charge crowds at a sharp tip.
- The slopes of V along x, y and z together are called its gradient. Books write the rule for the field in one line as E = −grad V.

## Reminders

```quarry-remind
- skill: Potential energy and voltage
  text: When a charge q moves through ΔV = V_{f} − V_{i}, the field does the work W = −q ΔV.
- skill: Conductors and Faraday cages
  text: There is no field inside a metal whose charges are at rest, so all of the metal is at one potential.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/ladder/1
  title: 'Rung 1: from a formula to the field'
  q: 'In one region the potential depends on x alone: V = 30x² − 120x, in volts with x in meters. Find a formula for E_{x}, its value at x = 3.0 m, and the x at which it is zero.'
  steps:
  - do: E_{x} = −[[d|dx]](30x² − 120x) = −(60x − 120) = 120 − 60x, in V/m.
    because: The power rule gives the slope of V(x), and the minus sign gives the downhill electric field.
  - do: At x = 3.0 m, E_{x} = 120 − 180 = −60 V/m.
    because: Put 3.0 in for x. V does not change along y or z, so this is the whole field. The minus sign means that it points toward smaller x.
  - do: E_{x} = 0 where 120 = 60x, at x = 2.0 m.
    because: The field is zero where the slope of V is zero.
  a: |-
    E_{x} = 120 − 60x, in V/m.
    At x = 3.0 m: −60 V/m, toward smaller x.
    Zero at x = 2.0 m.
  check: V is −120 V at x = 2.0 m and −90 V at x = 3.0 m. It rises by 30 V in that meter, the average of the slopes 0 and +60 V/m at the two ends, so the field there points back toward x = 2.0 m.
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/ladder/2
  title: 'Rung 2: in and around a metal ball'
  q: A lone metal ball of radius 0.20 m carries +4.0 nC. Take V = 0 far away and k = 9.0 × 10^{9} N·m²/C². Find the potential 0.40 m from its center, at its surface and 0.050 m from its center.
  steps:
  - do: Outside, V = −∫_{∞}^{r} [[kQ|s²]] ds = [[kQ|r]]. At 0.40 m that is [[(9.0 × 10^{9})(4.0 × 10^{−9})|0.40]] = 90 V, and at the surface [[(9.0 × 10^{9})(4.0 × 10^{−9})|0.20]] = 180 V.
    because: Outside a lone metal ball the field is that of a point charge at its center. An antiderivative of [[1|s²]] is −[[1|s]].
  - do: At 0.050 m from the center V is 180 V too.
    because: Inside the metal the field is 0, so the potential does not change on the way in from the surface.
  a: |-
    At 0.40 m: 90 V.
    At the surface: 180 V.
    At 0.050 m from the center: 180 V.
  check: Outside, [[kQ|r]] is the field [[kQ|r²]] times the distance r. At the surface that is (900 V/m)(0.20 m) = 180 V, and at 0.40 m it is (225 V/m)(0.40 m) = 90 V. Inside, no field means no change, so V is 180 V there too. At the surface V has no jump, though the field jumps from 0 to 900 V/m.
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/ladder/3
  title: 'Rung 3: work along a winding path'
  q: You move a charge of +4.0 µC along a winding path, from rest on a surface at 15 V to rest on a surface at 60 V. Only you and the electric field do work on it. How much work do you do?
  steps:
  - do: ΔV = 60 − 15 = +45 V.
    because: Only the two ends count, and not the length or the shape of the path.
  - do: Your work is W = ΔU = q ΔV = (4.0 × 10^{−6} C)(45 V) = 1.8 × 10^{−4} J.
    because: The charge is at rest at both ends, so all your work goes into its potential energy. A positive charge has to be pushed up to a higher potential.
  a: "1.8 × 10^{−4} J, which is 0.18 mJ"
  check: In three steps of 15 V, each takes (4.0 µC)(15 V) = 60 µJ, and 3 × 60 = 180 µJ = 0.18 mJ. The field does −0.18 mJ over the same path, so the sum is 0, as it must be from rest to rest.
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/ladder/4
  title: 'Rung 4: the field of a ring from its potential'
  q: A thin ring of radius R carries the charge Q, spread evenly. Find the potential on its axis at the distance x from its center, with V = 0 far away. Then find the field there.
  steps:
  - do: V = [[kQ|√{x² + R²}]].
    because: Every piece of the ring is √{x² + R²} from the point. So each piece dq adds [[k dq|√{x² + R²}]], and adding them puts Q in place of dq. There are no arrows to combine.
  - do: E_{x} = −[[dV|dx]] = [[kQx|(x² + R²)^{3/2}]].
    because: 'Call u = x² + R². The slope of u^{−1/2} along u is −[[1|2]]u^{−3/2}, and the slope of u along x is 2x. The chain rule multiplies them: −x(x² + R²)^{−3/2}.'
  - do: The field points along the axis, away from the ring when Q is positive.
    because: The ring looks the same from every side of its axis, so the field there cannot lean to one side.
  a: |-
    V = [[kQ|√{x² + R²}]]
    E_{x} = [[kQx|(x² + R²)^{3/2}]], along the axis
  check: Adding up arrows in the last unit gave the same field. Far from the ring x is much larger than R, so V comes close to [[kQ|x]] and E_{x} to [[kQ|x²]], as for a point charge.
```

## Flash cards

```quarry-flash
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/flash/1
  q: At what angle do field lines cross an equipotential surface, and which way do they point?
  a: At a right angle, toward lower potential.
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/flash/2
  q: An isolated steel ball holds a charge at rest. One lead of a voltmeter touches its surface. The other goes down a narrow hole that ends at the center, and touches the metal there. What does the meter read, and why?
  a: "0 V. There is no field inside the metal, so the potential is the same at the center as at the surface. The reading says that the two are equal, not that they are zero."
- id: physics-2/electric-potential-and-capacitance/equipotentials-and-field-slope/flash/3
  q: How do you get E_{x} from a formula V(x, y, z)?
  a: 'E_{x} = −[[dV|dx]]: take the slope along x with y and z held fixed, and change the sign.'
```
