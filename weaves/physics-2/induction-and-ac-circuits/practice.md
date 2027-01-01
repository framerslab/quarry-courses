---
id: ca63be48-7234-589f-9927-9cde4e3258b4
slug: practice
title: 'Induction and AC circuits: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Induction and AC circuits: practice

## Worked examples

```quarry-examples
- id: physics-2/induction-and-ac-circuits/example/a-string-over-a-magnet
  title: A string over a magnet
  q: The pickup of an electric guitar is a coil of 6,000 turns around a small magnet. A steel string that swings above it 196 times a second makes the flux through each turn rise and fall by 4.0 × 10^{−8} sin ωt webers. The coil has 2.5 H and 7,000 Ω. It is joined to an amplifier that acts like a resistor of 1.0 × 10^{6} Ω. What is the rms emf of the coil, and what share of it reaches the amplifier?
  steps:
  - do: ω = 2π × 196 ≈ 1,232 rad/s. The peak emf is NΦ_{0}ω = 6,000 × 4.0 × 10^{−8} × 1,232 ≈ 0.296 V.
    because: Faraday's law. The slope of Φ_{0} sin ωt is at most Φ_{0}ω, and the steady flux of the magnet adds nothing.
  - do: The rms emf is [[0.296|1.414]] ≈ 0.21 V.
    because: It is a sine wave.
  - do: X_{L} = 1,232 × 2.5 = 3,080 Ω.
    because: X_{L} = ωL. Coil, resistance and amplifier are in series.
  - do: Z = √{1,007,000² + 3,080²} ≈ 1,007,000 Ω, so the amplifier gets [[1,000,000|1,007,000]] ≈ 0.99 of the emf.
    because: One current runs through everything, so the voltages stand to each other as the ohms do. At a right angle, 3,080 Ω hardly add to a million. An amplifier of only 7,000 Ω would get less than half of the emf.
  a: |-
    About 0.21 V rms
    About 99% of it
  check: In a quarter cycle, [[1|784]] s, the changing part of the flux linkage climbs from 0 to 2.4 × 10^{−4} Wb. The average emf there has the size 2.4 × 10^{−4} × 784 ≈ 0.19 V, below the peak of 0.296 V, as it should be. And the coil's 7,000 Ω take [[7,000|1,007,000]] ≈ 0.007 of the emf, which leaves about 0.99.
- id: physics-2/induction-and-ac-circuits/example/a-spark-from-twelve-volts
  title: A spark from twelve volts
  q: The ignition of an old car has two coils on one iron core. The first has 6.0 mH and 1.5 Ω and sits on 12 V. Find its final current and its time constant. Then a switch cuts it off, and the current falls to 0 in 0.10 ms, at a steady rate. What emf does the first coil make? The second coil has 100 times as many turns, and all of the flux goes through both. It carries no current until the spark jumps. What voltage does it make for the spark plug, and how much energy is there?
  steps:
  - do: I = [[12|1.5]] = 8.0 A, and τ = [[0.0060|1.5]] = 4.0 ms.
    because: In the end only the resistance limits the current, and τ = [[L|R]].
  - do: The emf of the first coil is 0.0060 × [[8.0|0.00010]] = 480 V.
    because: In size L|[[ΔI|Δt]]|. The switch sets the time here, not τ, and it leaves the current very little.
  - do: The second coil makes 480 × 100 = 48,000 V.
    because: 'Both coils hold the same changing flux, so each turn has the same voltage. So many volts can kill: keep your hands off the ignition of a running engine.'
  - do: The energy is [[1|2]] × 0.0060 × 8.0² ≈ 0.19 J.
    because: It was stored in the field while the current ran.
  a: "8.0 A and 4.0 ms\n480 V\n48,000 V and 0.19 J"
  check: 'At 8.0 A the resistance takes 8.0 × 1.5 = 12 V, the whole battery. At its first speed, [[12|0.0060]] = 2,000 A/s, the current would get there in 4.0 ms, which is τ. Average current times voltage times time in the first coil: 4.0 × 480 × 0.00010 ≈ 0.19 J. The high voltage comes with no extra energy. And 48,000 ÷ 100 = 480 V, as in the first coil.'
- id: physics-2/induction-and-ac-circuits/example/the-coil-under-a-pan
  title: The coil under a pan
  q: Under the glass of an induction stove, a coil of 80 µH and a capacitor of 0.33 µF are in series. With a pan on top the circuit acts as if it had a resistance of 4.0 Ω. A source of 120 V rms drives it at its resonance. Find the frequency, the current, the power, and the voltage across the coil's reactance.
  steps:
  - do: LC = 80 × 10^{−6} × 0.33 × 10^{−6} = 2.64 × 10^{−11} s², so ω_{0} ≈ 1.95 × 10^{5} rad/s and f_{0} ≈ 31 kHz.
    because: ω_{0} = [[1|√{LC}]], and f_{0} = [[ω_{0}|2π]].
  - do: I_{rms} = [[120|4.0]] = 30 A.
    because: At resonance Z = R.
  - do: P_{avg} = 30² × 4.0 = 3,600 W.
    because: P_{avg} = I_{rms}²R. The heat is made in the bottom of the pan, mostly by eddy currents, apart from a small loss in the coil.
  - do: X_{L} = 1.95 × 10^{5} × 80 × 10^{−6} ≈ 15.6 Ω, so the voltage is 30 × 15.6 ≈ 470 V.
    because: V = IX for the coil alone.
  a: |-
    About 31 kHz
    30 A and 3,600 W
    About 470 V
  check: Q = [[15.6|4.0]] ≈ 3.9, and 3.9 × 120 ≈ 470 V. The power is also 120 × 30 = 3,600 W, since the power factor is 1.
- id: physics-2/induction-and-ac-circuits/example/from-a-wind-turbine-to-a
  title: From a wind turbine to a farm
  q: The generator of a small wind turbine has a coil of 200 turns, each 0.045 m², that turns 20 times a second in a field of 0.50 T. Find its rms voltage. It sends 20 kW into the wires that lead to a farm, 0.80 Ω in all. How much is lost in them? How much would be lost if a transformer first raised the voltage ten times? Leave out other losses and take the power factor as 1.
  steps:
  - do: NBA = 200 × 0.50 × 0.045 = 4.5 Wb and ω = 2π × 20 = 40π ≈ 126 rad/s, so the peak is 4.5 × 40π ≈ 565 V.
    because: The peak of a turning coil's emf is NBAω.
  - do: V_{rms} = [[565|1.414]] ≈ 400 V.
    because: Power needs the rms value.
  - do: I_{rms} = [[20,000|400]] = 50 A, and the loss is 50² × 0.80 = 2,000 W.
    because: 'The wires get warm by the current: I²R.'
  - do: At 4,000 V the current is 5.0 A, and the loss is 5.0² × 0.80 = 20 W.
    because: Ten times the voltage, a tenth of the current, a hundredth of the heat.
  a: |-
    About 400 V
    2,000 W
    20 W
  check: A quarter turn lasts 0.0125 s and takes the linkage from 4.5 Wb to 0. That is 360 V on average, below the peak of 565 V. In shares of the 20 kW the losses are 10% and 0.1%, a factor of 100, the square of 10.
```

