---
id: "291e0aa1-b716-5ff8-bcc9-0e66499b26a3"
slug: earth-origin-history-and-geobiology
title: Earth's origin and geobiology
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Earth's origin and geobiology

## In plain words

Earth began as dust. About 4.54 billion years ago, grains circling the young Sun stuck together into lumps, the lumps collided and joined, and a planet grew. Growth by collision, lump joining lump, is called **accretion**. The blows, together with radioactive elements, made the young planet so hot that much of it melted. Then it sorted itself by density, how heavy a material is for its size, as a shaken jar of oil, water and sand does: iron sank to the middle and lighter rock stayed outside. That sorting is **planetary differentiation**. Ever since, rock, water, air and life have been changing one another. Microbes put oxygen into the air, animals grew shells, and a few times a disaster ended a large share of all species. The rocks keep the record.

## Picture

```quarry-visual
kind: mermaid
params:
  title: Five moments in Earth history
  source: |-
    timeline
      4.54 Ga : Earth forms
      3.5 Ga : Microbes
      2.4 Ga : Oxygen
      0.539 Ga : Many shells
      0.066 Ga : Impact
caption: 'Ga means billion years ago. The gaps are not to scale: nearly nine tenths of the time had passed before animals with shells became common.'
```

![Five moments in Earth history. 4.54 Ga: Earth forms. 3.5 Ga: Microbes. 2.4 Ga: Oxygen. 0.539 Ga: Many shells. 0.066 Ga: Impact.](./assets/diagrams/earth-origin-history-and-geobiology-picture-1.svg)

## Why it works

Gravity can sort a planet by density if two more things are there: material that can flow, and a difference in density. Heat gave the first. Molten iron is more than twice as dense as molten rock, so gravity pulled drops of it down through the melt, and most of it never came back up. The falling iron released more heat, which kept the sorting going. Life left its mark later, and through chemistry. A gas made by microbes can change the sea, the air and the minerals of a whole planet if they make it for long enough. That is why the study of Earth and life together has its own name, **geobiology**.

## The rule

Average density is mass divided by volume: ρ = [[M|V]]. For Earth ρ ≈ 5.51 g/cm³, about twice the density of surface rock, so denser material lies deep inside. Earth's time is split into four eons, the Hadean, Archean, Proterozoic and Phanerozoic, with boundaries at 4.03, 2.5 and 0.539 billion years ago.

## How to do it

1. To learn what a planet holds, divide its mass by its volume and compare the answer with the density of its surface rock. A larger average means that deeper down there is squeezed rock, denser stuff, or both.
2. To place an event in its eon, write its age in billions of years and compare it with 4.03, 2.5 and 0.539.
3. To find a share of Earth's history, divide the length of time by 4.54 billion years.
4. To find the cause of a great change, look for what it left in the rock: iron bands for early oxygen, shells for the Cambrian, iridium and shocked quartz grains for an impact.

## Table

```quarry-table
head:
- Eon
- Billions of years ago
- What happened
rows:
- - Hadean
  - "4.54 to 4.03"
  - The planet grew and sorted itself. Almost no rock is left from this time.
- - Archean
  - "4.03 to 2.5"
  - Most of the oldest rocks that survive. By about 3.5 billion years ago there are clear signs of life, all of it microbes.
- - Proterozoic
  - "2.5 to 0.539"
  - Oxygen built up in the air. Cells with a nucleus appeared, and soft-bodied animals near the end.
- - Phanerozoic
  - "0.539 to today"
  - Shells, bones, forests, and the five great mass extinctions.
```

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/example
title: What Earth's weight says about its inside
q: Earth's mass is 5.972 × 10^{24} kg and its volume is 1.083 × 10^{21} m³. Find its average density in g/cm³. Rock of the crust has a density near 2.8 g/cm³. What does the comparison tell you?
steps:
- do: 'Divide the numbers, then the powers of ten: 5.972 ÷ 1.083 ≈ 5.514 and 10^{24} ÷ 10^{21} = 10³, so ρ ≈ 5.514 × 10³ kg/m³.'
  because: Density is mass over volume, and dividing powers of ten subtracts the exponents.
