---
id: "60444598-e1bd-5379-8c48-fa027daf0e0e"
slug: calorimetry-and-heating-curves
title: Calorimetry and heating curves
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Calorimetry and heating curves

## In plain words

Water can act as a heat meter. Let a reaction happen in an insulated cup of water, read how far the thermometer moves, and you know how much heat the reaction gave or took. That is **calorimetry**. The reacting chemicals are the **system**, and the water and everything else around them are the **surroundings**. A reaction that warms the water has given out heat and is **exothermic**. One that cools the water has taken heat in and is **endothermic**. Heat does not always change a temperature. While ice melts in a stirred glass of water, the heat goes into freeing molecules from the ice, and the thermometer stays at 0 °C. A **heating curve**, which plots temperature against heat added, shows melting as a flat stretch.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - q: 0
        T: -20
      - q: 0.76
        T: 0
      - q: 6.77
        T: 0
      - q: 14.3
        T: 100
      - q: 54.95
        T: 100
      - q: 55.7
        T: 120
    layer:
    - mark: line
      encoding:
        x:
          field: q
          type: quantitative
          title: Heat added, kJ
        "y":
          field: T
          type: quantitative
          title: Temperature, °C
    - data:
        values:
        - q: 7.5
          T: -20
          label: ice melts
        - q: 34
          T: 102
          label: water boils
        - q: 21
          T: 48
          label: water warms
      mark: text
      encoding:
        x:
          field: q
          type: quantitative
        "y":
          field: T
          type: quantitative
        text:
          field: label
caption: Heating 1 mole of water, 18.02 g, from ice at −20 °C to steam at 120 °C. The flat stretch at 0 °C is melting, 6.01 kJ. The long flat stretch at 100 °C is boiling, 40.65 kJ.
```

![Temperature, °C by Heat added, kJ. −20 at 0, 0 at 0.76, 0 at 6.77, 100 at 14.3, 100 at 54.95 and 120 at 55.7. Marked: ice melts, water boils and water warms.](./assets/diagrams/calorimetry-and-heating-curves-picture-1.svg)

## Why it works

Energy is never lost, so the heat that leaves the reaction in an insulated cup is the heat that enters the water, with the opposite sign. In an open cup the pressure stays constant, and the heat of a change at constant pressure, when the only work is pushing back the air, has its own name: the **enthalpy change**, ΔH. Dividing it by the moles that reacted turns one experiment into a number that anyone can compare. On a heating curve, a slope means the heat is speeding the molecules up. A flat stretch means it is pulling them apart. Boiling separates them almost completely, so it takes 40.65 kJ a mole, while melting takes 6.01 kJ.

## The rule

In an insulated cup at constant pressure, if the cup itself takes in almost no heat, q_{rxn} = −m c ΔT, where m, c and ΔT belong to the whole solution, and ΔH = [[q_{rxn}|n]], with n the moles of the limiting reactant, so ΔH comes out per mole of it. (For the equation as written, multiply by its coefficient.) In a sealed calorimeter that trades no heat with the room, q_{rxn} = −C_{cal} ΔT, where C_{cal} is the heat that warms the whole device by 1 °C. On a heating curve, use q = m c ΔT on a slope. On a flat stretch, multiply the moles by ΔH_{fus}, the heat that melts 1 mole, or by ΔH_{vap}, the heat that boils 1 mole away. Freezing and condensing give the same amounts back, with a minus sign.

## How to do it

1. Decide what is the system and what are the surroundings, and find ΔT of the surroundings.
2. Cup: multiply the total mass of the mixed solution by c and ΔT. For a dilute solution take c = 4.18 J/(g·°C) and 1.00 g for each mL. Sealed calorimeter: multiply C_{cal} by ΔT.
3. Change the sign to get q_{rxn}, and change joules to kilojoules.
4. Find the limiting reactant and divide q_{rxn} by its moles.
5. Heating curve: split the trip where the substance melts or boils. Use m c ΔT on each slope and n ΔH on each flat stretch, write every piece in kJ, and add.

## Table

```quarry-table
head:
- Part of the trip, for water at 1 atm
- Heat
- What the heat does
rows:
- - Ice, water or steam gets warmer
  - m c ΔT
  - Speeds the molecules up
