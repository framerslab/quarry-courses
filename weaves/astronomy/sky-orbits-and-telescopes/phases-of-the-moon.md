---
id: "24e86d9e-fc44-5675-b035-73bbdb913d19"
slug: phases-of-the-moon
title: Phases of the Moon
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Phases of the Moon

## In plain words

In a dark room with one lamp, hold a ball at arm's length, a little above your head. The lamp lights half of the ball, whatever you do. Now turn slowly on the spot. You see a thin bright edge, then a half disk, then a full disk, and back again. The Moon's **phases** are the same thing. The Sun lights one half of the Moon, and as the Moon goes around us we see that half from different sides. At **new Moon** the Moon is on the Sun's side of us, and its lit half faces away. Two weeks later, at **full Moon**, it is opposite the Sun, and its lit half faces us. The whole round takes 29.5 days on average, a **synodic month**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Lit part of the Moon (%)
    data:
      values:
      - t: 0
        lit: 0
      - t: 1
        lit: 1.1
      - t: 2
        lit: 4.5
      - t: 3
        lit: 9.8
      - t: 4
        lit: 17
      - t: 5
        lit: 25.7
      - t: 6
        lit: 35.5
      - t: 7
        lit: 45.9
      - t: 8
        lit: 56.6
      - t: 9
        lit: 66.9
      - t: 10
        lit: 76.4
      - t: 11
        lit: 84.8
      - t: 12
        lit: 91.6
      - t: 13
        lit: 96.5
      - t: 14
        lit: 99.3
      - t: 15
        lit: 99.9
      - t: 16
        lit: 98.3
      - t: 17
        lit: 94.5
      - t: 18
        lit: 88.6
      - t: 19
        lit: 81
      - t: 20
        lit: 72.1
      - t: 21
        lit: 62.1
      - t: 22
        lit: 51.6
      - t: 23
        lit: 41
      - t: 24
        lit: 30.8
      - t: 25
        lit: 21.5
      - t: 26
        lit: 13.5
      - t: 27
        lit: 7.1
      - t: 28
        lit: 2.6
      - t: 29
        lit: 0.3
      - t: 29.5
        lit: 0
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Days after new Moon
          scale:
            domain:
            - 0
            - 29.5
        "y":
          field: lit
          type: quantitative
          title: Lit part (%)
          scale:
            domain:
            - 0
            - 115
    - mark: text
      data:
        values:
        - t: 7.38
          lit: 50
          label: "1st quarter"
        - t: 14.77
          lit: 100
          label: full
        - t: 22.15
          lit: 50
          label: "3rd quarter"
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: lit
          type: quantitative
        text:
          field: label
caption: The part of the Moon's disk that is lit, from one new Moon to the next. It passes 50% at first quarter, near day 7, and at third quarter, near day 22. It is 100% at full Moon, near day 15. The real curve is slightly uneven, because the Moon's speed changes a little.
```

![Lit part of the Moon (%). Lit part (%) by Days after new Moon. From 0 at 0 up to 99.9 at 15 and down to 0 at 29.5. Marked: 1st quarter, full and 3rd quarter.](./assets/diagrams/phases-of-the-moon-picture-1.svg)

## Why it works

Measured against the stars, the Moon goes around Earth in 27.32 days, so it moves east by 360° ÷ 27.32 ≈ 13.18° a day. The Sun also moves east against the stars, by 360° ÷ 365.25 ≈ 0.99° a day, because we circle it. A phase depends on how far the Moon stands east of the Sun, counted eastward all the way around from 0° to 360°. That angle grows by 13.18° − 0.99° = 12.19° a day. To gain a full 360° takes 360° ÷ 12.19° ≈ 29.53 days. Divide every term by 360° and you have a rule for anything that laps something else.

## The rule

The phase is set by the Moon's angle east of the Sun: 0° new, 90° first quarter, 180° full, 270° third quarter. The angle grows by about 12.2° a day. If two bodies go around the same way in periods P_{fast} and P_{slow}, the fast one laps the slow one every S, with [[1|S]] = [[1|P_{fast}]] − [[1|P_{slow}]].

## How to do it

1. Count the days since new Moon and multiply by 12.2° to get the Moon's angle east of the Sun.
2. Name the phase from the angle. Between 0° and 180° the lit part grows, and the Moon is **waxing**. Between 180° and 360° it shrinks, and the Moon is **waning**.
3. Less than half lit is a **crescent**, more than half is **gibbous**.
4. For its hours, divide the angle by 15°. The Moon rises, stands highest and sets about that many hours after the Sun. The table does this for a day on which the Sun rises at 6 am and sets at 6 pm. It is a rough clock: the Moon does not follow the Sun's path exactly, so the real times can differ by an hour or two, and by more far from the equator.

## Table

```quarry-table
head:
- Phase
- Day
- Angle east of the Sun
- Lit
- Rises
- Highest
- Sets
rows:
- - New Moon
  - "0"
  - "0°"
  - "0%"
  - "6 am"
  - noon
  - "6 pm"
