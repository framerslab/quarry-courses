---
id: "0404296a-4fb7-5850-88c7-26cf941a2a14"
slug: the-rocket-equation
title: The rocket equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/the-rocket-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# The rocket equation

## In plain words

Picture yourself on slick ice, on a sled loaded with bricks. You throw them backward one at a time, each one equally fast as seen from the sled. The first brick hardly changes your speed, because its push has to move you, the sled and all the other bricks. The last one gives a real jolt, because only you and the sled are left. A rocket is such a sled, and the lighter it gets, the more speed it wins from each kilogram of fuel. What counts is the share of the mass that is thrown away, not the number of kilograms. Going from 1,000 kg to 500 kg adds as much speed as going from 500 kg to 250 kg. The mass before a burn divided by the mass after it is the **mass ratio**, and each doubling of it adds the same speed again.

## Picture

```quarry-visual
kind: graph
params:
  fn: log
  xr:
  - 1
  - 9
  yr:
  - 0
  - 2.6
  points:
  - - 1
    - 0
    - "1"
  - - 2
    - 0.693
    - "2"
  - - 4
    - 1.386
    - "4"
  - - 8
    - 2.079
    - "8"
caption: 'Across: the mass ratio. Up: the speed gained, as a multiple of the exhaust speed. From 1 to 2, from 2 to 4 and from 4 to 8, the curve climbs by the same 0.693.'
```

![The graph of y = ln x for x from 1 to 9.](./assets/diagrams/the-rocket-equation-picture-1.svg)

## Why it works

In one short puff the rocket gains the momentum that the gas takes away: mΔv ≈ v_{ex}Δm, so Δv ≈ v_{ex}[[Δm|m]]. The smaller the puff, the better this fits. The gain depends only on the fraction of the mass that is thrown out. So when two burns follow each other, their mass ratios multiply while their gains add: a ratio of 2 and then again 2 makes a ratio of 4 and twice the gain. Logarithms are built to turn multiplying into adding. The natural logarithm is the one of the right size: for a small x, ln(1 + x) is nearly x, and one small puff gains nearly that share of the exhaust speed. Try it on a calculator: ln 1.01 ≈ 0.00995 and ln 1.001 ≈ 0.0009995. As x shrinks toward 0, ln(1 + x) ÷ x closes in on 1. For the logarithm with base 10 it closes in on about 0.434 instead.

## The rule

The **rocket equation**, also called the Tsiolkovsky rocket equation: Δv = v_{ex} ln([[m_{0}|m_{f}]]). Here m_{0} is the whole mass at the start of the burn, fuel included, m_{f} is the whole mass at its end, and v_{ex} is the exhaust speed. It holds for a steady v_{ex}, a thrust along one line and no net outside force. Δv is the velocity gained along the thrust. In this lesson each rocket starts from rest or moves that way already, so it is a gain in speed. Solved for the mass ratio: [[m_{0}|m_{f}]] = e^{Δv/v_{ex}}. For a burn of duration t straight up near the ground, gravity takes away gt: Δv = v_{ex} ln([[m_{0}|m_{f}]]) − gt, with air drag left out.

## How to do it

1. Write down m_{0}, everything that is there at the start of the burn: craft, load and fuel.
2. Take away the fuel that is burned. What is left is m_{f}.
3. Divide m_{0} by m_{f}, take the natural logarithm, and multiply by the exhaust speed.
4. If the question asks for the fuel, work the other way: e^{Δv/v_{ex}} × m_{f} = m_{0}, and the fuel is m_{0} − m_{f}.
5. For several burns, give each its own m_{0} and m_{f}, and add the gains. A tank dropped between burns lowers the next m_{0}.

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/the-rocket-equation/example
title: One burn of a space probe
q: Far from any planet, a space probe of 800 kg burns all of its 300 kg of fuel. The 800 kg includes the fuel, and the exhaust speed is 3,000 m/s. How much speed does the probe gain?
steps:
- do: m_{0} = 800 kg and m_{f} = 800 − 300 = 500 kg.
  because: The fuel is on board at the start and gone at the end.
- do: 'Mass ratio: [[800|500]] = 1.6, and ln 1.6 ≈ 0.470.'
  because: Only the ratio of the masses enters the equation.
- do: Δv = 3,000 × 0.470 = 1,410 m/s.
  because: Multiply by the exhaust speed.
