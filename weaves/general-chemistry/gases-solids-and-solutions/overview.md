---
id: "578134dd-f5ef-51f7-9c98-9bdf43019514"
slug: overview
title: Gases, solids, and solutions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - ideal-gases-kmt-and-real-gases
  - partial-pressures-and-gases-over-water
  - molecular-speeds-and-effusion
  - real-gases-and-the-van-der-waals-equation
  - phase-diagrams-solids-and-alloys
  - unit-cells-and-crystal-density
  - dissolving-solubility-and-henrys-law
  - raoults-law-and-vapor-pressure
  - solutions-colligative-properties-colloids
---

# Gases, solids, and solutions

## The story

This unit follows matter from the thinnest state to the most ordered one, and then into solution. It starts with one law for all thin gases, explains it by molecules in motion, and shows how mixtures of gases, molecular speeds and real gases fit in. Next comes the phase diagram, the map of when a substance is solid, liquid or gas, and a closer look at crystals, their unit cells and alloys. The last three lessons mix things: what dissolves in what, how a solute lowers the vapor pressure, and why that moves freezing and boiling points. The unit ends with osmotic pressure and colloids.

## In picture-book words

```quarry-eli5
text: |-
  Picture children in a school gym who like to hold hands. When they are full of energy they let go and run, and they bump into every wall. That is a gas, and the bumping is its pressure. When they tire they hold hands and shuffle past each other. That is a liquid. When they are sleepy they stand in rows and only sway. That is a solid.

  Now push the walls in. The children have less room, so they bump more often. If the gym gets small enough, and they are not too lively, they end up hand in hand. So energy and squeezing together decide what the crowd does.

  Last, let in some children from another school who do not know the rows. The others find it harder to line up, so they must grow sleepier before the rows form. That is why salty water freezes at a lower temperature than plain water.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[Solid] -->|melt| L[Liquid]
        L -->|boil| G[Gas]
    title: More energy, less order
  caption: Energy takes a substance from rows, to a shuffling crowd, to molecules that fly free.
```

## The plan

```quarry-plan
know:
- PV = nRT, with T in kelvins.
- 'Partial pressure: P_{A} = X_{A}P_{total}, and the parts add up to the total.'
- At the same temperature every gas has the same average kinetic energy of flight from place to place, and lighter molecules are faster.
- 'On a phase diagram: a region holds one phase, a border two, the triple point three.'
- 'The four kinds of crystal: ionic, molecular, covalent-network, metallic.'
- 'ΔT = iKm: down for freezing, up for boiling.'
rebuild:
- The older gas laws. Write PV = nRT for each of the two states, divide one by the other, and cross out whatever is held fixed.
- The molar mass of a gas, M = [[dRT|P]]. Put n = [[m|M]] into PV = nRT.
- Atoms in a cubic cell. Count corners as [[1|8]], edges as [[1|4]] and faces as [[1|2]].
- Why a solute shifts both ends of the liquid range. Lower the vapor pressure curve and see where it now meets 1 atm and the border between solid and gas.
sheet:
- R = 0.08206 L·atm/(mol·K) = 8.314 J/(mol·K). 1 atm = 760 torr = 101.325 kPa.
- u_{rms} = √{[[3RT|M]]} with M in kg/mol. [[rate_{1}|rate_{2}]] = √{[[M_{2}|M_{1}]]}.
- 'van der Waals: P = [[nRT|V − nb]] − a[[n²|V²]].'
- 'Density of a cubic crystal: d = [[zM|N_{A}a³]]. For a compound, z counts formula units. Radius: [[√{3}a|4]] body-centered, [[√{2}a|4]] face-centered.'
- 'Henry: S = k_{H}P. Raoult, for an ideal solution whose solute does not evaporate: P_{solution} = X_{solvent}P°_{solvent}. Osmotic pressure, for a dilute one: Π = iMRT.'
- 'Water: K_{f} = 1.86 °C/m and K_{b} = 0.512 °C/m.'
devices:
- Kelvin first, then the gas law.
- a for attraction, b for bulk.
- 'Simple, body, face: 1, 2, 4.'
- Down to freeze, up to boil.
```