- - Waxing crescent
  - "3.7"
  - "45°"
  - "15%"
  - "9 am"
  - "3 pm"
  - "9 pm"
- - First quarter
  - "7.4"
  - "90°"
  - "50%"
  - noon
  - "6 pm"
  - midnight
- - Waxing gibbous
  - "11.1"
  - "135°"
  - "85%"
  - "3 pm"
  - "9 pm"
  - "3 am"
- - Full Moon
  - "14.8"
  - "180°"
  - "100%"
  - "6 pm"
  - midnight
  - "6 am"
- - Waning gibbous
  - "18.5"
  - "225°"
  - "85%"
  - "9 pm"
  - "3 am"
  - "9 am"
- - Third quarter
  - "22.1"
  - "270°"
  - "50%"
  - midnight
  - "6 am"
  - noon
- - Waning crescent
  - "25.8"
  - "315°"
  - "15%"
  - "3 am"
  - "9 am"
  - "3 pm"
```

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/example
title: Ten days after new Moon
q: It is 10 days since new Moon, on a day when the Sun rises at 6 am and sets at 6 pm. What phase is the Moon in, and at about what time is it highest in the sky?
steps:
- do: 'Angle: 10 × 12.2° = 122°.'
  because: The Moon gains 12.2° on the Sun each day.
- do: "122° lies between 90° and 180°: waxing gibbous."
  because: Past first quarter it is more than half lit, and it is still growing toward full.
- do: "122° ÷ 15° per hour ≈ 8.1 hours after noon, about 8 in the evening."
  because: The Sun is highest at noon, and the sky turns 15° an hour.
a: |-
  waxing gibbous
  about 8 in the evening
check: The table puts the waxing gibbous Moon of day 11.1 highest at 9 pm. Day 10 is 1.1 days earlier, and the Moon comes about 50 minutes later each day, so about 8 pm fits.
```

## The trap

Blaming Earth's shadow for the phases. Earth's shadow points away from the Sun, so it can only touch the Moon at full Moon. A crescent Moon stands near the Sun in the sky, on the other side of us from the shadow. What darkens a crescent is the Moon's own night.

## Other ways to see it

```quarry-ways
- label: The Moon as a clock hand
  text: Sun and Moon both cross your sky from east to west once a day. The Moon falls behind the Sun by about 12° each day, which is about 50 minutes. So each phase keeps its own hours. A Moon 90° behind the Sun is at its highest 6 hours after the Sun, about 6 in the evening. A Moon 180° behind is at its highest around midnight.
- label: A race on a round track
  text: Two runners start side by side on a round track. The faster one, the Moon, needs 27.3 days for a lap. The slower one, the Sun as seen from Earth, needs a year. When the fast runner is back at the start, the slow one has moved on by 27°. Catching up takes about 2.2 days more. That is why full Moons come every 29.5 days and not every 27.3.
```

## Common mistakes

```quarry-counter
- wrong: At first quarter a quarter of the disk is lit.
  why: The name counts the journey. The Moon has gone a quarter of the way from new Moon to new Moon.
  right: At first quarter half of the disk is lit.
- wrong: The far side of the Moon is always dark.
  why: The Moon turns once on its axis for each trip around us, so one side always faces away. The Sun rises and sets there too, as it does on the near side.
  right: The far side is hidden from us. At new Moon it is the far side that has daylight.
```

## Tips

- Where you see the Moon high in the south, as in Europe and most of North America, a Moon lit on the right is waxing and a Moon lit on the left is waning. Where you see it high in the north, as in most of Australia, it is the other way around.
- The full Moon rises at about the time the Sun sets. As a rule a waxing Moon rises before sunset and a waning Moon after it.

