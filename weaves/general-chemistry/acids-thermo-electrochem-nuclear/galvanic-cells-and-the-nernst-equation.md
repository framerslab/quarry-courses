---
id: "5dc540a8-d7f8-574a-8e39-19bc5ddff3a3"
slug: galvanic-cells-and-the-nernst-equation
title: Galvanic cells and the Nernst equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Galvanic cells and the Nernst equation

## In plain words

When a strip of zinc stands in blue copper sulfate solution, which is harmful to swallow or to splash in the eyes, the zinc hands electrons straight to the copper ions. Copper coats the strip, and all you get is a little heat. Now keep the two metals in separate beakers, the zinc in a zinc sulfate solution and the copper in the copper sulfate, and join them with a wire. The same electrons have to take the road, and on the way they can light a lamp. That is a **galvanic cell**, the idea inside every battery. The metal the electrons leave, by oxidation, is the **anode**. The one they arrive at, for reduction, is the **cathode**. A **salt bridge**, a tube of salt solution between the beakers, lets ions drift across so that no charge piles up.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A[Zn anode] --> L((Lamp))
      L --> C[Cu cathode]
  title: The road the electrons take
caption: 'Zinc atoms give up electrons at the anode: Zn → Zn²⁺ + 2 e⁻. The electrons pass through the wire and the lamp to the cathode, where Cu²⁺ + 2 e⁻ → Cu. The salt bridge between the beakers carries ions, never electrons.'
```

![The road the electrons take. Zn anode leads to Lamp. Lamp leads to Cu cathode. Lamp stands in a circle.](./assets/diagrams/galvanic-cells-and-the-nernst-equation-picture-1.svg)

## Why it works

A volt is one joule for each coulomb of charge. The charge of one mole of electrons is 96,485 coulombs in size, the **Faraday constant** F, so n moles pushed through E volts can deliver at most nFE joules. That most is the fall in free energy, so ΔG = −nFE, with E the voltage when hardly any current flows, and a positive voltage means a spontaneous reaction. It also explains why doubling an equation doubles ΔG but not the voltage: twice the energy is shared by twice the charge. Put ΔG = −nFE and ΔG° = −nFE° into ΔG = ΔG° + RT ln Q, divide by −nF, and you have the Nernst equation.

## The rule

E_{cell}° = E°(cathode) − E°(anode), with both numbers read as reduction potentials. ΔG° = −nFE_{cell}°, where n is the moles of electrons in the balanced equation. Nernst equation: E_{cell} = E_{cell}° − [[RT|nF]] ln Q, which at 25 °C is E_{cell} = E_{cell}° − [[0.0592 V|n]] log₁₀Q. When E_{cell} reaches 0 the cell is at equilibrium and Q = K. In this unit Q is written with concentrations standing in for activities, and the small voltage where two solutions meet is left out.

## How to do it

1. Look up both half-reactions. Under standard conditions the higher E° is the cathode and stays a reduction. The other is the anode, so turn it around into an oxidation.
2. Multiply the half-reactions until the electrons match, add them, and note n. Leave the E° values alone.
3. E_{cell}° = E°(cathode) − E°(anode).
4. For the energy, ΔG° = −nFE_{cell}°. For the constant, log₁₀K = [[nE_{cell}°|0.0592 V]] at 25 °C.
5. If the solutions are not 1 M, write Q for the balanced equation without the solid metals, and put it into the Nernst equation. If the voltage comes out negative, the reaction runs the other way.

## Table

```quarry-table
head:
- Reduction half-reaction
- E° at 25 °C
rows:
- - Cl₂(g) + 2 e⁻ → 2 Cl⁻
  - "+1.36 V"
- - O₂(g) + 4 H⁺ + 4 e⁻ → 2 H₂O
  - "+1.23 V"
- - Ag⁺ + e⁻ → Ag(s)
  - "+0.80 V"
- - Cu²⁺ + 2 e⁻ → Cu(s)
  - "+0.34 V"
- - "2 H⁺ + 2 e⁻ → H₂(g)"
  - "0 V, by agreement"
- - Pb²⁺ + 2 e⁻ → Pb(s)
  - −0.13 V
- - Cd²⁺ + 2 e⁻ → Cd(s)
  - −0.40 V
