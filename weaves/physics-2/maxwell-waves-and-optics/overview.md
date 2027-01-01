---
id: b17f79a4-c1ee-5f69-a15f-9226090745d3
slug: overview
title: Maxwell, waves, and optics
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/maxwell-waves-and-optics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - maxwells-equations-and-light
  - reflection-refraction-and-lenses
  - interference-and-diffraction
---

# Maxwell, waves, and optics

## The story

This unit is about light, and it begins with a gap in a law. Between the plates of a capacitor that charges, Ampere's law fails. Maxwell mended it with one new term: a changing electric field makes a magnetic field. With that term, the laws of electricity and magnetism allow waves that cross empty space at the speed of light. The second half follows light itself. Where it meets mirrors and lenses much wider than its waves, it travels in straight rays that bounce and bend. Where it meets narrow slits and thin films, it shows that it is a wave, in bright and dark bands.

## In picture-book words

```quarry-eli5
text: |-
  Hold one end of a long rope and shake it. A bump runs along the rope, though each piece of the rope only moves up and down. Light is something like that bump, but with no rope. What goes up and down is an electric field, and a magnetic field goes with it. Shake an electric charge, and the bump runs out from it, 300,000 kilometers in each second. It needs nothing to run through, so the light of the Sun can reach us across empty space.

  When light meets a lens much wider than its waves, it goes in straight lines and bends at the glass. When it meets a slit about as narrow as its waves, it spreads out on the other side. Then bright and dark bands can appear.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Shaken charge] --> B[Wave of two fields]
        B --> C[Wide lens: it bends]
        B --> D[Narrow slit: it spreads]
    title: From a shaken charge to light
  caption: A shaken charge sends out a wave. What the wave does next depends on the size of what it meets.
```

## The plan

```quarry-plan
know:
- A changing electric flux makes a magnetic field. It counts like a current of ε_{0}[[dΦ_{E}|dt]].
- In empty space light travels at c = [[1|√{μ_{0}ε_{0}}]] ≈ 3.00 × 10^{8} m/s, with E = cB and both fields in step.
- 'Reflection: equal angles. Refraction: n_{1} sin θ_{1} = n_{2} sin θ_{2}. All angles are measured from the normal.'
- 'A thin lens or a curved mirror: [[1|f]] = [[1|d_{o}]] + [[1|d_{i}]] and m = −[[d_{i}|d_{o}]].'
- Two slits are bright where d sin θ = mλ. One slit is dark where a sin θ = mλ, but not at m = 0.
rebuild:
- The speed of light from μ_{0} and ε_{0}. Put the numbers into [[1|√{μ_{0}ε_{0}}]], and check that the unit is m/s.
- The displacement current in a charging capacitor. Rebuild it from E = [[Q|ε_{0}A]] and see that it equals the current in the wires.
- The spacing of the bands of two slits, Δy ≈ [[λL|d]]. Rebuild it from the extra path d sin θ ≈ d[[y|L]].
sheet:
- 'Waves in empty space: c = λf, I_{avg} = [[E_{0}²|2μ_{0}c]]. Light straight on: pressure [[I|c]] if absorbed, [[2I|c]] if a mirror sends it back. Second polarizer: I = I_{0} cos² θ.'
- 'Rays: n = [[c|v]], sin θ_{c} = [[n_{2}|n_{1}]], and f = [[R|2]] in size for a mirror. Whatever spreads light has a negative f.'
- 'Openings: a grating is bright where d sin θ = mλ. A round opening has the limit θ_{min} ≈ 1.22[[λ|D]]. A film with one flip is bright where 2nt = (m + [[1|2]])λ_{0}.'
```

## Refreshers

