---
id: c18c908d-583e-587f-9a52-3173a3de6051
slug: ideal-gases-kmt-and-real-gases
title: Ideal gases, KMT, and real gases
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Ideal gases, KMT, and real gases

## In plain words

Pump air into a bicycle tire and it turns hard, though nothing solid went in. The molecules of air fly about and strike the rubber an enormous number of times each second, and each hit is a tiny push. The push on each unit of area is the **pressure**, P. Four things describe any sample of gas: P, the volume V, the temperature T, and the amount n in moles. In a thin gas, settle three and the fourth is fixed by one equation that is the same for every gas: PV = nRT, the **ideal gas law**. More gas or hotter gas presses harder, and a larger container lets it press less. The law treats molecules as points that never attract each other. Real molecules are not like that, yet nitrogen in a room follows it to within 0.1 percent.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - V: 5
        P: 4.89
      - V: 6
        P: 4.08
      - V: 7
        P: 3.49
      - V: 8
        P: 3.06
      - V: 10
        P: 2.45
      - V: 12
        P: 2.04
      - V: 15
        P: 1.63
      - V: 20
        P: 1.22
      - V: 25
        P: 0.98
      - V: 30
        P: 0.82
      - V: 40
        P: 0.61
      - V: 50
        P: 0.49
    encoding:
      x:
        field: V
        type: quantitative
        title: Volume (L)
        scale:
          domain:
          - 0
          - 50
      "y":
        field: P
        type: quantitative
        title: Pressure (atm)
        scale:
          domain:
          - 0
          - 5
    layer:
    - mark: line
      data:
        values:
        - V: 5
          P: 4.89
        - V: 6
          P: 4.08
        - V: 7
          P: 3.49
        - V: 8
          P: 3.06
        - V: 10
          P: 2.45
        - V: 12
          P: 2.04
        - V: 15
          P: 1.63
        - V: 20
          P: 1.22
        - V: 25
          P: 0.98
        - V: 30
          P: 0.82
        - V: 40
          P: 0.61
        - V: 50
          P: 0.49
    - mark: line
      data:
        values:
        - V: 10
          P: 4.89
        - V: 11
          P: 4.45
        - V: 12
          P: 4.08
        - V: 14
          P: 3.49
        - V: 16
          P: 3.06
        - V: 20
          P: 2.45
        - V: 25
          P: 1.96
        - V: 30
          P: 1.63
        - V: 40
          P: 1.22
        - V: 50
          P: 0.98
    - mark: point
      data:
        values:
        - V: 20
          P: 1.22
        - V: 10
          P: 2.45
    - mark: text
      data:
        values:
        - V: 33
          P: 0.12
          label: "298 K"
        - V: 42
          P: 1.25
          label: "596 K"
      encoding:
        text:
          field: label
caption: "1.00 mol of ideal gas. On the 298 K curve, halving the volume from 20 L to 10 L (the two dots) doubles the pressure from 1.22 atm to 2.45 atm. At 596 K, twice the temperature, every pressure is twice as high."
```

![Pressure (atm) by Volume (L). Solid line: from 4.89 at 5 down to 0.49 at 50. Dashed line: from 4.89 at 10 down to 0.98 at 50. 1.22 at 20 and 2.45 at 10. Marked: 298 K and 596 K.](./assets/diagrams/ideal-gases-kmt-and-real-gases-picture-1.svg)

## Why it works

**Kinetic molecular theory**, KMT, explains the law with molecules that move at random in straight lines, take up no room, do not attract each other, and lose no energy overall in collisions. Their average kinetic energy of flight is proportional to the kelvin temperature. Pressure is the push of hits on the walls. Hits come more often with more molecules, faster ones or a smaller box, and faster ones hit harder. So for one gas, pressure follows the number of molecules times speed squared, over volume. Speed squared goes with T, so P is proportional to [[nT|V]]. Heavier molecules are slower by exactly enough to keep R the same for every gas.

## The rule

PV = nRT, with T in kelvins and R = 0.08206 L·atm/(mol·K), the same constant as 8.314 J/(mol·K). When a fixed amount of gas goes from state 1 to state 2, nR cancels and [[P_{1}V_{1}|T_{1}]] = [[P_{2}V_{2}|T_{2}]]. Writing n as mass over molar mass, n = [[m|M]], and density as d = [[m|V]], gives the molar mass of a gas from its density: M = [[dRT|P]]. Expect a real gas to stray from the law at high pressure, where the molecules' own volume matters, and at low temperature, where their attractions do.

## How to do it

1. Write down P, V, n and T with their units, and mark the one you want.
2. Convert T to kelvins by adding 273.15, V to liters, P to atmospheres (the full pressure: a tire gauge reads only what is above the air outside, so add the pressure of that air, about 1 atm at sea level), and grams to moles.
3. If the gas is described once, solve PV = nRT for the letter you want, then put in the numbers.
4. If the same gas is described twice, and no gas gets in, gets out, forms or turns to liquid, write [[P_{1}V_{1}|T_{1}]] = [[P_{2}V_{2}|T_{2}]] and cancel whatever stays the same.
5. Ask whether the answer moved the right way: squeezing at one temperature, or heating at one volume, raises the pressure.

## Table

```quarry-table
head:
- Held fixed
- What is left of the law
- Its older name
rows:
- - n and T
  - P_{1}V_{1} = P_{2}V_{2}
  - Boyle's law