## Refreshers

```quarry-refresh
id: general-chemistry/gases-solids-and-solutions/refresh/kelvin-temperature-and-pressure-conversions
title: Kelvin temperature and pressure conversions
plain: 'The kelvin scale starts at absolute zero, the coldest temperature there can be, so a kelvin temperature can be put in a ratio. Its steps are as large as Celsius degrees: K = °C + 273.15. Pressure comes in several units, and they convert by ratios: 1 atm = 760 torr = 101.325 kPa.'
why: Gas laws compare temperatures by dividing them. 0 °C is the freezing point of water, not a point of no heat, so 40 °C is not twice as hot as 20 °C in any useful sense. 586 K is twice 293 K.
steps:
- 'The problem: write 37.0 °C in kelvins and 646 torr in atmospheres.'
- 'Add 273.15 to go from Celsius to kelvins: 37.0 + 273.15 = 310.15, which is 310.2 K at the precision of 37.0. Keep the extra digit while you calculate.'
- 'Divide by 760 torr for each atmosphere: [[646|760]] = 0.850 atm.'
- 'Check: 310.15 − 273.15 = 37.0, and 0.850 × 760 = 646.'
tryit:
- id: general-chemistry/gases-solids-and-solutions/refresh/kelvin-temperature-and-pressure-conversions/try/what-is-73-0-c-in-kelvins
  q: What is −73.0 °C in kelvins?
  a: "200.2 K, because −73.0 + 273.15 = 200.15."
- id: general-chemistry/gases-solids-and-solutions/refresh/kelvin-temperature-and-pressure-conversions/try/what-is-2-50-atm-in-kilopascals
  q: What is 2.50 atm in kilopascals?
  a: "253 kPa, because 2.50 × 101.325 = 253.3."
visual:
  kind: value_rows
  params:
    headings:
    - Unit
    - "1 atm is"
    rows:
    - - torr
      - "760 torr"
    - - kilopascal
      - "101.325 kPa"
    - - bar
      - "1.01325 bar"
    focus: []
  caption: One atmosphere in three other units.
counter:
- wrong: Warming a gas from 20 °C to 40 °C doubles its kelvin temperature.
  why: "20 °C is 293 K and 40 °C is 313 K."
  right: The kelvin temperature rises by the factor [[313|293]] = 1.07.
tips:
- For the gases and liquids here a kelvin temperature is never negative. If yours is, the 273.15 went the wrong way.
```

```quarry-refresh
id: general-chemistry/gases-solids-and-solutions/refresh/moles-from-grams-and-back
title: Moles from grams and back
plain: 'The molar mass M of a substance is the mass of one mole of it, in grams per mole. Divide grams by M to get moles. Multiply moles by M to get grams. The units tell you which: grams divided by grams per mole leaves moles.'
why: One mole is a fixed number of particles. Gas laws, mole fractions and freezing points all count particles, but a scale reads grams, so nearly every problem starts with this step.
steps:
- 'The problem: how many moles are in 11.0 g of carbon dioxide, CO₂?'
- 'Add up the molar mass: 12.01 + 2 × 16.00 = 44.01 g/mol.'
- 'Divide: [[11.0 g|44.01 g/mol]] = 0.250 mol.'
- 'Check: 0.250 mol × 44.01 g/mol = 11.0 g.'
tryit:
- id: general-chemistry/gases-solids-and-solutions/refresh/moles-from-grams-and-back/try/how-many-moles-are-in-7-00
  q: How many moles are in 7.00 g of nitrogen, N₂ (28.01 g/mol)?
  a: "0.250 mol, because 7.00 ÷ 28.01 = 0.250."
- id: general-chemistry/gases-solids-and-solutions/refresh/moles-from-grams-and-back/try/what-is-the-mass-of-1-50
  q: What is the mass of 1.50 mol of water (18.02 g/mol)?
  a: "27.0 g, because 1.50 × 18.02 = 27.03."
visual:
  kind: stage_tiles
  params:
    stages:
    - - CO₂
      - "11.0 g"
    - - ÷ 44.01 g/mol
      - "0.250 mol"
  caption: From grams to moles of carbon dioxide.
counter:
- wrong: "10 g of helium and 10 g of argon hold the same number of atoms."
  why: An argon atom has about 10 times the mass of a helium atom, so 10 g holds far fewer of them.
  right: "10 g of helium is 2.5 mol and 10 g of argon is 0.25 mol."
tips:
- Write the units and cancel them. If the unit you were asked for is not what is left, you multiplied by the molar mass where you should have divided, or the other way around.
```

