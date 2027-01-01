---
id: a9d407e1-99d6-5818-aa05-da2b7d399124
slug: partial-pressures-and-gases-over-water
title: Mixed gases and partial pressures
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Mixed gases and partial pressures

## In plain words

The air around you presses with about 1 atmosphere, and air is a mixture. If the air is dry, nitrogen supplies about 0.78 atm of that, oxygen about 0.21 atm and argon about 0.01 atm. Each of these is a **partial pressure**: the pressure one gas of a mixture would have if it had the whole container to itself at the same temperature. Add the partial pressures and you get the total. This works because the molecules are too far apart to notice what kind their neighbors are. The share of the molecules that belong to one gas is its **mole fraction**, X. A gas that makes up 21 percent of the molecules supplies 21 percent of the pressure.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Gas
  - Share
  - Pressure
  rows:
  - - N₂
    - "78%"
    - "0.78 atm"
  - - O₂
    - "21%"
    - "0.21 atm"
  - - Ar
    - "1%"
    - "0.01 atm"
  - - All
    - "100%"
    - "1.00 atm"
  focus:
  - 4
caption: Dry air at 1.00 atm. Each gas supplies the share of the pressure that it has of the molecules, and the parts add up to the total.
```

![Values compared in marked rows](./assets/diagrams/partial-pressures-and-gases-over-water-picture-1.svg)

## Why it works

PV = nRT has no place for the name of a gas. In a mixture n is the total, so P_{total} = (n_{A} + n_{B})[[RT|V]]. Multiply out the bracket and there is one term for each gas, and each term is what that gas would give alone. Divide one term by the total and [[RT|V]] cancels, which leaves [[n_{A}|n_{total}]], the mole fraction. A gas collected over water is a mixture too. Water evaporates into the space above it until its vapor reaches a pressure set by the temperature, the vapor pressure of water. That part of the total is not your gas.

## The rule

**Dalton's law**: for thin gases that do not react with each other, P_{total} = P_{A} + P_{B} + ⋯. Each partial pressure is P_{A} = X_{A}P_{total}, where X_{A} = [[n_{A}|n_{total}]], and the mole fractions add up to 1. For a gas collected over water, once it holds all the water vapor it can, P_{gas} = P_{total} − P_{water}, with the vapor pressure of water taken at the same temperature.

## How to do it

1. Turn each gas's mass into moles, then add the moles.
2. Divide each gas's moles by the total to get its mole fraction.
3. Multiply each mole fraction by the total pressure. If the total is not given, find it from PV = nRT with the total moles.
4. For a gas over water, read the vapor pressure of water from the table and subtract it first.
5. Check that the partial pressures add up to the total.

## Table

```quarry-table
head:
- Temperature
- Vapor pressure of water
rows:
- - "20 °C"
  - "17.5 torr"
- - "21 °C"
  - "18.7 torr"
- - "22 °C"
  - "19.8 torr"
- - "23 °C"
  - "21.1 torr"
- - "24 °C"
  - "22.4 torr"
- - "25 °C"
  - "23.8 torr"
- - "26 °C"
  - "25.2 torr"
```

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/example
title: Helium and oxygen in one tank
q: An 8.00 L tank holds 0.640 mol of helium and 0.160 mol of oxygen at 25.0 °C. Find the total pressure and the partial pressure of each gas.
steps:
- do: n_{total} = 0.640 + 0.160 = 0.800 mol.
  because: The total pressure depends on all the molecules.
- do: P_{total} = [[nRT|V]] = [[(0.800)(0.08206)(298.15)|8.00]] = 2.45 atm.
  because: T = 25.0 + 273.15 = 298.15 K.
- do: X_{He} = [[0.640|0.800]] = 0.800 and X_{O₂} = [[0.160|0.800]] = 0.200.
  because: A mole fraction is one gas's moles over the total.
- do: P_{He} = 0.800 × 2.45 = 1.96 atm and P_{O₂} = 0.200 × 2.447 = 0.489 atm.
  because: Each gas supplies its share. With one more digit the total is 2.447, and that keeps the last digit right.
a: |-
  Total: 2.45 atm
  Helium: 1.96 atm
  Oxygen: 0.489 atm
check: 'Treat the oxygen as if it were alone: [[(0.160)(0.08206)(298.15)|8.00]] ≈ 0.489 atm. And 1.96 + 0.489 = 2.45.'
```

## The trap

Using the total pressure for a gas collected over water. The jar holds water vapor as well, so subtract its pressure, 19.8 torr at 22 °C, before you find the moles.

## Other ways to see it

```quarry-ways
- label: As gauges on separate boxes
  text: Take a box of dry air at 1.00 atm and remove only the oxygen, with the volume and the temperature unchanged. A gauge that reads absolute pressure falls to 0.79 atm. The nitrogen and the argon press as they did before. Let in helium until the gauge reads 1.00 atm again, and the helium has a partial pressure of 0.21 atm. The total is back, although it is no longer air.
- label: As a head count
  text: At one temperature every molecule in the box, light or heavy, adds the same average amount to the pressure. So you can count heads. If 1 molecule in 5 is oxygen, oxygen supplies 1 fifth of the pressure.
```

## Common mistakes

