---
id: a192a1fa-cd92-5c61-9280-9d1e8e3fbed4
slug: overview
title: Gravity, waves, fluids, and heat
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - gravitation-and-kepler-orbits
  - gravitational-energy-and-escape-speed
  - simple-harmonic-motion-and-resonance
  - mechanical-waves-and-sound
  - standing-waves-harmonics-and-beats
  - density-pressure-and-depth
  - fluid-statics-and-dynamics
  - temperature-heat-and-thermal-expansion
  - ideal-gases-and-kinetic-theory
  - heat-ideal-gases-and-thermodynamics
---

# Gravity, waves, fluids, and heat

## The story

This unit takes forces, energy and momentum out of the workshop and into the wider world. It starts with the pull that holds moons and satellites in orbit. From there it goes to things that swing, to waves that carry a swing through a material, and to the notes of strings and pipes. Then come fluids: the pressure under water, what floats, and what happens when water flows. The last three lessons are about heat, about gases as swarms of flying molecules, and about the two laws that every engine obeys. In the problems, unless one of these is named: friction and other losses are left out, planets and moons are round and even inside, waves are small, liquids keep their density, gases are ideal and change slowly, and the air presses with 101.3 kPa.

## In picture-book words

```quarry-eli5
text: |-
  You float on your back in a lake on a summer evening. The water holds you up, because it presses harder on you from below than from above. A boat passes, and its waves lift you and set you down again. You stay where you are, and the waves run on to the shore.

  The Moon has risen. It is falling toward Earth, as a dropped stone does. But it also moves sideways, so fast that it falls past us all the time and never arrives. The pull that keeps it there is the same one that gives you your weight.

  The sand has lain in the sun all day, and now it warms the cool air above it. Heat goes from the warmer thing to the colder one by itself, and never the other way. Four small scenes, and behind each of them are the tools you already have: forces, energy, and accounts that must come out even.
visual:
  kind: value_rows
  params:
    headings:
    - You notice
    - Behind it
    rows:
    - - you float
      - pressure
    - - waves pass by
      - energy travels
    - - the Moon
      - a long fall
    - - warm sand
      - heat flows
    focus: []
  caption: One evening at a lake, and the four subjects of this unit.
```

## The plan

```quarry-plan
know:
- Gravity goes as [[1|r²]], with r measured from the center.
- In simple harmonic motion the period does not depend on the amplitude.
- v = fλ. The source sets f, and the material sets v.
- Neighboring nodes are half a wavelength apart.
- P = P_{0} + ρgh, and a body in a fluid is pushed up with the weight of the fluid it pushes aside.
- Q = mcΔT while something warms, Q = mL while it melts or boils.
- PV = nRT and Carnot's limit need kelvins.
- ΔU = Q − W, and heat runs by itself only from hot to cold.
rebuild:
- Orbital speed and Kepler's third law. Rebuild them from [[GMm|r²]] = [[mv²|r]] and v = [[2πr|T]].
- Escape speed. Rebuild it from [[1|2]]mv² − [[GMm|r]] = 0.
- 'The harmonics of a string or a pipe. Rebuild them from the ends: draw the longest wave that fits.'
- Torricelli's law, v = √{2gh}. Rebuild it from ρgh = [[1|2]]ρv².
- Carnot's limit. Rebuild it from [[Q_{C}|T_{C}]] ≥ [[Q_{H}|T_{H}]].
sheet:
- G = 6.674 × 10^{−11} N·m²/kg²; U = −[[GMm|r]]; T² = [[4π²|GM]]a³.
- ω = √{[[k|m]]}; T = [[2π|ω]]; pendulum T = 2π√{[[L|g]]}; v = ω√{A² − x²}.
- String v = √{[[F_{T}|μ]]}; f_{n} = [[nv|2L]], or [[nv|4L]] with odd n; f_{o} = f_{s}[[v ± v_{o}|v ∓ v_{s}]]; β = 10 log_{10}([[I|I_{0}]]).
- A_{1}v_{1} = A_{2}v_{2}; P + [[1|2]]ρv² + ρgy stays the same along a steady flow of one density, without friction or pumps.
- R = 8.314 J/(mol·K); K_{avg} = [[3|2]]k_{B}T; v_{rms} = √{[[3RT|M]]}.
- W = PΔV at steady pressure; ΔS = [[Q|T]] for reversible heat at T; e = [[W|Q_{H}]] ≤ 1 − [[T_{C}|T_{H}]].
devices:
- 'Farther is slower: outer planets take longer and also move more slowly.'
- 'Together higher, apart lower: the Doppler effect.'
- Same ends, every multiple. Different ends, odd multiples only.
- 'In a level pipe: fast flow, low pressure.'
```

## Refreshers

