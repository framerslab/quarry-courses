---
id: "422884d4-4a96-5e40-8eab-ebda757b7af2"
slug: overview
title: Sky, orbits, and telescopes
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - cosmic-distances-and-light-travel-time
  - star-coordinates-and-the-turning-sky
  - celestial-sphere-and-seasons
  - phases-of-the-moon
  - lunar-phases-tides-and-eclipses
  - keplers-laws-and-orbital-mechanics
  - orbital-speed-and-escape-speed
  - light-blackbody-and-spectra
  - spectral-lines-and-the-doppler-shift
  - telescopes-and-observations
---

# Sky, orbits, and telescopes

## The story

This unit starts with how far away things are and how a place on the sky gets its address. It follows the daily turning of the stars, the Sun's yearly path that makes the seasons, and the Moon's month of phases, eclipses, and tides. Then it asks what keeps all of this moving: Kepler's three laws of orbits, and the gravity behind them. It ends with light, which is nearly all that ever reaches us from the stars. Its colors give a temperature, its dark lines name the elements and show motion, and a telescope collects it and sharpens the view.

## In picture-book words

```quarry-eli5
text: |-
  Think of a night on a merry-go-round in a dark park. One lamp stands in the middle of the park, and far off, all around, are the lights of the town. As you turn, lamp and lights sweep past you, though you are the one who moves. That is a day on Earth: the Sun and the stars seem to cross the sky because Earth turns.

  Now let the merry-go-round itself roll slowly around the lamp, a little tilted. For half of the trip your side leans toward the lamp, and later it leans away. That is a year with its summer and its winter. A friend walks around you with a white ball, and the lamp lights one half of it. Sometimes you see the bright half, sometimes the dark half, and mostly some of both. That is the Moon.

  You can never walk over to the lights of the town. All you have is the light they send. This unit shows how much you can learn from it: how far, how hot, made of what, and moving which way.
visual:
  kind: value_rows
  params:
    headings:
    - What you see
    - What happens
    rows:
    - - sky sweeps by
      - Earth turns
    - - high summer Sun
      - Earth leans
    - - Moon's shapes
      - Moon orbits us
    - - a star's color
      - its heat
    focus: []
  caption: Four sights, and what is behind each of them.
```

## The plan

```quarry-plan
know:
- A light-year is a distance. Looking far away is looking back in time.
- Seasons come from the lean of Earth's axis, not from its distance to the Sun.
- Phases are the Moon's lit half seen from the side. Eclipses are shadows, and they need a new or full Moon near a node.
- Around the Sun P² = a³, with years and AU.
- 'For a blackbody, hotter means bluer and much brighter: the peak goes as 1 ÷ T, the light of each square meter as T⁴.'
- A longer wavelength than at rest means moving away.
- 'Twice the width of a telescope: 4 times the light and, with no air to blur it, half the smallest angle.'
rebuild:
- The highest altitude of a star, 90° − |φ − δ|. Rebuild it from the angle between the star and the point overhead.
- The month of phases. Rebuild it from two speeds, 13.18° and 0.99° a day.
- The orbital speed on a circle, √{[[GM|r]]}. Rebuild it by setting [[v²|r]] equal to [[GM|r²]].
- The Doppler rule. Rebuild it from the distance v ÷ f that the source moves between two crests.
sheet:
- "1 AU ≈ 1.496 × 10⁸ km ≈ 8.32 light-minutes; 1 ly ≈ 9.46 × 10¹² km ≈ 63,200 AU; 1 pc ≈ 3.26 ly."
- 'Sun''s declination: +23.4° in June, 0° at the equinoxes, −23.4° in December.'
- Angular size ≈ 57.3° × [[width|distance]].
- Nearest a(1 − e), farthest a(1 + e). Around a star of M Sun masses M P² = a³, with years and AU.
- On a circle v_{orb} = √{[[GM|r]]} and P² = [[4π²r³|GM]]; v_{esc} = √{[[2GM|r]]}.
- λ_{max} = [[2.898 × 10⁶ nm·K|T]]; F = σT⁴; c = λf; E = [[hc|λ]].
- v_{r} = c × [[λ − λ_{0}|λ_{0}]]; θ ≈ 2.52 × 10⁵ × [[λ|D]] arcseconds for one round mirror, 2.06 × 10⁵ × [[λ|B]] for dishes joined over a baseline B.
devices:
- New Moon, solar. Full Moon, lunar. Both need a node.
- Red for running away, blue for bearing down on you.
- 'Two chains of numbers. A circle 4 times as wide: one round takes 8 times as long, at half the speed. A surface twice as hot: 16 times the light from each square meter.'
```

