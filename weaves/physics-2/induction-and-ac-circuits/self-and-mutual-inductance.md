---
id: "0f700064-8ec6-5b6b-b4bc-c9ab259a5ae5"
slug: self-and-mutual-inductance
title: Self-inductance and mutual inductance
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Self-inductance and mutual inductance

## In plain words

Lay a phone on a charging pad. No wire joins the two, yet the battery fills. Inside the pad is a coil whose current keeps changing. So its magnetic field keeps changing too, and some of that field goes through a second coil in the phone and makes a voltage there. That is **mutual inductance**. The first coil feels its own field in the same way. When its current changes, the flux through its own turns changes, and the coil makes an emf in itself. By Lenz's law this emf works against the change: it holds back a current that grows and keeps up one that falls. How strongly a coil does this is its **self-inductance**, L, or inductance for short. A coil built for the purpose is an **inductor**.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Current 1 changes] --> B[Its field changes]
      B --> C[Flux in coil 1]
      B --> D[Flux in coil 2]
      C --> E[Emf in coil 1, set by L]
      D --> F[Emf in coil 2, set by M]
  title: One change, two emfs
caption: A changing current in coil 1 changes the flux through both coils. At the same rate of change, a larger L means a larger emf in coil 1 itself, and a larger M a larger one in coil 2.
```

![One change, two emfs. Current 1 changes leads to Its field changes. Its field changes leads to Flux in coil 1 and Flux in coil 2. Flux in coil 1 leads to Emf in coil 1, set by L. Flux in coil 2 leads to Emf in coil 2, set by M.](./assets/diagrams/self-and-mutual-inductance-picture-1.svg)

## Why it works

In a long solenoid with n turns on each meter, the field is B = μ_{0}nI. So the flux through each turn is Φ = μ_{0}nIA. Without iron inside, it grows in step with the current, and the ratio [[NΦ|I]] is a fixed number that only the build of the coil decides. Call it L. Then NΦ = LI, and Faraday's law, emf = −N[[dΦ|dt]], turns into emf = −L[[dI|dt]].

A length ℓ of the solenoid has N = nℓ turns, so L = μ_{0}n²Aℓ. The n counts twice, for two reasons: more turns make a stronger field, and more turns catch it.

## The rule

Self-inductance is L = [[NΦ|I]], where Φ is the flux that the coil's own current I sends through each turn. Its unit is the **henry**: 1 H = 1 Wb/A = 1 V·s/A.
For two coils, M = [[N_{2}Φ_{2}|I_{1}]], where Φ_{2} is the flux that the current I_{1} sends through each turn of coil 2. The same M holds when the coils change roles.
In this lesson the coils keep their shape and their place, and L and M are fixed numbers. Then a coil makes the emf −L[[dI|dt]] in itself, and in the second coil emf_{2} = −M[[dI_{1}|dt]]. The voltage across a coil without resistance has the size L|[[dI|dt]]|, if nothing but its own current changes its flux.
A long solenoid with air inside has L = μ_{0}n²Aℓ = [[μ_{0}N²A|ℓ]], with μ_{0} ≈ 1.257 × 10^{−6} T·m/A.

## How to do it

1. From the build: find the flux that the coil's own current I sends through one turn, multiply by the number of turns, and divide by I. For a long solenoid without iron use L = μ_{0}n²Aℓ, with n in turns per meter and A in square meters.
2. From the behavior: in a coil without resistance, divide the voltage by the rate at which the current changes.
3. For the direction, ask what the current is doing. While it grows, the coil acts like a battery that opposes it. While it falls, the coil acts like a battery that helps it along.
4. With two coils, use the rate of change of the current in the coil that changes, and M in the place of L.

## Table

```quarry-table
head:
- The coil's own current
- The emf that it makes in the coil
- Energy in the coil
rows:
- - grows
  - works against the current
  - goes in
- - stays steady
  - "0"
  - stays at [[1|2]]LI²
- - falls
  - helps the current along
  - comes back out
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/example
title: A coil on a cardboard tube
q: You wind 300 turns of thin wire evenly along 15 cm of a cardboard tube 2.5 cm across. What is the coil's inductance, if you treat it as a long solenoid? What emf does it make while its current climbs steadily from 0 to 2.0 A in 1.0 ms?
steps:
- do: n = [[300|0.15]] = 2,000 turns per meter, and A = π × 0.0125² ≈ 4.91 × 10^{−4} m².
  because: "2.5 cm across means a radius of 1.25 cm."
- do: L = μ_{0}n²Aℓ = 1.257 × 10^{−6} × 2,000² × 4.91 × 10^{−4} × 0.15 ≈ 3.7 × 10^{−4} H.
  because: The tube holds air, which hardly changes the field.
- do: The current climbs at [[2.0|0.0010]] = 2,000 A/s, so the emf is 3.7 × 10^{−4} × 2,000 ≈ 0.74 V, against the current.
  because: In size L|[[ΔI|Δt]]|. The current grows, so the emf opposes it.
