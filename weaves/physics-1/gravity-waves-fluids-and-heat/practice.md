---
id: c78e21a0-9160-5c3c-9017-b2d228ad4f91
slug: practice
title: 'Gravity, waves, fluids, and heat: practice'
version: "1.0.0"
contentType: exercise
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
---

# Gravity, waves, fluids, and heat: practice

## Worked examples

```quarry-examples
- id: physics-1/gravity-waves-fluids-and-heat/example/height-or-speed
  title: Height or speed?
  q: How much energy does it take to bring 1.0 kg from rest on the ground into a circular orbit 400 km up, and how much of it goes into the height? For Earth, GM = 3.986 × 10^{14} m³/s² and the radius is 6.371 × 10^{6} m. Leave out the air and the turning of Earth.
  steps:
  - do: r = 6.371 × 10^{6} + 0.400 × 10^{6} = 6.771 × 10^{6} m.
    because: Orbits are measured from the center.
  - do: 'Height: ΔU = [[GMm|R]] − [[GMm|r]] ≈ 6.2565 × 10^{7} − 5.8869 × 10^{7} ≈ 0.370 × 10^{7} J.'
    because: U = −[[GMm|r]], and the change is the end minus the start.
  - do: 'Speed: K = [[GMm|2r]] ≈ 2.943 × 10^{7} J.'
    because: On a circular orbit v² = [[GM|r]].
  - do: Together 3.313 × 10^{7} J. The height has [[0.370|3.313]] ≈ 11% of it.
    because: On the ground the kilogram had no kinetic energy.
  a: |-
    About 3.31 × 10^{7} J
    Only about 11% goes into the height. The rest is speed.
  check: 'With a constant g, the climb would take 9.8 × 400,000 = 3.92 × 10^{6} J. The true 3.70 × 10^{6} J is a little less, because g gets weaker on the way up. The total another way: the energy is −[[GMm|R]] ≈ −6.2565 × 10^{7} J on the ground and −[[GMm|2r]] ≈ −2.9434 × 10^{7} J on the orbit, which is 3.313 × 10^{7} J more. And 0.370 ÷ 3.313 ≈ 0.11.'
- id: physics-1/gravity-waves-fluids-and-heat/example/a-tube-that-bobs
  title: A tube that bobs
  q: A tube with straight sides, a flat bottom and some sand in it floats upright, with 0.25 m of it under water. You push it down a little and let go. Show that it moves in simple harmonic motion, and find its period. Leave out the drag and the water that moves with it.
  steps:
  - do: At rest mg = ρAdg, so m = ρAd, with d = 0.25 m and A the area of the tube's cross-section.
    because: A floating body pushes aside its own mass of water.
  - do: Pushed down by x, it is pushed back up with the extra force ρAgx.
    because: It pushes aside the extra volume Ax. The weight has not changed.
  - do: So F = −kx with k = ρAg.
    because: The push back grows in step with x, and that is the mark of simple harmonic motion.
  - do: ω² = [[k|m]] = [[ρAg|ρAd]] = [[g|d]], so T = 2π√{[[d|g]]} = 2π√{[[0.25|9.8]]} ≈ 1.0 s.
    because: The density of the water and the width of the tube cancel.
  a: T = 2π√{[[d|g]]} ≈ 1.0 s
  check: 'Units: m ÷ (m/s²) = s², and the root is seconds. A pendulum 0.25 m long has the same formula and the same period.'
- id: physics-1/gravity-waves-fluids-and-heat/example/one-string-a-little-tighter
  title: One string a little tighter
  q: Two strings of the same kind and length both sound at 220 Hz. You raise the tension of one of them by 2.0%. How many beats a second do you hear when both sound together?
  steps:
  - do: f goes as √{F_{T}}.
    because: f = [[v|2L]] and v = √{[[F_{T}|μ]]}. L and μ have not changed.
  - do: The new frequency is 220 × √{1.020} ≈ 220 × 1.00995 ≈ 222.2 Hz.
    because: "2.0% more means a factor of 1.020."
  - do: "222.2 − 220 = 2.2 beats a second."
    because: The rate of the beats is the difference of the two frequencies.
  a: About 2.2 beats a second, or 11 in 5 seconds
  check: "1.01² = 1.0201, so the root of 1.020 is very nearly 1.01. That is 1.0% more, and 1.0% of 220 Hz is 2.2 Hz."
- id: physics-1/gravity-waves-fluids-and-heat/example/what-hot-air-can-lift
  title: What hot air can lift
  q: A balloon holds 2,200 m³ of air at 95 °C. The air outside is at 15 °C, and the pressure is 101.3 kPa inside and out. One mole of air has a mass of 0.0290 kg. How many kilograms can the balloon hold up, its own skin and basket included?
  steps:
  - do: Outside, 1 m³ holds [[P|RT]] = [[101,300|8.314 × 288.15]] ≈ 42.3 mol, which is 42.3 × 0.0290 ≈ 1.226 kg.
    because: This is PV = nRT for one cubic meter.
  - do: Inside, 1 m³ holds [[101,300|8.314 × 368.15]] ≈ 33.1 mol, which is about 0.960 kg.
    because: At the same pressure, hotter air has fewer molecules in each cubic meter.
  - do: Each cubic meter can carry 1.226 − 0.960 = 0.266 kg.
    because: The buoyant force is the weight of the cool air pushed aside, and the hot air inside must be carried too.
  - do: "2,200 × 0.266 ≈ 590 kg."
    because: Every cubic meter carries the same.
  a: About 590 kg
  check: The balloon pushes aside 2,200 × 1.226 ≈ 2,700 kg of cool air. The hot air has [[288.15|368.15]] ≈ 78% of that mass, so 22% of 2,700 kg is left, about 590 kg.
- id: physics-1/gravity-waves-fluids-and-heat/example/a-power-plant-on-a-river
  title: A power plant on a river
  q: A power plant turns 40% of its heat into work and delivers 600 MW. A river that brings 120 m³ of water each second carries the waste heat away. By how much does the river get warmer?
  steps:
  - do: 'Heat taken in each second: [[600|0.40]] = 1,500 MJ.'
    because: Efficiency is work divided by heat taken in. A megawatt, 1 MW, is a million joules each second.
  - do: 'Waste heat each second: 1,500 − 600 = 900 MJ = 9.00 × 10^{8} J.'
    because: Q_{C} = Q_{H} − W.
  - do: 'Water each second: 120 × 1,000 = 1.20 × 10^{5} kg.'
    because: A cubic meter of water has a mass of 1,000 kg.
  - do: ΔT = [[Q|mc]] = [[9.00 × 10^{8}|(1.20 × 10^{5})(4,184)]] ≈ 1.8 °C.
    because: The water stays a liquid, so Q = mcΔT.
  a: By about 1.8 °C
  check: Warming 1.20 × 10^{5} kg of water by 1 °C takes about 502 MJ, and 900 ÷ 502 ≈ 1.8.
```

