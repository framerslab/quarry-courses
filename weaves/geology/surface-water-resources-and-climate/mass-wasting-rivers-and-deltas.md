---
id: a1337688-9755-5960-887a-1e554508b1a3
slug: mass-wasting-rivers-and-deltas
title: Mass wasting, rivers, and deltas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Mass wasting, rivers, and deltas

## In plain words

Loose ground on a hillside is pulled down by its own weight and stays put only while friction, or something that glues its grains, holds it. When it lets go, rock and soil move down the slope with no river to carry them. That is **mass wasting**, and it can be a cliff fall in seconds or a creep of a few millimeters a year. At the foot of the slope a river takes over. It works like a conveyor belt: fast water picks up mud, sand and stones, and slowing water puts them down, as a rule big stones first and mud last. A river's flow is measured by its **discharge**, the volume of water passing a spot each second. Where the river meets a lake or the sea its current dies away, and the load piles up as a **delta**.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Hillside
    - gravity pulls
  - - Fast water
    - picks up load
  - - Slow water
    - drops load
  - - Delta
    - load piles up
caption: 'A grain''s trip: gravity brings it to the river, fast water carries it, and slow water puts it down.'
```

![A calculation drawn in stages](./assets/diagrams/mass-wasting-rivers-and-deltas-picture-1.svg)

## Why it works

Friction can hold back only a fixed share of the force that presses the soil into the slope. Water that fills the pores carries part of that pressing force itself, so the grains are pressed together less and friction falls. In a river, water cannot pile up or vanish while the level is steady. So where no stream joins or leaves, the same volume passes every cross-section each second, and where the channel is smaller the water must run faster. Take grains of much the same density and shape. Gravel rolls and hops along the bed, pushed by the drag of the water on the bed. When the water slows, that drag falls below what it takes to move gravel, so gravel stops first. Sand and mud ride higher while the swirling water lifts them as fast as they sink. Sand sinks faster than mud, so it settles next, and mud settles last.

## The rule

**Factor of safety**: F_{S} = [[resisting force|driving force]], both measured along the slope. The slope holds while F_{S} > 1 and fails when F_{S} < 1. For a wide slope of dry, loose grains that would slide in a sheet parallel to its surface, F_{S} = [[grade at the angle of repose|grade of the slope]], where the grade is rise ÷ run.
**Discharge**: Q = A · v, where A is the area of the water's cross-section, width times average depth, and v is the average speed. With steady flow and no water added or lost between two places, A_{1} · v_{1} = A_{2} · v_{2}.

## How to do it

1. For a slope, write down the driving force, which points down the slope, and the resisting force, which points up it. Divide resisting by driving.
2. For a river, multiply width by average depth to get the area in m², then by the average speed in m/s to get Q in m³/s.
3. Between two places on one river, with steady flow and no water gained or lost, set the two products A · v equal and solve for the missing number.
4. To name a deposit, ask where the water slowed: inside a bend, over its banks, at a canyon's mouth, or in a lake or the sea.

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/example
title: One wet week above a road
q: A block of soil above a road rests on a slope. Its weight pushes it down the slope with 600 kN and presses it into the slope with 800 kN. (A kilonewton, kN, is a unit of force.) Friction can hold back up to 0.90 of the pressing force, and nothing else holds the block. After a wet week the soil is 10% heavier, and water in the pores carries 280 kN of the pressing force. Find F_{S} before and after, and say what happens.
steps:
- do: 'Before: friction can resist 0.90 · 800 = 720 kN, so F_{S} = [[720|600]] = 1.2.'
  because: The factor of safety is the resisting force over the driving force, and 1.2 > 1 means the slope holds.
- do: 'After: the driving force is 1.10 · 600 = 660 kN, and the pressing force is 1.10 · 800 = 880 kN.'
  because: A block that is 10% heavier pushes 10% harder in both directions.
- do: The grains carry 880 − 280 = 600 kN, so friction can resist 0.90 · 600 = 540 kN.
  because: Friction grips only with the force that the grains carry, not the part the water carries.
- do: F_{S} = [[540|660]] ≈ 0.82.
  because: The same ratio with the new forces.
a: |-
  Before: F_{S} = 1.2, and the slope holds.
  After: F_{S} ≈ 0.82, and the block slides.
check: After the wet week the friction is 660 − 540 = 120 kN short of the push. With no water in the pores the friction would be 0.90 · 880 = 792 kN and F_{S} = 792 ÷ 660 = 1.2 again, so the water pressure is what fails the slope, not the added weight.
```