a: |-
  About 0.37 mH
  About 0.74 V, against the growing current
check: 'Straight from Faraday''s law: at 2.0 A, B = 1.257 × 10^{−6} × 2,000 × 2.0 ≈ 5.03 × 10^{−3} T and NΦ = 300 × 5.03 × 10^{−3} × 4.91 × 10^{−4} ≈ 7.4 × 10^{−4} Wb. In 1.0 ms that is 0.74 V.'
```

## The trap

Thinking that an inductor resists a current as a resistor does. It resists only the change. A steady current, however large, passes a coil without resistance with no voltage across it. A small current that is cut off suddenly can give hundreds of volts.

## Other ways to see it

```quarry-ways
- label: As inertia
  text: A heavy cart needs a push to change its speed, and none to keep it. An inductor without resistance needs a voltage to change its current, and none to keep it. The heavier the cart, the harder the push for the same gain in speed each second. The larger L, the higher the voltage for the same gain in current each second.
- label: With small numbers
  text: An inductor of 1 henry asks for 1 volt while its current climbs by 1 ampere each second. If the same ampere has to come within a thousandth of a second, it asks for 1,000 volts.
```

## Going further

```quarry-parts
- title: The energy of a current
  plain: To make the current in an inductor grow, a source has to push against the coil's emf. That takes work, and the work is not lost. It sits in the magnetic field, and it comes back out when the current falls. Bringing the current from 0 to I takes [[1|2]]LI². It is the twin of the [[1|2]]CV² in a capacitor, which sits in the electric field.
  facts:
  - The source delivers the power V · I = L[[dI|dt]] · I. Added up while the current grows from 0 to I, that is ∫ LI dI = [[1|2]]LI².
  - For a long solenoid [[1|2]]LI² = [[B²|2μ_{0}]] · Aℓ, and Aℓ is the volume inside. So each cubic meter of field in empty space or air holds u = [[B²|2μ_{0}]].
  example:
    id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/parts/the-energy-of-a-current/example
    title: The field of a scanner
    q: The magnet of a hospital scanner fills 0.40 m³ with a field of 1.5 T. How much energy does the field hold there? If the coil carries 500 A and we count only this energy, what is its inductance?
    steps:
    - do: u = [[1.5²|2 × 1.257 × 10^{−6}]] ≈ 8.95 × 10^{5} J/m³, and 0.40 m³ hold about 3.6 × 10^{5} J.
      because: Energy per cubic meter times the volume.
    - do: L = [[2U|I²]] = [[2 × 3.58 × 10^{5}|500²]] ≈ 2.9 H.
      because: Solve U = [[1|2]]LI² for L.
    a: |-
      About 3.6 × 10^{5} J
      About 2.9 H
    check: '[[1|2]] × 2.86 × 500² ≈ 3.6 × 10^{5} J.'
```

## Common mistakes

```quarry-counter
- wrong: The voltage across a coil is greatest when its current is greatest.
  why: The voltage goes with the slope of the current, L[[dI|dt]], not with its height.
  right: At the top of a peak the current does not change for a moment. Then the emf that it makes in its own coil is 0.
- wrong: Send twice the current through a coil, and its inductance doubles.
  why: The flux doubles too, so the ratio [[NΦ|I]] stays the same.
  right: Without iron, L depends only on the build. With an iron core L is larger, and it drops at large currents, when the iron can add no more field of its own.
```

## Tips

- A henry is large. Many coils on circuit boards have microhenries, and a coil on a big iron core can have a few henries.
- Check units with 1 H = 1 V·s/A. Then H × A/s gives V, and H × A² gives J.

## Reminders

```quarry-remind
- skill: Ampere's law and solenoids
  text: Inside a long solenoid B = μ_{0}nI, with n the turns per meter. Outside it the field is close to 0.
