---
id: c06916f4-7bc5-56f0-bb5e-65c777d3511e
slug: big-bang-cmb-and-dark-energy
title: Big Bang, CMB, and dark energy
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Big Bang, CMB, and dark energy

## In plain words

Run the expansion backward and everything crowds together, denser and hotter the further back you go. The **Big Bang** is that hot, dense beginning, 13.8 billion years ago. It happened everywhere at once, not at one spot. Two leftovers tell us so. One is light. The young universe was a glowing fog. When the fog cleared, after about 380,000 years, its glow was set free. It reaches us from every direction as faint microwaves, the **cosmic microwave background**, or CMB. The other is helium, made in the first minutes, about a quarter of all ordinary matter. A later surprise is that the expansion is speeding up. The unknown cause is called **dark energy**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Percent of energy today
    data:
      values:
      - P: "68%"
        H: 68
        Name: Dark energy
      - P: "27%"
        H: 27
        Name: Dark matter
      - P: "5%"
        H: 5
        Name: Ordinary matter
    layer:
    - mark: bar
      encoding:
        x:
          field: P
          type: nominal
          sort: null
          title: Share
        "y":
          field: H
          type: quantitative
          title: Percent
          scale:
            domain:
            - 0
            - 80
    - mark: text
      encoding:
        x:
          field: P
          type: nominal
        "y":
          field: H
          type: quantitative
        text:
          field: Name
          type: nominal
caption: Dark energy 68 percent, dark matter 27 percent, ordinary matter 5 percent. Every star, planet and person is in the smallest bar.
```

![Percent of energy today. Percent by Share. 68 at 68%, 27 at 27% and 5 at 5%. Marked: Dark energy, Dark matter and Ordinary matter.](./assets/diagrams/big-bang-cmb-and-dark-energy-picture-1.svg)

## Why it works

Hot gas makes a fog because its electrons are loose, and loose electrons scatter light in all directions. As space stretched, the gas cooled. At about 3,000 K the electrons settled into atoms, which let light through, and the fog cleared everywhere. The light has been stretched about 1,100 times since then, so a glow of near-infrared and visible light arrives as microwaves. The helium fits as well. For a few minutes the whole universe was hot enough for fusion. Then it thinned and cooled before heavier elements could build up.

## The rule

At redshift z the background light had the temperature T = 2.725 K × (1 + z). At the start of nucleosynthesis there was about 1 neutron for every 7 protons, and nearly all the neutrons ended up in helium, which makes about 25 percent of ordinary matter helium by mass. Counting mass as energy, the universe today is, in the standard model called Lambda-CDM, about 68 percent dark energy, 27 percent dark matter and 5 percent ordinary matter. At redshift z matter was (1 + z)³ times as dense as it is now, while dark energy is taken to have been the same.

## How to do it

1. Place an event by its redshift. A larger z is earlier, hotter and denser.
2. For the temperature then, multiply 2.725 K by 1 + z. For distances then, divide today's by 1 + z.
3. For the wavelength where the glow is brightest, use Wien's law: 2.898 × 10⁶ nm·K divided by the temperature.
4. To compare matter with dark energy at redshift z, multiply matter's share today, 0.315, by (1 + z)³, and keep dark energy at 0.685. Light and neutrinos are left out. That is safe for z below about 30. Much earlier they count as well.

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/example
title: The glow when the fog cleared
q: The fog cleared at z = 1,090. How hot was the glow, and at what wavelength was it brightest? At what wavelength is it brightest today? Wien's law gives the peak as 2.898 × 10⁶ nm·K divided by the temperature.
steps:
- do: T = 2.725 K × 1,091 ≈ 2,973 K.
  because: The temperature then is today's times 1 + z.
- do: '[[2.898 × 10⁶|2,973]] ≈ 975 nm.'
  because: Wien's law. This is near infrared, a little beyond red.
- do: "975 nm × 1,091 ≈ 1.06 × 10⁶ nm = 1.06 mm."
  because: Every wave has been stretched by 1 + z since then.
a: About 2,970 K with a peak near 975 nm. Today the peak is near 1.06 mm, in the microwaves.
check: 'Straight from today''s temperature: [[2.898 × 10⁶|2.725]] ≈ 1.06 × 10⁶ nm. And 2,973 K × 975 nm ≈ 2.90 × 10⁶ nm·K, with [[2,973|2.725]] ≈ 1,091.'
```