- - n and P
  - '[[V_{1}|T_{1}]] = [[V_{2}|T_{2}]]'
  - Charles's law
- - n and V
  - '[[P_{1}|T_{1}]] = [[P_{2}|T_{2}]]'
  - Gay-Lussac's law
- - P and T
  - '[[V_{1}|n_{1}]] = [[V_{2}|n_{2}]]'
  - Avogadro's law
```

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/example
title: A capped steel bottle in a hot car
q: A 1.50 L steel bottle with nothing but air in it is capped in a kitchen at 1.00 atm and 20.0 °C. (a) How many moles of air are inside? (b) Left in a car, the bottle warms to 55.0 °C. What is the pressure inside? The steel does not stretch.
steps:
- do: T_{1} = 20.0 + 273.15 = 293.15 K and T_{2} = 55.0 + 273.15 = 328.15 K.
  because: The law counts temperature from absolute zero.
- do: n = [[PV|RT]] = [[(1.00)(1.50)|(0.08206)(293.15)]] = 0.0624 mol.
  because: In the kitchen P, V and T are all known, so the law gives n.
- do: P_{2} = P_{1} × [[T_{2}|T_{1}]] = 1.00 atm × [[328.15|293.15]] = 1.12 atm.
  because: The cap fixes n and the steel fixes V, so pressure follows the kelvin temperature.
a: |-
  (a) 0.0624 mol
  (b) 1.12 atm
check: 'Use the law once more in the car: P = [[(0.0624)(0.08206)(328.15)|1.50]] ≈ 1.12 atm.'
```

## The trap

Putting degrees Celsius into a gas law. From 20 °C to 40 °C the pressure in a rigid tank rises by the factor [[313|293]] = 1.07, not by 2. Convert every temperature to kelvins before you do anything else.

## Other ways to see it

```quarry-ways
- label: As hits on a wall
  text: A door 1 m wide and 2 m high has an area of 2 m². Air at 1 atm hits each side of it with a push of about 200,000 newtons, the weight of 20 metric tons. Nothing moves, because the hits on the two sides balance. Take the air away on one side, and the whole push of about 200,000 newtons acts from the other, far more than an ordinary door can stand.
- label: As a product that holds still
  text: Keep 1.00 mol at 298 K. Pressure times volume is 24.5 L·atm whatever the volume is. Multiply the two numbers in any column of the table and you get it, to within rounding.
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
    caption: "1.00 mol of ideal gas at 298 K: when the volume doubles, the pressure halves."
- label: As the room a mole takes
  text: 'At 0 °C and 1.00 atm, V = [[nRT|P]] gives 22.4 L for 1.00 mol. At 25 °C it gives 24.5 L. The name of the gas is not in the equation: a mole of helium and a mole of carbon dioxide fill the same space, though the carbon dioxide has 11 times the mass.'
- label: As a model with a limit
  text: The law is about molecules that are far apart. Laboratories built for high pressure have measured nitrogen at 500 atm and 300 K. One mole fills 0.0675 L, where the law says 0.0492 L. That is 37 percent more. The lesson on real gases explains the gap.
```

## Common mistakes

```quarry-counter
- wrong: At the same n, V and T, carbon dioxide presses harder than helium because its molecules are heavier.
  why: Heavier molecules are slower at the same temperature. Each hit pushes harder, but there are fewer hits, and the two effects cancel.
  right: Both give P = [[nRT|V]], the same pressure.
- wrong: To make a gas behave ideally, cool it and squeeze it.
  why: That brings the molecules close together, where their size and their attractions count.
  right: Low pressure and high temperature bring a gas closest to ideal.
```

## Tips

- Match R to your units: 0.08206 with liters and atmospheres, 8.314 with joules.
- A mole of gas in a room takes about 24 L, so dividing liters by 24 is a quick check on a count of moles.
- STP, short for standard temperature and pressure, is used for two conditions: 0 °C with 1 atm, where a mole fills 22.4 L, and 0 °C with 1 bar, where it fills 22.7 L. A problem should say which one it means.

## Reminders

