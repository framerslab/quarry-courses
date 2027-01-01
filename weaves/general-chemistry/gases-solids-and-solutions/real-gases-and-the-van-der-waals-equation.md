---
id: aeb0358c-220b-51e5-9edb-8c3e99a4e84a
slug: real-gases-and-the-van-der-waals-equation
title: Real gases and the van der Waals equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Real gases and the van der Waals equation

## In plain words

At room temperature carbon dioxide can be squeezed into a liquid. Points that never attract each other could not do that, so real molecules must differ from the ideal picture, and they do so in two ways. They attract each other, which holds the gas together and makes its pressure lower than PV = nRT says. They also take up room, which leaves less space to fly in and makes the pressure higher. In a thin, warm gas neither effect matters much. In a crowded or cold gas both do, and they pull in opposite directions. The **compressibility factor**, Z = [[PV|nRT]], keeps the score. It is 1 for an ideal gas, below 1 where attraction wins, and above 1 where size wins.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - P: 0
        Z: 1
      - P: 25
        Z: 0.958
      - P: 50
        Z: 0.919
      - P: 75
        Z: 0.883
      - P: 100
        Z: 0.854
      - P: 150
        Z: 0.823
      - P: 200
        Z: 0.83
      - P: 250
        Z: 0.866
      - P: 300
        Z: 0.92
      - P: 350
        Z: 0.983
      - P: 400
        Z: 1.051
      - P: 450
        Z: 1.121
      - P: 500
        Z: 1.193
    encoding:
      x:
        field: P
        type: quantitative
        title: Pressure (atm)
        scale:
          domain:
          - 0
          - 500
      "y":
        field: Z
        type: quantitative
        title: Z = PV/nRT
        scale:
          domain:
          - 0.7
          - 1.5
    layer:
    - mark: line
      data:
        values:
        - P: 0
          Z: 1
        - P: 25
          Z: 0.958
        - P: 50
          Z: 0.919
        - P: 75
          Z: 0.883
        - P: 100
          Z: 0.854
        - P: 150
          Z: 0.823
        - P: 200
          Z: 0.83
        - P: 250
          Z: 0.866
        - P: 300
          Z: 0.92
        - P: 350
          Z: 0.983
        - P: 400
          Z: 1.051
        - P: 450
          Z: 1.121
        - P: 500
          Z: 1.193
    - mark: line
      data:
        values:
        - P: 0
          Z: 1
        - P: 25
          Z: 0.997
        - P: 50
          Z: 0.997
        - P: 75
          Z: 1
        - P: 100
          Z: 1.006
        - P: 150
          Z: 1.027
        - P: 200
          Z: 1.059
        - P: 250
          Z: 1.099
        - P: 300
          Z: 1.147
        - P: 350
          Z: 1.199
        - P: 400
          Z: 1.255
        - P: 450
          Z: 1.312
        - P: 500
          Z: 1.372
    - mark: line
      data:
        values:
        - P: 0
          Z: 1
        - P: 500
          Z: 1
    - mark: text
      data:
        values:
        - P: 330
          Z: 1.25
          label: nitrogen
        - P: 400
          Z: 0.85
          label: methane
        - P: 60
          Z: 1.03
          label: ideal gas
      encoding:
        text:
          field: label
