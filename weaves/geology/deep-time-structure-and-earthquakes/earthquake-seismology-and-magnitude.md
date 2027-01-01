---
id: "4ec2684b-3b21-5bfd-b93e-dbc40884e956"
slug: earthquake-seismology-and-magnitude
title: Earthquakes, seismic waves, and magnitude
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Earthquakes, seismic waves, and magnitude

## In plain words

Picture a wooden stick bent slowly: it stores the push. Bent too far, it snaps, and the two halves spring straight. Picture it only, because a snapping stick throws splinters. A fault does the same. Friction locks its two sides while the plates keep moving, so the rock beside it bends a little more each year. When the stress beats the friction, the sides jump past each other and the bent rock springs back. That spring is called **elastic rebound**, and the shaking it sends out is the earthquake. The slip starts at a point underground, the **focus**. The point on the surface straight above it is the **epicenter**. The shaking travels as **seismic waves**, and one number, the **magnitude**, states how big the earthquake was at its source.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - m: "5"
        e: 1
      - m: "6"
        e: 32
      - m: "7"
        e: 1000
    encoding:
      x:
        field: m
        type: nominal
        title: Magnitude
      "y":
        field: e
        type: quantitative
        title: Energy (mag. 5 = 1)
        scale:
          domain:
          - 0
          - 1100
    layer:
    - mark: bar
    - mark: text
      data:
        values:
        - m: "5"
          e: 1
          label: "1"
        - m: "6"
          e: 32
          label: "32"
        - m: "7"
          e: 1000
          label: "1,000"
      encoding:
        text:
          field: label
caption: 'Energy on a plain scale, with a magnitude 5 earthquake as 1. Magnitude 6 is 32 and magnitude 7 is 1,000: next to it the other two nearly vanish.'
```

![Energy (mag. 5 = 1) by Magnitude. 1 at 5, 32 at 6 and 1000 at 7. Marked: 1, 32 and 1,000.](./assets/diagrams/earthquake-seismology-and-magnitude-picture-1.svg)

## Why it works

Magnitude is a logarithm because earthquakes differ too much for a plain scale. The first scales were read from the height of the waves: each step of 1 stands for waves 10 times as tall on the same instrument at the same distance. Moment magnitude was fitted to agree with those scales where they overlap, but it is worked out from the seismic moment. That can be read from the whole record of the waves or from the size and the slip of the fault, not from the height of one wave. Energy climbs faster. Solve the formula for M_{w} the other way and log M_{0} = 1.5 M_{w} + 9.1, so one step of magnitude adds 1.5 to the logarithm, and that multiplies the moment by 10^{1.5}, about 32. The energy sent out as waves grows roughly in step with the moment. Two steps give 10³ = 1,000 times the energy.

## The rule

M_{w} = [[2|3]](log M_{0} − 9.1), where M_{0} = stiffness × area × slip, in newton meters, and the stiffness is the rock's resistance to shear. A rise of ΔM in magnitude means about 10^{1.5ΔM} times the energy. On Richter's scale, and on others built like it, ΔM also means waves 10^{ΔM} times as tall on the same instrument at the same distance. M_{w} is not read from the height of one wave, and that factor does not follow from it.

## How to do it

1. To compare two earthquakes, subtract their magnitudes to get ΔM.
2. For the height of the waves on Richter's scale, or on another scale built like it, compute 10^{ΔM}. A difference in moment magnitude does not give it.
3. For the energy, compute 10^{1.5ΔM}.
4. To get a magnitude from a fault, multiply the length of the patch that slipped, its width measured down the slope of the fault, and the average slip, all in meters, by the stiffness, about 3 × 10¹⁰ N/m² for rock in the crust. That is M_{0}. Put it in the rule.
5. If the question is about one place, about what people felt and what broke, it is about intensity. Magnitude alone cannot answer it.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/example
title: Magnitude 7.4 next to 6.2
q: One earthquake has magnitude 7.4 and another 6.2. Both were read on a scale where each step of 1 means waves 10 times as tall at the same distance. The rule for energy holds on it too. On the same instrument, at the same distance, how many times as tall are the waves of the larger one? About how many times the energy does it send out?
steps:
- do: ΔM = 7.4 − 6.2 = 1.2.
  because: On a logarithmic scale a difference stands for a multiplication.
- do: 'Waves: 10^{1.2} ≈ 15.8 times as tall.'
  because: Each step of 1 is a factor of 10.
- do: 'Energy: 10^{1.5 · 1.2} = 10^{1.8} ≈ 63 times as much.'
  because: Each step of 1 is a factor of 10^{1.5} in energy.
a: About 16 times as tall, and about 63 times the energy
check: 'Go backward: log 15.8 ≈ 1.2, and log 63 ÷ 1.5 ≈ 1.8 ÷ 1.5 = 1.2, the difference between 7.4 and 6.2.'
```

