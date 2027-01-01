---
id: "1860de6c-e02f-520c-afb8-ac8aede5df7d"
slug: practice
title: 'AC phasors and transformers: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# AC phasors and transformers: practice

## Worked examples

```quarry-examples
- id: electrical-engineering/ac-phasors-and-transformers/example/a-resistor-that-sets-a-delay
  title: A resistor that sets a delay
  q: A source of 5 cos(10,000t) V drives a resistor R in series with a 10 nF capacitor. The output is the capacitor's voltage. Which R makes the output lag the source by 60°, and what is the output's peak?
  steps:
  - do: By the divider, V_{C} = 5 · [[1/(jωC)|R + 1/(jωC)]] = [[5|1 + jωRC]].
    because: Multiplying top and bottom by jωC clears the small fractions.
  - do: 'The bottom has the angle arctan(ωRC), so the output lags by that angle. Set it to 60°: ωRC = tan 60° = √{3}.'
    because: Dividing by a complex number subtracts its angle.
  - do: R = [[√{3}|10,000 · 10 × 10^{−9}]] = 10,000√{3} ≈ 17,300 Ω.
    because: ωC = 0.0001 S.
  - do: The bottom has the size √{1² + 3} = 2, so the peak is 5 ÷ 2 = 2.5 V.
    because: (ωRC)² = 3.
  a: R ≈ 17.3 kΩ, and a peak of 2.5 V
  check: The capacitor is −j10 kΩ, so Z ≈ 17.3 − j10 kΩ ≈ 20 ∠ −30° kΩ. The current is 5 V ÷ 20 kΩ = 0.25 mA at +30°, and the capacitor's voltage is 0.25 mA · 10 kΩ = 2.5 V at 30° − 90° = −60°.
- id: electrical-engineering/ac-phasors-and-transformers/example/a-steady-voltage-and-a-sinusoid-at-once
  title: A steady voltage and a sinusoid at once
  q: The voltage 3 + 5 cos(1,000t) V is applied to a 300 Ω resistor in series with a 0.4 H coil. Find the current in steady state and the average power in the resistor.
  steps:
  - do: 'The steady 3 V alone: the coil acts like a wire, so the current is 3 ÷ 300 = 0.01 A, or 10 mA.'
    because: 'Superposition: in a linear circuit you may find the current from each part of the voltage alone and add the currents. A steady voltage has ω = 0.'
  - do: 'The sinusoid alone: Z = 300 + j(1,000)(0.4) = 300 + j400 = 500 ∠ 53.1° Ω, so the phasor is 5 ÷ (500 ∠ 53.1°) = 0.01 ∠ −53.1° A.'
    because: This part has ω = 1,000 rad/s and its own impedance.
  - do: 'Add as functions of time: i(t) = 10 + 10 cos(1,000t − 53.1°) mA.'
    because: The two parts have different frequencies, so their phasors may not be added.
  - do: 'Power: 0.01² · 300 = 0.03 W from the steady part, and ([[0.01|√{2}]])² · 300 = 0.015 W from the sinusoid. Together 0.045 W.'
    because: In i² the cross term is a constant times a cosine, which averages to zero, so the averages of the two squares add.
  a: i(t) ≈ 10 + 10 cos(1,000t − 53.1°) mA, and 45 mW
  check: The coil uses no power on average, so the source must give 45 mW. The steady part gives 3 V · 10 mA = 30 mW, and the sinusoid gives [[1|2]] · 5 V · 10 mA · cos 53.1° ≈ 15 mW.
- id: electrical-engineering/ac-phasors-and-transformers/example/coupled-coil-energy
  title: Energy in two coupled coils
  q: The two windings of a choke measure 27 mH and 3 mH on their own and have a coupling coefficient of 0.7. They are joined in series, so one 2 A current runs through both. How much magnetic energy does the choke store if the current enters both windings at their dots, and how much if one winding is turned around?
  steps:
  - do: 'Find the mutual inductance: M = k√{L_{1}L_{2}} = 0.7√{27 · 3} = 0.7 · 9 = 6.3 mH.'
    because: Two coils can share at most √{L_{1}L_{2}} = 9 mH, and k = 0.7 says these two reach seven tenths of that.
  - do: 'With the current into both dots, add the shared energy: [[1|2]] · 27 · 2² + [[1|2]] · 3 · 2² + 6.3 · 2² = 54 + 6 + 25.2 = 85.2 mJ.'
    because: The two fields run the same way around the core and help each other. Both currents are the same 2 A, so Mi_{1}i_{2} is M times 2², and millihenries times amperes squared give millijoules.
  - do: 'With one winding turned around, subtract it: 54 + 6 − 25.2 = 34.8 mJ.'
    because: The current now enters one dot and leaves the other, so the fields fight. The energy each coil stores alone does not change.
  a: "85.2 mJ with the current into both dots, and 34.8 mJ with one winding turned around"
  check: Seen from outside, the pair is one coil of 27 + 3 + 2 · 6.3 = 42.6 mH or 27 + 3 − 2 · 6.3 = 17.4 mH. At 2 A these store [[1|2]] · 42.6 · 4 = 85.2 mJ and [[1|2]] · 17.4 · 4 = 34.8 mJ.
- id: electrical-engineering/ac-phasors-and-transformers/example/correcting-through-a-transformer
  title: Correcting through a transformer
  q: 'On paper, a source of 20 V RMS at ω = 2,000 rad/s feeds a 4 : 1 ideal transformer whose secondary, the side with fewer turns, has a load of 3 + j4 Ω. Find the source current. Then find the capacitor across the primary that makes the power factor 1, and the source current with it in place.'
  steps:
  - do: From the primary the load looks like 4²(3 + j4) = 48 + j64 Ω, which has the size 80 Ω.
    because: The load is multiplied by the square of the turns ratio, and √{48² + 64²} = 80.
  - do: The source current is 20 ÷ 80 = 0.25 A, so P = 0.25² · 48 = 3 W and Q = 0.25² · 64 = 4 var.
    because: I_{rms}² times Z gives P + jQ.
  - do: C = [[4|2,000 · 20²]] = 0.000005 F.
    because: The capacitor must cancel all 4 var, and the size of what it takes is ωCV_{rms}² var.
  - do: The source current becomes 3 ÷ 20 = 0.15 A.
    because: At a power factor of 1, all the current is in step with the voltage.
  a: "0.25 A RMS before; C = 5 μF; 0.15 A RMS after"
  check: With the source at 20 ∠ 0° V, the primary draws [[3 − j4|20]] = 0.15 − j0.20 A, and the capacitor draws j(2,000)(0.000005)(20) = j0.20 A. Together they make 0.15 A, in step with the voltage.
```