```quarry-refresh
id: general-chemistry/gases-solids-and-solutions/refresh/solving-a-formula-for-one-letter
title: Solving a formula for one letter
plain: In a formula such as PV = nRT you can move a letter by doing the same thing to both sides. To get one letter alone, divide both sides by everything that multiplies it, as long as that is not zero. If the letter is at the bottom of a fraction, multiply both sides by it first.
why: Both sides are the same number. Divide equal numbers by the same number and the results are equal, so the formula stays true in its new shape.
steps:
- 'The problem: solve PV = nRT for V, then find V when n = 2.00 mol, T = 300. K and P = 1.50 atm.'
- 'P multiplies V, so divide both sides by P: V = [[nRT|P]].'
- 'Put in the numbers: V = [[(2.00)(0.08206)(300.)|1.50]] = 32.8 L.'
- 'Check: PV = 1.50 × 32.8 = 49.2 and nRT = 2.00 × 0.08206 × 300. = 49.2.'
tryit:
- id: general-chemistry/gases-solids-and-solutions/refresh/solving-a-formula-for-one-letter/try/solve-pv-nrt-for-t
  q: Solve PV = nRT for T.
  a: T = [[PV|nR]], after dividing both sides by nR.
- id: general-chemistry/gases-solids-and-solutions/refresh/solving-a-formula-for-one-letter/try/solve-d-m-v-for-v
  q: Solve d = [[m|V]] for V, when neither d nor V is zero.
  a: V = [[m|d]]. Multiply both sides by V, then divide both by d.
visual:
  kind: note
  params:
    lines:
    - PV = nRT
    - divide both sides by P
    - V = [[nRT|P]]
  caption: Divide by whatever multiplies the letter you want.
counter:
- wrong: From PV = nRT, V = nRT − P.
  why: P multiplies V, and subtracting does not undo multiplying.
  right: 'Divide by P: V = [[nRT|P]].'
tips:
- Solve with letters first and put the numbers in last. There is less to copy and less to get wrong.
```

## Vocabulary