```quarry-refresh
id: physics-2/maxwell-waves-and-optics/refresh/wave-speed-wavelength-and-frequency
title: Wave speed, frequency, and nanometers
plain: 'A wave that travels moves on by one wavelength λ in the time of one swing. With f swings each second it covers f wavelengths each second, so its speed is v = λf. In empty space all light travels at c ≈ 3.00 × 10^{8} m/s, whatever its color. Its waves are tiny: about 400 nm long for violet and about 700 nm for red. One nanometer, 1 nm, is 10^{−9} m.'
why: In glass light is slower, but it swings as often as before. At a surface that stands still no crest can pile up and none can be added. So as many crests leave it each second as arrive, and f stays. With a smaller v the wavelength has to shrink. The number n = [[c|v]] says how many times slower light is in the glass, and there the wavelength is λ_{n} = [[λ_{0}|n]].
steps:
- 'The problem: red light with a wavelength of 633 nm in air goes into water, where n = 1.33. Find its frequency, its speed in the water and its wavelength there.'
- 'Write the wavelength in meters: 633 nm = 6.33 × 10^{−7} m. In air light is as fast as in empty space, as far as three digits show.'
- f = [[c|λ]] = [[3.00 × 10^{8}|6.33 × 10^{−7}]] ≈ 4.74 × 10^{14} Hz. In the water it is the same.
- In the water v = [[3.00 × 10^{8}|1.33]] ≈ 2.26 × 10^{8} m/s, and λ_{n} = [[633|1.33]] ≈ 476 nm.
- 'Check: in the water λ_{n}f = 4.76 × 10^{−7} × 4.74 × 10^{14} ≈ 2.26 × 10^{8} m/s, which is v.'
tryit:
- id: physics-2/maxwell-waves-and-optics/refresh/wave-speed-wavelength-and-frequency/try-1
  q: Blue-green light has a wavelength of 500 nm in empty space. What is its frequency?
  a: "6.00 × 10^{14} Hz, because [[3.00 × 10^{8}|5.00 × 10^{−7}]] = 6.00 × 10^{14}."
- id: physics-2/maxwell-waves-and-optics/refresh/wave-speed-wavelength-and-frequency/try-2
  q: Light of 600 nm goes from air into glass with n = 1.50. What is its wavelength in the glass?
  a: "400 nm, because [[600|1.50]] = 400. The frequency stays the same."
visual:
  kind: stage_tiles
  params:
    stages:
    - - In air
      - "633 nm"
    - - In water ÷ 1.33
      - "476 nm"
  caption: The red light of the problem above. In water its waves are shorter, and the frequency stays.
counter:
- wrong: Light that is slowed down by glass swings less often.
  why: As many crests leave the surface each second as arrive at it.
  right: The frequency stays. The speed becomes [[c|n]], and the wavelength becomes [[λ_{0}|n]].
tips:
- Violet has the short waves, about 400 nm, and the high frequency. Red has the long ones, about 700 nm, and the low frequency.
```

```quarry-refresh
id: physics-2/maxwell-waves-and-optics/refresh/small-angle-and-trig-optics
title: Small-angle approximation in optics
plain: Take a bright band on a distant screen, at the height y above the middle. Seen from the slits it stands at an angle θ with tan θ = [[y|L]], where L is the distance to the screen. If the band lies close to the middle, the angle is small, and then its sine and its tangent are almost the same number. At 6° they differ by about half a percent. So for small angles sin θ ≈ [[y|L]], and a rule such as d sin θ = mλ becomes y ≈ [[mλL|d]].
why: The tangent is y divided by L, the straight way to the screen. The sine is y divided by the slanted way to the band. When the band lies near the middle, the two ways are almost equally long, and so the two fractions are almost equal.
steps:
- 'The problem: a bright band lies 12 cm from the middle of a screen that is 2.0 m away. Find sin θ the short way, and then exactly.'
- 'Short way: sin θ ≈ [[y|L]] = [[0.12|2.0]] = 0.0600.'
- 'Exactly: the slanted way is √{2.0² + 0.12²} ≈ 2.0036 m, so sin θ = [[0.12|2.0036]] ≈ 0.0599.'
- 'Check: the angle is about 3.4°, which is small, and the two results differ by less than 0.2%.'
tryit:
- id: physics-2/maxwell-waves-and-optics/refresh/small-angle-and-trig-optics/try-1
  q: A bright band lies 0.015 m from the middle of a screen 3.0 m away. What is sin θ, the short way?
  a: "0.0050, because [[0.015|3.0]] = 0.0050."
- id: physics-2/maxwell-waves-and-optics/refresh/small-angle-and-trig-optics/try-2
  q: A grating sends light at 30° to a screen 1.0 m away. How far from the middle does it land? What would the short way, L sin θ, say?
  a: "1.0 × tan 30° ≈ 0.577 m from the middle. The short way says 1.0 × sin 30° = 0.500 m, about 13% too little."
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: "y"
      adj: L
      hyp: r
  caption: The screen is the upright side, and the slits are at θ. The angle is drawn far too large here. For a small one the slanted way r is almost as long as L.
counter:
- wrong: The rule sin θ ≈ [[y|L]] holds only for an angle in radians.
  why: Both sides are ratios of two lengths. No angle is written as a number.
  right: 'Radians count when the angle itself stands for its sine: sin θ ≈ θ.'
tips:
- 'Above about 10° go the exact way: find θ from its sine first, then y = L tan θ.'
```

## Vocabulary

