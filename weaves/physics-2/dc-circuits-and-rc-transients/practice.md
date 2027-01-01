---
id: "4b878eb9-be1c-5d78-b391-a4c767d5900c"
slug: practice
title: 'DC circuits and RC transients: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# DC circuits and RC transients: practice

## Worked examples

```quarry-examples
- id: physics-2/dc-circuits-and-rc-transients/example/a-heater-on-a-long-cord
  title: A heater on a long cord
  q: A heater of 12 Ω is plugged into a 120 V outlet through a 20 m extension cord. The cord has one copper wire out and one back, each 1.0 mm² in cross section, with a resistivity of 1.72 × 10^{−8} Ω·m. Find the resistance of the cord, the current, the voltage at the heater, and the power that each of the two takes.
  steps:
  - do: 'Cord: L = 2 · 20 = 40 m, so R = [[(1.72 × 10^{−8}) · 40|1.0 × 10^{−6}]] = 0.688 Ω.'
    because: R = [[ρ L|A]], with ρ for copper and the whole path there and back.
  - do: I = [[120|12 + 0.688]] = 9.458 A, about 9.46 A.
    because: The cord and the heater are in series across the outlet.
  - do: 'At the heater: V = 9.458 · 12 = 113.5 V.'
    because: Ohm's law for the heater alone.
  - do: 'Heater: I² R = 9.458² · 12 = 1,073 W. Cord: 9.458² · 0.688 = 62 W.'
    because: The current is the same in both, so I² R is the form to use.
  a: |-
    Cord: 0.69 Ω
    Current: 9.5 A
    At the heater: 113.5 V
    Heater: about 1,070 W
    Cord: about 62 W
  check: 'The outlet gives 120 · 9.458 = 1,135 W, and 1,073 + 62 = 1,135 W. The cord''s voltage is 9.458 · 0.688 = 6.5 V, and 113.5 + 6.5 = 120 V. Leave this one on paper: 62 W can make a cord dangerously hot. A portable heater belongs straight in a wall outlet, never on an extension cord.'
- id: physics-2/dc-circuits-and-rc-transients/example/a-charger-a-battery-and-a
  title: A charger, a battery and a lamp
  q: On a boat, a charger, a battery and a cabin lamp are all joined to the same two points, with the + ends of the charger and the battery at the same one. The charger has an emf of 14.2 V and an internal resistance of 1.0 Ω. The battery has an emf of 12.0 V and an internal resistance of 0.10 Ω. The lamp has 11 Ω. With what current does the battery charge while the lamp is on, and when it is off?
  steps:
  - do: 'Lamp on: let the two points be V volts apart. Then [[14.2 − V|1.0]] + [[12.0 − V|0.10]] = [[V|11]].'
    because: 'The junction rule: what the charger and the battery send in, the lamp takes out.'
  - do: 'Multiply by 11: 156.2 − 11 V + 1,320 − 110 V = V, so 122 V = 1,476.2 and V = 12.1 volts.'
    because: One unknown, so one equation is enough.
  - do: 'Battery: [[12.0 − 12.1|0.10]] = −1.0 A.'
    because: The minus sign says that 1.0 A runs into the battery, so it is being charged.
  - do: 'Lamp off: I = [[14.2 − 12.0|1.0 + 0.10]] = [[2.2|1.1]] = 2.0 A.'
    because: Now there is one loop, and the two emfs work against each other.
  a: "1.0 A with the lamp on\n2.0 A with it off"
  check: 'Lamp on: the charger gives [[14.2 − 12.1|1.0]] = 2.1 A and the lamp takes [[12.1|11]] = 1.1 A, which leaves 1.0 A for the battery. Lamp off: the charger''s side gives 14.2 − 2.0 · 1.0 = 12.2 V, and the battery''s side 12.0 + 2.0 · 0.10 = 12.2 V.'
- id: physics-2/dc-circuits-and-rc-transients/example/a-clock-that-outlasts-a-power
  title: A clock that outlasts a power cut
  q: A 0.50 F capacitor, charged to 5.0 V, keeps a clock chip running when the power fails. The chip acts like a resistor of 100 kΩ and works down to 3.0 V. How long does it run, and how much energy does it use in that time?
  steps:
  - do: τ = R C = (100 × 10³) · 0.50 = 50,000 s.
    because: The capacitor discharges through the chip.
  - do: "3.0 = 5.0 e^{−t/τ}, so t = τ ln([[5.0|3.0]]) = 50,000 · 0.5108 = 25,540 s."
    because: Get the exponential alone, then take ln.
  - do: "25,540 ÷ 3,600 = 7.1 hours."
    because: An hour has 3,600 seconds.
  - do: 'Energy: [[1|2]] · 0.50 · (5.0² − 3.0²) = 0.25 · 16 = 4.0 J.'
    because: What the capacitor loses, the chip receives.
  a: "7.1 hours and 4.0 J"
  check: "5.0 e^{−25,540/50,000} = 5.0 · 0.60 = 3.0 V. At the start the capacitor holds [[1|2]] · 0.50 · 5.0² = 6.25 J. At 3.0 V it has 0.60 of its voltage and so 0.36 of its energy, 2.25 J, and 6.25 − 2.25 = 4.0 J."
```