## The trap

Picturing the Big Bang as a bomb that went off at one point in empty space. There was no space outside for it to go off in. All of space was hot and dense, the place where you are now included. That is why the background light comes from every direction.

## Other ways to see it

```quarry-ways
- label: As a timeline
  text: A great deal happened early. The first helium formed within minutes. The fog cleared after 380,000 years. The first stars lit up after something like 200 million years, and galaxies grew from there. The making of the first nuclei has its own name, **Big Bang nucleosynthesis**.
  visual:
    kind: mermaid
    params:
      title: Years after the Big Bang
      source: |-
        timeline
          title Years after the Big Bang
          Minutes : Helium forms
          380,000 : Fog clears
          200 million : First stars
          13.8 billion : Today
    caption: Four moments, in years after the Big Bang. The first came within minutes, and the time of the first stars is an estimate. The gaps are not drawn to scale.
- label: By two puzzles about the start
  text: Once our own motion through space is allowed for, the background light has the same temperature on opposite sides of the sky to about 1 part in 100,000. Yet if the universe had always expanded in the ordinary way, those places would have been too far apart for light, or anything else, to pass between them before the fog cleared. Space is also flat to well within 1 percent, which means that the angles of a huge triangle add up to very nearly 180°. **Cosmic inflation** is an idea that answers both. A tiny patch, already at one temperature, grew enormously in a tiny fraction of a second. Its evenness was kept and its curves were stretched flat, as a small piece of a huge balloon looks flat. Its forecasts for the faint ripples in the CMB have held up, but nobody knows what drove it.
- label: By the speeding up
  text: Gravity should slow the expansion. In 1998 two teams used Type Ia supernovae to measure by how much. One of them found distant ones 10 to 15 percent farther away than they would be in a universe with little matter and no dark energy. The other team's supernovae said the same. The expansion had slowed for billions of years and then, about 6 billion years ago, begun to speed up. Dark energy acts as if empty space itself held a little energy. Matter thins out as space grows, but dark energy hardly does, so in time it wins. Some new maps of galaxies hint that it is changing slowly. More data will tell.
```

## Common mistakes

```quarry-counter
- wrong: Dark matter and dark energy are two names for one thing.
  why: They do opposite work. Dark matter gathers into halos and pulls things together. Dark energy is spread evenly and speeds up the expansion.
  right: They are two unknowns with separate evidence.
- wrong: The CMB is light from the first moment of the Big Bang.
  why: Before the fog cleared, light could not travel far without being scattered.
  right: The CMB set out about 380,000 years after the beginning. It is the oldest light there is to see.
- wrong: The Big Bang made all the elements.
  why: The universe cooled too fast for fusion to go on past the lightest few.
  right: It made hydrogen, helium and a trace of lithium. Nearly all the rest came later, most of it from stars, their explosions and the mergers of their remains.
```

## Tips

- Three supports of the Big Bang: the expansion, the helium and the background light.
- Temperature and 1 + z go together. Twice the 1 + z is twice the temperature.
- Dark matter pulls together. Dark energy drives apart.

## Reminders