- do: 'Change the unit: 5.514 × 10³ kg/m³ = 5.514 g/cm³ ≈ 5.51 g/cm³.'
  because: "1 g/cm³ is the same as 1,000 kg/m³."
- do: 'Compare: 5.51 ÷ 2.8 ≈ 2.0.'
  because: If Earth were crust all the way down and nothing were squeezed, the ratio would be 1.
a: 'About 5.51 g/cm³, twice the density of the crust. Denser material lies deeper down: squeezed rock, and below it a metal core.'
check: 'Go backward: 5.514 × 10³ kg/m³ · 1.083 × 10^{21} m³ ≈ 5.972 × 10^{24} kg, the mass you started from.'
```

## The trap

Thinking that life and breathable air started together. The earliest microbes most likely made no oxygen. When some began to, iron and volcanic gases used it up first. Clear signs of life are more than a billion years older than the first air that kept its oxygen.

## Other ways to see it

```quarry-ways
- label: As a sorted jar
  text: Shake a jar of oil, water and sand, then leave it. The sand drops, the water lies above it and the oil floats on top. The young Earth did the same while much of it was molten. Iron, a dense and common metal, went to the center and took most of the nickel with it. That is the core. Heavy rock, rich in magnesium and iron, stayed around it as the mantle. Later the mantle melted a little here and there, and the lightest melt rose and froze into a thin skin, the crust.
  visual:
    kind: labeled_schematic
    params:
      template: earth_layers
      callouts:
      - x: 88
        "y": 96
        label: Crust
      - x: 112
        "y": 128
        label: Mantle
      - x: 177
        "y": 92
        label: Outer core
      - x: 157
        "y": 108
        label: Inner core
    caption: 'Earth cut in half: a thin crust, the mantle, and a two-part metal core. The crust is drawn far thicker than it is.'
- label: As one calendar year
  text: Squeeze 4.54 billion years into 365 days, so that one day stands for about 12.4 million years. Earth forms on January 1. Oxygen begins to build up in the air around June 22. Shelled animals spread on November 18. The dinosaurs, birds aside, die out on December 26. Our own species turns up in the last 35 minutes of December 31.
- label: As a weighing
  text: 'Two closed boxes have the same size, and one is twice as heavy. Box and contents together, it is twice as dense on average. That can come about in two ways: a denser stuff, or the same stuff packed tighter. Both are at work in Earth. The rock at the bottom of the mantle is squeezed by everything above it to about 5.6 g/cm³. Squeezed rock alone would still not bring the whole planet to its average of 5.51, because so much of the mantle and all of the crust are lighter than that. The core, at about 10 to 13 g/cm³, has to be a denser stuff, and metal fits.'
```

## Ways to say and write it

```quarry-forms
words: density is mass divided by volume
sentence: Earth's mass divided by Earth's volume comes to about 5.51 grams for each cubic centimeter.
math:
- ρ = [[M|V]]
- ρ_{Earth} = [[5.972 × 10^{24} kg|1.083 × 10^{21} m³]] ≈ 5.51 × 10³ kg/m³ = 5.51 g/cm³
analogy: A closed suitcase that weighs far more than clothes would has something heavy packed inside.
```

## Strategy

```quarry-strategy
title: Placing an event in its eon
steps:
- 'Write the age in billions of years: 252 million years is 0.252.'
- Start at the oldest boundary and ask the questions in order.
- Stop at the first yes.
flow:
- ask: Is it older than 4.03 billion years?
  "yes": Hadean.
  "no": Go on.
- ask: Is it older than 2.5 billion years?
  "yes": Archean.
  "no": Go on.
- ask: Is it older than 0.539 billion years?
  "yes": Proterozoic.
  "no": Phanerozoic.