- - Ice melts at 0 °C
  - n ΔH_{fus}, 6.01 kJ/mol
  - Frees molecules from the solid
- - Water boils at 100 °C
  - n ΔH_{vap}, 40.65 kJ/mol
  - Separates the molecules into a gas
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/example
title: An acid and a base in a cup
q: "75.0 mL of 0.600 M nitric acid and 50.0 mL of 0.800 M potassium hydroxide, both at 21.3 °C, are mixed in an insulated cup by someone in goggles and gloves, because both burn skin. The solution warms to 25.6 °C. Take c = 4.18 J/(g·°C) and 1.00 g for each mL. Find ΔH for HNO₃(aq) + KOH(aq) → KNO₃(aq) + H₂O(l), per mole."
steps:
- do: 'Heat gained by the solution: 125 · 4.18 · 4.3 = 2,247 J = 2.25 kJ.'
  because: The two solutions mix, so the mass is 75.0 + 50.0 = 125 g, and ΔT = 25.6 − 21.3 = 4.3 °C.
- do: q_{rxn} = −2.25 kJ.
  because: What the solution gained, the reaction gave out.
- do: 'Acid: 0.0750 · 0.600 = 0.0450 mol. Base: 0.0500 · 0.800 = 0.0400 mol. The base is the limiting reactant.'
  because: They react one to one, and there is less base.
- do: ΔH = [[−2.25 kJ|0.0400 mol]] = −56 kJ/mol.
  because: Only 0.0400 mol of each reacted.
a: ΔH = −56 kJ/mol, exothermic
check: Tables give −55.8 kJ for each mole of water formed from H⁺ and OH⁻. That predicts 0.0400 · 55.8 = 2.23 kJ and a rise of 2,232 ÷ (125 · 4.18) = 4.27 °C, close to the 4.3 °C read.
```

## The trap

Keeping the water's sign for the reaction. When the thermometer rises, the water's q is positive and the reaction's q and ΔH are negative.

## Other ways to see it

```quarry-ways
- label: As two accounts
  text: The chemicals and the water each hold an account, and heat is the money that passes between them. What one account loses the other gains. The thermometer gives you the temperature of the water, and from it you work out the water's account. Write the opposite sign for the chemicals.
- label: From the reaction's side
  text: 'In an insulated cup at constant pressure, take the reaction''s point of view. Water warmer: heat came out of the reaction, ΔH is negative, exothermic. Water cooler: heat went into the reaction, ΔH is positive, endothermic.'
- label: Along the heating curve
  text: Follow 1 mole of water in the picture. Warming the ice takes 0.76 kJ, melting 6.01, warming the water 7.53, boiling 40.65 and warming the steam 0.75. That is 55.7 kJ in all, and boiling alone is nearly three quarters of it.
```

## Going further

```quarry-parts
- title: The sealed calorimeter
  plain: 'To measure a fuel or a food, trained people burn it in oxygen inside a strong steel vessel that sits in water. The vessel is built for the pressure. Any other closed container could burst. This device is called a bomb calorimeter. Its volume cannot change. The device is calibrated first: a substance with a known heat of burning, often benzoic acid, is burned in it, and that gives C_{cal}. A food is then burned the same way.'
  facts:
  - 'The first law of thermodynamics: ΔE = q + w. The energy E of a system changes by the heat q put into it and the work w done on it.'
  - In a rigid sealed vessel, with no electrical or stirring work to speak of, nothing is pushed, so w = 0 and the heat measured is ΔE. At constant pressure the heat is ΔH. For a food or a fuel the two are close.
  - In food energy, 1 food Calorie is 1 kcal, which is 4.184 kJ. A label counts what the body can use, which is less than the bomb calorimeter finds, partly because some food is not digested.
  example:
    id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/parts/the-sealed-calorimeter/example
    title: An oat cracker
    q: A 1.50 g piece of oat cracker is burned in a sealed calorimeter with C_{cal} = 10.0 kJ/°C. The temperature rises from 22.80 °C to 25.30 °C. How much heat does 1 gram give out, in kJ and in food Calories?
    steps:
    - do: q_{rxn} = −10.0 · (25.30 − 22.80) = −25.0 kJ.
      because: The device gained 25.0 kJ, so the cracker gave out 25.0 kJ.
    - do: "25.0 ÷ 1.50 = 16.7 kJ for each gram."
      because: Divide by the mass that burned.
    - do: "25.0 ÷ 1.50 ÷ 4.184 = 3.98 food Calories for each gram."
      because: "1 food Calorie is 4.184 kJ."
    a: "16.7 kJ a gram, or 3.98 food Calories a gram"
    check: "25.0 ÷ 1.50 ≈ 16.67 and 16.67 ÷ 4.184 ≈ 3.98. The 25.0 kJ warm the device by 25.0 ÷ 10.0 = 2.50 °C, the rise that was read."
