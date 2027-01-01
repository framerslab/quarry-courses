---
id: "069cca51-56b4-5331-9466-45c19d0de121"
slug: mosfet-and-bjt-switches
title: MOSFET and BJT switches and gain
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# MOSFET and BJT switches and gain

## In plain words

Turn a faucet with one finger, and a strong flow of water starts or stops. A **transistor** is a faucet for electric current. It has three terminals: a small signal at one of them controls a much larger current between the other two. There are two main kinds. In a **MOSFET**, the control terminal is the gate. A voltage on the gate opens a path from the drain to the source, and no steady current flows into the gate. In a **BJT**, short for bipolar junction transistor, the control terminal is the base. A small current into the base lets a current perhaps a hundred times larger flow from the collector to the emitter. Driven hard, either kind works as a switch. Held part way open, it can amplify, which is the next lesson.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Drain current, k = 0.5 A/V² and Vth = 1.5 V
    data:
      values:
      - v: 0
        i: 0
        g: gate at 2.5 V
      - v: 0.25
        i: 0.109
        g: gate at 2.5 V
      - v: 0.5
        i: 0.188
        g: gate at 2.5 V
      - v: 0.75
        i: 0.234
        g: gate at 2.5 V
      - v: 1
        i: 0.25
        g: gate at 2.5 V
      - v: 5
        i: 0.25
        g: gate at 2.5 V
      - v: 0
        i: 0
        g: gate at 3 V
      - v: 0.25
        i: 0.172
        g: gate at 3 V
      - v: 0.5
        i: 0.312
        g: gate at 3 V
      - v: 0.75
        i: 0.422
        g: gate at 3 V
      - v: 1
        i: 0.5
        g: gate at 3 V
      - v: 1.25
        i: 0.547
        g: gate at 3 V
      - v: 1.5
        i: 0.562
        g: gate at 3 V
      - v: 5
        i: 0.562
        g: gate at 3 V
      - v: 0
        i: 0
        g: gate at 3.5 V
      - v: 0.25
        i: 0.234
        g: gate at 3.5 V
      - v: 0.5
        i: 0.438
        g: gate at 3.5 V
      - v: 0.75
        i: 0.609
        g: gate at 3.5 V
      - v: 1
        i: 0.75
        g: gate at 3.5 V
      - v: 1.25
        i: 0.859
        g: gate at 3.5 V
      - v: 1.5
        i: 0.938
        g: gate at 3.5 V
      - v: 1.75
        i: 0.984
        g: gate at 3.5 V
      - v: 2
        i: 1
        g: gate at 3.5 V
      - v: 5
        i: 1
        g: gate at 3.5 V
    mark: line
    encoding:
      x:
        field: v
        type: quantitative
        title: Drain to source (V)
      "y":
        field: i
        type: quantitative
        title: Drain current (A)
      color:
        field: g
        type: nominal
        title: Gate voltage