## Refreshers

```quarry-refresh
id: astronomy/sky-orbits-and-telescopes/refresh/scientific-notation-and-cosmic-units
title: Powers of ten and scientific notation
plain: 'Scientific notation writes a number as something from 1 up to, but not including, 10, times a power of ten. 149,600,000 is 1.496 × 10⁸, because the point moves 8 places. A small number gets a negative power: 0.00000055 is 5.5 × 10⁻⁷. The power tells you the size at a glance, and that is what matters first in astronomy.'
why: "10⁸ is eight tens multiplied together and 10⁵ is five of them. Multiply the two and you have 8 + 5 = 13 tens. Divide them and five cancel, which leaves 8 − 5 = 3. So multiplying adds the powers and dividing subtracts them."
steps:
- 'The problem: the Sun is 1.496 × 10⁸ km away and the Moon 3.844 × 10⁵ km. How many times as far is the Sun?'
- 'Write the division: [[1.496 × 10⁸|3.844 × 10⁵]].'
- 'Divide the numbers in front: 1.496 ÷ 3.844 ≈ 0.3892.'
- 'Subtract the powers: 8 − 5 = 3, so the answer is 0.3892 × 10³ ≈ 389.'
- 'Check: 389 × 3.844 × 10⁵ ≈ 1.495 × 10⁸, which is right up to rounding.'
tryit:
- id: astronomy/sky-orbits-and-telescopes/refresh/scientific-notation-and-cosmic-units/try/multiply
  q: (6.0 × 10⁴) × (2.0 × 10³)?
  a: "1.2 × 10⁸, because 6.0 × 2.0 = 12 and 4 + 3 = 7, and 12 × 10⁷ = 1.2 × 10⁸."
- id: astronomy/sky-orbits-and-telescopes/refresh/scientific-notation-and-cosmic-units/try/divide
  q: (9.0 × 10¹²) ÷ (3.0 × 10⁻⁵)?
  a: "3.0 × 10¹⁷, because 9.0 ÷ 3.0 = 3.0 and 12 − (−5) = 17."
counter:
- wrong: "10⁸ + 10⁵ = 10¹³."
  why: Powers add when you multiply, not when you add. 100,000,000 plus 100,000 is only a little more than 100,000,000.
  right: "10⁸ + 10⁵ = 1.001 × 10⁸, and 10⁸ × 10⁵ = 10¹³."
tips:
- Work out the power of ten first. It tells you whether an answer can be right.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Front numbers
      - "1.496 ÷ 3.844"
    - - Powers
      - "10⁸ ÷ 10⁵ = 10³"
    - - Together
      - ≈ 0.389 × 10³
    - - Plain
      - ≈ 389
  caption: Divide in front, subtract the powers, then put the two together.
```

```quarry-refresh
id: astronomy/sky-orbits-and-telescopes/refresh/angles-degrees-arcminutes-and-arcseconds
title: Degrees, arcminutes, and arcseconds
plain: A full circle has 360 degrees. Things in the sky often fill far less than one degree, so the degree is cut into 60 arcminutes (60′) and each arcminute into 60 arcseconds (60″). One degree is then 60 × 60 = 3,600″. The Moon is about 31′ wide. The sharpest pictures of a space telescope show things less than a tenth of an arcsecond apart.
why: 'The cut by 60 is a very old custom, the same as for hours, minutes and seconds. It spares you strings of zeros: 0.05″ is easier to read than 0.0000139°.'
steps:
- 'The problem: write 0.20° in arcminutes and in arcseconds.'
- 'Going to a smaller unit, multiply: 0.20 × 60 = 12, so 0.20° = 12′.'
- 'Once more: 12 × 60 = 720, so 12′ = 720″.'
- 'Check in one step: 0.20 × 3,600 = 720.'
tryit:
- id: astronomy/sky-orbits-and-telescopes/refresh/angles-degrees-arcminutes-and-arcseconds/try/arcseconds-to-arcminutes
  q: How many arcminutes are 45″?
  a: "0.75′, because 45 ÷ 60 = 0.75."
- id: astronomy/sky-orbits-and-telescopes/refresh/angles-degrees-arcminutes-and-arcseconds/try/arcseconds-to-degrees
  q: How many degrees are 5,400″?
  a: "1.5°, because 5,400 ÷ 3,600 = 1.5."
counter:
- wrong: "2.5° = 2° 50′."
  why: Half a degree is half of 60 arcminutes, not half of 100.
  right: "2.5° = 2° 30′."
tips:
- The marks ′ and ″ also stand for feet and inches. In astronomy they are arcminutes and arcseconds.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Degrees
      - "0.20°"
    - - Times 60
      - "12′"
    - - Times 60
      - "720″"
  caption: Multiply by 60 for each step to a smaller unit, divide by 60 for each step back.
```