caption: Z for one mole of each gas at 300 K, from measured volumes. Methane dips to 0.82 near 150 atm, where attraction wins, then climbs past 1 as crowding takes over. Nitrogen attracts weakly and hardly dips.
```

![Z = PV/nRT by Pressure (atm). Solid line: from 1 at 0 down to 0.823 at 150 and up to 1.193 at 500. Dashed line: from 1 at 0 level to 0.997 at 50 and up to 1.372 at 500. Dotted line: 1 at 0 and 1 at 500. Marked: nitrogen, methane and ideal gas.](./assets/diagrams/real-gases-and-the-van-der-waals-equation-picture-1.svg)

## Why it works

Correct the law one step at a time. The molecules shut off some of the space, nb for n moles, so the room they move in is V − nb and the pressure becomes [[nRT|V − nb]]. Next, a molecule about to strike the wall is pulled back by the molecules behind it. The number about to strike grows with [[n|V]], the amount in each liter, and so does the number pulling. The loss of pressure therefore grows as the square, a[[n²|V²]]. Subtract it. The constants a and b are found for each gas from measurements. A gas with strong intermolecular forces has a large a.

## The rule

The **van der Waals equation** is (P + a[[n²|V²]])(V − nb) = nRT, which is the same as P = [[nRT|V − nb]] − a[[n²|V²]]. The constant a, in L²·atm/mol², measures attraction. The constant b, in L/mol, measures the room that the molecules shut off to one another. With a = 0 and b = 0 it is the ideal gas law again.

## How to do it

1. Decide whether you need it. For nitrogen, oxygen or carbon dioxide near 1 atm and 25 °C, PV = nRT is good to within 1 percent.
2. To see which effect wins, compute Z = [[PV|nRT]] from measured values. Below 1 it is attraction, above 1 it is size.
3. To predict a pressure, find V − nb first (V has to be larger than nb, or the equation means nothing), then [[nRT|V − nb]].
4. Subtract a[[n²|V²]].
5. Work out the ideal pressure too, and see how large the correction is.

## Table

```quarry-table
head:
- Gas
- a (L²·atm/mol²)
- b (L/mol)
rows:
- - Nitrogen, N₂
  - "1.35"
  - "0.0386"
- - Methane, CH₄
  - "2.27"
  - "0.0431"
- - Carbon dioxide, CO₂
  - "3.61"
  - "0.0428"
- - Water, H₂O
  - "5.46"
  - "0.0305"
```

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/example
title: A mole of carbon dioxide in half a liter
q: A 0.500 L steel vessel holds 1.00 mol of carbon dioxide at 320. K. Find the pressure from the ideal gas law and from the van der Waals equation, with a = 3.61 L²·atm/mol² and b = 0.0428 L/mol.
steps:
- do: 'Ideal: P = [[(1.00)(0.08206)(320.)|0.500]] = [[26.26|0.500]] = 52.5 atm.'
  because: This is the value to correct.
- do: V − nb = 0.500 − 0.0428 = 0.4572 L, and [[26.26|0.4572]] = 57.4 atm.
  because: Less room to move means more hits, so size alone raises the pressure.
- do: a[[n²|V²]] = 3.61 × [[1.00²|0.500²]] = 14.4 atm.
  because: This is what attraction takes away.
- do: P = 57.4 − 14.4 = 43.0 atm.
  because: Attraction wins here, so the result is below the ideal value.
a: |-
  Ideal gas law: 52.5 atm
  van der Waals equation: 43.0 atm
check: The reference tables of NIST, the United States standards institute, give 42.5 atm for this volume and temperature. The ideal value is 24 percent too high, the corrected one about 1 percent.
```

## The trap

Mixing up the two corrections. Attraction lowers the pressure, so when you solve for P its term is subtracted. Crowding raises the pressure, so nb is subtracted from V, which makes [[nRT|V − nb]] larger.

## Other ways to see it

```quarry-ways
- label: As a dance floor
  text: On a nearly empty floor it does not matter how wide the dancers are or who likes whom. As the floor fills, friends drift together and the crowd draws in from the walls. When it is packed, there is no room left to draw in, and the width of the dancers is all that counts.
- label: As a gap between two volumes
  text: At 300 K and 100 atm the ideal law gives a mole of gas 0.246 L. Methane is found to fill 0.210 L, because its molecules pull together. At 500 atm the law gives 0.0492 L and methane fills 0.0587 L, because the molecules cannot be pushed much closer.
```

## Common mistakes

```quarry-counter
- wrong: A real gas always presses less than the ideal law predicts.
  why: That is true only while attraction wins. At a high enough pressure the size of the molecules wins.
  right: Nitrogen at 300 K and 500 atm has Z = 1.37.
- wrong: Z = 1 proves that a gas is ideal.
  why: The two effects can cancel. Methane at 300 K has Z = 1 near 360 atm, where both effects are large.
  right: A gas is close to ideal when Z stays near 1 as the pressure changes.
```

## Tips

- a is for attraction, b is for bulk.
- Tables of a and b differ in the last digits, because the constants can be fitted in more than one way. The values here come from each gas's critical point, which the next lesson explains. Use the values that your problem gives.

## Reminders

