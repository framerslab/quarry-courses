---
id: "3224ece5-25be-5a65-ae26-85b09bf6ab53"
slug: molecular-speeds-and-effusion
title: Molecular speeds and effusion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Molecular speeds and effusion

## In plain words

At 300 K a helium atom flies about 1,370 meters each second, and a heavy xenon atom about 240. At the same temperature, light molecules are faster than heavy ones. Temperature sets the average energy of the molecules' flight from place to place, and that average is the same for every gas. A helium atom has little mass, so it needs a high speed to carry its share. These are typical speeds. Collisions keep trading energy, so at any moment some molecules are slow, most are in the middle and a few are very fast. Now make a hole so small that molecules slip through it without colliding on the way. Gas leaking through such a hole is called **effusion**. Faster molecules reach the hole more often, so a light gas leaks faster.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - v: 0
        f: 0
      - v: 100
        f: 0.16
      - v: 200
        f: 0.63
      - v: 300
        f: 1.36
      - v: 400
        f: 2.28
      - v: 500
        f: 3.32
      - v: 600
        f: 4.37
      - v: 700
        f: 5.36
      - v: 800
        f: 6.21
      - v: 900
        f: 6.86
      - v: 1000
        f: 7.27
      - v: 1100
        f: 7.43
      - v: 1200
        f: 7.36
      - v: 1300
        f: 7.06
      - v: 1400
        f: 6.6
      - v: 1500
        f: 6
      - v: 1600
        f: 5.32
      - v: 1700
        f: 4.61
      - v: 1800
        f: 3.9
      - v: 1900
        f: 3.23
      - v: 2000
        f: 2.62
      - v: 2100
        f: 2.08
      - v: 2200
        f: 1.62
      - v: 2300
        f: 1.23
      - v: 2400
        f: 0.92
      - v: 2500
        f: 0.67
      - v: 2600
        f: 0.48
      - v: 2700
        f: 0.34
      - v: 2800
        f: 0.24
      - v: 2900
        f: 0.16
      - v: 3000
        f: 0.11
    encoding:
      x:
        field: v
        type: quantitative
        title: Speed (m/s)
        scale:
          domain:
          - 0
          - 3000
      "y":
        field: f
        type: quantitative
        title: '% per 100 m/s'
        scale:
          domain:
          - 0
          - 45
    layer:
    - mark: line
      data:
        values:
        - v: 0
          f: 0
        - v: 100
          f: 0.16
        - v: 200
          f: 0.63
        - v: 300
          f: 1.36
        - v: 400
          f: 2.28
        - v: 500
          f: 3.32
        - v: 600
          f: 4.37
        - v: 700
          f: 5.36
        - v: 800
          f: 6.21
        - v: 900
          f: 6.86
        - v: 1000
          f: 7.27
        - v: 1100
          f: 7.43
        - v: 1200
          f: 7.36
        - v: 1300
          f: 7.06
        - v: 1400
          f: 6.6
        - v: 1500
          f: 6
        - v: 1600
          f: 5.32
        - v: 1700
          f: 4.61
        - v: 1800
          f: 3.9
        - v: 1900
          f: 3.23
        - v: 2000
          f: 2.62
        - v: 2100
          f: 2.08
        - v: 2200
          f: 1.62
        - v: 2300
          f: 1.23
        - v: 2400
          f: 0.92
        - v: 2500
          f: 0.67
        - v: 2600
          f: 0.48
        - v: 2700
          f: 0.34
        - v: 2800
          f: 0.24
        - v: 2900
          f: 0.16
        - v: 3000
          f: 0.11
    - mark: line
      data:
        values:
        - v: 0
          f: 0
        - v: 50
          f: 0.45
        - v: 100
          f: 1.76
        - v: 150
          f: 3.77
        - v: 200
          f: 6.25
        - v: 250
          f: 8.91
        - v: 300
          f: 11.48
        - v: 350
          f: 13.7
        - v: 400
          f: 15.38
        - v: 450
          f: 16.39
        - v: 500
          f: 16.7
        - v: 550
          f: 16.34
        - v: 600
          f: 15.41
        - v: 650
          f: 14.04
        - v: 700
          f: 12.4
        - v: 750
          f: 10.61
        - v: 800
          f: 8.83
        - v: 850
          f: 7.14
        - v: 900
          f: 5.62
        - v: 950
          f: 4.3
        - v: 1000
          f: 3.21
        - v: 1050
          f: 2.34
        - v: 1100
          f: 1.66
        - v: 1150
          f: 1.15
        - v: 1200
          f: 0.78
        - v: 1250
          f: 0.52
        - v: 1300
          f: 0.33
        - v: 1350
          f: 0.21
        - v: 1400
          f: 0.13
        - v: 1450
          f: 0.08
        - v: 1500
          f: 0.05
    - mark: line
      data:
        values:
        - v: 0
          f: 0
        - v: 25
          f: 1.87
        - v: 50
          f: 7.13
        - v: 75
          f: 14.78
        - v: 100
          f: 23.42
        - v: 125
          f: 31.56
        - v: 150
          f: 37.92
        - v: 175
          f: 41.68
        - v: 200
          f: 42.53
        - v: 225
          f: 40.7
        - v: 250
          f: 36.76
        - v: 275
          f: 31.49
        - v: 300
          f: 25.67
        - v: 325
          f: 19.97
        - v: 350
          f: 14.85
        - v: 375
          f: 10.58
        - v: 400
          f: 7.23
        - v: 425
          f: 4.74
        - v: 450
          f: 2.99
        - v: 475
          f: 1.81
        - v: 500
          f: 1.06
        - v: 525
          f: 0.59
        - v: 550
          f: 0.32
        - v: 575
          f: 0.17
        - v: 600
          f: 0.08
    - mark: text
      data:
        values:
        - v: 500
          f: 32
          label: xenon
        - v: 760
          f: 16
          label: neon
        - v: 1500
          f: 8.3
          label: helium
      encoding:
        text:
          field: label
