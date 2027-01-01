---
id: "072d259f-ebd6-5ae9-9f17-ab6d75c94a22"
slug: stellar-evolution-and-remnants
title: Stellar evolution and remnants
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Stellar evolution and remnants

## In plain words

The Sun has about 5 billion years to go. Then it will swell into a red giant, let go of its outer layers, and leave its small hot core behind as a white dwarf. Betelgeuse, the red star at the shoulder of Orion, is less than 10 million years old and near its end, because it was born more than ten times as heavy. Its core will collapse, its outer layers will most likely be blown away in a supernova, and a neutron star or a black hole will be left. What makes the difference is mass. A star is held up by the pressure of its hot gas against the pull of its own gravity. Fusion keeps the gas hot, and the fuel for fusion runs out. For a star with no close partner, the mass it was born with decides almost alone how long that takes and what is left at the end.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Born with
  - Leaves
  rows:
  - - under 8 Suns
    - white dwarf
  - - "8 to about 20"
    - neutron star
  - - more
    - black hole
  focus:
  - 1
caption: Birth mass in Suns and what is left at the end. The Sun is in the marked row. The line near 20 is not sharp.
```

![Values compared in marked rows](./assets/diagrams/stellar-evolution-and-remnants-picture-1.svg)

## Why it works

When the hydrogen in the core is used up, the core has nothing to replace the heat it loses. It shrinks, and shrinking makes it hotter, until the next fuel can fuse: helium, which makes carbon and oxygen. In a star like the Sun it stops there. The very lightest stars never get hot enough even for helium. In a heavy star the core grows hot enough to go on through carbon, neon, oxygen and silicon, and ends with iron. The nuclei of iron and its neighbors are the most tightly bound of all, so fusing them takes energy in and gives none out. There is no next fuel, and the core goes on losing heat.

## The rule

Life on the main sequence: about 10 billion years × M^{−2.5}, with M in Suns, fair from about 0.5 to 20 Suns. A star born below about 8 Suns, with no close partner, leaves a white dwarf, which can be no heavier than about 1.4 Suns. In most stars born above that the core collapses, to a neutron star, or to a black hole if the core is heavier than about 2 to 3 Suns. The edge of a black hole that does not spin has the radius R_{s} = [[2 G M|c²]], about 3 km for each Sun of mass.

## How to do it

1. Write the star's birth mass in Suns and find its life: 10 billion years × M^{−2.5}.
2. Compare the birth mass with 8 to see which way it ends.
3. If you know the mass of what is left, compare that with 1.4 and then with about 3.
4. For a black hole, multiply its mass in Suns by 2.95 km to get R_{s}.

## Table

```quarry-table
head:
- What is left
- Greatest mass
- Size
- What holds it up
rows:
- - White dwarf
  - "1.4 Suns"
  - about as wide as Earth
  - 'squeezed electrons that push back: degeneracy pressure'
- - Neutron star
  - about 2 to 3 Suns
  - about 24 km across
  - squeezed neutrons that push back, and the nuclear force between them
- - Black hole
  - no known limit
  - 'R_{s}: about 3 km for each Sun'
  - nothing
```

## Worked example

```quarry-example
title: Two sisters
q: Two stars are born at the same moment, one with 3 Suns of mass and one with 12. What would you find in their place 100 million years later?
steps:
- do: 'The lighter star: 3^{2.5} = 3² × √{3} ≈ 9 × 1.732 ≈ 15.6, so its life is 10 billion ÷ 15.6 ≈ 640 million years.'
  because: M^{−2.5} means divide by M^{2.5}, and a power of 2.5 is a square times a square root.
- do: 'The heavier star: 12^{2.5} ≈ 144 × 3.464 ≈ 499, so its life is 10 billion ÷ 499 ≈ 20 million years.'
  because: The same rule. Four times the mass gives [[1|32]] of the life.
- do: After 100 million years the lighter star is on the main sequence, and the heavier one is long gone.
  because: "100 million is less than 640 million and more than 20 million."
- do: The heavier star was born above 8 Suns and below about 20, so its core most likely left a neutron star.
  because: At 12 Suns the core collapses, and only the heaviest cores make black holes.
