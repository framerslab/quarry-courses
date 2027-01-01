---
id: "47dfd478-c05d-50d2-9da3-e800cce0a274"
slug: practice
title: 'Surface water, resources, climate: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Surface water, resources, climate: practice

## Worked examples

```quarry-examples
- id: geology/surface-water-resources-and-climate/example/a-flood-finds-its-floodplain
  title: A flood finds its floodplain
  q: A river's channel can carry 1,100 m³/s. A flood brings 1,400 m³/s for 12 hours. The extra water spreads over 8 km² of floodplain, and none of it drains back in that time. How deep does it get, on average? A levee then shuts off all but 2 km² of the plain. How deep would the same water be on what is left?
  steps:
  - do: 'Extra flow: 1,400 − 1,100 = 300 m³/s.'
    because: The channel takes care of the rest.
  - do: 'Volume: 300 · (12 · 3,600) = 300 · 43,200 = 12,960,000 m³.'
    because: Flow times time, with the time in seconds.
  - do: 'Depth on 8 km²: 12,960,000 ÷ 8,000,000 = 1.62 m.'
    because: Depth is volume over area.
  - do: 'Depth on 2 km²: 12,960,000 ÷ 2,000,000 = 6.48 m.'
    because: A quarter of the area makes the water 4 times as deep.
  a: "1.62 m on the whole floodplain\n6.48 m on what the levee leaves"
  check: "4 · 1.62 = 6.48. In a real flood the water might top the levee or run on downstream first, which is how a levee can move a flood to somebody else."
- id: geology/surface-water-resources-and-climate/example/name-the-mover
  title: Name the mover
  q: Name what most likely laid down each deposit. (a) A ridge of clay, sand and scratched boulders, with no layers, across a U-shaped valley. (b) A hill of fine sand whose layers all slope down to the east at about 33°. (c) A fan-shaped apron of gravel, coarsest at the top, at the mouth of a dry canyon. (d) A narrow finger of sand, joined to the shore at one end, that reaches part of the way across the mouth of a bay.
  steps:
  - do: '(a) Unsorted, scratched stones, U-shaped valley: ice. The ridge is a moraine.'
    because: Ice drops clay and boulders together, and so can a debris flow. The scratched stones and the U-shaped valley point to ice.
  - do: '(b) One grain size, layers near the angle of repose: a dune. The wind blew from west to east.'
    because: A dune moves as sand slides down its downwind side, and each old slip face stays inside the dune as a sloping layer. So the layers slope the way the wind blew.
  - do: '(c) A fan of gravel at a canyon mouth: an alluvial fan, laid down by floods.'
    because: The water spread out and slowed where the canyon opened, and dropped its biggest stones first.
  - do: '(d) A finger of sand joined to the shore at one end: a spit, built by longshore drift.'
    because: Waves carry sand along the shore and on past the point where the shore turns into the bay.
  a: |-
    (a) A moraine, left by ice
    (b) A dune, built by wind from the west
    (c) An alluvial fan, left by floods
    (d) A spit, built by waves
  check: 'Go back over the signs. (a) is unsorted, with scratched stones: ice. (b) is one size, at nearly the angle at which dry sand rests: wind. (c) is coarsest at the canyon mouth: water that slowed there. (d) is sand strung along a shore: waves.'
- id: geology/surface-water-resources-and-climate/example/two-sands-in-a-row
  title: Two sands in a row
  q: Groundwater crosses 300 m of clean sand with K = 40 m/day and then 300 m of silty sand with K = 5 m/day. The face it passes through has the same area in both, no water is added or lost, and the flow is steady. In the clean sand the gradient is 0.002. Find the gradient in the silty sand and the total drop in head.
  steps:
  - do: 'Clean sand: q = 40 · 0.002 = 0.08 m/day.'
    because: Darcy's law.
  - do: 'Silty sand: the same q, so i = [[0.08|5]] = 0.016.'
    because: The same water passes through the same area, so q does not change.
  - do: 'Drops: 0.002 · 300 = 0.6 m and 0.016 · 300 = 4.8 m.'
    because: Gradient times distance is the drop in head.
  - do: 'Total: 0.6 + 4.8 = 5.4 m.'
    because: The two stretches follow each other.
  a: "0.016 in the silty sand\n5.4 m in all"
  check: 'K is 8 times smaller in the silty sand, so its gradient is 8 times larger: 8 · 0.002 = 0.016.'
- id: geology/surface-water-resources-and-climate/example/how-much-ice-lowered-the-sea
  title: How much ice lowered the sea
  q: At the height of the last ice age the sea stood about 125 m lower. Take the sea's area as 360 million km² and leave out the change in its shoreline. How much water was on land as extra ice? Ice is about 0.9 times as dense as water. If the extra ice covered 20 million km², how thick was it on average?
  steps:
  - do: 'Water: 360 million km² · 0.125 km = 45 million km³.'
    because: Volume is area times depth, with 125 m written as 0.125 km.
  - do: 'Ice: [[45|0.9]] = 50 million km³.'
    because: The same mass takes up more room as ice, because ice is less dense.
  - do: 'Thickness: [[50|20]] = 2.5 km.'
    because: Volume over area, both in millions.
  a: "45 million km³ of water, which is 50 million km³ of ice\nAbout 2.5 km thick on average"
  check: 'Work back: 2.5 km · 20 million km² = 50 million km³ of ice, times 0.9 is 45 million km³ of water, over 360 million km² is 0.125 km.'
```

