---
id: d1fa0bb3-7153-5081-9b3a-07b279d2736b
slug: motional-emf-and-generators
title: Motional emf and generators
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/motional-emf-and-generators
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Motional emf and generators

## In plain words

Picture a metal rod that slides across the gap of a magnet. For as long as it moves, it acts like a small battery, with one end positive and the other negative. That voltage is a **motional emf**. Faraday's law does not ask what makes the flux change. You can leave the magnet alone and move the wire. A coil that turns in a field does the same without ever running out of room. Its flux grows, shrinks and reverses with every turn, so its voltage swings back and forth. That is a **generator**. The energy is not free. As soon as a current flows, the field pushes back on the wire, and something has to keep pushing: your hand, falling water, or steam.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  A: 1
  w: 1
  phi: 0
  B: 0
  xr:
  - 0
  - 6.2832
  yr:
  - -1.4
  - 1.4
  compare:
    fn: cos
    A: 1
    w: 1
    phi: 0
    B: 0
caption: 'One full turn of a coil, with the angle ωt along the bottom. Solid: the emf as a share of its peak. Dashed: the flux as a share of its greatest value. The emf is 0 where the flux is greatest, and at its peak where the flux passes through 0.'
```

![The graph of y = sin x for x from 0 to 6.2832, solid, beside y = cos x, dashed.](./assets/diagrams/motional-emf-and-generators-picture-1.svg)

## Why it works

Every free charge in the rod moves along with it at the speed v, so the field pushes on it with the force qvB, along the rod. Added up over the length ℓ, that push is worth vBℓ for each coulomb. That is the emf, Bℓv.

The current in the rod then feels a force too, IℓB, and by Lenz's law it points against the motion. A magnetic force does no work on a charge, so the energy comes from whoever moves the rod. To keep the speed you have to put in the power Fv = IℓBv. That is I times the emf, exactly the power the circuit receives.

## The rule

Take a rod of length ℓ at the speed v, with the rod, its motion and the field all at right angles to one another. Its emf is Bℓv. In a closed circuit of resistance R the current is I = [[Bℓv|R]]. The field holds the rod back with F = IℓB = [[B²ℓ²v|R]], and Fv = I²R.
A flat coil of N turns and area A turns at ω radians each second in a uniform field. Its axis lies in the plane of the coil, at a right angle to the field. If it stands face on at t = 0, its flux linkage is NBA cos ωt. So emf = NBAω sin ωt, with the peak value NBAω.

## How to do it

1. For a rod, check the right angles. If the motion makes the angle α with the field, use v sin α in the place of v. If the rod is tilted, use only the part of its length that lies along the push v × B.
2. With all three at right angles, find emf = Bℓv, then I, then the force IℓB. That force points against the motion.
3. At a steady speed the pull equals the force of the field, plus any friction.
4. For a generator, turn the rate of turning into ω = 2πf, with f in turns each second. Then the peak is NBAω.
5. Check the energy: at a steady speed the mechanical power put in is the electrical power that comes out, plus what friction and other losses take.

## Table

```quarry-table
head:
- Turned by
- How the coil stands
- Flux
- Emf
rows:
- - "0"
  - face on
  - greatest
  - "0"
- - a quarter turn
  - edge on
  - "0"
  - at its peak
- - half a turn
  - face on, turned over
  - greatest, the other way
  - "0"
- - three quarters
  - edge on
  - "0"
  - at its peak, the other way
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/example
title: A bar pulled along two rails
q: Two level metal rails, 0.40 m apart, are joined at one end by a resistor of 0.50 Ω. A metal bar lies across them and slides without friction. The rails and the bar have almost no resistance. A field of 0.75 T points straight down. You pull the bar along the rails with a steady 0.36 N. At what speed does it settle, what current flows, and where does the power go?
steps:
- do: 'At the settled speed the field holds the bar back with 0.36 N: [[B²ℓ²v|R]] = 0.36.'
  because: At a steady speed the forces balance. Before that your pull is the larger one, and the bar speeds up.
- do: v = [[0.36 × 0.50|(0.75 × 0.40)²]] = [[0.18|0.090]] = 2.0 m/s.
  because: Solve for v. Here Bℓ = 0.30 T·m.
- do: emf = 0.30 × 2.0 = 0.60 V, and I = [[0.60|0.50]] = 1.2 A.
  because: emf = Bℓv, and the resistor is the only resistance that counts here.
- do: P = Fv = 0.36 × 2.0 = 0.72 W, and it all turns into heat in the resistor.
  because: The bar gains no more speed, so none of your work stays in its motion.
