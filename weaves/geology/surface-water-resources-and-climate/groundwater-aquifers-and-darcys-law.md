---
id: "486f8acb-bc2b-5a22-9a79-64e080ac033e"
slug: groundwater-aquifers-and-darcys-law
title: Groundwater and Darcy's law
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Groundwater and Darcy's law

## In plain words

Nearly all the fresh water that is not frozen lies under your feet, in the gaps between grains and in cracks in rock. Fill a glass with sand, pour in water and push a straw down into it. The water settles into the gaps, and the level at which it stands in the straw is the **water table**. Two things matter. **Porosity** is how much empty space it has, like the number of places in a parking lot. **Permeability** is how readily water gets through, like the width of the lanes between the cars. Ground that holds water and lets enough through to feed a well is an **aquifer**. A layer that nearly blocks water is an **aquitard**. Water creeps from where it stands higher in a well to where it stands lower, and a steeper drop moves it faster.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Flow q (m/day) in two sands
    data:
      values:
      - i: 0
        q: 0
        sand: coarse
      - i: 0.01
        q: 0.6
        sand: coarse
      - i: 0.02
        q: 1.2
        sand: coarse
      - i: 0
        q: 0
        sand: medium
      - i: 0.01
        q: 0.4
        sand: medium
      - i: 0.02
        q: 0.8
        sand: medium
    mark: line
    encoding:
      x:
        field: i
        type: quantitative
        title: Hydraulic gradient i
      "y":
        field: q
        type: quantitative
        title: Flow q (m/day)
        scale:
          domain:
          - 0
          - 1.6
      color:
        field: sand
        type: nominal
      strokeDash:
        field: sand
        type: nominal
        scale:
          domain:
          - coarse
          - medium
          range:
          - - 1
            - 0
          - - 5
            - 3
caption: 'The flow grows in step with the gradient, which is how steeply the water level falls. Each sand has its own slope, K: 60 m/day for the coarse sand and 40 m/day for the medium.'
```

![Flow q (m/day) in two sands. Flow q (m/day) by Hydraulic gradient i. coarse: 0 at 0, 0.6 at 0.01 and 1.2 at 0.02. medium: 0 at 0, 0.4 at 0.01 and 0.8 at 0.02.](./assets/diagrams/groundwater-aquifers-and-darcys-law-picture-1.svg)

## Why it works

Water in a gap between grains is slowed by rubbing against them. It moves so slowly that the drag grows in step with the speed, so twice the push gives twice the speed. The push for each meter of travel is the drop in water level over that meter. That is why the flow is proportional to the gradient, as Henry Darcy found in 1856 by running water through columns of sand. The constant of the proportion, K, holds the rest: the size of the gaps, how well they connect, and how thick or thin the water is, which changes a little with its temperature.

## The rule

**Head**, h, is the height at which water stands in a well that is open at that point, measured from one fixed level such as the sea. The **hydraulic gradient** is a slope: the drop in head divided by the distance the water travels, i = [[Δh|ΔL]].
**Darcy's law**: q = K · i, and Q = K · i · A. K is the **hydraulic conductivity** in m/day, q is the flow through each square meter of the whole face, and A is the area of that face.
The water itself moves at about v = [[q|n]], where n is the porosity that lets water through, as a decimal. It goes from high head to low head.

## How to do it

1. Turn each well's reading into head: the ground's height minus the depth to water.
2. Divide the drop in head by the distance between the wells, along the flow, for i. It has no unit.
3. Multiply by K for q, and by the area of the face for Q in m³ a day.
4. If the question is how fast or how long, divide q by the porosity of the connected gaps first, then divide the distance by that speed.

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/example
title: From a leaking tank to a well
q: A tank leaks into a sandy aquifer with K = 25 m/day and porosity 0.25, all of it connected. The flow is steady and the same all along the strip. The head is 62.0 m at the tank and 58.8 m at a well 400 m away, straight along the flow. The aquifer is 10 m thick, and you study a strip 300 m wide. Find the gradient, the flow q, the flow Q through the strip, and how long the water takes to reach the well.
steps:
- do: i = [[62.0 − 58.8|400]] = [[3.2|400]] = 0.008.
  because: The gradient is the drop in head over the distance.
- do: q = 25 · 0.008 = 0.20 m/day.
  because: Darcy's law for each square meter of the face.
- do: Q = 0.20 · (300 · 10) = 600 m³ a day.
  because: The face of the strip is 300 m wide and 10 m tall, 3,000 m².
- do: v = [[0.20|0.25]] = 0.80 m/day.
  because: The water has only the gaps, a quarter of the face, so it moves 4 times as fast as q.
- do: Time = [[400|0.80]] = 500 days.
  because: Distance divided by the water's own speed.
a: |-
  i = 0.008
  q = 0.20 m/day
  Q = 600 m³ a day
  On average the water arrives after about 500 days.
check: The gaps between tank and well hold 400 · 300 · 10 · 0.25 = 300,000 m³. At 600 m³ a day that water is replaced in 300,000 ÷ 600 = 500 days.
```

