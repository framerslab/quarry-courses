---
id: d2f0bbbe-2abe-5dee-868d-7f02ca7da0c0
slug: geologic-maps-and-geohazard-mitigation
title: Geologic maps and geohazards
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Geologic maps and geohazards

## In plain words

A road map shows what people built. A **geologic map** shows the rock under the soil. A body of rock that can be told from its neighbors and followed across the land is a **formation**, and each formation has its own color on the map. On most maps thin lines mark contacts, where formations meet; thick lines mark faults; small T shapes give strike and dip. The legend says what each mark means. From these you can draw a **cross-section**, a side view of the ground, as if cut open. It also shows where the ground can do harm: along a fault, on loose wet sand, in a valley below a volcano, on a low coast. Something dangerous that the ground or the sea could do at a place is a **hazard**. The harm a hazard is likely to do at a place is the **risk**, which depends on who and what is in its way.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        "y": 0
      - x: 1200
        "y": 0
    encoding:
      x:
        field: x
        type: quantitative
        title: West to east (m)
        scale:
          domain:
          - 0
          - 1200
      "y":
        field: "y"
        type: quantitative
        title: Height (m)
        scale:
          domain:
          - -650
          - 110
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 0
          "y": 0
        - x: 1200
          "y": -437
    - mark: text
      data:
        values:
        - x: 1000
          "y": 5
          label: school
        - x: 300
          "y": -300
          label: A
        - x: 500
          "y": -140
          label: B
        - x: 820
          "y": -110
          label: C
      encoding:
        text:
          field: label
    - mark: line
      data:
        values:
        - x: 1000
          "y": 0
        - x: 1000.01
          "y": -364
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 400
          "y": 0
        - x: 1200
          "y": -291
    - mark: text
      data:
        values:
        - x: 1080
          "y": -205
          label: "218 m"
        - x: 1080
          "y": -365
          label: "364 m"
      encoding:
        text:
          field: label
    width: 242
    height: 154
caption: The cross-section of the worked example, drawn to scale. The two dashed lines are the contacts, dipping 20° to the east. The drill under the school meets them at 218 m and 364 m.
```

![Height (m) by West to east (m). Solid line: 0 at 0 and 0 at 1200. Dashed line: 0 at 0 and −437 at 1200. Solid line: 0 at 1000 and −364 at 1000.01. Dashed line: 0 at 400 and −291 at 1200. Marked: school, A, B, C, 218 m and 364 m.](./assets/diagrams/geologic-maps-and-geohazard-mitigation-picture-1.svg)

## Why it works

Nobody can stop an earthquake or an eruption. But most faults, loose ground and valleys change slowly, so a map serves for many years if it is brought up to date. Three things bring risk down: keeping people and important buildings out of the worst places, building for the shaking that will come, and warning in time. A cross-section adds the third dimension. A layer often carries on underground at the dip it has at the surface, until something bends, thins or cuts it. So a line drawn at that dip is a fair first guess at what a drill would meet. The farther from the outcrop, the less sure the guess.

## The rule

Draw the cross-section along the direction of dip. Start each contact at its own outcrop and carry it down at its dip: at a level distance d from there it lies z = d · tan θ lower than the outcrop. Under level ground z is its depth. A hazard is what could strike a place. Risk grows with the hazard and with the people, buildings and pipes that stand in its way.

## How to do it

1. Read the legend first. Many legends list the formations from the youngest at the top to the oldest at the bottom. Check the ages to see whether yours does.
2. Choose a line across the map along the direction of dip, and mark where it crosses each contact and each fault.
3. Draw the ground from the contour lines, put the contacts on it, and carry each one down at its dip. Use one scale for up and across, or the angles come out wrong.
4. Now ask about hazards. Is there an active fault nearby? Is the ground loose and wet? Does a valley lead down from a volcano? Is the coast low?
5. For each yes, name what would bring the risk down: another place, a stronger building or a warning.

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/example
title: What lies under the school?
q: On a geologic map of level ground, formations A, B and C follow one another from west to east, and every symbol shows a dip of 20° to the east. The contact between A and B crosses your line at 0 m, and the contact between B and C at 400 m. No fault is mapped, and nothing is upside down. A school stands at 1,000 m, on C. What does a drill meet under the school, and at what depths?
steps:
- do: 'Contact of B and C: d = 1,000 − 400 = 600 m, so z = 600 · tan 20° ≈ 600 · 0.3640 ≈ 218 m.'
  because: Each contact goes down from its own outcrop, so measure from 400 m.
- do: 'Contact of A and B: d = 1,000 m, so z = 1,000 · 0.3640 = 364 m.'
  because: This contact starts at 0 m.
- do: The drill starts in C, enters B at 218 m and A at 364 m.
  because: The layers dip toward the school, so the one from farthest west lies deepest.
a: Formation C down to about 218 m, then B down to about 364 m, then A
check: The drill passes through 364 − 218 = 146 m of B, which is 400 · tan 20° ≈ 146 m, the 400 m band carried down at 20°. A is lowest and so the oldest, as superposition asks.
```