## Traps

```quarry-traps
- Reading a phasor from a sine without taking 90° from its angle first.
- Adding phasors, or using one set of impedances, for two different frequencies.
- Adding the sizes of voltages, impedances or apparent powers that have different angles.
- Losing the minus sign in [[1|j]] = −j, which turns a capacitor into a coil.
- Using peaks where a formula wants RMS values, or dividing by √{2} for a wave that is not a sinusoid.
- Leaving out the conjugate in S = VI^{*}, so that the angles add when they should subtract.
- Reflecting an impedance with the turns ratio in place of its square, or the wrong way up.
```

## Quick checks

```quarry-quick
- id: electrical-engineering/ac-phasors-and-transformers/quick/a-cosine-less-a-sine
  q: Write 5 cos(ωt) − 5 sin(ωt) as one cosine.
  a: About 7.07 cos(ωt + 45°). The sine has the phasor −j, so the total is 5 − 5(−j) = 5 + j5.
- id: electrical-engineering/ac-phasors-and-transformers/quick/which-part-is-in-the-box
  q: A sealed box holds one part. Its phasors are V = 12 ∠ 50° V and I = 3 ∠ −40° A at ω = 200 rad/s. What is in the box?
  a: A 20 mH coil. Z = 4 ∠ 90° = j4 Ω, so ωL = 4 Ω and L = 4 ÷ 200 = 0.02 H.
- id: electrical-engineering/ac-phasors-and-transformers/quick/when-a-coil-and-a-capacitor-cancel
  q: At which ω do a 2 mH coil without resistance and a 5 μF capacitor in series have a total impedance of 0?
  a: "10,000 rad/s. There ωL = 20 Ω and [[1|ωC]] = 20 Ω, and j20 − j20 = 0."
- id: electrical-engineering/ac-phasors-and-transformers/quick/a-square-wave-against-a-sinusoid
  q: A square wave that jumps between +8 V and −8 V and a sinusoid with a peak of 8 V feed equal resistors. Which one heats its resistor more, and by how much?
  a: The square wave, twice as much. The averages of the squares are 64 V² and 32 V².
- id: electrical-engineering/ac-phasors-and-transformers/quick/reactive-power-from-two-readings
  q: A coil takes 30 W and 34 VA. Find its reactive power and its power factor.
  a: "16 var, because √{34² − 30²} = 16. The power factor is [[30|34]] ≈ 0.88, lagging."
- id: electrical-engineering/ac-phasors-and-transformers/quick/mutual-inductance
  q: A wireless charging pad has a 24 μH coil, and the phone lying on it has a 6 μH coil. Sliding the phone off center lowers the coupling coefficient from 0.5 to 0.2. By how much does the mutual inductance fall?
  a: By 3.6 μH. √{24 · 6} = 12 μH, so M goes from 0.5 · 12 = 6 μH to 0.2 · 12 = 2.4 μH.
- id: electrical-engineering/ac-phasors-and-transformers/quick/current-from-turns
  q: An ideal transformer has 500 primary turns and 25 secondary turns. The primary takes 0.3 A. What current does the load get?
  a: "6 A, because 500 · 0.3 = 25 · 6."
- id: electrical-engineering/ac-phasors-and-transformers/quick/turns-for-a-wanted-impedance
  q: Which turns ratio of an ideal transformer makes a 50 Ω load look like 800 Ω?
  a: "4 : 1, with the load on the side with fewer turns, because 800 ÷ 50 = 16 = 4²."
```
