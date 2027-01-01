---
id: "8f9f7730-b933-53d0-a66b-9b6f08bbb135"
slug: practice
title: 'Analog electronics and power: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Analog electronics and power: practice

## Worked examples

```quarry-examples
- id: electrical-engineering/analog-electronics-and-power/example/from-a-transformer-to-a-steady-9-v
  title: From a transformer to a steady 9 V
  q: On paper, the low-voltage side of a transformer gives 10 V RMS at 50 Hz to a bridge of silicon diodes and 2,200 μF. A linear regulator with a dropout of 2 V makes 9 V from it, for a load of 0.22 A. Does the regulator hold its output, and about how much heat does it make?
  steps:
  - do: 'Highest voltage at the capacitor: 10 · √{2} − 1.4 ≈ 12.74 V.'
    because: It is the peak of the wave less two silicon diodes.
  - do: 'Ripple: [[0.22|100 · 0.0022]] = 1 V, so the lowest voltage is 11.74 V.'
    because: A bridge refills 100 times a second at 50 Hz, and a linear regulator draws its load's current.
  - do: The regulator needs 9 + 2 = 11 V. It has at least 11.74 V, so it holds.
    because: The lowest point of the ripple is the one to compare.
  - do: The average input is about 12.74 − 0.5 = 12.24 V, so the heat is (12.24 − 9) · 0.22 ≈ 0.71 W.
    because: Heat builds up over many cycles, so the average input counts here.
  a: Yes, with about 0.7 V to spare, and it makes about 0.7 W of heat
  check: The lowest input, 11.74 V, is 0.74 V above the 11 V needed. Power in is about 12.24 · 0.22 = 2.69 W, power out is 9 · 0.22 = 1.98 W, and the difference is 0.71 W.
- id: electrical-engineering/analog-electronics-and-power/example/a-fan-that-starts-at-a-set-temperature
  title: A fan that clears damp air
  q: A humidity sensor gives 0.8 V in perfectly dry air and 26 mV more for each percent of relative humidity. A non-inverting amplifier, with 30 kΩ from its output to its − input and 15 kΩ from there to ground, feeds the + input of a comparator. The chips run from 12 V. Their outputs reach 10.7 V at the highest, even while they give 5 mA, and nearly 0 V at the lowest. Through a base resistor the comparator drives an NPN transistor, with β at least 160. Its data sheet calls it fully on at 85 mA with a base current of 4 mA. Its emitter is at ground, and its base is at 0.7 V while it conducts. It switches a fan that never draws more than 85 mA, not even while it starts, with a flyback diode across it. At which voltage must the comparator's − input be held, so that the fan starts as the humidity rises past 65%? And how large may the base resistor be, if the transistor is to be fully on by its data sheet?
  steps:
  - do: The gain is 1 + [[30|15]] = 3.
    because: The 30 kΩ is R_{f} and the 15 kΩ is R_{g}.
  - do: At 65% the sensor gives 0.8 + 65 · 0.026 = 2.49 V, and the amplifier gives 3 · 2.49 = 7.47 V. So hold the − input at 7.47 V.
    because: Above 65% the + input is then the higher one, and the comparator's output goes to its highest voltage.
  - do: The base needs 4 mA.
    because: β alone would ask for 85 ÷ 160 ≈ 0.53 mA. Fully on takes more than that bare minimum, which is why the data sheet gives a value of its own.
  - do: The base resistor may be [[10.7 − 0.7|4]] = 2.5 kΩ at most.
    because: The base takes 0.7 V of the 10.7 V, and a larger resistor would let less than 4 mA through.
  a: Hold the − input at 7.47 V, and make the base resistor 2.5 kΩ at most
  check: At 100% the sensor gives 0.8 + 2.6 = 3.4 V and the amplifier 10.2 V. That is below 10.7 V, so the amplifier is not saturated at any humidity. In the base path, 4 mA · 2.5 kΩ = 10 V, and 10.7 − 10 = 0.7 V is left for the base. The 4 mA is within the 5 mA that the output can give.
- id: electrical-engineering/analog-electronics-and-power/example/fit-a-signal-to-a-converter
  title: Fit a signal to a converter
  q: A sensor swings between −0.3 V and +0.2 V. A chip that reads voltages wants 0 V to 5 V. An inverting summing amplifier on +12 V and −12 V, with R_{f} = 40 kΩ, takes the sensor through R_{1} and a steady −5 V through R_{2}. Choose R_{1} and R_{2} so that −0.3 V gives 5 V and +0.2 V gives 0 V.
  steps:
  - do: The output has to move 5 V for 0.5 V at the input, the other way around, so the sensor's weight is −10.
    because: The lowest input has to give the highest output.
  - do: '[[40|R_{1}]] = 10, so R_{1} = 4 kΩ.'
    because: The size of each weight is R_{f} over the signal's own resistor.
  - do: At +0.2 V the sensor's part is −2 V, so the steady part has to be +2 V.
    because: The two parts have to add to 0 V there.
  - do: −[[40|R_{2}]] · (−5) = 2, so R_{2} = 100 kΩ.
    because: The −5 V comes out with its sign turned.
  a: R_{1} = 4 kΩ and R_{2} = 100 kΩ
  check: 'At −0.3 V: −10 · (−0.3) + 2 = 5 V. At +0.2 V: −10 · 0.2 + 2 = 0 V.'
- id: electrical-engineering/analog-electronics-and-power/example/a-lamp-that-runs-from-one-cell
  title: A lamp that runs from one cell
  q: Three white LEDs in series, 3.1 V each, run at 20 mA with a 35 Ω resistor in series. A boost converter with an efficiency of 85% feeds them from a 3.7 V cell that holds 1,400 mAh. What voltage does the converter have to give, what is its ideal duty cycle, and about how long does the cell last?
  steps:
  - do: V_{out} = 3 · 3.1 + 0.02 · 35 = 9.3 + 0.7 = 10 V.
    because: 'KVL: the LEDs and the resistor are in series.'
  - do: "1 − D = [[3.7|10]], so D = 0.63."
    because: It is the ideal boost ratio.
  - do: Power out is 10 · 0.02 = 0.2 W, so the cell gives [[0.2|0.85 · 3.7]] ≈ 0.0636 A.
    because: Power in is power out divided by the efficiency, and the cell gives it at 3.7 V.
  - do: "1,400 mAh ÷ 63.6 mA ≈ 22 hours."
    because: Milliampere-hours divided by milliamperes give hours.
  a: "10 V, D = 0.63, and about 22 hours"
  check: "3.7 ÷ 0.37 = 10 V, and 10 − 9.3 = 0.7 V drives 20 mA through 35 Ω. The cell holds about 3.7 · 1.4 = 5.18 Wh. 85% of that is 4.4 Wh, and 4.4 ÷ 0.2 = 22 h."
```

