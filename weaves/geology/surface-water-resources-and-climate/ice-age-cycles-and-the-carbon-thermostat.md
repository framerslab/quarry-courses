---
id: "0ecf7b4e-5068-55da-b148-a7d922eb834b"
slug: ice-age-cycles-and-the-carbon-thermostat
title: Ice-age cycles and the carbon thermostat
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Ice-age cycles and the carbon thermostat

## In plain words

For the past 800,000 years Earth has swung between long cold spells, with ice sheets over the north, and shorter warm ones. The timing comes largely from the sky. Earth's orbit and tilt change slowly, like the wobble of a spinning top, and so does the summer sunlight that reaches the far north. The nudge is small, but it grows. A cooler summer leaves more snow, white snow throws sunlight back, and it gets cooler again. A change that feeds itself is a **positive feedback**. Far more slowly, rock does the opposite. A warm, wet world dissolves rock faster, and that takes carbon dioxide out of the air and cools things down. A change that works against itself is a **negative feedback**. This one acts as Earth's thermostat.

## Picture

```quarry-visual
kind: mermaid
params:
  title: From a nudge to an ice age
  source: |-
    flowchart TD
      A[Less summer sun] --> B[Snow lasts]
      B --> C[More white ice]
      C --> D[Light sent back]
      D --> E[Colder again]
      E --> B
caption: A small loss of summer sun in the north starts a chain. The colder air lets more snow last, and the chain runs again.
```

![From a nudge to an ice age. Less summer sun leads to Snow lasts. Snow lasts leads to More white ice. More white ice leads to Light sent back. Light sent back leads to Colder again. Colder again leads to Snow lasts.](./assets/diagrams/ice-age-cycles-and-the-carbon-thermostat-picture-1.svg)

## Why it works

Call the first change in temperature ΔT_{0} and the total change ΔT. The total is the first change plus what the total itself brings back: ΔT = ΔT_{0} + f · ΔT. Take f · ΔT from both sides and ΔT(1 − f) = ΔT_{0}, which gives the rule below. The thermostat is a negative feedback that works through rock. Warm rain dissolves silicate minerals, rivers take the ions to the sea, and shells bury the carbon as limestone. Carbon dioxide falls until weathering removes only what volcanoes add. It is slow because each year's burial is tiny beside the carbon stored in the air and the sea.

## The rule

**Feedback**: if every degree of change brings a further f degrees, with f between −1 and 1, a first change ΔT_{0} ends as ΔT = [[ΔT_{0}|1 − f]]. For 0 < f < 1 the feedback is positive and the total is larger in size than the first change. For f < 0 it is negative and the total is smaller in size.
**Carbon thermostat**: weathering and burial add up to CaSiO_{3} + CO_{2} → CaCO_{3} + SiO_{2}. Carbon dioxide holds steady when this removes as much each year as volcanoes add.

## How to do it

1. Start with a change, such as a little warming, and follow the chain of effects around to temperature again.
2. If the chain ends in more of the same change, the feedback is positive. If it ends in the opposite, it is negative.
3. To find the total, divide the first change by 1 − f.
4. Before you call on a process, compare its time with the question's. Snow and sea ice answer within seasons, great ice sheets over thousands of years, orbits over tens of thousands, and rock over hundreds of thousands.

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/example
title: Sea ice gives way to water
q: Sunlight brings 200 W to each square meter of a polar sea, averaged over the summer. (A watt, W, is one joule of energy a second.) Sea ice there reflects 60% of it, and open water reflects 6%. Count what is not reflected as absorbed, by the ice and the water under it or by the open water. How much is absorbed in each case? When warming melts the ice, is the feedback positive or negative?
steps:
- do: 'Sea with ice absorbs 1 − 0.60 = 0.40 of the light: 0.40 · 200 = 80 W.'
  because: What is not reflected is absorbed.
- do: 'Water absorbs 1 − 0.06 = 0.94 of it: 0.94 · 200 = 188 W.'
  because: Dark water sends little light back.
