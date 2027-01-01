---
id: "221f9c01-fd0d-53fc-99fe-912830e9e52f"
slug: ocean-floor-and-marine-geology
title: Ocean floor and marine geology
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Ocean floor and marine geology

## In plain words

Drain the Atlantic in your mind and walk east from New Jersey. First comes a wide, gentle plain. Then a long slope leads down to a floor so flat that you would call it level. Far out, a chain of mountains rises, and beyond it the same things come again in reverse order. Nobody walked it to find this out. Ships sent sound to the bottom and timed the echo, as you can time a shout in a canyon. Mapping the depth of the sea floor is called **bathymetry**. The shapes on the map tell you which parts of the floor are young, where plates meet, and what has been settling out of the water.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Sea floor height in km, by age
    data:
      values:
      - age: 0
        km: -2.5
      - age: 1
        km: -2.85
      - age: 4
        km: -3.2
      - age: 9
        km: -3.55
      - age: 16
        km: -3.9
      - age: 25
        km: -4.25
      - age: 36
        km: -4.6
      - age: 49
        km: -4.95
      - age: 64
        km: -5.3
    mark: line
    encoding:
      x:
        field: age
        type: quantitative
        title: Age in millions of years
      "y":
        field: km
        type: quantitative
        title: Height (km)
        scale:
          domain:
          - -6
          - 0
caption: Sea level is 0. The floor starts 2.5 km down at the ridge and sinks to 5.3 km by 64 million years, fast at first and then slowly.
```

![Sea floor height in km, by age. Height (km) by Age in millions of years. From −2.5 at 0 down to −5.3 at 64.](./assets/diagrams/ocean-floor-and-marine-geology-picture-1.svg)

## Why it works

Hot rock takes up more room than cold rock, so the hot plate at a ridge stands high. As it moves away it loses heat to the sea and shrinks. The cooling works its way down from the top. It is fast at first, because the hot rock is close to the surface, and slower later, because the heat has farther to travel. Heat that has to pass through a growing cold layer gives a square root: to double the amount of sinking you need four times the age. After about 70 million years it sinks less than that, because the plate is close to its full thickness.

## The rule

Depth from an echo: d = [[v · t|2]], where t is the time down and back and v ≈ 1,500 m/s in sea water. Depth from age: d ≈ 2,500 + 350√{t} meters, where t is the age of the floor in millions of years, for floor up to about 70 million years old, away from trenches, large volcanoes and thick mud.

## How to do it

1. For an echo, halve the time first. Then multiply by 1,500 m/s.
2. For a depth from age, take the square root of the age in millions of years, multiply by 350 and add 2,500 m.
3. Tell the margins apart by the plate boundary. A trench at the foot of the slope means an active margin. A wide shelf and a gentle rise point to a passive one.
4. To predict the sediment, ask in order: is land near, do many limy shells fall on a floor above the compensation depth, and is the water above full of silica-shelled life?

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/example
title: One floor, two ways to its depth
q: A ship's sound pulse comes back after 5.6 s. The sea floor below is 25 million years old. Find its depth from the echo. Then find the depth that its age predicts. How close are they?
steps:
- do: One way takes 5.6 ÷ 2 = 2.8 s.
  because: The pulse went down and came back.
- do: 'From the echo: 1,500 · 2.8 = 4,200 m.'
  because: Distance is speed times time.
- do: 'From the age: 2,500 + 350√{25} = 2,500 + 350 · 5 = 4,250 m.'
  because: √{25} = 5, and a new floor starts at 2,500 m.
- do: "4,250 − 4,200 = 50 m, and [[50|4,200]] ≈ 1.2%."
  because: The difference divided by the measured depth says how close they are.
a: "4,200 m from the echo\n4,250 m from the age\nThey agree to about 1%"
check: "4,200 m down and back is 8,400 m, and 8,400 ÷ 1,500 = 5.6 s. For the age, (4,250 − 2,500) ÷ 350 = 5 and 5² = 25."
```

## The trap

Forgetting that the echo time covers two trips. If you multiply 5.6 s by 1,500 m/s you get 8,400 m, twice the true depth. Halve the time before you do anything else.

## Other ways to see it

```quarry-ways
- label: As a timed echo
  text: You shout across a canyon and hear the echo 2 seconds later. The sound needed 1 second to get there and 1 second to come back, so the far wall is 1 second away. A ship does the same thing straight down. In sea water sound covers about 1,500 m each second, so an echo after 2 seconds means a depth of 1,500 m, not 3,000 m.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Echo time
        - "2 s"
      - - Way down
        - "2 ÷ 2 = 1 s"
      - - Depth
        - "1,500 m"
    caption: Halve the echo time, then multiply by the speed of sound, 1,500 m/s.
- label: As a cake that sinks when it cools
  text: A cake stands tall as it leaves the oven and sinks as it cools. New sea floor behaves in a similar way. The plate at a ridge is hot and swollen, and its top stands about 2.5 km below the waves. As it moves away it loses heat, shrinks and grows heavier for its size, and its top settles lower. After 25 million years the floor is more than 4 km down. Age, not distance from land, sets the depth of most of the deep floor.
```

