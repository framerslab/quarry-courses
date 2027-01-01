---
id: "4166a4ee-a42e-58fc-807d-5eae64d263c6"
slug: mechanical-waves-and-sound
title: Mechanical waves and sound
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Mechanical waves and sound

## In plain words

Flick the end of a long rope. A hump runs along it to the far end, but no piece of rope makes that trip. Each piece moves up, moves down, and passes the motion to its neighbor. A **mechanical wave** is a disturbance that travels through a material and carries energy, while the material stays near its place. When the pieces move across the direction of travel, as in the rope, it is a **transverse wave**. When they move back and forth along it, squeezed together and spread apart, it is a **longitudinal wave**. Sound in air is that kind. The distance from one crest to the next is the **wavelength**, written with the Greek letter λ (lambda). The number of crests that pass you each second is the frequency.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Height (cm) along the rope
    data:
      values:
      - x: 0
        "y": 0
      - x: 0.1
        "y": 1
      - x: 0.2
        "y": 1.73
      - x: 0.3
        "y": 2
      - x: 0.4
        "y": 1.73
      - x: 0.5
        "y": 1
      - x: 0.6
        "y": 0
      - x: 0.7
        "y": -1
      - x: 0.8
        "y": -1.73
      - x: 0.9
        "y": -2
      - x: 1
        "y": -1.73
      - x: 1.1
        "y": -1
      - x: 1.2
        "y": 0
      - x: 1.3
        "y": 1
      - x: 1.4
        "y": 1.73
      - x: 1.5
        "y": 2
      - x: 1.6
        "y": 1.73
      - x: 1.7
        "y": 1
      - x: 1.8
        "y": 0
      - x: 1.9
        "y": -1
      - x: 2
        "y": -1.73
      - x: 2.1
        "y": -2
      - x: 2.2
        "y": -1.73
      - x: 2.3
        "y": -1
      - x: 2.4
        "y": 0
    layer:
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Place on the rope (m)
        "y":
          field: "y"
          type: quantitative
          title: Height (cm)
          scale:
            domain:
            - -2.6
            - 3.2
    - mark: text
      data:
        values:
        - x: 0.3
          "y": 2
          label: crest
        - x: 1.5
          "y": 2
          label: crest
        - x: 0.9
          "y": 2
          label: λ = 1.2 m
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: "y"
          type: quantitative
        text:
          field: label
caption: A rope with a wave on it at one instant, like a photograph. The crests at 0.3 m and 1.5 m are one wavelength apart, 1.2 m.
```

![Height (cm) along the rope. Height (cm) by Place on the rope (m). From 0 at 0 up to 2 at 0.3, down to −2 at 0.9, up to 2 at 1.5, down to −2 at 2.1 and up to 0 at 2.4. Marked: crest, crest and λ = 1.2 m.](./assets/diagrams/mechanical-waves-and-sound-picture-1.svg)

## Why it works

Run along beside a hump on a rope, at its own speed v. From there the hump stands still, and rope streams through it at speed v. At the top, a short piece of length s follows a small arc of some radius R. The piece has mass μs, where μ is the mass of each meter, so it needs an inward force μs[[v²|R]]. The tension F_{T} at its two ends pulls slightly downward on both sides, by F_{T}[[s|R]] in all. Set the two equal, and s and R cancel: v² = [[F_{T}|μ]]. A tighter rope carries waves faster, and a heavier rope slower. The hump's size has dropped out, as long as the hump is low enough to leave the tension as it was.

## The rule

A wave with frequency f, period T and wavelength λ travels at v = [[λ|T]] = fλ. The source sets the frequency, and the material sets the speed. On the strings and in the air of this lesson, that speed is as good as the same for every frequency. In a wave with the shape of a sine curve, every point of the material moves in simple harmonic motion at the wave's frequency. On a string pulled with tension F_{T}, v = √{[[F_{T}|μ]]}, where the Greek letter μ (mu) stands for the mass of each meter of string. Sound in air at 20 °C travels at about 343 m/s. When a wave passes into another material, its frequency stays the same, and its speed and wavelength change together.

## How to do it

1. Ask what sets the speed: tension and mass per meter for a string, the material and its temperature for sound.
2. Ask what sets the frequency: the source, whatever is shaking.
3. Find the third quantity from v = fλ.
4. If the source or the listener moves, find the new frequency with the Doppler effect below.

## Table

```quarry-table
head:
- What you change
- Speed
- Frequency
- Wavelength
rows:
- - Shake the rope twice as often
  - same
  - "2 times"
  - '[[1|2]]'