caption: 'The MOSFET of rung 4. On the steep left part it acts like a small resistor: the closed switch. On the flat part the gate alone sets the current: the amplifier.'
```

![Drain current, k = 0.5 A/V² and Vth = 1.5 V. Drain current (A) by Drain to source (V). gate at 2.5 V: 0 at 0, 0.109 at 0.25, 0.188 at 0.5, 0.234 at 0.75, 0.25 at 1 and 0.25 at 5. gate at 3 V: 0 at 0, 0.172 at 0.25, 0.312 at 0.5, 0.422 at 0.75, 0.5 at 1, 0.547 at 1.25, 0.562 at 1.5 and 0.562 at 5. gate at 3.5 V: from 0 at 0 up to 1 at 2 and level to 1 at 5.](./assets/diagrams/mosfet-and-bjt-switches-picture-1.svg)

## Why it works

A pin of a small controller chip gives a few milliamperes at 3.3 V or 5 V, while a motor or a lamp may need amperes at 12 V. With a transistor, the pin only steers, and the supply does the work. In a MOSFET, the gate is one plate of a tiny capacitor. Its charge pulls electrons into a channel between source and drain, and more charge makes a better channel. In a BJT, the base current opens the junction to the emitter, which sends out electrons in large numbers. The base is so thin that most of them pass through it to the collector.

## The rule

N-channel MOSFET, of the usual kind that is off with no gate voltage, in the simple square-law model: off while V_{GS}, the gate's voltage above the source, is below the **threshold voltage** V_{th}. Above it, let V_{ov} = V_{GS} − V_{th}. For V_{DS} < V_{ov}, the triode region, I_{D} = k(V_{ov}V_{DS} − [[V_{DS}²|2]]). For V_{DS} ≥ V_{ov}, the saturation region, I_{D} = [[k|2]]V_{ov}². The factor k belongs to the part. As a closed switch, V_{DS} is small and the MOSFET acts like a resistor R_{DS(on)}, its **on-resistance**. NPN BJT: it conducts with V_{BE} ≈ 0.7 V. While its collector is above its base, in the active region, I_{C} = β · I_{B}, where β is the **current gain**. When β · I_{B} is more than the load lets through, the BJT is saturated, and with base current to spare it is a closed switch with V_{CE} ≈ 0.2 V.

## How to do it

1. Join the load between the supply and the drain (or collector), and join the source (or emitter) to ground. This is a low-side switch.
2. Find the load current with the transistor taken as closed.
3. MOSFET: look up R_{DS(on)} at the gate-to-source voltage that you really have. The heat is I² · R_{DS(on)}. Add 10 kΩ to 100 kΩ from gate to source, so that it stays off when nothing drives it.
4. BJT: choose a base current well above [[I_{C}|β]]. The data sheet says how much holds V_{CE} low, often a tenth to a twentieth of I_{C}. Then R_{B} = [[drive voltage − 0.7|I_{B}]]. Check that the drive can give that current.
5. If the load has a coil, put a diode across it with the stripe toward the + supply.

## Table

```quarry-table
head:
- ""
- N-channel MOSFET
- NPN BJT
rows:
- - Terminals
  - gate, drain, source
  - base, collector, emitter
- - Controlled by
  - voltage from gate to source
  - current into the base
- - "Off"
  - V_{GS} < V_{th}
  - no base current
- - Closed switch
  - a small resistance R_{DS(on)}
  - a drop of about 0.2 V
- - Part way open
  - I_{D} = [[k|2]]V_{ov}²
  - I_{C} = β · I_{B}
- - Name of that region
  - saturation region
  - active region
```

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/example
title: A string of lamps on a small pin
q: A controller pin gives 3.3 V and at most 4 mA. It has to switch a string of lamps on 12 V that draws about 36 mA, and hardly less at 11.8 V. An NPN transistor with β of at least 80 has its base joined to the pin through 1.3 kΩ. Its data sheet promises V_{CE} of 0.2 V or less when the base gets a twentieth of the collector current. Is it fully on, and how much heat does it make?
steps:
- do: I_{B} = [[3.3 − 0.7|1.3]] = 2 mA.
  because: The base and the emitter are a conducting silicon diode, so 2.6 V is left for the resistor.
- do: The pin can give it.
  because: "2 mA is less than its limit of 4 mA."
- do: β · I_{B} is at least 80 · 2 = 160 mA, and the lamps let only 36 mA through. A twentieth of 36 mA is 1.8 mA, and the base gets 2 mA.
  because: The transistor would pass more than the load allows, so the load sets the current. And the base gets what the data sheet asks for. The transistor is saturated, which here means fully on.
- do: P ≈ 0.2 · 36 + 0.7 · 2 = 7.2 + 1.4 = 8.6 mW.
  because: 'Volts times milliamperes give milliwatts: 0.2 V at the collector, and 0.7 V at the base.'
a: Yes, and it makes about 9 mW of heat at most
check: By β alone it needs only 36 ÷ 80 = 0.45 mA, and it gets more than four times that. The lamps get 12 − 0.2 = 11.8 V. From the supply, 12 · 36 = 432 mW come in and the lamps take 11.8 · 36 = 424.8 mW, which leaves the 7.2 mW. From the pin, 3.3 · 2 = 6.6 mW come in and the resistor takes 2.6 · 2 = 5.2 mW, which leaves the 1.4 mW.
```

## The trap

