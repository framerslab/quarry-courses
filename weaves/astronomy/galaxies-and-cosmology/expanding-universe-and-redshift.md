---
id: "3d5ba2ba-eac3-5f82-a9cd-81d23b98355f"
slug: expanding-universe-and-redshift
title: The expanding universe
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The expanding universe

## In plain words

The space between distant galaxies is stretching, and it carries them apart. Think of raisin bread rising in the oven. Every raisin sees all the others move away, and a raisin twice as far off moves away twice as fast, because there is twice as much dough between them to swell. No raisin is the center of it. Galaxies show the same pattern: the farther away one is, the faster its distance from us grows. That is the **Hubble-Lemaître law**. Light is stretched on the way as well. Its waves arrive longer, and so redder, than they set out, which is called **cosmological redshift**. The more stretch, the longer the light has been traveling.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Speed (km/s) against distance
    data:
      values:
      - d: 0
        v: 0
      - d: 45
        v: 3150
      - d: 80
        v: 5600
      - d: 120
        v: 8400
      - d: 150
        v: 10500
    layer:
    - mark: line
      encoding:
        x:
          field: d
          type: quantitative
          title: Distance (Mpc)
        "y":
          field: v
          type: quantitative
          title: Speed (km/s)
    - mark: point
      encoding:
        x:
          field: d
          type: quantitative
        "y":
          field: v
          type: quantitative
caption: 'The Hubble-Lemaître law with 70 km/s for each Mpc: 3,150 km/s at 45 Mpc and 8,400 km/s at 120 Mpc.'
```

![Speed (km/s) against distance. Speed (km/s) by Distance (Mpc). 0 at 0, 3150 at 45, 5600 at 80, 8400 at 120 and 10,500 at 150.](./assets/diagrams/expanding-universe-and-redshift-picture-1.svg)

## Why it works

Suppose every distance between galaxies grows by 1 percent in some stretch of time. In that time a gap of 100 Mpc grows by 1 Mpc, and a gap of 500 Mpc grows by 5 Mpc. Speed is distance gained divided by time, so the speed is proportional to the distance. That holds for a watcher in any galaxy, so nobody needs to be at the center. A light wave on its way shares the stretch: if all distances double while it travels, its wavelength doubles too. So a redshift tells you how much the universe has grown since the light left.

## The rule

The Hubble-Lemaître law is v = H_{0} d, with the **Hubble constant** H_{0} ≈ 70 km/s for each Mpc. Redshift z, with a galaxy's own small motion left out, measures stretch: 1 + z = [[λ_{seen}|λ_{sent}]] = [[a_{now}|a_{then}]]. Here a is the **scale factor**. It says how long the distances between far-apart galaxies are, compared with today, so a_{now} = 1. For z below about 0.1, v ≈ c z. The Hubble time [[1|H_{0}]] is about 14 billion years. It is the time since everything was together if the speeds had never changed.

## How to do it

1. Find z from a line of known wavelength: the shift divided by the wavelength that was sent.
2. If z is below about 0.1, take v = c z and then d = [[v|H_{0}]].
3. If z is larger, do not turn it into a speed. Use a_{then} = [[1|1 + z]] to say how big distances were when the light left.
4. To find where a known line will turn up, multiply its wavelength by 1 + z.

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/example
title: From a spectral line to a distance
q: A red line of hydrogen has a wavelength of 656.3 nm in the lab. In the light of a galaxy it turns up at 674.7 nm. How far away is the galaxy? Use c = 3.00 × 10⁵ km/s and H_{0} = 70 km/s for each Mpc.
steps:
- do: z = [[674.7 − 656.3|656.3]] = [[18.4|656.3]] ≈ 0.0280.
  because: Redshift is the added length divided by the length that was sent.
- do: v = c z = 3.00 × 10⁵ × 0.0280 = 8,400 km/s.
  because: z is below 0.1, so the short formula is good.
- do: d = [[8,400|70]] = 120 Mpc.
  because: Solve v = H_{0} d for d.
a: "120 Mpc, about 390 million light-years"
check: "70 × 120 = 8,400 km/s, and 656.3 nm × 1.0280 ≈ 674.7 nm."
```

## The trap

Turning a large redshift into a speed with v = c z. At z = 4 that gives four times the speed of light. That is not how fast the galaxy's distance grows today, nor how fast it grew when the light left. The short formula is for z below about 0.1. Above that, read 1 + z as a stretch.

## Other ways to see it

```quarry-ways
- label: With four raisins
  text: Let the dough grow by half in an hour, so that every gap becomes one and a half times as long. A raisin 2 cm away ends up 3 cm away, so it moved at 1 cm an hour. One 8 cm away ends up 12 cm away, so it moved at 4 cm an hour. Four times the distance, four times the speed.
  visual:
    kind: fntable
    params:
      in: distance (cm)
      out: speed (cm/h)
      x:
      - 2
      - 4
      - 6
      - 8
      "y":
      - 1
      - 2
      - 3
      - 4
      eval:
      - 2
      - 8
    caption: Raisins in dough that grows by half in an hour. Speed goes in step with distance.
- label: With a slope
  text: 'Read across as distance in Mpc and up as speed in hundreds of km/s. The slope of the line is the Hubble constant: 0.75 on this graph stands for 75 km/s for each Mpc. The dashed line has a slope of 0.5. That would be a slower expansion, 50 km/s for each Mpc. Both lines start at 0, since at no distance there is nothing to stretch.'
  visual:
    kind: graph
    params:
      fn: line
      m: 0.75
      c: 0
      xr:
      - 0
      - 10
      yr:
      - 0
      - 8
      compare:
        fn: line
        m: 0.5
        c: 0
    caption: Speed against distance is a straight line through 0. Its slope is the Hubble constant. The steeper line is the faster expansion.
- label: With a wave on a rubber band
  text: 'Draw a wave on a rubber band and pull the band until it is three times as long. The crests are now three times as far apart. If light arrives with waves three times as long as when it set out, the distances between far-apart galaxies have become three times as long while it traveled. Astronomers write that as a redshift of 2, because redshift counts the added length: one wavelength became three, so two were added.'
```

