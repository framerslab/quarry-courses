---
id: "5970e434-564b-5c24-b675-4a7d4ffd54cf"
slug: resistivity-and-drift-velocity
title: Resistivity and drift velocity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Resistivity and drift velocity

## In plain words

Think of getting a crowd through a hallway. A longer hallway takes more pushing. A wider one lets more people walk side by side, so it takes less. Clutter on the floor slows everyone. A wire's resistance depends on three such things: how long it is, how thick it is and what it is made of. The number for the material is the **resistivity** ρ, the Greek letter rho. Copper's is very small, which is why many cables are made of it. The electrons that carry the current make slow progress. They dart about in every direction, and the voltage adds a slow average motion along the wire, the **drift velocity**. In a cable with a steady current it is usually less than a millimeter per second.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Copper at 20 °C
  - Size
  - Resistance
  rows:
  - - One length
    - "1 m, 1 mm²"
    - "0.0172 Ω"
  - - Twice as long
    - "2 m, 1 mm²"
    - "0.0344 Ω"
  - - Twice the area
    - "1 m, 2 mm²"
    - "0.0086 Ω"
  focus:
  - 1
caption: Double the length and the resistance doubles. Double the area and it halves.
```

![Values compared in marked rows](./assets/diagrams/resistivity-and-drift-velocity-picture-1.svg)

## Why it works

Join two equal wires end to end. Each needs the same voltage for the same current, so the pair has twice the resistance. Side by side, the same voltage drives twice the current, so twice the area halves the resistance.

The darting about cancels out, taking as many electrons back as forward. What is left is a crowd moving along at v_{d}. In a time Δt a length v_{d} Δt of it, with the volume A v_{d} Δt, passes a point. With n free electrons in each cubic meter, each with a charge of size e, that is n e A v_{d} Δt. Divide by Δt to get the current.

## The rule

For a wire of one metal and one thickness, R = [[ρ L|A]]. The length L is in meters, the cross-sectional area A in square meters and ρ in ohm meters (Ω·m). A round wire of diameter d has A = [[π d²|4]].
The current is I = n e A v_{d}, so v_{d} = [[I|n e A]]. Here n is the number of free electrons in a cubic meter. The size of an electron's charge is e = 1.60 × 10^{−19} C. Electrons are negative, so they drift against the direction given to the current.

## How to do it

1. Turn every length into meters and every area into square meters: 1 mm² = 10^{−6} m².
2. If you are given a diameter, find the area first: A = [[π d²|4]].
3. Count the whole path. A cable to a lamp has one wire out and one wire back, so L is twice the distance.
4. Use R = [[ρ L|A]].
5. To compare two wires of the same metal, compare factors: three times the length gives three times R, three times the area gives a third of R.
6. For the drift velocity, use v_{d} = [[I|n e A]]. In a cable, expect well under a millimeter per second.

## Table

```quarry-table
head:
- Metal at 20 °C
- Resistivity ρ
- Density
rows:
- - Copper
  - "1.72 × 10^{−8} Ω·m"
  - "8,890 kg/m³"
- - Aluminum wire
  - "2.83 × 10^{−8} Ω·m"
  - "2,700 kg/m³"
