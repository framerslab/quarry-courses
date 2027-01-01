---
id: "7dd2097a-dcef-5023-8aac-7d5841ef47ca"
slug: standing-waves-harmonics-and-beats
title: Standing waves, harmonics, and beats
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Standing waves, harmonics, and beats

## In plain words

Pluck a guitar string. Waves run both ways along it and bounce back from its tied ends, so they run through one another all the time. Where they meet, their heights add, and afterward each goes on as before. At most rates of shaking the sum is a muddle. At a few special rates it settles into a fixed pattern, called a **standing wave**. Some points never move, and each of them is a **node**. Halfway between two nodes the string swings widest, and that place is an **antinode**. The lowest rate at which a standing wave forms is the **fundamental**. It sets the note you hear. Two notes of almost the same rate do something else together. They pulse, loud and soft, in slow **beats**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Three patterns on one string
    data:
      values:
      - x: 0
        "y": 0
      - x: 0.03
        "y": 0.16
      - x: 0.06
        "y": 0.31
      - x: 0.09
        "y": 0.45
      - x: 0.12
        "y": 0.59
      - x: 0.15
        "y": 0.71
      - x: 0.18
        "y": 0.81
      - x: 0.21
        "y": 0.89
      - x: 0.24
        "y": 0.95
      - x: 0.27
        "y": 0.99
      - x: 0.3
        "y": 1
      - x: 0.33
        "y": 0.99
      - x: 0.36
        "y": 0.95
      - x: 0.39
        "y": 0.89
      - x: 0.42
        "y": 0.81
      - x: 0.45
        "y": 0.71
      - x: 0.48
        "y": 0.59
      - x: 0.51
        "y": 0.45
      - x: 0.54
        "y": 0.31
      - x: 0.57
        "y": 0.16
      - x: 0.6
        "y": 0
    layer:
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Place on the string (m)
        "y":
          field: "y"
          type: quantitative
          title: Displacement
          scale:
            domain:
            - -1.6
            - 1.35
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 0
          "y": 0
        - x: 0.03
          "y": 0.31
        - x: 0.06
          "y": 0.59
        - x: 0.09
          "y": 0.81
        - x: 0.12
          "y": 0.95
        - x: 0.15
          "y": 1
        - x: 0.18
          "y": 0.95
        - x: 0.21
          "y": 0.81
        - x: 0.24
          "y": 0.59
        - x: 0.27
          "y": 0.31
        - x: 0.3
          "y": 0
        - x: 0.33
          "y": -0.31
        - x: 0.36
          "y": -0.59
        - x: 0.39
          "y": -0.81
        - x: 0.42
          "y": -0.95
        - x: 0.45
          "y": -1
        - x: 0.48
          "y": -0.95
        - x: 0.51
          "y": -0.81
        - x: 0.54
          "y": -0.59
        - x: 0.57
          "y": -0.31
        - x: 0.6
          "y": 0
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: "y"
          type: quantitative
    - mark:
        type: line
        strokeDash:
        - 2
        - 2
      data:
        values:
        - x: 0
          "y": 0
        - x: 0.03
          "y": 0.45
        - x: 0.06
          "y": 0.81
        - x: 0.09
          "y": 0.99
        - x: 0.12
          "y": 0.95
        - x: 0.15
          "y": 0.71
        - x: 0.18
          "y": 0.31
        - x: 0.21
          "y": -0.16
        - x: 0.24
          "y": -0.59
        - x: 0.27
          "y": -0.89
        - x: 0.3
          "y": -1
        - x: 0.33
          "y": -0.89
        - x: 0.36
          "y": -0.59
        - x: 0.39
          "y": -0.16
        - x: 0.42
          "y": 0.31
        - x: 0.45
          "y": 0.71
        - x: 0.48
          "y": 0.95
        - x: 0.51
          "y": 0.99
        - x: 0.54
          "y": 0.81
        - x: 0.57
          "y": 0.45
        - x: 0.6
          "y": 0
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: "y"
          type: quantitative
    - mark: text
      data:
        values:
        - x: 0.3
          "y": 1.17
          label: "1 arch"
        - x: 0.46
          "y": -1.45
          label: "2 arches"
        - x: 0.28
          "y": -1.45
          label: "3 arches"
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: "y"
          type: quantitative
        text:
          field: label