## Common mistakes

```quarry-counter
- wrong: All galaxies move away from us, so we are at the center of the universe.
  why: In a loaf that rises evenly, every raisin sees all the others move away in the same pattern.
  right: A watcher in any galaxy finds the same law. No place is the center.
- wrong: 'Everything expands: atoms, the Earth and the Milky Way grow too.'
  why: Electric forces hold atoms and solid things together, and gravity holds planets, galaxies and groups together. They do not take part in the stretch.
  right: The gaps that grow are those between groups and clusters that are not bound to each other.
```

## Tips

- 978 divided by H_{0} gives the Hubble time in billions of years: 978 ÷ 70 ≈ 14.0.
- Nearby galaxies follow the law badly. Their own motions of a few hundred km/s can beat the expansion, and Andromeda is coming toward us.
- z = 1 means twice the length, z = 2 three times, z = 3 four times.

## Reminders

```quarry-remind
- skill: Spectral lines and the Doppler shift
  text: Each element absorbs and gives off light at its own set of wavelengths. Because the lab values are known, a shift in the whole set can be measured.
- skill: Galaxies and dark matter
  text: 'Distances to galaxies come from the distance ladder: parallax, then Cepheids, then Type Ia supernovae.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/ladder/rung-1-a-speed-from-a-distance
  title: 'Rung 1: a speed from a distance'
  q: A galaxy is 45 Mpc away. How fast is its distance from us growing, with H_{0} = 70 km/s for each Mpc?
  steps:
  - do: v = 70 × 45.
    because: Each Mpc adds 70 km/s.
  - do: v = 3,150 km/s.
    because: "7 × 45 = 315, and there is one more factor of 10."
  a: "3,150 km/s"
  check: '[[3,150|45]] = 70.'
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/ladder/rung-2-a-large-redshift
  title: 'Rung 2: a large redshift'
  q: Hydrogen gives off an ultraviolet line at 121.6 nm. In the light of a very distant galaxy the line has z = 4. At what wavelength do we see it? How large were distances in the universe when the light left, compared with today?
  steps:
  - do: λ_{seen} = 121.6 × (1 + 4) = 608 nm.
    because: The wavelength is multiplied by 1 + z.
  - do: a_{then} = [[1|1 + 4]] = 0.20.
    because: Distances have grown by the same factor as the wave.
  a: At 608 nm, which is orange light. Distances were one fifth of what they are now.
  check: '[[608 − 121.6|121.6]] = 4, and 0.20 × 5 = 1.'
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/ladder/rung-3-the-hubble-time
  title: 'Rung 3: the Hubble time'
  q: Find [[1|H_{0}]] in years for H_{0} = 70 km/s for each Mpc. Use 1 Mpc = 3.086 × 10¹⁹ km and 1 year = 3.156 × 10⁷ s.
  steps:
  - do: '[[1|H_{0}]] = [[3.086 × 10¹⁹ km|70 km/s]] ≈ 4.41 × 10¹⁷ s.'
    because: Write the Mpc in km. The kilometers cancel and seconds are left.
  - do: '[[4.41 × 10¹⁷|3.156 × 10⁷]] ≈ 1.40 × 10¹⁰ years.'
    because: Divide by the seconds in a year.
  a: About 14 billion years
  check: A galaxy 1 Mpc away at 70 km/s needs 14 billion years to cover 1 Mpc. One 10 Mpc away at 700 km/s needs the same time.
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/ladder/rung-4-two-answers-for-one-constant
  title: 'Rung 4: two answers for one constant'
  q: Cepheids and supernovae give H_{0} = 73.0, give or take 1.0. The oldest light in the universe, read with the standard model of cosmology, gives 67.4, give or take 0.5. (All are in km/s for each Mpc.) What distance does each value give for a galaxy with v = 5,000 km/s? What Hubble time does each give?
  steps:
  - do: d = [[5,000|73.0]] ≈ 68.5 Mpc, and d = [[5,000|67.4]] ≈ 74.2 Mpc.
    because: d = [[v|H_{0}]].
  - do: "14.0 × [[70|73.0]] ≈ 13.4 billion years, and 14.0 × [[70|67.4]] ≈ 14.5 billion years."
    because: The Hubble time is [[1|H_{0}]], so it shrinks when H_{0} grows. Scale from the 14.0 billion years that belong to 70.
  a: |-
    With 73.0: 68.5 Mpc and 13.4 billion years.
    With 67.4: 74.2 Mpc and 14.5 billion years.
    The two values differ by more than their stated errors. This disagreement is called the Hubble tension, and its cause is not known.
  check: 'The ratios match: [[74.2|68.5]] ≈ 1.08, [[14.5|13.4]] ≈ 1.08 and [[73.0|67.4]] ≈ 1.08.'
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/flash/a-galaxy-is-three-times-as
  q: A galaxy is three times as far away as another. How do their speeds of recession compare?
  a: The farther one's distance grows three times as fast.
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/flash/light-arrives-with-z-3-how
  q: Light arrives with z = 3. How much has the universe stretched since it left?
  a: The distances between far-apart galaxies are 4 times as long, because 1 + z = 4.
- id: astronomy/galaxies-and-cosmology/expanding-universe-and-redshift/flash/if-every-distant-galaxy-moves-away
  q: If every distant galaxy moves away from us, are we at the center?
  a: No. A watcher in any galaxy finds the same law.
```