- - Pull the rope 4 times as hard
  - "2 times"
  - same
  - "2 times"
- - Shake the rope a little wider
  - same
  - same
  - same
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/example
title: A motor shakes a line
q: A line 3.2 m long has a mass of 0.16 kg and is pulled tight with 45 N. A motor shakes one end 25 times a second. How fast do the waves travel, how long are they, and how long does a crest take to reach the other end?
steps:
- do: μ = [[0.16 kg|3.2 m]] = 0.050 kg/m.
  because: The formula needs the mass of one meter, not of the whole line.
- do: v = √{[[45|0.050]]} = √{900} = 30 m/s.
  because: Tension and mass per meter set the speed. The motor has no say in it.
- do: λ = [[v|f]] = [[30|25]] = 1.2 m.
  because: The motor sets the frequency, and the wavelength follows.
- do: t = [[3.2 m|30 m/s]] ≈ 0.11 s.
  because: The crest moves at a steady 30 m/s.
a: "30 m/s\n1.2 m\nAbout 0.11 s"
check: 'The period is [[1|25]] = 0.040 s, and in that time a wave at 30 m/s moves 30 × 0.040 = 1.2 m, one wavelength. The line is [[3.2|1.2]] ≈ 2.67 wavelengths long, so a crest needs 2.67 periods to cross it: 2.67 × 0.040 ≈ 0.11 s.'
```

## The trap

Thinking that a higher frequency makes a wave go faster. On the same string, or in the same air, twice the frequency gives half the wavelength, and the speed stays where the material set it.

## Other ways to see it

```quarry-ways
- label: Two photographs, one period apart
  text: Photograph the rope, wait exactly one period, and photograph it again. The two pictures look the same, because every piece has finished one full cycle. But each crest now stands where the next one stood. The wave has moved one wavelength in one period, so v = [[λ|T]] = fλ.
- label: As a wave in a stadium
  text: People stand up and sit down, and a wave runs around the stands. Nobody leaves their seat. How fast it runs depends on how quickly each person answers the neighbor, not on how often the first person stands up.
```

## Going further

```quarry-parts
- title: The Doppler effect
  plain: A siren that comes toward you sounds higher than the same siren going away. Each crest sets out from a place a little nearer to you than the last one did, so the crests arrive closer together. A change of frequency caused by motion is called the **Doppler effect**. If you move toward a source that stands still, you run into the crests sooner, and again you hear a higher tone.
  facts:
  - For a source moving at v_{s} and a listener moving at v_{o}, along the line between them, f_{o} = f_{s}[[v ± v_{o}|v ∓ v_{s}]], where v is the speed of sound.
  - 'Choose the signs one at a time. Listener moving toward the source: plus on top. Source moving toward the listener: minus on the bottom. Moving away turns each sign around.'
  - Both speeds are measured from the air and are smaller than v.
  visual:
    kind: value_rows
    params:
      headings:
      - Drone
      - Crests apart
      - You hear
      rows:
      - - coming
        - "0.524 m"
        - "654 Hz"
      - - at rest
        - "0.553 m"
        - "620 Hz"
      - - leaving
        - "0.582 m"
        - "589 Hz"
      focus:
      - 1
    caption: 'A drone that hums at 620 Hz: coming at 18 m/s, hovering, and leaving at 18 m/s.'
  example:
    id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/parts/the-doppler-effect/example
    title: A drone flies over
    q: A drone hums at 620 Hz and flies straight toward you at 18 m/s, then away at the same speed. What do you hear, coming and going? Take 343 m/s for sound.
    steps:
    - do: 'Coming: f_{o} = 620 × [[343|343 − 18]] = 620 × [[343|325]] ≈ 654 Hz.'
      because: 'You stand still, so v_{o} = 0. The source comes toward you: minus on the bottom.'
    - do: 'Going: f_{o} = 620 × [[343|343 + 18]] = 620 × [[343|361]] ≈ 589 Hz.'
      because: 'The source moves away: plus on the bottom.'
    a: |-
      About 654 Hz coming
      About 589 Hz going
    check: Ahead of the drone the crests are [[325|620]] ≈ 0.5242 m apart, and 343 ÷ 0.5242 ≈ 654. Behind it they are [[361|620]] ≈ 0.5823 m apart, and 343 ÷ 0.5823 ≈ 589.
