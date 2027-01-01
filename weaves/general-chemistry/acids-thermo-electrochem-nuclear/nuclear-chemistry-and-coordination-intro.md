---
id: "2d175bca-b011-5e18-8790-a52b7cb6ccc2"
slug: nuclear-chemistry-and-coordination-intro
title: Nuclear decay and half-life
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Nuclear decay and half-life

## In plain words

In a smoke detector a speck of americium is turning into neptunium, a few atoms at a time. Chemical reactions only move electrons around. A nuclear reaction changes the nucleus, so one element can turn into another. Some nuclei are unstable, and sooner or later each of them throws out a small piece or a burst of energy. This is **radioactive decay**. Nobody can say when one nucleus will go, but a crowd of them is predictable. Picture a hall where everyone tosses a coin once a minute and those who get heads walk out. After each minute about half of the people are left. The time in which half of a radioactive sample decays is its **half-life**, and it is the same whether you start with a gram or a ton.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Percent left after each half-life
    data:
      values:
      - h: 0
        p: 100
      - h: 0.25
        p: 84.1
      - h: 0.5
        p: 70.7
      - h: 0.75
        p: 59.5
      - h: 1
        p: 50
      - h: 1.5
        p: 35.4
      - h: 2
        p: 25
      - h: 2.5
        p: 17.7
      - h: 3
        p: 12.5
      - h: 3.5
        p: 8.8
      - h: 4
        p: 6.25
      - h: 4.5
        p: 4.4
      - h: 5
        p: 3.1
    layer:
    - mark: line
      encoding:
        x:
          field: h
          type: quantitative
          title: Half-lives passed
        "y":
          field: p
          type: quantitative
          title: Percent left
          scale:
            domain:
            - 0
            - 100
    - data:
        values:
        - h: 1
          p: 50
          t: "50%"
        - h: 2
          p: 25
          t: "25%"
        - h: 3
          p: 12.5
          t: "12.5%"
        - h: 4
          p: 6.25
          t: "6.25%"
      mark: point
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: p
          type: quantitative
    - data:
        values:
        - h: 1.3
          p: 52
          t: "50%"
        - h: 2.3
          p: 27
          t: "25%"
        - h: 3.3
          p: 15
          t: "12.5%"
        - h: 4.3
          p: 9
          t: "6.25%"
      mark: text
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: p
          type: quantitative
        text:
          field: t
caption: 'Every half-life halves what is there: 50%, 25%, 12.5% and 6.25% after 1, 2, 3 and 4 half-lives. The curve has this shape for every large sample of one kind of nucleus. Only the length of the half-life differs.'
```

![Percent left after each half-life. Percent left by Half-lives passed. From 100 at 0 down to 3.1 at 5. 50 at 1, 25 at 2, 12.5 at 3 and 6.25 at 4. Marked: 50%, 25%, 12.5% and 6.25%.](./assets/diagrams/nuclear-chemistry-and-coordination-intro-picture-1.svg)

## Why it works

Two things are never lost in a decay: the number of protons and neutrons together, which A counts, and the electric charge, which Z counts. So both rows must add up. In a nucleus with too many neutrons, one neutron turns into a proton and sends out an electron made at that moment. That is why Z goes up by one. The half-life is constant because a nucleus has no memory. However long it has lasted, it has the same chance of decaying in the next second, so in equal times the same share of what is left goes.

## The rule

In a nuclear equation the mass numbers A have the same total on both sides, and so do the charges Z. Beta decays and electron capture also send out a neutrino or an antineutrino. It has A = 0 and Z = 0, so the equations here leave it out. Decay follows N = N_{0}([[1|2]])^{t/t_{1/2}}, where N_{0} is the amount at the start and t_{1/2} is the half-life. It is the same first-order law as N = N_{0}e^{−kt} with k = [[ln 2|t_{1/2}]], where ln 2 is about 0.693.

## How to do it

1. Write the nucleus that decays with A on top and Z below. Z comes from the periodic table, and A is the number in the name, as in iodine-131.
2. Write what goes out on the right. For electron capture, write what goes in on the left.
3. Find A and Z of the new nucleus from the two sums, then look up the element with that Z.
4. For amounts, divide the time by the half-life. A whole number n means halving n times.
5. For any other time put t ÷ t_{1/2} into the exponent. To find a time from a share, use t = t_{1/2} · [[ln(N_{0}/N)|0.693]].

## Table

```quarry-table
head:
- Decay
- What happens
- A
- Z
- Typical of
rows:
- - Alpha
  - gives out ⁴₂He, a helium nucleus
  - falls by 4
  - falls by 2
  - very heavy nuclei