caption: Three gases at 300 K. Heavy xenon atoms crowd at low speeds. Light helium atoms spread out to high ones. The average kinetic energy is the same for all three.
```

![% per 100 m/s by Speed (m/s). Solid line: from 0 at 0 up to 7.43 at 1100 and down to 0.11 at 3000. Dashed line: from 0 at 0 up to 16.7 at 500 and down to 0.05 at 1500. Dotted line: from 0 at 0 up to 42.53 at 200 and down to 0.08 at 600. Marked: xenon, neon and helium.](./assets/diagrams/molecular-speeds-and-effusion-picture-1.svg)

## Why it works

Adding up the pushes on the walls of a box gives PV = [[1|3]]nMu², where M is the molar mass and u² is the average of the squared speeds. The gas law says PV = nRT. Set the two equal and n cancels: Mu² = 3RT. The left side is twice a mole's kinetic energy of flight from place to place, so that energy is [[3|2]]RT for every gas. Solve for u to get √{[[3RT|M]]}. The number of molecules that reach a small hole in each second is proportional to their speed, so two gases at the same temperature and pressure leak at rates that compare as their speeds do.

## The rule

Flying from place to place, a mole of gas molecules has an average kinetic energy of [[3|2]]RT, whatever the gas. Their **root-mean-square speed**, found by squaring the speeds, averaging, and taking the square root, is u_{rms} = √{[[3RT|M]]}. Use R = 8.314 J/(mol·K) and M in kilograms per mole to get meters per second. **Graham's law**, for two gases that effuse through the same tiny hole into empty space from the same temperature and pressure, is [[rate_{1}|rate_{2}]] = √{[[M_{2}|M_{1}]]}, with the rates counted in moles.

## How to do it

1. To compare average kinetic energies of flight from place to place, compare the temperatures and nothing else.
2. To find a speed, put T in kelvins and M in kg/mol (g/mol divided by 1,000) into √{[[3RT|M]]}.
3. To compare leak rates, take the square root of the ratio of molar masses, heavier over lighter. The lighter gas is that many times faster.
4. To compare leak times for equal amounts, turn it over: [[t_{1}|t_{2}]] = √{[[M_{1}|M_{2}]]}. The faster gas needs less time.

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/example
title: How fast is the nitrogen in a room?
q: Find the root-mean-square speed of nitrogen molecules, N₂ (28.01 g/mol), at 20.0 °C.
steps:
- do: T = 293.15 K and M = 0.02801 kg/mol.
  because: A joule is a kg·m²/s², so the mass must be in kilograms.
- do: '[[3RT|M]] = [[(3)(8.314)(293.15)|0.02801]] = 2.610 × 10^{5} m²/s².'
  because: Joules per kilogram are the same as m²/s².
- do: u_{rms} = √{2.610 × 10^{5}} = 511 m/s.
  because: The square root turns m²/s² into m/s.
a: "511 m/s"
check: The kinetic energy of a mole at this speed is ½ × 0.02801 × 511² ≈ 3,657 J, and [[3|2]]RT = 1.5 × 8.314 × 293.15 ≈ 3,656 J.
```

## The trap

Leaving M in grams per mole. With 28.01 in place of 0.02801, nitrogen at room temperature comes out at 16 m/s, which is slower than a car on a highway. The error is a factor of √{1,000}, about 32.

## Other ways to see it

```quarry-ways
- label: As a trade of mass for speed
  text: Kinetic energy is half the mass times the speed squared. Make the mass 4 times as large and the speed must be half as large to keep the energy the same, because 4 × (½)² = 1. For 9 times the mass the speed is a third.
- label: As a spread of speeds
  text: 'Heating a gas flattens its curve and moves it to the right. The total area stays the same, because it counts all the molecules. The fast tail grows the most: at 300 K about 1 nitrogen molecule in 100 is faster than 1,000 m/s, and at 900 K about 3 in 10 are.'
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
    caption: Nitrogen at 300 K and at 900 K. Three times the kelvin temperature makes the typical speed √{3}, about 1.7, times as high.
```

## Common mistakes

