---
id: "75b46677-12c3-575e-b1a8-9b7d8f23c44f"
slug: quantization-noise-and-signal-to-noise-ratio
title: Quantization noise and signal-to-noise ratio
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Quantization noise and signal-to-noise ratio

## In plain words

Round every price on a long shopping bill to the nearest dollar. Each price is off by up to 50 cents, now up, now down, with no pattern. An ADC rounds each sample in the same way, so what it gives you is the signal plus a faint hiss of rounding errors. That hiss is called **quantization noise**. How much it matters depends on the signal. A loud sound covers the hiss, and a whisper does not. The **signal-to-noise ratio**, or SNR, compares the two, in decibels. Every extra bit halves the hiss, which is worth about 6 dB. A signal that uses only a small part of the ADC's range gives much of that away.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Bits
  - Steps
  - Best SNR
  rows:
  - - "8"
    - "256"
    - "49.9 dB"
  - - "10"
    - "1,024"
    - "62.0 dB"
  - - "12"
    - "4,096"
    - "74.0 dB"
  - - "16"
    - "65,536"
    - "98.1 dB"
  focus:
  - 3
caption: What an ideal ADC gives for a sine that fills its range. The marked row is the converter of the worked example.
```

![Values compared in marked rows](./assets/diagrams/quantization-noise-and-signal-to-noise-ratio-picture-1.svg)

## Why it works

If the signal moves across many steps and keeps no fixed rhythm with the samples, the rounding error e may be taken as equally likely anywhere from −[[Q|2]] to [[Q|2]]. Averaged over that range, e² comes to [[Q²|12]], so the RMS error is [[Q|√{12}]]. The largest sine that fits spans 2^{N} steps, all but the last half step or so at the top, which hardly matters with many bits. Its amplitude is half of that, 2^{N} · [[Q|2]], and its RMS value is the amplitude divided by √{2}. In the ratio of the two the step Q cancels, and 2^{N} · √{1.5} is left. In decibels, 2^{N} gives 20 log 2 ≈ 6.02 for each bit, and √{1.5} gives 1.76.

## The rule

RMS quantization noise: [[Q|√{12}]] ≈ 0.289Q. For a sine that fills the range of an ideal N-bit ADC of many bits, SNR ≈ 6.02N + 1.76 dB. If the sine's amplitude is k times smaller, subtract 20 log k. The rule counts all the noise from 0 up to half the sample rate, and it needs a signal that crosses many steps with no fixed rhythm.

## How to do it

1. Find the step Q and the noise 0.289Q.
2. Find the signal's RMS value. For a sine it is the amplitude divided by √{2}.
3. SNR = 20 log of signal RMS over noise RMS, with the logarithm to base 10.
4. If the signal fills only part of the range, amplify it before the ADC, but leave some room at the top.
5. For a real ADC, take the SNR from its data sheet. Counted up to half the sample rate it is lower than the formula, because the converter's own circuits add noise.

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/example
title: A quiet microphone
q: An ideal 12-bit ADC covers 0 to 3.3 V. A microphone stage gives a sine of amplitude 0.11 V around 1.65 V. Find the quantization noise and the SNR. Then find the SNR with an amplifier that makes the sine 12 times as large and keeps it around 1.65 V.
steps:
- do: Q = [[3.3 V|4,096]] ≈ 0.806 mV, and the noise is 0.289 · 0.806 ≈ 0.233 mV RMS.
  because: "12 bits give 4,096 steps, and the RMS rounding error is Q over √{12}."
- do: The signal is [[0.11 V|√{2}]] ≈ 77.8 mV RMS.
  because: A sine's RMS value is its amplitude over √{2}.
- do: SNR = 20 log [[77.8|0.233]] ≈ 20 log 334 ≈ 50.5 dB.
  because: A ratio of voltages in decibels is 20 log.
- do: With 12 times the amplitude, 1.32 V, the SNR rises by 20 log 12 ≈ 21.6 dB, to 72.1 dB.
  because: The signal grows and the rounding does not. 1.32 V fits, since 1.65 V are free on each side.
a: |-
  Noise 0.233 mV RMS, SNR 50.5 dB
  With the amplifier 72.1 dB
check: A full sine has an amplitude of 1.65 V and 6.02 · 12 + 1.76 = 74.0 dB. The microphone's sine is [[1.65|0.11]] = 15 times smaller, and 74.0 − 20 log 15 ≈ 74.0 − 23.5 = 50.5 dB. With the amplifier it is [[1.65|1.32]] = 1.25 times smaller, and 74.0 − 1.9 = 72.1 dB. For the noise, [[0.806|√{12}]] ≈ 0.233.
```

## The trap

Turning the signal up until its peaks no longer fit. Everything above the top code is cut off flat, and a sine with flat tops is far worse than one with a little hiss. Set the gain for the largest signal you expect, and leave a margin above that.

## Other ways to see it

