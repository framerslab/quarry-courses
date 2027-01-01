---
id: "9cc0678a-1cca-58d3-9322-01e95ad46f39"
slug: mechanical-power-and-efficiency
title: Mechanical power and efficiency
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/mechanical-power-and-efficiency
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Mechanical power and efficiency

## In plain words

Two people carry equal loads up the same stairs. One takes a minute, the other three. They do the same work on their loads, but the first does it three times as fast. How fast work is done is called **power**. One joule every second is one **watt** (W). Motors are sold by their power, because it tells how quickly they can do a job. It does not tell how big the job can be: a small motor can raise a heavy load if you give it time and the right gears. And no motor passes on all the energy it takes in. Some of it warms the wires, the bearings and the air. The share that comes out as the work you wanted is the **efficiency**.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Motor takes in
    - "320 W"
  - - Water gets
    - "205.8 W"
  - - Efficiency
    - "205.8 ÷ 320"
  - - In percent
    - about 64%
caption: The pump of this lesson's example. The other 114.2 W warms the motor, the pump and the water in the pipe.
```

![A calculation drawn in stages](./assets/diagrams/mechanical-power-and-efficiency-picture-1.svg)

## Why it works

While something moves by a little Δx, a force F along the motion does the work W = FΔx. Divide by the time Δt that this takes: P = F[[Δx|Δt]]. In the limit of a very short time [[Δx|Δt]] is the speed v at that moment, and P = Fv. So the same force costs twice the power at twice the speed. Moving through still air is worse. At the speeds of bicycles and cars, air drag grows as v², so the power to beat it grows as v² × v = v³. As for efficiency, energy cannot come from nothing, so the useful output is never more than the input. In real machines friction and heating keep it below.

## The rule

Average power is the work done, or the energy passed on, divided by the time: P_{avg} = [[W|Δt]]. The power of a force at one instant is P = F · v = Fv cos θ, where θ is the angle between the force and the velocity. The unit is the watt: 1 W = 1 J/s. The efficiency of a machine that runs steadily is e = [[useful energy out|energy in]], or e = [[P_{out}|P_{in}]] for powers over the same time. It is a pure number from 0 to 1, often given in percent.

## How to do it

1. See what is asked. Joules and kilowatt-hours are amounts of energy. Watts and horsepower are rates.
2. With an amount of work and a time, divide: P = [[W|Δt]]. With a force and a speed, multiply: P = Fv cos θ.
3. For the energy used in a time, multiply the power by the time. Watts times seconds give joules, and kilowatts times hours give kilowatt-hours.
4. For a machine, write P_{out} = e × P_{in} with e as a decimal. If you want the input, divide the output by e.
5. Check that the input comes out at least as large as the output. In a real machine it is larger.

## Table

```quarry-table
head:
- Unit
- Is equal to
- Measures
rows:
- - "1 watt (W)"
  - "1 J/s"
  - power
- - "1 kilowatt (kW)"
  - "1,000 W"
  - power
- - "1 horsepower (hp)"
  - about 746 W
  - power
- - "1 kilowatt-hour (kWh)"
  - "1,000 W × 3,600 s = 3,600,000 J"
  - energy
```

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/example
title: Water from a well
q: An electric pump raises 90 kg of water each minute, from the water in a well to an outlet 14 m higher. The water comes out slowly. The motor takes in 320 W. What is the useful power, and what is the efficiency of the pump?
steps:
- do: 'The work for one minute of water: 90 × 9.8 × 14 = 12,348 J.'
  because: The water gains mgh of potential energy. It comes out slowly, so its kinetic energy can be left out.
- do: 'Useful power: [[12,348 J|60 s]] = 205.8 W.'
  because: Power is work divided by time, with the minute in seconds.
- do: e = [[205.8|320]] ≈ 0.643, about 64%.
  because: Efficiency is useful output over input, both in watts.
a: |-
  Useful power: 205.8 W
  Efficiency: about 64%
check: In one minute the motor takes in 320 × 60 = 19,200 J, and [[12,348|19,200]] ≈ 0.643.
```

## The trap

Multiplying by the efficiency when you should divide. A motor with e = 0.80 that must deliver 400 W takes in 400 ÷ 0.80 = 500 W. Multiplying gives 320 W, less than it delivers, and no machine can do that.

