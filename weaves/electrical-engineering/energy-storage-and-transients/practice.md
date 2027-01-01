---
id: "496342c4-9fff-53b6-9c07-6ac1806f6893"
slug: practice
title: 'Energy storage and transients: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Energy storage and transients: practice

## Worked examples

```quarry-examples
- id: electrical-engineering/energy-storage-and-transients/example/hold-a-sensor-up-while-its
  title: Hold a sensor up while its battery is changed
  q: A sensor draws a steady 30 mA. While its battery is changed, a capacitor alone has to feed it for 50 ms, and the voltage must not fall from 5.0 V to below 4.4 V. How large must the capacitor be?
  steps:
  - do: 'Allowed slope: [[5.0 V − 4.4 V|0.050 s]] = 12 V/s.'
    because: A steady current makes the voltage fall in a straight line.
  - do: i = C [[dv|dt]] gives C = [[0.030 A|12 V/s]] = 0.0025 F = 2,500 μF.
    because: Solve the capacitor's law for C, using the sizes of both numbers.
  - do: A larger capacitor falls more slowly, so 2,500 μF is the least that will do.
    because: The same current makes a smaller slope when C is larger.
  a: At least 2,500 μF
  check: The charge used is 0.030 A × 0.050 s = 1.5 mC, and 2,500 μF × 0.6 V = 1.5 mC.
- id: electrical-engineering/energy-storage-and-transients/example/charge-for-a-while-then-empty
  title: Charge for a while, then empty
  q: An empty 25 μF capacitor is joined to a 10 V supply through 8 kΩ for 0.3 s. The switch then moves, and the capacitor empties through 4 kΩ. Find its voltage 0.1 s after the switch moves.
  steps:
  - do: 'Charging: τ = (8 × 10³)(25 × 10⁻⁶) = 0.2 s, and 0.3 s is 1.5 time constants.'
    because: Only the 8 kΩ is in the charging loop.
  - do: 'Voltage when the switch moves: 10(1 − e^{−1.5}) ≈ 10(0.7769) ≈ 7.77 V.'
    because: It has not settled, so the start of the next stretch is not 10 V.
  - do: 'Emptying: τ = (4 × 10³)(25 × 10⁻⁶) = 0.1 s, so 0.1 s is one time constant.'
    because: The capacitor now sees only the 4 kΩ.
  - do: v = 7.77e^{−1} ≈ 7.77 × 0.3679 ≈ 2.86 V.
    because: Start 7.77 V, end 0 V. The clock starts again when the switch moves.
  a: About 2.86 V
  check: 'In one line: 10(e^{−1} − e^{−2.5}) ≈ 10(0.3679 − 0.0821) = 2.858 V.'
- id: electrical-engineering/energy-storage-and-transients/example/find-c-with-a-clock
  title: Find C with a clock
  q: A capacitor with no markings empties through a 22 kΩ resistor. Its voltage falls from 9.0 V to 3.0 V in 1.45 s. Find its capacitance.
  steps:
  - do: "9e^{−1.45/τ} = 3, so e^{−1.45/τ} = [[1|3]]."
    because: Start 9 V, end 0 V. Get the exponential alone.
  - do: '[[1.45|τ]] = ln 3 ≈ 1.0986, so τ = [[1.45|1.0986]] ≈ 1.32 s.'
    because: Take the logarithm of both sides, then solve for τ.
  - do: C = [[τ|R]] = [[1.32 s|22,000 Ω]] ≈ 6.0 × 10⁻⁵ F = 60 μF.
    because: τ = RC, solved for C.
  a: About 60 μF
  check: "22 kΩ × 60 μF = 1.32 s, and 9e^{−1.45/1.32} ≈ 9 × 0.333 ≈ 3.0 V."
- id: electrical-engineering/energy-storage-and-transients/example/stop-a-loop-from-ringing
  title: Stop a loop from ringing
  q: A series loop has L = 36 mH, C = 0.4 μF and R = 150 Ω. Show that it rings, and find the resistance to add in series so that it is critically damped.
  steps:
  - do: ω_{0} = [[1|√{0.036 × 0.4 × 10⁻⁶}]] = [[1|1.2 × 10⁻⁴]] ≈ 8,333 rad/s.
    because: LC = 1.44 × 10⁻⁸ s², and its square root is 1.2 × 10⁻⁴ s.
  - do: α = [[150|2 × 0.036]] ≈ 2,083 per second, which is less than ω_{0}, so the loop rings.
    because: Series loop, so α = [[R|2L]].
  - do: 'Critical: R = 2√{[[0.036|0.4 × 10⁻⁶]]} = 2√{90,000} = 600 Ω.'
    because: Set α equal to ω_{0}.
  - do: Add 600 − 150 = 450 Ω in series.
    because: Resistances in series add.
  a: |-
    It rings, since 2,083 < 8,333
    Add 450 Ω
  check: With 600 Ω, α = [[600|0.072]] ≈ 8,333 per second, equal to ω_{0}.
```