- title: A trip along a heating curve
  plain: Before you calculate, mark every border the trip crosses. For water at 1 atm the borders are 0 °C and 100 °C. Cut the trip at each one, and you see how many pieces there are to add.
  facts:
  - 'From ice at −10 °C to water at 40 °C the trip meets one border, so it has three pieces: warm the ice, melt it, warm the water.'
  - From ice at −10 °C to steam at 110 °C it meets both, so it has five pieces.
  - Cooling runs the same pieces backward, each with a minus sign.
  example:
    id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/parts/a-trip-along-a-heating-curve/example
    title: From the freezer to warm water
    q: How much heat turns 54.0 g of ice at −10.0 °C into water at 40.0 °C? Use 2.10 J/(g·°C) for ice, 4.18 J/(g·°C) for water and 6.01 kJ/mol for melting.
    steps:
    - do: 'Warm the ice: 54.0 · 2.10 · 10.0 = 1,134 J = 1.13 kJ.'
      because: First slope, from −10.0 to 0 °C.
    - do: 'Melt it: 54.0 ÷ 18.02 = 3.00 mol, and 3.00 · 6.01 = 18.0 kJ.'
      because: A flat stretch uses moles.
    - do: 'Warm the water: 54.0 · 4.18 · 40.0 = 9,029 J = 9.03 kJ.'
      because: Second slope, from 0 to 40.0 °C.
    - do: "1.13 + 18.0 + 9.03 = 28.2 kJ."
      because: Every piece is in kJ, so they add.
    a: "28.2 kJ"
    check: 'In joules, with each piece rounded only to the whole joule: 1,134 + 18,010 + 9,029 = 28,173 J. Melting is 64% of it.'
```

## Common mistakes

```quarry-counter
- wrong: In the worked example, m is 75.0 g, the mass of the acid.
  why: Both solutions end at the same temperature, so both take in heat.
  right: m = 75.0 + 50.0 = 125 g.
- wrong: Warming the ice takes 1,134 and melting it takes 18.0, so together they take 1,152 kJ.
  why: The first number is in joules and the second in kilojoules.
  right: "1.13 kJ + 18.0 kJ = 19.1 kJ."
```

## Tips

- Say it in words before you write a sign: the water warmed, so the reaction gave out heat, so ΔH is negative.
- On a slope use grams, on a flat stretch use moles.

## Reminders

```quarry-remind
- skill: Limiting reactants
  text: The limiting reactant is the one that runs out first. It decides how many moles react.
