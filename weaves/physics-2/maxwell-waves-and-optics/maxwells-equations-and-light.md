---
id: ca768601-a1a7-56b7-b191-c1bae3567c24
slug: maxwells-equations-and-light
title: Maxwell's equations and light
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Maxwell's equations and light

## In plain words

Picture a capacitor while it charges. A current runs in its wires, and there is a magnetic field around them. No charge crosses the gap between the plates, and yet there is a magnetic field around the gap too. What changes there is the electric field. So a changing electric field makes a magnetic field. James Clerk Maxwell added this piece to Ampere's law. Faraday's law says the reverse: a changing magnetic field makes an electric field. Together the two laws allow a wave of both fields that travels on by itself, even through empty space. Such a wave is an **electromagnetic wave**. Maxwell worked out its speed from two numbers measured in a laboratory, and it came out as the speed of light. Light is such a wave.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Charge] --> B[Electric field]
      C[Changing magnetic field] --> B
      D[Current] --> E[Magnetic field]
      F[Changing electric field] --> E
  title: What makes each field
caption: Each field has two makers. Maxwell added the arrow from the changing electric field. Without it there would be no light.
```

![What makes each field. Charge leads to Electric field. Changing magnetic field leads to Electric field. Current leads to Magnetic field. Changing electric field leads to Magnetic field.](./assets/diagrams/maxwells-equations-and-light-picture-1.svg)

## Why it works

Take a wave that travels through empty space at the speed v, with E and B at a right angle to each other and to the way it goes. For such a wave Faraday's law asks for E = vB. Ampere's law with Maxwell's term asks for B = μ_{0}ε_{0}vE. Put one into the other, and the fields cancel: 1 = μ_{0}ε_{0}v². So the wave can have one speed and no other, v = [[1|√{μ_{0}ε_{0}}]]. The number μ_{0} comes from the force between two currents, and ε_{0} from the force between two charges. Both can be measured without any light, and yet they give its speed.

## The rule

Through any closed surface, ∮ E · dA = [[Q_{enc}|ε_{0}]] and ∮ B · dA = 0. Around any closed path that stays in place, ∮ E · ds = −[[dΦ_{B}|dt]] and ∮ B · ds = μ_{0}(I_{enc} + ε_{0}[[dΦ_{E}|dt]]). Here Q_{enc} is the net charge inside the closed surface. I_{enc}, Φ_{B} and Φ_{E} are the net current and the two fluxes through one surface that the path bounds. Curl the fingers of your right hand the way you go along the path: currents and fluxes along the thumb count as plus.
In empty space these laws allow waves that travel at c = [[1|√{μ_{0}ε_{0}}]] ≈ 3.00 × 10^{8} m/s, with c = λf. Far from the source, E and B are at a right angle to each other and to the way the wave goes. They rise and fall in step, and E = cB.

## How to do it

1. Ask what makes the field. Charge: Gauss's law. A changing magnetic flux: Faraday's law. A current or a changing electric flux: Ampere's law with Maxwell's term.
2. In the gap of a charging capacitor, use I_{d} = ε_{0}[[dΦ_{E}|dt]]. Count only the flux inside your circle.
3. In a wave, get from one field to the other with E_{0} = cB_{0}, and from wavelength to frequency with c = λf.
4. For a source that sends the power P evenly all around, I_{avg} = [[P|4πr²]]. For a sine wave E_{0} = √{2μ_{0}cI_{avg}}.
5. Take polarizers one by one: half at the first for unpolarized light, then cos² of the angle from each axis to the next.
6. For the push of light that falls straight on, multiply the pressure by the area: [[I|c]] on black, [[2I|c]] on a mirror.

## Table

```quarry-table
head:
- Law
- In symbols
- In words
rows:
- - Gauss's law
  - ∮ E · dA = [[Q_{enc}|ε_{0}]]
  - Charge makes an electric field.
- - Gauss's law for magnetism
  - ∮ B · dA = 0
  - No magnetic charge has been found. As much flux leaves a closed surface as enters it.
- - Faraday's law
  - ∮ E · ds = −[[dΦ_{B}|dt]]
  - A changing magnetic flux makes an electric field around it.
- - Ampere's law with Maxwell's term
  - ∮ B · ds = μ_{0}(I_{enc} + ε_{0}[[dΦ_{E}|dt]])
  - A current makes a magnetic field around it, and so does a changing electric flux.
