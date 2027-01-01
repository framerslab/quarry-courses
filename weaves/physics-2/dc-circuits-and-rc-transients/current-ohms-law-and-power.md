---
id: f1e6786c-fde9-5c98-9cec-104c88d47146
slug: current-ohms-law-and-power
title: Current, Ohm's law, and power
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Current, Ohm's law, and power

## In plain words

On a ski hill you can count the skiers each minute, measure the drop in height, and see how narrow and bumpy the run is. An electric circuit, a closed path that charge travels around, has three such numbers for each of its parts. The **current** I is how much charge passes a point each second: 1 ampere (A) is 1 coulomb per second. The **voltage** V across a part is the energy each coulomb gives up there, or gains in a battery: 1 volt is 1 joule per coulomb. The **resistance** R is how many volts drive each ampere through: 1 ohm (Ω) is 1 volt per ampere. Multiply charge per second by energy per coulomb and you have energy per second, which is **power**.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Current I
    - C each second
  - - Voltage V
    - J each coulomb
  - - Power I × V
    - J each second
caption: 'Coulombs each second times joules each coulomb gives joules each second: I × V = P.'
```

![A calculation drawn in stages](./assets/diagrams/current-ohms-law-and-power-picture-1.svg)

## Why it works

In a time Δt a charge ΔQ = I Δt passes, and each coulomb gives up V joules, so the energy delivered is I V Δt and the power is P = I V. In a resistor that energy becomes heat: electrons sped up by the voltage keep hitting the vibrating atoms of the metal and pass the energy on. That V and I grow in step is a finding about materials, not a definition. In a metal held at one temperature, twice the voltage drives twice the current. A lamp's filament heats up as the current grows and its resistance rises, so there the ratio [[V|I]] changes.

## The rule

Current is I = [[dQ|dt]], which is [[ΔQ|Δt]] when the flow is steady, in the direction positive charge would move. Resistance is R = [[V|I]]. **Ohm's law**: for many materials at a fixed temperature R is the same at every voltage, so V = I R. Where the current enters a part at its end of higher potential, that part takes the power P = I V, in watts (W). A battery that drives the current gives out I V instead. In a resistor all the power becomes heat, and P = I V = I² R = [[V²|R]].

## How to do it

1. Write what you know in amperes, volts, ohms and seconds. Turn milliamperes into amperes and minutes into seconds first.
2. For a charge, use ΔQ = I Δt.
3. For the missing one of V, I and R, use V = I R.
4. For power, pick the form that uses the two numbers you have: I V, I² R or [[V²|R]].
5. For the energy at a steady power, multiply the power by the time: joules are watts times seconds.
6. Check the power with a second form.

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/example
title: A cup warmer on a desk
q: A cup warmer runs from a 5.0 V port and draws a steady 1.6 A. Find its resistance and its power, and the charge that passes through it and the energy it takes in 5.0 minutes.
steps:
- do: R = [[V|I]] = [[5.0 V|1.6 A]] = 3.125 Ω, about 3.1 Ω.
  because: Resistance is volts for each ampere.
- do: P = I V = 1.6 · 5.0 = 8.0 W.
  because: Each second 1.6 C pass, and each coulomb gives up 5.0 J.
- do: Δt = 5.0 · 60 = 300 s, so ΔQ = I Δt = 1.6 · 300 = 480 C.
  because: An ampere is a coulomb per second, so the time has to be in seconds.
- do: Energy = P Δt = 8.0 · 300 = 2,400 J.
  because: A watt is a joule per second.
a: |-
  R ≈ 3.1 Ω
  P = 8.0 W
  Charge = 480 C
  Energy = 2,400 J
check: 'By the charge: 480 C at 5.0 J each is 2,400 J. By the heat formula: I² R = 1.6² · 3.125 = 8.0 W.'
```

## The trap

Saying that a resistor uses up current. Charge is not destroyed and does not pile up, so the current that leaves a resistor equals the current that entered it. What each coulomb loses on the way through is energy, and that loss is the voltage across the resistor.

## Other ways to see it

```quarry-ways
- label: By the units
  text: 'An ampere is a coulomb per second, and a volt is a joule per coulomb. Multiply them and the coulombs cancel: [[C|s]] · [[J|C]] = [[J|s]], and a joule per second is a watt. If you forget whether power is I V or [[V|I]], the units tell you.'
- label: As a straight line
  text: Measure the volts across a resistor for several currents and plot the points. For a material that follows Ohm's law they lie on a straight line through zero, and its steepness, volts per ampere, is R. A filament lamp gives a line that bends upward as it heats.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Volts against amperes, R = 5 Ω
        data:
          values:
          - i: 0
            v: 0
          - i: 1
            v: 5
          - i: 2
            v: 10
          - i: 3
            v: 15
        encoding:
          x:
            field: i
            type: quantitative
            title: Current (A)
          "y":
            field: v
            type: quantitative
            title: Voltage (V)
        layer:
        - mark: line
        - mark: point
        - mark: text
          data:
            values:
            - i: 2
              v: 10
              label: "2 A, 10 V"
          encoding:
            text:
              field: label
    caption: 'A resistor of 5 Ω: 5 V at 1 A, 10 V at 2 A and 15 V at 3 A, on a straight line through zero.'
- label: Two resistors, two answers
  text: 'Which gives more heat, 2 Ω or 8 Ω? It depends on what they share. With 3 A through each, I² R gives 18 W and 72 W: the larger wins. With 12 V across each, [[V²|R]] gives 72 W and 18 W: the smaller wins. Ask what is the same for both before you pick a formula.'
```

