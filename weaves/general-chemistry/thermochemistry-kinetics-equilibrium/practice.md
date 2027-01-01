---
id: e780c8b4-e40a-59ad-b36a-54bea27f3429
slug: practice
title: 'Thermochemistry, kinetics, equilibrium: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Thermochemistry, kinetics, equilibrium: practice

## Worked examples

```quarry-examples
- id: general-chemistry/thermochemistry-kinetics-equilibrium/example/a-kettle-on-a-hydrogen-flame
  title: A kettle on a hydrogen flame
  q: 'A calculation only, because hydrogen catches fire and explodes easily, and a flame and boiling water burn. Suppose a camp stove burns hydrogen: H₂(g) + ½ O₂(g) → H₂O(g), ΔH = −241.8 kJ. Only 60% of the heat reaches the water. What mass of hydrogen warms 1.50 kg of water from 18 °C to 100 °C?'
  steps:
  - do: 'Water: 1,500 · 4.18 · 82 = 514,140 J, about 514 kJ.'
    because: q = m c ΔT, with ΔT = 100 − 18 = 82 °C.
  - do: The flame must give 514 ÷ 0.60 = 857 kJ.
    because: Only 60% of it arrives, so 0.60 times the flame's heat is 514 kJ.
  - do: "857 ÷ 241.8 = 3.54 mol of H₂."
    because: Each mole gives out 241.8 kJ.
  - do: "3.54 · 2.016 = 7.1 g."
    because: The molar mass of H₂ is 2.016 g/mol.
  a: About 7.1 g of hydrogen
  check: "7.1 ÷ 2.016 ≈ 3.52 mol gives 851 kJ. 60% of that is 511 kJ, within 1% of the 514 kJ needed."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/example/a-half-life-in-the-refrigerator
  title: A half-life in the refrigerator
  q: A compound in solution breaks down in a first-order reaction with a half-life of 12.0 hours at 25 °C. The activation energy is 80.0 kJ/mol. What is the half-life at 5 °C?
  steps:
  - do: T₁ = 298 K and T₂ = 278 K.
    because: The Arrhenius equation needs kelvins.
  - do: ln([[k₂|k₁]]) = [[80,000|8.314]]([[1|298]] − [[1|278]]) = 9,622 · (−2.414 × 10^{−4}) = −2.323.
    because: The two-temperature equation, with E_{a} in joules.
  - do: '[[k₂|k₁]] = e^{−2.323} = 0.098.'
    because: The reaction runs at about a tenth of its speed.
  - do: t_{1/2} = 12.0 ÷ 0.098 = 122 hours.
    because: For first order t_{1/2} = 0.693/k, so a smaller k gives a longer half-life in proportion.
  a: About 122 hours, or 5 days
  check: 'The long way: k₁ = 0.693 ÷ 12.0 ≈ 0.0578 per hour, k₂ = 0.098 · 0.0578 ≈ 0.00566 per hour, and 0.693 ÷ 0.00566 = 122 hours.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/example/two-equilibria-into-one
  title: Two equilibria into one
  q: |-
    In a factory, steam passed over hot carbon makes a fuel gas, which is poisonous and can explode in air: C(s) + H₂O(g) ⇌ CO(g) + H₂(g). At 1,000 K two related reactions are known. Each K_{p} is for pressures in bar.
    (1) C(s) + CO₂(g) ⇌ 2 CO(g), K_{p} = 1.75, ΔH° = +172.5 kJ at 25 °C.
    (2) CO(g) + H₂O(g) ⇌ CO₂(g) + H₂(g), K_{p} = 1.44, ΔH° = −41.2 kJ at 25 °C.
    Find K_{p} at 1,000 K and ΔH° at 25 °C for the fuel-gas reaction. Does a higher temperature help it?
  steps:
  - do: Add (1) and (2). CO₂ cancels, and one CO cancels, which leaves C(s) + H₂O(g) ⇌ CO(g) + H₂(g).
    because: What stands on both sides drops out, as in Hess's law.
  - do: K_{p} = 1.75 · 1.44 = 2.52.
    because: When equations add, their K values multiply.
  - do: ΔH° = 172.5 − 41.2 = +131.3 kJ.
    because: When equations add, their ΔH values add.
  - do: Yes. Heating shifts it to the right.
    because: ΔH > 0, so heat acts as a reactant and K grows.
  a: K_{p} = 2.52 at 1,000 K, ΔH° = +131.3 kJ, and a higher temperature helps
  check: The two fractions multiply to [[(P_{CO})²|P_{CO₂}]] · [[P_{CO₂} · P_{H₂}|P_{CO} · P_{H₂O}]] = [[P_{CO} · P_{H₂}|P_{H₂O}]], the fraction for the sum. From the table of formation values, ΔH° = −110.5 + 0 − (0 − 241.8) = +131.3 kJ.
```

## Traps

```quarry-traps
- Giving the reaction the sign of the water. The water's q and the reaction's q have opposite signs.
- Adding joules to kilojoules on a heating curve.
- Taking bond energies as products minus reactants, or formation values as broken minus formed. The two subtractions run in opposite directions.
- Reading orders off a balanced overall equation.
- Putting °C into the Arrhenius equation or into K_{p} = K_{c}(RT)^{Δn}. Both need kelvins.
- Writing a pure solid or liquid into K, or expecting more of it to shift an equilibrium.
- Saying that a catalyst or a change of pressure gives a new K. Only a change of temperature does.
```

## Quick checks

```quarry-quick
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/how-many-joules-leave-50-0-g
  q: How many joules leave 50.0 g of copper as it cools by 20.0 °C? For copper, c = 0.385 J/(g·°C).
  a: "385 J, because 50.0 · 0.385 · 20.0 = 385."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/how-much-heat-melts-2-00-mol
  q: How much heat melts 2.00 mol of ice at 0 °C? For water, ΔH_{fus} = 6.01 kJ/mol.
  a: "12.0 kJ, because 2.00 · 6.01 = 12.0."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/x-y-has-h
  q: X → Y has ΔH = −35 kJ and Y → Z has ΔH = +50 kJ. What is ΔH for X → Z?
  a: "+15 kJ, because the steps add: −35 + 50 = 15."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/what-is-h-f-of-n2-g
  q: What is ΔH_{f}° of N₂(g)?
  a: "0, because it is nitrogen's reference form."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/tripling-a-leaves-the-rate-as
  q: Tripling [A] leaves the rate as it was. What is the order in A?
  a: "0, because 3^{0} = 1."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/a-first-order-half-life-is-20-0-s
  q: A first-order half-life is 20.0 s. What is k?
  a: "0.0347 s^{−1}, because 0.693 ÷ 20.0 = 0.0347."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/q-120-and-k
  q: Q = 120 and K = 15. Which way does the reaction go?
  a: 'To the left, because Q > K: there is too much product.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/quick/a-reaction-with-h-0
  q: A reaction with ΔH < 0 is at equilibrium. You heat it at constant pressure. What happens to K_{p}?
  a: K_{p} gets smaller. Heat acts as a product, so the reaction shifts to the left.
```