- - Zn²⁺ + 2 e⁻ → Zn(s)
  - −0.76 V
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/example
title: A lead and silver cell
q: A cell joins a lead electrode in 1 M Pb²⁺ to a silver electrode in 1 M Ag⁺ at 25 °C. E° is +0.80 V for Ag⁺ + e⁻ → Ag and −0.13 V for Pb²⁺ + 2 e⁻ → Pb. Write the reaction, and find E_{cell}°, ΔG° and K.
steps:
- do: 'Silver is the cathode: Ag⁺ + e⁻ → Ag. Lead is the anode: Pb → Pb²⁺ + 2 e⁻.'
  because: "+0.80 V is higher than −0.13 V, so silver wins the electrons."
- do: Pb(s) + 2 Ag⁺ → Pb²⁺ + 2 Ag(s), with n = 2.
  because: Lead gives two electrons, so two silver ions are needed to take them.
- do: E_{cell}° = 0.80 − (−0.13) = 0.93 V.
  because: Cathode minus anode. The 0.80 V is not doubled.
- do: ΔG° = −(2)(96,485 C/mol)(0.93 V) = −1.8 × 10⁵ J/mol = −180 kJ/mol.
  because: A coulomb times a volt is a joule.
- do: log₁₀K = [[2(0.93)|0.0592]] = 31.4, so K is about 3 × 10³¹.
  because: At equilibrium E_{cell} = 0 and Q = K in the Nernst equation.
a: |-
  Pb(s) + 2 Ag⁺ → Pb²⁺ + 2 Ag(s)
  E_{cell}° = 0.93 V
  ΔG° = −180 kJ/mol
  K is about 3 × 10³¹
check: Before rounding ΔG° is −179,462 J/mol, so ln K = 179,462 ÷ (8.314 × 298) ≈ 72.4, and 72.4 ÷ 2.303 ≈ 31.4, the same log₁₀K. A positive voltage, a negative ΔG° and a K above 1 agree.
```

## The trap

Multiplying E° along with the half-reaction. Two Ag⁺ take two electrons, and the potential is 0.80 V as it was for one. The potential stays, while n and ΔG° grow.

## Other ways to see it

```quarry-ways
- label: As a tug of war
  text: Every half-reaction pulls on electrons, and a table lists how hard, in volts. The number is the **standard reduction potential**, E°, measured against hydrogen, which is set to zero by agreement. Connect two half-reactions under standard conditions, and the one with the higher E° wins the electrons. The voltage of the cell is the difference between the two.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Standard reduction potentials (V)
        data:
          values:
          - m: Zn²⁺
            E: -0.76
          - m: Cd²⁺
            E: -0.4
          - m: Pb²⁺
            E: -0.13
          - m: H⁺
            E: 0
          - m: Cu²⁺
            E: 0.34
          - m: Ag⁺
            E: 0.8
        mark: bar
        encoding:
          x:
            field: m
            type: nominal
            title: Ion that is reduced
          "y":
            field: E
            type: quantitative
            title: E° (V)
            scale:
              domain:
              - -1
              - 1
    caption: 'E° at 25 °C: Zn²⁺ −0.76 V, Cd²⁺ −0.40 V, Pb²⁺ −0.13 V, H⁺ 0 V, Cu²⁺ +0.34 V, Ag⁺ +0.80 V. The gap between two bars is the standard voltage of the cell they make.'
- label: In shorthand
  text: Zn(s) | Zn²⁺(aq) || Cu²⁺(aq) | Cu(s) is a whole cell on one line. The anode stands on the left and the cathode on the right. A single bar is a surface between a metal and its solution, and the double bar is the salt bridge.
```

## Common mistakes

```quarry-counter
- wrong: Electrons travel through the salt bridge to close the circuit.
  why: Electrons move in the metal and in the wire. In the solutions and the bridge the charge is carried by ions.
  right: Negative ions drift toward the anode side and positive ions toward the cathode side, so that neither solution builds up a charge.
- wrong: A dead battery has run out of electrons.
  why: The number of electrons in the metals and solutions never changed. What fades is the push.
  right: In an ideal cell Q climbs toward K while E_{cell} sinks, and at 0 the reaction is at equilibrium. A real battery usually fails sooner, because a reactant runs out or its inner resistance grows.
```

## Tips

- Anode and oxidation both begin with a vowel. Cathode and reduction both begin with a consonant.
- For Q < 1 the voltage is above E_{cell}°. For Q > 1 it is below.

## Reminders

```quarry-remind
- skill: Entropy, Gibbs energy, and which way a change goes
  text: ΔG < 0 means spontaneous, and ΔG = ΔG° + RT ln Q takes you from standard conditions to real ones.
