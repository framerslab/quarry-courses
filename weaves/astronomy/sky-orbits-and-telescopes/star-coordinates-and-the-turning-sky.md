---
id: "6453c678-f141-55f1-b6ab-d3e3315a8785"
slug: star-coordinates-and-the-turning-sky
title: Star coordinates and the turning sky
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Star coordinates and the turning sky

## In plain words

Lie on your back in a dark field and the sky looks like the inside of a huge bowl with the stars stuck to it. Astronomers complete the bowl to a full ball around Earth and call it the **celestial sphere**. The ball is not real, because the stars lie at very different distances. It is a good map all the same: to point at a star you need only its direction. Through the night the whole ball seems to turn from east to west. What really turns is Earth, from west to east. Two points of the sky stay still, one above each of Earth's poles. They are the **celestial poles**, and halfway between them, above Earth's equator, runs the **celestial equator**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Height of three stars (degrees)
    data:
      values:
      - h: -12
        alt: 10
      - h: -11
        alt: 10.8
      - h: -10
        alt: 13
      - h: -9
        alt: 16.6
      - h: -8
        alt: 21.4
      - h: -7
        alt: 27.2
      - h: -6
        alt: 33.8
      - h: -5
        alt: 41
      - h: -4
        alt: 48.4
      - h: -3
        alt: 55.8
      - h: -2
        alt: 62.7
      - h: -1
        alt: 67.9
      - h: 0
        alt: 70
      - h: 1
        alt: 67.9
      - h: 2
        alt: 62.7
      - h: 3
        alt: 55.8
      - h: 4
        alt: 48.4
      - h: 5
        alt: 41
      - h: 6
        alt: 33.8
      - h: 7
        alt: 27.2
      - h: 8
        alt: 21.4
      - h: 9
        alt: 16.6
      - h: 10
        alt: 13
      - h: 11
        alt: 10.8
      - h: 12
        alt: 10
    layer:
    - mark: line
      encoding:
        x:
          field: h
          type: quantitative
          title: Hours from highest point
          scale:
            domain:
            - -12
            - 12
        "y":
          field: alt
          type: quantitative
          title: Height (degrees)
          scale:
            domain:
            - 0
            - 90
    - mark: line
      data:
        values:
        - h: -6.57
          alt: 0
        - h: -6
          alt: 6.4
        - h: -5
          alt: 17.9
        - h: -4
          alt: 29.3
        - h: -3
          alt: 40.2
        - h: -2
          alt: 49.9
        - h: -1
          alt: 57.2
        - h: 0
          alt: 60
        - h: 1
          alt: 57.2
        - h: 2
          alt: 49.9
        - h: 3
          alt: 40.2
        - h: 4
          alt: 29.3
        - h: 5
          alt: 17.9
        - h: 6
          alt: 6.4
        - h: 6.57
          alt: 0
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: alt
          type: quantitative
    - mark: line
      data:
        values:
        - h: -4.81
          alt: 0
        - h: -4
          alt: 8.1
        - h: -3
          alt: 16.8
        - h: -2
          alt: 23.8
        - h: -1
          alt: 28.4
        - h: 0
          alt: 30
        - h: 1
          alt: 28.4
        - h: 2
          alt: 23.8
        - h: 3
          alt: 16.8
        - h: 4
          alt: 8.1
        - h: 4.81
          alt: 0
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: alt
          type: quantitative
    - mark: text
      data:
        values:
        - h: 0
          alt: 70
          label: Dec +60°
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: alt
          type: quantitative
        text:
          field: label
    - mark:
        type: text
        dy: 16
      data:
        values:
        - h: 0
          alt: 60
          label: Dec +10°
        - h: 0
          alt: 30
          label: Dec −20°
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: alt
          type: quantitative
        text:
          field: label