```quarry-vocab
- id: physics-2/maxwell-waves-and-optics/term/displacement-current
  term: displacement current
  pronunciation: dis-PLAYS-munt KUR-unt
  plain: The term that Maxwell added to Ampere's law, I_{d} = ε_{0}[[dΦ_{E}|dt]]. A changing electric flux counts like a current and makes a magnetic field, even where no charge moves.
  like: A ferry that carries the road on across a river.
  example: While 2.0 A charge a capacitor, the displacement current between its plates is 2.0 A too.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - In the wire
        - "2.0 A"
      - - In the gap
        - E grows
      - - It counts as
        - "2.0 A"
    caption: No charge crosses the gap. The growing field there counts like the current in the wire.
- id: physics-2/maxwell-waves-and-optics/term/poynting-vector
  term: Poynting vector (S)
  pronunciation: POYN-ting VEK-ter
  plain: An arrow for the flow of energy in an electromagnetic wave, S = [[1|μ_{0}]](E × B). It points the way the wave goes, and its size is the power through each square meter, in W/m².
  like: 'An arrow on a weather map: where the wind blows, and how hard.'
  example: Sunlight at noon can bring about 1,000 W to each square meter that faces the Sun.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 1
        - 1
        - 1
        - 6
        - E
      - - 1
        - 1
        - 8
        - 1
        - S
      guides: []
      angle:
      - - 0
        - 1
        - "90°"
    caption: E points up, and B points out of the page, toward you. Then E × B, and with it S, points to the right.
- id: physics-2/maxwell-waves-and-optics/term/snells-law
  term: Snell's law
  pronunciation: snel'z law
  plain: The law of refraction, n_{1} sin θ_{1} = n_{2} sin θ_{2}. Both angles are measured from the normal, the line at a right angle to the surface.
  like: A mower that rolls at a slant from pavement into grass turns, because one wheel slows first.
  example: Light in air meets glass with n = 1.50 at 45° from the normal. In the glass it goes on at 28.1°.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - -4
        - 4
        - 0
        - 0
        - "1"
      - - 0
        - 0
        - 2.14
        - -4
        - "2"
      guides: []
      angle: []
    caption: The level line is the surface of the glass, and the upright one its normal. In the air (1) the light comes at 45° from the normal. In the glass (2) it runs closer to it, at 28°.
- id: physics-2/maxwell-waves-and-optics/term/total-internal-reflection
  term: total internal reflection
  pronunciation: TOH-tul in-TUR-nul rih-FLEK-shun
  plain: 'What light does when it meets a medium of lower index at a large angle from the normal: all of it is reflected. The angle has to be above θ_{c}, with sin θ_{c} = [[n_{2}|n_{1}]].'
  like: A flat stone thrown low over a lake, which bounces off the water.
  example: In glass with n = 1.50, light that meets the air at more than 41.8° from the normal stays in the glass.
  visual:
    kind: value_rows
    params:
      headings:
      - Angle in glass
      - Light outside
      rows:
      - - "30°"
        - leaves at 49°
      - - "41.8°"
        - skims along
      - - "60°"
        - none
      focus:
      - 3
    caption: Glass with n = 1.50 against air. Past 41.8° no light gets out.
- id: physics-2/maxwell-waves-and-optics/term/constructive-interference
  term: interference
  pronunciation: in-ter-FEER-uns
  plain: 'What happens where waves meet: their fields add. Two equal waves in step make a bright place. Half a wavelength out of step, they cancel.'
  like: 'Two pebbles dropped into a pond: in some places the water heaves, in others it stays flat.'
  example: Light of 600 nm through two slits 0.30 mm apart makes bright bands 4.0 mm apart on a screen 2.0 m away.
  visual:
    kind: value_rows
    params:
      headings:
      - Extra path
      - Together
      rows:
      - - "0"
        - bright
      - - "1/2 wave"
        - dark
      - - "1 wave"
        - bright
      - - "1 1/2 waves"
        - dark
      focus: []
    caption: Two equal waves that start in step. What counts is how much longer the way of one of them is.
- id: physics-2/maxwell-waves-and-optics/term/diffraction
  term: diffraction
  pronunciation: dih-FRAK-shun
  plain: The spreading of a wave behind a narrow opening or an edge. The narrower the opening, the wider the wave spreads.
  like: Ocean waves that come through a narrow harbor mouth and fan out.
  example: Light of 500 nm that passes a slit 0.10 mm wide makes a middle band 15 mm wide on a screen 1.5 m away.
  visual:
    kind: value_rows
    params:
      headings:
      - Width of slit
      - Middle band
      rows:
      - - "0.10 mm"
        - "15 mm"
      - - "0.050 mm"
        - "30 mm"
      focus: []
    caption: Light of 500 nm on a screen 1.5 m away. Half the slit, twice the spread.
```