```quarry-refresh
id: astronomy/sky-orbits-and-telescopes/refresh/scaling-with-powers-and-roots
title: Scaling with powers and roots
plain: Many laws of this unit are about "how many times". If a quantity goes as the square of a width, then 3 times the width gives 3² = 9 times the quantity. If it goes as the fourth power, twice gives 2⁴ = 16 times. If it goes as 1 divided by the square, 3 times the distance leaves a ninth. Roots go the other way. The square root of 25 is 5, because 5 × 5 = 25, and the cube root of 27 is 3, because 3 × 3 × 3 = 27.
why: Compare two cases of the same law by dividing one by the other. Everything that is the same in both cancels, and only the ratio is left, raised to the power of the law. So you never need the constants to say "how many times".
steps:
- 'The problem: P² = a³ and a = 16, where P is a length of time and so a positive number. Find P.'
- 'P is the positive square root of a³, which is written a^{3/2}. You may take the root first: √{16} = 4.'
- 'Then the cube: 4³ = 64, so P = 64.'
- 'Check: 64² = 4,096 and 16³ = 4,096.'
tryit:
- id: astronomy/sky-orbits-and-telescopes/refresh/scaling-with-powers-and-roots/try/seven-times-as-wide
  q: A round window is 7 times as wide as another. How many times as large is its area?
  a: "49 times, because area goes as the square of the width and 7² = 49."
- id: astronomy/sky-orbits-and-telescopes/refresh/scaling-with-powers-and-roots/try/cube-root-then-square
  q: What is 8^{2/3}?
  a: "4: the cube root of 8 is 2, and 2² = 4."
counter:
- wrong: A square twice as wide has twice the area.
  why: It is twice as high as well, so the area grows by 2 × 2.
  right: Any shape that keeps its form has 4 times the area when it is twice as wide.
tips:
- For a fourth power, square twice. For the power [[3|2]], take the square root, then the cube. For the power [[2|3]], take the cube root, then the square.
visual:
  kind: fntable
  params:
    in: times as wide
    out: times the area
    x:
    - 1
    - 2
    - 3
    - 4
    - 10
    "y":
    - 1
    - 4
    - 9
    - 16
    - 100
    eval:
    - 3
  caption: 'For shapes of one form, area goes as the square of the width: 3 times as wide is 9 times the area.'
```

## Vocabulary