caption: 'Three stars watched from 40° north, from 12 hours before to 12 hours after their highest point. The star at +60° never sets: it moves between 10° and 70°. The star at +10° climbs to 60°. The star at −20° reaches only 30° and is up for less than 10 hours. A curve ends where its star is on the horizon.'
```

![Height of three stars (degrees). Height (degrees) by Hours from highest point. Solid line: from 10 at −12 up to 70 at 0 and down to 10 at 12. Dashed line: from 0 at −6.57 up to 60 at 0 and down to 0 at 6.57. Dotted line: from 0 at −4.81 up to 30 at 0 and down to 0 at 4.81. Marked: Dec +60°, Dec +10° and Dec −20°.](./assets/diagrams/star-coordinates-and-the-turning-sky-picture-1.svg)

## Why it works

Why does the pole stand as high as your latitude? At Earth's North Pole, latitude 90°, the celestial pole is overhead. For each degree you travel south, the point overhead moves 1° away from the celestial pole. So at latitude φ the pole lies 90° − φ from overhead. From overhead down to the horizon is 90°, which leaves φ for the pole. A star works the same way. The point overhead has declination φ. The star has declination δ, so at its highest it lies |φ − δ| from overhead, and 90° − |φ − δ| is left above the horizon. Half a turn later it is at its lowest. The point straight below your feet has declination −φ and lies 90° under the horizon. The star is then |φ + δ| from that point, which puts it at |φ + δ| − 90°.

## The rule

A star's place is its declination δ, from −90° to +90°, and its right ascension, from 0 h to 24 h, with 1 h = 15°. Seen from latitude φ, its highest altitude is 90° − |φ − δ| and its lowest is |φ + δ| − 90°. These hold with the slight bending of light by the air left out.

## How to do it

1. Write your latitude φ and the star's declination δ with their signs: north plus, south minus.
2. For the highest altitude, subtract, leave off a minus sign, and take the result away from 90°.
3. For the lowest altitude, add, leave off a minus sign, and take away 90°.
4. Read the two numbers. If the lowest is above 0°, the star never sets. If the highest is below 0°, it never rises. With one on each side of 0°, it rises and sets. At exactly 0° it only touches the horizon.
5. To turn right ascension into degrees, write it in hours as a decimal and multiply by 15.

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/example
title: A bright star low in the south
q: The bright star Fomalhaut has declination −29.5°. How high does it climb seen from latitude 52° north, in which direction is it then, and does it set?
steps:
- do: φ − δ = 52° − (−29.5°) = 81.5°.
  because: Taking away a negative number adds. The star passes 81.5° from the point overhead.
- do: 'Highest altitude: 90° − 81.5° = 8.5°, due south.'
  because: δ is less than φ, so the star crosses the meridian on the south side.
- do: 'Lowest altitude: |52° + (−29.5°)| − 90° = 22.5° − 90° = −67.5°.'
  because: Below 0° means below the horizon, so the star sets.
a: "8.5° above the southern horizon; it sets"
check: The celestial equator crosses the meridian at 90° − 52° = 38°. The star lies 29.5° south of it, and 38° − 29.5° = 8.5°. From 52° north only stars within 52° of the north celestial pole never set, and this one is 90° + 29.5° = 119.5° from it.
```

## The trap

Mixing up the two kinds of minutes. One minute of right ascension is one minute of turning, which is 15 arcminutes on the celestial equator. A minute of declination is 1 arcminute. The signs tell them apart: 14 h 40 min is a right ascension, 14° 40′ is an angle in degrees.

## Other ways to see it

```quarry-ways
- label: A globe inside a globe
  text: Put a small globe of Earth inside a large clear ball. Pump Earth's equator and its poles outward until they touch the ball. You get the celestial equator and the celestial poles. Now paint the stars on the ball. A star that passes straight over a town on Earth's equator sits on the celestial equator.
- label: A long photograph
  text: Point a camera at the celestial pole and leave the shutter open for an hour. Every star draws a piece of a circle around that one still point. Measured from the still point, each piece spans 15°, because Earth turns by 360° in about 24 hours. Stars close to the point draw short pieces and stars far from it long ones. In the northern sky the star Polaris stands less than 1° from that point.
```

## Going further

```quarry-parts
- title: A star's address
  plain: 'A town has a latitude and a longitude. A star has a **declination** and a **right ascension**. Declination (Dec, written δ) says how many degrees the star lies north or south of the celestial equator. Right ascension (RA) says how far around it lies, counted toward the east from one agreed point: the place where the Sun crosses the celestial equator at the March equinox, about 20 March.'
  facts:
  - Declination runs from −90° at the south celestial pole through 0° on the celestial equator to +90° at the north celestial pole.
  - Right ascension is counted in hours, 24 h for the full circle. Along the celestial equator 1 h of RA is 15°, 1 min is 15′ and 1 s is 15″.
  - The hours are practical. If a star with RA 5 h is at its highest now, a star with RA 7 h will be at its highest about 2 hours later.
  visual:
    kind: value_rows
    params:
      headings:
      - On Earth
      - On the sky
      rows:
      - - latitude
        - declination
      - - longitude
        - right ascension
      focus: []
    caption: Two angles for a town, two angles for a star.
- title: Your own horizon
  plain: '**Altitude** is a star''s height above your horizon in degrees: 0° on the horizon, 90° straight overhead. The line that runs over the sky from due north through the point overhead to due south is your **meridian**, and you can think of it as going on below the horizon, all the way around. A star crosses this circle twice in one turn: once at its highest and, half a turn later, at its lowest. Which altitudes those are depends on two numbers only: your latitude φ and the star''s declination δ. South latitudes and south declinations are negative.'
  facts:
  - 'The celestial pole of your half of Earth stands |φ| above the horizon: as many degrees as your latitude, without its sign.'
  - 'Highest altitude = 90° − |φ − δ|. The bars mean: leave off a minus sign. If δ is less than φ, the star is due south at that moment. If δ is greater than φ, it is due north. If the two are equal, it is straight overhead.'
  - Lowest altitude = |φ + δ| − 90°. If this is above 0°, the star never sets. If the highest altitude is below 0°, the star never rises.
  visual:
    kind: angle
    params:
      deg: 40
      hi: term
      label: "40°"
    caption: Seen from 40° north. The level side points to the horizon due north, and the raised side points to the north celestial pole, 40° up.
- title: Why the stars come earlier each night
  plain: From one noon to the next takes 24 hours on average. From one highest point of a star to its next takes only 23 hours 56 minutes 4 seconds. That is the time Earth needs for one full turn, and it is called a **sidereal day**. While Earth turns once, it also moves about 1° along its path around the Sun, so it must turn about 1° more before the Sun is back in the same place. One degree of turning takes 4 minutes.
  facts:
  - A star reaches its highest point 3 min 56 s earlier each day by your clock. If it rises and sets where you are, it does both earlier by the same amount.
  - In a month that adds up to about 2 hours, and in a year to a full day. This is why each season has its own evening stars.
```