## Traps

```quarry-traps
- Measuring r from the ground in place of the center of the planet.
- Taking the period of a spring or a small swing to grow with the amplitude.
- Thinking that a higher frequency makes a wave travel faster. The material sets the speed.
- Giving a pipe that is closed at one end the even harmonics too.
- Using the density of the body in the buoyant force, in place of the density of the fluid.
- Leaving out the latent heat when a path crosses a melting or boiling point.
- Putting °C or a gauge pressure into PV = nRT, or °C into Carnot's limit.
```

## Quick checks

```quarry-quick
- id: physics-1/gravity-waves-fluids-and-heat/quick/a-probe-moves-from-2-to
  q: A probe moves from 2 to 8 planet radii from a planet's center. What happens to the planet's pull on it?
  a: It falls to [[1|16]]. The probe is 4 times as far away, and 4² = 16.
- id: physics-1/gravity-waves-fluids-and-heat/quick/two-satellites-circle-earth-one-at
  q: Two satellites circle Earth, one at 7,000 km and one at 28,000 km from its center. Which is faster, and by what factor?
  a: The inner one, by a factor of 2. The speed is √{[[GM|r]]}, and √4 = 2.
- id: physics-1/gravity-waves-fluids-and-heat/quick/a-block-on-a-spring-swings
  q: A block on a spring swings 2.0 times a second with an amplitude of 6 cm. How often does it swing with an amplitude of 3 cm?
  a: "2.0 times a second as well. The period of a spring does not depend on the amplitude."
- id: physics-1/gravity-waves-fluids-and-heat/quick/the-third-harmonic-of-a-string
  q: The third harmonic of a string tied at both ends is 360 Hz. What are the first and the second?
  a: "120 Hz and 240 Hz, because 360 ÷ 3 = 120 and 2 × 120 = 240."
- id: physics-1/gravity-waves-fluids-and-heat/quick/a-0-50-kg-block-of
  q: A 0.50 kg block of wood floats at rest on a pond. How large is the buoyant force on it?
  a: "4.9 N. It is at rest, so the push up equals the weight, 0.50 × 9.8."
- id: physics-1/gravity-waves-fluids-and-heat/quick/a-level-pipe-narrows-from-10
  q: A level pipe narrows from 10 cm² to 2 cm². What happens to the speed of the water and to its pressure?
  a: The speed is 5 times as high, and the pressure is lower.
- id: physics-1/gravity-waves-fluids-and-heat/quick/a-closed-steel-can-of-gas
  q: A closed steel can of gas goes from 27 °C to 177 °C. By what factor does its absolute pressure grow?
  a: By 1.5, because in kelvins the temperature goes from about 300 to about 450.
- id: physics-1/gravity-waves-fluids-and-heat/quick/in-each-cycle-an-engine-takes
  q: In each cycle an engine takes in 1,200 J and gives off 900 J. How much work does it do, and what is its efficiency?
  a: "300 J and 25%, because 1,200 − 900 = 300 and [[300|1,200]] = 0.25."
```
