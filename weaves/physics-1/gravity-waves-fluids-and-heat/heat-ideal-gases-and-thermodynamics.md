---
id: "4b85587b-1e8b-5376-bdf0-21d1d698d2f2"
slug: heat-ideal-gases-and-thermodynamics
title: Heat, ideal gases, and thermodynamics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Heat, ideal gases, and thermodynamics

## In plain words

Pump up a tire quickly and the pump gets warm, with no flame near. You did work on the air, and the work stayed in it as energy. So there are two ways to give a gas energy: heat it, or squeeze it. The energy inside it is its **internal energy**. Count the heat and the work, and nothing is ever missing. That is the first law of thermodynamics. The second law says which way things run. A hot cup of tea cools on the table. It never draws heat from the cooler room to get hot again. Heat runs from hot to cold by itself, never back. An engine sits in that stream and turns part of it into work. The rest must run on to the cold side.

## Picture

```quarry-visual
kind: mermaid
params:
  title: One cycle of an engine
  source: |-
    flowchart LR
      Hot[Hot side] -->|800 J| Engine[Engine]
      Engine -->|240 J| Out[Work]
      Engine -->|560 J| Cold[Cold side]
caption: In each cycle 800 J of heat go in, 240 J come out as work and 560 J as heat. 800 = 240 + 560. This engine turns 240 ÷ 800 = 30% of the heat into work.
```

![One cycle of an engine. Hot side leads to Engine (800 J). Engine leads to Work (240 J) and Cold side (560 J).](./assets/diagrams/heat-ideal-gases-and-thermodynamics-picture-1.svg)

## Why it works

The first law is the conservation of energy, with heat counted. The limit of an engine comes from the second. Give each body an account, called entropy. For a hot or cold side so large that its temperature T stays the same, heat Q that goes in adds [[Q|T]] and heat that goes out takes [[Q|T]] away. The total of all accounts may never fall. In each cycle the hot side loses [[Q_{H}|T_{H}]]. The engine is back where it started, so its own account is unchanged. So the cold side must gain at least as much: [[Q_{C}|T_{C}]] ≥ [[Q_{H}|T_{H}]], or [[Q_{C}|Q_{H}]] ≥ [[T_{C}|T_{H}]]. That share of the heat is waste. At most 1 − [[T_{C}|T_{H}]] can become work.

## The rule

First law: ΔU = Q − W. Q is the heat that goes into the gas, and W is the work the gas does on its surroundings. At a steady pressure W = PΔV. Second law: heat never flows by itself from a colder body to a hotter one. Counted in numbers, heat Q that goes into a body reversibly, so gently that the smallest change could turn it around, while the body stays at the temperature T in kelvins, adds the **entropy** ΔS = [[Q|T]]. The total entropy of everything that takes part never falls. An engine that works in cycles gives W = Q_{H} − Q_{C} and has the efficiency e = [[W|Q_{H}]]. It can never be above the **Carnot limit**, e_{max} = 1 − [[T_{C}|T_{H}]].

## How to do it

1. Fix the signs first. Q is positive when heat goes into the gas. W is positive when the gas grows and pushes something away, and negative when it is squeezed.
2. See what stays the same: the volume, the pressure, the temperature, or no heat at all. The table below says what follows.
3. For an ideal gas of single atoms, ΔU = [[3|2]]nRΔT.
4. Over a whole cycle ΔU = 0, so the work done is the heat that went in minus the heat that came out.
5. Compare the efficiency of an engine with 1 − [[T_{C}|T_{H}]], in kelvins. A claim above it is false.

## Table

