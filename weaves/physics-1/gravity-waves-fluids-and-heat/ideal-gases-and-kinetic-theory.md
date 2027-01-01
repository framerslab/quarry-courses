---
id: "258fdebd-1725-52ac-b134-9032446b4dca"
slug: ideal-gases-and-kinetic-theory
title: Ideal gases and kinetic theory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Ideal gases and kinetic theory

## In plain words

The air around you is mostly empty space. Tiny molecules fly through it, most of them faster than sound, and bounce off everything they meet. Each hit on a wall is a tiny push. There are so many hits that you notice only a steady pressure. Squeeze the same air into half the room at the same temperature, and every bit of wall is hit twice as often: the pressure doubles. Warm the air in a closed room, and they fly faster, so they hit harder and more often. That is what temperature means in a gas. It tells how much energy of flight a molecule has on average. A gas so thin that its molecules hardly affect one another between hits is called an **ideal gas**. The air in a room comes very close to one.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: 100
  xr:
  - 0.4
  - 4.4
  yr:
  - 0
  - 260
  points:
  - - 0.5
    - 200
    - "200 kPa"
  - - 1
    - 100
    - "100 kPa"
  - - 2
    - 50
    - "50 kPa"
  - - 4
    - 25
    - "25 kPa"
caption: The same gas at a steady temperature. The bottom axis is the volume in liters, the side axis the absolute pressure in kPa. Half the volume, twice the pressure.
```

![The graph of y = 100/x for x from 0.4 to 4.4.](./assets/diagrams/ideal-gases-and-kinetic-theory-picture-1.svg)

## Why it works

Put a molecule of mass m in a cube with sides of length L, with no other molecule in its way, and call the part of its velocity toward one wall v_{x}. (Hits between molecules shuffle their speeds, but in a gas that has settled the average stays as it is.) The wall turns that part around, a change of momentum of 2mv_{x}. Measured toward the wall and back, the molecule covers 2L at the speed v_{x}, so it hits this wall [[v_{x}|2L]] times each second. Momentum given each second is force: [[mv_{x}²|L]]. Divide by the wall's area L² and add all N molecules, and P = [[Nmv_{x}²|V]], where v_{x}² now stands for its average over all the molecules. The three directions share the motion equally, so PV = [[1|3]]Nmv², again with the average of v². Experiment says PV = Nk_{B}T, with a fixed number k_{B}. Put the two together, and on average [[1|2]]mv² = [[3|2]]k_{B}T.

## The rule

For an ideal gas PV = nRT. P is the absolute pressure in pascals, V the volume in m³, T the temperature in kelvins and R = 8.314 J/(mol·K). The amount n counts moles: one **mole** is 6.022 × 10^{23} molecules. Counted in single molecules, PV = Nk_{B}T with k_{B} = 1.381 × 10^{−23} J/K. The average kinetic energy of flight of a molecule is K_{avg} = [[3|2]]k_{B}T, whatever the gas. The **rms speed** is the root of the average of v²: v_{rms} = √{[[3RT|M]]}, where M is the mass in kilograms of one mole of that kind of molecule. In an ideal gas of single atoms, such as helium, this flight is all the energy there is: U = [[3|2]]nRT.

## How to do it

1. Turn every temperature into kelvins and every gauge pressure into an absolute one.
2. The same amount of gas before and after: write [[P_{1}V_{1}|T_{1}]] = [[P_{2}V_{2}|T_{2}]] and cross out what does not change. P and V may be in any units, as long as both sides use the same.
3. One state only: use PV = nRT with pascals and cubic meters. 1 liter is 0.001 m³.
4. For a speed, put M in kilograms: helium has 4.00 g in a mole, so M = 0.00400 kg/mol.

## Table

```quarry-table
head:
- Held steady
- What is left
- In words
rows:
- - Temperature
  - P_{1}V_{1} = P_{2}V_{2}
  - Half the volume, twice the pressure
- - Pressure
  - '[[V_{1}|T_{1}]] = [[V_{2}|T_{2}]]'
  - Hotter gas takes more room
- - Volume
  - '[[P_{1}|T_{1}]] = [[P_{2}|T_{2}]]'
  - Hotter gas in a closed can presses harder
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/example
title: Why the jar will not open
q: An empty, dry jar is closed while the air in it is at 85 °C and 101.3 kPa. It cools to 20 °C. What is the pressure inside then, and with what net force does the outside air press on the lid, which has an area of 38 cm²?
steps:
- do: T_{1} = 85 + 273.15 = 358.15 K and T_{2} = 20 + 273.15 = 293.15 K.
  because: The law counts temperature from absolute zero.