```

## Worked example

```quarry-example
id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/example
title: The fields of sunlight
q: Sunlight brings 1,000 W to each square meter of a solar panel that faces the Sun. Treat it as one sine wave with this intensity. What are the peaks of its electric and its magnetic field? What pressure does it put on the panel, if the panel absorbs all of it?
steps:
- do: E_{0} = √{2μ_{0}cI_{avg}} = √{2 × 1.257 × 10^{−6} × 3.00 × 10^{8} × 1,000} ≈ 868 V/m.
  because: I_{avg} = [[E_{0}²|2μ_{0}c]], solved for E_{0}. Real sunlight is a mix of many waves. This is the peak of one sine wave that brings the same power.
- do: B_{0} = [[E_{0}|c]] = [[868|3.00 × 10^{8}]] ≈ 2.89 × 10^{−6} T.
  because: In empty space, and very nearly in air, E = cB.
- do: The pressure is [[I|c]] = [[1,000|3.00 × 10^{8}]] ≈ 3.33 × 10^{−6} Pa.
  because: The panel absorbs the light and takes up its momentum once. A mirror would feel twice as much.
a: "868 V/m and 2.89 × 10^{−6} T\n3.33 × 10^{−6} Pa"
check: By the other formula I_{avg} = [[E_{0}B_{0}|2μ_{0}]] = [[868 × 2.89 × 10^{−6}|2 × 1.257 × 10^{−6}]] ≈ 998 W/m², which is 1,000 but for the rounding. And 3.33 × 10^{−6} × 3.00 × 10^{8} ≈ 1,000 W/m² too.
```

## The trap

Using cos² θ for light that comes straight from a lamp. Malus's law needs light that is polarized already. Unpolarized light holds every angle at once, and over all angles cos² θ averages [[1|2]]. So the first ideal polarizer lets half through, however you turn it.

## Other ways to see it

```quarry-ways
- label: With your right hand
  text: Point the fingers of your right hand along E and curl them toward B. Your thumb points the way the wave goes. Turn E around and leave B, and the wave would go the other way. Turn both around, as they are half a cycle later, and the thumb points as before.
- label: By the shares of the energy
  text: Each cubic meter of a magnetic field holds the energy [[B²|2μ_{0}]]. In a wave that travels one way through empty space, far from its source, B = [[E|c]]. And c² = [[1|μ_{0}ε_{0}]]. Put these in, and [[B²|2μ_{0}]] becomes [[1|2]]ε_{0}E², the energy of the electric field. So the two fields hold equal shares, at every place and moment.
- label: As a radio signal
  text: 'A Wi-Fi router can send waves of 2.4 GHz, which are 12.5 cm long. To send bits it changes the wave in small steps: its height, its timing, or both. The signal travels through the air at very nearly the speed of light.'
```

## Going further

```quarry-parts
- title: The current that is not there
  plain: Ampere's law asks how much current goes through a surface that is bounded by your path. Put the path around the wire of a charging capacitor. A flat surface is cut by the wire, so the current I goes through it. Now let the surface bulge out, with the same edge, until it passes between the plates. No wire cuts it, and no charge goes through it. But the path is the same, so the law has to give the same answer. Maxwell's term repairs this. Between the plates the flux of E grows, and ε_{0}[[dΦ_{E}|dt]] is as large as I. This term is the **displacement current**.
  facts:
  - I_{d} = ε_{0}[[dΦ_{E}|dt]].
  - Between two wide flat plates a small gap apart, in empty space, E = [[Q|ε_{0}A]]. So Φ_{E} = EA = [[Q|ε_{0}]], and I_{d} = [[dQ|dt]] = I. With air between them the numbers are almost the same.
- title: The energy and the push of a wave
  plain: Stand in the sun, and your skin gets warm. The wave brings energy, half of it in the electric field and half in the magnetic one. The power that falls on each square meter facing it is the **intensity** I, in W/m². A wave also pushes on what it meets, though very weakly. Light that is absorbed gives up its momentum. Light that a mirror sends straight back gives twice the push. A Japanese spacecraft, IKAROS, was pushed along in this way by sunlight on a thin sail.
  facts:
  - S = [[1|μ_{0}]](E × B), the Poynting vector, points the way the wave goes. Its average size is the intensity.
  - For a sine wave with the peaks E_{0} and B_{0}, I_{avg} = [[E_{0}B_{0}|2μ_{0}]] = [[E_{0}²|2μ_{0}c]].
  - Light that falls straight on a surface presses with [[I|c]] if it is absorbed, and with [[2I|c]] if it is all reflected.