## Ways to say and write it

```quarry-forms
words: depth is half of the speed of sound times the echo time
sentence: An echo that takes 4 seconds in sea water has gone 6,000 m down and back, so the bottom is 3,000 m away.
math:
- d = [[v · t|2]]
- d ≈ 2,500 + 350√{t}, with t in millions of years
analogy: A round trip by train takes 4 hours, so the other town is 2 hours away.
```

## Strategy

```quarry-strategy
title: Predicting the sediment at a place
steps:
- Find the distance to land, the depth of the floor, and how much life the water above holds.
- Ask the questions in order.
- The first yes names the sediment that most likely dominates.
flow:
- ask: Is a continent close, with rivers that bring sand and mud?
  "yes": Sand and mud from the land.
  "no": Go on.
- ask: Do many limy shells fall, on a floor above the carbonate compensation depth?
  "yes": Limy ooze.
  "no": Few limy shells are left. Go on.
- ask: Is the water above full of silica-shelled life?
  "yes": Silica ooze.
  "no": Fine brown clay.
```

## Going further

```quarry-parts
- title: 'Margins: where a continent ends'
  plain: 'Where a continent and the sea floor beside it belong to the same plate, its edge is a **passive margin**. The east coast of the United States is one. Where the edge of a continent is also a plate boundary, it is an **active margin**. The coast of Chile is one: a narrow shelf, and then a plunge into a trench.'
  facts:
  - 'Continental shelf: the drowned edge of the continent, mostly less than about 200 m deep, and wide on a passive margin.'
  - 'Continental slope: the way down to the deep floor, cut by canyons as large as those on land.'
  - 'Continental rise: a gentle apron of sediment at the foot of a passive margin. Much of it came down in **turbidity currents**, underwater avalanches of muddy water.'
  - 'Trench: the mark of a subduction zone. The deepest known point of the sea, the Challenger Deep in the Mariana Trench, is about 10,935 m down.'
  visual:
    kind: mermaid
    params:
      title: Down a passive margin
      source: |-
        flowchart TD
          A[Shelf] --> B[Slope]
          B --> C[Rise]
          C --> D[Abyssal plain]
    caption: From the coast to the deep floor of a passive margin. No trench lies on the way.
- title: Plains, ridges and drowned volcanoes
  plain: An **abyssal plain** is a very flat stretch of deep sea floor. The lava under it is rough, and fine mud has filled the hollows and buried the hills. Toward a ridge the mud thins out, because the floor there is too young to have gathered much.
  facts:
  - The ridges form one connected chain about 65,000 km long, the longest mountain range on Earth.
  - 'A **seamount** is a single mountain that stands under the sea, nearly always a volcano. One with a flat top is a guyot: waves cut it flat when it stood at the surface, and then it sank with its cooling plate.'
  - Almost all of the sea floor is less than 200 million years old, because older floor has gone back down at trenches. Parts of the continents are twenty times older.
- title: Hot springs on the sea floor
  plain: Near a ridge, sea water sinks into cracks, meets hot rock and rises again. The place where it comes out is a **hydrothermal vent**. At the hottest vents the water is above 350 °C, and at that depth the pressure usually keeps it from boiling. It carries metals and sulfur dissolved from the rock. When it meets sea water near 2 °C, grains of metal sulfide form at once and build chimneys that seem to smoke. Cooler vents build paler chimneys, or none.
  facts:
  - The dark ones are called black smokers. Ores of copper and zinc form in this way.
  - Microbes at the vents make food with energy from chemicals in the water instead of sunlight, and whole communities of animals live on them.
- title: What settles on the bottom
  plain: Sediment reaches the sea floor in three main ways. Rivers, wind and ice bring grains of land. Shells of tiny drifting creatures rain down and make a soft mud called **ooze**. And some minerals grow out of the sea water itself, such as lumps rich in manganese.
  facts:
  - Limy ooze, made of calcium carbonate shells, gathers only above the **carbonate compensation depth**, about 4 to 5 km down in most of today's ocean. Deeper, the shells dissolve at least as fast as they arrive, so none pile up.
  - Silica ooze gathers where tiny life in the water above builds many silica shells. They dissolve slowly at every depth, so only a heavy rain of them builds up.
  - Under water with little life in it and below the compensation depth, fine brown clay makes up most of what is left. It gathers at about a millimeter in a thousand years, or less.
```

## Common mistakes