caption: A string 0.60 m long, drawn when it stands out farthest. With one arch (solid) only the ends stay still. With two (dashed) the middle stays still as well, and with three (dotted) the points at 0.20 m and 0.40 m.
```

![Three patterns on one string. Displacement by Place on the string (m). Solid line: from 0 at 0 up to 1 at 0.3 and down to 0 at 0.6. Dashed line: from 0 at 0 up to 1 at 0.15, down to −1 at 0.45 and up to 0 at 0.6. Dotted line: from 0 at 0 up to 0.99 at 0.09, down to −1 at 0.3, up to 0.99 at 0.51 and down to 0 at 0.6. Marked: 1 arch, 2 arches and 3 arches.](./assets/diagrams/standing-waves-harmonics-and-beats-picture-1.svg)

## Why it works

Take two equal waves that run in opposite directions, and pick a place where they cancel at every moment. Half a wavelength farther on, each of the two waves is upside down compared with that place. So they cancel there as well, and the nodes are [[λ|2]] apart. A string tied at both ends has a node at each, so n halves fill its length: L = n[[λ|2]] and λ = [[2L|n]]. Then f = [[v|λ]] gives [[nv|2L]]. If one end is free and the other is held, there is a node at one end and an antinode at the other. An odd number of quarter waves fills the length.

## The rule

Where waves overlap, their displacements add. This is **superposition**, and it holds for waves that are not too large, such as those on strings and in sound. Neighboring nodes are [[λ|2]] apart. A string of length L tied at both ends, or a pipe open at both ends, can sound at f_{n} = [[nv|2L]] with n = 1, 2, 3 and so on. A pipe closed at one end can sound at f_{n} = [[nv|4L]] with n = 1, 3, 5 and so on, the odd numbers only. Here v is the speed of the waves on the string, or of sound in the pipe. These frequencies are the **harmonics**, and the first of them is the fundamental. Two tones f_{1} and f_{2} that lie close together beat |f_{1} − f_{2}| times a second when they sound at once. The bars say: leave out a minus sign.

## How to do it

1. See what each end does. A tied end of a string and the closed end of a pipe are nodes. The open end of a pipe is an antinode.
2. Find v: √{[[F_{T}|μ]]} for a string, the speed of sound for a pipe.
3. If both ends are alike, the fundamental is [[v|2L]]. If they differ, it is [[v|4L]].
4. Multiply by 2, 3, 4 and so on for the higher harmonics, or by 3, 5, 7 and so on when the ends differ.
5. For two tones together, subtract their frequencies to get the beats each second.

## Table

```quarry-table
head:
- Quantity
- Both ends alike
- One end closed
rows:
- - Longest wave that fits
  - "2L"
  - "4L"
- - Frequencies
  - '[[nv|2L]] with n = 1, 2, 3 ...'
  - '[[nv|4L]] with n = 1, 3, 5 ...'
- - Second frequency
  - "2 times the first"
  - "3 times the first"
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/example
title: The harmonics of one string
q: A string 0.60 m long, with a mass of 4.0 g for each meter, is tied at both ends and pulled tight with 90 N. What are its three lowest frequencies, and where is it still in the third pattern?
steps:
- do: v = √{[[90|0.0040]]} = √{22,500} = 150 m/s.
  because: Tension and mass per meter set the speed, with the mass in kilograms.
- do: f_{1} = [[v|2L]] = [[150|1.20]] = 125 Hz.
  because: Both ends are nodes, so half a wave fits first.
- do: f_{2} = 2 × 125 = 250 Hz, and f_{3} = 3 × 125 = 375 Hz.
  because: The other harmonics are whole multiples of the first.
- do: 'In the third pattern the nodes are 0.60 ÷ 3 = 0.20 m apart: at 0, 0.20, 0.40 and 0.60 m.'
  because: Three equal arches share the string.