- do: The gain is 188 − 80 = 108 W for each square meter.
  because: The same sunlight now warms the sea instead of going back to space.
- do: 'Warmer, less ice, more light absorbed, warmer again: positive.'
  because: The chain ends in more of the change it began with.
a: |-
  Sea with ice: 80 W for each square meter
  Open water: 188 W for each square meter
  The feedback is positive.
check: 'Count what is reflected. With ice it is 0.60 · 200 = 120 W, and 120 + 80 = 200. With open water it is 0.06 · 200 = 12 W, and 12 + 188 = 200. Run the chain backward: cooler, more ice, less light absorbed, cooler again. That is the same feedback, and it is positive in both directions.'
```

## The trap

Reading positive as good and negative as bad. In a feedback, positive means that a change makes itself larger, whichever way it goes. The feedback that deepens an ice age is positive, and the one that keeps Earth livable is negative.

## Other ways to see it

```quarry-ways
- label: As three slow clocks
  text: Three features of Earth's motion change on their own schedules. Together they are the **Milankovitch cycles**. **Eccentricity** is how far the orbit is from a circle. **Tilt** is how far the axis leans, between about 22.1° and 24.5°. **Precession** is the slow turning of the axis and of the orbit, which together decide the season in which Earth is nearest the Sun. They barely change the year's total sunlight. They move it between seasons and between latitudes, and what counts for ice is the northern summer, when snow either melts or lasts.
  visual:
    kind: value_rows
    params:
      headings:
      - Cycle
      - What changes
      - Years, about
      rows:
      - - Eccentricity
        - orbit's shape
        - "100,000"
      - - Tilt
        - axis's lean
        - "41,000"
      - - Precession
        - season near Sun
        - "23,000"
      focus: []
    caption: Three clocks, each with its own period. The third runs at 19,000 to 23,000 years, with 23,000 the stronger beat.
- label: As a chain of smaller and smaller echoes
  text: 'Say the sky cools Earth by 1 degree, and each degree of cooling grows enough ice to cool it by another half degree. The half degree brings a quarter, the quarter an eighth, and so on: 1 + 0.5 + 0.25 + 0.125 + ⋯ closes in on 2. The feedback has doubled the nudge. If each echo pushed the other way instead, 1 − 0.5 + 0.25 − 0.125 + ⋯ would close in on 0.67, and the nudge would shrink.'
  visual:
    kind: fntable
    params:
      in: Echoes added
      out: Total cooling
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 1
      - 1.5
      - 1.75
      - 1.875
      - 1.9375
      - 1.96875
    caption: With each echo half as large as the last, the total closes in on 2 degrees.
- label: As a sink with the drain open
  text: Volcanoes are the tap and weathering is the drain. The level is the carbon dioxide in the air. The higher the level, the faster the drain runs, because a warmer, wetter world dissolves more rock. Open the tap wider and the level rises, but only until the drain keeps up again. Raise mountains of fresh rock, which widens the drain, and the level settles lower.
```

## Ways to say and write it

```quarry-forms
words: The total is the first change divided by one minus the feedback, as long as the feedback lies between −1 and 1.
sentence: A positive feedback makes a small change larger, and a negative feedback makes it smaller.
math:
- ΔT = [[ΔT_{0}|1 − f]]
- CaSiO_{3} + CO_{2} → CaCO_{3} + SiO_{2}
analogy: A microphone held near its own loudspeaker is a positive feedback; a thermostat on a heater is a negative one.
```

## Strategy

```quarry-strategy
title: Sorting out a feedback
steps:
- Write the chain with arrows, and mark each step as more or less.
- Judge only by where the chain ends, not by whether you like the result.
flow:
- ask: Does the chain start and end with the same kind of change, such as warmer and then warmer again?
  "yes": 'Positive feedback: it amplifies.'
  "no": Go on.
- ask: Does it end with the opposite change?
  "yes": 'Negative feedback: it steadies.'
  "no": The chain does not come back to temperature, so it is no feedback on temperature.