```

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/example
title: A cable to a garden shed
q: A shed stands 25 m from a house. A battery in the house feeds it through a copper cable with one wire out and one wire back, each 2.5 mm² in cross section. The cable carries a steady 10 A. Find the resistance of the wire, the voltage lost along it, and the drift velocity. Copper has a resistivity of 1.72 × 10^{−8} Ω·m and 8.4 × 10^{28} free electrons per cubic meter, counting one from each atom.
steps:
- do: L = 2 · 25 = 50 m and A = 2.5 × 10^{−6} m².
  because: The charge goes out and comes back, and a square millimeter is a millionth of a square meter.
- do: R = [[ρ L|A]] = [[(1.72 × 10^{−8}) · 50|2.5 × 10^{−6}]] = 0.344 Ω.
  because: A is the area of one wire, and L is the whole path there and back.
- do: V = I R = 10 · 0.344 = 3.44 V, about 3.4 V.
  because: The wire is a resistor like any other, so Ohm's law gives the voltage across it.
- do: v_{d} = [[I|n e A]] = [[10|(8.4 × 10^{28})(1.60 × 10^{−19})(2.5 × 10^{−6})]] = [[10|33,600]] = 3.0 × 10^{−4} m/s.
  because: 'n e A is the free charge in each meter of the wire: 33,600 C.'
a: |-
  R = 0.344 Ω
  Voltage lost = 3.4 V
  Drift velocity = 3.0 × 10^{−4} m/s, or 0.30 mm/s
check: One meter of this wire has 0.0172 ÷ 2.5 = 0.00688 Ω, and at 10 A it loses 0.0688 V. Fifty of them have 0.344 Ω and lose 3.44 V. One meter also holds 33,600 C of free charge. At 10 C each second that takes 3,360 s to pass, and 1 m in 3,360 s is 3.0 × 10^{−4} m/s.
```

## The trap

Treating 1 mm² as 10^{−3} m². A millimeter is 10^{−3} m, and an area multiplies two of them, so 1 mm² = 10^{−6} m². The slip makes the resistance 1,000 times too small. The other common one is to double the area when the diameter doubles: the area becomes 4 times as large.

## Other ways to see it

```quarry-ways
- label: Why the lamp lights at once
  text: A hose that is already full of water gives water at the nozzle as soon as you open the tap, although the water at the tap has a long way to go. A wire is always full of electrons. Close the switch and the push spreads along the whole wire in a tiny fraction of a second, so the electrons inside the lamp start to drift almost at once.
- label: By one meter and one square millimeter
  text: At 20 °C copper 1 m long and 1 mm² in cross section has 0.0172 Ω. For any other copper wire, multiply by the meters and divide by the square millimeters. For 50 m of 2.5 mm² that is 0.0172 · 50 ÷ 2.5 = 0.344 Ω, with no powers of ten to track.
```

## Common mistakes

```quarry-counter
- wrong: Stretch a wire evenly to twice its length, and take its volume and its resistivity as unchanged. Its resistance doubles.
  why: The same volume at twice the length has half the area, and both changes raise R.
  right: Twice the length and half the area give 2 · 2 = 4 times the resistance.
- wrong: The lamp waits for electrons to travel from the switch.
  why: Even with a steady current in one direction, at 0.30 mm/s, the 25 m to the shed would take 23 hours.
  right: Electrons are already in the lamp. All of them start to drift almost at the same moment.
```

## Tips

- Picture the shape: long and thin means a large resistance, short and fat means a small one.
- The resistivity of copper and aluminum goes up as they warm, so a table's value holds at the temperature it names.

## Reminders

