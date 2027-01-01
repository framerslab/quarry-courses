---
id: "12b10533-fe74-5720-8887-49331d66c99b"
slug: sampling-rate-and-aliasing
title: Sampling rate and aliasing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Sampling rate and aliasing

## In plain words

In an old film, a wagon wheel can seem to turn slowly backward. The camera takes 24 pictures a second, and between two pictures each spoke moves almost to where the next one was. Your eye joins them the short way, backward. An ADC takes pictures of a voltage, and it can be fooled in the same way. The number of samples it takes each second is the sample rate, f_{s}. Half of that is called the **Nyquist frequency**. A tone above it does not go unnoticed. As a rule it turns up in the samples as a slower tone, called an **alias**. From the samples alone, nobody can tell the two apart. So fast tones must be filtered out before the ADC.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - t: 0
        v: 1
      - t: 0.0125
        v: 0.951
      - t: 0.025
        v: 0.809
      - t: 0.0375
        v: 0.588
      - t: 0.05
        v: 0.309
      - t: 0.0625
        v: 0
      - t: 0.075
        v: -0.309
      - t: 0.0875
        v: -0.588
      - t: 0.1
        v: -0.809
      - t: 0.1125
        v: -0.951
      - t: 0.125
        v: -1
      - t: 0.1375
        v: -0.951
      - t: 0.15
        v: -0.809
      - t: 0.1625
        v: -0.588
      - t: 0.175
        v: -0.309
      - t: 0.1875
        v: 0
      - t: 0.2
        v: 0.309
      - t: 0.2125
        v: 0.588
      - t: 0.225
        v: 0.809
      - t: 0.2375
        v: 0.951
      - t: 0.25
        v: 1
      - t: 0.2625
        v: 0.951
      - t: 0.275
        v: 0.809
      - t: 0.2875
        v: 0.588
      - t: 0.3
        v: 0.309
      - t: 0.3125
        v: 0
      - t: 0.325
        v: -0.309
      - t: 0.3375
        v: -0.588
      - t: 0.35
        v: -0.809
      - t: 0.3625
        v: -0.951
      - t: 0.375
        v: -1
      - t: 0.3875
        v: -0.951
      - t: 0.4
        v: -0.809
      - t: 0.4125
        v: -0.588
      - t: 0.425
        v: -0.309
      - t: 0.4375
        v: 0
      - t: 0.45
        v: 0.309
      - t: 0.4625
        v: 0.588
      - t: 0.475
        v: 0.809
      - t: 0.4875
        v: 0.951
      - t: 0.5
        v: 1
      - t: 0.5125
        v: 0.951
      - t: 0.525
        v: 0.809
      - t: 0.5375
        v: 0.588
      - t: 0.55
        v: 0.309
      - t: 0.5625
        v: 0
      - t: 0.575
        v: -0.309
      - t: 0.5875
        v: -0.588
      - t: 0.6
        v: -0.809
      - t: 0.6125
        v: -0.951
      - t: 0.625
        v: -1
      - t: 0.6375
        v: -0.951
      - t: 0.65
        v: -0.809
      - t: 0.6625
        v: -0.588
      - t: 0.675
        v: -0.309
      - t: 0.6875
        v: 0
      - t: 0.7
        v: 0.309
      - t: 0.7125
        v: 0.588
      - t: 0.725
        v: 0.809
      - t: 0.7375
        v: 0.951
      - t: 0.75
        v: 1
      - t: 0.7625
        v: 0.951
      - t: 0.775
        v: 0.809
      - t: 0.7875
        v: 0.588
      - t: 0.8
        v: 0.309
      - t: 0.8125
        v: 0
      - t: 0.825
        v: -0.309
      - t: 0.8375
        v: -0.588
      - t: 0.85
        v: -0.809
      - t: 0.8625
        v: -0.951
      - t: 0.875
        v: -1
      - t: 0.8875
        v: -0.951
      - t: 0.9
        v: -0.809
      - t: 0.9125
        v: -0.588
      - t: 0.925
        v: -0.309
      - t: 0.9375
        v: 0
      - t: 0.95
        v: 0.309
      - t: 0.9625
        v: 0.588
      - t: 0.975
        v: 0.809
      - t: 0.9875
        v: 0.951
      - t: 1
        v: 1
    encoding:
      x:
        field: t
        type: quantitative
        title: time (s)
      "y":
        field: v
        type: quantitative
        title: volts
        scale:
          domain:
          - -1.2
          - 1.2
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - t: 0
          v: 1
        - t: 0.025
          v: 0.988
        - t: 0.05
          v: 0.951
        - t: 0.075
          v: 0.891
        - t: 0.1
          v: 0.809
        - t: 0.125
          v: 0.707
        - t: 0.15
          v: 0.588
        - t: 0.175
          v: 0.454
        - t: 0.2
          v: 0.309
        - t: 0.225
          v: 0.156
        - t: 0.25
          v: 0
        - t: 0.275
          v: -0.156
        - t: 0.3
          v: -0.309
        - t: 0.325
          v: -0.454
        - t: 0.35
          v: -0.588
        - t: 0.375
          v: -0.707
        - t: 0.4
          v: -0.809
        - t: 0.425
          v: -0.891
        - t: 0.45
          v: -0.951
        - t: 0.475
          v: -0.988
        - t: 0.5
          v: -1
        - t: 0.525
          v: -0.988
        - t: 0.55
          v: -0.951
        - t: 0.575
          v: -0.891
        - t: 0.6
          v: -0.809
        - t: 0.625
          v: -0.707
        - t: 0.65
          v: -0.588
        - t: 0.675
          v: -0.454
        - t: 0.7
          v: -0.309
        - t: 0.725
          v: -0.156
        - t: 0.75
          v: 0
        - t: 0.775
          v: 0.156
        - t: 0.8
          v: 0.309
        - t: 0.825
          v: 0.454
        - t: 0.85
          v: 0.588
        - t: 0.875
          v: 0.707
        - t: 0.9
          v: 0.809
        - t: 0.925
          v: 0.891
        - t: 0.95
          v: 0.951
        - t: 0.975
          v: 0.988
        - t: 1
          v: 1
    - mark: point
      data:
        values:
        - t: 0
          v: 1
        - t: 0.2
          v: 0.309
        - t: 0.4
          v: -0.809
        - t: 0.6
          v: -0.809
        - t: 0.8
          v: 0.309
        - t: 1
          v: 1
