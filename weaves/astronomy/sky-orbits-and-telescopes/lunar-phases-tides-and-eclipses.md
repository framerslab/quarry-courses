---
id: "8cbd2877-35e4-5af5-97c0-33944e3a9b26"
slug: lunar-phases-tides-and-eclipses
title: 'Eclipses and tides: the Moon in line'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Eclipses and tides: the Moon in line

## In plain words

Now and then the Sun, Earth and the Moon stand in one line, and one of them loses its light for a while. In a **solar eclipse** the Moon passes in front of the Sun, and its shadow falls on a small part of Earth. In a **lunar eclipse** the Moon passes through Earth's shadow. You might expect both every month, since the Moon goes around us every month. But its path is tilted by about 5° against Earth's path around the Sun, so most of the time the shadows miss. The same line-up has a second effect, and that one never misses. Around every new and every full Moon the Sun and the Moon pull on the sea nearly along one line, and on most coasts the tides grow strongest.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - The Moon is
  - Tides
  - Eclipse
  rows:
  - - new
    - spring
    - solar
  - - at a quarter
    - neap
    - none
  - - full
    - spring
    - lunar
  focus:
  - 1
  - 3
caption: 'The marked rows are the two line-ups. On most coasts the tides follow every time: spring tides are the strong ones, neap tides the weak ones. The eclipse comes only if the Moon is also near one of the two places where its tilted path crosses the plane of Earth''s path.'
```

![Values compared in marked rows](./assets/diagrams/lunar-phases-tides-and-eclipses-picture-1.svg)

## Why it works

The Moon's orbit crosses the plane of Earth's orbit at only two points, the **nodes**. Between them the Moon runs above or below that plane, by up to 384,400 km × sin 5.1° ≈ 34,000 km. That is more than five times Earth's radius, so at most new Moons the Moon's shadow passes above or below Earth, and at most full Moons the Moon passes above or below Earth's shadow. About every 173 days, a little less than half a year, the line through the nodes points at the Sun. For some weeks around those dates a new or full Moon falls close enough to a node, and there are eclipses.

## The rule

Because the Moon's orbit is tilted about 5° to the ecliptic, an eclipse needs two things at once: the right phase (new Moon for a solar eclipse, full Moon for a lunar one) and a Moon near a node. A solar eclipse can be total only where the Moon's angular size, about 57.3° × [[width|distance]], is at least as large as the Sun's. On most coasts spring tides come around every new and full Moon and neap tides around the quarters, often a day or two late.

## How to do it

1. Check the phase. New: a solar eclipse is possible. Full: a lunar eclipse is possible. Any other phase: none.
2. Check the node. If the Moon is far from both nodes, there is no eclipse.
3. For a solar eclipse, work out both angular sizes. On the middle line it is total if the Moon looks larger and annular if it looks smaller. Beyond the edges of that narrow track it is partial, and farther off there is none.
4. For the tides of most coasts, use the phase alone: strongest around new and full Moon, weakest around the quarters.

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/example
title: Total or annular
q: At a certain new Moon the Moon stands at a node, 398,000 km from you, and the Sun is 1.50 × 10⁸ km away. The Moon is 3,475 km wide and the Sun 1.391 × 10⁶ km. You are on the middle line of the eclipse. Is it total or annular, and what part of the Sun's disk is covered?
steps:
- do: 'Moon: 57.3° × [[3,475|398,000]] ≈ 0.500°.'
  because: Width over distance, times 57.3°. The kilometers cancel.
- do: 'Sun: 57.3° × [[1.391 × 10⁶|1.50 × 10⁸]] ≈ 0.531°.'
  because: The same rule.
- do: "0.500° is less than 0.531°, so the eclipse is annular."
  because: The Moon is too small in the sky to cover the Sun, and a ring is left.
- do: 'Covered part: ([[0.500|0.531]])² ≈ 0.887, about 89%.'
  because: The areas of two disks compare as the squares of their widths.
a: annular; about 89% of the disk is covered
check: To look 0.531° wide, the Moon would have to be 57.3 × 3,475 ÷ 0.531 ≈ 375,000 km away. It is farther than that, so it looks too small. And (375,000 ÷ 398,000)² ≈ 0.89, the covered part again.
```

## The trap