```

## Going further

```quarry-parts
- title: What the ice cores show
  plain: 'The picture holds real measurements of air from Antarctic ice. Carbon dioxide rises and falls with the ice ages. It is a feedback too: a colder sea takes up more carbon dioxide, less of it in the air means less warmth held in, and the cold deepens.'
  facts:
  - In the picture the air held about 190 ppm at 20,000 years ago, in the ice age, and about 280 ppm at 0. A swing of some 90 ppm goes with the change from ice age to warm time.
  - In the early ice ages, from about 2.6 million years ago, the cold spells came roughly every 41,000 years, the period of the tilt. Between about 1.2 million and 700,000 years ago the beat slowly changed to roughly 100,000 years. Why it changed is an open question.
  - The present level, about 423 ppm in 2024, lies far above every natural peak in the record.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Carbon dioxide in old air (ppm)
        data:
          values:
          - ka: 0
            c: 279
          - ka: 10
            c: 259
          - ka: 20
            c: 190
          - ka: 30
            c: 191
          - ka: 40
            c: 204
          - ka: 50
            c: 207
          - ka: 60
            c: 218
          - ka: 70
            c: 219
          - ka: 80
            c: 230
          - ka: 90
            c: 228
          - ka: 100
            c: 243
          - ka: 110
            c: 246
          - ka: 120
            c: 275
          - ka: 130
            c: 263
          - ka: 140
            c: 197
          - ka: 150
            c: 201
          - ka: 160
            c: 187
          - ka: 170
            c: 191
          - ka: 180
            c: 204
          - ka: 190
            c: 223
          - ka: 200
            c: 240
          - ka: 210
            c: 241
          - ka: 220
            c: 233
          - ka: 230
            c: 232
          - ka: 240
            c: 250
          - ka: 250
            c: 210
          - ka: 260
            c: 206
          - ka: 270
            c: 191
          - ka: 280
            c: 208
          - ka: 290
            c: 227
          - ka: 300
            c: 230
          - ka: 310
            c: 230
          - ka: 320
            c: 247
          - ka: 330
            c: 270
          - ka: 340
            c: 248
          - ka: 350
            c: 218
          - ka: 360
            c: 190
          - ka: 370
            c: 204
          - ka: 380
            c: 230
          - ka: 390
            c: 250
          - ka: 400
            c: 280
          - ka: 410
            c: 281
          - ka: 420
            c: 272
          - ka: 430
            c: 238
          - ka: 440
            c: 201
          - ka: 450
            c: 204
          - ka: 460
            c: 201
          - ka: 470
            c: 212
          - ka: 480
            c: 230
          - ka: 490
            c: 243
          - ka: 500
            c: 232
          - ka: 510
            c: 237
          - ka: 520
            c: 246
          - ka: 530
            c: 223
          - ka: 540
            c: 209
          - ka: 550
            c: 211
          - ka: 560
            c: 236
          - ka: 570
            c: 252
          - ka: 580
            c: 239
          - ka: 590
            c: 241
          - ka: 600
            c: 225
          - ka: 610
            c: 258
          - ka: 620
            c: 248
          - ka: 630
            c: 201
          - ka: 640
            c: 191
          - ka: 650
            c: 192
          - ka: 660
            c: 189
          - ka: 670
            c: 189
          - ka: 680
            c: 226
          - ka: 690
            c: 234
          - ka: 700
            c: 237
          - ka: 710
            c: 229
          - ka: 720
            c: 207
          - ka: 730
            c: 211
          - ka: 740
            c: 189
          - ka: 750
            c: 190
          - ka: 760
            c: 221
          - ka: 770
            c: 231
          - ka: 780
            c: 253
          - ka: 790
            c: 242
          - ka: 800
            c: 200
        mark: line
        encoding:
          x:
            field: ka
            type: quantitative
            title: Thousands of years ago
          "y":
            field: c
            type: quantitative
            title: CO2 (ppm)
            scale:
              domain:
              - 160
              - 300
    caption: Real data from Antarctic ice cores, averaged near each 10,000 years. The point at 0 is the time before the industrial age, about 280 ppm. Highs are warm times and lows are ice ages.
