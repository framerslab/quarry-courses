---
id: "872d5e55-248c-59a8-921d-c606f4a5beb9"
slug: gravitational-energy-and-escape-speed
title: Gravitational energy and escape speed
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Gravitational energy and escape speed

## In plain words

Throw a ball up. It slows, stops and comes back. Throw it harder and it climbs higher before it stops. Could you throw it so hard that it never comes back? Yes, because gravity weakens with distance. Each further kilometer costs less energy than the one before, and the whole climb, however far, costs no more than a fixed amount. Start with that much kinetic energy and you coast away for good. The speed this takes is called the **escape speed**. At Earth's surface, leaving out the air, it is about 11.2 km/s. To keep the accounts, call the energy of position zero very far away. Anywhere nearer you are below zero, as if in debt. This is the **gravitational potential energy**, and it is negative.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: -1
  xr:
  - 1
  - 6
  yr:
  - -1.3
  - 0.3
  hlines:
  - 0
  points:
  - - 1
    - -1
    - −1
  - - 2
    - -0.5
    - −1/2
  - - 4
    - -0.25
    - −1/4
caption: Potential energy against distance from the center. The bottom axis counts planet radii R, and the side axis counts in units of GMm/R. The curve climbs toward 0 and never crosses it.
```

![The graph of y = −1/x for x from 1 to 6.](./assets/diagrams/gravitational-energy-and-escape-speed-picture-1.svg)

## Why it works

Climb from r_{1} to a slightly larger r_{2}. The force falls from [[GMm|r_{1}²]] to [[GMm|r_{2}²]], and [[GMm|r_{1}r_{2}]] lies between the two. Take it as the force on this step. The shorter the step, the closer that is to the truth. Force times distance is then [[GMm|r_{1}r_{2}]](r_{2} − r_{1}) = [[GMm|r_{1}]] − [[GMm|r_{2}]]. Now add many short steps in a row. Each middle term comes once with a plus and once with a minus, so only the first and the last are left, however short the steps are made. On an endless climb the last one shrinks to 0. The full cost from r is [[GMm|r]]. With U = 0 at the far end, U here must be −[[GMm|r]].

## The rule

Take a round body of mass M, with its mass spread evenly around its center, and a far lighter mass m outside it, at distance r from the center. Then U = −[[GMm|r]], with U = 0 infinitely far away. While gravity is the only force that does work, E = [[1|2]]mv² − [[GMm|r]] stays the same. If E is negative, the mass is bound: it can never go beyond a certain distance. If E is 0 or more, it can leave for good, as long as its path does not run into the body. The escape speed at distance r is v_{esc} = √{[[2GM|r]]}, which is √2 times the speed of a circular orbit there. On a circular orbit K = [[GMm|2r]] and E = −[[GMm|2r]].

## How to do it

1. Compare the height with the planet's radius. If it is much smaller, mgh is close enough. If not, use U = −[[GMm|r]].
2. Write [[1|2]]mv² − [[GMm|r]] at the start and at the end, with each r measured from the center, and set the two equal.
3. At the top of a throw straight up, put v = 0. For the smallest speed that escapes, put E = 0.
4. Divide by m. The mass of the thing that moves cancels, as it did for orbits.

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/example
title: Enough fuel to leave?
q: The probe of the last lesson circles its dwarf planet at 258 m/s, where [[GM|r]] = 66,740 m²/s². Its last fuel can add 115 m/s in the direction it is moving. Will it leave for good?
steps:
- do: v_{esc} = √{2 × 66,740} = √{133,480} ≈ 365 m/s.
  because: Escape means E = 0, so [[1|2]]v² = [[GM|r]].
- do: After the burn the probe moves at 258 + 115 = 373 m/s.
  because: The burn is along the motion, so the speeds add.
- do: "373 is more than 365, so it leaves for good."
  because: Its energy is above 0.
a: Yes. It needs 365 m/s and has 373 m/s
check: For each kilogram, the energy after the burn is [[1|2]](373)² − 66,740 ≈ 69,560 − 66,740 = +2,820 J/kg. It is positive.
```

## The trap

Using mgh for a climb that is not small beside the planet. It treats g as constant, and g shrinks on the way up. A climb of one Earth radius costs [[1|2]]mgR, half of what mgh says.

## Other ways to see it

```quarry-ways
- label: By how much of the climb is paid
  text: Leaving a planet's surface for good costs [[GMm|R]]. By 2R from the center you have paid half of it. By 4R you have paid three quarters, and by 10R nine tenths. The endless stretch beyond 10R costs only the last tenth.
- label: From a circular orbit
  text: On a circular orbit the debt is [[GMm|r]] and the kinetic energy is [[GMm|2r]], half as much. So a satellite already has half of what it needs to leave. Doubling the kinetic energy means multiplying the speed by √2 ≈ 1.41, which is 41% more speed.
```

## Common mistakes

```quarry-counter
- wrong: A rocket has to reach 11.2 km/s, or it cannot leave Earth.
  why: 'Escape speed is for something that coasts, with nothing pushing it. It also falls with distance: at 4 Earth radii from the center it is half as large.'
  right: A rocket whose engine keeps pushing can leave at any speed. Once the engine stops, it needs the escape speed of the place where it is.
- wrong: A negative total energy must be a mistake.
  why: Only differences of potential energy mean anything, and the zero was put very far away by choice.
  right: Negative means bound. Every closed orbit has a negative total energy.
```