## The trap

Blaming a wet slope's failure on its added weight. Added weight raises the push and the grip together, so where friction alone holds the slope F_{S} would not change. There the failure comes from water in the pores, which carries part of the pressing force and leaves friction less to work with.

## Other ways to see it

```quarry-ways
- label: As a block on a ramp
  text: Picture one block of soil on a slope that drops 3 m for every 4 m across. Its weight points straight down. Split that weight into a part along the slope, which tries to slide the block, and a part into the slope, which presses the block against the ground so that friction can grip. The two parts make a triangle of the same shape as the slope, so they are in the ratio 3 to 4, the slope's rise to its run. A steeper slope has more push and less grip.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 0
        - -5
        - weight
      - - 0
        - 0
        - 2.4
        - -1.8
        - along
      - - 0
        - 0
        - -2.4
        - -3.2
        - into
      guides:
      - - -4
        - 3
        - 4
        - -3
      - - 2.4
        - -1.8
        - 0
        - -5
      - - -2.4
        - -3.2
        - 0
        - -5
      angle: []
    caption: On a slope of 3 down for 4 across, a weight of 5 splits into 3 along the slope and 4 into it.
- label: As a heap of dry sand
  text: Pour dry sand from a cup. The heap steepens, grains roll, and its side settles near one angle, the **angle of repose**. For dry, loose sand that is about 34°, a rise of about 0.67 m for every 1 m across. Pour more and the heap grows wider and taller, but its side gets no steeper.
  visual:
    kind: angle
    params:
      deg: 34
      label: "34°"
    caption: 'The steepest side a heap of dry, loose sand can keep: about 34°.'
- label: As a river bend
  text: On a bend the fastest water runs near the outside and wears the outer bank into a steep **cut bank**. The slow water on the inside drops sand, which builds a **point bar**. So the bend creeps sideways and tightens, until a flood cuts across its narrow neck and leaves the old loop behind as an **oxbow lake**.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Outer bank
        - worn away
      - - Inner bank
        - sand piles up
      - - Narrow neck
        - cut in a flood
      - - Old loop
        - an oxbow lake
    caption: Wear outside and sand inside move a bend until the river cuts it off.
```

## Ways to say and write it

```quarry-forms
words: Discharge is area times speed. A slope is safe while what holds it is more than what pulls it.
sentence: If the same river squeezes through half the area, its water runs twice as fast.
math:
- F_{S} = [[resisting force|driving force]]
- Q = w · d · v = A · v
- A_{1} · v_{1} = A_{2} · v_{2}
analogy: A river is a conveyor belt whose load falls off wherever the belt slows down.
```

## Strategy

```quarry-strategy
title: Naming a slope movement
steps:
- Ask how the material moved, not how much of it there was.
- 'Look at the shape left behind: a pile at a cliff''s foot, a step with a tilted block, a tongue of mixed mud and boulders, or leaning fence posts.'
flow:
- ask: Did pieces drop through the air from a cliff?
  "yes": It is a rockfall.
  "no": Go on.
- ask: Did it move as one piece over a surface beneath it?
  "yes": It is a slide. If the surface is curved like a spoon and the block tipped back, it is a slump.
  "no": Go on.
- ask: Did it run like a thick liquid?
  "yes": It is a flow, such as a mudflow or a debris flow.
  "no": If the ground shifted a little each year, it is creep.
```