a: about 1,410 m/s
check: 'Without a logarithm: cut the burn into three parts of 100 kg, and use Δv ≈ v_{ex}[[Δm|m]] with the mass in the middle of each part, 750, 650 and 550 kg. 3,000 × ([[100|750]] + [[100|650]] + [[100|550]]) ≈ 400 + 462 + 545 = 1,407 m/s.'
visual:
  kind: stage_tiles
  params:
    stages:
    - - Start
      - "800 kg"
    - - Burn 300 kg
      - "500 kg left"
    - - Mass ratio
      - "800 ÷ 500 = 1.6"
    - - Speed gained
      - "1,410 m/s"
  caption: 'From the two masses to the gain: 3,000 × ln 1.6 ≈ 1,410 m/s.'
```

## The trap

Reading m_{f} as the mass of the fuel. The f stands for final. For the probe, m_{f} is the 500 kg left at the end, not the 300 kg that were burned. With [[800|300]] the answer would come out at about 2,940 m/s, more than twice the true 1,410 m/s.

## Other ways to see it

```quarry-ways
- label: As a table of doublings
  text: 'Read along the lower row. Every step to the right doubles the mass ratio and adds 0.693 of the exhaust speed. Doubling gets harder each time: at a ratio of 16, fifteen sixteenths of the starting mass was fuel.'
  visual:
    kind: fntable
    params:
      in: mass ratio
      out: gain ÷ exhaust speed
      x:
      - "1"
      - "2"
      - "4"
      - "8"
      - "16"
      "y":
      - "0"
      - "0.693"
      - "1.386"
      - "2.079"
      - "2.773"
    caption: The speed gained, as a multiple of the exhaust speed.
- label: As many small puffs
  text: Let every puff throw out 1% of the mass that is there at that moment. Then every puff adds about 1% of the exhaust speed. After 69 such puffs the mass has shrunk to 0.99^{69} ≈ 0.50 of what it was, and the speed has grown by about 69% of the exhaust speed. That is the 0.69 that comes with halving the mass.
```

## Common mistakes

```quarry-counter
- wrong: A rocket can never move faster than its own exhaust.
  why: The exhaust speed is measured from the rocket, not from the ground, so every puff pushes the rocket on, however fast it already moves.
  right: Starting from rest in empty space, it passes the speed v_{ex} once the mass ratio is above e ≈ 2.72, since ln e = 1.
- wrong: Twice the fuel gives twice the gain in speed.
  why: The extra fuel is itself a load for the first part of the burn. With 600 kg of fuel the probe starts at 1,100 kg, and the mass ratio is 2.2. Twice the gain would need 1.6 × 1.6 = 2.56.
  right: The gain is 3,000 × ln 2.2 ≈ 2,370 m/s, less than twice 1,410 m/s.
```

## Tips

- Keep one number in mind: each halving of the mass adds about 0.69 of the exhaust speed.
- If the logarithm comes out negative, the mass ratio is upside down. The larger mass goes on top.

## Reminders

```quarry-remind
- skill: Center of mass and rocket thrust
  text: Seen by someone who coasts along beside the rocket, a small puff of gas takes very nearly the momentum v_{ex}Δm backward, and the rocket gains as much forward.
- skill: Natural logarithms
  text: 'ln(ab) = ln a + ln b, and e^{x} undoes ln: if ln y = 0.40, then y = e^{0.40}.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/the-rocket-equation/ladder/rung-1-half-the-mass
  title: 'Rung 1: half the mass'
  q: A craft of 640 kg burns 320 kg of fuel in empty space. Its exhaust speed is 2,500 m/s. How much speed does it gain?
  steps:
  - do: 'Mass ratio: [[640|320]] = 2.'
    because: "640 − 320 = 320 kg are left."
  - do: Δv = 2,500 × ln 2 ≈ 2,500 × 0.693 ≈ 1,730 m/s.
    because: Exhaust speed times the logarithm of the ratio.
  a: about 1,730 m/s
  check: One halving of the mass gives about 0.69 of the exhaust speed, and 0.69 × 2,500 = 1,725.
