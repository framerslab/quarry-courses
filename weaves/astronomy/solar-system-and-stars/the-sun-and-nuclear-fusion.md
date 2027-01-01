---
id: "7f7d2839-a4e5-55c7-adba-10fb695e8710"
slug: the-sun-and-nuclear-fusion
title: The Sun and nuclear fusion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The Sun and nuclear fusion

## In plain words

The Sun is a ball of hot gas, mostly hydrogen and helium, and it has shone for about 4.6 billion years. No fire could last so long. The light begins at the center, where the gas is at about 15 million kelvins and is packed more than ten times as tightly as lead. The nucleus of a hydrogen atom is a single proton. In that heat protons rush at each other so fast that now and then two of them stick, and in several steps four protons become one nucleus of helium. Joining small nuclei into a larger one is called nuclear fusion. The helium has about 0.7% less mass than the hydrogen that went into it. The missing mass has become energy, which works its way out and leaves as sunlight.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Hydrogen in
    - "1,000 kg"
  - - Helium out
    - "992.9 kg"
  - - Mass gone
    - "7.1 kg"
  - - Energy
    - "6.4 × 10¹⁷ J"
caption: What happens to 1,000 kg of hydrogen in the Sun's core. The missing 7.1 kg leaves as 6.4 × 10¹⁷ joules.
```

![A calculation drawn in stages](./assets/diagrams/the-sun-and-nuclear-fusion-picture-1.svg)

## Why it works

Protons push each other away, because all of them carry the same electric charge. Only in the heat of the core do a few come close enough to slip through that push, an effect of quantum physics called tunneling. Then the strong nuclear force, which reaches across tiny distances alone, pulls them together. The pieces of a helium nucleus are held so tightly that energy was given out as they fell into place. Energy and mass are tied by Einstein's E = m c², so whatever gives out energy ends up with less mass. The number c² is vast, 9 × 10¹⁶, and that is why a little missing mass makes so much light.

## The rule

When hydrogen of mass m fuses into helium, the mass that disappears is Δm = 0.0071 m, and the energy set free is E = Δm c², with c = 3.00 × 10⁸ m/s. The Sun shines with 3.83 × 10²⁶ joules every second. About 2% of the energy of fusion leaves with particles called neutrinos and not as light. That small part is left out in the sums here.

## How to do it

1. Ask which mass you have: the hydrogen that fuses, m, or the mass that turns into energy, Δm.
2. Go from one to the other with Δm = 0.0071 m.
3. Put Δm in kilograms into E = Δm c², with c² = 9.00 × 10¹⁶. The answer is in joules.
4. To go from energy back to mass, divide by c².
5. To turn an energy into a time, divide it by 3.83 × 10²⁶ joules per second. One year is 3.16 × 10⁷ seconds.

## Worked example

```quarry-example
title: An Earth's worth of hydrogen
q: Earth has a mass of 5.97 × 10²⁴ kg. Suppose the Sun could fuse exactly that mass of pure hydrogen. For how many years would it keep the Sun shining at its present rate?
steps:
- do: Δm = 0.0071 × 5.97 × 10²⁴ kg ≈ 4.239 × 10²² kg.
  because: Only 0.71% of the hydrogen's mass turns into energy.
- do: E = 4.239 × 10²² × 9.00 × 10¹⁶ ≈ 3.815 × 10³⁹ J.
  because: E = Δm c², with the mass in kilograms.
- do: t = [[3.815 × 10³⁹ J|3.83 × 10²⁶ J/s]] ≈ 9.961 × 10¹² s.
  because: Energy divided by energy per second is a number of seconds.
- do: "9.961 × 10¹² ÷ (3.16 × 10⁷) ≈ 315,000 years, to three figures."
  because: One year is 3.16 × 10⁷ seconds.
a: About 315,000 years
check: 'By mass instead: each second the Sun loses 3.83 × 10²⁶ ÷ (9.00 × 10¹⁶) ≈ 4.26 × 10⁹ kg, so it fuses 4.26 × 10⁹ ÷ 0.0071 = 6.00 × 10¹¹ kg of hydrogen. Then 5.97 × 10²⁴ ÷ (6.00 × 10¹¹) = 9.95 × 10¹² s, the same time to two figures.'
id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/example
```

## The trap

Mixing up the hydrogen that fuses with the mass that turns into energy. Every second about 600 billion kilograms of hydrogen fuses, but only about 4 billion kilograms of it becomes energy. The rest is there as helium.

## Other ways to see it

```quarry-ways
- label: On a scale
  text: Weigh four hydrogen atoms in the tiny unit that chemists use for atoms, and then weigh the one helium atom that can be made from them. The helium is lighter, by about 7 parts in every 1,000. Nothing was spilled. The difference left as energy.
  visual:
    kind: note
    params:
      lines:
      - "4 hydrogen: 4.0313"
      - "1 helium: 4.0026"
      - 'missing: 0.0287'
      - "0.0287 ÷ 4.0313 ≈ 0.0071"
    caption: Masses in atomic mass units. About 0.71% of the hydrogen's mass is gone.