## Going further

```quarry-parts
- title: Four ways a slope moves
  plain: Slope movements are named by how the material travels. The same hill can creep for a century and then slide in a minute.
  facts:
  - '**Fall**: blocks break from a cliff and drop through the air. They gather at its foot as a slope of broken rock.'
  - '**Slide**: rock or soil moves as one piece over a surface beneath it. When that surface is curved like a spoon, the block tips back as it moves and the slide is a **slump**.'
  - '**Flow**: soaked soil and rock run like wet concrete. A **debris flow** carries boulders down a canyon, and the fastest can pass 55 km an hour.'
  - '**Creep**: soil shifts a little at a time as it swells and shrinks with wetting and drying, or freezing and thawing. Fence posts and poles lean downhill.'
  visual:
    kind: value_rows
    params:
      headings:
      - Movement
      - How it moves
      - Speed
      rows:
      - - Fall
        - through the air
        - very fast
      - - Slide
        - as one piece
        - slow to fast
      - - Flow
        - like wet cement
        - often fast
      - - Creep
        - bit by bit
        - mm a year
      focus: []
    caption: Name the movement by how the material travels.
- title: What a river carries
  plain: A river's load rides in three ways. The faster the water, the bigger the grains it can move and the more it can carry in all.
  facts:
  - '**Dissolved load**: ions that weathering took from rock. You cannot see it, and slowing the water does not drop it.'
  - '**Suspended load**: mud and fine sand held up by swirling water. It gives a flooded river its brown color.'
  - '**Bed load**: sand and gravel that roll, slide or hop along the bottom.'
  visual:
    kind: value_rows
    params:
      headings:
      - Load
      - What it is
      - Where it rides
      rows:
      - - Dissolved
        - ions from rock
        - in the water
      - - Suspended
        - mud, fine sand
        - above the bed
      - - Bed load
        - sand, gravel
        - along the bed
      focus: []
    caption: Three loads, sorted by how they ride.
- title: How a river shapes its valley
  plain: 'A river cuts down toward its **base level**, the lowest level it can reach: the sea, or a lake on the way. Near the source the bed is steep, the river cuts mostly downward, and the valley is narrow and V-shaped. Farther down the bed is gentle, and the river swings from side to side in bends called **meanders**, widening its valley into a flat **floodplain**.'
  facts:
  - Gradient is the drop in height divided by the distance along the river. In the picture the first 20 km drop 600 m, a gradient of 0.03. The last 250 km drop 300 m, a gradient of 0.0012.
  - A meandering river has one winding channel. A **braided** river splits around many bars, which happens where the load is coarse and the banks are loose.
  - 'A dam makes a new base level: the river slows in the lake behind it and drops its sand and mud there.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Height of a made-up river bed (m)
        data:
          values:
          - km: 0
            m: 900
          - km: 10
            m: 480
          - km: 20
            m: 300
          - km: 50
            m: 150
          - km: 100
            m: 80
          - km: 180
            m: 30
          - km: 270
            m: 0
        mark: line
        encoding:
          x:
            field: km
            type: quantitative
            title: Distance from source (km)
          "y":
            field: m
            type: quantitative
            title: Height (m)
    caption: The bed drops 600 m in the first 20 km and 300 m in the last 250 km.
- title: Where a river drops its load
  plain: Most river deposits mark a place where the water slowed, or where more sediment came than the water could carry. Find what happened there and you can often name the deposit.
  facts:
  - 'Inside a bend: sand settles as a point bar.'
  - 'Over the banks in a flood: the shallow water slows at once. Sand settles beside the channel as a low ridge, a **natural levee**, and mud settles across the floodplain.'
  - 'At a canyon''s mouth: the stream leaves its steep, narrow bed, spreads out and thins, and drops gravel in a fan-shaped pile, an **alluvial fan**.'
  - 'In a lake or the sea: the current dies away. Sand settles near the mouth and mud farther out, and the delta grows if waves and tides do not carry the load away.'
  visual:
    kind: value_rows
    params:
      headings:
      - Water slows
      - It leaves
      rows:
      - - inside a bend
        - point bar
      - - over its banks
        - floodplain mud
      - - at canyon mouth
        - alluvial fan
      - - in sea or lake
        - delta
      focus: []
    caption: Four places a river slows and what it leaves there.
```

