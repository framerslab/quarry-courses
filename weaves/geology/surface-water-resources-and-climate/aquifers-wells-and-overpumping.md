---
id: "90222d18-5713-537a-999b-e96f41bf0f2b"
slug: aquifers-wells-and-overpumping
title: Aquifers, wells, and overpumping
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Aquifers, wells, and overpumping

## In plain words

A pumped well works like a straw in a cup of crushed ice: the level drops most right at the straw. Around the well the water level sinks into a funnel, the **cone of depression**, and groundwater flows into it from every side. The funnel widens until the water it catches matches the water pumped out. Some of that water was on its way to springs and streams, so they shrink. If the pumps take more than the ground can ever catch, the level falls year after year and shallow wells run dry. A **confined aquifer** is an aquifer under a layer that blocks water and keeps it under pressure. Drill through that layer and the pressure pushes water up the hole. A well in which the water rises by itself above the top of its aquifer is an **artesian well**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Water level near a pumped well (m)
    data:
      values:
      - r: -300
        h: 30
      - r: -150
        h: 29.72
      - r: -80
        h: 29.47
      - r: -40
        h: 29.2
      - r: -20
        h: 28.92
      - r: -10
        h: 28.65
      - r: -5
        h: 28.37
      - r: 5
        h: 28.37
      - r: 10
        h: 28.65
      - r: 20
        h: 28.92
      - r: 40
        h: 29.2
      - r: 80
        h: 29.47
      - r: 150
        h: 29.72
      - r: 300
        h: 30
    mark: line
    encoding:
      x:
        field: r
        type: quantitative
        title: Position along a line through the well (m)
      "y":
        field: h
        type: quantitative
        title: Level (m)
        scale:
          domain:
          - 28
          - 30
caption: 'A cone of depression, worked out for a made-up well at 0: the level drops only 0.3 m at 150 m away but 1.6 m at 5 m.'
```

![Water level near a pumped well (m). Level (m) by Position along a line through the well (m). From 30 at −300 down to 28.37 at −5, level to 28.37 at 5 and up to 30 at 300.](./assets/diagrams/aquifers-wells-and-overpumping-picture-1.svg)

## Why it works

Water needs a drop in head to flow toward the well. Once the levels are steady, and if no water joins on the way, the same flow crosses every ring you draw around the well, and the rings get smaller closer in. By Darcy's law a smaller area needs a steeper gradient to pass the same flow, so the surface steepens toward the well and makes a funnel. When the water table falls, sand lets go of most of its water. Clay keeps nearly all of its water, held in gaps too fine to drain. Clay that does lose water, as the pressure falls, loses space with it: the ground above squeezes its flakes together.

## The rule

**Specific yield**, S_{y}, is the share of the ground's volume that drains out by its own weight when the water table falls. If the table falls by s over an area A, the ground gives up V = S_{y} · A · s.
The yearly budget: recharge − natural outflow − pumping = change in stored water.
Near a coast, where the water table stands h above the sea and the water is at rest, fresh water reaches about 40 · h below sea level.

## How to do it

1. Write the budget for a year, all in m³: what comes in, what leaves by itself, what is pumped.
2. If stored water is lost in an unconfined aquifer, divide the loss by S_{y} · A to get the yearly fall of the water table.
3. For an artesian well, compare the head in the aquifer with the height of the ground. Head above the ground: the well flows by itself.
4. Near the sea, multiply the height of the water table above sea level by 40 and compare the result with how far the well reaches below sea level.

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/example
title: A budget that does not balance
q: An unconfined aquifer lies under 60 km² of farmland, and its specific yield is 0.20. In a year, rain and leaking canals add 22 million m³, 4 million m³ leave through springs, and farms pump 30 million m³. How far does the water table fall in a year? How much could be pumped with no fall, if the springs keep their share?
steps:
- do: 'Change in storage: 22 − 4 − 30 = −12 million m³ a year.'
  because: In, minus what leaves by itself, minus what is pumped.
- do: 'Area: 60 km² = 60 million m².'
  because: "1 km² is 1 million m²."
- do: 'Fall: s = [[12|0.20 · 60]] = [[12|12]] = 1.0 m a year.'
  because: V = S_{y} · A · s, solved for s, with V and A both in millions.
- do: 'For no fall: pumping = 22 − 4 = 18 million m³ a year.'
  because: Set the change in storage to zero.
a: |-
  The water table falls about 1.0 m a year.
  18 million m³ a year could be pumped with no fall.
check: A fall of 1.0 m under 60 million m² drains 60 million m³ of ground, and 20% of that is 12 million m³ of water, the amount missing from the budget. With 18 million m³ pumped, 22 − 4 − 18 = 0.
```