- title: Sound level in decibels
  plain: 'How strong a sound is where you stand is its **intensity**: the power it carries through each square meter, in W/m². Everyday intensities differ by factors of millions, so they are put on a scale that counts factors of ten. Its zero lies at I_{0} = 10^{−12} W/m², about the faintest sound a good ear can hear. Every factor of ten above that adds 10 decibels (dB).'
  facts:
  - 'The sound level is β = 10 log_{10}([[I|I_{0}]]). The log_{10} of a number is the power of 10 that gives it: log_{10} 1,000 = 3, because 10³ = 1,000.'
  - Twice the intensity adds 10 log_{10} 2 ≈ 3 dB, whatever the level was.
  - In the open, take a small source that sends out the sound power P evenly in all directions. The sound spreads over a sphere, so I = [[P|4πr²]], if the air takes up hardly any of it. Twice as far leaves a quarter of the intensity, about 6 dB less.
  visual:
    kind: fntable
    params:
      in: I ÷ I₀
      out: β (dB)
      x:
      - 1
      - 10
      - 100
      - 1000
      - 10000
      "y":
      - 0
      - 10
      - 20
      - 30
      - 40
    caption: Multiply the intensity by 10, and add 10 dB.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/parts/loudness-in-decibels/example
    title: Four machines
    q: One pump gives 72 dB at your desk. How many decibels do four such pumps give, if each runs on its own and all stand at the same distance?
    steps:
    - do: The intensity is 4 times as large.
      because: The intensities of machines that run independently add.
    - do: The level rises by 10 log_{10} 4 ≈ 6.0 dB, to about 78 dB.
      because: Multiplying the intensity adds to the level.
    a: About 78 dB
    check: 'Four is twice two: 72 + 3 + 3 = 78.'
```

## Common mistakes

```quarry-counter
- wrong: The wave carries the water along, so a floating leaf is carried to the shore.
  why: The leaf rises, falls and rocks as each wave passes. What travels is the disturbance and its energy.
  right: In low waves the leaf and the water come back almost to where they were, while the wave goes on.
- wrong: Two 60 dB machines together make 120 dB.
  why: "120 dB is a million times the intensity of 60 dB. Two machines give twice the intensity."
  right: Twice the intensity adds 3 dB, so two machines that run independently make about 63 dB together.