- skill: Moles from molarity
  text: 'n = M · V, with V in liters: 50.0 mL of 0.800 M holds 0.0500 · 0.800 = 0.0400 mol.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/ladder/rung-1-a-salt-that-cools-the-water
  title: 'Rung 1: a salt that cools the water'
  q: A salt dissolves in water in an insulated cup, making 120 g of solution. The temperature falls from 22.4 °C to 17.9 °C. Take c = 4.18 J/(g·°C). Find q for the dissolving, and say whether it is exothermic or endothermic.
  steps:
  - do: 'Solution: 120 · 4.18 · (17.9 − 22.4) = −2,257 J.'
    because: ΔT is −4.5 °C, so the solution lost heat.
  - do: q_{rxn} = +2,257 J, about +2.3 kJ.
    because: The dissolving salt took in what the solution lost.
  a: q = +2.3 kJ, endothermic
  check: "2,257 ÷ (120 · 4.18) = 4.5 °C, the fall on the thermometer. A solution that gets colder fits a change that takes heat in."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/ladder/rung-2-calibrate-the-calorimeter
  title: 'Rung 2: calibrate the calorimeter'
  q: Benzoic acid gives out 26.43 kJ a gram when it burns. Burning 1.25 g of it warms a sealed calorimeter from 23.10 °C to 26.40 °C. Find C_{cal}.
  steps:
  - do: 'Heat given out: 1.25 · 26.43 = 33.0 kJ.'
    because: Mass times the heat for each gram.
  - do: ΔT = 26.40 − 23.10 = 3.30 °C.
    because: Final minus initial.
  - do: C_{cal} = 33.0 ÷ 3.30 = 10.0 kJ/°C.
    because: C_{cal} is the heat for each degree of warming.
  a: "10.0 kJ/°C"
  check: "10.0 · 3.30 = 33.0 kJ, the heat the acid gave out."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/ladder/rung-3-boil-the-water-away
  title: 'Rung 3: boil the water away'
  q: Compare the heat that warms 27.0 g of water from 20.0 °C to 100.0 °C with the heat that then boils all of it away.
  steps:
  - do: 'Warming: 27.0 · 4.18 · 80.0 = 9,029 J = 9.03 kJ.'
    because: A slope, so m c ΔT.
  - do: 'Boiling: 27.0 ÷ 18.02 = 1.498 mol, and 1.498 · 40.65 = 60.9 kJ.'
    because: A flat stretch, so n ΔH_{vap}.
  - do: "60.9 ÷ 9.03 = 6.7."
    because: Divide to compare.
  a: "9.03 kJ to warm it and 60.9 kJ to boil it away, about 6.7 times as much"
  check: 'For 1 g: warming takes 4.18 · 80.0 = 334.4 J and boiling 40,650 ÷ 18.02 = 2,256 J, and 2,256 ÷ 334.4 = 6.7.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/ladder/rung-4-predict-the-thermometer
  title: 'Rung 4: predict the thermometer'
  q: "80.0 mL of 0.750 M HCl is mixed with 120.0 mL of 0.400 M NaOH in an insulated cup, both at 20.0 °C (a job for goggles and gloves). The reaction gives out 55.8 kJ for each mole of water formed. Take c = 4.18 J/(g·°C) and 1.00 g for each mL. What will the thermometer read?"
  steps:
  - do: 'Acid: 0.0800 · 0.750 = 0.0600 mol. Base: 0.1200 · 0.400 = 0.0480 mol. So 0.0480 mol of water forms.'
    because: The base is the limiting reactant.
  - do: 'Heat given out: 0.0480 · 55.8 = 2.68 kJ = 2,680 J.'
    because: Moles times the heat for each mole.
  - do: ΔT = 2,680 ÷ (200 · 4.18) = 3.2 °C.
    because: The solution has a mass of 80.0 + 120.0 = 200 g and takes in all of the heat.
  a: "23.2 °C"
  check: "200 · 4.18 · 3.2 ≈ 2,675 J, close to the 2,680 J given out."
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/flash/the-water-in-the-cup-warms
  q: The water in the cup warms. Is the reaction's ΔH positive or negative?
  a: 'Negative: the reaction gave out heat.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/flash/what-does-a-flat-stretch-of
  q: What does a flat stretch of a heating curve show?
  a: A change of state. The heat goes into changing the state, and the temperature stays the same.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/calorimetry-and-heating-curves/flash/how-many-kilojoules-are-in-1
  q: How many kilojoules are in 1 food Calorie?
  a: "4.184 kJ."
```