a: "125 Hz, 250 Hz and 375 Hz\nStill at both ends and at 0.20 m and 0.40 m"
check: In the third pattern λ = 2 × 0.20 = 0.40 m, and fλ = 375 × 0.40 = 150 m/s, the speed found first.
```

## The trap

Taking the distance from one node to the next for a wavelength. It is half of one. An arch that stands up and the arch beside it that hangs down make one wavelength together.

## Other ways to see it

```quarry-ways
- label: With a long jump rope
  text: Two people swing a long rope in one wide arch. They swing it faster, and for a while it only flutters. At twice the first rate it falls into two arches, and the point between them stands still. A third person could hold it there between two fingers and disturb nothing.
- label: By counting half waves
  text: The longest wave that fits a string of 0.60 m is twice the string, 1.20 m. For the other patterns divide that by 2, 3, 4 and so on. The wave gets shorter by less and less, but the frequency climbs by the same step each time. If the first pattern sounds at 125 Hz, the next ones sound at 250, 375 and 500 Hz, because half the wavelength means twice the frequency.
  visual:
    kind: fntable
    params:
      in: halves, n
      out: λ (m)
      x:
      - 1
      - 2
      - 3
      - 4
      "y":
      - "1.20"
      - "0.60"
      - "0.40"
      - "0.30"
    caption: The wavelengths that fit a string of 0.60 m tied at both ends.
```

## Going further

```quarry-parts
- title: Pipes
  plain: In a flute or an organ pipe, the standing wave is in the air. Take a straight pipe of even width. The air moves back and forth along the pipe. At a closed end it has nowhere to go, so that end is a node. At an open end it moves freely in and out, so that end is an antinode.
  facts:
  - For the same length, the lowest tone of a pipe closed at one end has half the frequency of the lowest tone of an open one.
  - The air a little way outside an open end swings too, so a real pipe acts slightly longer than it is. The formulas leave that out.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Air in a pipe closed at 0 m
        data:
          values:
          - x: 0
            "y": 0
          - x: 0.049
            "y": 0.16
          - x: 0.098
            "y": 0.31
          - x: 0.147
            "y": 0.45
          - x: 0.196
            "y": 0.59
          - x: 0.245
            "y": 0.71
          - x: 0.294
            "y": 0.81
          - x: 0.343
            "y": 0.89
          - x: 0.392
            "y": 0.95
          - x: 0.441
            "y": 0.99
          - x: 0.49
            "y": 1
        layer:
        - mark: line
          encoding:
            x:
              field: x
              type: quantitative
              title: Place in the pipe (m)
            "y":
              field: "y"
              type: quantitative
              title: Motion of the air
              scale:
                domain:
                - -1.2
                - 1.35
        - mark:
            type: line
            strokeDash:
            - 5
            - 3
          data:
            values:
            - x: 0
              "y": 0
            - x: 0.025
              "y": 0.24
            - x: 0.049
              "y": 0.45
            - x: 0.074
              "y": 0.65
            - x: 0.098
              "y": 0.81
            - x: 0.122
              "y": 0.92
            - x: 0.147
              "y": 0.99
            - x: 0.172
              "y": 1
            - x: 0.196
              "y": 0.95
            - x: 0.221
              "y": 0.85
            - x: 0.245
              "y": 0.71
            - x: 0.27
              "y": 0.52
            - x: 0.294
              "y": 0.31
            - x: 0.319
              "y": 0.07
            - x: 0.343
              "y": -0.16
            - x: 0.367
              "y": -0.38
            - x: 0.392
              "y": -0.59
            - x: 0.417
              "y": -0.76
            - x: 0.441
              "y": -0.89
            - x: 0.466
              "y": -0.97
            - x: 0.49
              "y": -1
          encoding:
            x:
              field: x
              type: quantitative
            "y":
              field: "y"
              type: quantitative
        - mark: text
          data:
            values:
            - x: 0.42
              "y": 1.17
              label: "175 Hz"
            - x: 0.17
              "y": 1.17
              label: "525 Hz"
          encoding:
            x:
              field: x
              type: quantitative
            "y":
              field: "y"
              type: quantitative
            text:
              field: label
    caption: How far the air moves along a pipe 0.49 m long. It is still at the closed end and moves most at the open end. One quarter of a wave fits at 175 Hz (solid), and three quarters fit at 525 Hz (dashed).
  example:
    id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/parts/pipes/example
    title: Take off the cap
    q: A pipe 0.49 m long is closed at one end. Which two frequencies are the lowest it can sound at? Then the cap is taken off, so that both ends are open. Which two are the lowest now? Take 343 m/s for sound.
    steps:
    - do: 'Closed: f_{1} = [[343|4 × 0.49]] = [[343|1.96]] = 175 Hz, and the next is 3 × 175 = 525 Hz.'
      because: The ends differ, so a quarter wave fits first and only odd multiples follow.
    - do: 'Open: f_{1} = [[343|2 × 0.49]] = [[343|0.98]] = 350 Hz, and the next is 2 × 350 = 700 Hz.'
      because: Both ends are antinodes, so half a wave fits first.
    a: |-
      Closed: 175 Hz and 525 Hz
      Open: 350 Hz and 700 Hz
    check: At 175 Hz the wavelength is [[343|175]] = 1.96 m. A quarter of it is 0.49 m, the length of the pipe. At 525 Hz the wavelength is [[343|525]] ≈ 0.653 m, and three quarters of it are 0.49 m. Open, half of [[343|350]] = 0.98 m is 0.49 m, and at 700 Hz one whole wave of [[343|700]] = 0.49 m fits.
