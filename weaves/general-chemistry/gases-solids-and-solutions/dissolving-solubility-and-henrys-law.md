---
id: "932557dd-c597-5526-bb23-71fe314839f8"
slug: dissolving-solubility-and-henrys-law
title: Dissolving, solubility, and Henry's law
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Dissolving, solubility, and Henry's law

## In plain words

Stir sugar into water and it disappears. Stir in cooking oil and it floats back to the top. Sugar water is a **solution**: a mixture that is the same all the way through, down to its molecules. The part there is most of is usually called the solvent, and what is dissolved in it is the solute. Whether two things mix depends mostly on whether their molecules attract each other about as well as they attract their own kind. The short form is that like dissolves like. Water, which is polar, dissolves many salts and polar molecules. Hexane, which is nonpolar, dissolves oils. There is usually a limit. A solution that holds all it can at its temperature is **saturated**, and any more solid stays at the bottom.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Part solute
    - takes in heat
  - - Part solvent
    - takes in heat
  - - Mix them
    - gives out heat
  - - Add them up
    - ΔH of solution
caption: The heat of dissolving in three steps. The sum can come out positive or negative.
```

![A calculation drawn in stages](./assets/diagrams/dissolving-solubility-and-henrys-law-picture-1.svg)

## Why it works

On paper, dissolving has three steps. Pull the solute's particles apart, make room between the solvent's molecules, then let the two kinds come together. The first two take in energy and the third gives energy out. For table salt the three nearly cancel: the total is about +4 kJ for each mole. It dissolves anyway, because of **entropy**. Particles spread out when nothing strong holds them back, since a mixture can be arranged in far more ways than two separate parts. So a small cost in heat does not stop a solid from dissolving, but a large one can.

## The rule

The heat of solution is ΔH_{soln} = ΔH_{solute} + ΔH_{solvent} + ΔH_{mix}. As a rule the first two are positive and the third is negative. For a gas the first is close to zero, because its molecules are far apart already. **Henry's law**, for a gas at modest pressure that does not react with the liquid: S = k_{H}P. Here S is the moles of gas dissolved in a liter once the amount holds steady, P is the partial pressure of that gas above the liquid, and k_{H} is a constant for that gas and solvent at one temperature. At ordinary temperatures, heating water lowers the solubility of gases in it. For most solids, though not all, heating raises it.

## How to do it

1. Say whether the solute is ionic, polar or nonpolar, and do the same for the solvent. Matching kinds tend to mix.
2. For the heat, add the three steps with their signs. In an insulated cup a positive total cools the liquid and a negative total warms it.
3. For a gas, take the partial pressure of that gas, not the total pressure.
4. Multiply by k_{H} for that temperature. This gives moles in each liter.
5. Multiply by the liters for moles, and by the molar mass for grams.

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/example
title: Oxygen for a fish pond
q: In the air above a pond at 25 °C the partial pressure of oxygen is 0.20 atm. For oxygen in water at 25 °C, k_{H} = 1.3 × 10^{−3} mol/(L·atm). How many milligrams of oxygen dissolve in each liter?
steps:
- do: S = k_{H}P = 1.3 × 10^{−3} × 0.20 = 2.6 × 10^{−4} mol/L.
  because: Only oxygen's own pressure counts. The nitrogen dissolves separately.
- do: "2.6 × 10^{−4} mol × 32.00 g/mol = 8.3 × 10^{−3} g."
  because: The molar mass of O₂ turns moles into grams.
- do: "8.3 × 10^{−3} g = 8.3 mg."
  because: "1 g is 1,000 mg."
a: "8.3 mg in each liter"
check: 'Go backward: 0.0083 g ÷ 32.00 g/mol ≈ 2.6 × 10^{−4} mol, and [[2.6 × 10^{−4}|1.3 × 10^{−3}]] = 0.20 atm.'
```

## The trap

Using the total pressure in Henry's law. Oxygen is about a fifth of the air, so under air at 1 atm its own partial pressure is about 0.2 atm. With 1 atm you would get 5 times too much.

## Other ways to see it

```quarry-ways
- label: As changing partners
  text: Think of two groups at a dance. To mix, some pairs must let go, and that takes effort. If the new pairs hold on about as well as the old ones did, the groups usually mix. If one group holds its own much more tightly, the groups mostly stay apart, as water and oil do.
- label: As a gas with a way out
  text: 'Oxygen gives out a little heat when it dissolves, and it has to get that heat back to leave. Warm the water and leaving becomes easier, so warm water holds less gas than cold water. Follow the curve: water under air holds about 15 mg of oxygen in a liter near 0 °C, but only about 6 mg at 40 °C.'
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - t: 0
            S: 14.6
          - t: 5
            S: 12.8
          - t: 10
            S: 11.3
          - t: 15
            S: 10.1
          - t: 20
            S: 9.1
          - t: 25
            S: 8.3
          - t: 30
            S: 7.6
          - t: 35
            S: 6.9
          - t: 40
            S: 6.4
        encoding:
          x:
            field: t
            type: quantitative
            title: Water temperature (°C)
            scale:
              domain:
              - 0
              - 40
          "y":
            field: S
            type: quantitative
            title: Oxygen (mg/L)
            scale:
              domain:
              - 0
              - 16
        layer:
        - mark: line
          data:
            values:
            - t: 0
              S: 14.6
            - t: 5
              S: 12.8
            - t: 10
              S: 11.3
            - t: 15
              S: 10.1
            - t: 20
              S: 9.1
            - t: 25
              S: 8.3
            - t: 30
              S: 7.6
            - t: 35
              S: 6.9
            - t: 40
              S: 6.4
    caption: Oxygen dissolved in fresh water under air at 1 atm, from measured values. Warm water holds less.
```