a: "2.0 m/s and 1.2 A\nYour 0.72 W warm the resistor"
check: I²R = 1.2² × 0.50 = 0.72 W, and IℓB = 1.2 × 0.40 × 0.75 = 0.36 N.
```

## The trap

Expecting the largest voltage from a turning coil when the most flux goes through it. At that moment the flux is at the top of its curve and hardly changes, so the emf is 0. The peak comes a quarter turn later, when the coil stands edge on and the flux passes through 0 at its fastest.

## Other ways to see it

```quarry-ways
- label: By the area swept
  text: Let a rod move at a right angle to its own length, with the field at a right angle to both. A rod of length ℓ then sweeps over the area ℓv in each second. Times B, that is the flux gained or lost in each second. So the emf has the size Bℓv.
- label: As a motor run backward
  text: 'Send a current through a coil that stands at a slant in a field, and the field turns it: a motor. Turn such a coil by hand instead, with its ends joined to a lamp, and it sends a current through the lamp: a generator. One machine can do both. An electric car uses its motor to speed up and, as a generator, to slow down.'
```

## Going further

```quarry-parts
- title: Eddy currents
  plain: 'The metal does not have to be a wire. Move a whole plate through the edge of a field, or let the field through a plate change, and currents run in closed loops inside the metal itself. They are called **eddy currents**. By Lenz''s law they hinder the motion, and they warm the metal. Some trains and exercise bikes brake this way, with nothing rubbing. An induction stove uses the heat: a coil under the glass makes a field that changes fast, and the currents heat the bottom of the pan.'
  facts:
  - At low speeds the braking force grows in step with the speed, as in F = [[B²ℓ²v|R]]. At rest it is 0, so such a brake slows a wheel but cannot hold it still.
  - Where the heat is a loss, the metal is cut across the path of the currents. The iron core of a transformer is a stack of thin sheets, each coated so that no current crosses from one to the next.
  example:
    id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/parts/eddy-currents/example
    title: A bike with a magnet brake
    q: The metal flywheel of an exercise bike runs past a magnet. When its rim moves at 3.0 m/s, the magnet holds it back with 12 N. What are the force and the power at 5.0 m/s, if the force grows in step with the speed?
    steps:
    - do: The force is 12 × [[5.0|3.0]] = 20 N.
      because: A faster rim means a larger emf, a larger current and so a larger force, all in step.
    - do: The power is Fv = 20 × 5.0 = 100 W.
      because: This is what the rider has to put in against the brake, and what warms the wheel.
    a: "20 N and 100 W"
    check: At 3.0 m/s the power is 12 × 3.0 = 36 W. The power goes as v², and 36 × ([[5.0|3.0]])² = 100 W.
```

## Common mistakes

```quarry-counter
- wrong: Wires clipped to the two ends of the moving ladder, on the truck, could light a lamp on the truck.
  why: Those wires move with the ladder through the same field. They get the same emf, and around the closed loop the two cancel. The flux through the loop does not change.
  right: In a field that is the same everywhere, a loop that moves along without turning has no current. Its flux has to change, as it does when the bar moves and the rails stay behind.
- wrong: A generator is as light to turn with everything switched on as with nothing connected.
  why: The current in the coil feels a force that works against the turning.
  right: The more power the circuit takes, the harder something has to push.
```

## Tips

- This unit writes lengths as ℓ, because the letter L will soon stand for something else.
- When a bar at a steady speed feeds a resistor, compare Fv with I²R, where F is the force of the field on the bar. If they differ, look for the slip.

## Reminders

```quarry-remind
- skill: Lorentz force and orbits
  text: A charge q that moves at the speed v at a right angle to a field B feels the force qvB, at a right angle to both.