## The trap

Thinking that pumping less than the recharge harms nothing. Before the well, that recharge was already going somewhere: it fed springs, streams and wetlands. Once the water levels settle, what the well takes comes out of their share, unless the lower level draws in new water.

## Other ways to see it

```quarry-ways
- label: As open and sealed boxes
  text: 'An **unconfined aquifer** is an open box of wet sand: its top is the water table, and pumping drains the gaps from the top down. A confined aquifer is a sealed box, full to its lid and under pressure. Pumping lowers the pressure long before any gap runs dry.'
  visual:
    kind: value_rows
    params:
      headings:
      - Compare
      - Unconfined
      - Confined
      rows:
      - - Its top
        - water table
        - blocking layer
      - - In a well
        - at water table
        - rises above it
      - - Pumping
        - drains the gaps
        - cuts pressure
      focus: []
    caption: The two kinds of aquifer, compared by their top, their wells and what pumping does first.
- label: As a yearly budget
  text: 'Add what comes in and take off what goes out. Suppose rain adds 5 units a year and springs and streams take 5: the level holds. Now pump 3 units. For a while they come out of storage and the level falls. It settles only when the springs and streams get 3 units less, or when the lower level draws in 3 units more, or some of each.'
```

## Ways to say and write it

```quarry-forms
words: The water given up is specific yield times area times the fall.
sentence: If more is pumped and lost than is added, the difference comes out of storage, and in an unconfined aquifer the water table falls.
math:
- V = S_{y} · A · s
- recharge − natural outflow − pumping = change in storage
- depth of fresh water below the sea ≈ 40 · h
analogy: 'An aquifer is a savings account: spend more than the income and the balance falls, however large it was.'
```

## Strategy

```quarry-strategy
title: What limits this well?
steps:
- Find out what kind of aquifer it is and what lies above, below and beside it.
- Then ask which of four limits it meets first.
flow:
- ask: Is more water leaving in a year than coming in?
  "yes": 'In an unconfined aquifer the water table falls: find the yearly fall from the budget. In a confined one the pressure falls.'
  "no": Go on.
- ask: Is the well near the sea?
  "yes": Lowering the head lets salt water rise. Check the 40 · h depth.
  "no": Go on.
- ask: Are there thick clay layers in the aquifer?
  "yes": Lower pressure can pack the clay, and the ground sinks.
  "no": 'Look at the streams and springs nearby: they may be losing the water that the well gains.'
```

## Going further