a: |-
  A main-sequence star of 3 Suns
  Most likely a neutron star where the star of 12 Suns was
check: The ratio of the two lives should be 4^{2.5} = 4² × √{4} = 32, and 640 ÷ 20 = 32. By fuel and light, the star of 3 Suns gives 3^{3.5} ≈ 46.8 times the Sun's light, and 3 ÷ 46.8 ≈ 0.064 of 10 billion years is 640 million.
id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/example
```

## The trap

Expecting the heavier star to live longer because it has more fuel. It has more, but it uses it far faster. In any family of stars born together, the heaviest die first.

## Other ways to see it

```quarry-ways
- label: As a map
  text: 'Start at the top with a star that has no close partner. Most such stars take one of two roads, and the mass at birth picks the road. The fork lies near eight Suns. Stars on the left road end quietly. On the right road the core collapses, and the road forks again: most collapsed cores become neutron stars, and the heaviest become black holes.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          S[Main sequence] -->|lighter| G[Red giant]
          S -->|heavier| H[Supergiant]
          G --> W[White dwarf]
          H --> C[Core collapses]
          C --> N[Neutron star]
          C --> B[Black hole]
    caption: The two usual roads of a star with no close partner. Lighter and heavier mean below and above about eight Suns at birth. The very lightest stars are expected to skip the giant, and a few of the very heaviest leave nothing behind.
- label: As two cars
  text: A truck with a tank ten times the size of a small car's sounds as if it should go farther. But if it burns fuel three thousand times as fast, it stops first, by a long way. A star of ten Suns is the truck.
- label: With numbers
  text: 'Ten times the Sun''s mass gives about 3,200 times the light. Ten times the fuel, used 3,200 times as fast, lasts [[10|3,200]] = [[1|320]] as long: about 30 million years in place of 10 billion.'
  visual:
    kind: fntable
    params:
      in: Mass (Suns)
      out: Life (million years)
      x:
      - 1
      - 2
      - 5
      - 10
      "y":
      - "10,000"
      - "1,800"
      - "180"
      - "32"
      eval:
      - 10
    caption: Life on the main sequence from 10 billion years × M^{−2.5}. Heavier stars live shorter lives.
```

## Ways to say and write it

```quarry-forms
words: the radius of a black hole that does not spin, in kilometers, is about three times its mass in Suns
sentence: 'Birth mass sets how long a star lives and what it leaves: a white dwarf, a neutron star or a black hole.'
math:
- life ≈ 10 billion years × ([[M|M_{sun}]])^{−2.5}
- R_{s} = [[2 G M|c²]]
- R_{s} ≈ 2.95 km × [[M|M_{sun}]]
analogy: A tent stands while somebody pumps air into it. When the pump stops, what is left is whatever cannot be folded any smaller.
```

## Strategy

```quarry-strategy
title: How will this star end?
steps:
- Work out the life from the birth mass.
- Compare the birth mass with 8 Suns.
- Compare the mass of the core that is left with 1.4 and about 3 Suns.
flow:
- ask: Was the star born with more than about 8 Suns?
  "yes": Most likely its core will collapse. Go on.
  "no": It will end as a white dwarf.
- ask: Is the core that is left heavier than about 3 Suns?
  "yes": A black hole.
  "no": A neutron star. Between 2 and 3 Suns nobody is sure.
```

## Going further

```quarry-parts
- title: 'A star like the Sun: a quiet end'
  plain: 'When the core runs out of hydrogen it shrinks and heats up, and hydrogen starts to fuse in a shell around it, faster than before. The outside swells to a hundred times its size and cools to an orange red: the star is a **red giant**. At about 100 million kelvins the core begins to fuse helium into carbon and oxygen. A star this light never gets hot enough to fuse the carbon. In the end its outer layers drift off and glow for some thousands of years as a planetary nebula. The bare core that is left is the **white dwarf**.'
  facts:
  - A planetary nebula has nothing to do with planets. Its round, pale look in early telescopes gave it the name.
  - A white dwarf has no fusion to speak of. It lives on stored heat, and it cools and fades for billions of years.
  - It does not need heat to stay up. No two electrons can be in the same state, so when many are squeezed into a small space most of them have to move fast, and they push back even in a cold star. That is called degeneracy pressure.
  - Degeneracy pressure has a limit. Above 1.4 Suns, the **Chandrasekhar limit**, electrons cannot hold a white dwarf up.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Main sequence] --> B[Red giant]
          B --> C[Planetary nebula]
          C --> D[White dwarf]
    caption: The Sun's road. It has been on the first step for about 4.6 billion years and has about 5 billion to go.