Reading the threshold voltage as the voltage that turns a MOSFET fully on. At V_{th} the current is only beginning, often a fraction of a milliampere. Look on the data sheet for the gate voltage at which R_{DS(on)} is given, and drive the gate with at least that, but stay below the highest gate voltage that the sheet allows.

## Other ways to see it

```quarry-ways
- label: Three positions of the faucet
  text: A transistor in a circuit is off, part way open, or fully on. Off, it passes nothing. Part way, it sets the current, and the rest of the circuit decides how much voltage is left across it. Fully on, the load sets the current, and the transistor has almost no voltage across it. A switch uses only the first and the last.
  visual:
    kind: value_rows
    params:
      headings:
      - Position
      - Current set by
      - Used as
      rows:
      - - "off"
        - nothing flows
        - open switch
      - - part way open
        - the control
        - amplifier
      - - fully on
        - the load
        - closed switch
      focus:
      - 1
      - 3
    caption: The two marked rows are the positions of a switch.
- label: Where the heat comes from
  text: The power that a transistor turns into heat is the voltage across it times the current through it. An open switch has the voltage but no current. A closed one has the current but almost no voltage. Part way open, a transistor has both. With 4 V across it and 1.5 A through it, it makes 6 W, and a small one is soon too hot to touch. Fully on, with 0.02 Ω, the same 1.5 A makes 0.045 W.
- label: Two different valves
  text: 'A MOSFET works by pressure: hold a voltage on its gate and it stays open, at no cost in steady current. A BJT works by flow: the base has to be fed for as long as the transistor is to conduct. The base and the emitter are the two ends of a silicon diode, so that feeding takes about 0.7 V.'
```

## Common mistakes

```quarry-counter
- wrong: With β = 100 and a base current of 1 mA, the collector current is always 100 mA.
  why: The load may not let that much through. 1 kΩ on 12 V passes at most 12 mA.
  right: "100 mA is what the transistor allows. If the load allows less, the load sets the current, and the transistor is fully on."
- wrong: A MOSFET whose gate is joined to nothing is off.
  why: The gate is a small capacitor that holds stray charge, and that can keep the MOSFET part way open.
  right: A resistor of 10 kΩ to 100 kΩ from gate to source empties the gate and keeps the MOSFET off.
```

## Tips

- Saturation means opposite things for the two kinds. A saturated BJT is a closed switch. A MOSFET in its saturation region is part way open.
- The diode across a coil is called a **flyback diode**. It blocks while the switch is closed and conducts only in the moment after it opens.
- P-channel MOSFETs and PNP transistors work the same way with every voltage and current turned around. They sit between the + supply and the load.

## Reminders

