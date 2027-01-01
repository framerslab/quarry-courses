---
id: "18a4d6f1-c6e1-58a8-a23c-2d9aabd44434"
slug: waves-photons-and-the-photoelectric-effect
title: Waves, photons, and the photoelectric effect
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Waves, photons, and the photoelectric effect

## In plain words

Turn a red lamp up as far as you like, and it may not free one electron from a piece of metal that a faint violet lamp frees them from at once. The reason is that light is a wave and also arrives in packets. As a wave it has a **wavelength**, the distance from one crest to the next, and a **frequency**, the number of crests that pass a point each second. All light moves at one speed in empty space, so the crests of a long wave pass a point less often than those of a short one: wavelength times frequency always equals that speed. As packets, light is delivered one **photon** at a time, the way a turnstile takes one coin per person. The energy of each photon is set by the frequency alone. Blue light has a higher frequency than red light, so each blue photon carries more energy. A brighter lamp of the same color sends more photons each second. It does not make any one photon stronger.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Wavelength
  - One photon
  rows:
  - - "700 nm, red"
    - "2.84 × 10⁻¹⁹ J"
  - - "550 nm, green"
    - "3.61 × 10⁻¹⁹ J"
  - - "400 nm, violet"
    - "4.97 × 10⁻¹⁹ J"
  focus: []
caption: 'Three colors of light, from the longest wavelength to the shortest. Each photon carries 2.84, then 3.61, then 4.97 × 10⁻¹⁹ J: the shorter the wave, the more energy in one photon.'
```

![Values compared in marked rows](./assets/diagrams/waves-photons-and-the-photoelectric-effect-picture-1.svg)

## Why it works

In one second ν crests go by, each λ long, so the wave advances λν meters: that is its speed c. The packet rule comes from an experiment, the photoelectric effect. When light falls on a clean metal, electrons come out only if the frequency is at or above a threshold set by the metal. For a metal whose threshold lies in green light, dim violet light frees electrons at once and bright red light frees none. That fits only if one photon gives its whole energy hν to one electron, which spends a fixed amount φ, the work function, to leave the metal and keeps at most the rest as motion.

## The rule

c = λν, with c = 2.998 × 10⁸ m/s. The energy of one photon is E = hν = [[hc|λ]], with h = 6.626 × 10⁻³⁴ J·s. Photoelectric effect, for ordinary light, where one photon acts on one electron: an electron leaves the metal only if hν ≥ φ, and then its greatest kinetic energy is KE = hν − φ.

## How to do it

1. Write the wavelength in meters: 1 nm = 10⁻⁹ m.
2. For the frequency, divide: ν = [[c|λ]]. Its unit is 1/s, also written s⁻¹ or hertz (Hz).
3. For the energy of one photon, multiply: E = hν. Or go straight from the wavelength with E = [[hc|λ]].
4. For a mole of photons, multiply the energy of one photon by 6.022 × 10²³, then divide by 1,000 to change J/mol into kJ/mol.
5. For the photoelectric effect, compare hν with φ. If hν is smaller, no electron leaves. If it is larger, subtract: KE = hν − φ.

## Table

```quarry-table
head:
- Region of the spectrum
- Wavelength
- Energy of one photon
rows:
- - Long radio waves
  - longest
  - least
- - Microwaves
  - shorter than long radio waves
  - more than long radio waves
- - Infrared
  - longer than red light
  - less than red light
- - Visible light
  - "700 nm (red) to 380 nm (violet)"
  - "2.84 × 10⁻¹⁹ J (red) to 5.23 × 10⁻¹⁹ J (violet)"
- - Ultraviolet
  - shorter than violet light
  - more than violet light
- - X-rays
  - shorter than ultraviolet
  - more than ultraviolet
- - Gamma rays
  - usually the shortest
  - usually the most
```

## Worked example

```quarry-example
title: A blue LED
q: A blue LED emits light of wavelength 470 nm. Find the frequency of the light, the energy of one photon, and the energy of one mole of photons in kJ/mol.
steps:
- do: 'Write the wavelength in meters: 470 nm = 470 × 10⁻⁹ m = 4.70 × 10⁻⁷ m.'
  because: c is in meters per second, so the wavelength must be in meters too.
- do: ν = [[c|λ]] = [[2.998 × 10⁸ m/s|4.70 × 10⁻⁷ m]] = 6.38 × 10¹⁴ s⁻¹.
  because: c = λν, solved for ν. Meters cancel and leave 1/s.