- - Beta-minus
  - gives out ⁰₋₁e, an electron
  - same
  - rises by 1
  - too many neutrons
- - Positron (beta-plus)
  - gives out ⁰₊₁e, a positive electron
  - same
  - falls by 1
  - too many protons
- - Electron capture
  - takes in one of the atom's own electrons, ⁰₋₁e
  - same
  - falls by 1
  - too many protons
- - Gamma
  - gives out ⁰₀γ, high-energy light
  - same
  - same
  - a nucleus left with extra energy
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/example
title: Fluorine-18 in the morning
q: Hospitals use fluorine-18 in PET scans. It nearly always decays by giving out a positron, with a half-life of 110 minutes. (a) Write the nuclear equation. (b) At 8:00 a sample gives 400 MBq, which means 400 million decays each second. What does it give at 11:40?
steps:
- do: (a) Fluorine has Z = 9, so start with ¹⁸₉F → ? + ⁰₊₁e.
  because: A is 18 from the name, and the positron has A = 0 and Z = +1.
- do: 'Top: 18 = 18 + 0. Bottom: 9 = 8 + 1. The new nucleus has A = 18 and Z = 8, which is oxygen: ¹⁸₉F → ¹⁸₈O + ⁰₊₁e.'
  because: Both rows must add up.
- do: (b) From 8:00 to 11:40 is 220 minutes, and 220 ÷ 110 = 2 half-lives.
  because: Count the time in half-lives.
- do: "400 → 200 → 100 MBq."
  because: The number of decays per second is in proportion to the nuclei left, so it halves as they do.
a: |-
  (a) ¹⁸₉F → ¹⁸₈O + ⁰₊₁e
  (b) 100 MBq
check: With the other form of the law, k = 0.693 ÷ 110 = 0.00630 per minute, and 400 · e^{−0.00630 · 220} = 400 · e^{−1.386} = 100 MBq.
```

## The trap

Lowering Z in a beta-minus decay because something was thrown out. The electron carries −1, so the nucleus gains +1. Carbon-14 (Z = 6) becomes nitrogen-14 (Z = 7), not boron.

## Other ways to see it

```quarry-ways
- label: By adding up two rows
  text: 'Write each particle with its mass number A on top and its charge Z below: ²²⁶₈₈Ra → ²²²₈₆Rn + ⁴₂He. The top row reads 226 = 222 + 4 and the bottom row reads 88 = 86 + 2. If you know all but one particle, those two sums give its A and its Z, and for a nucleus Z names the element.'
- label: By halving
  text: 'Count nuclei. Start with 8 million, and about 4 million are left after one half-life, 2 million after two and 1 million after three. The number that decays shrinks as well: 4 million, then 2 million, then 1 million. That is why the nuclei you began with give off less and less radiation. (What they turn into may be radioactive too, and adds its own.)'
```

## Common mistakes

```quarry-counter
- wrong: After two half-lives nothing is left.
  why: The second half-life halves what remained after the first, not the starting amount.
  right: One quarter is left.
- wrong: Heating a radioactive sample makes it decay faster.
  why: Heat stirs atoms and their outer electrons. In a flask or a furnace it is far too weak to change a nucleus.
  right: Under such conditions a half-life, unlike the rate of a chemical reaction, does not depend on temperature or on the compound the atom is in, apart from tiny shifts in a few electron-capture decays.
- wrong: The beta-minus particle is one of the atom's outer electrons.
  why: It comes out of the nucleus. It is made there at the moment a neutron becomes a proton.
  right: A neutron, ¹₀n, becomes ¹₁p + ⁰₋₁e. A nearly massless particle, the antineutrino, leaves too and changes neither row.
```

## Tips

- Add both rows after every nuclear equation. A slip in Z shows up at once.
- Gamma rays usually come along with another decay. They carry off energy and leave A and Z alone.

## Reminders

```quarry-remind
- skill: Atoms, isotopes, and mass spectra
  text: 'The notation is the one used for isotopes: in ¹³¹₅₃I the mass number A = 131 stands on top and the atomic number Z = 53 below.'