```quarry-remind
- skill: Diodes, LEDs, and rectifiers
  text: The base and the emitter of a BJT are the two ends of a silicon diode, so a conducting BJT has about 0.7 V between them.
- skill: Switching and DC steady state
  text: The current in an inductor is the same right before and right after a switch moves.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/ladder/rung-1-a-closed-mosfet
  title: 'Rung 1: a closed MOSFET'
  q: With 5 V from gate to source, a MOSFET has R_{DS(on)} = 0.04 Ω. It switches 3.5 A from a 12 V supply. Find the voltage across it and its heat.
  steps:
  - do: V_{DS} = 3.5 · 0.04 = 0.14 V.
    because: Fully on, it acts like a small resistor.
  - do: P = 0.14 · 3.5 = 0.49 W.
    because: Heat is voltage times current.
  a: "0.14 V and 0.49 W"
  check: I² · R = 12.25 · 0.04 = 0.49 W. The load gets 11.86 V, or about 41.5 W.
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/ladder/rung-2-a-gate-with-too-little-voltage
  title: 'Rung 2: a gate with too little voltage'
  q: The MOSFET of rung 1, which has 0.04 Ω at 5 V, is driven from a 3.3 V pin. Its load holds the current at 2 A in any case, and the MOSFET has 2.5 V across it. How much heat is that, and how much would it be with 5 V on the gate?
  steps:
  - do: 'With 3.3 V: 2.5 · 2 = 5 W.'
    because: It is only part way open, with voltage and current at once.
  - do: 'With 5 V: 2² · 0.04 = 0.16 W.'
    because: Now it is fully on, at its R_{DS(on)}.
  a: "5 W with 3.3 V on the gate, 0.16 W with 5 V"
  check: At 5 V the drop is 2 · 0.04 = 0.08 V, and 0.08 · 2 = 0.16 W. The drop at 3.3 V is 2.5 ÷ 0.08 ≈ 31 times as large, and so is the heat, since the current is the same.
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/ladder/rung-3-a-coil-that-will-not-let-go
  title: 'Rung 3: a coil that will not let go'
  q: A transistor switches a relay coil of 160 Ω on 12 V. Take its own drop as 0 V while it is closed. When it opens, the only path left for the current is a leak of 100 kΩ. What voltage would that call for? What is the voltage at the collector with a silicon diode across the coil, stripe toward the + 12 V?
  steps:
  - do: The coil carries 12 ÷ 160 = 0.075 A.
    because: In steady DC the coil has only its resistance.
  - do: 'Without the diode: 0.075 · 100,000 = 7,500 V.'
    because: The current of a coil cannot jump, so at first the same 0.075 A has to pass the leak. The transistor fails long before that voltage is reached.
  - do: With the diode, the collector is at 12 + 0.7 = 12.7 V.
    because: The current goes around through the diode and back into the coil, and the diode has 0.7 V across it.
  a: "7,500 V on paper, against 12.7 V with the diode"
  check: Without the diode, 7,500 V ÷ 100 kΩ = 75 mA, the coil's own current. With it, the leak has only 12.7 V and takes 12.7 ÷ 100 = 0.127 mA, so nearly all of the 75 mA does go through the diode. Its other end is 0.7 V above its stripe, so it conducts.
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/ladder/rung-4-which-region
  title: 'Rung 4: which region'
  q: A MOSFET has k = 0.5 A/V² and V_{th} = 1.5 V, and its gate is at 3.5 V. A 14.8 V battery feeds its drain through 40 Ω, and its source is at ground. Find I_{D} and V_{DS}.
  steps:
  - do: 'V_{ov} = 3.5 − 1.5 = 2 V. Guess the saturation region: I_{D} = [[0.5|2]] · 2² = 1 A.'
    because: Guess and check, as with a diode.
  - do: "1 A in 40 Ω would drop 40 V. That is more than the battery has, so the guess is wrong."
    because: V_{DS} would have to be negative.
  - do: 'Triode region: [[14.8 − V|40]] = 0.5(2V − [[V²|2]]), so 10V² − 41V + 14.8 = 0.'
    because: Write V for V_{DS}. The current in the 40 Ω is the drain current. Multiply by 40 and gather the terms.
  - do: V = [[41 ± √{1,681 − 592}|20]] = [[41 ± 33|20]], so V = 0.4 V or 3.7 V. Take 0.4 V.
    because: The triode region needs V_{DS} below 2 V.
  - do: I_{D} = [[14.8 − 0.4|40]] = 0.36 A.
    because: Ohm's law for the 40 Ω.
  a: 'I_{D} = 0.36 A and V_{DS} = 0.4 V: a closed switch'
  check: "0.5(2 · 0.4 − [[0.4²|2]]) = 0.5(0.8 − 0.08) = 0.36 A."
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/flash/what-controls-a-mosfet-and-what
  q: What controls a MOSFET, and what controls a BJT?
  a: A voltage between gate and source controls a MOSFET. A current into the base controls a BJT.
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/flash/a-closed-mosfet-with-r-ds-on
  q: A closed MOSFET with R_{DS(on)} = 0.05 Ω carries 3 A. How much heat does it make?
  a: "0.45 W, because 3² · 0.05 = 0.45."
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/flash/a-bjt-with-120
  q: A BJT with β = 120 has to pass 60 mA as a closed switch. Is a base current of 0.5 mA a good choice?
  a: No. 60 ÷ 120 = 0.5 mA is the bare minimum by β. Use what the data sheet asks for to hold V_{CE} low, often 3 to 6 mA here.
- id: electrical-engineering/analog-electronics-and-power/mosfet-and-bjt-switches/flash/where-does-the-current-of-a
  q: A relay coil has a flyback diode across it. Where does the coil's current go when the transistor opens?
  a: Around through the diode and back into the coil, until it has died away.
```