- do: E = hν = (6.626 × 10⁻³⁴ J·s)(6.379 × 10¹⁴ s⁻¹) = 4.23 × 10⁻¹⁹ J.
  because: One photon carries h times its frequency. One extra digit of ν is kept in the middle, so the rounding happens once, at the end.
- do: 'For a mole: (4.227 × 10⁻¹⁹ J)(6.022 × 10²³ mol⁻¹) = 2.55 × 10⁵ J/mol = 255 kJ/mol.'
  because: A mole of photons is 6.022 × 10²³ photons, and 1 kJ = 1,000 J.
a: |-
  ν = 6.38 × 10¹⁴ s⁻¹
  E = 4.23 × 10⁻¹⁹ J for one photon
  255 kJ for one mole of photons
check: Go straight from the wavelength. hc = (6.626 × 10⁻³⁴ J·s)(2.998 × 10⁸ m/s) = 1.986 × 10⁻²⁵ J·m, and [[1.986 × 10⁻²⁵ J·m|4.70 × 10⁻⁷ m]] = 4.23 × 10⁻¹⁹ J, the same photon energy.
id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/example
```

## The trap

Putting nanometers into c = λν or E = [[hc|λ]]. With 470 in place of 4.70 × 10⁻⁷ the answer is wrong by a factor of 10⁹. Convert to meters first, then check the size: a photon of visible light carries between about 3 and 5 × 10⁻¹⁹ J.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Picture two waves printed on strips of paper. On the red strip the crests are 700 nm apart, on the violet strip 400 nm apart. Both strips slide past you at the same speed, so the closely packed violet crests go by more often: [[700|400]] = 1.75 times as often. Each violet photon therefore carries 1.75 times the energy of a red one, as the table shows: 4.97 ÷ 2.84 = 1.75.'
- label: As a story
  text: A turnstile lets one person through for one coin worth at least the fare. Feeding it a hundred small coins, one after another, moves nobody, because each coin is tested alone. One coin worth more than the fare opens the gate, and the change is yours to keep. The fare is the metal's work function, the coin is the photon, and the change is the most kinetic energy the electron can leave with.
- label: With numbers
  text: Take a metal with φ = 3.50 × 10⁻¹⁹ J. A 650 nm photon carries 3.06 × 10⁻¹⁹ J. That is too little, so no electron leaves, however bright an ordinary lamp of this color is. A 470 nm photon carries 4.23 × 10⁻¹⁹ J. That is enough, and the electron leaves with at most (4.23 − 3.50) × 10⁻¹⁹ J = 0.73 × 10⁻¹⁹ J.
```

## Common mistakes

```quarry-counter
- wrong: Bright red light will free electrons from a metal that dim red light cannot.
  why: Brightness changes how many photons arrive each second, not the energy of each one, and an electron takes the energy of one photon.
  right: Raise the frequency above the metal's threshold. Then even dim light frees electrons.
- wrong: Red light has the longest visible wavelength, so its photons carry the most energy.
  why: 'In E = [[hc|λ]] the wavelength is on the bottom: a longer wave means a smaller energy.'
  right: A violet photon at 400 nm carries 1.75 times the energy of a red photon at 700 nm.
```

## Tips

- Short wavelength, high frequency and high photon energy go together.
- Keep one extra digit in the middle of a calculation and round once at the end.
- The product hc = 1.986 × 10⁻²⁵ J·m is worth writing on your sheet: it turns any wavelength in meters into a photon energy with one division.

## Reminders