## Traps

```quarry-traps
- Setting v_{+} = v_{−} for a comparator, or for an amplifier whose output has reached its limit.
- Dropping the 1 in 1 + [[R_{f}|R_{g}]], or the minus sign in −[[R_{f}|R_{in}]].
- Joining an LED to a supply with nothing in series that limits the current.
- Taking one diode drop off for a bridge, or using the AC frequency in place of twice that frequency for its ripple.
- Reading a MOSFET's threshold voltage as the gate voltage that turns it fully on.
- Taking β · I_{B} as the collector current of a switch that is fully on, where the load sets the current.
- Choosing a linear regulator without working out its heat at the highest input and its dropout at the lowest.
```

## Quick checks

```quarry-quick
- id: electrical-engineering/analog-electronics-and-power/quick/a-non-inverting-amplifier-has-r-f
  q: A non-inverting amplifier has R_{f} = 45 kΩ and R_{g} = 5 kΩ, and its output can reach 10 V. What does it make of 0.3 V?
  a: "3 V, because 1 + [[45|5]] = 10 and 3 V is inside the limit."
- id: electrical-engineering/analog-electronics-and-power/quick/an-inverting-amplifier-has-r-in
  q: An inverting amplifier has R_{in} = 6 kΩ and R_{f} = 15 kΩ. The input is −0.8 V. What is the output?
  a: "+2 V, because −[[15|6]] = −2.5 and −2.5 · (−0.8) = 2."
- id: electrical-engineering/analog-electronics-and-power/quick/a-comparator-has-1-25-v-at
  q: A comparator has 1.25 V at its + input. The voltage at its − input climbs from 1 V to 1.5 V. What does the output do?
  a: It drops from high to low when the − input passes 1.25 V, because then the − input is the higher one.
- id: electrical-engineering/analog-electronics-and-power/quick/a-blue-led-with-v-f
  q: A blue LED with V_{F} = 3.1 V is to run at 12 mA from 9.1 V. Which resistor?
  a: "500 Ω, because 9.1 − 3.1 = 6 V and 6 ÷ 0.012 = 500."
- id: electrical-engineering/analog-electronics-and-power/quick/a-bridge-at-50-hz-feeds
  q: A bridge at 50 Hz feeds 0.5 A from 2,000 μF. How large is the ripple?
  a: "2.5 V, because it is refilled 100 times a second and [[0.5|100 · 0.002]] = 2.5."
- id: electrical-engineering/analog-electronics-and-power/quick/an-npn-transistor-with-of
  q: An NPN transistor with β of at least 60 has to switch 90 mA. What is the least base current, and why do you give it more?
  a: "1.5 mA by the β. You give several times that, as the data sheet asks, so that the transistor is fully on even with a low β."
- id: electrical-engineering/analog-electronics-and-power/quick/an-amplifier-s-g-m-doubles-and
  q: An amplifier has its source or emitter at ground for the wave. Its g_{m} doubles, and the whole resistance at its output halves. What happens to its small-signal gain?
  a: Nothing, because the gain is −g_{m}R, and the two changes cancel.
- id: electrical-engineering/analog-electronics-and-power/quick/a-5-v-supply-is-needed
  q: A 5 V supply is needed from a cell of 3.7 V. Linear regulator or switching converter, and which kind?
  a: A switching converter, and a boost. A linear regulator can only go down.
```
