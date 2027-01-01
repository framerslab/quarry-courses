---
id: f7230cc1-1195-5b4d-93d8-56180797efcb
slug: celestial-sphere-and-seasons
title: The Sun's yearly path and the seasons
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The Sun's yearly path and the seasons

## In plain words

Being closer to the Sun is not what makes summer. The seasons come from a lean. The axis Earth spins on leans 23.4° away from upright, and it points the same way all year while Earth goes around the Sun. So for some months your half of Earth leans toward the Sun, and six months later it leans away. When it leans toward the Sun, the Sun climbs high, its light comes down steeply, and the days are long. That is summer. When it leans away, the Sun stays low, its light is spread thin, and the days are short. That is winter. The two halves take turns: June brings summer to the north and winter to the south.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: The Sun's declination (degrees)
    data:
      values:
      - t: 0
        dec: 0
      - t: 15
        dec: 5.8
      - t: 30
        dec: 11.3
      - t: 45
        dec: 16.1
      - t: 60
        dec: 19.9
      - t: 75
        dec: 22.4
      - t: 93
        dec: 23.4
      - t: 105
        dec: 22.9
      - t: 120
        dec: 20.9
      - t: 135
        dec: 17.6
      - t: 150
        dec: 13.3
      - t: 165
        dec: 8.1
      - t: 180
        dec: 2.5
      - t: 186.4
        dec: 0
      - t: 195
        dec: -3.3
      - t: 210
        dec: -9
      - t: 225
        dec: -14.2
      - t: 240
        dec: -18.6
      - t: 255
        dec: -21.7
      - t: 276
        dec: -23.4
      - t: 285
        dec: -23.1
      - t: 300
        dec: -21.3
      - t: 315
        dec: -17.9
      - t: 330
        dec: -13.3
      - t: 345
        dec: -7.9
      - t: 360
        dec: -2.1
      - t: 365
        dec: -0.1
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Days after 20 March
          scale:
            domain:
            - 0
            - 365
        "y":
          field: dec
          type: quantitative
          title: Declination (degrees)
          scale:
            domain:
            - -30
            - 30
    - mark: text
      data:
        values:
        - t: 93
          dec: 23.4
          label: June solstice
        - t: 276
          dec: -23.4
          label: Dec solstice
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: dec
          type: quantitative
        text:
          field: label
caption: The Sun's declination through one year, counted from the March equinox. It is 23.4° north of the celestial equator at the June solstice, 93 days later, and 23.4° south of it at the December solstice. It crosses 0° at the two equinoxes. The second one comes after 186 days, a little more than half a year, because Earth moves a little more slowly around July.
```

![The Sun's declination (degrees). Declination (degrees) by Days after 20 March. From 0 at 0 up to 23.4 at 93, down to −23.4 at 276 and up to −0.1 at 365. Marked: June solstice and Dec solstice.](./assets/diagrams/celestial-sphere-and-seasons-picture-1.svg)

## Why it works

Two things change together. The first is the slant. A beam with a cross-section of 1 square meter that comes in at altitude h covers [[1|sin h]] square meters of level ground, so each square meter gets sin h of it. The second is the time the Sun is up. Distance cannot be the reason. Earth is nearest to the Sun in early January, at 147.1 million km, and farthest in early July, at 152.1 million km. That makes January's sunlight only about 7% stronger, and it does so for both halves of Earth at once, while their seasons are opposite.

## The rule

At latitude φ, on a day when the Sun's declination is δ, the noon Sun stands at altitude h = 90° − |φ − δ|. At that moment level ground gets sin h times the light that a surface facing the Sun gets, with the air left out, or none if h is below 0°. Noon here means the moment the Sun is highest and midnight the moment it is lowest. A clock can be off from both by an hour or more. The declination δ is 0° at the **equinoxes** (about 20 March and 23 September), +23.4° at the June **solstice** (about 21 June) and −23.4° at the December solstice (about 21 December).

## How to do it

1. Write your latitude φ with its sign, south minus.
2. Take the Sun's declination δ for the day: +23.4°, 0° or −23.4° for the four special days, or read it from the curve.
3. Work out h = 90° − |φ − δ|. If h comes out below 0°, the Sun stays below the horizon all day.
4. To compare the noon light on level ground on two days with the Sun up, divide the two values of sin h. This leaves out the change in Earth's distance, which makes a difference of 7% at most.

## Table

```quarry-table
head:
- Place
- Latitude
- What the tilt does there
rows:
- - Equator
  - "0°"
  - The noon Sun is overhead at the equinoxes. Every day lasts about 12 hours.