## Common mistakes

```quarry-counter
- wrong: The North Star is the brightest star in the sky.
  why: Polaris is famous for its place, close to the north celestial pole. Dozens of stars are brighter.
  right: In the northern half of Earth, find Polaris by looking due north, about as many degrees up as your latitude.
- wrong: Two stars that look close together on the celestial sphere are close together in space.
  why: The sphere shows directions only. One of the two may be a hundred times as far away as the other.
  right: A place on the celestial sphere says where to look, not how far.
```

## Tips

- A fist held at arm's length is about 10° wide. Four fists above the northern horizon is where the pole stands at 40° north.
- At the equator both poles lie on the horizon, and every star away from those two points rises and sets. At a pole no star does either.

## Reminders

```quarry-remind
- skill: Subtracting a negative number
  text: 'Two minus signs in a row make a plus: 52 − (−29.5) = 52 + 29.5 = 81.5.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/ladder/rung-1-the-still-point-in-the-south
  title: 'Rung 1: the still point in the south'
  q: You are at latitude 37° south. Which celestial pole can you see, and how high does it stand?
  steps:
  - do: You see the south celestial pole, due south.
    because: It is above Earth's South Pole, and you are in the southern half.
  - do: It stands 37° above the horizon.
    because: The pole's altitude equals the latitude without its sign.
  a: the south celestial pole, 37° above the southern horizon
  check: The pole has δ = −90° and φ = −37°, so its altitude is 90° − |−37° + 90°| = 90° − 53° = 37°.
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/ladder/rung-2-hours-into-degrees
  title: 'Rung 2: hours into degrees'
  q: A star's right ascension is 14 h 40 min. How many degrees east of the starting point is that?
  steps:
  - do: "14 h 40 min = 14 + [[40|60]] h ≈ 14.667 h."
    because: An hour of right ascension has 60 minutes.
  - do: "14.667 × 15° ≈ 220°."
    because: Each hour is 15°.
  a: "220°"
  check: 'Do the parts separately: 14 × 15° = 210°, and 40 min is two thirds of 15°, which is 10°. Together 220°.'
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/ladder/rung-3-does-it-ever-set
  title: 'Rung 3: does it ever set'
  q: The star Capella has declination +46°. Seen from latitude 47° north, what are its highest and its lowest altitude, and does it set?
  steps:
  - do: 'Highest: 90° − |47° − 46°| = 89°.'
    because: It passes 1° from the point overhead.
  - do: 'Lowest: |47° + 46°| − 90° = 93° − 90° = 3°.'
    because: Twelve hours later it crosses the meridian again, below the pole.
  - do: "3° is above the horizon, so it does not set."
    because: Even its lowest point is above 0°.
  a: highest 89°, lowest 3°; it never sets
  check: Capella is 90° − 46° = 44° from the pole, and the pole stands at 47°. So its lowest point is at 47° − 44° = 3°. Its highest is 47° + 44° = 91° from the northern horizon, which is 89° from the southern one.
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/ladder/rung-4-a-month-later
  title: 'Rung 4: a month later'
  q: Tonight a star crosses your meridian at 10:00 in the evening. At what clock time does it cross 30 days from now, if your clocks are not changed in between?
  steps:
  - do: Each day the crossing comes 3 min 56 s = 236 s earlier.
    because: Earth's full turn takes 23 h 56 min 4 s, not 24 h.
  - do: "30 × 236 s = 7,080 s = 118 min = 1 h 58 min."
    because: The daily gain adds up. 7,080 ÷ 60 = 118.
  - do: "10:00 minus 1 h 58 min is 8:02 in the evening."
    because: Earlier means you take the time away.
  a: about 8:02 in the evening
  check: In 365 days the gain is 365 × 3.93 min ≈ 1,434 min, nearly a full day of 1,440, so in a twelfth of a year it is about 2 hours.
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/flash/how-many-degrees-is-one-hour
  q: How many degrees is one hour of right ascension?
  a: "15°, because 360° ÷ 24 = 15°."
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/flash/from-55-north-how-high-does
  q: From 55° north, how high does a star on the celestial equator climb?
  a: "35°, because δ = 0° and 90° − 55° = 35°."
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/flash/why-does-a-star-rise-about
  q: Why does a star rise about 4 minutes earlier each day?
  a: Earth turns once in 23 h 56 min. It needs about 4 minutes more to bring the Sun back, because it has moved about 1° around the Sun.
- id: astronomy/sky-orbits-and-telescopes/star-coordinates-and-the-turning-sky/flash/celestial-poles
  q: Celestial poles
  a: Two points of the sky stay still, one above each of Earth's poles.
```