## Other ways to see it

```quarry-ways
- label: Like a tap and a tub
  text: Energy is the water in the tub, and power is how fast the tap runs. Watts are like liters per minute. Joules are like liters. A small tap left open overnight can fill a bigger tub than a wide one opened for ten seconds.
- label: The same push at different speeds
  text: 'Push a cart with 100 N. At 1 m/s it covers 1 m each second, so you do 100 J each second: 100 W. At 3 m/s it covers 3 m each second, and the same push takes 300 W.'
  visual:
    kind: fntable
    params:
      in: speed (m/s)
      out: power (W)
      x:
      - "1"
      - "2"
      - "3"
      - "4"
      "y":
      - "100"
      - "200"
      - "300"
      - "400"
    caption: P = Fv with F = 100 N along the motion.
```

## Common mistakes

```quarry-counter
- wrong: A kilowatt-hour is a unit of power.
  why: 'It is a power multiplied by a time: 1,000 joules each second for 3,600 seconds.'
  right: A kilowatt-hour is an energy, 3,600,000 J. The kilowatt is the power.
- wrong: A motor with twice the power does twice the work.
  why: Power is a rate. The work also depends on how long the motor runs.
  right: It does the same work in half the time, or twice the work in the same time.
```

## Tips

- Newtons times meters per second is joules per second, which is watts. That check catches a forgotten time.
- P = [[W|Δt]] is an average over the whole time. While something speeds up from rest under a constant force, Fv is small at first and largest at the end.

## Reminders

```quarry-remind
- skill: Work done by a constant force
  text: W = Fd cos θ. For a steady force and speed, divide d by the time and you have P = Fv cos θ.
- skill: Friction, drag, and terminal velocity
  text: Air drag at these speeds is F_{d} = [[1|2]]ρC_{d}Av². Twice the speed means four times the drag.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/ladder/rung-1-up-the-stairs
  title: 'Rung 1: up the stairs'
  q: A 64 kg nurse climbs stairs to a floor 9.0 m higher in 24 s. What average power does she put into raising herself?
  steps:
  - do: 'The energy gained: ΔU_{g} = 64 × 9.8 × 9.0 = 5,644.8 J.'
    because: The energy that goes into raising her is the gain in potential energy.
  - do: P_{avg} = [[5,644.8|24]] ≈ 235 W.
    because: Divide the energy by the time.
  a: about 235 W
  check: She rises at [[9.0|24]] = 0.375 m/s, her weight is 627.2 N, and 627.2 × 0.375 ≈ 235 W.
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/ladder/rung-2-what-a-kilowatt-hour-could-lift
  title: 'Rung 2: what a kilowatt-hour could lift'
  q: A 1,500 W heater runs for 40 minutes. How much energy does it use, in kilowatt-hours and in joules? If all of that could raise a 1,000 kg car, how high would the car go?
  steps:
  - do: "1.5 kW × [[40|60]] h = 1.0 kWh."
    because: Kilowatts times hours give kilowatt-hours.
  - do: "1,500 W × 2,400 s = 3,600,000 J."
    because: Watts times seconds give joules, and 40 minutes is 2,400 s.
  - do: h = [[3,600,000|1,000 × 9.8]] ≈ 367 m.
    because: Set mgh equal to the energy.
  a: "1.0 kWh, which is 3,600,000 J\nabout 367 m"
  check: "1,000 × 9.8 × 367 ≈ 3,600,000 J."
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/ladder/rung-3-a-steady-climb
  title: 'Rung 3: a steady climb'
  q: A rider and bicycle, 75 kg together, climb at a steady 4.0 m/s. The road rises 5.0 m for each 100 m of road. Air and tires hold back with 12 N. What mechanical power does that take?
  steps:
  - do: 'The part of the weight along the road: 75 × 9.8 × [[5.0|100]] = 36.75 N.'
    because: It is mg sin θ, and sin θ is the rise divided by the length of the road.
  - do: 'The forward force: 36.75 + 12 = 48.75 N.'
    because: At a steady speed the forces along the road balance.
  - do: P = 48.75 × 4.0 = 195 W.
    because: P = Fv, with the force along the motion.
  a: "195 W"
  check: 'In one second they rise 0.20 m, which takes 75 × 9.8 × 0.20 = 147 J, and 12 N over 4.0 m takes 48 J: 195 J each second.'
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/ladder/rung-4-a-little-faster-a-lot-harder
  title: 'Rung 4: a little faster, a lot harder'
  q: At 6.0 m/s, air drag on a rider is 9.0 N, and it grows with the square of the speed. What power does it take to beat the drag at 6.0 m/s and at 9.0 m/s?
  steps:
  - do: 'At 6.0 m/s: 9.0 × 6.0 = 54 W.'
    because: P = Fv.
  - do: At 9.0 m/s the drag is 9.0 × 1.5² = 20.25 N.
    because: The speed is 1.5 times as high, so the drag is 1.5² = 2.25 times as large.
  - do: P = 20.25 × 9.0 ≈ 182 W.
    because: P = Fv again, and now both factors have grown.
  a: "54 W, and about 182 W"
  check: 'The power grows as v³: 1.5³ = 3.375, and 54 × 3.375 ≈ 182 W.'
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/ladder/rung-5-from-the-battery-to-the-road
  title: 'Rung 5: from the battery to the road'
  q: A 1,400 kg electric car speeds up from rest to 20 m/s on a level road in 8.0 s. Leave out air drag, the resistance of the tires and the turning of the wheels. What is the average power that goes into its motion? If 85% of the energy from the battery gets that far, what average power leaves the battery?
  steps:
  - do: ΔK = [[1|2]] × 1,400 × 20² = 280,000 J.
    because: It starts from rest on a level road, so all the useful energy is kinetic.
  - do: P_{out} = [[280,000|8.0]] = 35,000 W = 35 kW.
    because: Average power is energy divided by time.
  - do: P_{in} = [[35|0.85]] ≈ 41.2 kW.
    because: P_{out} = e × P_{in}, so divide by e to go back to the input.
  a: "35 kW into the motion\nabout 41.2 kW from the battery"
  check: "0.85 × 41.2 ≈ 35.0 kW, and the input is larger than the output."
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/flash/what-does-one-watt-mean
  q: What does one watt mean?
  a: One joule of work done, or of energy passed on, every second.
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/flash/a-force-of-50-n-pushes
  q: A force of 50 N pushes something along at a steady 6 m/s. What is its power?
  a: "300 W, because P = Fv = 50 × 6."
- id: physics-1/work-energy-and-power/mechanical-power-and-efficiency/flash/you-know-a-motor-s-output-power
  q: You know a motor's output power and its efficiency. How do you find the input power?
  a: 'Divide the output by the efficiency: P_{in} = [[P_{out}|e]].'
```