- title: 'A heavy star: collapse and explosion'
  plain: A heavy star burns one fuel after another in its core, the first for millions of years and the last for days, until it has shells like an onion with iron at the center. The iron core grows to about 1.4 Suns. Then its electrons cannot hold it up, and it falls in on itself in less than a second. When the inner core is as dense as an atomic nucleus it stiffens and springs back a little. That sends a shock wave out into the layers that are falling in, and a flood of neutrinos from the center helps the wave to blow them away. That explosion is a **supernova**. In some of the heaviest stars the push outward fails, and the star falls into a black hole with little to see.
  facts:
  - For days or weeks a supernova can give out as much light as billions of Suns.
  - What is left of the core is a **neutron star** or a black hole. Stars born with more than about 20 Suns are the likeliest to make black holes, but the line is not sharp.
  visual:
    kind: fntable
    params:
      in: Fuel
      out: Lasts
      x:
      - H
      - He
      - C
      - Ne
      - O
      - Si
      "y":
      - "11 My"
      - "2 My"
      - "2,000 y"
      - "0.7 y"
      - "2.6 y"
      - "18 d"
      eval:
      - Si
    caption: 'The core of a star of 15 Suns, from one computer model: hydrogen, helium, carbon, neon, oxygen, silicon. My is million years, y is years, d is days.'
- title: Two roads to a supernova
  plain: A heavy star's collapse is one road. The other begins with a white dwarf that has a partner. It takes in gas from the partner, or two white dwarfs merge, until carbon begins to fuse deep inside. Squeezed electrons push hardly any harder when they get hot, so at first the star does not swell and cool itself as the Sun's core would. Nothing checks the fire. It runs through the star in seconds and blows it to pieces. That is a Type Ia supernova, said "one A", and as a rule it leaves no core behind.
  facts:
  - The spectrum helps to tell them apart. A Type II, the usual kind of core collapse, shows lines of hydrogen. A Type Ia shows none, because a white dwarf has almost no hydrogen, but it shows a strong line of silicon. Stars that had lost their hydrogen before they collapsed show no hydrogen either, and they lack that strong silicon line.
  - Type Ia supernovae reach nearly the same peak brightness, and the small differences can be corrected. That is why they are used to measure distances to other galaxies.
- title: Neutron stars and black holes
  plain: In a neutron star the electrons have been pressed into the protons, and almost everything is neutrons. It packs more than the Sun's mass into a ball the width of a city. One that sweeps a beam of radio waves past us as it spins is a pulsar. In a black hole gravity has won completely. Its edge, the event horizon, is where the speed needed to escape reaches the speed of light, so nothing that crosses it can come back. For a black hole that does not spin, the distance R_{s} from center to edge is the **Schwarzschild radius**.
  facts:
  - 'R_{s} grows in step with the mass: twice the mass, twice the radius.'
  - Far from a black hole its gravity is like that of any other body of the same mass.
  visual:
    kind: fntable
    params:
      in: Mass (Suns)
      out: Radius (km)
      x:
      - 1
      - 5
      - 10
      - 20
      "y":
      - 2.95
      - 14.8
      - 29.5
      - 59
      eval:
      - 10
    caption: Each Sun of mass adds 2.95 km to the radius of the event horizon.