## Traps

```quarry-traps
- Taking the added weight of rain for the whole cause of a slope failure. Where friction alone holds the slope, the cause is water in the pores that carries part of the load.
- Reading a recurrence interval as a waiting time. A 50-year flood has a 2% chance this year, whenever the last one came.
- Saying that a retreating glacier flows backward. Its ice moves forward while its end melts back.
- Using the flow q for the speed of groundwater. The water moves at q ÷ n, several times faster.
- Comparing the depths to water in two wells instead of the heads.
- Dividing an ore grade in percent by a crustal average in ppm.
- Reading a high δ^{18}O in deep-sea shells as warmth. It points to an ice age.
```

## Quick checks

```quarry-quick
- id: geology/surface-water-resources-and-climate/quick/a-stream-is-10-m-wide
  q: A stream is 10 m wide and 1.2 m deep and flows at 0.5 m/s. What is its discharge?
  a: "6 m³/s, because 10 · 1.2 · 0.5 = 6."
- id: geology/surface-water-resources-and-climate/quick/a-slope-of-dry-sand-stands
  q: A slope of dry sand stands safely at 30°. Heavy rain fills every pore. Can it fail?
  a: Yes. The water carries part of the pressing force, so friction falls, and F_{S} can drop below 1 with no change in the angle.
- id: geology/surface-water-resources-and-climate/quick/what-is-the-chance-that-two
  q: What is the chance that two years in a row pass without a 10-year flood, if one year says nothing about the next?
  a: "0.81, because each year is quiet with chance 0.9 and 0.9² = 0.81."
- id: geology/surface-water-resources-and-climate/quick/a-winding-ridge-of-layered-sand
  q: A winding ridge of layered sand and gravel crosses land that ice once covered. Is it a moraine or an esker?
  a: An esker. The layers and the sorting show running water, here a stream under the ice.
- id: geology/surface-water-resources-and-climate/quick/the-heads-in-two-wells-are
  q: Two wells stand along the flow in one aquifer, with heads of 48 m and 51 m. Which way does the groundwater move?
  a: From the well at 51 m toward the well at 48 m, from high head to low head.
- id: geology/surface-water-resources-and-climate/quick/the-water-table-falls-0-5
  q: The water table falls 0.5 m under 4 km² of sand with specific yield 0.25. How much water came out?
  a: "500,000 m³, because 0.25 · 4,000,000 · 0.5 = 500,000."
- id: geology/surface-water-resources-and-climate/quick/the-crust-averages-50-ppm-of
  q: The crust averages 50 ppm of a metal and an ore holds 2%. What is the concentration factor?
  a: "400, because 2% = 20,000 ppm and 20,000 ÷ 50 = 400."
- id: geology/surface-water-resources-and-climate/quick/a-first-cooling-of-1-5
  q: A first cooling of 1.5 °C meets a feedback with f = 0.25. How much does it cool in all?
  a: "2 °C, because 1.5 ÷ (1 − 0.25) = 2."
```