## Reminders

```quarry-remind
- skill: The turning sky
  text: 'Earth turns 360° in about 24 hours, so the sky moves by 15° each hour: 30° takes 2 hours.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/ladder/rung-1-from-quarter-to-full
  title: 'Rung 1: from quarter to full'
  q: The Moon was at first quarter on the evening of 3 May. On about which date is it full?
  steps:
  - do: From 90° to 180° the Moon has 90° to gain.
    because: First quarter is 90° east of the Sun and full Moon is 180°.
  - do: "90° ÷ 12.2° per day ≈ 7.4 days."
    because: It gains 12.2° a day.
  - do: "3 May plus 7.4 days is 10 or 11 May."
    because: The Moon's speed varies a little, so the date can be off by a day.
  a: "10 or 11 May"
  check: A quarter of the month of phases is 29.5 ÷ 4 ≈ 7.4 days.
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/ladder/rung-2-when-it-goes-down
  title: 'Rung 2: when it goes down'
  q: One evening the Sun sets at 6 pm with the Moon 30° east of it. What phase is it, and at about what time does the Moon set?
  steps:
  - do: "30° is between 0° and 90°: a waxing crescent."
    because: Less than half is lit, and the angle is growing.
  - do: "30° ÷ 15° per hour = 2 hours."
    because: What lies east of the Sun follows it down, and the sky turns 15° an hour.
  - do: "6 pm + 2 h = 8 pm."
    because: It sets that much later than the Sun.
  a: a waxing crescent; it sets at about 8 pm
  check: It lies between new Moon, which sets at 6 pm, and the 45° crescent, which sets at 9 pm.
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/ladder/rung-3-a-painting-to-check
  title: 'Rung 3: a painting to check'
  q: A painting shows a village at midnight with a thin crescent Moon high in the sky. That evening the Sun set at 6 pm, and it rises again at 6 am. Can the painting be right?
  steps:
  - do: A thin crescent is less than about 45° from the Sun, east or west of it.
    because: Close to the Sun we see little of the lit half.
  - do: So it stands highest within about 3 hours of noon. At midnight its highest point is about 9 hours or more away.
    because: "45° ÷ 15° per hour = 3 hours."
  - do: At midnight it cannot be high in the sky.
    because: The Moon stands high only near its highest point. With sunset and sunrise 6 hours from midnight, in most places the crescent has set or has not risen.
  a: No. A thin crescent is never high in the sky at midnight. In most places it is below the horizon then.
  check: The Moon is highest at midnight when it is 180° from the Sun. A thin crescent is 45° or less from the Sun, so it is 135° or more away from that place, and 135° ÷ 15° per hour = 9 hours.
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/ladder/rung-4-earth-laps-an-asteroid
  title: 'Rung 4: Earth laps an asteroid'
  q: An asteroid goes around the Sun once in 4.00 years, the same way as Earth. How often does Earth overtake it?
  steps:
  - do: P_{fast} = 1 year for Earth and P_{slow} = 4.00 years for the asteroid.
    because: The shorter period is the fast one.
  - do: '[[1|S]] = 1 − [[1|4.00]] = 0.750 per year.'
    because: Earth gains three quarters of a lap each year.
  - do: S = [[1|0.750]] ≈ 1.33 years.
    because: Turn both sides over. That is 16 months.
  a: every 1.33 years, or 16 months
  check: S is [[4|3]] of a year. In that time Earth makes [[4|3]] laps and the asteroid [[4|3]] ÷ 4 = [[1|3]] lap. The difference is one lap.
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/flash/what-causes-the-phases-of-the
  q: 'Phases of the Moon: what causes them?'
  a: The Sun lights one half of the Moon, and as the Moon goes around us we see that half from different sides.
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/flash/which-phase-is-highest-at-6
  q: Which phase is highest at 6 in the morning, when the Sun rises at 6?
  a: 'Third quarter: it is 270° east of the Sun, so it comes 18 hours after it.'
- id: astronomy/sky-orbits-and-telescopes/phases-of-the-moon/flash/why-is-the-month-of-phases
  q: Why is the month of phases 2.2 days longer than the Moon's orbit of 27.3 days?
  a: Meanwhile the Sun has moved on by about 27° against the stars, and the Moon has to catch up with it.
```