- title: Why the thermostat cannot hurry
  plain: The rock thermostat is thought to have helped keep Earth from freezing solid for good or boiling its seas away, even as the Sun slowly grew brighter. But it answers over hundreds of thousands of years.
  facts:
  - All the world's volcanoes together give off between about 0.13 and 0.44 billion metric tons of carbon dioxide a year. In steady times weathering removes about as much.
  - Burning coal, oil and gas and making cement released about 38 billion metric tons in 2024.
  - The sea takes up part of that within centuries. The last part waits for rock to weather.
  visual:
    kind: mermaid
    params:
      title: Around the thermostat
      source: |-
        flowchart TD
          A[More CO2 in the air] --> B[Warmer and wetter]
          B --> C[Rock weathers faster]
          C --> D[Limestone buries carbon]
          D --> E[Less CO2, cooler again]
    caption: Once around the thermostat takes hundreds of thousands of years.
```

## Common mistakes

```quarry-counter
- wrong: The Milankovitch cycles explain the warming of the last 150 years.
  why: The cycles take tens of thousands of years, and over 150 years they have hardly changed the sunlight at all.
  right: The recent warming follows the rise in carbon dioxide and other gases that people have added.
- wrong: Earth's thermostat will remove the extra carbon dioxide in time to help us.
  why: The rock part of the carbon cycle takes hundreds of thousands of years.
  right: The thermostat steadies the climate over geologic time, not over a human life.
- wrong: A positive feedback always runs away without end.
  why: If each echo is smaller than the last, with f between 0 and 1, the echoes add up to a fixed total.
  right: For f = 0.5 the total is twice the first change, and there it stops.
```

## Tips

- Trace the loop once. Same change: positive. Opposite change: negative.
- Longest to shortest: eccentricity 100,000, tilt 41,000, precession 23,000 years.
- Check a total with f = 0: with no feedback, ΔT = ΔT_{0}.

## Reminders

```quarry-remind
- skill: Radiometric dating and half-life
  text: 'After each half-life, half of what was there is left: [[1|2]], then [[1|4]], then [[1|8]].'
- skill: Earth resources and paleoclimate
  text: In deep-sea shells a high δ^{18}O points to an ice age and a low one to a warm time.