- label: Against a coal fire
  text: Burning a kilogram of coal gives about 30 million joules. If the Sun were coal, giving out what it gives out now, it would be ash in about 5,000 years. Fusing a kilogram of hydrogen gives about 20 million times as much as the coal, and that is how the Sun can count its life in billions of years.
- label: As a very slow lottery
  text: Two protons almost never stick. An average proton in the Sun's core bumps into others for billions of years before it pairs up with one. But the core holds so many protons that, even at those odds, an enormous number win every second. The odds are what make the Sun's fuel last.
```

## Ways to say and write it

```quarry-forms
words: the energy set free is the missing mass times the speed of light squared
sentence: Of every 1,000 kilograms of hydrogen that fuses, about 7 kilograms leaves the Sun as energy.
math:
- Δm = 0.0071 m
- E = Δm c²
- "4 protons → 1 helium-4 nucleus + 2 positrons + 2 neutrinos + energy"
analogy: Magnets that snap together give out a click and a little heat. Pulling them apart again would cost you that much energy.
```

## Strategy

```quarry-strategy
title: 'Fusion problems: mass, energy, time'
steps:
- Write down which of the three you are given.
- Move between hydrogen fused and mass lost with 0.0071.
- Move between mass lost and energy with c², and between energy and time with the Sun's power.
flow:
- ask: Are you given the mass of hydrogen that fuses?
  "yes": Multiply by 0.0071 to get the mass lost, then by c² to get the energy.
  "no": Go on.
- ask: Are you given an energy?
  "yes": Divide by c² to get the mass lost, then by 0.0071 to get the hydrogen that fused.
  "no": You are given a time. Multiply it by the Sun's power to get an energy, and begin again.
```

## Going further

```quarry-parts
- title: 'The steps: the proton-proton chain'
  plain: The Sun's usual route from hydrogen to helium is the **proton-proton chain**. Two protons meet, and one of them turns into a neutron as they stick. The pair is a nucleus of heavy hydrogen. A third proton joins it and makes helium-3, a light kind of helium. Then two helium-3 nuclei meet. They form ordinary helium, helium-4, and set two protons free. Six protons went in and two came back out, so four were used up.
  facts:
  - 'In all: 4 protons → 1 helium-4 nucleus + 2 positrons + 2 neutrinos + energy.'
  - A positron is like an electron with a positive charge. It soon meets an electron, and the two turn into gamma rays, which are light of very high energy.
  - A neutrino is a particle with almost no mass that hardly ever touches anything. The Sun's neutrinos are out of the Sun in about 2 seconds and reach Earth in about 8 minutes. Detectors deep underground catch a few of them, and that is direct evidence of fusion in the core.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[2 protons] --> B[Heavy hydrogen]
          B -->|+ proton| C[Helium-3]
          C -->|+ helium-3| D[Helium-4]
    caption: Three steps from hydrogen to helium. The last one also sets two protons free.
- title: Why the Sun neither falls in nor flies apart
  plain: Gravity pulls every layer of the Sun inward. The gas below a layer presses on it harder than the gas above, and that difference pushes it outward. The two match, layer by layer, and that balance is called **hydrostatic equilibrium**. It corrects itself. If fusion ran a little fast, the core would swell, cool, and fuse more slowly. If fusion ran a little slow, the core would shrink, warm up, and fuse faster.
  facts:
  - The balance has to be very fine. With no pressure to hold it up, the Sun would fall in on itself in about half an hour.
  - Every star that fuses hydrogen in its core keeps this balance.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Fusion runs fast] --> B[Core swells]
          B --> C[Core cools]
          C --> D[Fusion slows]
    caption: How the Sun corrects itself when its core runs a little fast.