## The trap

Using q as the speed of the water. In the leaking tank example, 400 ÷ 0.20 would promise 2,000 days, but the water has only the gaps to move in and arrives in 500. Divide q by the porosity before you ask how long.

## Other ways to see it

```quarry-ways
- label: By comparing space and flow
  text: The clay in the table has twice the empty space of the sand, yet the sand lets water through 100,000 times as readily. Clay's gaps are tiny, so the water clings to the grains. Granite has almost no space, but its cracks can carry water. Space and flow are two separate questions, and a good aquifer needs a yes to both.
  visual:
    kind: value_rows
    params:
      headings:
      - Ground
      - Porosity
      - K in m/day
      rows:
      - - Sand
        - "25%"
        - "40"
      - - Clay
        - "50%"
        - "0.0004"
      - - Limestone
        - "20%"
        - "80"
      - - Cracked granite
        - "0.1%"
        - "2"
      focus:
      - 1
      - 2
    caption: Rounded values from a U.S. Geological Survey report on North Carolina. K is hydraulic conductivity, the measure of how readily water gets through.
- label: As a straight line
  text: Double the drop in water level over the same distance and the flow doubles. Plot the flow q against the gradient i and you get a straight line through 0 whose slope is K. A more permeable ground has a steeper line.
  visual:
    kind: fntable
    params:
      in: Gradient i
      out: Flow q (m/day)
      x:
      - 0
      - 0.01
      - 0.02
      - 0.04
      "y":
      - 0
      - 0.4
      - 0.8
      - 1.6
      eval:
      - 0.02
    caption: Medium sand, K = 40 m/day. From 0.01 to 0.02 the gradient doubles and so does the flow, and from 0.02 to 0.04 both double again.
- label: As walkers and doorways
  text: Imagine a wall that is 25% open doorway. A crowd crosses it, and you report the flow as if the whole wall were open. The people in the doorways have to walk 4 times as fast as that number says. In the same way the flow q is spread over the whole face of an aquifer, grains included, but the water has only the gaps, so it moves at q ÷ n.
```

## Ways to say and write it

```quarry-forms
words: Flow equals conductivity times gradient.
sentence: The flow through each square meter of an aquifer is proportional to how steeply the head falls.
math:
- i = [[Δh|ΔL]]
- q = K · i
- Q = K · i · A
- v = [[q|n]]
analogy: Marbles roll faster down a steeper board, and groundwater creeps faster down a steeper head.
```

## Strategy

```quarry-strategy
title: Which speed or flow is asked for?
steps:
- Find i first. Every question starts there.
- Put K, distances and heads in the same units of length and time.
flow:
- ask: Is it a volume a day through a whole aquifer?
  "yes": Find Q = K · i · A.
  "no": Go on.
- ask: Is it how fast the water travels, or something that drifts along with it and does not stick to the grains?
  "yes": Find v = q ÷ n, then time = distance ÷ v.
  "no": For the flow through one square meter, stop at q = K · i.
```

## Going further

