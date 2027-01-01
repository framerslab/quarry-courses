---
id: df8eb1b7-68e8-57ad-8781-5c97e92f0b4b
slug: units-and-dimensional-analysis
title: Units and dimensional analysis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Units and dimensional analysis

## In plain words

A measurement is a number and a unit together. The number 5 tells you nothing until you know whether it means 5 meters or 5 miles. Science shares one set of units, the **SI units**. This course starts from three of them: the meter (m) for length, the kilogram (kg) for mass and the second (s) for time. Describing motion takes only the meter and the second. You can change the unit and keep the thing measured, the way 2 dollars and 200 cents are one amount of money. What does not change is the kind of thing. A length may be in meters, inches or miles, but it is never a time. That kind is called its **dimension**, written L for length, M for mass and T for time. A speed is a length divided by a time, L/T.

## Picture

```quarry-visual
kind: conversion_tiles
params:
  values:
  - "0.054 kg"
  - "54 g"
  - "54,000 mg"
  factor: "1,000"
caption: 'One mass in three units: 0.054 kg, 54 g and 54,000 mg. Each step to a unit 1,000 times smaller needs a number 1,000 times larger.'
```

![Three equal masses written with different units](./assets/diagrams/units-and-dimensional-analysis-picture-1.svg)

## Why it works

Multiplying by 1 changes nothing. Since 1 km is 1,000 m, the fraction [[1,000 m|1 km]] is a length divided by itself, so it equals 1, and multiplying by it changes the unit without changing the quantity. Checking a formula rests on a different fact. An equation says that two quantities are the same quantity, and a length is never a time. If the two sides are of different kinds, the equation is false whatever numbers go in. The test works one way only: a pure number such as [[1|2]] has no dimension, so a formula with a missing [[1|2]] passes too.

## The rule

To change a unit, multiply by a fraction whose top and bottom are equal, placed so that the old unit cancels. A squared or cubed unit raises the conversion factor to the same power. In a true equation the two sides, and all terms that are added or subtracted, have the same dimension. Using dimensions to test or build a formula is called **dimensional analysis**.

## How to do it

1. Write the quantity as a fraction with its units: 27 km/h is [[27 km|1 h]].
2. Multiply by a fraction equal to 1 that has the unit you want to lose on the other side of the fraction line.
3. Cancel the units before you touch the numbers, and see that only the units you want are left.
4. For a square or a cube, raise the whole conversion to that power, the number and the unit: (100 cm)³ = 1,000,000 cm³.
5. To test a formula, replace every quantity by its dimension and compare the terms.

## Table

```quarry-table
head:
- Quantity
- SI unit
- Dimension
rows:
- - Length
  - m
  - L
- - Mass
  - kg
  - M
- - Time
  - s
  - T
- - Area
  - m²
  - L²
- - Volume
  - m³
  - L³
- - 'Speed: length covered per time'
  - m/s
  - L/T
- - Acceleration (the third lesson explains it)
  - m/s²
  - L/T²
- - 'Density: mass per volume'
  - kg/m³
  - M/L³
```

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/example
title: A bike's display in SI units
q: The display of a delivery bike reads 27 km/h. What is that in meters per second?
steps:
- do: Write [[27 km|1 h]] × [[1,000 m|1 km]] × [[1 h|3,600 s]].
  because: Each new fraction equals 1. The kilometer and the hour each stand once on the top and once on the bottom.
- do: Cancel km and h. The units left are [[m|s]].
  because: The units come out right, so the fractions are the right way up.
- do: '[[27 × 1,000|3,600]] = [[27,000|3,600]] = 7.5.'
  because: Multiply the tops and divide by the bottom.
a: "7.5 m/s"
check: At 7.5 m each second for 3,600 s the bike covers 7.5 × 3,600 = 27,000 m, which is 27 km in one hour.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Start
      - "27 km/h"
    - - "1 km = 1,000 m"
      - "27,000 m/h"
    - - "1 h = 3,600 s"
      - "7.5 m/s"
  caption: "27 km/h becomes 27,000 m/h, then 7.5 m/s: one unit changes at each step."
```

## The trap

Using the length factor on an area or a volume. 1 m is 100 cm, but 1 m³ is not 100 cm³. A cube one meter on a side measures 100 cm along each of three directions, so it holds 100 × 100 × 100 = 1,000,000 cm³.

## Other ways to see it

```quarry-ways
- label: As money
  text: Changing units is changing coins. Swap a dollar for 100 cents and you hold the same money with a different count. A smaller coin needs a larger count, so 3 meters of rope become 300 centimeters of the same rope.
- label: As canceling
  text: Treat a unit like a factor in a fraction. In [[27 km|1 h]] × [[1 h|3,600 s]] the hour is on the top once and on the bottom once, so it cancels, and kilometers over seconds are left.
```

## Common mistakes

```quarry-counter
- wrong: "1.5 m + 40 cm = 41.5."
  why: The two numbers count different units, so their sum counts nothing.
  right: "40 cm is 0.40 m, and 1.5 m + 0.40 m = 1.90 m."