- id: physics-1/momentum-and-collisions/the-rocket-equation/ladder/rung-2-how-much-fuel
  title: 'Rung 2: how much fuel?'
  q: Without fuel, a craft has a mass of 900 kg. In empty space it must gain 1,200 m/s, with an exhaust speed of 3,000 m/s, and use up its fuel in doing so. How much fuel must it carry?
  steps:
  - do: '[[Δv|v_{ex}]] = [[1,200|3,000]] = 0.40, so [[m_{0}|m_{f}]] = e^{0.40} ≈ 1.492.'
    because: The mass ratio is wanted, so undo the logarithm with e to a power.
  - do: m_{0} ≈ 1.492 × 900 ≈ 1,343 kg.
    because: At the end only the 900 kg are left, so m_{f} = 900 kg.
  - do: 'Fuel: 1,343 − 900 = 443 kg.'
    because: The fuel is the difference between the two masses.
  a: about 443 kg
  check: "3,000 × ln([[1,343|900]]) ≈ 3,000 × 0.400 = 1,200 m/s."
- id: physics-1/momentum-and-collisions/the-rocket-equation/ladder/rung-3-straight-up-against-gravity
  title: 'Rung 3: straight up, against gravity'
  q: A rocket starts from rest on the ground with a mass of 250 kg. For 40 s it burns 3.2 kg each second, with an exhaust speed of 2,100 m/s, and climbs straight up. How fast is it at the end of the burn? Leave out air drag, and use g = 9.8 m/s².
  steps:
  - do: m_{f} = 250 − 3.2 × 40 = 122 kg, and [[250|122]] ≈ 2.049.
    because: It has burned 128 kg.
  - do: 'Without gravity: 2,100 × ln([[250|122]]) ≈ 2,100 × 0.7174 ≈ 1,507 m/s.'
    because: This is the rocket equation.
  - do: Gravity takes 9.8 × 40 = 392 m/s, which leaves 1,507 − 392 = 1,115 m/s.
    because: In every second of the burn, the weight takes 9.8 m/s from the upward velocity.
  a: about 1,115 m/s upward
  check: 'Work backward: [[1,115 + 392|2,100]] ≈ 0.7176, and e^{0.7176} ≈ 2.05, which is [[250|122]].'
- id: physics-1/momentum-and-collisions/the-rocket-equation/ladder/rung-4-why-rockets-have-stages
  title: 'Rung 4: why rockets have stages'
  q: A rocket of 12,000 kg holds 9,000 kg of fuel, 2,000 kg of tanks and engines, and a load of 1,000 kg. Its exhaust speed is 2,800 m/s, and it is far from any planet. How much speed does it gain (a) if it burns all the fuel in one go, and (b) if it burns 7,000 kg, lets go of 1,500 kg of empty tanks and engines without a push, and then burns the other 2,000 kg?
  steps:
  - do: (a) [[12,000|3,000]] = 4, and 2,800 × ln 4 ≈ 2,800 × 1.386 ≈ 3,880 m/s.
    because: 'After the burn, the tanks, the engines and the load are left: 3,000 kg.'
  - do: '(b) First burn: [[12,000|5,000]] = 2.4, and 2,800 × ln 2.4 ≈ 2,450 m/s.'
    because: "12,000 − 7,000 = 5,000 kg are left."
  - do: 'Drop 1,500 kg: the next burn starts at 3,500 kg and ends at 1,500 kg.'
    because: Letting go of the empty tanks without a push does not change the speed, but it makes the next mass ratio larger.
  - do: 'Second burn: [[3,500|1,500]] ≈ 2.333, and 2,800 × ln 2.333 ≈ 2,370 m/s. Together 2,450 + 2,370 = 4,820 m/s.'
    because: The gains of the two burns add.
  a: |-
    (a) about 3,880 m/s
    (b) about 4,820 m/s
  check: As one logarithm, (b) is 2,800 × ln(2.4 × [[7|3]]) = 2,800 × ln 5.6 ≈ 2,800 × 1.723 ≈ 4,820 m/s. Dropping the tanks acts like raising the ratio from 4 to 5.6.
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/the-rocket-equation/flash/what-do-m0-and-mf-stand
  q: What do m_{0} and m_{f} stand for in the rocket equation?
  a: The whole mass at the start of the burn, fuel included, and the whole mass at its end.
- id: physics-1/momentum-and-collisions/the-rocket-equation/flash/a-burn-takes-a-craft-from
  q: A burn takes a craft from 900 kg to 450 kg. With the same exhaust speed, which burn starting at 450 kg adds the same speed?
  a: One that ends at 225 kg, because the mass ratio is again 2.
- id: physics-1/momentum-and-collisions/the-rocket-equation/flash/why-does-a-rocket-drop-its
  q: Why does a rocket drop its empty tanks?
  a: To make the mass ratio of the next burn larger, so that the same fuel adds more speed.
```
