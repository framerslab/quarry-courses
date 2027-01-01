---
id: "42c82308-b2ad-540f-904f-627cd2d7649b"
slug: center-of-mass-and-rocket-thrust
title: Center of mass and rocket thrust
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Center of mass and rocket thrust

## In plain words

Sit at rest on a sled on perfectly slick ice. Rock and shove as hard as you like: the sled slips one way while you go the other, and along the ice the center of mass of the two stays put. Parts that push only on each other cannot get their center of mass moving. Now take a pile of snowballs along and throw them backward, one by one. Every throw pushes you forward. Along the ice, the center of mass of you, the sled and all the snowballs together stays where it was, but you and the sled glide away. A rocket does this with hot gas in place of snowballs. The push that it gets from the gas is called **thrust**. It needs no air behind it to push against.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - -6
    - 0
    - gas
  - - 0
    - 0
    - 6
    - 0
    - rocket
  guides: []
  angle: []
caption: 'Momentum gained in one short burst, far from any planet: the gas gets as much backward as the rocket gets forward.'
```

![gas from (0, 0) to (−6, 0). rocket from (0, 0) to (6, 0).](./assets/diagrams/center-of-mass-and-rocket-thrust-picture-1.svg)

## Why it works

Take Mx_{cm} = Σmx and let a short time Δt pass. Each position changes by its average velocity over that time, times Δt. Divide by Δt: M times the average velocity of the center of mass is the sum of each mass times its average velocity. Let Δt shrink toward zero, and each average becomes the velocity at that moment: Mv_{cm} = Σmv, the total momentum. Inside forces cannot change that total, so they cannot change v_{cm}. Now the rocket. Watch it while you coast along beside it, so that for a moment it is at rest for you. In a short time Δt it throws a small mass Δm of gas backward at the speed v_{ex}. The gas gains very nearly the momentum v_{ex}Δm backward, so what is left of the rocket gains as much forward. In the limit of a very short time this is exact. Momentum gained per second is force, so the thrust is v_{ex}[[Δm|Δt]]. Such a puff is a completely inelastic collision run backward: one body becomes two, and the total momentum is kept.

## The rule

For any system, with the same matter counted throughout, p_{total} = Mv_{cm} and ΣF_{ext} = Ma_{cm}. The center of mass moves as if all the mass and all the outside forces were there. With no net external force, v_{cm} is constant. If the center of mass was also at rest, it stays put: m_{1}Δx_{1} + m_{2}Δx_{2} = 0.

F_{thrust} = v_{ex}[[Δm|Δt]]. Here v_{ex} is the **exhaust speed**, measured from the rocket, and [[Δm|Δt]] is the **burn rate**, the mass thrown out per second. For a real engine v_{ex} is an effective speed that also counts the push of the gas pressure at the nozzle. The rocket's acceleration is the net force on it divided by its mass at that moment.

## How to do it

1. If parts of a thing at rest shift and nothing outside pushes, write m_{1}Δx_{1} + m_{2}Δx_{2} = 0. Measure both shifts from one fixed point outside, and give them signs.
2. For the velocity of the center of mass, divide the total momentum by the total mass.
3. For a thrust, multiply the exhaust speed in m/s by the burn rate in kg/s. The result is in newtons.
4. For a rocket's acceleration, first find its mass at that moment: the starting mass minus burn rate × time, if the burn rate is steady.
5. If the rocket goes straight up and air drag is left out, take its weight at that moment from the thrust. Then divide the net force by the mass at that moment.

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/example
title: The same thrust, a lighter rocket
q: A small research rocket has a mass of 250 kg at the start, fuel included. It burns 3.2 kg each second, and the exhaust leaves at 2,100 m/s. It goes straight up, and air drag is left out. Find the thrust, the acceleration at the start, and the acceleration after 40 s. Use g = 9.8 m/s² throughout.
steps:
- do: F_{thrust} = 2,100 × 3.2 = 6,720 N.
  because: Exhaust speed times burn rate.
- do: 'Weight at the start: 250 × 9.8 = 2,450 N. So a = [[6,720 − 2,450|250]] ≈ 17.1 m/s².'
  because: The net force is the thrust up minus the weight down.
- do: 'Mass after 40 s: 250 − 3.2 × 40 = 122 kg.'
  because: The gas that was thrown out no longer belongs to the rocket.
- do: 'Weight then: 122 × 9.8 ≈ 1,196 N. So a = [[6,720 − 1,196|122]] ≈ 45.3 m/s².'
  because: The thrust is the same, but the weight and the mass are smaller.
a: |-
  Thrust: 6,720 N
  At the start: about 17.1 m/s² upward
  After 40 s: about 45.3 m/s² upward
check: 'Divide first and subtract g after: [[6,720|250]] − 9.8 = 26.88 − 9.8 = 17.08, and [[6,720|122]] − 9.8 ≈ 55.08 − 9.8 = 45.28.'
visual:
  kind: vega_lite
  params:
    spec:
      title: Acceleration (m/s²)
      data:
        values:
        - t: 0
          a: 17.1
        - t: 10
          a: 21
        - t: 20
          a: 26.3
        - t: 30
          a: 33.8
        - t: 40
          a: 45.3
      mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (s)
        "y":
          field: a
          type: quantitative
          title: Acceleration (m/s²)
          scale:
            domain:
            - 0
            - 50
  caption: 'The rocket of the example: the thrust is steady, and the acceleration climbs from 17.1 to 45.3 m/s² as the mass falls.'
```