- skill: Mechanical power and efficiency
  text: A force F that moves something at the speed v along its own direction delivers the power Fv. For turning it is the torque times ω.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/ladder/rung-1-a-ladder-on-a-truck
  title: 'Rung 1: a ladder on a truck'
  q: A truck drives east at 25 m/s with a 3.0 m aluminum ladder standing upright on it. The level part of the Earth's field there is 2.0 × 10^{−5} T and points north. What voltage appears between the ends of the ladder, and which end is positive?
  steps:
  - do: emf = Bℓv = 2.0 × 10^{−5} × 3.0 × 25 = 1.5 × 10^{−3} V.
    because: Upright, east and north are at right angles to one another. The part of the Earth's field that points down runs along the ladder and pushes charges sideways only, not along it.
  - do: The top end is positive.
    because: 'The force on a positive charge is along v × B. Point the fingers of your right hand east and curl them toward the north: the thumb points up.'
  a: "1.5 mV, with the top end positive"
  check: 'By the area: in one second the ladder sweeps over 3.0 × 25 = 75 m², and 75 × 2.0 × 10^{−5} = 1.5 × 10^{−3} Wb goes through that area. So much flux each second is 1.5 mV. Electrons are pushed the opposite way, down, which leaves the top end positive.'
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/ladder/rung-2-a-generator-with-a-crank
  title: 'Rung 2: a generator with a crank'
  q: A hand generator has a coil of 250 turns, each 12 cm², in a field of 0.20 T. Gears turn the coil 10 times a second. What is its peak voltage? How many turns a second would give a peak of 6.0 V?
  steps:
  - do: NBA = 250 × 0.20 × 12 × 10^{−4} = 0.060 Wb, and ω = 2π × 10 ≈ 62.8 rad/s.
    because: One turn is 2π radians.
  - do: The peak is 0.060 × 62.8 ≈ 3.8 V.
    because: The peak of NBAω sin ωt is NBAω.
  - do: 'For 6.0 V: ω = [[6.0|0.060]] = 100 rad/s, and f = [[100|2π]] ≈ 16 turns a second.'
    because: The peak grows in step with the rate of turning.
  a: |-
    About 3.8 V
    About 16 turns a second
  check: '[[6.0|3.77]] ≈ 1.59, and 1.59 × 10 ≈ 16.'
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/ladder/rung-3-at-one-moment
  title: 'Rung 3: at one moment'
  q: A generator with a peak of 24 V turns 5.0 times a second. What is its voltage 0.030 s after the coil stood face on to the field?
  steps:
  - do: ωt = 2π × 5.0 × 0.030 ≈ 0.942 rad, which is 54°.
    because: In 0.030 s the coil makes 0.15 of a turn, and 0.15 × 360° = 54°.
  - do: emf = 24 × sin 54° = 24 × 0.809 ≈ 19 V.
    because: Face on is where the sine starts from 0.
  a: About 19 V
  check: A quarter turn takes 0.050 s, and there the voltage is 24 V. At 0.030 s it is on the way up and already past half, as a sine wave should be.
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/ladder/rung-4-what-the-crank-feels
  title: 'Rung 4: what the crank feels'
  q: Leave out friction and every loss inside the generator. A generator that turns 4.0 times a second feeds 60 W on average to a lamp. What average torque does it take to turn it? What torque does it take after the lamp is unscrewed?
  steps:
  - do: ω = 2π × 4.0 ≈ 25.1 rad/s, and τ = [[P|ω]] = [[60|25.1]] ≈ 2.4 N·m.
    because: Power in turning is torque times ω. All of it goes to the lamp.
  - do: With no lamp the current is 0, and so is the torque.
    because: The emf is still there, but the push back comes from the current.
  a: |-
    About 2.4 N·m
    None without the lamp
  check: One turn takes 0.25 s and gives the lamp 60 × 0.25 = 15 J. The work of the torque in one turn is 2.39 × 2π ≈ 15 J.
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/ladder/rung-5-let-go-of-the-bar
  title: 'Rung 5: let go of the bar'
  q: A metal bar of 45 g slides at 2.0 m/s along two rails that are 0.40 m apart and joined by 0.50 Ω. The field, 0.75 T, stands at a right angle to the rails and the bar, as in the worked example, and there is no friction. You stop pulling. How does the speed fall, and how far does the bar slide?
  steps:
  - do: 'Only the field acts now: m[[dv|dt]] = −[[B²ℓ²|R]]v, with [[B²ℓ²|R]] = [[0.090|0.50]] = 0.18 N·s/m.'
    because: Newton's second law. The force points against the motion and shrinks with the speed.
  - do: v = 2.0e^{−t/τ} with τ = [[0.045|0.18]] = 0.25 s.
    because: A quantity whose rate of loss goes with its own size falls exponentially, like the voltage of a capacitor that discharges.
  - do: Distance = ∫ 2.0e^{−t/τ} dt from 0 on = 2.0 × 0.25 = 0.50 m.
    because: The integral of e^{−t/τ} from 0 to ∞ is τ.
  a: |-
    v = 2.0e^{−t/τ} in m/s, with τ = 0.25 s
    It slides 0.50 m
  check: 'By charge: Q = [[Bℓ × distance|R]] = [[0.30 × 0.50|0.50]] = 0.30 C. The push of the field, added up over time, is BℓQ = 0.30 × 0.30 = 0.090 kg·m/s, exactly the momentum 0.045 × 2.0 it has to take away.'
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/flash/a-coil-turns-in-a-field
  q: A coil turns in a field. How does it stand at the moment of the greatest emf?
  a: Edge on to the field, with the flux passing through 0.
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/flash/you-turn-a-generator-twice-as
  q: You turn a generator twice as fast. What two things change in its voltage?
  a: The peak NBAω doubles, and the voltage swings back and forth twice as often.
- id: physics-2/induction-and-ac-circuits/motional-emf-and-generators/flash/why-can-a-brake-made-of
  q: Why can a brake made of magnets not hold a wheel still?
  a: Its force comes from eddy currents, and at rest there are none.
```