- - Tropic of Cancer
  - "23.4° N"
  - The noon Sun is overhead at the June solstice, and never north of here.
- - Tropic of Capricorn
  - "23.4° S"
  - The noon Sun is overhead at the December solstice, and never south of here.
- - Arctic Circle
  - "66.6° N"
  - The Sun touches the horizon but does not set at the June solstice.
- - Antarctic Circle
  - "66.6° S"
  - The Sun touches the horizon but does not set at the December solstice.
```

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/example
title: Two noons in the south
q: A town lies at latitude 34° south. How high is the noon Sun at the December solstice and at the June solstice, and how many times as much noon light does level ground get in December as in June? Leave out the air and the change in Earth's distance.
steps:
- do: 'December: φ − δ = −34° − (−23.4°) = −10.6°, so h = 90° − 10.6° = 79.4°.'
  because: South is minus for the town and for the Sun.
- do: 'June: φ − δ = −34° − 23.4° = −57.4°, so h = 90° − 57.4° = 32.6°.'
  because: Now the Sun is in the northern half of the sky and the town in the south.
- do: '[[sin 79.4°|sin 32.6°]] = [[0.983|0.539]] ≈ 1.82.'
  because: Level ground gets sin h of the light.
a: "79.4° in December and 32.6° in June\nabout 1.8 times as much light in December"
check: The middle of the two altitudes is (79.4° + 32.6°) ÷ 2 = 56°, the noon altitude at the equinoxes, 90° − 34°. And a beam of 1 m² is spread over 1 ÷ 0.983 ≈ 1.02 m² in December and 1 ÷ 0.539 ≈ 1.86 m² in June, and 1.86 ÷ 1.02 ≈ 1.82.
```

## The trap

Dropping the sign of a southern latitude. For 34° south in December, 90° − |34° + 23.4°| gives 32.6°, a winter height for a summer day. Write φ = −34° first, then subtract.

## Other ways to see it

```quarry-ways
- label: From inside the celestial sphere
  text: The stars behind the Sun change slowly, because we see it from a moving Earth. In a year the Sun creeps eastward once around the celestial sphere, along a circle called the **ecliptic**. The ecliptic is tilted 23.4° to the celestial equator, by the same lean. So the Sun's right ascension grows by 24 h in a year, about 2 h or 30° a month. Its declination rises and falls like a sine wave, from +23.4° at the June solstice to −23.4° at the December solstice and back.
- label: A flashlight on a table
  text: Take a flashlight with a narrow beam that hardly spreads. Shine it straight down on a table and you get a small bright circle. Tilt it, and the same light covers a longer, dimmer patch. At a slant of 30° above the table the patch is twice as large, so each spot gets half as much light. Low winter sunlight is the tilted flashlight.
- label: One town, three noons
  text: At latitude 46° north the noon Sun stands more than three times as high in June as in December, and the June day is about 7 hours longer. Steep light for many hours warms the ground well. Slanted light for a few hours warms it far less.
  visual:
    kind: value_rows
    params:
      headings:
      - Day
      - Noon Sun
      - Daylight
      rows:
      - - June solstice
        - "67.4°"
        - "15.5 h"
      - - equinoxes
        - "44°"
        - "12 h"
      - - Dec solstice
        - "20.6°"
        - "8.5 h"
      focus: []
    caption: Latitude 46° north. The daylight is worked out from the geometry alone. The bending of light by the air and the width of the Sun add some minutes.
```

## Common mistakes

```quarry-counter
- wrong: In the north it is hot in July because Earth is closest to the Sun then.
  why: In early July Earth is at its farthest. And a change of distance would give both halves summer in the same months.
  right: July is hot in the north because the north then leans toward the Sun.
- wrong: At noon the Sun is straight overhead.
  why: That needs h = 90°, so φ must equal δ, and δ never leaves the stretch from −23.4° to +23.4°.
  right: Only on the two tropics and between them is the Sun ever overhead. Everywhere else the noon Sun is lower.
- wrong: At the equinoxes Earth stands upright.
  why: The lean never goes away. In March and September the axis leans sideways, neither toward the Sun nor away from it.
  right: At an equinox both halves are lit alike, and day and night each last about 12 hours.
```

## Tips