```quarry-parts
- title: What lies under a field
  plain: 'Dig, and the ground is damp but holds air as well as water: this is the **unsaturated zone**. Dig deeper and water seeps into the hole. The level at which it comes to rest is the water table, and below it every gap is full: this is the **saturated zone**.'
  facts:
  - Rain that soaks past the roots and reaches the water table is **recharge**.
  - The water table is seldom flat. It usually follows the land in a gentler form, higher under hills and lower near streams.
  - Where the water table meets the surface, water seeps out as a spring, a lake or a stream. That is how a river keeps flowing in a dry month.
  visual:
    kind: mermaid
    params:
      title: From the rain down
      source: |-
        flowchart TD
          A[Rain soaks in] --> B[Unsaturated zone]
          B --> C[Water table]
          C --> D[Aquifer, full]
          D --> E[Aquitard]
    caption: Rain passes through the unsaturated zone to the water table. An aquitard below holds the water up.
- title: Head is a height, not a depth
  plain: Two wells on uneven ground can mislead you. The one with the deeper hole to water may have the higher water. Subtract the depth from the height of the ground before you compare.
  facts:
  - In the picture the water is 9 m down in well A and only 6.5 m down in well B, yet the head is higher at A.
  - If both wells reach the same aquifer and lie along the flow, the groundwater moves from A toward B.
  - Water can move upward too. Near a stream the head below the bed is often higher than the stream, and groundwater rises into it.
  visual:
    kind: value_rows
    params:
      headings:
      - Height in m
      - Well A
      - Well B
      rows:
      - - Ground
        - "214"
        - "209"
      - - Depth to water
        - "9"
        - "6.5"
      - - Head
        - "205"
        - "202.5"
      focus:
      - 3
    caption: 'Head = ground height − depth to water: 214 − 9 = 205 m and 209 − 6.5 = 202.5 m.'
```

## Common mistakes

```quarry-counter
- wrong: Clay holds more water than sand, so clay makes the better aquifer.
  why: A well needs water that arrives. Clay's gaps are so fine that water hardly moves through them.
  right: A good aquifer has open space and lets water through. Clay is an aquitard.
- wrong: Groundwater flows in underground rivers.
  why: In most ground it creeps through gaps smaller than a grain of sand, often less than a meter a day. Limestone with caves is the exception.
  right: Think of a soaked sponge, not of a pipe. Where water does run in open caves, Darcy's law does not describe it.
- wrong: A bigger K means the head falls more steeply.
  why: K belongs to the ground and i to the heads. To pass the same flow, a bigger K needs a smaller gradient.
  right: For a fixed flow, i = q ÷ K, so the water table is flatter in more permeable ground.
```

## Tips

- Porosity stores, permeability delivers.
- While water flows, v comes out larger than q, because n is below 1.
- A meter over a meter cancels: i has no unit.

## Reminders