```quarry-counter
- wrong: At 300 K a helium atom has more kinetic energy on average than a xenon atom, because it is faster.
  why: It is faster only because it is lighter. In ½mu² the low mass and the high speed cancel.
  right: At the same temperature the average kinetic energy is the same.
- wrong: Doubling the kelvin temperature doubles the speed.
  why: Temperature follows the square of the speed.
  right: The speed rises by √{2}, about 1.41.
```

## Tips

- If your ratio says that the heavier gas leaks faster, the fraction is upside down.
- The root-mean-square speed is about 9 percent above the plain average speed, because squaring gives the fast molecules extra weight.
- Effusion is not diffusion, the slow spreading of one gas through another. In diffusion the molecules collide all the way, so a smell crosses a room far more slowly than its molecules fly.

## Reminders

```quarry-remind
- skill: Kinetic energy
  text: 'KE = ½mu²: twice the speed is four times the energy.'
- skill: Square roots of ratios
  text: √{[[36|4]]} = √{9} = 3.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/ladder/rung-1-compare-two-noble-gases
  title: 'Rung 1: compare two noble gases'
  q: At one temperature, how many times as fast as krypton (83.80 g/mol) does neon (20.18 g/mol) move, by root-mean-square speed?
  steps:
  - do: '[[u_{Ne}|u_{Kr}]] = √{[[M_{Kr}|M_{Ne}]]}.'
    because: "3RT is the same for both and cancels."
  - do: √{[[83.80|20.18]]} = √{4.153} = 2.04.
    because: The lighter gas is the faster one, so the ratio is above 1.
  a: "2.04 times as fast"
  check: 'Neon''s energy matches krypton''s: [[1|4.153]] of the mass times 2.04² = 4.16 gives 1.00.'
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/ladder/rung-2-double-the-speed
  title: 'Rung 2: double the speed'
  q: A gas is at 250. K. To what temperature must it be heated to double the root-mean-square speed of its molecules?
  steps:
  - do: u_{rms} grows as √{T}.
    because: M does not change, and 3R is a constant.
  - do: 'Doubling u takes 2² = 4 times the kelvin temperature: 4 × 250. K = 1,000 K.'
    because: Square the factor you want in the speed.
  a: "1,000 K"
  check: √{[[1,000|250]]} = √{4} = 2.
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/ladder/rung-3-name-a-gas-from-its-leak
  title: 'Rung 3: name a gas from its leak'
  q: In an effusion experiment, a set amount of argon (39.95 g/mol) passes through a tiny hole into empty space in 48.0 s. The same amount of another noble gas, through the same hole and from the same temperature and pressure, takes 34.1 s. Which gas is it?
  steps:
  - do: '[[t_{x}|t_{Ar}]] = √{[[M_{x}|39.95]]}, so √{[[M_{x}|39.95]]} = [[34.1|48.0]] = 0.7104.'
    because: For equal amounts, a heavier gas takes longer.
  - do: M_{x} = 39.95 × 0.7104² = 20.2 g/mol.
    because: Square both sides, then multiply by 39.95.
  - do: Neon has a molar mass of 20.18 g/mol.
    because: Helium (4.003) and krypton (83.80) do not fit.
  a: Neon
  check: From neon's molar mass the time should be 48.0 × √{[[20.18|39.95]]} = 34.1 s.
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/ladder/rung-4-what-comes-out-first
  title: 'Rung 4: what comes out first'
  q: Far from any flame, because both gases burn, a flask holds equal moles of hydrogen, H₂ (2.016 g/mol), and deuterium, D₂ (4.028 g/mol), which is hydrogen made of its heavier isotope. Gas starts to effuse into empty space through a hole tiny enough for Graham's law. What fraction of the first molecules out are H₂?
  steps:
  - do: '[[rate(H₂)|rate(D₂)]] = √{[[4.028|2.016]]} = 1.4135.'
    because: Equal moles give equal partial pressures, so only the speeds differ.
  - do: For every 1 molecule of D₂, 1.4135 molecules of H₂ leave.
    because: That is what the ratio of rates means.
  - do: '[[1.4135|1.4135 + 1]] = 0.586.'
    because: Fraction = part over whole.
  a: "0.586, or 58.6 percent"
  check: The D₂ fraction is [[1|2.4135]] ≈ 0.414, and 0.586 + 0.414 = 1. The gas left in the flask slowly grows richer in D₂.
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/flash/what-does-the-kelvin-temperature-of
  q: What does the kelvin temperature of a gas tell you about its molecules?
  a: The average kinetic energy of their flight from place to place, which is proportional to it.
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/flash/how-many-times-faster-does-helium
  q: How many times faster does helium (4.00 g/mol) leak than a gas of 64.0 g/mol at the same temperature and pressure?
  a: "4 times, because √{[[64.0|4.00]]} = √{16} = 4."
- id: general-chemistry/gases-solids-and-solutions/molecular-speeds-and-effusion/flash/which-unit-must-m-have-in
  q: Which unit must M have in √{[[3RT|M]]} when R is 8.314?
  a: Kilograms per mole.
```