```quarry-table
head:
- What stays the same
- Work W in a slow change, done on a piston
- First law
rows:
- - The volume
  - "0"
  - ΔU = Q
- - The pressure
  - PΔV
  - ΔU = Q − PΔV
- - The temperature of an ideal gas
  - the area under the curve, counted as negative when the gas is squeezed
  - ΔU = 0, so W = Q
- - No heat in or out
  - −ΔU
  - Q = 0, so ΔU = −W
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/example
title: Helium lifts a piston
q: Helium in a cylinder keeps a freely moving piston up, at a steady 150 kPa. The gas is heated and grows from 4.0 to 6.0 liters. How much work does it do, by how much does its internal energy rise, and how much heat went in?
steps:
- do: W = PΔV = 150,000 × 0.0020 = 300 J.
  because: The pressure stays the same, and 2.0 liters are 0.0020 m³.
- do: ΔU = [[3|2]]nRΔT = [[3|2]]PΔV = 1.5 × 300 = 450 J.
  because: Helium is a gas of single atoms. At a steady pressure PV = nRT gives PΔV = nRΔT.
- do: Q = ΔU + W = 450 + 300 = 750 J.
  because: This is the first law, solved for Q.
a: |-
  W = 300 J
  ΔU = 450 J
  Q = 750 J
check: Suppose there are 0.25 mol. Then T = [[PV|nR]] goes from 288.7 K to 433.0 K, and 1.5 × 0.25 × 8.314 × 144.3 ≈ 450 J. With the same 0.25 mol, W = nRΔT = 0.25 × 8.314 × 144.3 ≈ 300 J, and the two add to 750 J.
```

## The trap

Taking "no heat" to mean "no change of temperature". A gas that is squeezed fast gets hot with Q = 0, because the work stays in it. And a gas can take in heat all the time at a steady temperature, if it pays all of it out as work.

## Other ways to see it

```quarry-ways
- label: As a bank account
  text: The internal energy is the balance. Heat that flows in is a deposit. Work that the gas does is a payment. If 500 J go in as heat and the gas pays out 180 J as work, the balance rises by 320 J. That is ΔU = Q − W.
- label: As an area
  text: Draw the pressure against the volume. When the gas grows at a steady 200 kPa from 1.0 to 3.0 liters, the line is flat, and the area under it is 200 × 2.0 = 400 J. A kilopascal times a liter is a joule. If the pressure changes on the way, the work is still the area under the line.
  visual:
    kind: vega_lite
    params:
      spec:
        title: 'Work is the area: 400 J'
        data:
          values:
          - V: 1
            P: 200
          - V: 3
            P: 200
        mark: area
        encoding:
          x:
            field: V
            type: quantitative
            title: Volume (liters)
            scale:
              domain:
              - 0
              - 4
          "y":
            field: P
            type: quantitative
            title: Pressure (kPa)
            scale:
              domain:
              - 0
              - 250
    caption: A gas that grows from 1.0 to 3.0 liters at 200 kPa. The shaded area, 200 kPa times 2.0 liters, is the work it does.
- label: By counting arrangements
  text: Lay ten coins heads up in a box and shake it. You will soon have a mixture, and shaking will almost never bring back ten heads. There is one way to have ten heads and 252 ways to have five. Nothing pushes toward the mixture. There is only so much more of it. Heat spreads out for the same reason.
  visual:
    kind: fntable
    params:
      in: heads
      out: ways
      x:
      - 0
      - 2
      - 4
      - 5
      - 6
      - 8
      - 10
      "y":
      - 1
      - 45
      - 210
      - 252
      - 210
      - 45
      - 1
    caption: In how many ways ten coins can show a given number of heads.
```

## Going further