- title: Through a polarizer
  plain: 'In a light wave E swings at a right angle to the way the wave goes, but this leaves many directions open. Light from the Sun or a lamp is a mix of all of them. It is unpolarized. A polarizer is a sheet with an axis. It lets through the part of E that lies along the axis and holds back the rest. What comes out swings along the axis: it is polarized. Let it meet a second polarizer whose axis is turned by θ. Only the part E cos θ gets through, and the intensity goes with the square of that.'
  facts:
  - An ideal polarizer lets half of unpolarized light through, whichever way it is turned.
  - Take light whose E swings along one line, with the intensity I_{0}. If that line makes the angle θ with the axis of an ideal polarizer, I = I_{0} cos² θ gets through. This is **Malus's law**.
  - Two ideal polarizers with their axes at a right angle let nothing through.
- title: One family of waves
  plain: Radio waves, microwaves, infrared, visible light, ultraviolet, X-rays and gamma rays are one family. In empty space all of them travel at c. They differ in wavelength, and so in frequency, because f = [[c|λ]]. A radio wave can be as long as a house. The waves of a gamma ray are shorter than an atom is wide. Our eyes see only a small piece in between, from about 400 to 700 nm. Ultraviolet light, X-rays and gamma rays can harm living cells.
  facts:
  - Shorter waves have the higher frequency.
  - The bands have no sharp borders, and neighbors overlap.
  visual:
    kind: vega_lite
    params:
      spec:
        title: One frequency from each band
        data:
          values:
          - band: Radio
            p: 8
          - band: Microwave
            p: 10
          - band: Infrared
            p: 13
          - band: Visible
            p: 14.7
          - band: Ultraviolet
            p: 16
          - band: X-ray
            p: 18
          - band: Gamma
            p: 20
        mark: bar
        encoding:
          x:
            field: band
            type: nominal
            title: Band
            sort: null
          "y":
            field: p
            type: quantitative
            title: Frequency in Hz, as a power of 10
    caption: The height is the power of ten. The 8 of the radio wave stands for 10^{8} Hz, a wave 3 m long, and 14.7 stands for visible light of 600 nm. One step up is ten times the frequency.
```

## Common mistakes

```quarry-counter
- wrong: In a light wave E is at its peak when B is 0, and the two take turns, as in an LC circuit.
  why: In a wave that travels one way through empty space, far from its source, E = cB holds at every place and every moment.
  right: The two fields stand at a right angle in space, but they rise and fall together.
- wrong: A third polarizer between two crossed ones can only take away more light.
  why: The middle one turns the light. At 45° it lets [[1|2]] of it through, and the last one lets [[1|2]] of that through.
  right: A quarter of the light behind the first polarizer gets through. Without the middle one it was nothing.
```

## Tips

- Check c yourself: μ_{0}ε_{0} = 1.2566 × 10^{−6} × 8.854 × 10^{−12} ≈ 1.1126 × 10^{−17} s²/m². One divided by the root of that is 2.998 × 10^{8} m/s.
- The magnetic field of a light wave looks tiny, because c is so large: 300 V/m goes with 1 µT.

## Reminders

```quarry-remind
- skill: Wave speed, frequency, and nanometers
  text: A wave that travels obeys v = λf. In empty space all light has v = c ≈ 3.00 × 10^{8} m/s.
- skill: Ampere's law and solenoids
  text: For steady currents, the magnetic field added up around a closed path is ∮ B · ds = μ_{0}I_{enc}, with I_{enc} the net current through the path.