```quarry-remind
- skill: 'Slope: output change divided by input change'
  text: The Hubble constant H_{0} is the linear slope of galaxy recession velocity versus distance.
- skill: Galaxies and dark matter
  text: Cepheids set the scale for Type Ia supernovae, and the distances of far supernovae showed that the expansion is speeding up.
- skill: The expanding universe
  text: "1 + z is the number of times the distances between far-apart galaxies have grown since the light left."
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/ladder/rung-1-count-the-helium
  title: 'Rung 1: count the helium'
  q: Take 100 neutrons and 700 protons. Every neutron ends up in helium, whose nucleus holds 2 neutrons and 2 protons. The protons left over are hydrogen. What percent of the mass is helium? Count each proton and each neutron as 1 unit of mass.
  steps:
  - do: "100 neutrons make 50 helium nuclei, which also take 100 protons."
    because: Each nucleus needs 2 neutrons and 2 protons.
  - do: Helium has 50 × 4 = 200 units, and all the matter has 100 + 700 = 800 units.
    because: Each helium nucleus holds 4 particles.
  - do: '[[200|800]] = 0.25, or 25 percent.'
    because: Divide the part by the whole.
  a: "25 percent"
  check: "700 − 100 = 600 protons are left as hydrogen, and [[600|800]] = 75 percent. Gas that has hardly been through stars is measured at 24.5 percent helium."
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/ladder/rung-2-the-universe-of-the-quasars
  title: 'Rung 2: the universe of the quasars'
  q: Many bright quasars are seen at z = 2. How warm was the background light around them, and how long were distances compared with today?
  steps:
  - do: T = 2.725 K × 3 ≈ 8.2 K.
    because: "1 + z = 3."
  - do: Distances were [[1|3]] of today's.
    because: Everything large has grown by 1 + z since then.
  a: "8.2 K, with distances one third of today's"
  check: '[[8.2|3]] ≈ 2.73 K, today''s temperature, and 3 × [[1|3]] = 1, today''s distances.'
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/ladder/rung-3-a-supernova-that-is-too-faint
  title: 'Rung 3: a supernova that is too faint'
  q: Astronomers work out a supernova's distance from how bright it looks. For one distant Type Ia supernova it comes out 12 percent greater than a model of the universe without dark energy expects. How bright does the supernova look, compared with what the model expects?
  steps:
  - do: The distance is 1.12 times the expected one.
    because: "12 percent more is a factor of 1.12."
  - do: '[[1|1.12²]] ≈ [[1|1.254]] ≈ 0.80.'
    because: 'This distance is the one that the brightness gives: light thins out with its square.'
  a: It looks 0.80 times as bright, or about 20 percent fainter than expected.
  check: √{[[1|0.80]]} = √{1.25} ≈ 1.12.
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/ladder/rung-4-when-dark-energy-took-over
  title: 'Rung 4: when the two were equal'
  q: Today matter has 0.315 of the energy and dark energy has 0.685. Compare the two at z = 0.30 and at z = 2. What share did matter have at z = 2? Take dark energy to stay the same as space grows.
  steps:
  - do: 'At z = 0.30: 0.315 × 1.30³ = 0.315 × 2.197 ≈ 0.692, against 0.685.'
    because: Matter was denser by (1 + z)³, because each of three directions was shorter by 1 + z.
  - do: 'At z = 2: 0.315 × 3³ = 0.315 × 27 = 8.505, against 0.685.'
    because: The same rule with 1 + z = 3.
  - do: '[[8.505|8.505 + 0.685]] ≈ 0.93.'
    because: A share is the part divided by the whole.
  a: At z = 0.30 the two were about equal. At z = 2 matter had about 93 percent. The speeding up began earlier than z = 0.30, when matter was down to twice the dark energy, near z = 0.63.
  check: They are equal when (1 + z)³ = [[0.685|0.315]] ≈ 2.17, and 1.296³ ≈ 2.18, so z is about 0.30. At z = 2 the two add up to 9.19, and 0.93 × 9.19 ≈ 8.5. Matter is twice the dark energy when (1 + z)³ ≈ 4.35, and 1.632³ ≈ 4.35.
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/flash/what-is-the-cosmic-microwave-background
  q: What is the cosmic microwave background?
  a: The glow of the hot young universe, set free after about 380,000 years and stretched into microwaves.
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/flash/why-is-about-a-quarter-of
  q: Why is about a quarter of ordinary matter helium?
  a: There was 1 neutron for every 7 protons, and nearly all the neutrons ended up in helium in the first minutes.
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/flash/what-showed-that-the-expansion-is
  q: What showed that the expansion is speeding up?
  a: Distant Type Ia supernovae turned out to be farther away than they would be without dark energy.
- id: astronomy/galaxies-and-cosmology/big-bang-cmb-and-dark-energy/flash/what-is-the-universe-made-of
  q: What is the universe made of today, in percent?
  a: About 68 percent dark energy, 27 percent dark matter and 5 percent ordinary matter.
```