- title: Where the atoms come from
  plain: The universe began with hydrogen, helium and almost nothing else. Stars, their explosions and the mergers of their remains made nearly all the rest. Stars like the Sun make carbon and nitrogen and shed them in their winds. Heavy stars make oxygen, silicon and many other elements up to iron, and their explosions scatter them. Elements heavier than iron are built when nuclei catch neutrons, slowly inside red giants and very fast in violent events. New stars and planets form from the enriched gas.
  facts:
  - In 2017 two neutron stars were caught merging, and the light that followed showed newly made heavy elements. Strontium was picked out by its own lines. Gold and platinum are expected to be in the mix.
  - How much of the heaviest elements comes from such mergers and how much from rare supernovae is not settled.
  visual:
    kind: value_rows
    params:
      headings:
      - Element
      - Made mostly in
      rows:
      - - Hydrogen
        - the Big Bang
      - - Carbon
        - giant stars
      - - Oxygen
        - heavy stars
      - - Gold
        - violent events
      focus: []
    caption: Most of the atoms in your body, other than hydrogen, were made inside stars.
- title: Ripples from a merger
  plain: Two neutron stars or two black holes that circle each other send out **gravitational waves**, ripples in space and time that stretch and squeeze whatever they pass through. The waves carry energy away, so the two spiral together, faster and faster, and merge. On 14 September 2015 the two LIGO detectors in the United States recorded such a wave for the first time.
  facts:
  - Two black holes of about 36 and 29 Suns had become one of about 62.
  - The missing 3 Suns of mass had left as gravitational waves, most of it in a fraction of a second.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Before
        - "36 + 29 Suns"
      - - After
        - "62 Suns"
      - - Sent out
        - "3 Suns"
    caption: 'The first merger LIGO detected: 36 + 29 = 65 Suns before, 62 after, and 3 sent out as waves.'
```

## Common mistakes

```quarry-counter
- wrong: The Sun will explode as a supernova and leave a black hole.
  why: Its core will never be heavy enough to collapse. That takes a star born with more than about 8 Suns, and a black hole takes more again.
  right: The Sun will become a red giant and then a white dwarf with about half its present mass.
- wrong: A black hole sucks in everything around it.
  why: Gravity at a distance depends on the mass alone, not on how tightly it is packed. If a black hole of one Sun took the Sun's place, Earth would keep the same orbit, in the dark.
  right: A black hole swallows only what comes very close to it.
```

## Tips

- Three numbers to keep: 8 Suns at birth divides the two endings, 1.4 Suns is the most a white dwarf can hold, and 3 km is the radius of a black hole for each Sun.
- Do not mix the two masses. The 8 is the whole star at birth. The 1.4 and the 3 are what is left at the end.

## Reminders

```quarry-remind
- skill: The Sun and nuclear fusion
  text: Fusion in the core replaces the heat a star loses, and that keeps the pressure up against gravity. When a fuel runs out, the core shrinks and the balance has to be found again.