```

## Going further

```quarry-parts
- title: Oxygen changes the air
  plain: For its first two billion years Earth's air held almost no free oxygen, the O_{2} you breathe. Microbes called cyanobacteria, which use sunlight to make food, give it off as waste. They had probably begun long before the air changed, but at first the gas did not last. It combined with iron dissolved in the sea and with gases from volcanoes. Once supply beat those losses, oxygen began to stay in the air. That change is the **Great Oxidation Event**.
  facts:
  - 'When: from about 2.4 billion years ago, spread over a few hundred million years.'
  - 'Evidence: **banded iron formations** are sea-floor rocks made of thin layers of iron oxide, a kind of rust, and silica, the material of quartz, in turn. Most of them formed before or around the event, while the sea held plenty of dissolved iron.'
  - 'Result: many new oxide minerals, an ozone layer that blocks much of the Sun''s ultraviolet light, and in the end air that animals can breathe.'
- title: Shells and skeletons arrive
  plain: 'The first animals in the rocks are soft-bodied shapes from the last stretch of the Proterozoic. Then, starting about 539 million years ago and within some 20 to 25 million years, most of the main animal groups show up. This burst is the **Cambrian explosion**. Many of the newcomers built hard parts from calcium minerals, and a hard skeleton does two jobs: it holds up and protects soft tissue, and it turns into a fossil far more often than flesh does.'
  facts:
  - 'Hard parts: shells of calcium carbonate in many groups, and calcium phosphate, the mineral that stiffens bone, in others.'
  - '**Coevolution** is two or more groups each changing in answer to the other. Hunters with better jaws and prey with better armor are an example.'
  - 'Effect on rock: shells raining onto the sea floor built up great beds of limestone.'
- title: Five great die-offs
  plain: A **mass extinction** is a time, short by a geologist's clock, in which a large share of all species dies out across the world. The last 539 million years hold five great ones. The largest, 252 million years ago, killed most species in the sea while lava flooded much of Siberia and the ocean grew warm and short of oxygen. The latest, 66 million years ago, goes with an asteroid about 10 km wide that struck what is now Mexico.
  facts:
  - 'Signs of the impact: a thin clay layer found around the world, rich in iridium, a metal that is rare in Earth''s crust and more common in asteroids, with grains of shocked quartz. Under a microscope such a grain is crossed by sets of very thin, flat, parallel sheets of glass, which only a shock as strong as an impact makes. Ordinary cracks do not count.'
  - 'Signs of the volcanoes: huge lava fields in Siberia with the same age as the die-off, 252 million years.'
  - 'Afterward: the groups that survive spread into the empty space, as mammals did after the dinosaurs.'
  visual:
    kind: mermaid
    params:
      title: Five great extinctions
      source: |-
        timeline
          443 Ma : Ordovician
          372 Ma : Devonian
          252 Ma : Permian
          201 Ma : Triassic
          66 Ma : Cretaceous
    caption: The five great extinctions, each with the period it struck or ended. Ma means million years ago. The Devonian one came in several pulses, and 372 Ma is one of them.
```

## Common mistakes

```quarry-counter
- wrong: An average of 5.51 g/cm³ proves that Earth's core is iron.
  why: Density alone says that something denser than surface rock lies deep inside. It does not name the metal.
  right: 'Iron is the best answer because separate clues agree on it: the speed of earthquake waves through the core, meteorites made of iron, and Earth''s magnetic field.'
- wrong: Animals have been around for most of Earth's history.
  why: Animal fossils begin only near the end of the Proterozoic, less than 0.6 billion years ago, out of 4.54.
  right: For more than four fifths of its history Earth had no animals, and most of its life was microbes.
```

## Tips

- Ga means billions of years ago and Ma means millions of years ago: 0.539 Ga = 539 Ma.
- For the order of the eons: Hungry Ants Prefer Pie, for Hadean, Archean, Proterozoic, Phanerozoic.
- An average density always lies between the lowest and the highest density inside. Use that to test an answer.

## Reminders

```quarry-remind
- skill: Density
  text: 'Density is mass divided by volume: 54 g in 20 cm³ is 2.7 g/cm³.'