- skill: Weathering, soils, and sediments
  text: Rain that has taken up carbon dioxide is a weak acid and attacks silicate minerals.
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/ladder/rung-1-name-the-sign
  title: 'Rung 1: name the sign'
  q: Name the sign of each feedback. (a) Warmer air over the sea takes up more water vapor, and water vapor traps heat. (b) A warmer planet gives off more heat to space.
  steps:
  - do: '(a) Warmer, more vapor, more heat kept, warmer: positive.'
    because: The chain ends in the change it began with.
  - do: '(b) Warmer, more heat lost, cooler: negative.'
    because: The chain ends in the opposite change.
  a: |-
    (a) Positive
    (b) Negative
  check: Start each with cooling instead. (a) Cooler, less vapor, less heat kept, cooler. (b) Cooler, less heat lost, warmer. The signs stay the same.
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/ladder/rung-2-from-first-change-to-total
  title: 'Rung 2: from first change to total'
  q: A change in the orbit cools a region by 2 °C by itself. Ice adds 0.4 °C of cooling for every degree of cooling. How much does the region cool in all?
  steps:
  - do: ΔT_{0} = −2 °C and f = 0.4.
    because: The feedback adds 0.4 of a degree for each degree.
  - do: ΔT = [[−2|1 − 0.4]] = [[−2|0.6]] ≈ −3.3 °C.
    because: The total is the first change over 1 − f.
  a: About 3.3 °C of cooling
  check: 'Add the echoes: 2 + 0.8 + 0.32 + 0.128 + 0.051 + ⋯, which comes to about 3.3.'
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/ladder/rung-3-which-clock-fits
  title: 'Rung 3: which clock fits?'
  q: The table gives five warm times read from the sea-floor record of the last lesson, where δ^{18}O was lowest. What is the average time between them, and which Milankovitch cycle is closest?
  visual:
    kind: fntable
    params:
      in: Thousand years ago
      out: δ18O (‰)
      x:
      - 0
      - 120
      - 240
      - 330
      - 410
      "y":
      - 3.23
      - 3.27
      - 3.44
      - 3.3
      - 3.15
    caption: Five lows in the sea-floor record, each a warm time.
    given: true
  steps:
  - do: The times span 410 − 0 = 410 thousand years.
    because: Go from the first warm time to the last.
  - do: 'Five warm times have four gaps between them: 410 ÷ 4 = 102.5 thousand years.'
    because: Count gaps, not points.
  - do: The closest cycle is eccentricity, about 100,000 years.
    because: Tilt takes 41,000 and precession 23,000.
  a: |-
    About 102,500 years
    Eccentricity
  check: The four gaps are 120, 120, 90 and 80 thousand years, and they add to 410. They are uneven, so a match of averages is a hint, not a proof.
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/ladder/rung-4-volcanoes-and-people
  title: 'Rung 4: volcanoes and people'
  q: Volcanoes give off between 0.13 and 0.44 billion metric tons of carbon dioxide a year. Burning coal, oil and gas and making cement gave off about 38 billion in 2024. How many years of volcanoes does that one year equal?
  steps:
  - do: 'With the high estimate: [[38|0.44]] ≈ 86 years.'
    because: One year of people over one year of volcanoes.
  - do: 'With the low estimate: [[38|0.13]] ≈ 292 years.'
    because: The smaller the volcanic flow, the more years it needs.
  a: Between about 86 and about 292 years of volcanoes
  check: "0.44 · 86 ≈ 38, and 0.13 · 292 ≈ 38."
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/ladder/rung-5-how-long-the-rock-takes
  title: 'Rung 5: how long the rock takes'
  q: Suppose rock weathering removes extra carbon dioxide the way decay removes a radioactive isotope, with a half-life of 100,000 years. What share is left after 300,000 years? What share is removed in the first 100 years?
  steps:
  - do: 'After 300,000 years, three halvings: ([[1|2]])³ = [[1|8]] = 12.5%.'
    because: Half is left after 100,000 years, half of that after the next 100,000, and so on.
  - do: "100 years is [[100|100,000]] = 0.001 of a half-life."
    because: Compare the time asked about with the half-life.
  - do: 'Left after 100 years: ([[1|2]])^{0.001} ≈ 0.9993, so about 0.07% is removed.'
    because: The same rule with a small exponent.
  a: "12.5% is left after 300,000 years.\nAbout 0.07% is removed in the first 100 years."
  check: 'Go backward: 0.9993 to the power 1,000 is about 0.5, one half-life. And three halvings of 100% are 50%, 25% and 12.5%.'
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/flash/name-the-three-milankovitch-cycles-and
  q: Name the three Milankovitch cycles and their periods.
  a: Eccentricity, about 100,000 years; tilt, about 41,000; precession, about 23,000.
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/flash/a-first-warming-of-1-c
  q: A first warming of 1 °C meets a feedback with f = 0.5. What is the total?
  a: "2 °C, because 1 ÷ (1 − 0.5) = 2."
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/flash/less-ice-leads-to-more-sunlight
  q: Less ice leads to more sunlight absorbed, which melts more ice. Positive or negative?
  a: Positive, because the change makes itself larger.
- id: geology/surface-water-resources-and-climate/ice-age-cycles-and-the-carbon-thermostat/flash/what-takes-carbon-dioxide-out-of
  q: What takes carbon dioxide out of the air over hundreds of thousands of years?
  a: The weathering of silicate rock, followed by the burial of the carbon as limestone.
```