```quarry-parts
- title: Ground that sinks
  plain: Water under pressure helps to hold up the ground above it. Pump the pressure down and the clay layers carry more of the weight. Their flat flakes pack together, the layers get thinner, and the land above sinks. This is **subsidence**.
  facts:
  - Near Mendota, in California's San Joaquin Valley, the land sank more than 8.5 m between 1925 and 1977.
  - Sand springs back when the pressure returns. Clay that has been pressed harder than ever before mostly does not, so that part of the sinking is close to permanent.
  - The storage lost with it is gone too, because the space between the flakes has closed.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Pump
        - pressure falls
      - - Clay
        - carries more
      - - Flakes
        - pack flat
      - - Land
        - sinks
    caption: From pumping to sinking land, one step at a time.
- title: Salt water under a coast
  plain: Fresh water is a little lighter than sea water, so under a coast it floats on it, as ice floats with a small part above the water and most of it below. A small loss at the top means a large loss at the bottom.
  facts:
  - Where the two meet, z below sea level, a column of fresh water of height h + z balances a column of sea water of height z. With densities of 1,000 and 1,025 kg/m³, 1,000(h + z) = 1,025z.
  - 'Solve it: 1,000h = 25z, so z = 40h.'
  - Pumping that lowers the water table by 1 m can let the salt water rise by about 40 m, given time. A well that turns salty this way is said to suffer **saltwater intrusion**.
  visual:
    kind: note
    params:
      lines:
      - "1,000(h + z) = 1,025z"
      - "1,000h = 25z"
      - z = 40h
    caption: Two columns in balance give the factor of 40.
- title: Limestone country
  plain: Rain picks up carbon dioxide from the air and the soil and becomes a weak acid. It dissolves limestone along its cracks and widens them into pipes and caves. A landscape shaped this way is called **karst**.
  facts:
  - A **sinkhole** opens where the rock below has been dissolved away or a cave roof falls in. Streams may vanish into one and come out miles away at a spring.
  - Through the pipes and caves of karst, water can travel fast with little filtering, so what is spilled on the ground can reach a well or a spring quickly.
  - Darcy's law was made for water creeping between grains. It does not describe a stream in a cave.
  visual:
    kind: value_rows
    params:
      headings:
      - Compare
      - Sand
      - Karst
      rows:
      - - Path
        - gaps of grains
        - pipes and caves
      - - Speed
        - slow creep
        - often fast
      - - Filtering
        - traps particles
        - poor
      focus: []
    caption: Two ways for a spill to travel. In karst it can go far before anybody knows of it.
```

## Common mistakes

```quarry-counter
- wrong: Water shoots out of every artesian well.
  why: Artesian means that the water rises above the top of its aquifer. It reaches the surface only where the head is higher than the ground.
  right: Compare the head with the height of the ground before you call a well flowing.
- wrong: Ground with 50% porosity gives up half its volume in water.
  why: Part of the water stays behind, held on the grains and in the finest gaps. In clay nearly all of it stays.
  right: Use the specific yield, not the porosity, to find what a falling water table gives.
- wrong: When the pumps stop, sunken land rises back to where it was.
  why: Clay flakes that have packed flat hardly spread out again when the water returns.
  right: Where clay has been pressed harder than ever before, most of the sinking is permanent.
```

## Tips

- Closer to the well, steeper funnel.
- Porosity = what drains + what stays: 0.25 = 0.22 + 0.03 for the sand of rung 2.
- Near the sea, 1 up means 40 down.

## Reminders