```

## Tips

- Look at the bottom axis of a wave graph first. If it is a distance, crest to crest is the wavelength. If it is a time, crest to crest is the period.
- Check a Doppler answer against common sense: coming together sounds higher, moving apart sounds lower.

## Reminders

```quarry-remind
- skill: Simple harmonic motion and resonance
  text: 'f = [[1|T]]: a motion that takes 0.040 s for a cycle makes 25 cycles each second, 25 Hz.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/ladder/rung-1-a-bat-s-chirp
  title: 'Rung 1: a bat''s chirp'
  q: A bat chirps at 49,000 Hz in air at 20 °C. How long is the sound wave?
  steps:
  - do: λ = [[v|f]] with v = 343 m/s.
    because: Air sets the speed, and the bat sets the frequency.
  - do: λ = [[343|49,000]] = 0.0070 m.
    because: Meters per second divided by cycles per second leaves meters.
  a: "7.0 mm, about the size of a small moth"
  check: "49,000 × 0.0070 = 343."
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/ladder/rung-2-tune-the-speed
  title: 'Rung 2: tune the speed'
  q: You want waves on a string to travel 20% faster. By how much must you raise the tension?
  steps:
  - do: v must be multiplied by 1.20, so v² by 1.20² = 1.44.
    because: v² = [[F_{T}|μ]], so the tension goes with the square of the speed.
  - do: The tension must be 1.44 times as large, 44% more.
    because: The string is the same, so μ has not changed.
  a: By 44%
  check: √{1.44} = 1.20.
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/ladder/rung-3-from-air-into-the-sea
  title: 'Rung 3: from air into the sea'
  q: A 500 Hz tone passes from air, where sound moves at 343 m/s, into the sea, where it moves at 1,500 m/s. Find its frequency and wavelength in each.
  steps:
  - do: The frequency is 500 Hz in both.
    because: Each crest that reaches the surface starts one crest below it, so none are gained or lost.
  - do: 'In air: λ = [[343|500]] = 0.686 m. In the sea: λ = [[1,500|500]] = 3.0 m.'
    because: The wavelength is speed divided by frequency.
  a: "500 Hz in both\n0.686 m in air, 3.0 m in the sea"
  check: 'The speed is [[1,500|343]] ≈ 4.37 times as high, and so is the wavelength: 0.686 × 4.37 ≈ 3.0.'
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/ladder/rung-4-both-are-moving
  title: 'Rung 4: both are moving'
  q: You cycle at 7.0 m/s toward an ice-cream van that drives toward you at 13 m/s, chiming at 800 Hz. What do you hear? Take 343 m/s for sound.
  steps:
  - do: 'On top: 343 + 7.0 = 350. On the bottom: 343 − 13 = 330.'
    because: 'You move toward the source: plus. The source moves toward you: minus.'
  - do: f_{o} = 800 × [[350|330]] ≈ 848 Hz.
    because: Both motions raise the tone.
  a: About 848 Hz
  check: Ahead of the van the crests are [[330|800]] = 0.4125 m apart. You meet them at 350 m/s, so 350 ÷ 0.4125 ≈ 848 pass you each second.
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/flash/what-sets-the-speed-of-a
  q: What sets the speed of a wave on a string?
  a: 'The string: its tension and its mass per meter, v = √{[[F_{T}|μ]]}. The frequency plays no part.'
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/flash/a-tone-goes-from-air-into
  q: A tone goes from air into water. Which of its frequency, speed and wavelength stays the same?
  a: The frequency. The source set it.
- id: physics-1/gravity-waves-fluids-and-heat/mechanical-waves-and-sound/flash/a-sound-becomes-1-000-times
  q: A sound becomes 1,000 times as intense. By how many decibels does its level rise?
  a: By 30 dB, because 1,000 is three factors of ten.
```

## More pictures

```quarry-visuals
- kind: vega_lite
  params:
    spec:
      title: Height (cm) at one place
      data:
        values:
        - t: 0
          "y": 2
        - t: 4
          "y": 1.62
        - t: 8
          "y": 0.62
        - t: 12
          "y": -0.62
        - t: 16
          "y": -1.62
        - t: 20
          "y": -2
        - t: 24
          "y": -1.62
        - t: 28
          "y": -0.62
        - t: 32
          "y": 0.62
        - t: 36
          "y": 1.62
        - t: 40
          "y": 2
        - t: 44
          "y": 1.62
        - t: 48
          "y": 0.62
        - t: 52
          "y": -0.62
        - t: 56
          "y": -1.62
        - t: 60
          "y": -2
        - t: 64
          "y": -1.62
        - t: 68
          "y": -0.62
        - t: 72
          "y": 0.62
        - t: 76
          "y": 1.62
        - t: 80
          "y": 2
      layer:
      - mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (thousandths of a s)
          "y":
            field: "y"
            type: quantitative
            title: Height (cm)
            scale:
              domain:
              - -2.6
              - 3.2
      - mark: text
        data:
          values:
          - t: 40
            "y": 2.2
            label: T = 40
        encoding:
          x:
            field: t
            type: quantitative
          "y":
            field: "y"
            type: quantitative
          text:
            field: label
  caption: 'The same wave watched at one place as time passes. The shape is the same, but now the gap between two crests is a time, the period: 0.040 s.'
```

![Height (cm) at one place. Height (cm) by Time (thousandths of a s). From 2 at 0 down to −2 at 20, up to 2 at 40, down to −2 at 60 and up to 2 at 80. Marked: T = 40.](./assets/diagrams/mechanical-waves-and-sound-picture-2.svg)