```quarry-parts
- title: Four ways to change a gas
  plain: A gas under a piston can be changed in many ways. Four of them have names, because one thing in them is held fixed. They look different on a graph of pressure against volume, and if the change is slow, the area under each line is its work.
  facts:
  - 'Steady volume (isochoric): the piston is locked, so W = 0. All the heat goes into the gas.'
  - 'Steady pressure (isobaric): the piston moves freely under a fixed load, so W = PΔV.'
  - 'Steady temperature (isothermal): a slow change against a piston, in good contact with the room. For an ideal gas ΔU = 0, and the work is nRT ln([[V_{2}|V_{1}]]), where ln is the natural logarithm, a key on a calculator.'
  - 'No heat (adiabatic): a change so fast, or so well wrapped, that Q = 0. A gas that pushes a piston out this way cools, and one that is squeezed gets hot.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Three ways from 2 to 4 liters
        data:
          values:
          - V: 2
            P: 300
          - V: 3
            P: 300
          - V: 4
            P: 300
        layer:
        - mark: line
          encoding:
            x:
              field: V
              type: quantitative
              title: Volume (liters)
            "y":
              field: P
              type: quantitative
              title: Pressure (kPa)
              scale:
                domain:
                - 0
                - 340
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - V: 2
              P: 300
            - V: 2.25
              P: 267
            - V: 2.5
              P: 240
            - V: 2.75
              P: 218
            - V: 3
              P: 200
            - V: 3.25
              P: 185
            - V: 3.5
              P: 171
            - V: 3.75
              P: 160
            - V: 4
              P: 150
          encoding:
            x:
              field: V
              type: quantitative
            "y":
              field: P
              type: quantitative
        - mark:
            type: line
            strokeDash:
            - 2
            - 2
          data:
            values:
            - V: 2
              P: 300
            - V: 2.25
              P: 247
            - V: 2.5
              P: 207
            - V: 2.75
              P: 176
            - V: 3
              P: 153
            - V: 3.25
              P: 134
            - V: 3.5
              P: 118
            - V: 3.75
              P: 105
            - V: 4
              P: 94
          encoding:
            x:
              field: V
              type: quantitative
            "y":
              field: P
              type: quantitative
        - mark: text
          data:
            values:
            - V: 3.2
              P: 312
              label: steady P
            - V: 3.4
              P: 208
              label: steady T
            - V: 2.45
              P: 140
              label: no heat
          encoding:
            x:
              field: V
              type: quantitative
            "y":
              field: P
              type: quantitative
            text:
              field: label
    caption: A gas of single atoms starts at 2 liters and 300 kPa and grows slowly to 4 liters. At a steady pressure (solid) it does the most work. With no heat (dotted) it cools, its pressure falls fastest, and it does the least. At a steady temperature (dashed) it lies between.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/parts/four-ways-to-change-a-gas/example
    title: Why the pump gets warm
    q: A cylinder holds 0.050 mol of argon, a gas of single atoms. You push the piston in so fast that no heat gets out, and do 30 J of work on the gas. By how much does its temperature rise?
    steps:
    - do: Q = 0 and W = −30 J, so ΔU = 0 − (−30) = +30 J.
      because: W counts the work the gas does. Here the work is done on it, so W is negative.
    - do: ΔT = [[ΔU|1.5nR]] = [[30|1.5 × 0.050 × 8.314]] ≈ 48 K.
      because: For a gas of single atoms ΔU = [[3|2]]nRΔT.
    a: By about 48 K, which is 48 °C
    check: "1.5 × 0.050 × 8.314 × 48.1 ≈ 30 J."
- title: Entropy
  plain: The first law would let a hot cup get even hotter by cooling the room. The energy would add up. It never happens, so something besides energy must be counted. That is entropy. It measures in how many ways the atoms can share out their places and their energy while the thing looks the same to you. Left alone, things go toward more ways.
  facts:
  - Its unit is J/K. When heat Q leaves a body reversibly while it stays at T, the body's entropy falls by [[Q|T]].
  - The same heat counts for more at a low temperature. So when Q goes from T_{H} to T_{C}, between two bodies so large that both temperatures stay as they are, the cold side gains more than the hot side loses, and the total rises by [[Q|T_{C}]] − [[Q|T_{H}]].
  - The entropy of one thing can fall, as when water freezes. Then that of its surroundings rises by at least as much.
  visual:
    kind: value_rows
    params:
      headings:
      - Melting ice
      - Entropy
      rows:
      - - the ice
        - "+121.9 J/K"
      - - the room
        - −113.6 J/K
      - - both together
        - "+8.3 J/K"
      focus:
      - 3
    caption: "0.10 kg of ice melts in a room at 20 °C. The total rises, so it happens by itself."
  example:
    id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/parts/entropy/example
    title: Ice melts in a warm room
    q: In a room at 20 °C, 0.10 kg of ice at 0 °C melts to water at 0 °C. Melting takes 3.33 × 10^{5} J for each kilogram. How much do the entropy of the ice, that of the room and the total change?
    steps:
    - do: Q = 0.10 × 3.33 × 10^{5} = 33,300 J goes from the room into the ice.
      because: Q = mL_{f}, the latent heat for melting.
    - do: 'Ice: ΔS = [[33,300|273.15]] ≈ +121.9 J/K.'
      because: It takes the heat in and stays at 0 °C, which is 273.15 K. Entropy depends only on the state at the start and at the end, so the sum for a reversible flow of heat holds here too.
    - do: 'Room: ΔS = −[[33,300|293.15]] ≈ −113.6 J/K.'
      because: It gives the same heat away, at 293.15 K. It is so large that its temperature stays the same.
    - do: 'Total: 121.9 − 113.6 = +8.3 J/K.'
      because: Entropies add.
    a: "+121.9 J/K for the ice\n−113.6 J/K for the room\n+8.3 J/K in all"
    check: "33,300 × ([[1|273.15]] − [[1|293.15]]) ≈ 33,300 × 0.0002498 ≈ +8.3 J/K. The reverse, water that freezes in this warm room with nothing else changed, would give −8.3 J/K. The second law forbids that, and it does not happen."
```