```quarry-counter
- wrong: The coast of New Jersey must have a trench beside it, because an ocean plate meets a continent there.
  why: The continent and the sea floor beside it belong to one plate, the North American Plate. Nothing sinks there.
  right: A trench needs a plate boundary where one plate goes under another. New Jersey is a passive margin.
- wrong: Abyssal plains are flat because the lava spread out flat.
  why: Lava on the sea floor makes rough, broken hills, and you can see them near the ridges.
  right: The plains are flat because mud has buried the hills.
```

## Tips

- At 1,500 m/s, each second of echo time is worth 750 m of depth.
- Young floor is shallow, old floor is deep, and a trench is deeper than either.
- Think of limy ooze as snow on mountains: it covers the high ground of the ridges and is missing from the lowest floor.

## Reminders

```quarry-remind
- skill: Earth's interior and plate motion
  text: Seafloor spreading makes new floor at the ridges, and subduction takes old floor back into the mantle at the trenches.
- skill: Square roots
  text: √{49} = 7 because 7 · 7 = 49.
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/ladder/rung-1-one-echo
  title: 'Rung 1: one echo'
  q: An echo returns from an abyssal plain after 8.0 s. How deep is the plain?
  steps:
  - do: 'One way: 8.0 ÷ 2 = 4.0 s.'
    because: The time covers the trip down and the trip back.
  - do: "1,500 · 4.0 = 6,000 m."
    because: Speed times time for one way.
  a: "6,000 m"
  check: "12,000 m ÷ 1,500 m/s = 8.0 s."
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/ladder/rung-2-backward-from-the-depth
  title: 'Rung 2: backward from the depth'
  q: Take the Challenger Deep as 10,935 m down. How long does a sound pulse take to reach it and return, at 1,500 m/s?
  steps:
  - do: 'Distance traveled: 2 · 10,935 = 21,870 m.'
    because: Down and back.
  - do: "21,870 ÷ 1,500 = 14.58 s."
    because: Time is distance divided by speed.
  a: About 14.6 s
  check: "1,500 · 14.58 ÷ 2 = 10,935 m. The true time is a little shorter, because sound speeds up slightly in the great pressure of a trench."
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/ladder/rung-3-sinking-with-age
  title: 'Rung 3: sinking with age'
  q: Predict the depth of sea floor that is 16 million years old and of floor that is 64 million years old. The second is four times as old. Has it sunk four times as far below the ridge?
  steps:
  - do: 'At 16: 2,500 + 350 · 4 = 3,900 m, which is 1,400 m below the ridge.'
    because: √{16} = 4.
  - do: 'At 64: 2,500 + 350 · 8 = 5,300 m, which is 2,800 m below the ridge.'
    because: √{64} = 8.
  - do: "2,800 ÷ 1,400 = 2."
    because: The square root of 4 is 2, so four times the age gives twice the sinking.
  a: "3,900 m and 5,300 m\nIt has sunk twice as far, not four times"
  check: "5,300 − 3,900 = 1,400 m, the same as the first 1,400 m, but it took three times as long: 48 million years against 16."
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/ladder/rung-4-a-mud-that-changes
  title: 'Rung 4: a mud that changes'
  q: In one part of the ocean, far from land, many limy shells and few silica shells fall, and the carbonate compensation depth stays at 4,500 m. At what age does the floor sink through it? What layers would you find on floor 60 million years old, if nothing was washed away, and what was buried did not dissolve?
  steps:
  - do: Set 2,500 + 350√{t} = 4,500, so 350√{t} = 2,000 and √{t} ≈ 5.71.
    because: The floor crosses the line when its depth equals the compensation depth.
  - do: t ≈ (2,000 ÷ 350)² ≈ 32.7 million years.
    because: Squaring undoes the square root.
  - do: For its first 33 million years the floor gathers limy ooze. After that it gathers mostly brown clay.
    because: Above the line the shells survive; below it they dissolve and the clay is left.
  a: |-
    At about 33 million years
    From the bottom up: lava, limy ooze, brown clay
  check: "2,500 + 350√{32.7} ≈ 4,501 m, close to 4,500. New layers land on top, so the older ooze lies under the clay."
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/flash/an-echo-takes-6-seconds-how
  q: An echo takes 6 seconds. How deep is the sea?
  a: "4,500 m: 3 s one way at 1,500 m/s."
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/flash/passive-margin
  q: passive margin
  a: The edge of a continent that belongs to the same plate as the sea floor beside it.
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/flash/active-margin
  q: active margin
  a: The edge of a continent that is also a plate boundary.
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/flash/seamount
  q: seamount
  a: A single mountain that stands under the sea, nearly always a volcano.
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/flash/ooze
  q: ooze
  a: A soft mud on the sea floor made of the shells of tiny drifting creatures.
- id: geology/plate-tectonics-and-earth-materials/ocean-floor-and-marine-geology/flash/why-is-almost-no-sea-floor
  q: Why is almost no sea floor older than 200 million years?
  a: Older floor has gone back down at trenches.
```