```quarry-remind
- skill: Current, Ohm's law, and power
  text: 'The voltage lost along a wire is V = I R, with the wire''s own resistance as R: 10 A through 0.344 Ω loses 3.4 V.'
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/ladder/rung-1-a-piece-of-the-spool
  title: 'Rung 1: a piece of the spool'
  q: A full spool of wire has a resistance of 6.0 Ω. You cut off one fifth of its length. What is the resistance of the piece?
  steps:
  - do: The metal and the thickness stay the same, so R goes with L.
    because: In R = [[ρ L|A]] only L changes.
  - do: R = [[6.0|5]] = 1.2 Ω.
    because: A fifth of the length gives a fifth of the resistance.
  a: "1.2 Ω"
  check: 'Five such pieces end to end: 5 · 1.2 = 6.0 Ω.'
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/ladder/rung-2-three-times-the-diameter
  title: 'Rung 2: three times the diameter'
  q: Two rods of the same steel have the same length. One is 2.0 mm across and has a resistance of 0.45 Ω. The other is 6.0 mm across. What is its resistance?
  steps:
  - do: The diameter is 3 times as large, so the area is 3² = 9 times as large.
    because: A = [[π d²|4]] goes with the square of d.
  - do: R = [[0.45|9]] = 0.050 Ω.
    because: Nine times the area gives a ninth of the resistance.
  a: "0.050 Ω"
  check: 'Nine thin rods side by side have the thick rod''s area, and nine equal paths carry nine times the current: 0.45 ÷ 9 = 0.050 Ω.'
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/ladder/rung-3-how-fast-in-a-thin-wire
  title: 'Rung 3: drift in a thin wire'
  q: A copper wire of cross section 1.0 mm² carries a steady 1.0 A, always in the same direction. How long does an electron take, on average, to drift 1.0 m along it? Use 8.4 × 10^{28} free electrons per cubic meter.
  steps:
  - do: n e A = (8.4 × 10^{28})(1.60 × 10^{−19})(1.0 × 10^{−6}) = 13,440 C per meter.
    because: This is the free charge in one meter of the wire.
  - do: v_{d} = [[1.0|13,440]] = 7.44 × 10^{−5} m/s.
    because: "1.0 C has to pass each second."
  - do: t = [[1.0 m|7.44 × 10^{−5} m/s]] = 13,440 s, about 3.7 hours.
    because: Time is distance divided by speed.
  a: about 13,000 s, or 3.7 hours
  check: One meter holds 13,440 C of free charge, and 1.0 A carries 1 C past each second. So in 13,440 s as much charge has passed as one meter holds, and the crowd of electrons has moved on by 1 m.
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/ladder/rung-4-aluminum-in-place-of-copper
  title: 'Rung 4: aluminum in place of copper'
  q: A power line uses copper wire of cross section 10 mm². What cross section of aluminum gives the same resistance over the same length, and how does the mass of the aluminum compare with the mass of the copper? Copper has 1.72 × 10^{−8} Ω·m and 8,890 kg/m³, aluminum wire 2.83 × 10^{−8} Ω·m and 2,700 kg/m³.
  steps:
  - do: 'Same R and same L, so [[ρ|A]] is the same: A = 10 · [[2.83|1.72]] = 16.45 mm², about 16.5 mm².'
    because: A larger ρ needs a larger area in the same proportion.
  - do: 'One meter of the copper: 8,890 · 10 × 10^{−6} = 0.0889 kg.'
    because: Mass is density times volume, and 1 m of the wire has the volume 1 · A.
  - do: 'One meter of the aluminum: 2,700 · 16.45 × 10^{−6} = 0.0444 kg.'
    because: The same rule, with aluminum's density and its larger area.
  - do: '[[0.0444|0.0889]] = 0.50.'
    because: The wider wire is lighter because aluminum's density is less than a third of copper's.
  a: "16.5 mm² of aluminum, with half the mass of the copper"
  check: 'Resistance of 1 m of each: 0.0172 ÷ 10 = 0.00172 Ω for the copper and 0.0283 ÷ 16.45 = 0.00172 Ω for the aluminum. Masses by factors: 1.645 times the area and [[2,700|8,890]] = 0.304 of the density give 1.645 · 0.304 = 0.50.'
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/flash/which-three-things-set-the-resistance
  q: Which three things set the resistance of a wire at a given temperature?
  a: 'Its length, its cross-sectional area and its metal: R = [[ρ L|A]].'
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/flash/a-wires-diameter-doubles-and-its
  q: A wire's diameter doubles and its length stays the same. What happens to its resistance?
  a: It falls to a quarter, because the area is 4 times as large.
- id: physics-2/dc-circuits-and-rc-transients/resistivity-and-drift-velocity/flash/why-does-a-lamp-light-at
  q: Why does a lamp light at once when the electrons drift so slowly?
  a: The wire is full of electrons, and they all start to drift almost at the same moment.
```
