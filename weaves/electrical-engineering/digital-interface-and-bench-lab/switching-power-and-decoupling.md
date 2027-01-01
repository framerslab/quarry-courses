---
id: "1659574f-5a0e-5046-88d1-abd9d0faee0a"
slug: switching-power-and-decoupling
title: Switching power and decoupling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Switching power and decoupling

## In plain words

A CMOS gate at rest draws almost no current. It pays when it switches. The wire that an output drives, and the inputs at the end of it, hold a little charge, as a cup holds water. To send a 1, the gate fills the cup from the supply. To send a 0, it pours the cup out into 0 V, and nothing comes back. Each full cycle uses up one cupful, so the power grows with the pace of switching. The charge is drawn in gulps that last a few billionths of a second. A small capacitor beside the chip, called a **decoupling capacitor**, feeds each gulp from close by, so that the supply voltage hardly dips.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - V: "1.8 V"
        P: 2.59
      - V: "2.5 V"
        P: 5
      - V: "3.3 V"
        P: 8.71
      - V: "5 V"
        P: 20
    mark: bar
    encoding:
      x:
        field: V
        type: nominal
        title: Supply voltage
      "y":
        field: P
        type: quantitative
        title: Power (mW)
        scale:
          domain:
          - 0
          - 20
caption: The eight lines of the worked example, 200 pF in all at 4 MHz. From 2.5 V to 5 V the voltage doubles and the power goes from 5 mW to 20 mW.
```

![Power (mW) by Supply voltage. 2.59 at 1.8 V, 5 at 2.5 V, 8.71 at 3.3 V and 20 at 5 V.](./assets/diagrams/switching-power-and-decoupling-picture-1.svg)

## Why it works

Raising a capacitance C to the voltage V takes the charge CV. The supply delivers all of it at the full voltage V, so it gives away the energy CV². Half of that, [[1|2]]CV², ends up in the capacitance. The other half has warmed the PMOS switch on the way. When the output goes low, the stored half warms the NMOS switch. So a cycle costs CV², whatever the resistance of the switches. The dip has a different cause. The wires to a distant supply have inductance, and v = L [[di|dt]] says that a current which rises quickly costs voltage along the way.

## The rule

Switching power: P = CV²f, where C is the capacitance that is switched, V the supply voltage, and f the number of full cycles, up and down again, in each second. The average supply current is CVf. A chip also leaks a little all the time, and in large, fast chips the leakage is a sizable share of the power. Decoupling: a gulp of charge Q lowers the voltage of a capacitor C_{d} by [[Q|C_{d}]].

## How to do it

1. Add up the capacitance of all lines that switch at one pace. Lines with another pace get a CV²f of their own, and the powers add. Lines that rest count for nothing.
2. Find f, the full cycles of a line in each second. A line that changes at every rising clock edge makes one full cycle in two clock periods.
3. Multiply C, V² and f. Write picofarads as 10⁻¹² F and megahertz as 10⁶ Hz.
4. Give each chip its own decoupling capacitor, often 100 nF, right between its supply pin and its 0 V pin.
5. If a chip needs an unusually large gulp, check the dip with [[Q|C_{d}]].

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/example
title: Eight busy lines
q: A chip on a 3.3 V supply drives eight lines of 25 pF each. In a test, every line makes 4 million full cycles a second. Find the switching power and the average supply current. What is the power if the chip can run from 1.8 V at the same pace?
steps:
- do: C = 8 × 25 = 200 pF.
  because: All eight lines switch, and the supply has to fill each one.
- do: P = (200 × 10⁻¹²)(3.3²)(4 × 10⁶) = (200 × 10⁻¹²)(10.89)(4 × 10⁶) ≈ 8.71 mW.
  because: P = CV²f.
- do: I = (200 × 10⁻¹²)(3.3)(4 × 10⁶) = 2.64 mA.
  because: The charge CV is drawn f times a second.
- do: 'At 1.8 V: (200 × 10⁻¹²)(3.24)(4 × 10⁶) ≈ 2.59 mW.'
  because: Only V has changed, and 1.8² = 3.24.
a: |-
  About 8.71 mW and 2.64 mA at 3.3 V
  About 2.59 mW at 1.8 V
check: 'The current times the supply voltage must give the same power: 2.64 mA × 3.3 V ≈ 8.71 mW. The two powers have the ratio [[3.24|10.89]] ≈ 0.30, the square of [[1.8|3.3]] ≈ 0.545.'
```

## The trap

Putting the decoupling capacitor wherever there is room. At the far end of the board, the gulp has to come through the same long wires that caused the dip. Place the capacitor next to the chip, with short leads to its supply pin and its 0 V pin.

## Other ways to see it

```quarry-ways
- label: Water by the cup
  text: A cup filled from a tank and tipped down the drain costs one cup of water each time. Do it twice as often, and you use twice the water. A deeper fill costs more in two ways, because there is more water and it has to be lifted higher. That is why the voltage counts twice.
- label: The numbers for one line
  text: A line of 25 pF at 3.3 V holds 25 × 3.3 = 82.5 pC of charge. Filled 4 million times a second, that is 82.5 pC × 4 MHz = 330 μA. At 3.3 V, 330 μA is about 1.1 mW.
```

## Common mistakes