- skill: Rate laws, Arrhenius, and catalysis
  text: 'Radioactive decay is first order, so its half-life is constant: t_{1/2} = 0.693 ÷ k.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/ladder/rung-1-an-alpha-decay
  title: 'Rung 1: an alpha decay'
  q: Many smoke detectors hold a sealed speck of americium-241 (Z = 95), which gives out alpha particles and is dangerous if the seal is opened. What does it turn into?
  steps:
  - do: ²⁴¹₉₅Am → ? + ⁴₂He.
    because: An alpha particle is a helium nucleus, with A = 4 and Z = 2.
  - do: A = 241 − 4 = 237 and Z = 95 − 2 = 93.
    because: Both rows must add up.
  - do: Element 93 is neptunium, so the new nucleus is ²³⁷₉₃Np.
    because: Z names the element.
  a: Neptunium-237, ²³⁷₉₃Np
  check: "237 + 4 = 241 and 93 + 2 = 95."
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/ladder/rung-2-two-steps-in-a-row
  title: 'Rung 2: two steps in a row'
  q: Strontium-90 (Z = 38) gives out a beta-minus particle. The nucleus it makes does the same. Write both equations.
  steps:
  - do: ⁹⁰₃₈Sr → ⁹⁰₃₉Y + ⁰₋₁e.
    because: 'The electron counts as −1 in the bottom row, so Z must be 39: 38 = 39 − 1. Element 39 is yttrium.'
  - do: ⁹⁰₃₉Y → ⁹⁰₄₀Zr + ⁰₋₁e.
    because: The same step again takes Z to 40, zirconium.
  a: |-
    ⁹⁰₃₈Sr → ⁹⁰₃₉Y + ⁰₋₁e
    ⁹⁰₃₉Y → ⁹⁰₄₀Zr + ⁰₋₁e
  check: A stays 90 throughout, and two beta decays raise Z by 2, from 38 to 40.
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/ladder/rung-3-not-a-whole-number-of-half-lives
  title: 'Rung 3: not a whole number of half-lives'
  q: Iodine-131 has a half-life of 8.0 days. What percent of a sample is left after 30 days?
  steps:
  - do: "30 ÷ 8.0 = 3.75 half-lives."
    because: The exponent is t ÷ t_{1/2}.
  - do: ([[1|2]])^{3.75} = 0.074, or 7.4%.
    because: The law works for any exponent, not only whole numbers.
  a: "7.4%"
  check: Three half-lives leave 12.5% and four leave 6.25%. 7.4% lies between them, nearer to the second.
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/ladder/rung-4-how-old-is-the-wood
  title: 'Rung 4: how old is the wood?'
  q: While a tree grows, its new wood takes in carbon-14 in a steady share. In wood that has stopped growing, the share falls with a half-life of 5,700 years. In a sample from a beam, the share of carbon-14 in the carbon is 62% of the share in new wood. About how long ago did the wood of the sample grow?
  steps:
  - do: N ÷ N_{0} = 0.62, so N_{0} ÷ N = 1.613.
    because: Compare with the level in new wood.
  - do: t = 5,700 · [[ln 1.613|0.693]] = 5,700 · [[0.478|0.693]] = 3,900 years.
    because: Take ln of both sides of N = N_{0}e^{−kt} and solve for t.
  a: About 3,900 years ago
  check: One half-life would leave 50%. The sample has more than that, so it must be younger than 5,700 years. A laboratory then corrects the figure, because the share in the air has varied over time.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/flash/what-do-a-and-z-do
  q: What do A and Z do in a beta-minus decay?
  a: A stays the same and Z rises by 1.
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/flash/which-decay-takes-4-from-a
  q: Which decay takes 4 from A and 2 from Z?
  a: Alpha decay. The particle is a helium nucleus, ⁴₂He.
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/flash/what-share-of-a-sample-is
  q: What share of a sample is left after 4 half-lives?
  a: "1/16, or 6.25%."
- id: general-chemistry/acids-thermo-electrochem-nuclear/nuclear-chemistry-and-coordination-intro/flash/what-do-positron-emission-and-electron
  q: What do positron emission and electron capture have in common?
  a: Both lower Z by 1 and leave A the same.
```

## More pictures

```quarry-visuals
- kind: mermaid
  params:
    source: |-
      flowchart TD
        N[Unstable] --> H{Very heavy?}
        H -->|yes| A[Often alpha]
        H -->|no| M{Neutron-rich?}
        M -->|yes| B[Often beta-minus]
        M -->|no| P[Often beta-plus or EC]
    title: Which decay to expect
  caption: A rule of thumb for the decays that change Z. (Gamma rays may follow any of them.) Very heavy nuclei often give out alpha particles. Lighter ones with too many neutrons give out beta-minus particles. Those with too many protons give out positrons or capture an electron (EC).
```

![Which decay to expect. Unstable leads to Very heavy? Very heavy? leads to Often alpha (yes) and Neutron-rich? (no). Neutron-rich? leads to Often beta-minus (yes) and Often beta-plus or EC (no). Very heavy? and Neutron-rich? stand in diamonds.](./assets/diagrams/nuclear-chemistry-and-coordination-intro-picture-2.svg)