## Common mistakes

```quarry-counter
- wrong: An open fridge door cools the kitchen.
  why: The fridge gives off behind it the heat it takes from inside, plus the work of its motor.
  right: With the door open, the kitchen gets warmer.
- wrong: With perfect bearings and no friction, an engine could turn all of its heat into work.
  why: The Carnot limit has no friction in it. It comes from the two temperatures, because some heat must reach the cold side to keep the total entropy from falling.
  right: Even a perfect engine between 600 K and 300 K gives at most 50%.
```

## Tips

- Kilopascals times liters give joules, so an area on a graph in those units needs no conversion.
- To raise the Carnot limit, make the hot side hotter or the cold side colder. Check that your formula agrees.

## Reminders

```quarry-remind
- skill: Work done by a constant force
  text: Work is force times distance. A gas pushes a piston of area A with the force PA. Over a distance Δx it does the work PAΔx = PΔV.
- skill: Mechanical power and efficiency
  text: Efficiency is useful energy out divided by energy in. For an engine that is [[W|Q_{H}]].
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/ladder/rung-1-get-the-signs-right
  title: 'Rung 1: get the signs right'
  q: A gas is squeezed with 90 J of work, and in the same time 120 J of heat leak out of it. By how much does its internal energy change?
  steps:
  - do: Q = −120 J and W = −90 J.
    because: Heat goes out, and the work is done on the gas, not by it.
  - do: ΔU = Q − W = −120 − (−90) = −30 J.
    because: Taking away −90 is the same as adding 90.
  a: It falls by 30 J
  check: 'As an account: 90 J came in, 120 J went out, so 30 J are missing.'
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/ladder/rung-2-the-engine-in-the-picture
  title: 'Rung 2: the engine in the picture'
  q: An engine takes in 800 J of heat in each cycle and gives 560 J to its cold side. How much work does a cycle give, what is the efficiency, and what is the power at 25 cycles a second?
  steps:
  - do: W = 800 − 560 = 240 J.
    because: After a full cycle ΔU = 0, so the work is what the heats leave over.
  - do: e = [[240|800]] = 0.30.
    because: Efficiency is the work divided by the heat you pay for.
  - do: P = 240 × 25 = 6,000 W.
    because: Power is work divided by time.
  a: "240 J\n30%\n6.0 kW"
  check: The wasted share is [[560|800]] = 0.70, and 0.30 + 0.70 = 1. One cycle lasts [[1|25]] = 0.040 s, and 240 ÷ 0.040 = 6,000 W.
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/ladder/rung-3-too-good-to-be-true
  title: 'Rung 3: too good to be true'
  q: A brochure offers a small power plant that runs on steam from the ground at 160 °C, is cooled by air at 15 °C and turns 40% of its heat into work. Can that be true?
  steps:
  - do: T_{H} = 433.15 K and T_{C} = 288.15 K.
    because: The limit needs kelvins.
  - do: e_{max} = 1 − [[288.15|433.15]] ≈ 0.33.
    because: This is the Carnot limit for these two temperatures.
  - do: "0.40 is more than 0.33."
    because: No engine of any design can be above the limit.
  a: No. About 33% is the most that any engine can reach there
  check: 'Take 1,000 J in. The offer leaves 600 J for the air. Entropy: −[[1,000|433]] + [[600|288]] ≈ −2.31 + 2.08 = −0.23 J/K. The total would fall.'
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/ladder/rung-4-around-a-rectangle
  title: 'Rung 4: around a rectangle'
  q: A gas of single atoms starts at 1.0 liter and 100 kPa. It is heated in a locked cylinder to 300 kPa, grows at 300 kPa to 3.0 liters, is cooled there to 100 kPa, and is squeezed at 100 kPa back to 1.0 liter. How much work does it do in one round, and with what efficiency?
  steps:
  - do: W = (300 − 100) kPa × (3.0 − 1.0) liters = 400 J.
    because: It does 600 J on the way out and takes 200 J back on the way in. The difference is the area of the rectangle.
  - do: 'Heating in the locked cylinder: Q = ΔU = [[3|2]] × 1.0 × (300 − 100) = 300 J.'
    because: W = 0, and U = [[3|2]]nRT = [[3|2]]PV.
  - do: 'Growing at 300 kPa: ΔU = [[3|2]] × 300 × 2.0 = 900 J and W = 600 J, so Q = 1,500 J.'
    because: The first law gives Q = ΔU + W.
  - do: e = [[400|300 + 1,500]] ≈ 0.22.
    because: Heat goes in on these two legs only. On the other two it comes out.
  a: "400 J\nAbout 22%"
  check: 'Heat out: [[3|2]] × 3.0 × 200 = 900 J in the locked cylinder, then [[3|2]] × 100 × 2.0 + 200 = 500 J. 1,800 − 1,400 = 400 J.'
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/ladder/rung-5-an-engine-run-backward
  title: 'Rung 5: an engine run backward'
  q: A fridge keeps 4 °C inside while the kitchen is at 24 °C. What is the least work that can carry 240 J of heat out of it?
  steps:
  - do: The inside loses the entropy [[240|277.15]], and the kitchen gains [[Q_{H}|297.15]].
    because: The heat goes the other way now, from the cold side to the warm side, and work pays for it.
  - do: Q_{H} ≥ 240 × [[297.15|277.15]] ≈ 257.3 J.
    because: The total entropy may not fall, so the kitchen must gain at least what the inside loses.
  - do: The work put in is Q_{H} − 240 ≥ 17.3 J.
    because: The kitchen gets the heat from inside and the work as well. This is work done on the fridge, so in the first law its W is negative.
  a: About 17 J
  check: Run forward, an engine between these temperatures could reach 1 − [[277.15|297.15]] ≈ 0.0673, and 0.0673 × 257.3 ≈ 17.3 J. It is the same machine in reverse.
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/flash/an-ideal-gas-takes-in-70
  q: An ideal gas takes in 70 J of heat and its temperature stays the same. How much work does it do?
  a: "70 J. A steady temperature means ΔU = 0, so W = Q."
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/flash/why-must-every-engine-that-runs
  q: Why must every engine that runs in cycles give off heat?
  a: The hot side loses entropy when it gives heat. The cold side has to gain at least as much, and it can do that only by taking heat in.
- id: physics-1/gravity-waves-fluids-and-heat/heat-ideal-gases-and-thermodynamics/flash/what-is-the-highest-efficiency-between
  q: What is the highest efficiency between 400 K and 300 K?
  a: "25%, because 1 − [[300|400]] = 0.25. A real engine reaches less."
```