## Traps

```quarry-traps
- Measuring the angle in BA cos θ from the face of the loop. It is measured from the normal.
- Letting the induced current oppose the field. It opposes the change, so it props up a flux that shrinks.
- Expecting an emf because the flux is large. Only the rate of change counts, and at the peak of the flux it is 0.
- Writing τ = LR for a coil and a resistor. The resistance goes below the line.
- Putting the frequency in hertz where ω belongs, which leaves out a factor of 2π.
- Adding the voltages of a resistor, a coil and a capacitor as plain numbers instead of as arrows.
- Using the peak where an average power is asked for, or the rms value where the highest voltage counts.
```

## Quick checks

```quarry-quick
- id: physics-2/induction-and-ac-circuits/quick/a-field-of-0-40-t
  q: A field of 0.40 T makes an angle of 30° with the face of a loop of 0.050 m². How large is the flux?
  a: "0.010 Wb, because the angle from the normal is 60°, and 0.40 × 0.050 × 0.50 = 0.010."
- id: physics-2/induction-and-ac-circuits/quick/the-flux-through-each-of-80
  q: The flux through each of 80 turns falls steadily from 0.012 Wb to 0.003 Wb in 0.060 s. How large is the emf?
  a: "12 V, because 80 × [[0.009|0.060]] = 12."
- id: physics-2/induction-and-ac-circuits/quick/you-pull-a-magnet-s-south
  q: You pull a magnet's south pole away from a metal ring. Which pole does the ring turn toward the magnet?
  a: A north pole. It attracts the south pole and so works against its leaving.
- id: physics-2/induction-and-ac-circuits/quick/a-rod-of-0-25-m
  q: A rod of 0.25 m moves at 8.0 m/s through a field of 0.30 T. The rod, its motion and the field are all at right angles, and nothing is joined to the rod. What is its emf, and how strongly does the field hold it back?
  a: "0.60 V, because Bℓv = 0.30 × 0.25 × 8.0. At a steady speed nothing holds it back, because no current flows."
- id: physics-2/induction-and-ac-circuits/quick/a-coil-of-1-2-h
  q: A coil of 1.2 H and 40 Ω is switched onto a battery. When has its current reached 63% of its final value?
  a: 'After 0.030 s, one time constant: [[1.2|40]] = 0.030.'
- id: physics-2/induction-and-ac-circuits/quick/the-capacitor-of-an-lc-circuit
  q: The capacitor of an LC circuit is replaced by one four times as large. What happens to the frequency?
  a: It halves, because f_{0} goes with [[1|√{C}]].
- id: physics-2/induction-and-ac-circuits/quick/in-series-r-is-15-the
  q: In series, R is 15 Ω, X_{L} is 45 Ω and X_{C} is 25 Ω. What is the impedance, and which is ahead, the voltage or the current?
  a: "25 Ω, because √{15² + 20²} = 25. The voltage is ahead, because the coil's reactance is the larger one."
- id: physics-2/induction-and-ac-circuits/quick/a-transformer-has-2-400-turns
  q: A transformer without losses has 2,400 turns on 240 V rms and 120 turns on the other coil. What are the rms value and the peak of the second voltage?
  a: "12 V rms, a twentieth of 240 V, with a peak of about 17 V."
```