Expecting an eclipse at every new and every full Moon. The phase alone is not enough. That Moon must also be near a node, which happens only in short seasons about 173 days apart.

## Going further

```quarry-parts
- title: How wide a thing looks
  plain: A coin close to your eye can hide a house. How wide a thing looks depends on its real width and on its distance. The angle it fills in your view is its **angular size**. As long as the angle is small, it is the width divided by the distance, times 57.3°. The Sun is about 400 times as wide as the Moon and about 390 times as far away, so the two look almost the same size, about half a degree each.
  facts:
  - Angular size in degrees ≈ 57.3 × [[width|distance]], with both in the same unit. The 57.3 is 180 ÷ π.
  - The Sun looks about 0.53° wide.
  - The Moon looks 0.52° wide on average. It changes from about 0.49° at its farthest to about 0.55° at its nearest, because its orbit is not a perfect circle.
  visual:
    kind: circle
    params:
      deg: 50
      show:
      - radius
      - arc
      labels:
        r: distance
        s: width
        theta: angle
    caption: The width of a far object is close to an arc of a circle around your eye. The angle here is drawn far larger than half a degree, so that you can see it.
- title: Two kinds of shadow
  plain: The Sun is a disk, not a point, so a shadow in its light has parts. In the dark middle, the **umbra**, the Sun is completely hidden. In the paler edge around it, the **penumbra**, only a part of the Sun is hidden. The umbra narrows with distance and ends in a point. Beyond that point lies the antumbra, where you see the whole Moon in front of a larger Sun. What you see in an eclipse depends on which part you stand in.
  facts:
  - '**Total solar eclipse**: the Moon looks larger than the Sun and you stand in its umbra. The umbra draws a narrow track over Earth, and at any one place the darkness lasts from a few seconds to about 7 minutes.'
  - '**Annular solar eclipse**: the Moon is far away and looks smaller than the Sun. You stand in the antumbra, and a bright ring of the Sun stays around the Moon.'
  - '**Partial solar eclipse**: you stand in the Moon''s penumbra, and the Moon covers a part of the Sun.'
  - '**Lunar eclipse**: everyone who has the Moon above the horizon can see it. In a total one the Moon often turns dull red, because Earth''s air bends some red light into the shadow.'
  - Never look at the Sun without a filter made for that, not even at a thin remaining edge, and never through a telescope or binoculars that lack such a filter in front. Only in the short total phase is it safe to look with the bare eye.
- title: Why the sea rises twice a day
  plain: Gravity gets weaker with distance. So the Moon pulls the near side of Earth a little harder than Earth's center, and the center a little harder than the far side. Compared with the center, the near side is drawn ahead and the far side is left behind. In the simplest picture the sea covers all of Earth. It is stretched along the line to the Moon and stands a little higher at both ends. Earth turns through both high places, and that is why most coasts get two high tides a day.
  facts:
  - Where there are two high tides a day, they come about 12 hours 25 minutes apart on average. The 25 minutes are there because the Moon moves on while Earth turns.
  - The Sun raises tides too, a little less than half as strong as the Moon's.
  - '**Spring tides**: at new and full Moon the two effects add. High water is higher and low water is lower. The name has nothing to do with the season.'
  - '**Neap tides**: at the quarters the two work at right angles and partly cancel.'
  - Real seas are held in by land. The coast and the sea floor change the height and the hour, the strongest tides can come a day or two after the new or full Moon, and some coasts have only one high tide a day. So sailors use tables made for each port.
```

## Common mistakes

```quarry-counter
- wrong: The Moon pulls the sea toward itself, so there is one high tide a day, below the Moon.
  why: The solid Earth is pulled too. The sea on the far side is pulled less than the solid Earth and is left behind, which makes a second high place.
  right: Most coasts have two high tides in each 24 hours 50 minutes.
- wrong: A lunar eclipse happens at new Moon, when the Moon is dark.
  why: At new Moon the Moon is on the Sun's side of us, and Earth's shadow points the other way.
  right: A lunar eclipse needs a full Moon, opposite the Sun.
```

## Tips

- New Moon, solar. Full Moon, lunar. Both need a node.
- A solar and a lunar eclipse often come as a pair, two weeks apart, because the Moon passes both nodes within one season.

## Reminders