## Traps

```quarry-traps
- Multiplying C by the voltage, or L by the current, where the law asks for the slope.
- Adding series capacitors as if they were resistors.
- Carrying a capacitor's current or an inductor's voltage across a switch. Only v_{C} and i_{L} carry over.
- Finding τ with the switch in its old position, or with one resistor when the part sees several.
- Restarting a transient at 0 or at the supply's voltage when the last one had not finished.
- Using α = [[R|2L]] for a parallel circuit, or comparing α with hertz.
- Leaving milli or micro out of a time constant or a natural frequency.
```

## Quick checks

```quarry-quick
- id: electrical-engineering/energy-storage-and-transients/quick/a-4-f-capacitor-s-voltage-climbs
  q: A 4 μF capacitor's voltage climbs at 750 V/s. Its current?
  a: "3 mA, because (4 × 10⁻⁶)(750) = 0.003 A."
- id: electrical-engineering/energy-storage-and-transients/quick/15-f-and-10-f-in
  q: "15 μF and 10 μF in series: the equivalent capacitance?"
  a: "6 μF, because [[15 · 10|25]] = 6."
- id: electrical-engineering/energy-storage-and-transients/quick/a-circuit-has-settled-with-a
  q: A circuit has settled, with a steady 0.2 A through a 90 mH inductor of no resistance. The inductor's voltage?
  a: "0 V, because the current has no slope. The size of L does not matter."
- id: electrical-engineering/energy-storage-and-transients/quick/a-capacitor-at-3-v-is
  q: A capacitor at 3 V is switched onto a 9 V supply through 2 kΩ, + end to + end. The current at the first instant?
  a: "3 mA, because the capacitor holds 3 V, which leaves 6 V across the 2 kΩ."
- id: electrical-engineering/energy-storage-and-transients/quick/the-time-constant-of-60-mh
  q: The time constant of 60 mH in series with 30 Ω?
  a: "2 ms, because [[0.060|30]] = 0.002 s."
- id: electrical-engineering/energy-storage-and-transients/quick/a-voltage-heads-from-0-v
  q: A voltage heads from 0 V for 20 V with τ = 5 ms. Where is it after 15 ms?
  a: About 19.0 V, because 15 ms is 3τ and 20(1 − e^{−3}) ≈ 19.0.
- id: electrical-engineering/energy-storage-and-transients/quick/a-circuit-has-900
  q: A circuit has α = 900 per second and ω_{0} = 850 rad/s. Does it ring?
  a: No. α is above ω_{0}, so it is overdamped.
- id: electrical-engineering/energy-storage-and-transients/quick/a-loop-peaks-at-12-khz
  q: A loop peaks at 12 kHz with Q = 30. Its bandwidth?
  a: "400 Hz, because [[12,000|30]] = 400."
```