## Common mistakes

```quarry-counter
- wrong: A river slows down in a narrow gorge because the walls hold it back.
  why: The same volume must pass every second. If it moved slower through a smaller area, water would pile up without end above the gorge.
  right: 'Where the area is smaller, the average speed is higher: A_{1} · v_{1} = A_{2} · v_{2}.'
- wrong: Any water makes a slope weaker, so damp sand is weaker than dry sand.
  why: In damp sand thin films of water pull the grains together, which is why a sandcastle stands. When the pores fill, those films are gone, and water under pressure pushes the grains apart.
  right: A little water can strengthen sand. Water under pressure in full pores weakens it.
- wrong: A debris flow is a river flood with more mud.
  why: In a flood the water moves and drags grains along. In a debris flow the soaked rock and soil move as a mass, pulled by their own weight.
  right: A debris flow is mass wasting; a flood is a river's work.
```

## Tips

- Water slows, load drops: among grains of like density, big stones first, mud last.
- The cut bank is the one being cut: the outside of the bend.
- Check the units: m · m · m/s = m³/s.
- Roots, clay and natural cement add strength beyond friction, so real ground can stand steeper than loose sand.
- Bent tree trunks and leaning poles are a hint of creep.

## Reminders

```quarry-remind
- skill: Slope as rise over run
  text: 'Grade is rise ÷ run: 3 m up for 4 m across is 0.75.'
- skill: Weathering, soils, and sediments
  text: Weathering breaks bedrock into the loose rock, sand and clay that slopes shed and rivers carry.
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/ladder/rung-1-a-creek-fills-a-pond
  title: 'Rung 1: a creek fills a pond'
  q: A creek is 6 m wide and 0.5 m deep, and flows at 0.8 m/s. Find its discharge. How long would it take to fill an empty pond that holds 2,400 m³, if none leaks away?
  steps:
  - do: Q = 6 · 0.5 · 0.8 = 2.4 m³/s.
    because: Width times depth is the area, 3 m², and area times speed is the discharge.
  - do: Time = [[2,400|2.4]] = 1,000 s, about 17 minutes.
    because: Each second brings 2.4 m³, so divide the volume by the discharge.
  a: |-
    Q = 2.4 m³/s
    The pond fills in 1,000 s, about 17 minutes.
  check: "1,000 s · 2.4 m³/s = 2,400 m³."
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/ladder/rung-2-into-a-gorge
  title: 'Rung 2: into a gorge'
  q: Above a gorge a river is 28 m wide and 2 m deep, and flows at 1.5 m/s. In the gorge it is 7 m wide and 3 m deep. The flow is steady, and no water joins or leaves in between. How fast does it flow in the gorge?
  steps:
  - do: Q = 28 · 2 · 1.5 = 84 m³/s.
    because: The upstream numbers are all known, so find the discharge there.
  - do: Gorge area = 7 · 3 = 21 m².
    because: Area is width times depth.
  - do: v = [[84|21]] = 4 m/s.
    because: The same 84 m³ must pass every second through the smaller area.
  a: "4 m/s"
  check: The area shrinks from 56 to 21 m², by a factor of [[8|3]], and 1.5 · [[8|3]] = 4 m/s.
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/ladder/rung-3-how-steep-to-cut-the-sand
  title: 'Rung 3: how steep to cut the sand'
  q: A pit is dug in dry, loose sand, whose grade at the angle of repose is 0.67. One wall rises 1 m for every 2 m across. Another rises 3 m for every 4 m across. Any slide would be a sheet parallel to the wall. Does each wall hold? What is the steepest grade that keeps F_{S} at 1.25 or more?
  steps:
  - do: 'First wall: grade 1 ÷ 2 = 0.50, so F_{S} = [[0.67|0.50]] = 1.34.'
    because: For dry, loose grains F_{S} is the grade at repose over the grade of the slope. 1.34 > 1, so it holds.
  - do: 'Second wall: grade 3 ÷ 4 = 0.75, so F_{S} = [[0.67|0.75]] ≈ 0.89.'
    because: "0.89 < 1, so sand runs down until the wall is no steeper than 0.67."
  - do: 'For F_{S} = 1.25: grade = [[0.67|1.25]] = 0.536.'
    because: Solve 0.67 ÷ grade = 1.25 for the grade.
  a: |-
    The first wall holds, with F_{S} = 1.34.
    The second fails, with F_{S} ≈ 0.89.
    For F_{S} of at least 1.25 the grade can be at most 0.536.
  check: 'Multiply back: 0.50 · 1.34 = 0.67, 0.75 · 0.89 ≈ 0.67, and 0.536 · 1.25 = 0.67.'
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/ladder/rung-4-a-day-of-mud
  title: 'Rung 4: a day of mud'
  q: A brown river carries 0.5 kg of mud in every cubic meter of water and flows at 900 m³/s. How many metric tons of mud pass a bridge in one day?
  steps:
  - do: "900 · 0.5 = 450 kg of mud each second."
    because: Each of the 900 m³ that pass in a second holds 0.5 kg.
  - do: One day is 24 · 3,600 = 86,400 s.
    because: The rate is in seconds, so put the day in seconds too.
  - do: "450 · 86,400 = 38,880,000 kg = 38,880 metric tons."
    because: A metric ton is 1,000 kg.
  a: "38,880 metric tons"
  check: The water in a day is 900 · 86,400 = 77,760,000 m³, and half a kilogram in each is 38,880,000 kg.
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/ladder/rung-5-a-delta-moves-out
  title: 'Rung 5: a delta moves out'
  q: A river brings 4.5 million m³ of sediment a year to a lake, and all of it settles along a delta front 3 km wide where the water is 12 m deep. If the new ground fills the lake to its surface, how far does the front move out in a year? A dam then keeps back two thirds of the sediment. How far does it move now?
  steps:
  - do: The new ground is a block 3,000 m wide, 12 m tall and x meters long, so 3,000 · 12 · x = 4,500,000.
    because: Its volume equals the sediment delivered.
  - do: x = [[4,500,000|36,000]] = 125 m.
    because: Divide both sides by 3,000 · 12 = 36,000.
  - do: 'With the dam, one third arrives: 125 ÷ 3 ≈ 42 m.'
    because: The width and depth are unchanged, so the distance shrinks in the same ratio as the sediment.
  a: "125 m a year before the dam\nAbout 42 m a year after it"
  check: "36,000 · 125 = 4,500,000 m³, and 36,000 · 41.7 ≈ 1,500,000 m³, a third of it."
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/flash/a-slope-has-f-s-0-9
  q: A slope has F_{S} = 0.9. Does it hold?
  a: No. The driving force is larger than the resisting force, so it fails.
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/flash/a-channel-s-area-halves-and
  q: The flow is steady, no water joins or leaves, and a channel's area halves. What happens to the average speed?
  a: It doubles, because A · v stays the same.
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/flash/why-does-gravel-settle-before-mud
  q: Why does gravel stop before mud when a river slows?
  a: Gravel rolls along the bed, and slower water no longer pushes hard enough to move it. Mud stays up as long as the swirling water lifts it as fast as it sinks.
- id: geology/surface-water-resources-and-climate/mass-wasting-rivers-and-deltas/flash/what-is-the-difference-between-an
  q: What is the difference between an alluvial fan and a delta?
  a: A fan forms on land, where a steep canyon opens onto a flat floor. A delta forms in standing water, where the river enters a lake or the sea.
```