```quarry-refresh
id: physics-1/gravity-waves-fluids-and-heat/refresh/comparing-by-ratios
title: Comparing by ratios
plain: Many questions ask how a result changes, not how large it is. If the formula is a fixed number times a power of one letter, as in y = kx² or y = [[k|r²]], you do not need the number. Find out which power of the changed letter stands in the formula, and raise the factor of change to that power. If y goes as x², and x becomes 3 times as large, y becomes 3² = 9 times as large. In the bottom of a fraction the same factor divides.
why: Write the formula once for before and once for after, and divide. Everything that has not changed stands on the top and on the bottom, so it cancels. Only the changed letter is left, with its power.
steps:
- 'The problem: y = [[k|r²]], and r grows from 4 to 10. By what factor does y change?'
- The factor of change of r is [[10|4]] = 2.5.
- r stands squared in the bottom, so y is divided by 2.5² = 6.25.
- Dividing by 6.25 is multiplying by 0.16. So y falls to 16% of what it was, whatever positive number k is.
tryit:
- id: physics-1/gravity-waves-fluids-and-heat/refresh/comparing-by-ratios/try/a-square-root
  q: y = c√{x}, and x becomes 25 times as large. What happens to y?
  a: It becomes 5 times as large, because √{25} = 5.
- id: physics-1/gravity-waves-fluids-and-heat/refresh/comparing-by-ratios/try/top-and-bottom
  q: y = [[kM|r²]]. M becomes 8 times as large and r becomes 4 times as large. What happens to y?
  a: 'It is halved: [[8|4²]] = [[8|16]] = [[1|2]].'
counter:
- wrong: If r doubles in [[k|r²]], the result is halved.
  why: The 2 is squared with the r.
  right: The result is divided by 2² = 4.
tips:
- 'Try it with small numbers if you are not sure: put in r = 1, then r = 2, and compare.'
visual:
  kind: fntable
  params:
    in: r
    out: "36 ÷ r²"
    x:
    - 1
    - 2
    - 3
    - 6
    "y":
    - 36
    - 9
    - 4
    - 1
  caption: Twice r leaves a quarter of 36, three times r a ninth, six times r a thirty-sixth.
```

```quarry-refresh
id: physics-1/gravity-waves-fluids-and-heat/refresh/areas-and-volumes-in-meters
title: Areas and volumes in meters
plain: A square meter is a square 100 cm wide and 100 cm tall. So it holds 100 × 100 = 10,000 square centimeters. A cubic meter holds 100 × 100 × 100 = 1,000,000 cubic centimeters. A liter is 1,000 cubic centimeters, so 1,000 liters fill a cubic meter. To go to the larger unit, divide.
why: The factor between centimeters and meters is 100. An area has two lengths in it, so the factor counts twice. A volume has three, so it counts three times.
steps:
- 'The problem: write 45 cm² in m², and 2.5 liters in m³.'
- 'For the area, divide by 100 twice, which is dividing by 10,000: 45 ÷ 10,000 = 0.0045 m².'
- For the volume, 1 liter is 0.001 m³, because 1,000 of them fill a cubic meter.
- So 2.5 liters are 2.5 × 0.001 = 0.0025 m³.
tryit:
- id: physics-1/gravity-waves-fluids-and-heat/refresh/areas-and-volumes-in-meters/try/a-coin
  q: A coin has an area of 3 cm². How many square meters is that?
  a: "0.0003 m², or 3 × 10^{−4} m², because 3 ÷ 10,000 = 0.0003."
- id: physics-1/gravity-waves-fluids-and-heat/refresh/areas-and-volumes-in-meters/try/a-tank
  q: A tank holds 0.35 m³. How many liters is that?
  a: "350 liters, because each cubic meter is 1,000 liters."
counter:
- wrong: "1 m² is 100 cm²."
  why: "100 cm² is only a strip 100 cm long and 1 cm wide."
  right: "1 m² is 100 such strips, 10,000 cm²."
tips:
- A number in square meters is much smaller than the same area in square centimeters. If yours grew, you multiplied where you should divide.
visual:
  kind: value_rows
  params:
    headings:
    - Meters
    - Centimeters
    rows:
    - - "1 m"
      - "100 cm"
    - - "1 m²"
      - "10,000 cm²"
    - - "1 m³"
      - "1,000,000 cm³"
    focus: []
  caption: The factor 100 counts once for a length, twice for an area and three times for a volume.
```