caption: The solid wave has 4 cycles in the second, and the dashed one has 1. With 5 samples a second, the dots lie on both.
```

![volts by time (s). Solid line: from 1 at 0 down to −1 at 0.125, up to 1 at 0.25, down to −1 at 0.375, up to 1 at 0.5, down to −1 at 0.625, up to 1 at 0.75, down to −1 at 0.875 and up to 1 at 1. Dashed line: from 1 at 0 down to −1 at 0.5 and up to 1 at 1. 1 at 0, 0.309 at 0.2, −0.809 at 0.4, −0.809 at 0.6, 0.309 at 0.8 and 1 at 1.](./assets/diagrams/sampling-rate-and-aliasing-picture-1.svg)

## Why it works

The samples are taken at the times [[k|f_{s}]] for k = 0, 1, 2 and so on. By then a wave of frequency f has made [[fk|f_{s}]] cycles. A second wave, faster by f_{s}, has made exactly k more cycles, and whole cycles leave no trace: a wave looks the same after each of them. So f and f − f_{s} give the same samples, and so does f less any whole multiple of f_{s}. A negative result is a wave running the other way. For a cosine, that makes no difference at all, so only the size of the result counts.

## The rule

A tone f sampled at f_{s} looks like |f − m · f_{s}|, where m is the whole number nearest to [[f|f_{s}]]. The result always lies between 0 and the Nyquist frequency [[f_{s}|2]]. To keep every tone up to f_{max} apart from all the others, you need f_{s} > 2f_{max}, and no other tone that would land between 0 and f_{max} may reach the ADC. The safest way is to let nothing above [[f_{s}|2]] through. The low-pass filter that sees to this is called an **anti-aliasing filter**.

## How to do it

1. Find f_{max}, the highest frequency you care about.
2. Ask what else is on the wire: mains hum, motors, switching supplies. Those tones alias too, wanted or not.
3. Choose f_{s} above 2f_{max}, and in practice several times that, so that the filter has room to work.
4. Put a low-pass filter before the ADC. It must already be strong at f_{s} − f_{max}, because that is the lowest tone that can land on your signal. The others lie within f_{max} of any multiple of f_{s}.
5. To see where a tone lands, divide it by f_{s}, take the nearest whole number m, and work out |f − m · f_{s}|.

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/example
title: A tone that is not there
q: A logger takes 500 samples a second of a sensor on a slow machine. The machine's own movement stays below 40 Hz. A motor drive nearby adds a tone of 1,475 Hz. Where does that tone show up? What share of its amplitude does an RC low-pass filter with a cutoff of 100 Hz let through, and what share of a 40 Hz signal?
steps:
- do: '[[1,475|500]] = 2.95, so m = 3.'
  because: The nearest whole number of sample rates.
- do: '|1,475 − 3 · 500| = 25 Hz.'
  because: This is where the tone shows up, in the middle of the machine's own range.
- do: The filter lets through [[1|√{1 + 14.75²}]] ≈ 0.068 of the tone.
  because: An RC low-pass filter passes [[1|√{1 + (f/f_{c})²}]] of an amplitude, and [[1,475|100]] = 14.75.
- do: Of 40 Hz it lets through [[1|√{1 + 0.4²}]] ≈ 0.928.
  because: The same formula, with [[40|100]] = 0.4.
a: |-
  At 25 Hz
  With the filter, about 7% of the tone gets through, and about 93% of a 40 Hz signal
check: At sample k the tone has made [[1,475k|500]] = 2.95k cycles, which is 3k whole cycles less 0.05k. A 25 Hz tone makes [[25k|500]] = 0.05k cycles in the same time. In the filter, the capacitor's reactance has [[100|1,475]] ≈ 0.0678 times the size of the resistance at 1,475 Hz, and [[0.0678|√{1 + 0.0678²}]] ≈ 0.068. At 40 Hz it has 2.5 times that size, and [[2.5|√{1 + 2.5²}]] ≈ 0.928.
```

