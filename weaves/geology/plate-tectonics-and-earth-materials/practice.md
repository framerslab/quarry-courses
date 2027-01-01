---
id: a1cea9ce-6314-5fee-a24e-90e4e63327a9
slug: practice
title: 'Plate tectonics and Earth materials: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Plate tectonics and Earth materials: practice

## Worked examples

```quarry-examples
- id: geology/plate-tectonics-and-earth-materials/example/a-plate-over-a-hot-spot
  title: A plate over a hot spot
  q: A quiet volcanic island lies 285 km northwest of an active hot spot that has stayed in place. Its lava is 3.0 million years old. How fast has the plate moved, in cm/yr, and in which direction?
  steps:
  - do: "285 ÷ 3.0 = 95 km/Myr."
    because: The island formed over the hot spot and has been carried 285 km in 3.0 million years.
  - do: "95 ÷ 10 = 9.5 cm/yr."
    because: "1 cm/yr is 10 km/Myr."
  - do: 'Direction: northwest.'
    because: The plate carries old islands away from the hot spot, so it moves toward the older end of the chain.
  a: "9.5 cm/yr toward the northwest"
  check: "95 km/Myr · 3.0 Myr = 285 km. The speed is between 1 and 15 cm/yr, where real plates lie."
- id: geology/plate-tectonics-and-earth-materials/example/from-an-echo-to-a-mud
  title: From an echo to a mud
  q: Far from land, out of reach of its sand and mud, under water with little life in it, an echo returns after 7.2 s. The carbonate compensation depth there is 4,600 m. How deep is the floor, and what most likely covers it? Take 1,500 m/s for sound in sea water.
  steps:
  - do: One way takes 7.2 ÷ 2 = 3.6 s, so the depth is 1,500 · 3.6 = 5,400 m.
    because: The sound goes down and back at about 1,500 m/s.
  - do: "5,400 m is deeper than 4,600 m: no limy ooze."
    because: Below the compensation depth limy shells dissolve at least as fast as they arrive.
  - do: Little life above means few silica shells, and far from land there is no sand or river mud. Fine brown clay is left.
    because: Clay is what remains when nothing else arrives in quantity.
  a: "5,400 m deep, most likely covered with fine brown clay"
  check: "2 · 5,400 ÷ 1,500 = 7.2 s. And 5,400 − 4,600 = 800 m: the floor lies 800 m below the compensation depth, so limy ooze does not pile up."
- id: geology/plate-tectonics-and-earth-materials/example/the-life-of-a-white-stone
  title: The life of a white stone
  q: A white stone from a belt of metamorphic rocks scratches glass, does not fizz in dilute acid and shows no layers. Under a lens its glassy grains fit together with no gaps. A break runs straight through them in smooth curves and shows no flat planes. Name the rock, and tell its history back to a granite.
  steps:
  - do: 'It scratches glass, does not fizz and breaks in curves: quartz.'
    because: Quartz has hardness 7 and no cleavage. Feldspar would break along flat planes, and calcite would be scratched by glass and would fizz.
  - do: 'Regrown grains that fit together with no gaps, broken straight through: quartzite.'
    because: In most sandstones the break runs around the grains, through the weaker cement. A sandstone with very strong cement can break through them too, so the regrown grains and the metamorphic belt count as well.
  - do: Its protolith was a quartz sandstone.
    because: Quartzite is sandstone changed by heat and pressure.
  - do: The sand came from a rock with quartz in it, such as granite.
    because: Weathering turns the feldspar of granite into clay and leaves the quartz grains, and rivers sort them out.
  a: 'Quartzite. The path was: granite, weathering, quartz sand, burial and cementation to sandstone, then heat and pressure.'
  check: Test each sign against quartzite. Quartz scratches glass, does not fizz and breaks in curves. Grains that regrew under heat and pressure leave no gaps. A metamorphic belt is where sandstone gets that heat and pressure.
- id: geology/plate-tectonics-and-earth-materials/example/how-deep-has-this-rock-been
  title: How deep has this rock been?
  q: The minerals of a schist show that it formed at 480 °C and 0.50 GPa. The rock above it had an average density of 2,750 kg/m³, the surface was at 15 °C, and the temperature rose evenly with depth. How deep was it, how fast did the temperature rise with depth, and what setting fits? Use g = 9.8 m/s².
  steps:
  - do: P = ρ · g · z, so z = [[P|ρ · g]] = [[5.0 × 10^{8}|2,750 · 9.8]] = [[500,000,000|26,950]] ≈ 18,600 m.
    because: "0.50 GPa is 5.0 × 10^{8} Pa. Dividing both sides by ρ · g leaves the depth."
  - do: "18,600 m = 18.6 km."
    because: The gradient is measured in °C for each kilometer.
  - do: G = [[480 − 15|18.6]] = [[465|18.6]] = 25 °C/km.
    because: T = T_{0} + G · z, solved for G.
  - do: 'An ordinary rate of heating with depth, in a foliated rock: most likely a mountain belt.'
    because: A cold slab would give about 10 °C/km or less, and the rock beside magma far more than 25.
  a: 'About 18.6 km deep, at 25 °C/km: most likely regional metamorphism in a mountain belt'
  check: 'Forward again: 2,750 · 9.8 · 18,600 ≈ 5.01 × 10^{8} Pa and 15 + 25 · 18.6 = 480 °C.'
```