- skill: Parallax and the H-R diagram
  text: On the H-R diagram a star that leaves the main sequence moves up and to the right as it becomes a giant. Its bare core ends up at the lower left as a white dwarf.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a miser of a star'
  q: Estimate the life of a star of 0.5 Suns. The universe is 13.8 billion years old. Has any such star died of old age?
  steps:
  - do: "0.5^{−2.5} = 2^{2.5} = 2² × √{2} ≈ 4 × 1.414 ≈ 5.66."
    because: "0.5 is [[1|2]], and a negative power turns the fraction over."
  - do: "5.66 × 10 billion ≈ 57 billion years."
    because: The rule for the life on the main sequence.
  - do: "57 billion is far more than 13.8 billion."
    because: No star can be older than the universe.
  a: About 57 billion years, so none has died of old age
  check: 'By fuel and light: the light is 0.5^{3.5} ≈ 0.0884 of the Sun''s, and 0.5 ÷ 0.0884 ≈ 5.66 times the Sun''s 10 billion years. Even if the rule were off by a factor of 3, the answer would stand.'
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/ladder/rung-1-a-miser-of-a-star
- title: 'Rung 2: a small black hole and a giant one'
  q: Find the Schwarzschild radius of a black hole of 7 Suns, and of the black hole of 4.0 million Suns at the center of our galaxy. The Sun's radius is 696,000 km.
  steps:
  - do: "7 × 2.95 km ≈ 20.7 km."
    because: Each Sun of mass adds 2.95 km.
  - do: "4.0 × 10⁶ × 2.95 km = 1.18 × 10⁷ km."
    because: The same rule holds at any mass.
  - do: "1.18 × 10⁷ ÷ 696,000 ≈ 17 times the Sun's radius."
    because: Divide by the Sun's radius to picture it.
  a: |-
    About 21 km
    About 12 million km, or 17 times the Sun's radius
  check: 'From the formula, for one Sun: 2 × 6.674 × 10⁻¹¹ × 1.99 × 10³⁰ ÷ (3.00 × 10⁸)² ≈ 2,950 m. Backward, 20.7 ÷ 2.95 ≈ 7.0 Suns, and 1.18 × 10⁷ ÷ 2.95 = 4.0 × 10⁶ Suns.'
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/ladder/rung-2-a-small-black-hole-and-a-giant-one
- title: 'Rung 3: a spoonful of white dwarf'
  q: Sirius B has 1.02 Suns of mass, which is 2.03 × 10³⁰ kg, and a radius of 5.64 × 10⁶ m. Work with its average density. What is the mass of 5 cubic centimeters of it, about a teaspoon, in kilograms?
  steps:
  - do: V = [[4|3]] π (5.64 × 10⁶ m)³ ≈ 7.51 × 10²⁰ m³.
    because: The volume of a ball.
  - do: ρ = [[2.03 × 10³⁰|7.51 × 10²⁰]] ≈ 2.70 × 10⁹ kg/m³.
    because: Density is mass divided by volume.
  - do: "5 cm³ = 5 × 10⁻⁶ m³, and 5 × 10⁻⁶ × 2.70 × 10⁹ = 13,500 kg."
    because: One cubic meter holds a million cubic centimeters.
  a: About 13,500 kg
  check: 'Water would be 5 grams. The star is 2.70 × 10⁶ times as dense as water, and 2.70 × 10⁶ × 0.005 kg = 13,500 kg: a loaded truck in a teaspoon.'
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/ladder/rung-3-a-spoonful-of-white-dwarf
- title: 'Rung 4: the power of a merger'
  q: The merger that LIGO caught in 2015 sent out 3 Suns of mass as gravitational waves. Take the Sun's main-sequence life as 10 billion years at today's light, 3.83 × 10²⁶ J each second. How many such lives would give out as much energy as that one merger?
  steps:
  - do: 'Mass: 3 × 1.99 × 10³⁰ = 5.97 × 10³⁰ kg.'
    because: One Sun of mass is 1.99 × 10³⁰ kg.
  - do: 'Energy: 5.97 × 10³⁰ × 9.00 × 10¹⁶ ≈ 5.37 × 10⁴⁷ J.'
    because: E = Δm c², as in the Sun's core.
  - do: 'One such life: 10¹⁰ × 3.16 × 10⁷ = 3.16 × 10¹⁷ s, and 3.83 × 10²⁶ × 3.16 × 10¹⁷ ≈ 1.21 × 10⁴⁴ J.'
    because: Energy is power times time.
  - do: "5.37 × 10⁴⁷ ÷ (1.21 × 10⁴⁴) ≈ 4,400, to two figures."
    because: Divide to compare.
  a: About 4,400 such lives of the Sun
  check: "4,400 × 1.21 × 10⁴⁴ ≈ 5.3 × 10⁴⁷ J, the same to within rounding."
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/ladder/rung-4-the-power-of-a-merger
```

## Flash cards

```quarry-flash
- q: Which lives longer, a star of 2 Suns or a star of 0.5 Suns, and why?
  a: 'The star of 0.5 Suns: it has less fuel but uses it far more slowly.'
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/flash/which-lives-longer-a-star-of
- q: Why does fusion in a heavy star stop at iron?
  a: Fusing iron takes energy in and gives none out, because iron nuclei are among the most tightly bound of all.
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/flash/why-does-fusion-in-a-heavy
- q: What holds a white dwarf up without any fusion?
  a: 'Degeneracy pressure: squeezed electrons push back, even when they are cold. It works up to about 1.4 Suns.'
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/flash/what-holds-a-white-dwarf-up
- q: What carried off the missing 3 Suns when two black holes merged in 2015?
  a: 'Gravitational waves: ripples in space and time.'
  id: astronomy/solar-system-and-stars/stellar-evolution-and-remnants/flash/what-carried-off-the-missing-3
```