## The trap

Trying to remove an alias with a program after sampling. By then the false 25 Hz tone and a true one are the same list of numbers, and a filter that takes out one takes out the other. The filter has to be a circuit, and it has to stand before the ADC.

## Other ways to see it

```quarry-ways
- label: The wheel in numbers
  text: A wheel with 8 spokes makes 2.9 turns a second, so 23.2 spokes pass the top each second. If exactly 24 passed, one for each picture, the wheel would seem to stand still. It falls short of that by 0.8 of a spoke. So on the screen it slips back by 0.8 of a spoke each second, a tenth of a turn.
- label: One set of dots, two waves
  text: Take 5 samples a second of a 4 Hz wave, the first one at a peak, and mark them as dots. Now draw a 1 Hz wave of the same height with a peak at the first dot. It passes through every one of the dots. The ADC hands you only the dots, and they fit either wave. Read in the usual way, they show you the slower one.
- label: Fold the scale
  text: Write the frequencies along a strip of paper and fold it to and fro at every multiple of the Nyquist frequency. Tones that come to lie on top of each other look the same after sampling. With 100 samples a second the folds are at 50 Hz, 100 Hz, 150 Hz and so on.
  visual:
    kind: fntable
    params:
      in: tone in Hz
      out: looks like
      x:
      - 30
      - 70
      - 130
      - 170
      - 230
      "y":
      - 30
      - 30
      - 30
      - 30
      - 30
    caption: At 100 samples a second, all five tones look like 30 Hz.
```

## Common mistakes

```quarry-counter
- wrong: The ADC is too slow for a 1,475 Hz tone, so the tone does no harm.
  why: Too slow does not mean blind. Each sample still catches whatever voltage is there at that moment.
  right: At 500 samples a second it appears as a false 25 Hz tone, as strong as it was.
- wrong: The signal ends at 30 Hz and the rate is 100 samples a second, so no filter is needed.
  why: The rule is about everything on the wire, and interference does not end at 30 Hz. A hum at 80 Hz would land on 20 Hz.
  right: Filter before the ADC, unless you know that nothing above 50 Hz is there.
```

## Tips

- To find out whether a tone is an alias, change the sample rate a little. A true tone stays where it is, and an alias usually moves.
- The Nyquist frequency is half the sample rate. The sample rate has to be more than twice the highest frequency in the signal. Do not mix up the two.

## Reminders

