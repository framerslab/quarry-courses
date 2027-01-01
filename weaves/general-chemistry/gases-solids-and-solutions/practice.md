---
id: d874a0fc-9b03-5ed9-9ba8-42e9e3f429eb
slug: practice
title: 'Gases, solids, and solutions: practice'
version: "1.0.0"
contentType: exercise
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
---

# Gases, solids, and solutions: practice

## Worked examples

```quarry-examples
- id: general-chemistry/gases-solids-and-solutions/example/a-reaction-measured-by-its-gas
  title: A reaction measured by its gas
  q: 'In goggles, because the acid burns skin and eyes, and with no flame near, because hydrogen burns, 0.0850 g of magnesium (24.31 g/mol) reacts completely with acid: Mg(s) + 2 HCl(aq) → MgCl₂(aq) + H₂(g). The hydrogen is collected over water at 23 °C, where the vapor pressure of water is 21.1 torr, and a total pressure of 752.0 torr. How many milliliters of gas are in the tube?'
  steps:
  - do: 'Mg: [[0.0850|24.31]] = 0.003497 mol, so 0.003497 mol of H₂ forms.'
    because: The equation gives 1 mol of H₂ for 1 mol of Mg.
  - do: P_{H₂} = 752.0 − 21.1 = 730.9 torr = [[730.9|760]] = 0.9617 atm.
    because: At 23 °C water vapor supplies 21.1 torr.
  - do: V = [[nRT|P]] = [[(0.003497)(0.08206)(296.15)|0.9617]] = 0.0884 L = 88.4 mL.
    because: The hydrogen fills the whole tube at its own partial pressure.
  a: "88.4 mL"
  check: 'At 23 °C and 1 atm a mole fills 0.08206 × 296.15 = 24.3 L, so the hydrogen alone would fill 0.0850 L at 1 atm. Divide by 0.9617 for the lower pressure: 0.0884 L.'
- id: general-chemistry/gases-solids-and-solutions/example/is-there-liquid-in-the-vessel
  title: Is there liquid in the vessel?
  q: A thought experiment, never one to try, because dry ice sealed in a container can burst it. A strong steel vessel of 2.00 L is pumped empty. Solid carbon dioxide (44.01 g/mol) is put in, and the vessel is closed and warmed to 25 °C. At that temperature carbon dioxide's liquid-gas border lies at 63.5 atm. On the border the gas holds 5.5 mol in each liter and the liquid holds 16 mol in each liter. Is there any liquid if the vessel holds (a) 44.0 g? (b) 880. g?
  steps:
  - do: (a) n = [[44.0|44.01]] = 1.00 mol, which is 0.500 mol in each liter. It is all gas.
    because: At 25 °C the gas can hold up to 5.5 mol in each liter before liquid appears.
  - do: P = [[(1.00)(0.08206)(298.15)|2.00]] = 12.2 atm.
    because: The gas is thin enough for the ideal law to be a fair estimate.
  - do: (b) n = [[880.|44.01]] = 20.0 mol, which is 10.0 mol in each liter.
    because: Twenty times as much in the same vessel.
  - do: "10.0 lies between 5.5 and 16, so the vessel holds liquid and gas together, and the pressure is 63.5 atm."
    because: Liquid and gas together sit on their border.
  a: |-
    (a) No. It is all gas, at about 12 atm.
    (b) Yes. Liquid and gas share the vessel at 63.5 atm.
  check: 'In (a) 12.2 atm is far below the border at 63.5 atm, as it must be for a gas. In (b), let x be the liters of liquid: 16x + 5.5(2.00 − x) = 20.0 gives x = 0.857 L of liquid and 1.143 L of gas, and 16 × 0.857 + 5.5 × 1.143 = 13.7 + 6.3 = 20.0 mol. The ideal law would mislead there: for gas at 5.5 mol in each liter it gives 5.5 × 0.08206 × 298.15 ≈ 135 atm, about twice the real 63.5 atm.'
- id: general-chemistry/gases-solids-and-solutions/example/one-solution-four-changes
  title: One solution, four changes
  q: "9.01 g of glucose (180.16 g/mol) is dissolved in 100.0 g of water at 25 °C, which makes 106 mL of solution. By how much does each of these change: the vapor pressure (23.8 torr for pure water), the boiling point, the freezing point, and what is the osmotic pressure?"
  steps:
  - do: 'Glucose: [[9.01|180.16]] = 0.0500 mol. Water: [[100.0|18.02]] = 5.55 mol. m = [[0.0500|0.1000]] = 0.500 mol/kg.'
    because: Every law here counts particles, and glucose stays whole, so i = 1.
  - do: ΔP = X_{glucose}P° = [[0.0500|5.60]] × 23.8 = 0.21 torr.
    because: Raoult's law gives the drop from the solute's share.
  - do: ΔT_{b} = 0.512 × 0.500 = 0.256 °C and ΔT_{f} = 1.86 × 0.500 = 0.930 °C.
    because: The same molality goes into both.
  - do: Π = MRT = [[0.0500|0.106]] × 0.08206 × 298.15 = 11.5 atm.
    because: Osmotic pressure takes moles in each liter of solution.
  a: |-
    Vapor pressure: lower by 0.21 torr
    Boiling point: higher by 0.256 °C
    Freezing point: lower by 0.930 °C
    Osmotic pressure: 11.5 atm
  check: ΔT_{f} ÷ ΔT_{b} = 0.930 ÷ 0.256 ≈ 3.63 = 1.86 ÷ 0.512. For the vapor, [[5.55|5.60]] × 23.8 ≈ 23.59 torr, which is 0.21 torr below 23.8. For the osmotic pressure, 11.5 ÷ (0.08206 × 298.15) ≈ 0.470 mol/L, and 0.470 × 0.106 = 0.050 mol of glucose.
- id: general-chemistry/gases-solids-and-solutions/example/weigh-a-protein-by-its-osmotic-pressure
  title: Weigh a protein by its osmotic pressure
  q: A solution in water holds 3.20 g of a protein in each liter. At 25.0 °C its osmotic pressure is 1.17 torr. Its molecules stay whole and single, and they bring no other ions along. (a) What is the molar mass of the protein? (b) How large would the freezing-point shift be?
  steps:
  - do: Π = [[1.17|760]] = 0.001539 atm.
    because: R = 0.08206 needs atmospheres.
  - do: 'Molarity: M = [[Π|RT]] = [[0.001539|(0.08206)(298.15)]] = 6.29 × 10^{−5} mol/L.'
    because: Solve Π = iMRT with i = 1.
  - do: Molar mass = [[3.20 g|6.29 × 10^{−5} mol]] = 5.09 × 10^{4} g/mol.
    because: Grams in a liter over moles in a liter.
  - do: ΔT_{f} = 1.86 × 6.29 × 10^{−5} = 0.00012 °C.
    because: In water this dilute, moles for each liter and for each kilogram are nearly the same number.
  a: |-
    (a) 5.09 × 10^{4} g/mol
    (b) About 0.0001 °C, too small for an ordinary thermometer
  check: (a) 3.20 ÷ 50,900 × 0.08206 × 298.15 × 760 = 1.17 torr, the pressure that was read. (b) 0.00012 ÷ 1.86 = 6.5 × 10^{−5} mol/kg, the same molality within rounding. That pressure holds up about 16 mm of water, which a ruler can read, so osmotic pressure suits very large molecules.
```