## More pictures

```quarry-visuals
- kind: vega_lite
  params:
    spec:
      title: Power against air drag (W)
      data:
        values:
        - v: 0
          P: 0
        - v: 1
          P: 0.25
        - v: 2
          P: 2
        - v: 3
          P: 6.75
        - v: 4
          P: 16
        - v: 5
          P: 31.25
        - v: 6
          P: 54
        - v: 7
          P: 85.75
        - v: 8
          P: 128
        - v: 9
          P: 182.25
        - v: 10
          P: 250
        - v: 11
          P: 332.75
        - v: 12
          P: 432
      layer:
      - mark: line
        encoding:
          x:
            field: v
            type: quantitative
            title: Speed (m/s)
          "y":
            field: P
            type: quantitative
            title: Power (W)
            scale:
              domain:
              - 0
              - 460
      - mark: point
        data:
          values:
          - v: 6
            P: 54
          - v: 12
            P: 432
        encoding:
          x:
            field: v
            type: quantitative
          "y":
            field: P
            type: quantitative
      - mark: text
        data:
          values:
          - v: 5.4
            P: 70
            label: "54 W"
          - v: 10.8
            P: 425
            label: "432 W"
        encoding:
          x:
            field: v
            type: quantitative
          "y":
            field: P
            type: quantitative
          text:
            field: label
  caption: A rider for whom air drag is 9.0 N at 6.0 m/s. Twice the speed, 12 m/s, takes eight times the power.
```

![Power against air drag (W). Power (W) by Speed (m/s). From 0 at 0 up to 432 at 12. 54 at 6 and 432 at 12. Marked: 54 W and 432 W.](./assets/diagrams/mechanical-power-and-efficiency-picture-2.svg)