```quarry-remind
- skill: RC low-pass filter
  text: It passes [[1|√{1 + (f/f_{c})²}]] of an amplitude, with the cutoff f_{c} = [[1|2πRC]]. At f_{c} itself, about 0.707 gets through.
- skill: Absolute value
  text: '|−90| = 90. The bars drop the sign.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/ladder/rung-1-fast-enough
  title: 'Rung 1: fast enough?'
  q: A signal holds tones up to 1.7 kHz. Is a sample rate of 3.2 kHz fast enough? Is 4 kHz?
  steps:
  - do: "2 · 1.7 = 3.4 kHz."
    because: The sample rate must be above twice the highest tone.
  - do: "3.2 kHz is below 3.4 kHz, and 4 kHz is above it."
    because: Compare each rate with the limit.
  a: "3.2 kHz is too slow, and 4 kHz is fast enough"
  check: At 3.2 kHz the 1.7 kHz tone would show up at |1.7 − 3.2| = 1.5 kHz. At 4 kHz the Nyquist frequency is 2 kHz, and the tone stays where it is.
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/ladder/rung-2-one-fold
  title: 'Rung 2: one fold'
  q: A 620 Hz tone is sampled 1,000 times a second. Which frequency do the samples show?
  steps:
  - do: '[[620|1,000]] = 0.62, so m = 1.'
    because: "0.62 is nearer to 1 than to 0."
  - do: '|620 − 1,000| = 380 Hz.'
    because: Subtract m sample rates and drop the sign.
  a: "380 Hz"
  check: "620 is 120 above the fold at 500, and 380 is 120 below it."
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/ladder/rung-3-three-tones-look-alike
  title: 'Rung 3: three tones look alike'
  q: At 300 samples a second, where do cosine tones of 90 Hz, 210 Hz and 390 Hz show up?
  steps:
  - do: "90 Hz is below 150 Hz, so it shows up at 90 Hz."
    because: Below the Nyquist frequency nothing changes.
  - do: '|210 − 300| = 90 Hz and |390 − 300| = 90 Hz.'
    because: '[[210|300]] = 0.7 and [[390|300]] = 1.3 are both nearest to 1.'
  a: All three at 90 Hz
  check: Between two samples the tones make 0.3, 0.7 and 1.3 cycles. Those are 0.3 forward, 0.3 backward, and one whole cycle plus 0.3.
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/ladder/rung-4-exactly-two-samples-a-cycle
  title: 'Rung 4: exactly two samples a cycle'
  q: A 50 Hz sine of amplitude 2 V is sampled exactly 100 times a second. What do the samples show if the first one falls on a zero of the sine? What if it falls on a peak?
  steps:
  - do: The samples are half a cycle apart, so they fall on 0, 0, 0 and so on.
    because: A sine is 0 at the start, in the middle and at the end of every cycle.
  - do: Starting at a peak, they fall on 2 V, −2 V, 2 V and so on.
    because: Half a cycle after a peak comes the lowest point.
  a: Nothing but zeros in the first case, and ±2 V in the second
  check: 'At sample k the sine has made k half cycles more. From a zero that is 2 sin(πk) = 0 V each time. From a peak it is 2 cos(πk): 2 V, −2 V, 2 V and so on. Any other start gives a height between, and that is why the rule says above 2f_{max}, and not equal to it.'
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/ladder/rung-5-let-speed-help-the-filter
  title: 'Rung 5: let speed help the filter'
  q: The logger of the worked example keeps its RC filter with a cutoff of 100 Hz. How fast must it sample so that every tone from above 40 Hz that could land on 0 to 40 Hz is first cut to 1% or less?
  steps:
  - do: The lowest tone that can land there is f_{s} − 40 Hz.
    because: It folds onto 40 Hz. Any tone lower than that lands above 40 Hz or stays where it is.
  - do: The filter passes 1% when √{1 + (f/100)²} = 100, which gives f ≈ 10,000 Hz.
    because: Far above the cutoff, the 1 under the root hardly counts.
  - do: f_{s} − 40 ≥ 10,000, so f_{s} ≥ 10,040 samples a second.
    because: Tones higher up are cut even more.
  a: At least about 10,040 samples a second
  check: At f = 10,000 Hz the filter passes [[1|√{1 + 100²}]] ≈ 0.01. At 500 samples a second, the lowest such tone is 460 Hz, and [[1|√{1 + 4.6²}]] ≈ 0.21 of it gets through.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/flash/how-fast-must-you-sample-tones
  q: How fast must you sample tones up to f_{max}?
  a: Faster than 2f_{max}.
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/flash/a-65-hz-tone-is-sampled
  q: A 65 Hz tone is sampled 80 times a second. Where does it show up?
  a: At |65 − 80| = 15 Hz.
- id: electrical-engineering/digital-interface-and-bench-lab/sampling-rate-and-aliasing/flash/where-does-an-anti-aliasing-filter
  q: Where does an anti-aliasing filter go, and why there?
  a: Before the ADC. After sampling, a false tone cannot be told from a true one.
```