```quarry-remind
- skill: Intermolecular forces
  text: Every molecule attracts its neighbors by dispersion. Polar ones add dipole-dipole forces, and those with H on N, O or F add hydrogen bonds.
- skill: The ideal gas law
  text: PV = nRT, so one mole at 300 K has PV = 24.62 L·atm.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/ladder/rung-1-rank-by-attraction
  title: 'Rung 1: rank by attraction'
  q: In L²·atm/mol², the constant a is 1.35 for nitrogen, 2.27 for methane, 3.61 for carbon dioxide and 5.46 for water vapor. In thin gases at the same temperature and pressure, which should show the effect of attraction most, and which least?
  steps:
  - do: 'Compare a: 1.35 < 2.27 < 3.61 < 5.46.'
    because: The constant a measures attraction.
  - do: Water shows it most and nitrogen least.
    because: Water molecules form hydrogen bonds. Nitrogen attracts mostly by weak dispersion forces.
  a: Water most, nitrogen least
  check: 'The boiling points at 1 atm agree: water turns liquid at 100 °C, nitrogen only at −196 °C.'
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/ladder/rung-2-compute-z-below-1
  title: 'Rung 2: compute Z below 1'
  q: At 300. K and 200. atm, 1.00 mol of methane fills 0.10212 L. Find Z and say which effect wins.
  steps:
  - do: PV = 200. × 0.10212 = 20.424 L·atm and nRT = 0.08206 × 300. = 24.618 L·atm.
    because: Z compares the measured PV with the ideal one.
  - do: Z = [[20.424|24.618]] = 0.830.
    because: The gas is squeezed into less room than the law gives it.
  a: Z = 0.830. Attraction wins.
  check: The ideal volume is [[24.618|200.]] = 0.12309 L, and [[0.10212|0.12309]] = 0.830.
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/ladder/rung-3-the-same-gas-squeezed-harder
  title: 'Rung 3: the same gas, squeezed harder'
  q: At 300. K and 500. atm, 1.00 mol of methane fills 0.0587 L. Find Z. What has changed since 200 atm, where Z was 0.830?
  steps:
  - do: Z = [[500. × 0.0587|24.62]] = [[29.35|24.62]] = 1.19.
    because: nRT is the same as before, because the temperature is.
  - do: Z has passed from below 1 to above 1.
    because: The molecules are now so close that their own size decides.
  a: Z = 1.19. Size wins now.
  check: The ideal volume is 24.62 ÷ 500. ≈ 0.0492 L, and 0.0587 ÷ 0.0492 = 1.19. In the picture the curve of methane lies above the line Z = 1 at 500 atm.
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/ladder/rung-4-where-the-equation-strains
  title: 'Rung 4: where the equation strains'
  q: At 300. K, 1.00 mol of nitrogen fills 0.0675 L when the pressure is 500. atm. What do the ideal law and the van der Waals equation predict for that volume? Use a = 1.35 and b = 0.0386. Which comes closer?
  steps:
  - do: 'Ideal: [[24.62|0.0675]] = 365 atm.'
    because: nRT is 24.62 L·atm for one mole at 300 K.
  - do: 'Size: [[24.62|0.0675 − 0.0386]] = [[24.62|0.0289]] = 852 atm.'
    because: More than half of the space is shut off.
  - do: 'Attraction: [[1.35|0.0675²]] = 296 atm, so P = 852 − 296 = 556 atm.'
    because: Both corrections are huge, and they pull in opposite directions.
  a: |-
    Ideal: 365 atm
    van der Waals: 556 atm, which is closer to 500
  check: The ideal value is 27 percent too low and the van der Waals value 11 percent too high. The equation points the right way but is not exact in a gas this dense.
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/flash/which-effect-makes-a-real-gas
  q: Which effect makes a real gas press less than an ideal one?
  a: The attraction between its molecules.
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/flash/in-the-van-der-waals-equation
  q: In the van der Waals equation, what does b stand for?
  a: The room that a mole of the molecules shuts off to the others.
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/flash/a-gas-has-z-0-90
  q: A gas has Z = 0.90. Which effect is winning?
  a: Attraction, because Z is below 1.
- id: general-chemistry/gases-solids-and-solutions/real-gases-and-the-van-der-waals-equation/flash/van-der-waals-equation
  q: van der Waals equation
  a: The van der Waals equation is (P + a[[n²|V²]])(V − nb) = nRT, which is the same as P = [[nRT|V − nb]] − a[[n²|V²]].
```