- do: P_{2} = P_{1}[[T_{2}|T_{1}]] = 101.3 × [[293.15|358.15]] ≈ 82.9 kPa.
  because: The jar is closed and stiff, so n and V stay the same.
- do: The outside presses with 101.3 − 82.9 = 18.4 kPa more than the inside.
  because: Only the difference pushes the lid.
- do: F = 18,400 × 0.0038 ≈ 70 N.
  because: "38 cm² is 0.0038 m²."
a: |-
  About 82.9 kPa
  About 70 N, pressing the lid on
check: The kelvin temperature fell by 65 ÷ 358.15 ≈ 18.15%, and 18.15% of 101.3 kPa is about 18.4 kPa. That is 1.84 N on each cm², and 38 × 1.84 ≈ 70 N.
```

## The trap

Putting °C into PV = nRT. From 20 °C to 40 °C looks like twice as hot, but in kelvins it goes from 293 to 313, only 7% more. The pressure in a closed can rises by those 7%, not to twice its value.

## Other ways to see it

```quarry-ways
- label: As tennis balls against a door
  text: Throw tennis balls at a door, a hundred every second. The door does not feel single hits any more but one steady push. Now throw every ball twice as fast from inside a small room, so that each comes back in half the time. Each hit is twice as hard, and there are twice as many. The push is four times as large, which is why speed enters squared.
- label: By changing one thing at a time
  text: 'Start with a closed can of gas. Twice as much gas in the same can: twice the hits, twice the pressure. Twice the volume for the same gas: half the pressure. Twice the temperature in kelvins: twice the pressure. PV = nRT holds all three in one line.'
  visual:
    kind: value_rows
    params:
      headings:
      - Change
      - Pressure
      rows:
      - - "2 × the gas"
        - "2 times"
      - - "2 × the volume"
        - half
      - - "2 × the kelvins"
        - "2 times"
      focus: []
    caption: Each row changes one thing and leaves the other two as they were.
- label: From energy to speed
  text: 'On average [[1|2]]mv² = [[3|2]]k_{B}T, so v² = [[3k_{B}T|m]]. Multiply the top and the bottom by the number of molecules in a mole. On top k_{B} turns into R, which is the same constant counted for a whole mole. On the bottom m turns into M, the mass of a mole. The root is the speed: √{[[3RT|M]]}.'
```

## Common mistakes

```quarry-counter
- wrong: At the same temperature, heavier molecules have more kinetic energy.
  why: '[[3|2]]k_{B}T has no mass in it. The heavier molecules make up for their mass by flying slower.'
  right: Same temperature, same average energy of flight, different speeds.
- wrong: A liter of a heavy gas holds more molecules than a liter of a light one.
  why: N = [[PV|k_{B}T]] has no mass in it either.
  right: At the same temperature and pressure, equal volumes hold equally many molecules. The liter of the heavy gas has more mass, because each of its molecules has.
```

## Tips

- Room temperature is about 293 K. One degree more is about a third of a percent, so gas pressures change little in everyday warmth.
- Check the direction first: warmer means more pressure or more room, never less of both.
- Use U = [[3|2]]nRT for single atoms only. Molecules of two or more atoms, like those of air, also spin, so the same gas temperature takes more energy.

## Reminders

```quarry-remind
- skill: Linear momentum and impulse
  text: A force is momentum given each second. A ball that bounces straight back at the same speed changes its momentum by 2mv.