## The trap

Measuring every depth from the same starting point. In a cross-section each contact goes down from the place where it reaches the ground. Under the school the contact of B and C is 600 · tan 20° down, not 1,000 · tan 20°.

## Going further

```quarry-parts
- title: 'Earthquakes: shaking, wet sand, and seconds of warning'
  plain: A fault on the map says where the ground may slip, and the formations say how the ground will shake. Hard bedrock shakes least, as a rule. Soft, loose ground often shakes harder. Loose sand soaked with water has a danger of its own. Shaken hard, the grains try to pack closer, but the water between them cannot get out in time, so it takes up the load. The grains lose their grip on one another, and for a while the ground acts like a liquid. That is **liquefaction**, and buildings can sink or tip in it. A warning of some seconds is possible, because the first P-waves usually do less harm than the S-waves. Instruments near the fault feel them and send an alert, and the alert travels faster than the S-waves.
  facts:
  - Warning time = travel time of the S-waves − time taken to notice the earthquake and get the alert to you. If the answer is zero or less, there is no warning.
  - That happens close to a shallow focus, where the S-waves arrive before the alert or together with it.
  - A strong frame, a firm foundation and a building that can sway without breaking save many lives. They help less where the ground itself gives way, so the site counts too.
  example:
    id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/parts/warning-time/example
    title: How many seconds of warning?
    q: An earthquake has its focus 144 km from a city. The nearest instrument is 12 km from the focus. P-waves travel at 6.0 km/s and S-waves at 3.6 km/s. It takes 4 s more to recognize the earthquake and get the alert to the city. How much warning does the city get before the S-waves?
    steps:
    - do: The P-wave reaches the instrument after 12 ÷ 6.0 = 2 s.
      because: Nothing can be sent before an instrument feels the first wave.
    - do: The alert is in the city after 2 + 4 = 6 s.
      because: Add the time for recognizing and sending.
    - do: The S-waves reach the city after 144 ÷ 3.6 = 40 s.
      because: Time is distance over speed.
    - do: 'Warning: 40 − 6 = 34 s.'
      because: Both times are counted from the start of the earthquake.
    a: "34 s"
    check: In 6 s the S-waves had covered 6 · 3.6 = 21.6 km. The city was 144 − 21.6 = 122.4 km ahead of them, and 122.4 ÷ 3.6 = 34 s.
- title: 'Tsunamis: a wave you can time'
  plain: When the seafloor jumps up or down along a fault, it lifts or drops all the water above it, and the water runs outward as a **tsunami**, a set of waves. In deep water a tsunami is low and as fast as a jet plane. Near the shore it slows down, so the wave gets shorter from front to back. Its energy is packed into less water, and it grows taller. Its waves are far longer than the sea is deep, so their speed is set almost wholly by the depth of the water, and its arrival on a far coast can be worked out hours ahead. A coast close to the fault may have only minutes, and there the shaking itself is the warning.
  facts:
  - Speed v = √{g · h}, with g = 9.8 m/s² and h the depth of the water in meters. It holds for waves that are far longer than the water is deep and low next to that depth.
  - The first wave may not be the largest, and more can follow for hours.
  - On a coast, if you feel an earthquake, see the sea pull back suddenly, or hear it roar, go to high ground or inland as soon as you can move safely. Do not wait for a siren, and go back only when officials say it is safe.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - h: 0
            v: 0
          - h: 20
            v: 14
          - h: 125
            v: 35
          - h: 500
            v: 70
          - h: 1125
            v: 105
          - h: 2000
            v: 140
          - h: 3125
            v: 175
          - h: 4500
            v: 210
        encoding:
          x:
            field: h
            type: quantitative
            title: Depth of water (m)
          "y":
            field: v
            type: quantitative
            title: Speed (m/s)
        layer:
        - mark: line
        - mark: point
          data:
            values:
            - h: 20
              v: 14
            - h: 4500
              v: 210
    caption: 'The deeper the water, the faster the wave: 14 m/s in 20 m of water and 210 m/s in 4,500 m.'
  example:
    id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/parts/tsunami-arrival/example
    title: Across an ocean basin
    q: A tsunami starts 1,890 km from an island, over water 4,500 m deep all the way. How fast does it travel, and when does it arrive?
    steps:
    - do: v = √{9.8 · 4,500} = √{44,100} = 210 m/s.
      because: Put the depth in the rule for the speed.
    - do: "1,890 km = 1,890,000 m, and 1,890,000 ÷ 210 = 9,000 s."
      because: Time is distance over speed, with the distance in meters and the speed in meters a second.
    - do: "9,000 ÷ 3,600 = 2.5 hours."
      because: An hour has 3,600 seconds.
    a: "210 m/s, about 756 km/h; it arrives after 2.5 hours"
    check: "756 km/h for 2.5 hours is 1,890 km."
- title: 'Volcanoes: look where the valleys lead'
  plain: Lava usually moves slowly enough for people to get out of its way. Two other things are far faster. A pyroclastic flow is a hot cloud of gas, ash and rock that races down the slopes, and the only safety from it is to be gone before it comes. A **lahar** is a flood of mud and volcanic rock, thick as wet concrete. It can start when an eruption melts snow and ice, or when heavy rain soaks loose ash, and it follows the river valleys, sometimes for tens of kilometers. So a town far from the crater but on a valley floor can be in more danger than one on a ridge nearby.
  facts:
  - 'A contour map shows the danger: find the volcano and follow each valley down.'
  - A lahar can crush, bury or carry off ordinary buildings. Keep homes and schools off the valley floors, watch the valleys, and mark the way to high ground.
  - If you are on the floor of such a valley and learn that a lahar is coming, go to high ground.
  example:
    id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/parts/lahar-path/example
    title: Which town lies in the path?
    q: A volcano has ice on its top. On the contour map, V's that point at the volcano mark a valley that runs west from the ice, and town P stands on the floor of that valley, 30 km along it from the top. Town Q stands 8 km from the top on a ridge, 150 m above the valley floors on both sides. Past lahars here ran up to 40 m deep and moved at about 10 m/s. Which town is in the path of a lahar, and how long would one take to reach it from the top?
    steps:
    - do: P is in the path.
      because: V's that point uphill mark a valley, and a lahar runs down a valley. This one leads from the ice to P.
    - do: Q stands above lahars like the past ones.
      because: It stands 150 m above the valley floors, and past lahars filled them to 40 m. A larger flow, or one that runs up at a bend, could reach higher.
    - do: 'Time to P: 30,000 ÷ 10 = 3,000 s = 50 minutes.'
      because: Time is distance over speed, with 30 km written as 30,000 m.
    a: Town P; about 50 minutes
    check: "10 m/s is 36 km an hour, and 36 · [[50|60]] = 30 km. Q is nearer to the top, and yet flows like the past ones pass at least 110 m below it: 150 − 40 = 110."
```