```quarry-vocab
- id: astronomy/sky-orbits-and-telescopes/term/astronomical-unit
  term: astronomical unit
  pronunciation: as-truh-NOM-ih-kul YOO-nit
  plain: A length of 149,597,870.7 km, which is very nearly the average distance from Earth to the Sun. Written AU, it is the unit for distances among the planets.
  like: A ruler as long as the way from Earth to the Sun.
  example: Saturn is about 9.5 AU from the Sun, nine and a half times as far as we are.
  visual:
    kind: note
    params:
      lines:
      - "1 AU ≈ 1.496 × 10⁸ km"
      - light needs 8.32 minutes
    caption: One AU, in kilometers and in light time.
- id: astronomy/sky-orbits-and-telescopes/term/light-year
  term: light-year
  pronunciation: LYT-yeer
  plain: The distance light covers in empty space in one year, about 9.46 × 10¹² km. It is a length, not a time.
  like: A day's walk, with light as the walker and a year as the day.
  example: The Milky Way, our galaxy, is about 100,000 light-years across.
  visual:
    kind: note
    params:
      lines:
      - "1 ly ≈ 9.46 × 10¹² km"
      - "1 ly ≈ 63,200 AU"
    caption: One light-year, in kilometers and in AU.
- id: astronomy/sky-orbits-and-telescopes/term/celestial-sphere
  term: celestial sphere
  pronunciation: suh-LES-chul sfeer
  plain: An imagined ball around Earth on which every star has a place. It shows directions, not distances.
  like: The dome of a planetarium, completed to a full ball.
  example: At any moment half of it is above your horizon and half is below.
  visual:
    kind: note
    params:
      lines:
      - 'celestial poles: above Earth''s poles'
      - 'celestial equator: above Earth''s equator'
    caption: The ball takes its poles and its equator from Earth.
- id: astronomy/sky-orbits-and-telescopes/term/declination
  term: declination
  pronunciation: dek-luh-NAY-shun
  plain: How many degrees a star lies north (+) or south (−) of the celestial equator. Written Dec or δ.
  like: Latitude, painted on the sky.
  example: The bright star Canopus has declination −52.7°, so it never rises in Paris, at 48.9° north.
  visual:
    kind: angle
    params:
      deg: -52.7
      hi: term
      label: −52.7°
    caption: The level side points to the celestial equator, the other one to Canopus, 52.7° south of it.
- id: astronomy/sky-orbits-and-telescopes/term/right-ascension
  term: right ascension
  pronunciation: ryt uh-SEN-shun
  plain: How far around the sky a star lies, counted eastward in hours from the March equinox point, with 24 h for the full circle. Written RA.
  like: Longitude, read off a 24-hour clock.
  example: 'A star with RA 6 h lies a quarter of the way around: 90°.'
  visual:
    kind: wedges
    params:
      total: 24
      count: 6
      unit: "1 h"
    caption: 'Six of the 24 hours are shaded: 6 × 15° = 90°.'
- id: astronomy/sky-orbits-and-telescopes/term/altitude
  term: altitude
  pronunciation: AL-tih-tood
  plain: The height of a star above your horizon as an angle, from 0° on the horizon to 90° straight overhead.
  like: How far you have to tip your head back.
  example: A star halfway up the sky has altitude 45°.
  visual:
    kind: angle
    params:
      deg: 45
      hi: term
      label: "45°"
    caption: The level side points to the horizon, the raised side to the star.
- id: astronomy/sky-orbits-and-telescopes/term/ecliptic
  term: ecliptic
  pronunciation: ih-KLIP-tik
  plain: The Sun's yearly path on the celestial sphere, a circle tilted 23.4° to the celestial equator. It is the plane of Earth's orbit, seen from inside.
  like: A hoop set askew around the sky.
  example: The planets are always found near the ecliptic, because their orbits lie nearly flat with ours.
  visual:
    kind: angle
    params:
      deg: 23.4
      hi: term
      label: "23.4°"
    caption: The corner is an equinox point, where the Sun crosses the celestial equator. The level side runs along the equator, the raised side along the ecliptic.
- id: astronomy/sky-orbits-and-telescopes/term/solstice
  term: solstice
  pronunciation: SOL-stis
  plain: One of the two days in the year when the Sun is farthest north or farthest south of the celestial equator.
  like: A turning point of a swing.
  example: About 21 June the north has its longest day and the south its shortest.
  visual:
    kind: note
    params:
      lines:
      - 'June: δ = +23.4°'
      - 'December: δ = −23.4°'
    caption: The Sun's declination at its two turning points.
- id: astronomy/sky-orbits-and-telescopes/term/equinox
  term: equinox
  pronunciation: EE-kwih-noks
  plain: One of the two days in the year when the Sun crosses the celestial equator. Day and night are then about equally long, except close to the poles.
  like: The middle of a swing, between its two turning points.
  example: Away from the poles, the Sun at an equinox rises due east and sets due west.
  visual:
    kind: note
    params:
      lines:
      - 'about 20 March: Sun going north'
      - 'about 23 September: Sun going south'
    caption: The two crossings, half a year apart.
- id: astronomy/sky-orbits-and-telescopes/term/synodic-month
  term: synodic month
  pronunciation: sih-NOD-ik munth
  plain: The time from one new Moon to the next, 29.5 days on average. It is 2.2 days longer than the Moon's orbit measured against the stars.
  like: The time between two meetings of a clock's hands.
  example: Twelve of them make about 354 days, 11 days short of a year.
  visual:
    kind: note
    params:
      lines:
      - 'once around: 27.3 days'
      - 'catching up with the Sun: 2.2 days'
      - 'new Moon to new Moon: 29.5 days'
    caption: Why the month of phases is the longer one.
- id: astronomy/sky-orbits-and-telescopes/term/angular-size
  term: angular size
  pronunciation: ANG-gyuh-ler syz
  plain: The angle an object fills in your view. It grows with the object's width and shrinks with its distance.
  like: How much of a view your raised hand hides.
  example: A thumb at arm's length is about 2° wide, nearly four times as wide as the Moon looks.
  visual:
    kind: circle
    params:
      deg: 60
      show:
      - radius
      - arc
      labels:
        r: far
        s: wide
        theta: size
    caption: The angle at your eye, between the two edges of the object. Here it is drawn large.
- id: astronomy/sky-orbits-and-telescopes/term/node
  term: node
  pronunciation: nohd
  plain: One of the two points where the Moon's tilted orbit crosses the plane of Earth's orbit.
  like: One of the two places where a tilted hoop cuts through a tabletop.
  example: The Moon passes a node about every two weeks. An eclipse needs a new or full Moon that comes close to such a passage.
  visual:
    kind: note
    params:
      lines:
      - 'half the orbit: above the plane'
      - 'node: the Moon goes through'
      - 'other half: below the plane'
    caption: The Moon goes through the plane of Earth's orbit twice in each round.
- id: astronomy/sky-orbits-and-telescopes/term/umbra
  term: umbra
  pronunciation: UM-bruh
  plain: The dark inner part of a shadow, where the source of light is completely hidden.
  like: The solid middle of your hand's shadow, inside its soft edge.
  example: Inside the Moon's umbra the day turns to dusk, for a few minutes at most.
  visual:
    kind: note
    params:
      lines:
      - 'umbra: the Sun is all hidden'
      - 'penumbra: the Sun is partly hidden'
    caption: Two parts of a shadow in sunlight.
- id: astronomy/sky-orbits-and-telescopes/term/focus
  term: focus
  pronunciation: FOH-kus
  plain: 'One of two fixed points inside an ellipse. From every point of the curve, the distances to the two add up to the same length. Plural: foci.'
  like: One of the two pegs in the drawing with a loop of string.
  example: The Sun is at one focus of every planet's orbit.
  visual:
    kind: conic_section
    params:
      view: ellipse
    caption: From the top of this ellipse it is 5 to each focus, 10 in all, which is also the length of the long axis.
- id: astronomy/sky-orbits-and-telescopes/term/semi-major-axis
  term: semi-major axis
  pronunciation: SEM-ee MAY-jer AK-sis
  plain: Half of the long axis of an ellipse, written a. For an orbit around the Sun it is the middle of the nearest and the farthest distance.
  like: The radius of an orbit, as near as an ellipse has one.
  example: Neptune's is 30.1 AU, so its year lasts √{30.1³} ≈ 165 of ours.
  visual:
    kind: note
    params:
      lines:
      - nearest + farthest = 2a
      - P² = a³ around the Sun
    caption: How to find a, and what it is good for.
- id: astronomy/sky-orbits-and-telescopes/term/eccentricity
  term: eccentricity
  pronunciation: ek-sen-TRIS-ih-tee
  plain: 'How stretched an ellipse is, written e: the distance from the center to a focus, divided by the semi-major axis. It is 0 for a circle and below 1 for every ellipse.'
  like: A score for how far from round a shape is.
  example: Mercury has a = 0.387 AU and e = 0.206, so its distance from the Sun runs from 0.307 to 0.467 AU.
  visual:
    kind: value_rows
    params:
      headings:
      - Orbit of
      - e
      rows:
      - - Venus
        - "0.007"
      - - Earth
        - "0.017"
      - - Mars
        - "0.094"
      - - Mercury
        - "0.206"
      focus: []
    caption: From nearly round to clearly stretched.
- id: astronomy/sky-orbits-and-telescopes/term/retrograde-motion
  term: retrograde motion
  pronunciation: RET-ruh-grayd MOH-shun
  plain: The weeks or months in which a planet seems to move west among the stars, against its usual way.
  like: A boat beside yours that seems to drift back when you pull ahead.
  example: Jupiter does it for about 4 months out of every 13.
  visual:
    kind: note
    params:
      lines:
      - 'usual: east among the stars'
      - 'while Earth passes: west'
      - 'then: east again'
    caption: The order of a planet's turns, as we see them.
- id: astronomy/sky-orbits-and-telescopes/term/escape-speed
  term: escape speed
  pronunciation: ih-SKAYP speed
  plain: The speed at which a body that only coasts gets away from a planet or a star for good. It is √2 times the speed of a circular orbit at the same distance.
  like: A throw so hard that the ball never turns around.
  example: From the surface of the Moon it is about 2.4 km/s.
  visual:
    kind: note
    params:
      lines:
      - v_{esc} = √{[[2GM|r]]}
      - 'r: distance from the center'
    caption: The mass of the body that escapes does not appear.
  aliases:
  - escape velocity
- id: astronomy/sky-orbits-and-telescopes/term/wavelength
  term: wavelength
  pronunciation: WAYV-length
  plain: The distance from one crest of a wave to the next, written λ. In visible light the eye reads it as color.
  like: The step from one ripple on a pond to the next.
  example: A radio station that sends at 100 million Hz makes waves 3 meters long.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 12.57
      yr:
      - -1.6
      - 1.6
      marks:
      - period
    caption: Two waves, one after the other. The marked stretch is one wavelength.
- id: astronomy/sky-orbits-and-telescopes/term/blackbody
  term: blackbody
  pronunciation: BLAK-bod-ee
  plain: An ideal body that takes in all the light that falls on it and glows only because it is hot. Its spectrum depends on its temperature alone.
  like: A lump of coal glowing in a fire.
  example: A rock heated to 400 K glows most strongly near 7,200 nm, in the infrared.
  visual:
    kind: note
    params:
      lines:
      - 'peak: [[2.898 × 10⁶ nm·K|T]]'
      - 'each square meter: σT⁴ watts'
    caption: 'Two laws, one number: the temperature.'
- id: astronomy/sky-orbits-and-telescopes/term/spectral-line
  term: spectral line
  pronunciation: SPEK-trul lyn
  plain: A thin dark or bright line in a spectrum, at a wavelength that one kind of atom takes out of light or gives out.
  like: One bar in a bar code.
  example: Sodium gives out two lines close together near 589 nm, the yellow of many old street lamps.
  visual:
    kind: note
    params:
      lines:
      - 'photon fits a step: taken in'
      - 'photon fits no step: goes by'
    caption: 'How a cool gas makes dark lines: its atoms take in photons that fit their own steps.'
- id: astronomy/sky-orbits-and-telescopes/term/doppler-shift
  term: Doppler shift
  pronunciation: DOP-ler shift
  plain: 'The change of wavelength when a source moves along your line of sight: longer when it goes away, shorter when it comes.'
  like: The whistle of a train that drops in pitch as it passes.
  example: At 1% of the speed of light, a line at 600 nm moves by 6 nm.
  visual:
    kind: note
    params:
      lines:
      - 'away: longer, redshift, plus'
      - 'toward: shorter, blueshift, minus'
    caption: The two directions, and the sign of each.
- id: astronomy/sky-orbits-and-telescopes/term/aperture
  term: aperture
  pronunciation: AP-er-cher
  plain: 'The width of the opening through which a telescope takes in light: the width of its main mirror or lens.'
  like: The mouth of a bucket.
  example: Hubble's aperture is 2.4 m, which gives a round area of about 4.5 m².
  visual:
    kind: note
    params:
      lines:
      - 'light: goes as D²'
      - 'smallest angle: goes as [[λ|D]]'
    caption: What the width D decides.
- id: astronomy/sky-orbits-and-telescopes/term/angular-resolution
  term: angular resolution
  pronunciation: ANG-gyuh-ler rez-uh-LOO-shun
  plain: The smallest angle at which two points of light still look like two. A smaller number means a sharper view.
  like: The finest pen a drawing can be made with.
  example: A good eye manages about 1′, a thirtieth of the width of the Moon.
  visual:
    kind: angle
    params:
      deg: 35
      hi: vertex
      label: θ
      axes: false
    caption: Two stars seen from the corner, with the angle between them drawn far too large. If θ is smaller than the limit, they run into one.
```