- title: The journey out
  plain: 'The core reaches a quarter of the way from the center to the surface. Around it the gas is so dense that light is absorbed and sent on again, over and over, in every direction. A packet of energy wanders there for something like 100,000 years. In the outer three-tenths of the Sun the gas itself carries the heat: hot gas rises, cools and sinks, like water in a heated pan. The light at last escapes from the **photosphere**, the thin layer we see as the Sun''s surface, at about 5,800 K.'
  facts:
  - Above the photosphere lie the thin chromosphere and then the corona, the pale halo seen in a total eclipse.
  - The corona is at more than a million kelvins, far hotter than the surface below it. How it is heated is not settled.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 1
      lo_closed: true
      hi_closed: true
      lo_label: center
      hi_label: surface
      marks:
      - - 0.25
        - core ends
      - - 0.7
        - gas starts to churn
    caption: From the Sun's center to its surface, to scale. The core takes up the first quarter, and the churning gas the last three-tenths.
- title: Sunspots, the 11-year cycle and space weather
  plain: Deep in the Sun the gas is so hot that its atoms have come apart into charged particles, plus and minus, and some are loose even near the surface. The gas is never still, and its moving charges make magnetic fields. Where a strong field breaks through the surface, it holds back the hot gas rising from below, and that patch cools to around 4,000 K. It looks dark beside its surroundings and is called a **sunspot**. The number of spots rises and falls over about 11 years. Near each peak the Sun's magnetic poles trade places, so the poles are back where they began after about 22 years.
  facts:
  - A solar flare is a sudden burst of light, X-rays among it. It reaches Earth in about 8 minutes, as all sunlight does.
  - A coronal mass ejection is a cloud of billions of tons of magnetized gas thrown out by the Sun. The fastest arrive in 15 to 18 hours, and slow ones take days.
  - When such a cloud strikes Earth's magnetic field it can light up auroras, disturb satellites and radio, and at worst upset power grids. This is space weather.
  visual:
    kind: value_rows
    params:
      headings:
      - From the Sun
      - Reaches Earth
      rows:
      - - Flare's light
        - "8 minutes"
      - - Fast cloud
        - "15 to 18 hours"
      - - Slow cloud
        - days
      focus: []
    caption: The light of a flare comes first. A cloud of gas, if one is on its way, comes hours or days later.
```

## Common mistakes

```quarry-counter
- wrong: The Sun is burning.
  why: Burning joins atoms to oxygen and leaves their nuclei alone. The Sun has little oxygen, and its atoms' nuclei change.
  right: The Sun fuses the nuclei of hydrogen into helium.
- wrong: Sunspots are dark because they give out no light.
  why: At about 4,000 K a sunspot glows. It looks dark because the surface around it is hotter and so much brighter.
  right: A sunspot is a cooler patch of a very hot surface.
```

## Tips

- Seven in a thousand: of 1,000 kg of hydrogen, about 7 kg becomes energy and 993 kg becomes helium.
- Check your sizes. All the light the Sun gives out in one second is near 10²⁶ joules. One kilogram of hydrogen gives a little under 10¹⁵ joules when it fuses.

## Reminders

```quarry-remind
- skill: Light, blackbodies, and spectra
  text: Each square meter of a hot surface gives out F = σ T⁴. Half the temperature means [[1|16]] of the light.