## The trap

Reading magnitude like a plain number, as if 6 were twice 3. Magnitude counts powers of ten. From 3 to 6 is three steps. On Richter's scale that means waves 1,000 times as tall at the same distance, and about 10^{4.5}, some 32,000, times the energy.

## Other ways to see it

```quarry-ways
- label: Three kinds of wave
  text: In the record of a nearby earthquake **P-waves** come first. They push and pull the ground along the way they travel, like a shove passing down a line of people, and they go through solids and liquids. **S-waves** are the next main wave. They shake the ground at a right angle to the way they travel, like a flicked rope, and they go through solids only. **Surface waves** come after them. They stay near the ground, and in shallow earthquakes they often do much of the damage far from the fault.
  visual:
    kind: value_rows
    params:
      headings:
      - Wave
      - Speed
      rows:
      - - P-wave
        - "6 km/s"
      - - S-wave
        - "3.6 km/s"
      - - Surface wave
        - about 3 km/s
      focus:
      - 1
    caption: Round values for rock near the surface. Of the three, the P-wave is the fastest.
- label: Size as area times slip
  text: An earthquake is bigger when a larger patch of fault slips, when it slips farther, or when the rock is stiffer. Multiply the stiffness of the rock by the area that slipped and by the distance it slipped, and you have the **seismic moment** M_{0}. **Moment magnitude** M_{w} turns that huge number into a small one with a logarithm.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Stiffness
        - "3 × 10¹⁰ N/m²"
      - - Area
        - "9.6 × 10⁸ m²"
      - - Slip
        - "2.5 m"
      - - Magnitude
        - "7.2"
    caption: 'A patch 80 km long and 12 km wide, measured down the slope of the fault, that slips 2.5 m: M_{0} = 7.2 × 10¹⁹ N·m, which makes a magnitude of about 7.2.'
- label: Size and shaking
  text: 'A lamp has one wattage, and a page looks bright or dim depending on how far away it is. An earthquake has one moment magnitude in the same way, and as many strengths of shaking as there are places. The strength of shaking at one place is its **intensity**, written in Roman numerals on the Modified Mercalli scale: I is felt by hardly anyone, VI is felt by all, and at VIII ordinary buildings take considerable damage, and some partly collapse. Loose, wet ground often shakes harder than bedrock at the same distance.'
```

## Common mistakes

```quarry-counter
- wrong: A magnitude 6 earthquake is 20% stronger than a magnitude 5, since 6 is 20% more than 5.
  why: The numbers are logarithms. A step of 1 multiplies.
  right: On Richter's scale magnitude 6 has waves 10 times as tall at the same distance, and about 32 times the energy.
- wrong: Many small earthquakes let off enough strain to prevent a big one.
  why: It takes about 1,000 earthquakes of magnitude 5 to match the energy of a single magnitude 7. For each step down in size there are only about 10 times as many earthquakes, so about 100 fives come with one seven.
  right: Nearly all the energy leaves in the few largest earthquakes.
```

## Tips

- P is for primary, push, and the first to arrive. S is for secondary, side to side, and solids only.
- A difference of 0.2 in magnitude is about twice the energy, because 10^{1.5 · 0.2} = 10^{0.3} ≈ 2.
- The older Richter scale used the common logarithm, base 10, of the tallest wave on one kind of instrument. It reads very large earthquakes too low, which is why moment magnitude has replaced it for them.

## Reminders