- Between the solstices the noon Sun moves by 2 × 23.4° = 46.8° in every place outside the tropics.
- The warmest weeks usually come after the summer solstice, because land and sea keep taking in more heat than they give off for a while.

## Reminders

```quarry-remind
- skill: Star coordinates
  text: A body with declination δ reaches 90° − |φ − δ| at its highest. The Sun follows the same rule as a star.
- skill: Sine of an angle
  text: 'In a right triangle, sine is the side opposite the angle divided by the longest side. It is 0 at 0°, 0.5 at 30° and 1 at 90°. For other angles use a calculator set to degrees: sin 32.6° ≈ 0.539.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/ladder/rung-1-an-equinox-noon
  title: 'Rung 1: an equinox noon'
  q: How high is the noon Sun at an equinox at latitude 61° north?
  steps:
  - do: At an equinox δ = 0°.
    because: The Sun is crossing the celestial equator.
  - do: h = 90° − |61° − 0°| = 29°.
    because: Put both numbers into the rule.
  a: "29°"
  check: 'The celestial equator crosses the meridian as far below the overhead point as the latitude: 61° below 90° is 29°.'
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/ladder/rung-2-the-midnight-sun
  title: 'Rung 2: the midnight Sun'
  q: At latitude 72° north, does the Sun rise at the December solstice? How high is it at midnight at the June solstice?
  steps:
  - do: 'December noon: h = 90° − |72° + 23.4°| = 90° − 95.4° = −5.4°.'
    because: δ = −23.4°. Even at its highest the Sun is below the horizon.
  - do: 'June midnight: |72° + 23.4°| − 90° = 95.4° − 90° = 5.4°.'
    because: At midnight the Sun is at its lowest, so use the rule for the lowest altitude, |φ + δ| − 90°.
  a: |-
    No, it stays 5.4° below the horizon at noon.
    In June it stands 5.4° above the horizon at midnight.
  check: "72° is 5.4° north of the Arctic Circle at 66.6°, and both answers are 5.4° past the horizon."
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/ladder/rung-3-a-flat-solar-panel
  title: 'Rung 3: a flat solar panel'
  q: A solar panel lies flat on a roof at latitude 50° north. Leave out the air and the change in Earth's distance. How many times as much sunlight falls on it at noon at the June solstice as at noon at the December solstice?
  steps:
  - do: 'June: h = 90° − 26.6° = 63.4°. December: h = 90° − 73.4° = 16.6°.'
    because: "50° − 23.4° = 26.6° and 50° + 23.4° = 73.4°."
  - do: sin 63.4° ≈ 0.894 and sin 16.6° ≈ 0.286.
    because: A flat panel gets sin h of the light, like level ground.
  - do: '[[0.894|0.286]] ≈ 3.13.'
    because: Divide to compare.
  a: about 3.1 times as much
  check: The beam that fills 1 m² facing the Sun is spread over 1 ÷ 0.894 ≈ 1.12 m² in June and 1 ÷ 0.286 ≈ 3.50 m² in December, and 3.50 ÷ 1.12 ≈ 3.13.
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/ladder/rung-4-where-am-i
  title: 'Rung 4: where am I'
  q: A sailor measures the noon Sun at the June solstice. It stands 68° above the southern horizon. What is the ship's latitude?
  steps:
  - do: The Sun is 90° − 68° = 22° from the point overhead.
    because: Overhead is 90° above the horizon.
  - do: The Sun is toward the south, so φ − 23.4° = 22°.
    because: When δ is less than φ, the noon Sun is due south, and φ − δ is positive.
  - do: φ = 45.4°.
    because: Add 23.4° to both sides.
  a: "45.4° north"
  check: "90° − |45.4° − 23.4°| = 90° − 22° = 68°, and 45.4° is greater than 23.4°, so the Sun is due south."
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/flash/what-makes-the-seasons
  q: What makes the seasons?
  a: Earth's axis leans 23.4° and points the same way all year, so each half of Earth in turn gets steep light and long days.
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/flash/in-which-month-is-earth-nearest
  q: In which month is Earth nearest to the Sun?
  a: January, in the northern winter.
- id: astronomy/sky-orbits-and-telescopes/celestial-sphere-and-seasons/flash/how-much-light-does-level-ground
  q: How much light does level ground get when the Sun is 30° high, compared with a surface that faces the Sun?
  a: Half as much, because sin 30° = 0.5.
```