## The trap

Thinking that a rocket pushes on the air behind it, or on the ground. It pushes on its own gas, and the gas pushes back. That works in empty space, where there is no air at all. Near the ground the air even gets in the way, since its pressure works against the gas that leaves the nozzle.

## Other ways to see it

```quarry-ways
- label: As a bookkeeper would see it
  text: Start from rest, with nothing outside that pays in. The total momentum is 0 at the start, and it stays 0. Whatever the rocket books as forward momentum, the gas must book as backward momentum. Gas thrown faster books more for each kilogram, which is why engineers want fast exhaust.
- label: As a stream of small pushes
  text: Let 2 kg of gas leave each second at 3,000 m/s, measured from the rocket. Watch from a craft that coasts along beside it for a moment. The gas takes 6,000 kg·m/s backward each second, so the push on the rocket is 6,000 kg·m/s forward each second. Momentum per second is force, and this one is 6,000 N.
```

## Common mistakes

```quarry-counter
- wrong: When a firework bursts, its center of mass stops following the old path.
  why: The burst is made of inside forces, and gravity on all the pieces adds up to the same total as before.
  right: Air drag aside, the center of mass keeps to the old path until the first piece touches something.
- wrong: A steady thrust gives a steady acceleration.
  why: The rocket throws mass away all the time, so the same force acts on less and less mass.
  right: The acceleration grows during the burn. In the example it goes from 17.1 to 45.3 m/s².
```

## Tips

- Check the units of a thrust: kg/s × m/s = kg·m/s² = N.
- A rocket leaves the ground only if its thrust is greater than its weight. Compare the two first.

## Reminders