```quarry-counter
- wrong: Pumping argon into a rigid tank of oxygen, at one temperature, raises the oxygen's partial pressure.
  why: P_{A} = n_{A}[[RT|V]], and the oxygen's moles, the volume and the temperature are all the same as before.
  right: The oxygen's partial pressure does not change. The total rises, and oxygen's mole fraction falls.
- wrong: A gas that is 20 percent of the mass supplies 20 percent of the pressure.
  why: Pressure counts molecules, not grams.
  right: Convert to moles first. The mole fraction sets the share.
```

## Tips

- The last mole fraction is 1 minus the others.
- Warmer water gives more vapor, so match the temperature when you read the table: 17.5 torr at 20 °C, but 23.8 torr at 25 °C.

## Reminders

```quarry-remind
- skill: Torr and atmospheres
  text: "760 torr = 1 atm, so 728.2 torr is [[728.2|760]] = 0.9582 atm."
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/ladder/rung-1-from-a-share-to-a-pressure
  title: 'Rung 1: from a share to a pressure'
  q: A mixture at 3.00 atm is carbon dioxide and nitrogen. The mole fraction of carbon dioxide is 0.400. Find both partial pressures.
  steps:
  - do: P_{CO₂} = 0.400 × 3.00 atm = 1.20 atm.
    because: Mole fraction times total.
  - do: X_{N₂} = 1 − 0.400 = 0.600, so P_{N₂} = 0.600 × 3.00 atm = 1.80 atm.
    because: The mole fractions add up to 1.
  a: |-
    CO₂: 1.20 atm
    N₂: 1.80 atm
  check: "1.20 + 1.80 = 3.00."
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/ladder/rung-2-masses-that-mislead
  title: 'Rung 2: masses that mislead'
  q: A tank at 1.60 atm holds 6.40 g of oxygen (32.00 g/mol) and 0.800 g of helium (4.003 g/mol). Find each partial pressure.
  steps:
  - do: 'O₂: [[6.40|32.00]] = 0.200 mol. He: [[0.800|4.003]] = 0.200 mol.'
    because: Pressure counts molecules, so turn grams into moles.
  - do: Each mole fraction is [[0.200|0.400]] = 0.500.
    because: The moles are equal, though the masses are 8 to 1.
  - do: Each partial pressure is 0.500 × 1.60 atm = 0.800 atm.
    because: Equal shares of the total.
  a: "0.800 atm each"
  check: "0.800 + 0.800 = 1.60."
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/ladder/rung-3-a-gas-collected-over-water
  title: 'Rung 3: a gas collected over water'
  q: Oxygen from a reaction bubbles into a jar over water at 22 °C. The gas in the jar fills 215 mL at a total pressure of 748.0 torr. The vapor pressure of water at 22 °C is 19.8 torr. How many moles of oxygen are there?
  steps:
  - do: P_{O₂} = 748.0 − 19.8 = 728.2 torr.
    because: At 22 °C the table gives 19.8 torr for water vapor.
  - do: '[[728.2|760]] = 0.9582 atm, V = 0.215 L and T = 295.15 K.'
    because: R = 0.08206 needs atmospheres, liters and kelvins.
  - do: n = [[PV|RT]] = [[(0.9582)(0.215)|(0.08206)(295.15)]] = 0.00851 mol.
    because: Only the oxygen's own pressure goes in.
  a: "0.00851 mol"
  check: Water is 19.8 ÷ 748.0 = 2.6% of the wet gas, so oxygen is 97.4% of it. The total pressure would give 0.00874 mol, and 0.974 × 0.00874 = 0.00851 mol.
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/ladder/rung-4-open-the-tap
  title: 'Rung 4: open the tap'
  q: A 1.50 L bulb of nitrogen at 2.80 atm is joined through a closed tap to a 4.50 L bulb of argon at 0.800 atm. The tap is opened, and the temperature stays the same. What is the final pressure?
  steps:
  - do: Each gas spreads through all 6.00 L.
    because: The gases do not react, so each one acts as if it were alone.
  - do: 'N₂: 2.80 × [[1.50|6.00]] = 0.700 atm. Ar: 0.800 × [[4.50|6.00]] = 0.600 atm.'
    because: At a fixed temperature, P_{1}V_{1} = P_{2}V_{2} for each gas.
  - do: P_{total} = 0.700 + 0.600 = 1.30 atm.
    because: Dalton's law adds the parts.
  a: "1.30 atm"
  check: 'PV counts the gas at one temperature: 2.80 × 1.50 + 0.800 × 4.50 = 7.80, and 1.30 × 6.00 = 7.80.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/flash/what-is-the-partial-pressure-of
  q: What is the partial pressure of a gas in a mixture?
  a: The pressure it would have if it had the whole container to itself at the same temperature.
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/flash/a-mixture-at-5-0-atm-is
  q: A mixture at 5.0 atm is 30 percent neon by moles. What is neon's partial pressure?
  a: "1.5 atm, because 0.30 × 5.0 = 1.5."
- id: general-chemistry/gases-solids-and-solutions/partial-pressures-and-gases-over-water/flash/what-do-you-subtract-for-a
  q: What do you subtract for a gas collected over water?
  a: The vapor pressure of water at that temperature.
```