## Tips

- At the surface GM = gR², so the escape speed is also √{2gR}.
- Moving farther out must make U larger. From −10 to −5 is up, so check that your numbers go that way.

## Reminders

```quarry-remind
- skill: Conservation of mechanical energy
  text: While gravity alone does work, K + U at one moment equals K + U at any other.
- skill: Gravitation and Kepler orbits
  text: On a circular orbit v² = [[GM|r]], with r measured from the center.
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/ladder/rung-1-leave-the-moon
  title: 'Rung 1: leave the Moon'
  q: For the Moon, GM = 4.90 × 10^{12} m³/s² and the radius is 1.74 × 10^{6} m. What is the escape speed at its surface?
  steps:
  - do: '[[2GM|r]] = [[9.80 × 10^{12}|1.74 × 10^{6}]] ≈ 5.63 × 10^{6} m²/s².'
    because: At the surface, r is the Moon's radius.
  - do: v_{esc} = √{5.63 × 10^{6}} ≈ 2,370 m/s.
    because: Take the square root last.
  a: About 2.37 km/s
  check: '[[1|2]](2,370)² ≈ 2.81 × 10^{6}, and [[GM|r]] ≈ 2.82 × 10^{6}. The two agree.'
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/ladder/rung-2-the-same-rock-a-larger-planet
  title: 'Rung 2: the same rock, a larger planet'
  q: Two planets are made of the same rock, so each cubic meter of either has the same mass. One has 3 times the radius of the other. Compare their escape speeds.
  steps:
  - do: The larger planet has 3³ = 27 times the mass.
    because: Its volume is 27 times as large, and the rock is the same.
  - do: '[[GM|R]] is multiplied by [[27|3]] = 9, so v_{esc} is multiplied by √9 = 3.'
    because: The escape speed is √{[[2GM|R]]}.
  a: The larger planet's is 3 times as high
  check: Its surface field is multiplied by [[27|9]] = 3, and v_{esc} = √{2gR} by √{3 × 3} = 3.
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/ladder/rung-3-a-throw-that-falls-short
  title: 'Rung 3: a throw that falls short'
  q: From the surface of an airless asteroid of radius 480 km, a stone is shot straight up at 60% of the escape speed. How high does it rise above the surface?
  steps:
  - do: The starting kinetic energy is 0.60² = 0.36 of [[GMm|R]].
    because: At the full escape speed it would be exactly [[GMm|R]], and kinetic energy goes with the square of the speed.
  - do: "0.36[[GMm|R]] − [[GMm|R]] = −[[GMm|r]], so [[1|r]] = [[0.64|R]]."
    because: At the top the speed is 0, and all the energy is potential.
  - do: r = [[480 km|0.64]] = 750 km, so the height is 750 − 480 = 270 km.
    because: The distance r starts at the center.
  a: "270 km"
  check: '[[480|750]] = 0.64, so 0.64 of the debt is left at the top and 0.36 has been paid, which is the energy it started with.'
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/ladder/rung-4-more-energy-less-speed
  title: 'Rung 4: more energy, less speed'
  q: An 800 kg satellite moves from a circular orbit at r = 7.00 × 10^{6} m to one at twice that distance. For Earth, GM = 3.986 × 10^{14} m³/s². By how much does its total energy change, and what happens to its speed?
  steps:
  - do: GMm = 3.986 × 10^{14} × 800 ≈ 3.189 × 10^{17} J·m.
    because: This product appears in both energies.
  - do: E goes from −[[3.189 × 10^{17}|1.40 × 10^{7}]] ≈ −2.28 × 10^{10} J to −[[3.189 × 10^{17}|2.80 × 10^{7}]] ≈ −1.14 × 10^{10} J.
    because: On a circular orbit E = −[[GMm|2r]].
  - do: The change is +1.14 × 10^{10} J.
    because: −1.14 is 1.14 above −2.28.
  - do: The speed falls from √{[[GM|r]]} ≈ 7,550 m/s to 7,550 ÷ √2 ≈ 5,340 m/s.
    because: Farther out, a circular orbit is slower.
  a: "+1.14 × 10^{10} J\nThe speed falls from about 7,550 to 5,340 m/s"
  check: K falls from 2.28 to 1.14 and U rises from −4.56 to −2.28, all in units of 10^{10} J. The sum rises by 2.28 − 1.14 = 1.14.
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/flash/a-satellite-on-a-circular-orbit
  q: A satellite on a circular orbit moves at 5.0 km/s. What speed would take it away for good?
  a: About 7.1 km/s, which is √2 times as fast.
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/flash/where-is-gravitational-potential-energy-zero
  q: Where is the gravitational potential energy −[[GMm|r]] equal to zero?
  a: Infinitely far away. Everywhere nearer it is negative.
- id: physics-1/gravity-waves-fluids-and-heat/gravitational-energy-and-escape-speed/flash/does-a-heavier-stone-need-a
  q: Does a heavier stone need a higher speed to escape?
  a: No. It needs more energy, but the mass cancels from the speed √{[[2GM|r]]}.
```