```quarry-remind
- skill: Scientific notation
  text: 'To divide, divide the front numbers and subtract the exponents: [[6.0 × 10⁸|2.0 × 10⁻⁷]] = 3.0 × 10¹⁵, because 8 − (−7) = 15.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: wavelength from frequency'
  q: A ship's radio calls on 156.8 MHz, which is 156.8 × 10⁶ waves each second. How long is one wave?
  steps:
  - do: λ = [[c|ν]] = [[2.998 × 10⁸ m/s|1.568 × 10⁸ s⁻¹]].
    because: c = λν, solved for λ. 156.8 × 10⁶ is the same number as 1.568 × 10⁸.
  - do: λ = 1.912 m.
    because: "2.998 ÷ 1.568 = 1.912, and the two powers of ten cancel."
  a: "1.912 m"
  check: (1.912 m)(1.568 × 10⁸ s⁻¹) = 2.998 × 10⁸ m/s, the speed of light.
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/ladder/rung-1-wavelength-from-frequency
- title: 'Rung 2: photon energy from wavelength'
  q: A television remote sends infrared light of wavelength 940 nm. What is the energy of one photon?
  steps:
  - do: "940 nm = 9.40 × 10⁻⁷ m."
    because: The formula needs meters.
  - do: E = [[hc|λ]] = [[1.986 × 10⁻²⁵ J·m|9.40 × 10⁻⁷ m]] = 2.11 × 10⁻¹⁹ J.
    because: hc is the product (6.626 × 10⁻³⁴ J·s)(2.998 × 10⁸ m/s) = 1.986 × 10⁻²⁵ J·m. Meters cancel and leave joules.
  a: "2.11 × 10⁻¹⁹ J"
  check: "940 nm is twice 470 nm, so the photon should carry half of the blue LED's energy. Before rounding that was 4.227 × 10⁻¹⁹ J, and half of it is 2.11 × 10⁻¹⁹ J."
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/ladder/rung-2-photon-energy-from-wavelength
- title: 'Rung 3: counting photons'
  q: A laser pulse of wavelength 600 nm carries 2.40 × 10⁻³ J of energy. How many photons are in the pulse?
  steps:
  - do: 'One photon: E = [[1.986 × 10⁻²⁵ J·m|6.00 × 10⁻⁷ m]] = 3.31 × 10⁻¹⁹ J.'
    because: E = [[hc|λ]], with 600 nm written as 6.00 × 10⁻⁷ m.
  - do: Number of photons = [[2.40 × 10⁻³ J|3.31 × 10⁻¹⁹ J]] = 7.25 × 10¹⁵.
    because: The pulse is made of identical photons, so its energy divided by the energy of one gives the count.
  a: "7.25 × 10¹⁵ photons"
  check: (7.25 × 10¹⁵)(3.31 × 10⁻¹⁹ J) ≈ 2.40 × 10⁻³ J.
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/ladder/rung-3-counting-photons
- title: 'Rung 4: the photoelectric effect'
  q: A metal has a work function of 3.42 × 10⁻¹⁹ J. (a) Light of 400 nm shines on it. What is the greatest kinetic energy of an ejected electron? (b) Does light of 600 nm eject electrons? (c) What is the longest wavelength that does?
  steps:
  - do: (a) E = [[1.986 × 10⁻²⁵ J·m|4.00 × 10⁻⁷ m]] = 4.97 × 10⁻¹⁹ J, and KE = 4.97 × 10⁻¹⁹ J − 3.42 × 10⁻¹⁹ J = 1.55 × 10⁻¹⁹ J.
    because: The photon's energy pays the work function first. What is left moves the electron.
  - do: (b) A 600 nm photon carries 3.31 × 10⁻¹⁹ J, from rung 3. That is less than 3.42 × 10⁻¹⁹ J, so no electron leaves.
    because: Each photon is tested alone, so more photons of the same kind do not help.
  - do: '(c) Set the photon energy equal to φ: λ = [[hc|φ]] = [[1.986 × 10⁻²⁵ J·m|3.42 × 10⁻¹⁹ J]] = 5.81 × 10⁻⁷ m = 581 nm.'
    because: At the threshold the photon has exactly enough energy to free the electron, with nothing left over.
  a: |-
    (a) 1.55 × 10⁻¹⁹ J
    (b) No
    (c) 581 nm
  check: (a) 1.55 + 3.42 = 4.97, the photon of 400 nm. (c) 1.986 × 10⁻²⁵ ÷ (5.81 × 10⁻⁷) = 3.42 × 10⁻¹⁹ J, the work function. (b) 600 nm is longer than 581 nm, so it has to fail.
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/ladder/rung-4-the-photoelectric-effect
```

## Flash cards

```quarry-flash
- q: 'Which carries more energy: one photon of 450 nm light or one photon of 650 nm light?'
  a: The 450 nm photon. A shorter wavelength means a higher frequency, and E = hν.
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/flash/which-carries-more-energy-one-photon
- q: A lamp gets brighter and its color stays the same. What changes about its photons?
  a: How many arrive each second. The energy of each photon stays the same.
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/flash/what-does-making-a-lamp-brighter
- q: A photon carries 5.0 × 10⁻¹⁹ J and the metal's work function is 3.0 × 10⁻¹⁹ J. What is the electron's greatest kinetic energy?
  a: "2.0 × 10⁻¹⁹ J, because KE = hν − φ."
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/flash/a-photon-carries-5-0-1019
- q: If the frequency of light doubles, what happens to its wavelength?
  a: It is cut in half, because the product λν stays equal to c.
  id: general-chemistry/electrons-bonding-and-imfs/waves-photons-and-the-photoelectric-effect/flash/if-the-frequency-of-light-doubles
```