```quarry-remind
- skill: Groundwater and Darcy's law
  text: 'Q = K · i · A: for the same flow, a smaller area needs a larger gradient.'
- skill: Groundwater and Darcy's law
  text: 'Head is the height at which water stands in a well: ground height minus depth to water.'
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/ladder/rung-1-will-it-flow-by-itself
  title: 'Rung 1: will it flow by itself?'
  q: The head in a confined aquifer is 152 m above the sea. One farm stands at 147 m and another at 160 m. What does each farmer see after drilling into the aquifer?
  steps:
  - do: 'First farm: 152 − 147 = 5 m, so the head is 5 m above the ground.'
    because: Water rises in a pipe to the height of its head.
  - do: 'Second farm: 160 − 152 = 8 m, so the water stops 8 m below the ground.'
    because: The head is lower than the ground there.
  a: |-
    The first well flows by itself.
    In the second, water rises to 8 m below the ground and has to be pumped the rest of the way.
  check: 'In a pipe that is tall enough, with no water running out, both would stand at 152 m: 147 + 5 and 160 − 8.'
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/ladder/rung-2-what-sand-and-clay-give
  title: 'Rung 2: what sand and clay give'
  q: The water table falls 2 m under 5 km². How much water comes out if the ground is sand with porosity 0.25 and specific yield 0.22? If it is clay with porosity 0.50 and specific yield 0.02?
  steps:
  - do: 'Volume of ground drained: 5,000,000 · 2 = 10,000,000 m³.'
    because: Area times the fall.
  - do: 'Sand: 0.22 · 10,000,000 = 2,200,000 m³.'
    because: The specific yield is the share that drains.
  - do: 'Clay: 0.02 · 10,000,000 = 200,000 m³.'
    because: Clay holds more water but keeps nearly all of it.
  a: |-
    Sand: 2.2 million m³
    Clay: 0.2 million m³
  check: The clay holds 5 million m³ and keeps 4.8 million. The sand holds 2.5 million m³ and keeps 0.3 million. The sand gives 11 times as much.
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/ladder/rung-3-a-well-on-an-island
  title: 'Rung 3: a well on an island'
  q: Use the rule of forty times the height, as if the water were at rest and fresh and salt water did not mix. On an island the water table stands 1.5 m above the sea. A well reaches 45 m below sea level. Is its end in fresh water? Pumping lowers the water table to 0.9 m and holds it there. What happens in the end?
  steps:
  - do: 'Before: 40 · 1.5 = 60 m of fresh water below sea level.'
    because: Each meter above the sea goes with about 40 m below it.
  - do: The well ends at 45 m, 15 m above the salt water.
    because: "60 − 45 = 15."
  - do: 'After: 40 · 0.9 = 36 m.'
    because: The same rule with the lower water table.
  - do: The well now ends 45 − 36 = 9 m inside the salt water.
    because: The boundary has risen from 60 m to 36 m.
  a: |-
    Before: yes, 15 m above the salt water
    After: the salt water rises to 36 m, and the well turns salty.
  check: The table fell 0.6 m, and 40 · 0.6 = 24 m, the rise of the boundary from 60 to 36 m.
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/ladder/rung-4-the-funnel-gets-steep
  title: 'Rung 4: the funnel gets steep'
  q: A well takes water from a confined aquifer 20 m thick with K = 30 m/day. At 100 m from the well the gradient is 0.004. Water flows in evenly from all sides, the levels are steady, and nothing leaks in on the way. How much does the well pump, and what is the gradient at 10 m?
  steps:
  - do: 'Area of the ring at 100 m: 2π · 100 · 20 ≈ 12,570 m².'
    because: The water crosses a wall as long as the circle around the well, 2πr, and as tall as the aquifer.
  - do: Q = 30 · 0.004 · 12,570 ≈ 1,510 m³ a day.
    because: Darcy's law, Q = K · i · A.
  - do: 'At 10 m the ring is 10 times smaller, so the gradient is 10 times larger: 0.04.'
    because: Q and K are the same, so i · A must be the same.
  a: |-
    About 1,510 m³ a day
    0.04 at 10 m
  check: "30 · 0.04 · (2π · 10 · 20) ≈ 1,510 m³ a day, the same flow."
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/flash/the-water-table-near-a-coast
  q: The water table near a coast stands 2 m above the sea. About how far down does fresh water reach?
  a: About 80 m below sea level, because 40 · 2 = 80.
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/flash/why-does-the-water-table-make
  q: Why does the water table make a funnel around a pumped well?
  a: Once the levels are steady, the same flow crosses smaller rings closer to the well, so the gradient has to be steeper there.
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/flash/when-does-an-artesian-well-flow
  q: When does an artesian well flow without a pump?
  a: When the head in its aquifer is higher than the ground at the well.
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/flash/recharge-9-natural-outflow-2-pumping
  q: Recharge 9, natural outflow 2, pumping 10, all in million m³ a year. What happens to storage?
  a: It falls by 3 million m³ a year, because 9 − 2 − 10 = −3.
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/flash/confined-aquifer
  q: confined aquifer
  a: an aquifer under a layer that blocks water and keeps it under pressure
- id: geology/surface-water-resources-and-climate/aquifers-wells-and-overpumping/flash/artesian-well
  q: artesian well
  a: A well in which the water rises by itself above the top of its aquifer
```