```quarry-counter
- wrong: Halving the clock makes the battery last twice as long for the same job.
  why: The power halves, but the job takes twice as long. Each cycle costs the same CV².
  right: Lower the voltage, or do fewer cycles. A slower clock helps only because it often lets the chip run at a lower voltage.
- wrong: An output that holds a 1 into 20 pF uses the power CV²f, with the f of the chip's clock.
  why: The line is full and stays full. It makes no cycles, whatever the clock does.
  right: For a line at rest f is 0, and only the small leakage is left.
```

## Tips

- Voltage counts twice. Capacitance and pace count once.
- Picofarads times megahertz give microamperes for each volt: 200 pF at 4 MHz takes 800 μA per volt.
- A chip that resets or misbehaves whenever many outputs switch at once may be missing its decoupling capacitor.

## Reminders

```quarry-remind
- skill: Capacitors
  text: q = Cv, and the stored energy is [[1|2]]Cv².
- skill: Inductors
  text: v = L [[di|dt]]. A wire has a little inductance, so a sudden current needs a voltage along the wire.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/ladder/rung-1-one-line
  title: 'Rung 1: one line'
  q: A 5 V output drives 40 pF at 2 million full cycles a second. Find the switching power.
  steps:
  - do: V² = 25.
    because: One full cycle costs the energy CV², so the voltage counts twice.
  - do: P = (40 × 10⁻¹²)(25)(2 × 10⁶) = 0.002 W = 2 mW.
    because: "40 · 25 · 2 = 2,000, and −12 + 6 = −6, so this is 2,000 μW."
  a: "2 mW"
  check: The current is (40 × 10⁻¹²)(5)(2 × 10⁶) = 0.4 mA, and 0.4 mA × 5 V = 2 mW.
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/ladder/rung-2-half-the-voltage-twice-the
  title: 'Rung 2: half the voltage, twice the pace'
  q: A chip's switching power is 6 mW. Its supply voltage is halved and its clock is doubled, and it does the same work in every clock cycle as before. What is the power now?
  steps:
  - do: 'Half the voltage: V² falls to a quarter.'
    because: '[[1|2]] squared is [[1|4]].'
  - do: Twice the pace doubles the power, so the factor is [[1|4]] · 2 = [[1|2]].
    because: f counts once in CV²f.
  - do: "6 · [[1|2]] = 3 mW."
    because: The capacitance has not changed.
  a: "3 mW"
  check: 'Put in V = 1 and f = 1 against V = 0.5 and f = 2: 1 against 0.25 · 2 = 0.5.'
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/ladder/rung-3-size-the-decoupling-capacitor
  title: 'Rung 3: size the decoupling capacitor'
  q: At a clock edge a chip takes a gulp of 1.5 nC, faster than the distant supply can answer. The voltage at the chip may dip by 30 mV at most. Take the capacitor as ideal. Which capacitor is enough, and what is the dip with 100 nF?
  steps:
  - do: C_{d} = [[1.5 nC|30 mV]] = 50 nF.
    because: The dip is [[Q|C_{d}]], so solve for C_{d}.
  - do: With 100 nF the dip is [[1.5 nC|100 nF]] = 15 mV.
    because: Twice the capacitance gives half the dip.
  a: "50 nF or more; with 100 nF the dip is 15 mV"
  check: "50 nF × 30 mV = 1.5 nC, and 100 nF × 15 mV = 1.5 nC. A real capacitor has a little resistance and inductance of its own, which make the dip deeper. So the usual 100 nF is the better choice."
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/ladder/rung-4-save-the-battery
  title: 'Rung 4: save the battery'
  q: A small computer chip needs 12 million clock cycles for a job. At 6 MHz and 3.0 V it draws 1.2 mA. Find the energy of the job. Then find it for a clock of 1 MHz, and for 6 MHz with 2.0 V. Take all of the current as switching current, and take it that the chip works at 2.0 V too.
  steps:
  - do: At 6 MHz the job lasts 2 s, and the power is 1.2 mA · 3.0 V = 3.6 mW. The energy is 7.2 mJ.
    because: "12 million cycles at 6 million a second. Energy is power times time."
  - do: At 1 MHz the power is a sixth, 0.6 mW, but the job lasts 12 s. The energy is again 7.2 mJ.
    because: Each cycle costs CV², and the job takes the same number of cycles.
  - do: At 2.0 V the energy is 7.2 · ([[2|3]])² = 3.2 mJ.
    because: CV² goes with the square of the voltage.
  a: "7.2 mJ, again 7.2 mJ, and 3.2 mJ"
  check: Count the charge. At 6 MHz, 1.2 mA for 2 s is 2.4 mC. At 1 MHz, 0.2 mA for 12 s is 2.4 mC again. At 3.0 V both take 7.2 mJ. At 2.0 V the charge is 2.4 · [[2|3]] = 1.6 mC, and 1.6 mC · 2.0 V = 3.2 mJ.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/flash/the-switching-power-of-a-line
  q: The switching power of a line with capacitance C?
  a: P = CV²f, with f the full cycles in each second.
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/flash/the-supply-goes-from-2-v
  q: The supply goes from 2 V to 3 V, with nothing else changed. What happens to the switching power?
  a: It becomes 2.25 times as large, because 1.5² = 2.25.
- id: electrical-engineering/digital-interface-and-bench-lab/switching-power-and-decoupling/flash/what-does-a-decoupling-capacitor-do
  q: What does a decoupling capacitor do?
  a: It feeds a chip's sudden gulps of charge from close by, so that the supply voltage hardly dips.
```