```quarry-vocab
- id: general-chemistry/gases-solids-and-solutions/term/pressure
  term: pressure
  plain: The push on a surface divided by the area it acts on. A gas makes it by the hits of its molecules.
  like: 'Rain drumming on a roof: many tiny hits, one steady push.'
  example: Air at sea level presses with about 1 atm, which is 101.325 kPa.
  visual:
    kind: value_rows
    params:
      headings:
      - Unit
      - "1 atm is"
      rows:
      - - torr
        - "760 torr"
      - - kilopascal
        - "101.325 kPa"
      focus: []
    caption: The same pressure in two other units.
- id: general-chemistry/gases-solids-and-solutions/term/ideal-gas-law
  term: ideal gas law
  plain: PV = nRT, the equation that ties together the pressure, volume, amount and kelvin temperature of a thin gas.
  like: 'Four hands on one rope: move one and another has to give.'
  example: "1.00 mol at 0 °C and 1.00 atm fills 22.4 L."
  visual:
    kind: fntable
    params:
      in: V (L)
      out: P (atm)
      x:
      - 5
      - 10
      - 20
      - 40
      "y":
      - 4.89
      - 2.45
      - 1.22
      - 0.61
    caption: "1.00 mol at 298 K."
- id: general-chemistry/gases-solids-and-solutions/term/kinetic-molecular-theory
  term: kinetic molecular theory
  plain: The picture of a gas as tiny molecules in constant random motion, whose average kinetic energy of flight from place to place is proportional to the kelvin temperature.
  like: Bumper cars that never run down.
  example: At 300 K helium and xenon atoms have the same average kinetic energy.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - v: 0
            f: 0
          - v: 50
            f: 0.74
          - v: 100
            f: 2.84
          - v: 150
            f: 5.95
          - v: 200
            f: 9.6
          - v: 250
            f: 13.21
          - v: 300
            f: 16.31
          - v: 350
            f: 18.49
          - v: 400
            f: 19.57
          - v: 450
            f: 19.5
          - v: 500
            f: 18.44
          - v: 550
            f: 16.62
          - v: 600
            f: 14.32
          - v: 650
            f: 11.83
          - v: 700
            f: 9.39
          - v: 750
            f: 7.18
          - v: 800
            f: 5.28
          - v: 850
            f: 3.75
          - v: 900
            f: 2.57
          - v: 950
            f: 1.71
          - v: 1000
            f: 1.09
          - v: 1050
            f: 0.68
          - v: 1100
            f: 0.41
          - v: 1150
            f: 0.24
          - v: 1200
            f: 0.13
          - v: 1250
            f: 0.07
          - v: 1300
            f: 0.04
          - v: 1350
            f: 0.02
          - v: 1400
            f: 0.01
          - v: 1450
            f: 0
          - v: 1500
            f: 0
        encoding:
          x:
            field: v
            type: quantitative
            title: Speed (m/s)
            scale:
              domain:
              - 0
              - 2000
          "y":
            field: f
            type: quantitative
            title: '% per 100 m/s'
            scale:
              domain:
              - 0
              - 22
        layer:
        - mark: line
          data:
            values:
            - v: 0
              f: 0
            - v: 50
              f: 0.74
            - v: 100
              f: 2.84
            - v: 150
              f: 5.95
            - v: 200
              f: 9.6
            - v: 250
              f: 13.21
            - v: 300
              f: 16.31
            - v: 350
              f: 18.49
            - v: 400
              f: 19.57
            - v: 450
              f: 19.5
            - v: 500
              f: 18.44
            - v: 550
              f: 16.62
            - v: 600
              f: 14.32
            - v: 650
              f: 11.83
            - v: 700
              f: 9.39
            - v: 750
              f: 7.18
            - v: 800
              f: 5.28
            - v: 850
              f: 3.75
            - v: 900
              f: 2.57
            - v: 950
              f: 1.71
            - v: 1000
              f: 1.09
            - v: 1050
              f: 0.68
            - v: 1100
              f: 0.41
            - v: 1150
              f: 0.24
            - v: 1200
              f: 0.13
            - v: 1250
              f: 0.07
            - v: 1300
              f: 0.04
            - v: 1350
              f: 0.02
            - v: 1400
              f: 0.01
            - v: 1450
              f: 0
            - v: 1500
              f: 0
        - mark: line
          data:
            values:
            - v: 0
              f: 0
            - v: 50
              f: 0.14
            - v: 100
              f: 0.57
            - v: 150
              f: 1.25
            - v: 200
              f: 2.15
            - v: 250
              f: 3.21
            - v: 300
              f: 4.4
            - v: 350
              f: 5.63
            - v: 400
              f: 6.85
            - v: 450
              f: 8.01
            - v: 500
              f: 9.05
            - v: 550
              f: 9.92
            - v: 600
              f: 10.61
            - v: 650
              f: 11.07
            - v: 700
              f: 11.32
            - v: 750
              f: 11.34
            - v: 800
              f: 11.16
            - v: 850
              f: 10.8
            - v: 900
              f: 10.28
            - v: 950
              f: 9.63
            - v: 1000
              f: 8.89
            - v: 1050
              f: 8.09
            - v: 1100
              f: 7.26
            - v: 1150
              f: 6.43
            - v: 1200
              f: 5.62
            - v: 1250
              f: 4.85
            - v: 1300
              f: 4.13
            - v: 1350
              f: 3.48
            - v: 1400
              f: 2.89
            - v: 1450
              f: 2.37
            - v: 1500
              f: 1.93
            - v: 1550
              f: 1.55
            - v: 1600
              f: 1.23
            - v: 1650
              f: 0.96
            - v: 1700
              f: 0.75
            - v: 1750
              f: 0.57
            - v: 1800
              f: 0.44
            - v: 1850
              f: 0.33
            - v: 1900
              f: 0.24
            - v: 1950
              f: 0.18
            - v: 2000
              f: 0.13
        - mark: text
          data:
            values:
            - v: 680
              f: 16.5
              label: "300 K"
            - v: 1180
              f: 9.5
              label: "900 K"
          encoding:
            text:
              field: label
    caption: 'Nitrogen molecules at two temperatures: hotter means faster on average.'
- id: general-chemistry/gases-solids-and-solutions/term/partial-pressure
  term: partial pressure
  plain: The pressure one gas of a mixture would have if it had the whole container to itself at the same temperature.
  like: One singer's share of a choir's sound.
  example: In dry air at 1.00 atm, oxygen's is about 0.21 atm.
  visual:
    kind: value_rows
    params:
      headings:
      - Gas
      - Pressure
      rows:
      - - N₂
        - "0.78 atm"
      - - O₂
        - "0.21 atm"
      - - Ar
        - "0.01 atm"
      - - Dry air
        - "1.00 atm"
      focus:
      - 2
    caption: The partial pressures in dry air add up to the total.
- id: general-chemistry/gases-solids-and-solutions/term/mole-fraction
  term: mole fraction
  plain: The moles of one part of a mixture divided by the moles of all the parts.
  like: The share of the seats that one team fills.
  example: "1 mol of helium with 3 mol of neon: X for helium is 0.25."
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 1
        - 4
      - - 3
        - 4
    caption: Helium 1/4 and neon 3/4 of the moles.
- id: general-chemistry/gases-solids-and-solutions/term/effusion
  term: effusion
  plain: The escape of a gas through a hole so small that its molecules hardly ever collide on the way through.
  like: People leaving a hall through a single narrow door.
  example: Through such a hole, at the same temperature and pressure, hydrogen escapes about 4 times as fast as oxygen.
  visual:
    kind: note
    params:
      lines:
      - 'H₂: 2.016 g/mol, O₂: 32.00 g/mol'
      - √{[[32.00|2.016]]} = 3.98
    caption: The lighter gas leaks faster.
- id: general-chemistry/gases-solids-and-solutions/term/compressibility-factor
  term: compressibility factor
  plain: Z = PV/nRT, a number that shows how far a real gas is from ideal. An ideal gas has Z = 1.
  like: A report card with 1 as the perfect score.
  example: Nitrogen at 300 K and 500 atm has Z = 1.37.
  visual:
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
    caption: 'Z at 300 K: below 1 attraction wins, above 1 size wins.'
- id: general-chemistry/gases-solids-and-solutions/term/phase-diagram
  term: phase diagram
  plain: A map with temperature across and pressure up that shows which phase of a substance lasts where.
  like: A map of countries, with borders where two meet.
  example: Carbon dioxide at 250 K and 40 atm lies in the liquid region.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - T: 216.6
            P: 5.12
          - T: 220
            P: 5.9
          - T: 226
            P: 7.5
          - T: 232
            P: 9.5
          - T: 238
            P: 11.8
          - T: 244
            P: 14.5
          - T: 250
            P: 17.6
          - T: 256
            P: 21.2
          - T: 262
            P: 25.3
          - T: 268
            P: 29.9
          - T: 274
            P: 35.2
          - T: 280
            P: 41.1
          - T: 286
            P: 47.7
          - T: 292
            P: 55
          - T: 298
            P: 63.3
          - T: 304
            P: 72.6
          - T: 304.1
            P: 72.8
        encoding:
          x:
            field: T
            type: quantitative
            title: Temperature (K)
            scale:
              domain:
              - 180
              - 320
          "y":
            field: P
            type: quantitative
            title: Pressure (atm)
            scale:
              domain:
              - 0
              - 90
        layer:
        - mark: line
          data:
            values:
            - T: 216.6
              P: 5.12
            - T: 220
              P: 5.9
            - T: 226
              P: 7.5
            - T: 232
              P: 9.5
            - T: 238
              P: 11.8
            - T: 244
              P: 14.5
            - T: 250
              P: 17.6
            - T: 256
              P: 21.2
            - T: 262
              P: 25.3
            - T: 268
              P: 29.9
            - T: 274
              P: 35.2
            - T: 280
              P: 41.1
            - T: 286
              P: 47.7
            - T: 292
              P: 55
            - T: 298
              P: 63.3
            - T: 304
              P: 72.6
            - T: 304.1
              P: 72.8
        - mark: line
          data:
            values:
            - T: 180
              P: 0.27
            - T: 185
              P: 0.43
            - T: 190
              P: 0.67
            - T: 194.7
              P: 1
            - T: 200
              P: 1.53
            - T: 205
              P: 2.25
            - T: 210
              P: 3.24
            - T: 214
              P: 4.29
            - T: 216.6
              P: 5.12
        - mark: line
          data:
            values:
            - T: 216.6
              P: 5.12
            - T: 217
              P: 24
            - T: 217.5
              P: 47.2
            - T: 218
              P: 70.5
            - T: 218.4
              P: 89.3
        - mark: point
          data:
            values:
            - T: 216.6
              P: 5.12
            - T: 304.1
              P: 72.8
        - mark: text
          data:
            values:
            - T: 198
              P: 50
              label: solid
            - T: 248
              P: 60
              label: liquid
            - T: 285
              P: 20
              label: gas
            - T: 198
              P: 8
              label: triple point
            - T: 290
              P: 78
              label: critical point
          encoding:
            text:
              field: label
    caption: Carbon dioxide's three regions.
- id: general-chemistry/gases-solids-and-solutions/term/triple-point
  term: triple point
  plain: The one temperature and pressure at which the solid, liquid and gas of a substance last together.
  like: The spot where three countries touch.
  example: Water's is at 0.01 °C and 0.0060 atm.
  visual:
    kind: value_rows
    params:
      headings:
      - Substance
      - T
      - P (atm)
      rows:
      - - Water
        - "0.01 °C"
        - "0.0060"
      - - CO₂
        - −56.6 °C
        - "5.1"
      focus: []
    caption: Two triple points, one below 1 atm and one above.
- id: general-chemistry/gases-solids-and-solutions/term/critical-point
  term: critical point
  plain: The end of the border between liquid and gas. Beyond its temperature and pressure they are one fluid.
  like: Where a river border runs out and two lands become one.
  example: Carbon dioxide's is at 304 K and 72.8 atm.
  visual:
    kind: value_rows
    params:
      headings:
      - Substance
      - T
      - P (atm)
      rows:
      - - CO₂
        - "304 K"
        - "72.8"
      - - Water
        - "647 K"
        - "218"
      focus: []
    caption: Past these values there is no separate liquid.
- id: general-chemistry/gases-solids-and-solutions/term/alloy
  term: alloy
  plain: A metal mixed with one or more other elements to get properties that the pure metal lacks.
  like: 'Dough with raisins: the add-ins change how it handles.'
  example: Brass is zinc in copper. Steel is carbon in iron.
  visual:
    kind: value_rows
    params:
      headings:
      - Alloy
      - Added atoms
      rows:
      - - Brass
        - take places
      - - Steel
        - fill gaps
      focus: []
    caption: Substitutional brass and interstitial steel.
- id: general-chemistry/gases-solids-and-solutions/term/unit-cell
  term: unit cell
  plain: A small box that builds the whole crystal when copies of it are stacked face to face.
  like: One tile of a tiled floor.
  example: 'Aluminum''s is a cube with an edge of 404.9 pm (picometers: 1 pm is 10^{−12} m).'
  visual:
    kind: value_rows
    params:
      headings:
      - Cubic cell
      - Atoms
      rows:
      - - Simple
        - "1"
      - - Body-centered
        - "2"
      - - Face-centered
        - "4"
      focus: []
    caption: How many atoms belong to each cubic cell of equal atoms.
- id: general-chemistry/gases-solids-and-solutions/term/coordination-number
  term: coordination number
  plain: The number of nearest neighbors that an atom or ion has in a crystal.
  like: How many people you can touch in a packed crowd.
  example: In a face-centered cubic metal it is 12.
  visual:
    kind: value_rows
    params:
      headings:
      - Cubic cell
      - Neighbors
      rows:
      - - Simple
        - "6"
      - - Body-centered
        - "8"
      - - Face-centered
        - "12"
      focus: []
    caption: Closer packing means more neighbors.
- id: general-chemistry/gases-solids-and-solutions/term/solution
  term: solution
  plain: A mixture that is the same all the way through, down to its molecules or ions. A solute is dissolved in a solvent.
  like: 'Sugar in tea: every sip is equally sweet.'
  example: 'Salt water: salt is the solute and water the solvent.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Solute
        - salt
      - - Solvent
        - water
      - - Solution
        - salt water
    caption: Solute plus solvent makes a solution.
- id: general-chemistry/gases-solids-and-solutions/term/henrys-law
  term: Henry's law
  plain: At one temperature, and in a dilute solution, the amount of a gas that dissolves in a liquid is proportional to the partial pressure of that gas above it.
  like: The harder you press on a suitcase, the more goes in.
  example: Triple the pressure of carbon dioxide and 3 times as much dissolves.
  visual:
    kind: fntable
    params:
      in: P (atm)
      out: mol/L
      x:
      - 1
      - 2
      - 3
      "y":
      - 0.034
      - 0.068
      - 0.102
    caption: Carbon dioxide in water at 25 °C.
- id: general-chemistry/gases-solids-and-solutions/term/vapor-pressure
  term: vapor pressure
  plain: The pressure that a liquid's vapor settles at in a closed space, when as many molecules come back as leave.
  like: A shop where as many people walk in as walk out.
  example: Water has 23.8 torr at 25 °C.
  visual:
    kind: fntable
    params:
      in: °C
      out: torr
      x:
      - 20
      - 22
      - 24
      - 26
      "y":
      - 17.5
      - 19.8
      - 22.4
      - 25.2
    caption: Water's vapor pressure rises with temperature.
- id: general-chemistry/gases-solids-and-solutions/term/raoults-law
  term: Raoult's law
  plain: In an ideal solution the vapor pressure of the solvent is its mole fraction times its vapor pressure when pure.
  like: Rent the front row to people who never leave, and fewer people go out.
  example: If 9 in 10 molecules are water and the rest do not evaporate, an ideal solution has 90 percent of water's vapor pressure.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - X: 0.7
            P: 16.66
          - X: 1
            P: 23.8
        encoding:
          x:
            field: X
            type: quantitative
            title: Mole fraction of water
            scale:
              domain:
              - 0.7
              - 1
          "y":
            field: P
            type: quantitative
            title: Pressure (torr)
            scale:
              domain:
              - 16
              - 24
        layer:
        - mark: line
          data:
            values:
            - X: 0.7
              P: 16.66
            - X: 1
              P: 23.8
        - mark: point
          data:
            values:
            - X: 0.8
              P: 19
            - X: 0.9
              P: 21.4
            - X: 1
              P: 23.8
        - mark: text
          data:
            values:
            - X: 0.775
              P: 19.2
              label: "19.0"
            - X: 0.875
              P: 21.6
              label: "21.4"
            - X: 0.97
              P: 23.3
              label: "23.8"
          encoding:
            text:
              field: label
    caption: Water vapor over an ideal solution at 25 °C, as Raoult's law gives it.
- id: general-chemistry/gases-solids-and-solutions/term/molality
  term: molality
  plain: The moles of solute for each kilogram of solvent, written m.
  like: Spoons of sugar for each full kettle, however hot the kettle is.
  example: "0.50 mol of sugar in 250 g of water is 2.0 mol/kg."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Solute
        - "0.50 mol"
      - - Solvent
        - "0.250 kg"
      - - Molality
        - "2.0 mol/kg"
    caption: Moles of solute over kilograms of solvent.
- id: general-chemistry/gases-solids-and-solutions/term/colligative-property
  term: colligative property
  plain: A property of a solution that depends only on how many solute particles there are for a given amount of solvent, not on what they are.
  like: A bridge toll that counts cars and ignores their color.
  example: Freezing-point lowering, boiling-point rise and osmotic pressure.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - m: 0
            T: 0
          - m: 1
            T: -1.86
        encoding:
          x:
            field: m
            type: quantitative
            title: Molality (mol/kg)
            scale:
              domain:
              - 0
              - 1
          "y":
            field: T
            type: quantitative
            title: Freezing point (°C)
            scale:
              domain:
              - -6
              - 0
        layer:
        - mark: line
          data:
            values:
            - m: 0
              T: 0
            - m: 1
              T: -1.86
        - mark: line
          data:
            values:
            - m: 0
              T: 0
            - m: 1
              T: -3.72
        - mark: line
          data:
            values:
            - m: 0
              T: 0
            - m: 1
              T: -5.58
        - mark: text
          data:
            values:
            - m: 0.85
              T: -1.2
              label: sugar
            - m: 0.85
              T: -2.7
              label: NaCl
            - m: 0.92
              T: -4.6
              label: CaCl₂
          encoding:
            text:
              field: label
    caption: More particles, lower freezing point.
- id: general-chemistry/gases-solids-and-solutions/term/vant-hoff-factor
  term: van't Hoff factor
  plain: How many particles each formula unit of a solute counts as in solution, written i. In the ideal case it is the number of pieces the unit splits into.
  like: How many pieces a snapped cracker makes.
  example: Sugar gives 1, NaCl gives 2 and CaCl₂ gives 3.
  visual:
    kind: fntable
    params:
      in: solute
      out: i
      x:
      - sugar
      - NaCl
      - CaCl₂
      "y":
      - 1
      - 2
      - 3
    caption: Ideal values. In dilute solutions real salts come out a little lower.
- id: general-chemistry/gases-solids-and-solutions/term/osmotic-pressure
  term: osmotic pressure
  plain: The extra pressure on a solution that exactly stops the net flow of pure water into it through a membrane that holds back the solute.
  like: The push on a door that exactly holds back a crowd.
  example: Sugar water at 0.0200 mol/L and 22 °C has 0.484 atm.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Pure water] -->|water| B[Sugar water]
      title: Osmosis
    caption: Osmotic pressure is what it takes to stop this flow.
- id: general-chemistry/gases-solids-and-solutions/term/colloid
  term: colloid
  plain: A mixture with scattered particles of roughly 1 nm to 1,000 nm, too small to settle quickly but large enough to scatter light.
  like: Fog in the beam of a car's headlights.
  example: Milk, fog and gelatin.
  visual:
    kind: value_rows
    params:
      headings:
      - Mixture
      - Particle size
      rows:
      - - Solution
        - under 1 nm
      - - Colloid
        - "1 to 1,000 nm"
      - - Suspension
        - over 1,000 nm
      focus:
      - 2
    caption: Colloids lie between solutions and suspensions.
```