## Common mistakes

```quarry-counter
- wrong: A solid cannot dissolve if dissolving takes in heat.
  why: Spreading out counts as well, and it can outweigh a modest cost in heat.
  right: Ammonium nitrate takes in about 25 kJ for each mole and dissolves readily. Some instant cold packs use it.
- wrong: Hot water holds more of everything.
  why: Gas molecules leave a hot liquid more readily.
  right: Most solids dissolve better in hot water, and gases dissolve better in cold.
```

## Tips

- Saturated does not mean strong. A saturated solution of a salt that hardly dissolves is very dilute.
- In a saturated solution with solid at the bottom, dissolving goes on, but crystals form at the same rate, so the amount in solution holds steady.
- A supersaturated solution holds more than the limit for a while. Drop in a small crystal of the same substance and the extra solid comes out.

## Reminders

```quarry-remind
- skill: Partial pressure
  text: In a mixture each gas has its own share of the pressure, P_{A} = X_{A}P_{total}.
- skill: Ion-dipole forces
  text: The positive side of a water molecule turns toward a negative ion, and the negative side toward a positive one.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/ladder/rung-1-pick-the-solvent
  title: 'Rung 1: pick the solvent'
  q: 'A question for paper only: iodine gives off a harmful vapor, and hexane catches fire easily and should not be breathed. Of iodine, I₂, and potassium bromide, KBr, one dissolves well in hexane, a nonpolar liquid, and the other in water. Which goes with which?'
  steps:
  - do: I₂ is a nonpolar molecule, so it goes with hexane.
    because: Both hold their own kind by dispersion forces, and iodine with hexane does so about as well, so little is lost in the mixing.
  - do: KBr is ionic, so it goes with water.
    because: Water's charged ends surround the ions, which pays back nearly all the cost of pulling them apart. Entropy does the rest.
  a: Iodine in hexane, potassium bromide in water
  check: 'Swap them and it fails: hexane attracts an ion too weakly to pay for pulling the crystal apart, and iodine would have to break into water''s hydrogen bonds.'
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/ladder/rung-2-warm-or-cold
  title: 'Rung 2: warm or cold?'
  q: For a certain salt, pulling the solid apart takes 690 kJ/mol, making room in the water takes 45 kJ/mol, and joining the ions to the water gives out 720 kJ/mol. In an insulated cup, does the water get warmer or colder as the salt dissolves?
  steps:
  - do: ΔH_{soln} = 690 + 45 − 720 = +15 kJ/mol.
    because: Energy taken in is positive, energy given out is negative.
  - do: The total is positive, so dissolving takes heat from the water.
    because: The energy has to come from somewhere, and the water is what is there.
  a: Colder
  check: The cost, 735 kJ, is more than the return, 720 kJ. The 15 kJ that is missing comes from the water.
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/ladder/rung-3-a-higher-pressure
  title: 'Rung 3: a higher pressure'
  q: At a partial pressure of 0.80 atm, 0.024 mol of a gas dissolves in each liter of water. How much dissolves at 2.4 atm, at the same temperature?
  steps:
  - do: k_{H} = [[0.024|0.80]] = 0.030 mol/(L·atm).
    because: One measurement gives the constant.
  - do: S = 0.030 × 2.4 = 0.072 mol/L.
    because: The temperature is the same, so the constant is too.
  a: "0.072 mol/L"
  check: The pressure is 3 times as high, and 3 × 0.024 = 0.072.
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/ladder/rung-4-the-gas-in-a-bottle-of-sparkling-water
  title: 'Rung 4: the gas in a bottle of sparkling water'
  q: A sealed bottle holds 0.500 L of water at 25 °C under carbon dioxide at 3.0 atm. For carbon dioxide at 25 °C, k_{H} = 0.034 mol/(L·atm). Leave out the little that turns into carbonic acid. If all the dissolved gas came out, how many liters would it fill at 25 °C and 1.00 atm?
  steps:
  - do: S = 0.034 × 3.0 = 0.102 mol/L.
    because: Henry's law with the gas's own pressure.
  - do: n = 0.102 mol/L × 0.500 L = 0.051 mol.
    because: Half a liter holds half as much.
  - do: V = [[nRT|P]] = [[(0.051)(0.08206)(298.15)|1.00]] = 1.2 L.
    because: Once it is out of the water, the ideal gas law describes it.
  a: About 1.2 L
  check: A mole of gas fills 24.5 L at 25 °C and 1 atm, and 0.051 × 24.5 = 1.2. That is about two and a half times the water's own volume.
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/flash/what-does-it-mean-that-a
  q: What does it mean that a solution is saturated?
  a: It holds all the solute it can at that temperature.
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/flash/the-partial-pressure-of-a-gas
  q: The partial pressure of a gas above water doubles, and the temperature stays the same. What happens to its solubility?
  a: It doubles, because S = k_{H}P.
- id: general-chemistry/gases-solids-and-solutions/dissolving-solubility-and-henrys-law/flash/dissolving-a-salt-makes-the-water
  q: Dissolving a salt makes the water colder. What is the sign of its heat of solution?
  a: Positive. Dissolving takes in heat from the water.
```