```quarry-remind
- skill: Finding the center of mass
  text: x_{cm} is the sum of mass × position divided by the total mass, so Mx_{cm} = Σmx.
- skill: Elastic and inelastic collisions
  text: In a completely inelastic collision two objects leave as one, and the total momentum stays the same.
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/ladder/rung-1-the-velocity-of-the-center
  title: 'Rung 1: the velocity of the center'
  q: A 2.0 kg cart at +5.0 m/s and a 3.0 kg cart at −1.0 m/s move toward each other on a smooth track. What is the velocity of their center of mass? What is it after they collide and stick?
  steps:
  - do: v_{cm} = [[2.0 × 5.0 + 3.0 × (−1.0)|5.0]] = [[7.0|5.0]] = +1.4 m/s.
    because: The velocity of the center of mass is the total momentum over the total mass.
  - do: After they stick it is +1.4 m/s again.
    because: The collision is inside the system, so it changes neither the total momentum nor the total mass.
  a: "+1.4 m/s, before and after"
  check: Stuck together, the carts move at v_{f} = [[7.0|5.0]] = +1.4 m/s, and their center of mass moves with them.
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/ladder/rung-2-a-robot-on-a-beam
  title: 'Rung 2: a robot on a beam'
  q: A 100 kg beam floats at rest in space with a 40 kg robot holding on to it, also at rest. The robot crawls 3.5 m straight along the middle of the beam, without setting it turning, and stops. How far has the beam moved?
  steps:
  - do: Let the beam move back by d. The robot then moves forward by 3.5 − d.
    because: The 3.5 m are measured along the beam, and the beam itself slips back meanwhile.
  - do: "40(3.5 − d) − 100d = 0."
    because: 'Nothing outside pushes, so the center of mass stays put: m_{1}Δx_{1} + m_{2}Δx_{2} = 0.'
  - do: "140 = 140d, so d = 1.0 m."
    because: "40 × 3.5 = 140, and 40d + 100d = 140d."
  a: "1.0 m, against the robot's direction"
  check: 'The robot moves 2.5 m forward: 40 × 2.5 = 100 and 100 × 1.0 = 100.'
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/ladder/rung-3-a-flare-in-two-pieces
  title: 'Rung 3: a flare in two pieces'
  q: A signal flare would land 60 m from its launch point on level ground. In flight it breaks into a 0.30 kg piece and a 0.20 kg piece, which land at the same moment, in line with the launch point. The 0.30 kg piece lands 44 m from it, on the same side as the 60 m mark. Where does the other one land, if air drag is left out?
  steps:
  - do: The center of mass of the two pieces lands at 60 m.
    because: The break is done by inside forces. Gravity acts as before, so the center of mass keeps to the old path.
  - do: "0.30 × 44 + 0.20x = 0.50 × 60."
    because: The sum of mass × position is the total mass times x_{cm}.
  - do: "13.2 + 0.20x = 30, so x = [[16.8|0.20]] = 84 m."
    because: Take away 13.2, then divide by 0.20.
  a: "84 m from the launch point"
  check: 'Measured from 60 m, one piece is 16 m short and the other 24 m beyond: 0.30 × 16 = 0.20 × 24 = 4.8.'
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/ladder/rung-4-hovering
  title: 'Rung 4: hovering'
  q: A test lander hovers above the ground on its engine, whose exhaust speed is 2,800 m/s. What burn rate does it need while its mass is 600 kg? And later, when its mass is down to 400 kg? Use g = 9.8 m/s².
  steps:
  - do: Hovering means F_{thrust} = mg = 600 × 9.8 = 5,880 N.
    because: The lander stays at rest, so the net force is 0.
  - do: '[[Δm|Δt]] = [[5,880|2,800]] = 2.1 kg/s.'
    because: Thrust is exhaust speed times burn rate, so divide by the exhaust speed.
  - do: 'At 400 kg: [[400 × 9.8|2,800]] = 1.4 kg/s.'
    because: The weight is smaller, so the pilot must turn the engine down.
  a: "2.1 kg/s at 600 kg, and 1.4 kg/s at 400 kg"
  check: "2,800 × 2.1 = 5,880 N, the weight of 600 kg, and 2,800 × 1.4 = 3,920 N, the weight of 400 kg."
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/flash/what-can-change-the-velocity-of
  q: What can change the velocity of a system's center of mass?
  a: Only a net external force. Forces between the parts cannot.
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/flash/an-engine-throws-out-5-kg
  q: An engine throws out 5 kg of gas each second at 2,000 m/s. What is its thrust?
  a: "10,000 N, because 2,000 × 5 = 10,000."
- id: physics-1/momentum-and-collisions/center-of-mass-and-rocket-thrust/flash/what-does-a-rocket-push-against
  q: What does a rocket push against in empty space?
  a: Its own exhaust gas. It pushes the gas backward, and the gas pushes it forward.
```