- skill: Temperature, heat, and thermal expansion
  text: Kelvins are °C plus 273.15. At 0 K the molecules of an ideal gas would have no energy of flight left.
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/ladder/rung-1-a-blocked-pump
  title: 'Rung 1: a blocked pump'
  q: On paper, a strong cylinder, closed at one end, holds 90 cm³ of air at 101.3 kPa under a piston. The piston is pushed in slowly until 36 cm³ are left. The air stays at the temperature of the room. What is its pressure?
  steps:
  - do: P_{1}V_{1} = P_{2}V_{2}.
    because: No air escapes and the temperature is steady, so n and T cancel.
  - do: P_{2} = 101.3 × [[90|36]] = 101.3 × 2.5 ≈ 253 kPa.
    because: The cubic centimeters cancel.
  a: About 253 kPa absolute
  check: "253 × 36 ≈ 9,110 and 101.3 × 90 ≈ 9,120, equal within rounding."
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/ladder/rung-2-count-the-molecules
  title: 'Rung 2: count the molecules'
  q: A party balloon holds 5.0 liters of gas at 110 kPa and 22 °C. How many moles is that, and how many molecules?
  steps:
  - do: PV = 110,000 × 0.0050 = 550 J, and T = 295.15 K.
    because: Pascals times cubic meters give joules, as R needs.
  - do: n = [[PV|RT]] = [[550|8.314 × 295.15]] ≈ 0.224 mol.
    because: Solve PV = nRT for n. Which gas it is does not matter.
  - do: N = 0.224 × 6.022 × 10^{23} ≈ 1.35 × 10^{23}.
    because: Each mole holds 6.022 × 10^{23} molecules.
  a: |-
    About 0.224 mol
    About 1.35 × 10^{23} molecules
  check: '[[PV|k_{B}T]] = [[550|1.381 × 10^{−23} × 295.15]] ≈ 1.35 × 10^{23}.'
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/ladder/rung-3-weigh-the-air
  title: 'Rung 3: weigh the air'
  q: One mole of air has a mass of 0.0290 kg. What is the mass of 1 m³ of air at 20 °C and 101.3 kPa?
  steps:
  - do: n = [[101,300 × 1|8.314 × 293.15]] ≈ 41.6 mol.
    because: This is how much gas fits into 1 m³ under these conditions.
  - do: m = 41.6 × 0.0290 ≈ 1.2 kg.
    because: Moles times the mass of one mole.
  a: About 1.2 kg
  check: 'This is the density in the table of the lesson on pressure and depth: 1.2 kg/m³ for air at 20 °C.'
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/ladder/rung-4-helium-and-nitrogen
  title: 'Rung 4: helium and nitrogen'
  q: A tank at 20 °C holds helium, with 4.00 g in a mole, and nitrogen, with 28.0 g in a mole. Which particles have more energy of flight on average, the single helium atoms or the nitrogen molecules? What are the two rms speeds?
  steps:
  - do: The average energies are equal.
    because: K_{avg} = [[3|2]]k_{B}T, and both gases have the same T. The mass does not appear.
  - do: "3RT = 3 × 8.314 × 293.15 ≈ 7,312 J/mol."
    because: Both speeds need it.
  - do: 'Helium: √{[[7,312|0.00400]]} ≈ 1,350 m/s. Nitrogen: √{[[7,312|0.0280]]} ≈ 511 m/s.'
    because: M goes in as kilograms for each mole.
  a: |-
    Neither: the averages are equal
    About 1,350 m/s and 511 m/s
  check: Nitrogen is 7.00 times as heavy, so its speed is smaller by √7 ≈ 2.65, and 1,350 ÷ 2.65 ≈ 510.
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/ladder/rung-5-a-tank-in-the-sun
  title: 'Rung 5: a tank in the sun'
  q: The gauge on a steel air tank, whose own expansion can be left out, reads 240 kPa in the morning, at 15 °C. By afternoon the tank is at 45 °C. The air outside stays at 101.3 kPa. What does the gauge read then?
  steps:
  - do: P_{1} = 240 + 101.3 = 341.3 kPa absolute.
    because: The law needs the full pressure, and a gauge leaves out the air's share.
  - do: P_{2} = 341.3 × [[318.15|288.15]] ≈ 376.8 kPa.
    because: The tank keeps its gas and its volume, so P goes with T in kelvins.
  - do: The gauge reads 376.8 − 101.3 ≈ 276 kPa.
    because: Turn the result back into what a gauge shows.
  a: About 276 kPa
  check: The temperature rose by 30 ÷ 288 ≈ 10.4%. 10.4% of 341.3 is about 35.5, and 240 + 35.5 ≈ 276.
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/flash/the-kelvin-temperature-of-a-gas
  q: The kelvin temperature of a gas becomes 4 times as high. What happens to the rms speed of its molecules?
  a: It doubles, because v_{rms} = √{[[3RT|M]]} goes with the square root of T.
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/flash/why-does-a-gas-press-on
  q: Why does a gas press on the walls around it?
  a: Its molecules bounce off them. Each hit gives the wall a little momentum, and very many hits a second make a steady push.
- id: physics-1/gravity-waves-fluids-and-heat/ideal-gases-and-kinetic-theory/flash/a-gas-is-warmed-from-300
  q: A gas is warmed from 300 K to 360 K at a steady pressure. By what factor does its volume grow?
  a: 'By 1.2, because the volume goes with the kelvin temperature: [[360|300]] = 1.2.'
```