- skill: Solar nebula and planets
  text: A planet with a magnetic field, like Earth, turns aside most of the particles that stream from the Sun. Mars lost its field long ago, and most of its air has escaped to space since.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one gram'
  q: How many joules come from fusing 1 gram of hydrogen? For how many years would that supply a home that uses 3.6 × 10¹⁰ J of electricity a year, if none of it were lost on the way?
  steps:
  - do: Δm = 0.0071 × 0.001 kg = 7.1 × 10⁻⁶ kg.
    because: One gram is 0.001 kilogram.
  - do: E = 7.1 × 10⁻⁶ × 9.00 × 10¹⁶ ≈ 6.4 × 10¹¹ J.
    because: E = Δm c².
  - do: "6.4 × 10¹¹ ÷ (3.6 × 10¹⁰) ≈ 18."
    because: Divide the energy by the energy used in a year.
  a: "6.4 × 10¹¹ J\nAbout 18 years"
  check: "18 × 3.6 × 10¹⁰ ≈ 6.5 × 10¹¹ J, the same to within rounding."
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/ladder/rung-1-one-gram
- title: 'Rung 2: a gentle furnace'
  q: The Sun's mass is 1.99 × 10³⁰ kg. How many joules does an average kilogram of the Sun give out each second? Compare that with a resting person of 70 kg, who gives out about 100 joules of heat each second.
  steps:
  - do: 'The Sun: 3.83 × 10²⁶ ÷ (1.99 × 10³⁰) ≈ 1.92 × 10⁻⁴ joule per second for each kilogram.'
    because: Share the whole output among all the kilograms.
  - do: 'The person: 100 ÷ 70 ≈ 1.43 joules per second for each kilogram.'
    because: The same sum, so that the two can be compared.
  - do: "1.43 ÷ (1.92 × 10⁻⁴) ≈ 7,400, to two figures."
    because: Divide to compare.
  a: "0.00019 joule each second\nKilogram for kilogram, the person gives out about 7,400 times as much"
  check: "7,400 × 1.92 × 10⁻⁴ ≈ 1.42. The Sun is bright because it is huge, not because each kilogram works hard."
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/ladder/rung-2-a-gentle-furnace
- title: 'Rung 3: how much has the Sun used?'
  q: The Sun fuses 6.0 × 10¹¹ kg of hydrogen each second. If it had done so for all of its 4.6 billion years, what percentage of its mass of 1.99 × 10³⁰ kg would have fused, and what percentage would have left as energy?
  steps:
  - do: 'Time: 4.6 × 10⁹ × 3.16 × 10⁷ ≈ 1.45 × 10¹⁷ s.'
    because: The rate is per second, so turn years into seconds.
  - do: 'Hydrogen fused: 6.0 × 10¹¹ × 1.45 × 10¹⁷ = 8.7 × 10²⁸ kg.'
    because: Rate times time.
  - do: "8.7 × 10²⁸ ÷ (1.99 × 10³⁰) ≈ 0.044 = 4.4%."
    because: Compare with the whole Sun.
  - do: "0.0071 × 4.4% ≈ 0.03%."
    because: Only 0.71% of what fuses leaves as energy.
  a: |-
    About 4.4% has fused
    About 0.03% has left as energy
  check: In one year 6.0 × 10¹¹ × 3.16 × 10⁷ ≈ 1.90 × 10¹⁹ kg fuses, and 4.6 × 10⁹ years of that make about 8.7 × 10²⁸ kg, 4.4% of the Sun. The mass lost is 0.0071 × 8.7 × 10²⁸ ≈ 6.2 × 10²⁶ kg, and 6.2 × 10²⁶ ÷ (1.99 × 10³⁰) ≈ 0.0003. The young Sun was dimmer than today's, so the true figures are a little smaller.
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/ladder/rung-3-how-much-has-the-sun-used
- title: 'Rung 4: how dark is a sunspot?'
  q: A sunspot is at 4,100 K and the surface around it at 5,770 K. How much light does a square meter of the spot give out, compared with a square meter of the surface around it?
  steps:
  - do: '[[F_{spot}|F_{surface}]] = ([[4,100|5,770]])⁴.'
    because: A hot surface gives out σ T⁴ from each square meter, and σ cancels when you compare two surfaces.
  - do: "4,100 ÷ 5,770 ≈ 0.7106, and 0.7106⁴ ≈ 0.25."
    because: "0.7106² ≈ 0.5050, and 0.5050² ≈ 0.255, a little over a quarter."
  a: About a quarter as much
  check: 'The other way round, (5,770 ÷ 4,100)⁴ ≈ 1.407⁴ ≈ 3.9: the surface is about four times as bright. A quarter of the Sun''s glare is a great deal of light, so a spot is dark only beside its surroundings.'
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/ladder/rung-4-how-dark-is-a-sunspot
```

## Flash cards

```quarry-flash
- q: What share of the hydrogen's mass turns into energy in fusion?
  a: About 0.71%, or 7 kilograms in every 1,000.
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/flash/what-share-of-the-hydrogen-s-mass
- q: What balances gravity inside the Sun?
  a: The pressure of the gas, which is higher below each layer than above it.
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/flash/what-balances-gravity-inside-the-sun
- q: Why can neutrinos tell us about the Sun's core?
  a: They hardly touch anything, so they come straight out from where fusion makes them.
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/flash/why-can-neutrinos-tell-us-about
- q: How long is the sunspot cycle, and how long until the magnetic poles are back where they began?
  a: About 11 years, and about 22 years.
  id: astronomy/solar-system-and-stars/the-sun-and-nuclear-fusion/flash/how-long-is-the-sunspot-cycle
```