- wrong: The dimensions match, so the formula is right.
  why: A pure number has no dimension. The area of a circle, πr², and the area of a square of side r, r², both have the dimension L².
  right: A mismatch proves a formula wrong. A match says only that it may be right.
```

## Tips

- From km/h to m/s, divide by 3.6. From m/s to km/h, multiply by 3.6. The number comes from 3,600 ÷ 1,000: an hour has 3,600 seconds, and a kilometer has 1,000 meters.
- Ask first whether the number should grow. A smaller unit needs a larger number.

## Reminders

```quarry-remind
- skill: Powers of ten and scientific notation
  text: 'A power raised to a power multiplies the exponents: 100³ = (10²)³ = 10⁶.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/ladder/rung-1-one-factor
  title: 'Rung 1: one factor'
  q: A roll holds 3.2 m of ribbon. How many centimeters is that?
  steps:
  - do: Write 3.2 m × [[100 cm|1 m]].
    because: "1 m = 100 cm, and the meter must be on the bottom to cancel."
  - do: "3.2 × 100 = 320, with cm left."
    because: The meters cancel.
  a: "320 cm"
  check: 'Go back: 320 ÷ 100 = 3.2 m, the length of the ribbon.'
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/ladder/rung-2-a-squared-unit
  title: 'Rung 2: a squared unit'
  q: A square floor tile covers 900 cm². What is its area in square meters?
  steps:
  - do: Write 900 cm² × [[1 m|100 cm]] × [[1 m|100 cm]].
    because: cm² is cm times cm, so the factor is needed twice.
  - do: '[[900|10,000]] = 0.09, with m² left.'
    because: "100 × 100 = 10,000."
  a: "0.09 m²"
  check: The tile is 30 cm by 30 cm, which is 0.30 m by 0.30 m, and 0.30 × 0.30 = 0.09.
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/ladder/rung-3-a-rate-with-a-volume
  title: 'Rung 3: a rate with a volume'
  q: A garden pump is sold as moving 54 liters of water a minute. One liter is 1,000 cm³. What is the rate in cubic meters per second?
  steps:
  - do: One liter is 1,000 cm³ × [[1 m³|1,000,000 cm³]] = 0.001 m³.
    because: (100 cm)³ = 1,000,000 cm³ is one cubic meter.
  - do: "54 liters are 54 × 0.001 = 0.054 m³."
    because: Each liter is 0.001 m³.
  - do: '[[0.054 m³|60 s]] = 0.0009 m³/s.'
    because: One minute is 60 s.
  a: "0.0009 m³/s, which is 9 × 10^{−4} m³/s"
  check: 'Go back: 0.0009 m³ is 0.9 liter each second, and 0.9 × 60 = 54 liters each minute.'
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/ladder/rung-4-test-a-half-remembered-formula
  title: 'Rung 4: test a half-remembered formula'
  q: You half remember that the distance d covered at a steady speed v in a time t is either d = vt² or d = vt. Which one can be right?
  steps:
  - do: 'For d = vt²: the left side is L. The right side is [[L|T]] × T² = L × T.'
    because: A speed is L/T, and one T cancels.
  - do: L is not L × T, so d = vt² is false.
    because: A length cannot equal a length times a time.
  - do: 'For d = vt: [[L|T]] × T = L, the same as the left side.'
    because: T cancels and leaves a length.
  a: d = vt can be right; d = vt² cannot
  check: At 3 m/s for 2 s you cover 3 m and then 3 m more, 6 m in all, and vt = 3 × 2 = 6.
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/ladder/rung-5-build-a-formula
  title: 'Rung 5: build a formula'
  q: The speed v of a dropped object as it lands depends on the height h it fell from and on a number g for the pull of gravity, measured in m/s². Suppose v = C g^{a} h^{b}, with C a pure number. Find a and b.
  steps:
  - do: 'Write the dimensions: [[L|T]] on the left, and ([[L|T²]])^{a} × L^{b} on the right.'
    because: g is measured in m/s², which is L/T², and C has no dimension.
  - do: 'Match the powers of T: −1 = −2a, so a = [[1|2]].'
    because: T appears only in v and in g.
  - do: 'Match the powers of L: 1 = a + b, so b = [[1|2]].'
    because: Each side must hold L to the same power.
  a: a = [[1|2]] and b = [[1|2]], so v = C√{gh}
  check: The unit of √{gh} is √{(m/s²) × m} = √{m²/s²} = m/s, a speed. The free-fall lesson finds that C is √{2}.
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/flash/which-three-si-units-measure-length
  q: Which three SI units measure length, mass and time?
  a: The meter (m), the kilogram (kg) and the second (s).
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/flash/how-many-cubic-centimeters-fill-one
  q: How many cubic centimeters fill one cubic meter, and why?
  a: "1,000,000, because 1 m³ = (100 cm)³ and 100³ = 1,000,000."
- id: physics-1/kinematics-and-vectors/units-and-dimensional-analysis/flash/a-formula-passes-the-dimension-check
  q: A formula passes the dimension check. What can be wrong with it all the same?
  a: A pure number in it, such as a missing [[1|2]], since pure numbers have no dimension.
```