```quarry-remind
- skill: Slope as rise over run
  text: A drop of 3 m over 600 m is a slope of 3 ÷ 600 = 0.005.
- skill: Weathering, soils, and sediments
  text: Slightly acidic water dissolves calcite, the mineral of limestone, and opens caves and sinkholes. There water runs in open channels.
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/ladder/rung-1-how-much-is-empty
  title: 'Rung 1: how much is empty'
  q: A dry sample of sediment fills a 500 cm³ can. You can pour in 140 cm³ of water before it stands level with the top, and no air stays trapped. What is the porosity?
  steps:
  - do: The gaps hold 140 cm³.
    because: The water took the place of the air and moved no grain.
  - do: n = [[140|500]] = 0.28, or 28%.
    because: Porosity is the volume of the gaps over the whole volume.
  a: "0.28, or 28%"
  check: The grains take the other 360 cm³, which is 72%, and 28% + 72% = 100%.
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/ladder/rung-2-which-way-does-it-flow
  title: 'Rung 2: which way does it flow?'
  q: At well C the ground is 96 m above the sea and the water is 3.2 m down. At well D the ground is 104 m above the sea and the water is 8.2 m down. Both wells reach the same aquifer, and they are 750 m apart along the flow. Which way does the groundwater go between them, and what is the gradient?
  steps:
  - do: 'Heads: 96 − 3.2 = 92.8 m at C, and 104 − 8.2 = 95.8 m at D.'
    because: Head is the height of the water, so take the depth off the height of the ground.
  - do: The water goes from D to C.
    because: It moves from high head to low head, even though the hole at D is deeper.
  - do: i = [[95.8 − 92.8|750]] = [[3.0|750]] = 0.004.
    because: Drop in head over distance.
  a: |-
    From D to C
    i = 0.004
  check: "0.004 · 750 m = 3.0 m, the difference between the heads."
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/ladder/rung-3-the-flow-under-a-valley
  title: 'Rung 3: the flow under a valley'
  q: Sand with K = 40 m/day fills a valley floor 200 m wide, and 15 m of its depth is full of water. The gradient down the valley is 0.003. How much groundwater passes down the valley each day?
  steps:
  - do: q = 40 · 0.003 = 0.12 m/day.
    because: Darcy's law for one square meter.
  - do: A = 200 · 15 = 3,000 m².
    because: The face is the slice across the valley that the water passes through.
  - do: Q = 0.12 · 3,000 = 360 m³ a day.
    because: Each square meter passes 0.12 m³ a day.
  a: "360 m³ a day"
  check: K · A = 120,000, and 120,000 · 0.003 = 360.
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/ladder/rung-4-find-k-in-the-lab
  title: 'Rung 4: find K in the lab'
  q: Sand is packed in a tube 0.5 m long with a cross-section of 0.02 m². With the water level kept 0.25 m higher at one end than at the other, 0.6 m³ passes through in a day. Find K.
  steps:
  - do: q = [[0.6|0.02]] = 30 m/day.
    because: q is the flow for each square meter of the tube's cross-section.
  - do: i = [[0.25|0.5]] = 0.5.
    because: Drop in head over the length of the sand.
  - do: K = [[q|i]] = [[30|0.5]] = 60 m/day.
    because: Solve q = K · i for K.
  a: K = 60 m/day
  check: "60 · 0.5 · 0.02 = 0.6 m³ a day, the flow that was measured."
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/ladder/rung-5-through-a-clay-layer
  title: 'Rung 5: through a clay layer'
  q: A clay layer 2 m thick has K = 0.0004 m/day and porosity 0.50, all of it connected. The head above it stays 3 m higher than the head below it. How much water passes down through each square meter in a year, and how long does the water take to cross the clay?
  steps:
  - do: i = [[3|2]] = 1.5.
    because: The water travels down through the 2 m of clay, so that is the distance. A gradient can be more than 1.
  - do: q = 0.0004 · 1.5 = 0.0006 m/day, and 0.0006 · 365 ≈ 0.22 m³ a year through each square meter.
    because: Darcy's law, then the days in a year.
  - do: v = [[0.0006|0.50]] = 0.0012 m/day.
    because: The water has only half of the volume to move in.
  - do: Time = [[2|0.0012]] ≈ 1,670 days, about 4.6 years.
    because: Distance divided by speed.
  a: |-
    About 0.22 m³ a year through each square meter
    About 4.6 years to cross
  check: One square meter of the layer holds 2 · 0.50 = 1 m³ of water, and 1 ÷ 0.219 ≈ 4.6 years.
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/flash/k-20-m-day-and-i
  q: K = 20 m/day and i = 0.01. Find q.
  a: "0.2 m/day, because q = K · i."
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/flash/q-is-0-3-m-day
  q: q is 0.3 m/day and the porosity of the connected gaps is 0.30. How fast does the water move, on average?
  a: "1 m/day, because v = q ÷ n."
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/flash/ground-at-80-m-water-12
  q: Ground at 80 m, water 12 m down. What is the head?
  a: "68 m, the height of the water."
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/flash/permeability
  q: permeability
  a: how readily water gets through, like the width of the lanes between the cars
- id: geology/surface-water-resources-and-climate/groundwater-aquifers-and-darcys-law/flash/hydraulic-gradient
  q: hydraulic gradient
  a: the drop in head divided by the distance the water travels, i = [[Δh|ΔL]]
```