## Traps

```quarry-traps
- Treating the lithosphere as another name for the crust. It takes in the stiff top of the mantle too.
- Forgetting to halve an echo time, which doubles the depth.
- Doubling the speed of one side of a ridge when the two sides do not match. Add the two sides.
- Naming a mineral by its color before you test hardness, cleavage and streak.
- Calling a dark rock mafic without looking further. Obsidian is black and felsic.
- Putting kilometers into P = ρ · g · z. The depth has to be in meters, or the pressure comes out a thousand times too small.
- Saying that metamorphic rock melted. If it had, it would be igneous.
```

## Quick checks

```quarry-quick
- id: geology/plate-tectonics-and-earth-materials/quick/a-rock-is-1-9-billion
  q: A rock is 1.9 billion years old. In which eon did it form?
  a: The Proterozoic, which runs from 2.5 to 0.539 billion years ago.
- id: geology/plate-tectonics-and-earth-materials/quick/earthquakes-get-deeper-toward-the-east
  q: Earthquakes get deeper toward the east under a coast lined with volcanoes. Which kind of boundary is it?
  a: 'Convergent: a subduction zone, with the slab going down toward the east.'
- id: geology/plate-tectonics-and-earth-materials/quick/predict-the-depth-of-sea-floor
  q: Predict the depth of sea floor that is 36 million years old. Use d ≈ 2,500 + 350√{t} meters, with t in millions of years.
  a: "2,500 + 350 · 6 = 4,600 m, because √{36} = 6."
- id: geology/plate-tectonics-and-earth-materials/quick/is-window-glass-a-mineral
  q: Is window glass a mineral?
  a: No. It is made by people, and its atoms lie in no orderly pattern.
- id: geology/plate-tectonics-and-earth-materials/quick/a-rock-has-visible-crystals-and
  q: An igneous rock has visible crystals all through it and 60% silica. Is it most likely granite, diorite or gabbro?
  a: 'Diorite: intrusive, and 60% lies in the intermediate range, 52% to 63%.'
- id: geology/plate-tectonics-and-earth-materials/quick/one-gravel-has-sharp-pieces-and
  q: One gravel has sharp pieces and another has round ones. What is each called once it is rock, and which one hints at a longer trip?
  a: Sharp pieces make a breccia and round pieces a conglomerate. Round pieces hint at a longer trip, though a stream or waves can also round them close by.
- id: geology/plate-tectonics-and-earth-materials/quick/what-pressure-lies-at-10-km
  q: What pressure lies at 10 km under rock of density 2,700 kg/m³? Use g = 9.8 m/s².
  a: "2,700 · 9.8 · 10,000 ≈ 2.65 × 10^{8} Pa ≈ 0.26 GPa."
- id: geology/plate-tectonics-and-earth-materials/quick/a-schist-and-a-marble-come
  q: A schist and a marble without layers come from the same mountain belt. Why is most likely only the schist foliated?
  a: The schist has flat mica grains that line up under the squeeze. The calcite grains of the marble are blocky and seldom show layers.
```