```quarry-remind
- skill: Kelvin temperature
  text: K = °C + 273.15, so 25 °C is 298.15 K.
- skill: Moles from grams
  text: 'n = [[m|M]]: 8.01 g of helium is [[8.01|4.003]] = 2.00 mol.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/ladder/rung-1-squeeze-at-one-temperature
  title: 'Rung 1: squeeze at one temperature'
  q: A syringe with a sealed tip holds 60.0 mL of air at 1.00 atm. The plunger is pushed in slowly until the air fills 24.0 mL, and the temperature stays the same. What is the pressure now?
  steps:
  - do: The air and its temperature do not change, so P_{1}V_{1} = P_{2}V_{2}.
    because: n, R and T cancel from both sides.
  - do: P_{2} = 1.00 atm × [[60.0 mL|24.0 mL]] = 2.50 atm.
    because: Both volumes are in milliliters, so the unit cancels without a conversion.
  a: "2.50 atm"
  check: "1.00 × 60.0 = 60.0 and 2.50 × 24.0 = 60.0."
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/ladder/rung-2-squeeze-and-warm-together
  title: 'Rung 2: squeeze and warm together'
  q: A hand pump holds 240. mL of air at 1.00 atm and 19.0 °C. One fast stroke squeezes it to 60.0 mL and warms it to 71.0 °C before any air leaves. What is the pressure?
  steps:
  - do: T_{1} = 292.15 K and T_{2} = 344.15 K.
    because: Add 273.15 to each.
  - do: Squeezing multiplies the pressure by [[240.|60.0]] = 4.00. Warming multiplies it by [[344.15|292.15]] = 1.178.
    because: Pressure rises as volume falls, and rises with kelvin temperature.
  - do: P_{2} = 1.00 atm × 4.00 × 1.178 = 4.71 atm.
    because: Both changes act on the same gas, so the factors multiply.
  a: "4.71 atm"
  check: '[[P_{1}V_{1}|T_{1}]] = [[240.|292.15]] ≈ 0.8215 and [[P_{2}V_{2}|T_{2}]] = [[4.71 × 60.0|344.15]] ≈ 0.821, in mL·atm/K.'
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/ladder/rung-3-name-a-gas-from-its-density
  title: 'Rung 3: name a gas from its density'
  q: In a laboratory, behind a safety screen because an empty bulb can shatter inward, a glass bulb of 250.0 mL is pumped empty, then filled with a noble gas at 0.982 atm and 24.0 °C. It gains 0.402 g. Which noble gas is it?
  steps:
  - do: d = [[0.402 g|0.2500 L]] = 1.608 g/L, and T = 297.15 K.
    because: Density is mass over volume, with the volume in liters.
  - do: M = [[dRT|P]] = [[(1.608)(0.08206)(297.15)|0.982]] = 39.9 g/mol.
    because: The liters, atmospheres and kelvins cancel and leave grams per mole.
  - do: Argon has a molar mass of 39.95 g/mol. Neon (20.18) and krypton (83.80) are far away.
    because: Each noble gas has its own molar mass.
  a: Argon
  check: 'By moles: n = [[(0.982)(0.2500)|(0.08206)(297.15)]] ≈ 0.01007 mol, and [[0.402|0.01007]] = 39.9 g/mol.'
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/ladder/rung-4-the-gas-that-stays-behind
  title: 'Rung 4: the gas that stays behind'
  q: A 5.00 L tank holds helium at 20.0 atm and 22 °C. It fills balloons to 2.50 L each at 1.05 atm, also at 22 °C, until the tank itself is down to 1.05 atm. Treat the helium as an ideal gas. How many balloons can it fill?
  steps:
  - do: The tank starts with PV = 20.0 × 5.00 = 100. L·atm.
    because: At one temperature PV = nRT makes PV a count of the gas.
  - do: At the end 1.05 × 5.00 = 5.25 L·atm stays in the tank.
    because: Gas stops flowing once both sides have the same pressure.
  - do: Each balloon takes 1.05 × 2.50 = 2.625 L·atm, and [[100. − 5.25|2.625]] = 36.1.
    because: Divide the gas that can leave by the gas in one balloon.
  a: "36 balloons"
  check: "36 balloons hold 36 × 2.625 = 94.5 L·atm. That leaves 5.5 L·atm in the tank, a little more than the 5.25 that must stay."
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/flash/what-is-r-when-pressure-is
  q: What is R when pressure is in atmospheres and volume in liters?
  a: "0.08206 L·atm/(mol·K)."
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/flash/a-rigid-tank-of-gas-goes
  q: A rigid tank of gas goes from 250 K to 500 K, and no gas gets in or out. What happens to its pressure?
  a: It doubles, because P follows T when n and V are fixed.
- id: general-chemistry/gases-solids-and-solutions/ideal-gases-kmt-and-real-gases/flash/how-do-you-get-a-gas-s
  q: How do you get a gas's molar mass from its density?
  a: M = [[dRT|P]], with d in grams per liter.
```