## Common mistakes

```quarry-counter
- wrong: The sea has gone back to normal after the first wave, so the tsunami is over.
  why: A tsunami is a set of waves, from minutes to more than an hour apart, and a later one can be the largest.
  right: Stay on high ground until officials say that it is safe.
- wrong: The town nearest the volcano is always in the most danger.
  why: Lahars follow valleys. A valley town can lie 30 km away and in their path, while a nearer town on a ridge stands above them.
  right: Follow the valleys on the contour map, and then judge.
```

## Tips

- Where a legend is ordered by age, read its colors as a stack of layers, with the youngest at the top.
- Count warning time from the start of the earthquake for both waves and alert, then subtract.

## Reminders

```quarry-remind
- skill: Earthquakes, seismic waves, and magnitude
  text: 'P-waves are faster and usually do less harm; the slower S-waves usually shake harder. Early warning uses this: instruments near the focus feel the P-waves and send a message that outruns the S-waves.'
- skill: Stress, strain, folds, and faults
  text: The strike and dip symbols on a geologic map say which way each layer and fault slopes, so a cross-section can carry them down below the ground.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/ladder/rung-1-hazard-or-risk
  title: 'Rung 1: hazard or risk'
  q: Two islands of the same shape are reached by the same tsunamis, equally often and with waves of equal height. One has no people and no buildings. The other has a town on its low shore. Which one has the greater hazard, and which the greater risk?
  steps:
  - do: The hazard is the same.
    because: The same waves can reach both.
  - do: The risk is greater on the island with the town.
    because: Risk counts the harm to people and things, and the empty island has neither.
  a: The hazard is equal; the risk is greater on the island with the town
  check: 'Move the town up to high ground: the waves stay the same, so the hazard does too, and the risk falls.'
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/ladder/rung-2-a-fold-from-the-symbols
  title: 'Rung 2: a fold from the symbols'
  q: On a geologic map, bands of rock run north. In the west the symbols show dips to the east, and in the east dips to the west. The middle band has the youngest rock. What structure is this?
  steps:
  - do: 'Both sides slope down toward the middle: a trough.'
    because: The ticks of the symbols point at each other.
  - do: It is a syncline, and the ages agree.
    because: A trough worn flat keeps its youngest layer in the middle.
  a: A syncline
  check: In an anticline the ticks would point away from the middle and the middle band would be the oldest. Both signs are the other way around.
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/ladder/rung-3-too-close-for-a-warning
  title: 'Rung 3: too close for a warning'
  q: 'Use the numbers of the warning example: the alert arrives 6 s after the earthquake starts, and S-waves travel at 3.6 km/s. A town lies 18 km from the focus. How much warning does it get, and how far out does the zone without warning reach?'
  steps:
  - do: The S-waves reach the town after 18 ÷ 3.6 = 5 s.
    because: Time is distance over speed.
  - do: The alert arrives 1 s later, so there is no warning.
    because: "5 s is less than 6 s."
  - do: The zone reaches 6 · 3.6 = 21.6 km from the focus.
    because: That is how far the S-waves get before the alert arrives.
  a: 'None: the S-waves come 1 s before the alert. The zone without warning reaches about 22 km from the focus.'
  check: At 21.6 km the S-waves arrive after 21.6 ÷ 3.6 = 6 s, together with the alert. Farther away the alert wins.
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/ladder/rung-4-a-place-for-a-hospital
  title: 'Rung 4: a place for a hospital'
  q: A town must choose a site for its hospital. Site 1 is flat land 3 km from an active fault, made by filling in part of a bay with loose sand that is soaked with water. Site 2 is the floor of a valley that leads down from a volcano with ice on its top, 25 km away. Site 3 is a bedrock slope of 4%, 60 m above the sea and 14 km from the fault, with no valley leading to it from the volcano. Which site would you choose, and what must still be done there?
  steps:
  - do: 'Site 1: strong shaking and likely liquefaction.'
    because: It is close to the fault, and its loose sand is soaked with water.
  - do: 'Site 2: lahars.'
    because: An eruption can melt the ice, and the flood of mud follows the valley floor, 25 km and farther.
  - do: Site 3 avoids both, and tsunamis are unlikely to reach it.
    because: Bedrock does not turn to liquid, no valley leads there from the volcano, and it stands 60 m above the sea. A local study of how high the waves can run up has to confirm the last point.
  a: Site 3. It lies 14 km from an active fault, so the hospital must be built to stand strong shaking, and a local tsunami study should confirm that the site is high enough.
  check: 'Ask the four questions of the method for site 3: fault nearby, yes; loose wet ground, no; valley from the volcano, no; low coast, no, if the tsunami study agrees. One yes is left, and strong building answers it.'
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/flash/formation
  q: formation
  a: A body of rock that can be told from its neighbors and followed across the land
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/flash/hazard
  q: hazard
  a: Something dangerous that the ground or the sea could do at a place
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/flash/risk
  q: risk
  a: The harm a hazard is likely to do at a place
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/flash/how-fast-is-a-tsunami-in
  q: How fast is a tsunami in water 2,000 m deep?
  a: "140 m/s, because √{9.8 · 2,000} = √{19,600} = 140."
- id: geology/deep-time-structure-and-earthquakes/geologic-maps-and-geohazard-mitigation/flash/where-does-a-lahar-go
  q: Where does a lahar go?
  a: Down the river valleys that lead from the volcano, sometimes for tens of kilometers.
```