## Traps

```quarry-traps
- Putting degrees Celsius into PV = nRT, √{[[3RT|M]]} or Π = iMRT.
- 'Using the total pressure where a law asks for a partial pressure: a gas over water, or a gas that dissolves.'
- Leaving the molar mass in grams per mole when you work out a speed with R = 8.314.
- Expecting a liquid at every pressure. Below the pressure of the triple point there is none.
- Counting every atom drawn on a unit cell as a whole atom.
- Forgetting i for a salt, or giving the shift ΔT as if it were the new freezing point.
- Dividing by kilograms of solution when molality asks for kilograms of solvent.
```

## Quick checks

```quarry-quick
- id: general-chemistry/gases-solids-and-solutions/quick/a-sealed-rigid-can-of-gas
  q: A sealed rigid can of gas is warmed from 27 °C to 127 °C. By what factor does its pressure rise?
  a: By about 1.33, because [[400|300]] = 1.33. Use kelvins.
- id: general-chemistry/gases-solids-and-solutions/quick/a-tank-at-4-0-atm-holds
  q: A tank at 4.0 atm holds 1 mol of neon and 3 mol of argon. What is neon's partial pressure?
  a: "1.0 atm, because neon has [[1|4]] of the moles."
- id: general-chemistry/gases-solids-and-solutions/quick/two-flasks-at-one-temperature-hold
  q: Two flasks at one temperature hold oxygen and hydrogen. Whose molecules have more kinetic energy, on average, from flying from place to place?
  a: Neither. The temperature is the same, so the average is the same.
- id: general-chemistry/gases-solids-and-solutions/quick/at-300-k-and-200-atm
  q: At 300 K and 200 atm nitrogen has Z = 1.06. Does it fill more or less room than the ideal gas law says?
  a: More, by 6 percent.
- id: general-chemistry/gases-solids-and-solutions/quick/ice-is-warmed-at-a-steady
  q: Ice is warmed at a steady pressure of 0.001 atm. Does it melt?
  a: No. That is below water's triple point, 0.0060 atm, so the ice turns straight into vapor.
- id: general-chemistry/gases-solids-and-solutions/quick/iron-at-room-temperature-has-a
  q: Iron at room temperature has a body-centered cubic cell. How many atoms belong to one cell?
  a: "2, because 8 × [[1|8]] + 1 = 2."
- id: general-chemistry/gases-solids-and-solutions/quick/which-keeps-its-fizz-longer-once
  q: Which keeps its fizz longer once it is open, a cold soda or a warm one?
  a: The cold one, because gases dissolve better in cold water.
- id: general-chemistry/gases-solids-and-solutions/quick/which-freezes-at-the-lower-temperature
  q: Which freezes at the lower temperature, 0.30 mol/kg sugar water or 0.20 mol/kg NaCl in water?
  a: The NaCl, because it gives 0.40 mol/kg of particles.
```