## Common mistakes

```quarry-counter
- wrong: A 1,500 W heater must have more resistance than a 60 W lamp on the same 120 V outlet.
  why: Both have the same voltage, so P = [[V²|R]] and the larger power needs the smaller resistance.
  right: The heater has [[120²|1,500]] = 9.6 Ω and the lamp has [[120²|60]] = 240 Ω.
- wrong: "1.6 A for 5.0 minutes carries 1.6 · 5.0 = 8.0 C."
  why: An ampere is a coulomb per second, and the time was left in minutes.
  right: "1.6 · 300 = 480 C."
```

## Tips

- Say the units out loud: amperes are coulombs per second, volts are joules per coulomb, watts are joules per second.
- A kilowatt-hour on a power bill is an energy, not a power: 1,000 W for 3,600 s is 3.6 × 10^{6} J.
- The voltage of a wall outlet swings back and forth many times a second. Its 120 V or 230 V is an effective value, and with it V = I R and P = I V hold for a heater or a filament lamp. Keep outlets to paper problems: that voltage can kill.

## Reminders

```quarry-remind
- skill: Potential energy and voltage
  text: Power P = I V equals charge per second (I) multiplied by energy per coulomb (V).
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/ladder/rung-1-charge-into-a-watch
  title: 'Rung 1: charge through a watch'
  q: A fitness watch charges at a steady 0.15 A for 40 minutes. How much charge passes through it?
  steps:
  - do: Δt = 40 · 60 = 2,400 s.
    because: Amperes count coulombs per second.
  - do: ΔQ = I Δt = 0.15 · 2,400 = 360 C.
    because: In each second 0.15 C passes.
  a: "360 C"
  check: "0.15 A is 0.15 · 60 = 9.0 C in a minute, and 40 such minutes make 360 C."
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/ladder/rung-2-volts-and-watts-from-milliamperes
  title: 'Rung 2: volts and watts from milliamperes'
  q: A 220 Ω resistor in an alarm panel carries 45 mA. What is the voltage across it, and how much heat does it give off each second?
  steps:
  - do: I = 45 mA = 0.045 A.
    because: "1,000 mA make 1 A, and an ohm is a volt per ampere."
  - do: V = I R = 0.045 · 220 = 9.9 V.
    because: Ohm's law, with the current and the resistance known.
  - do: P = I V = 0.045 · 9.9 = 0.4455 W, about 0.45 W.
    because: Heat each second is power.
  a: "9.9 V, and about 0.45 J of heat each second"
  check: '[[V²|R]] = [[98.01|220]] = 0.4455 W.'
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/ladder/rung-3-the-same-pad-on-a-lower-voltage
  title: 'Rung 3: the same pad on a lower voltage'
  q: A heating pad gives 36 W when it runs on 24 V. Its resistance stays the same. What power does it give on 18 V?
  steps:
  - do: From P = [[V²|R]], R = [[V²|P]] = [[24²|36]] = [[576|36]] = 16 Ω.
    because: The resistance is what stays the same, so find it first.
  - do: 'On 18 V: P = [[18²|16]] = [[324|16]] = 20.25 W, about 20 W.'
    because: Same resistance, new voltage.
  a: about 20 W
  check: 'The voltage is [[18|24]] = 0.75 of what it was, and the power goes with its square: 0.75² · 36 = 20.25 W. The current falls too, from 1.5 A to 1.125 A, and 1.125 · 18 = 20.25 W.'
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/ladder/rung-4-a-current-that-changes
  title: 'Rung 4: a current that changes'
  q: The current in a wire falls in a straight line, I(t) = 6.0 − 0.50 t, with I in amperes and t in seconds. How much charge passes from t = 0 to t = 8.0 s, and what steady current would carry the same charge?
  steps:
  - do: Q = ∫_{0}^{8} (6.0 − 0.50 t) dt.
    because: I = [[dQ|dt]], so the charge is the integral of the current. I Δt works only for a steady current.
  - do: Q = 6.0 · 8 − 0.25 · 8² = 48 − 16 = 32 C.
    because: The antiderivative is 6.0 t − 0.25 t².
  - do: Steady current = [[32 C|8.0 s]] = 4.0 A.
    because: The average current is the charge divided by the time.
  a: "32 C, the same as a steady 4.0 A"
  check: The current runs from 6.0 A to 2.0 A in a straight line, so its average is [[6.0 + 2.0|2]] = 4.0 A, and 4.0 · 8.0 = 32 C.
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/flash/what-does-a-current-of-3
  q: What does a current of 3 A tell you?
  a: "3 coulombs of charge pass each point every second."
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/flash/6-resistor-carries-2-a-what
  q: A 6 Ω resistor carries 2 A. What is the voltage across it?
  a: "12 V, because V = I R = 2 · 6."
- id: physics-2/dc-circuits-and-rc-transients/current-ohms-law-and-power/flash/two-resistors-have-the-same-voltage
  q: Two resistors have the same voltage across them. Which gives off more heat?
  a: The one with less resistance, because P = [[V²|R]].
```

## More pictures

```quarry-visuals
- kind: explorer
  name: lines
  params:
    m: 2
    b: 0
  caption: Leave b at 0, read x as amperes and y as volts, and the slope m is the resistance in ohms. A steeper line needs more volts for each ampere.
```

![graph](./assets/diagrams/current-ohms-law-and-power-picture-2.svg)