- skill: Dividing powers of ten
  text: 'Subtract the exponents: 10^{24} ÷ 10^{21} = 10³.'
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/ladder/rung-1-name-the-eon
  title: 'Rung 1: name the eon'
  q: A lava flow is 3.2 billion years old. In which eon did it erupt?
  steps:
  - do: "3.2 is not more than 4.03, so it is not Hadean."
    because: The Hadean ends 4.03 billion years ago.
  - do: "3.2 is more than 2.5, so it is Archean."
    because: The Archean runs from 4.03 to 2.5 billion years ago.
  a: The Archean
  check: "3.2 lies between 2.5 and 4.03."
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/ladder/rung-2-a-share-of-all-time
  title: 'Rung 2: a share of all time'
  q: Take Earth's age as 4.54 billion years. What percentage of its history had passed before the Phanerozoic began 0.539 billion years ago?
  steps:
  - do: 'Time before it: 4.54 − 0.539 = 4.001 billion years.'
    because: Earth's whole age less the length of the last eon.
  - do: '[[4.001|4.54]] ≈ 0.881, which is 88.1%.'
    because: A share is the part divided by the whole.
  a: About 88.1%
  check: The Phanerozoic is [[0.539|4.54]] ≈ 11.9%, and 88.1% + 11.9% = 100%.
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/ladder/rung-3-weigh-the-moon
  title: 'Rung 3: weigh the Moon'
  q: The Moon's mass is 7.346 × 10^{22} kg and its volume is 2.197 × 10^{19} m³. Find its density in g/cm³. Suppose its rock is much like the rock at the top of Earth's mantle. Does it hold as large a share of metal as Earth?
  steps:
  - do: "7.346 ÷ 2.197 ≈ 3.344 and 10^{22} ÷ 10^{19} = 10³, so ρ ≈ 3.344 × 10³ kg/m³ = 3.344 g/cm³ ≈ 3.34 g/cm³."
    because: Mass over volume, then 1,000 kg/m³ = 1 g/cm³.
  - do: 'Compare with rock: the top of Earth''s mantle is about 3.3 g/cm³, nearly the same.'
    because: A body that is almost all rock has almost the density of rock.
  a: About 3.34 g/cm³. With rock like that, there is room for only a small metal core, a much smaller share than Earth's.
  check: "3.344 × 2.197 ≈ 7.347, which matches the mass within rounding."
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/ladder/rung-4-how-much-metal
  title: 'Rung 4: how much metal?'
  q: An imaginary planet averages 4.6 g/cm³. Its rock has a density of 4.0 g/cm³ and its metal core 10.0 g/cm³. What share f of its volume is metal?
  steps:
  - do: 'Write the average as the two shares added: 10.0 · f + 4.0 · (1 − f) = 4.6.'
    because: If f of the volume is metal, the rest, 1 − f, is rock, and each cubic centimeter brings its own mass.
  - do: 'Multiply out and collect: 4.0 + 6.0 · f = 4.6, so 6.0 · f = 0.6.'
    because: "10.0 · f − 4.0 · f = 6.0 · f."
  - do: f = 0.6 ÷ 6.0 = 0.10.
    because: Divide both sides by 6.0.
  a: "10% of the volume"
  check: "0.10 · 10.0 + 0.90 · 4.0 = 1.0 + 3.6 = 4.6 g/cm³."
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/geobiology
  q: geobiology
  a: The study of Earth and life together, and of how each has changed the other.
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/accretion
  q: accretion
  a: Growth by collision, lump joining lump
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/name-the-four-eons-oldest-first
  q: Name the four eons, oldest first.
  a: Hadean, Archean, Proterozoic, Phanerozoic.
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/banded-iron-formations
  q: banded iron formations
  a: Sea-floor rocks made of thin layers of iron oxide and silica in turn.
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/cambrian-explosion
  q: Cambrian explosion
  a: The burst, starting about 539 million years ago, in which most of the main animal groups show up in the rocks.
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/coevolution
  q: coevolution
  a: Two or more groups each changing in answer to the other.
- id: geology/plate-tectonics-and-earth-materials/earth-origin-history-and-geobiology/flash/which-two-signs-in-a-clay
  q: Which two signs in a clay layer point to an asteroid impact 66 million years ago?
  a: 'Iridium, and shocked quartz: grains crossed by sets of very thin, flat, parallel sheets of glass.'
```