```quarry-ways
- label: A photocopy with grain
  text: Every copy of a photograph has some grain. On a large, bright picture you do not notice it. Copy a tiny picture and enlarge it afterward, and the grain grows with it. Enlarge first, and the grain stays small. An amplifier before the ADC is the enlarging that comes first.
- label: What a small signal throws away
  text: Take one ADC of 12 bits. A sine that fills its range gets 74 dB. Make the sine half as large, and the rounding stays as it was, so 6 dB are gone, as much as one bit is worth. A sine of a quarter of the range gets what a full one gets from 10 bits.
  visual:
    kind: fntable
    params:
      in: sine ÷ range
      out: dB
      x:
      - "1"
      - ½
      - ¼
      - "1/10"
      - "1/100"
      "y":
      - 74
      - 68
      - 62
      - 54
      - 34
    caption: 'One ideal 12-bit ADC and sines of five sizes: the SNR of each, rounded.'
```

## Common mistakes

```quarry-counter
- wrong: An amplifier before the ADC is no use, because it makes the noise larger too.
  why: Rounding happens inside the ADC, after the amplifier, so the amplifier does not touch that noise.
  right: Gain before the ADC lifts the signal above the rounding noise. It cannot improve on noise that is already mixed into the signal.
- wrong: The converter has 16 bits, so every measurement has an SNR of 98 dB.
  why: "98 dB belongs to an ideal converter and a sine that fills the range."
  right: Read the measured SNR in the data sheet, and subtract 20 log k when the signal is k times smaller than the range.
```

## Tips

- About 6 dB a bit, and 2 dB on top. For 12 bits that gives 74 dB in your head.
- Before you look for an ADC with more bits, see how much of the range your signal uses.

## Reminders

```quarry-remind
- skill: RMS value of a sine
  text: Amplitude divided by √{2}, about 0.707 of the amplitude.
- skill: Decibels of a voltage ratio
  text: "20 log of the ratio: 2 times is about 6 dB, 10 times is 20 dB, and a factor of 20 is 26 dB."
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/ladder/rung-1-from-step-to-noise
  title: 'Rung 1: from step to noise'
  q: An ADC with a step of 10 mV rounds a busy signal that stays between 0 V and the voltage of its top code. How large can one rounding error be, and what is the RMS noise?
  steps:
  - do: The largest error is [[10|2]] = 5 mV.
    because: The nearest code is never more than half a step away.
  - do: The RMS noise is 0.289 · 10 ≈ 2.9 mV.
    because: Most errors are smaller than the largest one, so the RMS value is below 5 mV.
  a: At most 5 mV, and about 2.9 mV RMS
  check: '[[10²|12]] ≈ 8.33, and √{8.33} ≈ 2.89.'
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/ladder/rung-2-eight-bits
  title: 'Rung 2: eight bits'
  q: What is the best SNR of an ideal 8-bit ADC, in decibels and as a plain ratio of RMS voltages?
  steps:
  - do: "6.02 · 8 + 1.76 = 49.92 dB."
    because: The rule for a sine that fills the range.
  - do: The plain ratio is 2^{8} · √{1.5} ≈ 256 · 1.225 ≈ 314.
    because: This is the ratio of RMS values before it is turned into decibels.
  a: About 49.9 dB, a ratio of about 314 to 1
  check: "20 log 314 ≈ 49.9."
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/ladder/rung-3-bits-for-a-wanted-snr
  title: 'Rung 3: bits for a wanted SNR'
  q: A recorder needs an SNR of 85 dB for a sine that fills its range, with all the noise up to half the sample rate counted. How many bits does an ideal ADC need at least?
  steps:
  - do: "6.02N + 1.76 ≥ 85 gives N ≥ [[83.24|6.02]] ≈ 13.8."
    because: Take 1.76 away, then divide by 6.02.
  - do: Round up to N = 14.
    because: Bits come whole, and 13 would fall short.
  a: "14 bits"
  check: "14 bits give 86.0 dB, and 13 bits give 80.0 dB."
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/ladder/rung-4-what-a-real-converter-is
  title: 'Rung 4: what a real converter is worth'
  q: A 16-bit ADC is measured with a sine that fills its range. The signal is 83 dB above the noise and distortion together. An ideal ADC of how many bits would do as well?
  steps:
  - do: N = [[83 − 1.76|6.02]] ≈ 13.5.
    because: Solve the rule for N. The rule counts everything that rounding adds as noise, so the 83 dB go in as they are.
  - do: The formula promises 6.02 · 16 + 1.76 ≈ 98.1 dB for 16 bits, so about 15 dB are lost.
    because: The converter's own circuits add more noise and distortion than the rounding does.
  a: About 13.5 bits. This figure is called the effective number of bits.
  check: The missing 2.5 bits are worth 2.5 · 6.02 ≈ 15 dB.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/flash/the-best-snr-of-n-bits
  q: The best SNR of N bits, for a sine that fills the range?
  a: "6.02N + 1.76 dB."
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/flash/the-rms-rounding-error-for-a
  q: The RMS rounding error for a step Q?
  a: '[[Q|√{12}]], about 0.289Q.'
- id: electrical-engineering/digital-interface-and-bench-lab/quantization-noise-and-signal-to-noise-ratio/flash/a-sine-uses-a-tenth-of
  q: A sine uses a tenth of the ADC's range. How much SNR is lost?
  a: "20 dB, because 20 log 10 = 20."
```