- title: Beats
  plain: Sound two notes that are almost alike. At one moment their crests reach you together, and the sound is loud. A little later one note has gained half a cycle on the other. Its crests now meet the other's troughs, and the sound is faint. Then they come back into step.
  facts:
  - In each second one note makes f_{1} cycles and the other f_{2}. So one gains |f_{1} − f_{2}| cycles on the other each second, and every full cycle gained is one beat.
  - If the two waves have the same amplitude, the tone that swells and fades has a frequency halfway between them.
  visual:
    kind: vega_lite
    params:
      spec:
        title: "8 Hz and 10 Hz, added"
        data:
          values:
          - t: 0
            "y": 2
          - t: 0.014
            "y": 1.4
          - t: 0.028
            "y": -0.02
          - t: 0.042
            "y": -1.39
          - t: 0.056
            "y": -1.88
          - t: 0.069
            "y": -1.32
          - t: 0.083
            "y": -0.03
          - t: 0.097
            "y": 1.14
          - t: 0.111
            "y": 1.53
          - t: 0.125
            "y": 1
          - t: 0.139
            "y": -0.01
          - t: 0.153
            "y": -0.82
          - t: 0.167
            "y": -1
          - t: 0.181
            "y": -0.58
          - t: 0.194
            "y": -0.02
          - t: 0.208
            "y": 0.36
          - t: 0.222
            "y": 0.35
          - t: 0.236
            "y": 0.13
          - t: 0.25
            "y": 0
          - t: 0.264
            "y": 0.13
          - t: 0.278
            "y": 0.35
          - t: 0.292
            "y": 0.36
          - t: 0.306
            "y": -0.02
          - t: 0.319
            "y": -0.58
          - t: 0.333
            "y": -1
          - t: 0.347
            "y": -0.82
          - t: 0.361
            "y": -0.01
          - t: 0.375
            "y": 1
          - t: 0.389
            "y": 1.53
          - t: 0.403
            "y": 1.14
          - t: 0.417
            "y": -0.03
          - t: 0.431
            "y": -1.32
          - t: 0.444
            "y": -1.88
          - t: 0.458
            "y": -1.39
          - t: 0.472
            "y": -0.02
          - t: 0.486
            "y": 1.4
          - t: 0.5
            "y": 2
          - t: 0.514
            "y": 1.4
          - t: 0.528
            "y": -0.02
          - t: 0.542
            "y": -1.39
          - t: 0.556
            "y": -1.88
          - t: 0.569
            "y": -1.32
          - t: 0.583
            "y": -0.03
          - t: 0.597
            "y": 1.14
          - t: 0.611
            "y": 1.53
          - t: 0.625
            "y": 1
          - t: 0.639
            "y": -0.01
          - t: 0.653
            "y": -0.82
          - t: 0.667
            "y": -1
          - t: 0.681
            "y": -0.58
          - t: 0.694
            "y": -0.02
          - t: 0.708
            "y": 0.36
          - t: 0.722
            "y": 0.35
          - t: 0.736
            "y": 0.13
          - t: 0.75
            "y": 0
          - t: 0.764
            "y": 0.13
          - t: 0.778
            "y": 0.35
          - t: 0.792
            "y": 0.36
          - t: 0.806
            "y": -0.02
          - t: 0.819
            "y": -0.58
          - t: 0.833
            "y": -1
          - t: 0.847
            "y": -0.82
          - t: 0.861
            "y": -0.01
          - t: 0.875
            "y": 1
          - t: 0.889
            "y": 1.53
          - t: 0.903
            "y": 1.14
          - t: 0.917
            "y": -0.03
          - t: 0.931
            "y": -1.32
          - t: 0.944
            "y": -1.88
          - t: 0.958
            "y": -1.39
          - t: 0.972
            "y": -0.02
          - t: 0.986
            "y": 1.4
          - t: 1
            "y": 2
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (s)
          "y":
            field: "y"
            type: quantitative
            title: Sum of the two
            scale:
              domain:
              - -2.4
              - 2.4
    caption: 'Two equal waves of 8 Hz and 10 Hz, far too slow to hear, added together. The sum is large at 0, 0.5 and 1 second and dies away in between: 10 − 8 = 2 beats a second.'
  example:
    id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/parts/beats/example
    title: Tune by ear
    q: A tuning fork sounds at 330 Hz. Together with a string you hear 4 beats a second. You tighten the string slowly, and the beats grow slower and slower, down to 1 a second. What was the string's frequency at first, and what is it now?
    steps:
    - do: At first the string was at 326 Hz or at 334 Hz.
      because: Four beats a second say how far apart the tones are, and not which one is higher.
    - do: 'Tightening raises the string''s frequency. It came closer to 330 Hz, so it started below: 326 Hz.'
      because: From 334 Hz it would have moved away, and the beats would have become faster.
    - do: Now it is at 330 − 1 = 329 Hz.
      because: One beat a second is left, and the beats never stopped, so it is still below the fork.
    a: "326 Hz at first\n329 Hz now"
    check: "330 − 326 = 4 and 330 − 329 = 1, the two beat rates you heard."