```quarry-remind
- skill: The ecliptic
  text: The ecliptic is the Sun's yearly path on the celestial sphere. It lies in the plane of Earth's orbit, so "tilted to the ecliptic" means tilted to that plane.
- skill: Phases of the Moon
  text: 'New Moon: the Moon is on the Sun''s side of us. Full Moon: it is opposite the Sun. At the quarters it is 90° from the Sun.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/ladder/rung-1-a-button-over-the-moon
  title: 'Rung 1: a button over the Moon'
  q: A shirt button is 11 mm wide. How far from your eye must it be to cover the Moon exactly, when the Moon looks 0.52° wide?
  steps:
  - do: "0.52 = 57.3 × [[11 mm|distance]]."
    because: The button must fill the same angle as the Moon.
  - do: distance = 57.3 × 11 mm ÷ 0.52 ≈ 1,210 mm = 1.21 m.
    because: Multiply both sides by the distance and divide by 0.52.
  a: about 1.2 m, longer than your arm
  check: "57.3 × 11 ÷ 1,210 ≈ 0.52."
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/ladder/rung-2-who-gets-to-see-it
  title: 'Rung 2: who gets to see it'
  q: One night the full Moon is right at a node. A friend wants to book a trip to the narrow track where the eclipse can be seen. What do you tell her?
  steps:
  - do: 'Full Moon at a node: this is a lunar eclipse.'
    because: Earth is between the Sun and the Moon, so the Moon enters Earth's shadow.
  - do: It has no narrow track. It can be seen wherever the Moon is above the horizon.
    because: The shadow lies on the Moon itself, and everyone who can see the Moon sees it darkened.
  a: It is a lunar eclipse, seen from the whole night side of Earth. She needs only a clear sky.
  check: A narrow track belongs to a total or annular solar eclipse, when the Moon's small shadow falls on Earth. That happens at new Moon.
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/ladder/rung-3-the-next-high-tide
  title: 'Rung 3: the next high tides'
  q: At a port with two tides a day, high water is at 7:10 in the morning. At about what times are the next two high waters?
  steps:
  - do: "7:10 am + 12 h 25 min = 7:35 pm."
    because: High tides are about 12 h 25 min apart.
  - do: "7:35 pm + 12 h 25 min = 8:00 am the next day."
    because: Add the same step again.
  a: about 7:35 pm, and about 8:00 am the next day
  check: From one morning tide to the next is 24 h 50 min. The Moon falls behind the Sun by about 12.2° a day, and 12.2 × 4 minutes ≈ 49 minutes.
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/ladder/rung-4-an-eclipse-seen-from-mars
  title: 'Rung 4: an eclipse seen from Mars'
  q: The moon Phobos is about 22 km wide and passes about 6,000 km above a rover on Mars. From Mars, 1.52 AU from the Sun, can Phobos ever cover the Sun completely? From 1 AU the Sun looks 0.53° wide.
  steps:
  - do: 'Phobos: 57.3° × [[22|6,000]] ≈ 0.21°.'
    because: Width over distance, times 57.3°.
  - do: 'Sun from Mars: 0.53° ÷ 1.52 ≈ 0.35°.'
    because: At 1.52 times the distance a thing looks 1.52 times as narrow.
  - do: "0.21° is less than 0.35°, so Phobos can never cover the Sun."
    because: It hides only a part of the disk as it crosses.
  a: No. Phobos looks 0.21° wide and the Sun 0.35°.
  check: To look 0.35° wide, Phobos would have to be 57.3 × 22 ÷ 0.35 ≈ 3,600 km away, and it is 6,000 km away.
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/flash/why-is-there-no-eclipse-at
  q: Why is there no eclipse at most new and full Moons?
  a: The Moon's orbit is tilted about 5°, so the shadows pass above or below unless the Moon is near a node.
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/flash/what-makes-a-solar-eclipse-annular
  q: What makes a solar eclipse annular?
  a: The Moon is far enough away to look smaller than the Sun, so a bright ring stays around it.
- id: astronomy/sky-orbits-and-telescopes/lunar-phases-tides-and-eclipses/flash/a-tree-5-m-wide-stands
  q: A tree 5 m wide stands 500 m away. What is its angular size?
  a: About 0.57°, because 57.3 × 5 ÷ 500 = 0.573. That is a little wider than the Moon.
```