```quarry-refresh
id: physics-1/gravity-waves-fluids-and-heat/refresh/celsius-fahrenheit-and-kelvins
title: Celsius, Fahrenheit, and kelvins
plain: 'Three scales measure the same thing. At normal air pressure water freezes at 0 and boils at 100 on the Celsius scale. On the Fahrenheit scale it freezes at 32 and boils at 212, so its degrees are smaller: 180 of them cover the same stretch as 100 on the other. The kelvin scale has steps as large as the Celsius ones, but it starts at absolute zero, the lowest temperature there can be. That is −273.15 °C.'
why: Laws about gases and engines multiply and divide temperatures. That makes sense only on a scale whose zero is a true zero, as with length or mass. 20 °C is not twice as hot as 10 °C, because 0 °C is only the point where water freezes.
steps:
- 'The problem: write 77 °F in °C and in kelvins.'
- 'Take away 32, because the Fahrenheit scale starts that much too high at freezing: 77 − 32 = 45.'
- 'Divide by 1.8, because 180 small degrees make 100 large ones: 45 ÷ 1.8 = 25 °C.'
- 'Add 273.15 to get to the scale that starts at absolute zero: 298.15 K.'
tryit:
- id: physics-1/gravity-waves-fluids-and-heat/refresh/celsius-fahrenheit-and-kelvins/try/a-cold-morning
  q: Write −13 °F in °C and in kelvins.
  a: −25 °C and 248.15 K, because (−13 − 32) ÷ 1.8 = −25, and −25 + 273.15 = 248.15.
- id: physics-1/gravity-waves-fluids-and-heat/refresh/celsius-fahrenheit-and-kelvins/try/a-change
  q: A room warms from 18 °C to 27 °C. By how many kelvins does it warm?
  a: By 9 K. The steps are equally large, so a change is the same number on both scales.
counter:
- wrong: A change of 10 °C is a change of 283.15 K.
  why: The 273.15 moves both ends of the change, so it cancels when you subtract.
  right: A change of 10 °C is a change of 10 K. Add 273.15 to a temperature, never to a difference.
tips:
- No kelvin temperature in this unit is negative. If yours is, you took away where you should add.
visual:
  kind: fntable
  params:
    in: °C
    out: K
    x:
    - −273.15
    - "0"
    - "25"
    - "100"
    "y":
    - "0"
    - "273.15"
    - "298.15"
    - "373.15"
  caption: Absolute zero, freezing water, a warm room and boiling water on both scales.
```

```quarry-refresh
id: physics-1/gravity-waves-fluids-and-heat/refresh/logarithms-with-base-ten
title: Logarithms with base ten
plain: 'The logarithm of a positive number, written log_{10}, answers one question: which power of 10 gives this number? 10² = 100, so log_{10} 100 = 2. For numbers between the powers the answer is a decimal, and the calculator''s log key finds it. Multiplying a number by 10 always adds 1 to its logarithm.'
why: 'Powers of the same base multiply by adding their exponents: 10² × 10³ = 10⁵. A logarithm is such an exponent. So multiplying numbers turns into adding logarithms.'
steps:
- 'The problem: find log_{10} 5,000.'
- "5,000 lies between 1,000 = 10³ and 10,000 = 10⁴, so the answer lies between 3 and 4."
- 'Split it: 5,000 = 1,000 × 5, so its logarithm is 3 + log_{10} 5.'
- The log key gives log_{10} 5 ≈ 0.70. So log_{10} 5,000 ≈ 3.70.
tryit:
- id: physics-1/gravity-waves-fluids-and-heat/refresh/logarithms-with-base-ten/try/a-million
  q: What is log_{10} 1,000,000?
  a: "6, because 10⁶ = 1,000,000."
- id: physics-1/gravity-waves-fluids-and-heat/refresh/logarithms-with-base-ten/try/going-back
  q: The base-ten logarithm of which number is 4?
  a: "10,000, because 10⁴ = 10,000."
counter:
- wrong: Twice the number has twice the logarithm.
  why: log_{10} 100 = 2 and log_{10} 200 ≈ 2.30. Doubling adds 0.30, wherever you start.
  right: Multiplying a positive number by 2 adds log_{10} 2 to its logarithm. Multiplying it by any positive c adds log_{10} c.
tips:
- For a number of 1 or more, count the digits before the decimal point and take away 1. That is the whole part of the logarithm.
visual:
  kind: fntable
  params:
    in: x
    out: log₁₀ x
    x:
    - "1"
    - "10"
    - "100"
    - "1,000"
    - "10,000"
    "y":
    - "0"
    - "1"
    - "2"
    - "3"
    - "4"
  caption: Each step multiplies x by 10 and adds 1 to the logarithm.
```

## Vocabulary