```

## Common mistakes

```quarry-counter
- wrong: A pipe closed at one end can sound at twice its lowest frequency.
  why: At twice the frequency exactly half a wave would fit the pipe. Half a wave has the same kind of end on both sides, and this pipe has a node at one end and an antinode at the other.
  right: Its next frequencies are 3, 5 and 7 times the lowest.
- wrong: Where two waves cancel, their energy is destroyed.
  why: The string holds energy in two ways. It moves, most of all at the antinodes, and it is pulled aslant, most of all at the nodes. Over the whole string the energies of the two waves add up to the same total as before.
  right: The energy is spread in another way. None of it is lost.
```

## Tips

- Count the arches on a string tied at both ends. Their number is n.
- For two notes that are nearly alike, the faster the beats, the farther apart they are. When the beats have slowed until none are left, the notes are in tune.

## Reminders

```quarry-remind
- skill: Mechanical waves and sound
  text: v = fλ, and the string or the air sets v. So a shorter wave means a higher frequency.
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/ladder/rung-1-two-humps-meet
  title: 'Rung 1: two humps meet'
  q: Two humps run toward each other along a rope, one 3 cm high and one 2 cm high. How high is the rope when one is exactly on top of the other? How high would it be if the second were a dip 2 cm deep?
  steps:
  - do: 'Two humps: 3 + 2 = 5 cm.'
    because: Where waves overlap, their heights add.
  - do: 'A hump and a dip: 3 + (−2) = 1 cm.'
    because: A dip counts as negative.
  a: "5 cm\n1 cm"
  check: 'Take the first hump away again: 5 − 3 = 2 cm is the second hump, and 1 − 3 = −2 cm is the dip.'
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/ladder/rung-2-count-the-arches
  title: 'Rung 2: count the arches'
  q: A cord 1.5 m long is tied at both ends. Shaken 40 times a second, it shows 5 arches. How fast do waves run along it?
  steps:
  - do: One arch is 1.5 ÷ 5 = 0.30 m, so λ = 0.60 m.
    because: An arch reaches from node to node, which is half a wavelength.
  - do: v = fλ = 40 × 0.60 = 24 m/s.
    because: The cord moves at the rate at which it is shaken.
  a: "24 m/s"
  check: The fundamental is [[24|2 × 1.5]] = 8 Hz, and the fifth harmonic is 5 × 8 = 40 Hz.
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/ladder/rung-3-where-to-press-the-string
  title: 'Rung 3: where to press the string'
  q: A guitar string has 0.648 m free to swing and sounds at 110 Hz. You press it down so that only a part of it swings. How long must that part be to sound at 132 Hz?
  steps:
  - do: fL has the same value before and after.
    because: 'f = [[v|2L]], so fL = [[v|2]], and v stays the same: pressing the string down hardly changes its tension.'
  - do: L = [[110 × 0.648|132]] = [[71.28|132]] = 0.54 m.
    because: Divide the shared value by the new frequency.
  a: "0.54 m"
  check: "132 ÷ 110 = 1.2, and 0.648 ÷ 1.2 = 0.54. The length is divided by the factor that multiplies the frequency."
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/ladder/rung-4-open-or-closed
  title: 'Rung 4: open or closed?'
  q: Two harmonics of a pipe, with no other between them, are 350 Hz and 490 Hz. Is the pipe open at both ends or closed at one, and how long is it? Take 343 m/s for sound.
  steps:
  - do: They are 490 − 350 = 140 Hz apart.
    because: In an open pipe that gap is f_{1}. In a pipe closed at one end it is 2f_{1}, because every second multiple is missing.
  - do: 'Try open: f_{1} = 140 Hz. But 350 ÷ 140 = 2.5 is no whole number, so the pipe is not open.'
    because: Every harmonic of an open pipe is a whole multiple of the first.
  - do: 'Try closed: f_{1} = 70 Hz. Then 350 = 5 × 70 and 490 = 7 × 70, both odd.'
    because: Odd multiples are what a pipe closed at one end can have.
  - do: L = [[v|4f_{1}]] = [[343|280]] = 1.225 m.
    because: Solve f_{1} = [[v|4L]] for L.
  a: |-
    Closed at one end
    About 1.23 m long
  check: '[[343|4 × 1.225]] = 70 Hz, and 5 and 7 times that are the two given tones.'
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/flash/how-far-is-it-from-a
  q: How far is it from a node to the nearest antinode?
  a: A quarter of a wavelength. From one node to the next it is half a wavelength.
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/flash/the-lowest-tone-of-a-pipe
  q: The lowest tone of a pipe closed at one end is 90 Hz. What is the next one?
  a: "270 Hz. Only the odd multiples fit, so the next is 3 times the first."
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/flash/beside-a-392-hz-tone-you
  q: Beside a 392 Hz tone you hear 2 beats a second. What can the other tone be?
  a: "390 Hz or 394 Hz. Beats tell how far apart two tones are, not which is higher."
- id: physics-1/gravity-waves-fluids-and-heat/standing-waves-harmonics-and-beats/flash/fundamental-of-a-string-or-a
  q: 'Fundamental of a string or a pipe: what is it?'
  a: The lowest rate at which a standing wave forms is the fundamental. It sets the note you hear.
```