## Traps

```quarry-traps
- Saying that a lamp or a resistor uses up current. The current is the same before and after it.
- Counting a cable once. The charge goes out and back, so the length of wire is twice the distance.
- Adding resistances in parallel, or stopping at [[1|R]] and giving it as the answer.
- Taking a battery's emf for the voltage across its load while a large current runs.
- Dropping the minus sign of a current, or turning its arrow, in the middle of a two-loop problem.
- Using 1 − e^{−t/τ} for the charging current, which falls from its first moment on.
- Finding the time constant of a larger circuit from the battery's side instead of the capacitor's.
```

## Quick checks

```quarry-quick
- id: physics-2/dc-circuits-and-rc-transients/quick/a-kettle-on-230-v-draws
  q: A kettle on 230 V draws 10 A for 3.0 minutes. How much energy does it take?
  a: About 410,000 J, because 230 · 10 = 2,300 W for 180 s is 414,000 J.
- id: physics-2/dc-circuits-and-rc-transients/quick/a-wire-is-replaced-by-one
  q: A wire is replaced by one of the same metal, twice as long and with twice the diameter. What happens to the resistance?
  a: 'It halves: twice the length doubles it, and four times the area divides it by 4.'
- id: physics-2/dc-circuits-and-rc-transients/quick/what-is-the-resistance-of-10
  q: What is the resistance of 10 Ω and 40 Ω in parallel?
  a: "8.0 Ω, because [[10 · 40|10 + 40]] = [[400|50]]."
- id: physics-2/dc-circuits-and-rc-transients/quick/a-cell-with-an-emf-of
  q: A cell with an emf of 1.5 V shows 1.2 V while it gives 0.60 A. What is its internal resistance?
  a: "0.50 Ω, because 0.30 V is lost inside at 0.60 A."
- id: physics-2/dc-circuits-and-rc-transients/quick/on-a-loop-you-cross-a
  q: On a loop you cross a battery from + to − and then a resistor with the current's arrow. What are the signs of the two changes?
  a: 'Both are minus: −emf and −I R.'
- id: physics-2/dc-circuits-and-rc-transients/quick/a-discharging-capacitor-falls-from-12
  q: A discharging capacitor falls from 12 V to 6.0 V in 5.0 s. When is it at 3.0 V?
  a: "5.0 s later, 10 s after the start: equal times bring equal factors, here a half."
- id: physics-2/dc-circuits-and-rc-transients/quick/a-battery-gives-10-mj-to
  q: A battery gives 10 mJ to fill an empty capacitor through a resistor. How much heat is there if the resistor is 5 times as large?
  a: "5.0 mJ, the same as before: half of 10 mJ, whatever the resistance."
- id: physics-2/dc-circuits-and-rc-transients/quick/two-equal-resistors-are-in-series
  q: Two equal resistors are in series across 10 V, with a capacitor across one of them. What is the capacitor's final voltage?
  a: "5.0 V, its resistor's half of the 10 V."
```