```quarry-remind
- skill: Powers of ten and logarithms
  text: log 1,000 = 3 because 10³ = 1,000. Adding 1 to a logarithm multiplies the number by 10.
- skill: Stress, strain, folds, and faults
  text: 'Elastic rebound is a fault letting go: the stress that has built up overcomes the friction on a normal, reverse, thrust or strike-slip fault.'
- skill: Earth's interior and plate motion
  text: The same P-waves and S-waves map the inside of the Earth. S-waves cannot cross the outer core, which is how we know that it is liquid.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/ladder/rung-1-two-whole-steps
  title: 'Rung 1: two whole steps'
  q: Two earthquakes have magnitudes 5.1 and 3.1. Both were read on a scale where each step of 1 means waves 10 times as tall at the same distance. The rule for energy holds on it too. How many times as tall are the waves of the larger one at the same distance, and about how many times the energy?
  steps:
  - do: ΔM = 2, so the waves are 10² = 100 times as tall.
    because: Two steps, a factor of 10 each.
  - do: 'Energy: 10^{1.5 · 2} = 10³ = 1,000 times.'
    because: Two steps, a factor of about 32 each.
  a: "100 times as tall and about 1,000 times the energy"
  check: 'One step at a time: 10 · 10 = 100, and 10^{1.5} · 10^{1.5} = 10³ = 1,000.'
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/ladder/rung-2-from-energy-back-to-magnitude
  title: 'Rung 2: from energy back to magnitude'
  q: An earthquake sends out 500 times the energy of one of magnitude 4.0. What is its magnitude?
  steps:
  - do: "10^{1.5ΔM} = 500, so 1.5ΔM = log 500 ≈ 2.699."
    because: The logarithm asks which power of 10 gives 500.
  - do: ΔM = 2.699 ÷ 1.5 ≈ 1.80.
    because: Divide both sides by 1.5.
  - do: "4.0 + 1.8 = 5.8."
    because: ΔM is counted from the smaller earthquake.
  a: About magnitude 5.8
  check: 'Go forward: 10^{1.5 · 1.8} = 10^{2.7} ≈ 501, close to 500.'
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/ladder/rung-3-from-a-fault-to-a-magnitude
  title: 'Rung 3: from a fault to a magnitude'
  q: A patch of fault is 30 km long and 15 km wide, measured down the slope of the fault. It slips 1.2 m on average. The rock's stiffness is 3 × 10¹⁰ N/m². Find the moment magnitude.
  steps:
  - do: 'Area: 30,000 · 15,000 = 4.5 × 10⁸ m².'
    because: Write the lengths in meters before multiplying.
  - do: M_{0} = 3 × 10¹⁰ · 4.5 × 10⁸ · 1.2 = 1.62 × 10¹⁹ N·m.
    because: Moment is stiffness times area times slip.
  - do: log M_{0} ≈ 19.21.
    because: log 1.62 ≈ 0.21, and the power of ten adds 19.
  - do: M_{w} = [[2|3]](19.21 − 9.1) = [[2|3]] · 10.11 ≈ 6.7.
    because: Put the logarithm in the rule.
  a: About magnitude 6.7
  check: The patch in the picture above, 80 km by 12 km with 2.5 m of slip, has 7.2 ÷ 1.62 ≈ 4.4 times this moment. That adds [[2|3]] · log 4.4 ≈ 0.43, and 6.74 + 0.43 = 7.17, the 7.2 given there.
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/ladder/rung-4-two-towns-one-earthquake
  title: 'Rung 4: two towns, one earthquake'
  q: After an earthquake of magnitude 6.5, a town on bedrock 15 km from the fault reports intensity VI. A town on soft wet mud 40 km away reports VIII. Has someone made a mistake?
  steps:
  - do: The magnitude is 6.5 for both towns.
    because: It measures the earthquake at its source, so it does not depend on where you stand.
  - do: The intensities may differ, and here the farther town shook harder.
    because: Distance weakens waves, but soft wet ground can make the shaking stronger, enough to make up for the distance.
  a: No. On one scale an earthquake has one magnitude, and it has many intensities, and the ground under a town counts as well as its distance.
  check: If distance alone counted, the nearer town would have the higher number. It has the lower one, so something else counts too. The question names one thing, bedrock and mud. The way the fault broke and the kind of buildings can also matter.
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/flash/elastic-rebound
  q: elastic rebound
  a: When the stress beats the friction, the sides jump past each other and the bent rock springs back.
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/flash/focus-and-epicenter
  q: focus and epicenter
  a: The slip starts at a point underground, the focus. The point on the surface straight above it is the epicenter.
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/flash/which-waves-pass-through-liquids-p
  q: Which waves pass through liquids, P-waves or S-waves?
  a: P-waves. S-waves go through solids only.
- id: geology/deep-time-structure-and-earthquakes/earthquake-seismology-and-magnitude/flash/magnitude-goes-up-by-1-what
  q: On a scale read from the height of the waves, magnitude goes up by 1. What happens to the waves and to the energy?
  a: Waves 10 times as tall at the same distance, and about 32 times the energy.
```