```

## Practice ladder

```quarry-ladder
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/ladder/1
  title: 'Rung 1: in the gap of a capacitor'
  q: A capacitor has round plates with a radius of 0.10 m, close together, with air between them. A steady 2.0 A charges it. Find the displacement current between the plates, the rate at which E grows, and the magnetic field in the gap 0.050 m from the axis. Take E as even between the plates and 0 outside.
  steps:
  - do: Φ_{E} = EA = [[Q|ε_{0}]], so I_{d} = ε_{0}[[dΦ_{E}|dt]] = [[dQ|dt]] = 2.0 A.
    because: Between the plates E = [[Q|ε_{0}A]], and the current brings 2.0 C to the plate in each second.
  - do: '[[dE|dt]] = [[I|ε_{0}πR²]] = [[2.0|8.85 × 10^{−12} × π × 0.10²]] ≈ 7.2 × 10^{12} V/m in each second.'
    because: E = [[Q|ε_{0}A]] again, with the area A = πR².
  - do: The circle of radius 0.050 m holds ([[0.050|0.10]])² = [[1|4]] of the flux, so 0.50 A count. B = [[μ_{0} × 0.50|2π × 0.050]] = 2.0 × 10^{−6} T.
    because: The flux is spread evenly, so it goes with the area. By symmetry B is the same all along the circle, and ∮ B · ds = B × 2πr.
  a: "2.0 A\n7.2 × 10^{12} V/m in each second\n2.0 × 10^{−6} T"
  check: 'Back from the rate: ε_{0}πR²[[dE|dt]] = 8.85 × 10^{−12} × 0.0314 × 7.2 × 10^{12} ≈ 2.0 A, the displacement current. At the edge of the plates all of it counts, so B is [[μ_{0} × 2.0|2π × 0.10]] = 4.0 × 10^{−6} T there. The flux in a circle grows with r², and the way around it with r. So B grows with r, and halfway out it is half of that.'
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/ladder/2
  title: 'Rung 2: a radio station'
  q: A radio station sends out 50 kW at 100 MHz. Treat it as a source that sends evenly in all directions. Find the wavelength, the intensity 2.0 km away, and the peak of the electric field there.
  steps:
  - do: λ = [[c|f]] = [[3.00 × 10^{8}|1.00 × 10^{8}]] = 3.00 m.
    because: The wave moves on by one wavelength in each cycle, so c = λf.
  - do: I_{avg} = [[P|4πr²]] = [[50,000|4π × 2,000²]] ≈ 9.95 × 10^{−4} W/m².
    because: At 2.0 km the power is spread over a whole sphere with that radius.
  - do: E_{0} = √{2μ_{0}cI_{avg}} = √{2 × 1.257 × 10^{−6} × 3.00 × 10^{8} × 9.95 × 10^{−4}} ≈ 0.87 V/m.
    because: I_{avg} = [[E_{0}²|2μ_{0}c]], solved for E_{0}.
  a: "3.00 m\n9.95 × 10^{−4} W/m², about a millionth of full sunlight\n0.87 V/m"
  check: "3.00 m in each of 1.00 × 10^{8} cycles make 3.00 × 10^{8} m each second. By comparison with sunlight, which has 868 V/m at 1,000 W/m²: the intensity is smaller by the factor 9.95 × 10^{−7}, so the field is smaller by its root, 9.97 × 10^{−4}. And 868 × 9.97 × 10^{−4} ≈ 0.87 V/m."
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/ladder/3
  title: 'Rung 3: three polarizers'
  q: Unpolarized light of 80 W/m² passes three ideal polarizers, one after another. Their axes stand at 0°, 30° and 90° from the upright. What intensity comes out?
  steps:
  - do: 'Behind the first: [[1|2]] × 80 = 40 W/m². The light swings at 0° now.'
    because: Unpolarized light holds all directions, and over all of them cos² θ averages [[1|2]].
  - do: 'Behind the second: 40 × cos² 30° = 40 × [[3|4]] = 30 W/m². The light swings at 30° now.'
    because: Malus's law, with the 30° between the light and the second axis.
  - do: 'Behind the third: 30 × cos² 60° = 30 × [[1|4]] = 7.5 W/m².'
    because: The light swings at 30° and the third axis stands at 90°, so the angle is 60°.
  a: "7.5 W/m²"
  check: 'By the field: of E behind the first polarizer, cos 30° × cos 60° ≈ 0.433 is left. The intensity goes with the square, and 0.433² × 40 ≈ 7.5 W/m².'
```

## Flash cards

```quarry-flash
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/flash/1
  q: From which two numbers does the speed of light in empty space follow?
  a: 'From μ_{0} and ε_{0}: c = [[1|√{μ_{0}ε_{0}}]] ≈ 3.00 × 10^{8} m/s.'
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/flash/2
  q: In a light wave in empty space, how does the peak of B go with the peak of E?
  a: B_{0} = [[E_{0}|c]].
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/flash/3
  q: What share of unpolarized light does an ideal polarizer let through?
  a: Half, whichever way it is turned.
- id: physics-2/maxwell-waves-and-optics/maxwells-equations-and-light/flash/electromagnetic-wave
  q: electromagnetic wave
  a: Together the two laws allow a wave of both fields that travels on by itself, even through empty space. Such a wave is an electromagnetic wave.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: sinusoid
  params:
    a: 2
    b: 1
    c: 0
    d: 0
  caption: Read the curve as the electric field along a wave at one moment, with x as the place. Slide A for the peak of the field. Slide ω to pack the crests closer, which means a shorter wave.
```

![graph](./assets/diagrams/maxwells-equations-and-light-picture-2.svg)