```quarry-vocab
- id: physics-1/gravity-waves-fluids-and-heat/term/gravitational-field
  term: gravitational field
  pronunciation: grav-ih-TAY-shun-ul feeld
  plain: 'The pull of gravity at a place for each kilogram you bring there, in N/kg: g = [[GM|r²]] around a body of mass M.'
  like: A price per kilogram, whatever you put on the scale.
  example: Where 2 kg are pulled with 24 N, the field is 12 N/kg.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Pull
        - "24 N"
      - - Mass
        - "2 kg"
      - - Field
        - "12 N/kg"
    caption: Divide the pull by the mass.
- id: physics-1/gravity-waves-fluids-and-heat/term/keplers-laws
  term: Kepler's laws
  pronunciation: KEP-lerz lawz
  plain: 'Three rules for orbits: an ellipse with the central body at one focus, equal areas in equal times, and T² in step with a³.'
  like: One timetable for all the planets of a star.
  example: A planet whose orbit is 25 times as large, around the same star, takes 125 times as long.
  visual:
    kind: conic_section
    params:
      view: ellipse
    caption: 'The first law: the central body sits at one of the two foci.'
- id: physics-1/gravity-waves-fluids-and-heat/term/gravitational-potential-energy
  term: gravitational potential energy
  pronunciation: grav-ih-TAY-shun-ul puh-TEN-shul EN-er-jee
  plain: 'The energy of two bodies because of their distance: −[[GMm|r]]. It is 0 when they are infinitely far apart and negative everywhere nearer.'
  like: A debt that gets smaller as you climb.
  example: Twice as far from the center, it is half as far below zero.
  visual:
    kind: graph
    params:
      fn: recip
      a: -1
      xr:
      - 1
      - 5
      yr:
      - -1.3
      - 0.3
      hlines:
      - 0
      points:
      - - 1
        - -1
        - at R
      - - 3
        - -0.333
        - at 3R
    caption: The energy, in units of GMm/R, against the distance in planet radii.
- id: physics-1/gravity-waves-fluids-and-heat/term/escape-speed
  term: escape speed
  pronunciation: ih-SKAYP speed
  plain: 'The speed at which something that only coasts can leave a body for good: √{[[2GM|r]]} at the distance r from its center.'
  like: Enough money to pay off a debt, with nothing left over.
  example: Where a circular orbit has 3.0 km/s, escape takes √2 × 3.0 ≈ 4.2 km/s.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Circular orbit
        - "3.0 km/s"
      - - Factor
        - × √2
      - - Escape
        - "4.2 km/s"
    caption: Two speeds at the same distance from the center.
- id: physics-1/gravity-waves-fluids-and-heat/term/simple-harmonic-motion
  term: simple harmonic motion
  pronunciation: SIM-pul har-MON-ik MOH-shun
  aliases:
  - SHM
  plain: Back-and-forth motion under a pull toward the middle that grows in step with the distance, F = −kx. Its period does not depend on the amplitude.
  like: A weight that bobs on a spring.
  example: A 1.0 kg mass on a 25 N/m spring has ω = 5.0 rad/s and T ≈ 1.26 s.
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 12.57
      yr:
      - -1.5
      - 1.5
      marks:
      - amplitude
      - period
    caption: 'Displacement from the middle against time: a cosine that repeats after one period.'
- id: physics-1/gravity-waves-fluids-and-heat/term/amplitude
  term: amplitude
  pronunciation: AM-plih-tood
  plain: The greatest distance from the middle in a swing or a wave. It is half of the whole way from end to end.
  like: How far a playground swing gets from where it hangs at rest.
  example: A mark that moves between 3 cm and 11 cm on a ruler has an amplitude of 4 cm.
  visual:
    kind: number_line
    params:
      lo: 3
      hi: 11
      lo_closed: true
      hi_closed: true
      marks:
      - - 3
        - end
      - - 7
        - middle
      - - 11
        - end
    caption: From the middle at 7 cm it is 4 cm to either end.
- id: physics-1/gravity-waves-fluids-and-heat/term/damping
  term: damping
  pronunciation: DAM-ping
  plain: The loss of energy from a swing through friction or drag, which makes the amplitude shrink.
  like: A playground swing left to itself.
  example: If each swing keeps 80% of the amplitude, about 51% is left after three.
  visual:
    kind: fntable
    params:
      in: swings
      out: amplitude
      x:
      - "0"
      - "1"
      - "2"
      - "3"
      "y":
      - "100%"
      - "80%"
      - "64%"
      - "51%"
    caption: Each swing multiplies the amplitude by 0.80.
- id: physics-1/gravity-waves-fluids-and-heat/term/natural-frequency
  term: natural frequency
  pronunciation: NACH-er-ul FREE-kwun-see
  plain: 'The frequency at which something swings by itself after one push, if friction is small: [[1|2π]]√{[[k|m]]} for a mass on a spring.'
  like: The rhythm a swing keeps when nobody pushes it.
  example: With k = 160 N/m and m = 0.10 kg, ω = 40 rad/s and f_{0} ≈ 6.4 Hz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - k ÷ m
        - "1,600"
      - - Root
        - ω = 40 rad/s
      - - ÷ 2π
        - "6.4 Hz"
    caption: From the spring and the mass to the natural frequency.
- id: physics-1/gravity-waves-fluids-and-heat/term/resonance
  term: resonance
  pronunciation: REZ-uh-nuns
  plain: The large swing that builds up when small pushes come at the natural frequency, or very near it.
  like: Pushing a child on a swing once in every swing.
  example: A swing with a rhythm of 0.5 Hz goes highest when it is pushed every 2 seconds.
  visual:
    kind: fntable
    params:
      in: push ÷ natural
      out: response
      x:
      - "0.6"
      - "0.9"
      - "1.0"
      - "1.1"
      - "2.0"
      "y":
      - "1.5"
      - "3.8"
      - "5.0"
      - "3.3"
      - "0.3"
    caption: 'With light damping: how many times farther the mass swings than the same force, held steady, would move it.'
- id: physics-1/gravity-waves-fluids-and-heat/term/mechanical-wave
  term: mechanical wave
  pronunciation: muh-KAN-ih-kul wayv
  plain: A disturbance that travels through a material and carries energy, while the material stays near its place.
  like: News that runs down a line of people who do not walk.
  example: A voice crosses the room. The air of the room does not.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Your hand
        - energy goes in
      - - The rope
        - passes it on
      - - The far end
        - energy arrives
    caption: The energy makes the trip. The rope does not.
- id: physics-1/gravity-waves-fluids-and-heat/term/transverse-wave
  term: transverse wave
  pronunciation: tranz-VURS wayv
  plain: A wave in which the material moves across the direction in which the wave travels.
  like: People who stand up and sit down while a wave runs around the stadium.
  example: On a shaken rope the wave runs sideways and each piece of rope moves up and down.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 8
        - 0
        - wave
      - - 6
        - 0
        - 6
        - 2.5
        - up
      guides:
      - - 6
        - 0
        - 6
        - -2.5
      angle: []
    caption: The wave goes to the right. A piece of the rope moves up, then down along the dashed line.
- id: physics-1/gravity-waves-fluids-and-heat/term/longitudinal-wave
  term: longitudinal wave
  pronunciation: lon-jih-TOOD-un-ul wayv
  plain: A wave in which the material moves back and forth along the direction in which the wave travels.
  like: A bump that runs through a row of shopping carts.
  example: 'Sound in air: the air is squeezed and spread along the path of the sound.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 2
        - 7
        - 2
        - wave
      - - 3
        - 0
        - 5
        - 0
        - air
      guides:
      - - 1
        - 0
        - 3
        - 0
      angle: []
    caption: The wave goes to the right. The air moves right, then left along the dashed line.
- id: physics-1/gravity-waves-fluids-and-heat/term/wavelength
  term: wavelength
  pronunciation: WAYV-length
  plain: The distance from one crest of a wave to the next, written with the Greek letter λ.
  like: The length of one repeat in a wallpaper pattern.
  example: Four crests in a row that span 6 m have three gaps, so λ = 2 m.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 6
      lo_closed: true
      hi_closed: true
      marks:
      - - 0
        - crest
      - - 2
        - crest
      - - 4
        - crest
      - - 6
        - crest
    caption: 'Crests at 0, 2, 4 and 6 m: count the gaps, not the crests.'
- id: physics-1/gravity-waves-fluids-and-heat/term/hertz
  term: hertz
  pronunciation: hurts
  aliases:
  - Hz
  plain: 'The unit of frequency, written Hz: one cycle each second.'
  like: A drummer's beats, counted by the second.
  example: A wing that beats 300 times in 2 s has a frequency of 150 Hz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Beats
        - "300"
      - - Time
        - "2 s"
      - - Frequency
        - "150 Hz"
    caption: Divide the cycles by the seconds.
- id: physics-1/gravity-waves-fluids-and-heat/term/doppler-effect
  term: Doppler effect
  pronunciation: DOP-ler ih-FEKT
  plain: The change of the frequency you receive when the source or you move. Coming together raises it, moving apart lowers it.
  like: Walk toward a line of people, and they pass you faster.
  example: A 500 Hz whistle that comes at 43 m/s is heard at 500 × [[343|300]] ≈ 572 Hz.
  visual:
    kind: value_rows
    params:
      headings:
      - Whistle
      - You hear
      rows:
      - - coming
        - "572 Hz"
      - - at rest
        - "500 Hz"
      - - leaving
        - "444 Hz"
      focus:
      - 2
    caption: 'One whistle: coming at 43 m/s, at rest, and leaving at 43 m/s. Sound moves at 343 m/s.'
- id: physics-1/gravity-waves-fluids-and-heat/term/intensity
  term: intensity
  pronunciation: in-TEN-sih-tee
  plain: The power a wave carries through each square meter that faces it, in W/m².
  like: How much rain falls on one paving stone.
  example: "10 W spread evenly over 2 m² have an intensity of 5 W/m²."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Power
        - "10 W"
      - - Area
        - "2 m²"
      - - Intensity
        - "5 W/m²"
    caption: Divide the power by the area it goes through.
- id: physics-1/gravity-waves-fluids-and-heat/term/decibel
  term: decibel
  pronunciation: DES-ih-bel
  aliases:
  - decibels
  - dB
  plain: The unit of sound level, written dB. Ten times the intensity adds 10 dB.
  like: Counting the zeros of a number instead of writing it out.
  example: From 50 dB to 90 dB the intensity grows 10,000 times.
  visual:
    kind: note
    params:
      lines:
      - "+3 dB: about 2 times"
      - "+10 dB: 10 times"
      - "+20 dB: 100 times"
      - "+40 dB: 10,000 times"
    caption: What is added to the level, and what it does to the intensity.
- id: physics-1/gravity-waves-fluids-and-heat/term/superposition
  term: superposition
  pronunciation: soo-per-puh-ZISH-un
  plain: Where waves overlap, their displacements add. Afterward each wave goes on unchanged. This holds for waves that are not too large.
  like: Two rings of ripples that cross on a pond.
  example: A crest of 4 cm on a trough of 1 cm stands 3 cm high.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Crest
        - "+4 cm"
      - - Trough
        - −1 cm
      - - Together
        - "+3 cm"
    caption: Heights add with their signs.
- id: physics-1/gravity-waves-fluids-and-heat/term/standing-wave
  term: standing wave
  pronunciation: STAN-ding wayv
  plain: A fixed pattern made by equal waves that run both ways. Some points never move, and those halfway between them swing the most.
  like: A jump rope that swings in place.
  example: A 2 m cord with 4 arches has arches of 0.5 m and a wavelength of 1 m.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.2832
      yr:
      - -1.4
      - 1.4
      compare:
        fn: sin
        A: -1
        w: 2
        phi: 0
        B: 0
      hlines:
      - 0
    caption: A cord with 4 arches at its two farthest positions, half a period apart.
- id: physics-1/gravity-waves-fluids-and-heat/term/node
  term: node
  pronunciation: nohd
  aliases:
  - nodes
  plain: A point of a standing wave that never moves. Neighboring nodes are half a wavelength apart.
  like: The pivot of a seesaw.
  example: With λ = 60 cm there is a node every 30 cm.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 90
      lo_closed: true
      hi_closed: true
      marks:
      - - 0
        - node
      - - 30
        - node
      - - 60
        - node
      - - 90
        - node
    caption: 'A string of 90 cm with three arches and λ = 60 cm: nodes at 0, 30, 60 and 90 cm.'
- id: physics-1/gravity-waves-fluids-and-heat/term/antinode
  term: antinode
  pronunciation: AN-tee-nohd
  aliases:
  - antinodes
  plain: The place halfway between two neighboring nodes, where a standing wave swings widest.
  like: The seats at the ends of a seesaw.
  example: Between nodes at 10 cm and 30 cm, the antinode is at 20 cm.
  visual:
    kind: number_line
    params:
      lo: 10
      hi: 30
      lo_closed: true
      hi_closed: true
      marks:
      - - 10
        - node
      - - 20
        - antinode
      - - 30
        - node
    caption: The antinode lies in the middle, a quarter of a wavelength from each node.
- id: physics-1/gravity-waves-fluids-and-heat/term/harmonics
  term: harmonics
  pronunciation: har-MON-iks
  aliases:
  - harmonic
  - fundamental
  plain: The frequencies at which a standing wave fits a string or a pipe. The lowest is the fundamental, and the others are whole multiples of it.
  like: Cutting a rope into 1, 2 or 3 equal arches.
  example: A string with a fundamental of 60 Hz can also sound at 120, 180 and 240 Hz.
  visual:
    kind: fntable
    params:
      in: "n"
      out: f (Hz)
      x:
      - 1
      - 2
      - 3
      - 4
      "y":
      - 60
      - 120
      - 180
      - 240
    caption: The harmonics of a string that is tied at both ends.
- id: physics-1/gravity-waves-fluids-and-heat/term/beats
  term: beats
  pronunciation: beets
  plain: The slow pulsing of two tones of almost the same frequency. Its rate is the difference of the two frequencies.
  like: The turn signals of two cars, drifting in and out of step.
  example: "200 Hz and 203 Hz together pulse 3 times a second."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - One tone
        - "203 Hz"
      - - The other
        - "200 Hz"
      - - Beats
        - "3 each second"
    caption: Subtract the two frequencies.
- id: physics-1/gravity-waves-fluids-and-heat/term/pressure
  term: pressure
  pronunciation: PRESH-er
  plain: 'Force divided by the area it pushes on at a right angle. Its unit is the pascal: 1 Pa = 1 N/m².'
  like: The same foot in a pointed heel and in a flat sole.
  example: "30 N on 0.020 m² make a pressure of 1,500 Pa."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Force
        - "30 N"
      - - Area
        - "0.020 m²"
      - - Pressure
        - "1,500 Pa"
    caption: Divide the force by the area.
- id: physics-1/gravity-waves-fluids-and-heat/term/fluid
  term: fluid
  pronunciation: FLOO-id
  aliases:
  - fluids
  plain: 'Anything that flows and takes the shape of what holds it: a liquid or a gas.'
  like: Honey and wind, but not a brick.
  example: Water, oil, steam and air are fluids.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          Fluid[Fluid] --> Liquid[Liquid: water]
          Fluid --> Gas[Gas: air]
      title: Two kinds of fluid
    caption: Liquids and gases both flow.
- id: physics-1/gravity-waves-fluids-and-heat/term/density
  term: density
  pronunciation: DEN-sih-tee
  plain: 'The mass of each cubic meter of something: ρ = [[m|V]], in kg/m³.'
  like: How tightly a suitcase is packed.
  example: A rock of 5,000 kg that fills 2 m³ has a density of 2,500 kg/m³.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Mass
        - "5,000 kg"
      - - Volume
        - "2 m³"
      - - Density
        - "2,500 kg/m³"
    caption: Divide the mass by the volume.
- id: physics-1/gravity-waves-fluids-and-heat/term/gauge-pressure
  term: gauge pressure
  pronunciation: gayj PRESH-er
  plain: A pressure minus the pressure of the air outside. The absolute pressure is the gauge pressure plus that of the air.
  like: Your height above the floor, not above the sea.
  example: A ball pumped to 60 kPa on the gauge holds air at about 161 kPa absolute.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Gauge
        - "60 kPa"
      - - Air outside
        - + 101.3 kPa
      - - Absolute
        - "161.3 kPa"
    caption: Add the pressure of the air to get the absolute pressure.
- id: physics-1/gravity-waves-fluids-and-heat/term/pascals-principle
  term: Pascal's principle
  pronunciation: pas-KALZ PRIN-sih-pul
  plain: Pressure added to an enclosed fluid at rest is passed on in full to every part of it.
  like: Squeeze a full bottle anywhere, and the cap feels it.
  example: Add 50 kPa under one piston, and the pressure rises by 50 kPa under the other.
  visual:
    kind: value_rows
    params:
      headings:
      - Piston
      - Before
      - After
      rows:
      - - small
        - "100 kPa"
        - "150 kPa"
      - - large
        - "100 kPa"
        - "150 kPa"
      focus: []
    caption: Push on one piston, and both read the same rise.
- id: physics-1/gravity-waves-fluids-and-heat/term/buoyant-force
  term: buoyant force
  pronunciation: BOY-unt forss
  aliases:
  - Archimedes' principle
  plain: 'The push of a fluid upward on a body in it: ρ_{f}V_{sub}g, the weight of the fluid that the body has pushed aside.'
  like: The help you get when you lift a friend in a pool.
  example: A body that pushes aside 2.0 kg of water is pushed up with 19.6 N.
  visual:
    kind: fntable
    params:
      in: water aside (kg)
      out: push up (N)
      x:
      - "1"
      - "2"
      - "5"
      - "10"
      "y":
      - "9.8"
      - "19.6"
      - "49"
      - "98"
    caption: 'Archimedes'' principle: each kilogram of water pushed aside gives 9.8 N of push upward.'
- id: physics-1/gravity-waves-fluids-and-heat/term/continuity-equation
  term: continuity equation
  pronunciation: kon-tih-NOO-ih-tee ih-KWAY-zhun
  plain: 'A_{1}v_{1} = A_{2}v_{2}: in a pipe full of liquid, the same volume passes every place each second.'
  like: A river that runs fast where its bed is narrow.
  example: Where the area shrinks from 12 cm² to 3 cm², the speed grows 4 times.
  visual:
    kind: fntable
    params:
      in: area (cm²)
      out: speed (m/s)
      x:
      - 12
      - 6
      - 4
      - 3
      "y":
      - 1
      - 2
      - 3
      - 4
    caption: Area times speed is 12 in every column.
- id: physics-1/gravity-waves-fluids-and-heat/term/bernoullis-equation
  term: Bernoulli's equation
  pronunciation: ber-NOO-leez ih-KWAY-zhun
  plain: 'Along a steady flow of one density, without friction or pumps, P + [[1|2]]ρv² + ρgy keeps the same value: energy conservation for each cubic meter.'
  like: One budget with three items and a fixed total. If one item grows, the other two together must shrink.
  example: In a level pipe, water that speeds up from 1 m/s to 3 m/s loses 4,000 Pa of pressure.
  visual:
    kind: value_rows
    params:
      headings:
      - In kPa
      - wide, 1 m/s
      - narrow, 3 m/s
      rows:
      - - P
        - "50.0"
        - "46.0"
      - - ½ρv²
        - "0.5"
        - "4.5"
      - - sum
        - "50.5"
        - "50.5"
      focus:
      - 3
    caption: 'Water in a level pipe: the sum is the same at both places.'
- id: physics-1/gravity-waves-fluids-and-heat/term/temperature
  term: temperature
  pronunciation: TEM-pruh-cher
  plain: How hot something is. It decides which way heat flows. In a gas it tells the average energy of flight of the molecules.
  like: The level of the water in a tank.
  example: A room at 20 °C is at 293.15 K.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: null
      lo_closed: true
      marks:
      - - 0
        - "0"
      - - 273.15
        - ice melts
      - - 373.15
        - water boils
    caption: The kelvin scale starts at absolute zero and has no upper end. Ice melts at 273.15 K and water boils at about 373.15 K.
- id: physics-1/gravity-waves-fluids-and-heat/term/heat
  term: heat
  pronunciation: heet
  plain: Energy that passes from a hotter thing to a colder one because of the difference in temperature. It is measured in joules.
  like: Water that runs from a high tank to a low one.
  example: A hot spoon in cool milk gives heat to the milk until both are equally warm.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          Spoon[Hot spoon] -->|heat| Milk[Cool milk]
      title: Which way heat goes
    caption: By itself, heat goes only from hot to cold.
- id: physics-1/gravity-waves-fluids-and-heat/term/specific-heat
  term: specific heat
  pronunciation: spuh-SIF-ik heet
  plain: The heat that warms 1 kg of a material by 1 °C, in J/(kg·°C).
  like: The price of one degree, for each kilogram.
  example: Warming 2 kg of aluminum by 10 °C takes 2 × 900 × 10 = 18,000 J.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Specific heat, J/(kg·°C)
        data:
          values:
          - m: Water
            c: 4184
          - m: Ice
            c: 2100
          - m: Aluminum
            c: 900
          - m: Iron
            c: 450
          - m: Copper
            c: 385
        mark: bar
        encoding:
          x:
            field: m
            type: nominal
            sort: null
            title: Material
          "y":
            field: c
            type: quantitative
            title: J/(kg·°C)
    caption: Water takes far more heat for one degree than metals do.
- id: physics-1/gravity-waves-fluids-and-heat/term/latent-heat
  term: latent heat
  pronunciation: LAY-tunt heet
  plain: The heat that melts or boils 1 kg of a material while its temperature stays the same, in J/kg. Its full name is specific latent heat.
  like: 'A toll at a bridge: you pay it and are no farther along the road.'
  example: Melting 0.010 kg of ice at 0 °C takes 3,330 J.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Ice at 0 °C
        - "0.010 kg"
      - - Heat in
        - + 3,330 J
      - - Water at 0 °C
        - "0.010 kg"
    caption: The state changes. The temperature does not.
- id: physics-1/gravity-waves-fluids-and-heat/term/kelvin
  term: kelvin
  pronunciation: KEL-vin
  aliases:
  - kelvins
  - absolute zero
  plain: The unit of temperature counted from absolute zero, the lowest temperature there can be. A kelvin is as large as a Celsius degree.
  like: Counting floors from the lowest basement.
  example: −73.15 °C is 200 K.
  visual:
    kind: note
    params:
      lines:
      - K = °C + 273.15
      - "0 K = −273.15 °C"
      - a change of 1 K = a change of 1 °C
    caption: From Celsius to kelvins.
- id: physics-1/gravity-waves-fluids-and-heat/term/ideal-gas
  term: ideal gas
  pronunciation: eye-DEE-ul gas
  plain: A gas so thin that its molecules hardly affect one another between hits. It obeys PV = nRT.
  like: A few flies in a large hall.
  example: The air in a room comes very close to one.
  visual:
    kind: note
    params:
      lines:
      - PV = nRT
      - P in pascals, absolute
      - V in cubic meters
      - T in kelvins
    caption: The law of an ideal gas and the units it needs.
- id: physics-1/gravity-waves-fluids-and-heat/term/mole
  term: mole
  pronunciation: mohl
  aliases:
  - moles
  - mol
  plain: An amount of 6.022 × 10^{23} particles, such as molecules or atoms, written mol.
  like: A dozen, for very small things.
  example: "4.0 g of helium are one mole of helium atoms."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Helium
        - "8.0 g"
      - - One mole
        - "4.0 g"
      - - Amount
        - "2.0 mol"
    caption: Divide the mass by the mass of one mole.
- id: physics-1/gravity-waves-fluids-and-heat/term/rms-speed
  term: rms speed
  pronunciation: ar em ESS speed
  plain: The square root of the average of the squared speeds. Energy goes with v², so this is the speed that fits the average energy.
  like: An average that gives the fast ones more weight.
  example: For 300, 400 and 500 m/s it is about 408 m/s, a little above the plain average of 400.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Squares ÷ 10⁴
        - "9, 16, 25"
      - - Their average
        - "16.67"
      - - Root × 100
        - "408 m/s"
    caption: Square 300, 400 and 500, here counted in ten thousands. Average the squares, then take the root.
- id: physics-1/gravity-waves-fluids-and-heat/term/internal-energy
  term: internal energy
  pronunciation: in-TUR-nul EN-er-jee
  plain: 'The energy of all the motions and pulls of the molecules inside a thing. Heat and work change it: ΔU = Q − W.'
  like: The balance of a bank account.
  example: "20 J of heat go in and the gas does 5 J of work: its internal energy rises by 15 J."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Heat in
        - "+20 J"
      - - Work done
        - −5 J
      - - Change
        - "+15 J"
    caption: What went in, less what was paid out.
- id: physics-1/gravity-waves-fluids-and-heat/term/entropy
  term: entropy
  pronunciation: EN-truh-pee
  plain: A measure of in how many ways the atoms can share out places and energy while a thing looks the same. Heat Q that goes in reversibly at the temperature T adds [[Q|T]].
  like: 'A shuffled deck: countless mixed orders, one sorted one.'
  example: A lake at 300 K that takes in 600 J gains 2 J/K.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Heat in
        - "600 J"
      - - Temperature
        - "300 K"
      - - Entropy
        - "+2 J/K"
    caption: Divide the heat by the kelvin temperature.
- id: physics-1/gravity-waves-fluids-and-heat/term/carnot-limit
  term: Carnot limit
  pronunciation: kar-NOH LIM-it
  plain: 'The highest efficiency that any engine can have between two temperatures: 1 − [[T_{C}|T_{H}]], in kelvins.'
  like: A speed limit that no better engine can lift.
  example: Between 450 K and 300 K it is [[1|3]], about 33%.
  visual:
    kind: fntable
    params:
      in: hot side (K)
      out: limit
      x:
      - 400
      - 500
      - 600
      - 1000
      "y":
      - "25%"
      - "40%"
      - "50%"
      - "70%"
    caption: The limit with a cold side at 300 K. A hotter hot side raises it.
```