- skill: Balancing redox half-reactions and electrons
  text: Multiply each half-reaction until electrons lost equal electrons gained. That shared number is n.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/ladder/rung-1-who-is-the-anode
  title: 'Rung 1: who is the anode?'
  q: Zinc in 1 M Zn²⁺ (E° = −0.76 V) is joined to cadmium in 1 M Cd²⁺ (E° = −0.40 V). Which metal is the anode, which way do electrons run in the wire, and what is E_{cell}°?
  steps:
  - do: Cadmium is the cathode and zinc is the anode.
    because: −0.40 V is higher than −0.76 V. Higher does not have to mean positive.
  - do: Electrons run from zinc to cadmium, and E_{cell}° = −0.40 − (−0.76) = 0.36 V.
    because: They leave the anode, where zinc is oxidized.
  a: Zinc is the anode; electrons run from zinc to cadmium; 0.36 V
  check: A galvanic cell has a positive voltage. Taking the metals the other way round would give −0.36 V.
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/ladder/rung-2-energy-without-doubling-the-voltage
  title: 'Rung 2: energy without doubling the voltage'
  q: For Cu(s) + 2 Ag⁺ → Cu²⁺ + 2 Ag(s), find E_{cell}° and ΔG° at 25 °C. E° is +0.80 V for Ag⁺/Ag and +0.34 V for Cu²⁺/Cu.
  steps:
  - do: E_{cell}° = 0.80 − 0.34 = 0.46 V.
    because: Silver is the cathode. Its half-reaction is used twice, and its E° stays 0.80 V.
  - do: ΔG° = −(2)(96,485)(0.46) = −8.9 × 10⁴ J/mol = −89 kJ/mol.
    because: Copper gives two electrons, so n = 2. The doubling belongs here.
  a: "0.46 V and −89 kJ/mol"
  check: "89,000 J ÷ (2 × 96,485 C) ≈ 0.46 J/C = 0.46 V."
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/ladder/rung-3-not-1-m
  title: 'Rung 3: not 1 M'
  q: The lead and silver cell of the worked example, Pb + 2 Ag⁺ → Pb²⁺ + 2 Ag with E_{cell}° = 0.93 V, is set up with 0.50 M Pb²⁺ and 0.020 M Ag⁺. Find its voltage at 25 °C.
  steps:
  - do: Q = [[ [Pb²⁺] | [Ag⁺]² ]] = [[0.50|(0.020)²]] = 1,250, and log₁₀Q = 3.10.
    because: Products over reactants. The solid metals are left out, and Ag⁺ is squared.
  - do: E_{cell} = 0.93 − [[0.0592|2]](3.10) = 0.93 − 0.09 = 0.84 V.
    because: Nernst equation with n = 2.
  a: "0.84 V"
  check: There is little reactant and plenty of product, so the push is weaker than the standard 0.93 V.
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/ladder/rung-4-the-same-metal-on-both-sides
  title: 'Rung 4: the same metal on both sides'
  q: Two silver electrodes stand in 0.80 M and 0.0050 M Ag⁺ and are joined to make a cell. Which one is the cathode, and what is the voltage at 25 °C?
  steps:
  - do: E_{cell}° = 0.80 − 0.80 = 0 V, so the whole voltage comes from Q.
    because: Both sides are the same half-reaction.
  - do: The cathode is the electrode in 0.80 M. There Ag⁺ becomes Ag, and at the other one Ag becomes Ag⁺.
    because: With concentrations standing in for activities, the cell runs until the two concentrations are equal. For that, Ag⁺ has to turn into metal in the stronger solution, and metal has to turn into Ag⁺ in the weaker one.
  - do: Q = [[0.0050|0.80]] = 0.00625, and E_{cell} = 0 − [[0.0592|1]] log₁₀(0.00625) = −0.0592 × (−2.20) = 0.13 V.
    because: The product is the Ag⁺ made in the weaker solution, and one electron moves for each ion.
  a: The electrode in 0.80 M Ag⁺; 0.13 V
  check: The voltage is positive, as it must be for the direction the cell chooses by itself.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/flash/which-way-do-electrons-run-in
  q: Which way do electrons run in the wire of any cell?
  a: From the anode to the cathode.
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/flash/how-do-you-get-ecell-from
  q: How do you get E_{cell}° from two reduction potentials?
  a: E°(cathode) − E°(anode).
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/flash/you-double-a-half-reaction-what-happens
  q: You double a half-reaction. What happens to its E°?
  a: Nothing. A volt is energy for each coulomb, and both have doubled.
- id: general-chemistry/acids-thermo-electrochem-nuclear/galvanic-cells-and-the-nernst-equation/flash/what-are-ecell-and-q-when
  q: What are E_{cell} and Q when a cell has run all the way to equilibrium?
  a: E_{cell} = 0 and Q = K.
```