- skill: Capacitors and dielectrics
  text: A capacitor charged to the voltage V stores [[1|2]]CV² in its electric field.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/ladder/rung-1-from-volts-to-henries
  title: 'Rung 1: from volts to henries'
  q: There are 3.0 V across a coil of negligible resistance while its current climbs by 0.50 A every 10 ms. What is its inductance?
  steps:
  - do: The rate is [[0.50|0.010]] = 50 A/s.
    because: Amperes gained, divided by seconds.
  - do: L = [[3.0|50]] = 0.060 H.
    because: V = L[[ΔI|Δt]], solved for L.
  a: "0.060 H, or 60 mH"
  check: "0.060 × 50 = 3.0 V."
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/ladder/rung-2-two-ways-to-double-the-turns
  title: 'Rung 2: two ways to double the turns'
  q: A long coil without iron has the inductance L. Ana doubles its turns on the same length of tube. Ben doubles its turns by winding on at the same spacing, so that his coil gets twice as long. What are the two new inductances?
  steps:
  - do: 'Ana: n doubles while A and ℓ stay, so L grows by 2² = 4.'
    because: L = μ_{0}n²Aℓ, and n is squared.
  - do: 'Ben: ℓ doubles while n and A stay, so L grows by 2.'
    because: The field inside is no stronger. There are twice as many turns to catch it.
  a: |-
    Ana: 4L
    Ben: 2L
  check: 'With L = [[μ_{0}N²A|ℓ]], counted in turns: Ana has [[4|1]] = 4, and Ben has [[4|2]] = 2.'
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/ladder/rung-3-a-coil-around-a-coil
  title: 'Rung 3: a coil around a coil'
  q: A long solenoid has 2,500 turns per meter and a cross section of 3.0 cm². A second coil of 40 turns, a little wider, is wound around its middle. Find M. What voltage appears in the second coil while the solenoid's current falls steadily by 5.0 A in 2.0 ms?
  steps:
  - do: The flux through each of the 40 turns is Φ_{2} = μ_{0}nI_{1}A, with A = 3.0 × 10^{−4} m².
    because: Outside a long solenoid there is almost no field. So the solenoid's own area counts, not the wider area of the second coil.
  - do: M = [[N_{2}Φ_{2}|I_{1}]] = 40 × 1.257 × 10^{−6} × 2,500 × 3.0 × 10^{−4} ≈ 3.8 × 10^{−5} H.
    because: The current cancels, as it does in L.
  - do: The voltage is 3.77 × 10^{−5} × [[5.0|0.0020]] ≈ 0.094 V.
    because: In size M|[[ΔI_{1}|Δt]]|.
  a: |-
    M ≈ 38 µH
    About 94 mV
  check: 'By Faraday''s law: the field falls by 1.257 × 10^{−6} × 2,500 × 5.0 ≈ 0.0157 T, and 40 × 0.0157 × 3.0 × 10^{−4} ÷ 0.0020 ≈ 0.094 V.'
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/ladder/rung-4-power-through-the-table
  title: 'Rung 4: power through the table'
  q: A charging pad's coil and a phone's coil have M = 12 µH. The current in the pad is I_{1} = 1.5 sin ωt in amperes, with 100,000 cycles each second. What is the peak voltage in the phone's coil?
  steps:
  - do: The rate of change is [[dI_{1}|dt]] = 1.5ω cos ωt, with the peak 1.5ω.
    because: The slope of sin ωt is ω cos ωt.
  - do: ω = 2π × 10^{5} ≈ 6.28 × 10^{5} rad/s, so the peak rate is 9.42 × 10^{5} A/s.
    because: Each cycle is 2π radians.
  - do: The peak voltage is 12 × 10^{−6} × 9.42 × 10^{5} ≈ 11 V.
    because: The size of emf_{2} is M|[[dI_{1}|dt]]|. At 50 cycles a second it would be 2,000 times less, about 6 mV. That is why chargers swing their current so fast.
  a: About 11 V
  check: In a quarter cycle, 2.5 µs, the current climbs from 0 to 1.5 A. That is 6.0 × 10^{5} A/s on average, which gives 12 × 10^{−6} × 6.0 × 10^{5} = 7.2 V on average, below the peak of 11 V, as it should be.
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/ladder/rung-5-the-kick-of-a-relay
  title: 'Rung 5: the kick of a relay'
  q: A relay coil of 0.80 H carries 0.15 A from a 12 V supply. A switch opens, and the current falls to 0 in 0.50 ms, at a steady rate. What emf does the coil make meanwhile? How much energy has to go somewhere?
  steps:
  - do: The current falls at [[0.15|0.00050]] = 300 A/s.
    because: The switch leaves the current almost no time.
  - do: The emf is 0.80 × 300 = 240 V, and it tries to keep the current going.
    because: It is twenty times the supply's voltage and can give a shock. The rate of change sets it, not the supply.
  - do: U = [[1|2]]LI² = [[1|2]] × 0.80 × 0.15² = 9.0 × 10^{−3} J.
    because: The energy of the field has to leave as the current ends.
  a: "240 V\n9.0 mJ, which goes into the spark at the switch and into heat in the wire"
  check: 'Average current times voltage times time: 0.075 × 240 × 0.00050 = 9.0 × 10^{−3} J. A diode across the coil, turned so that it blocks while the supply is on, gives the current another path and spares the switch.'
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/flash/a-steady-3-a-runs-through
  q: A steady 3 A runs through a 2 H coil without resistance. What voltage is across the coil?
  a: "0 V, because the current does not change."
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/flash/why-does-the-number-of-turns
  q: Why does the number of turns per meter count twice in L = μ_{0}n²Aℓ?
  a: More turns make a stronger field, and more turns catch it.
- id: physics-2/induction-and-ac-circuits/self-and-mutual-inductance/flash/the-current-in-a-coil-doubles
  q: The current in a coil doubles. What happens to the energy in its field?
  a: It becomes four times as large, because U = [[1|2]]LI².
```
