---
id: "58111adc-f00e-5c83-9f48-03008c5834b2"
slug: range-and-flight-time
title: Range and flight time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/range-and-flight-time
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Range and flight time

## In plain words

When a ball lands at the height it was launched from, its flight is symmetric, and that gives short formulas for its time, its height and its distance. The way up takes as long as the way down, the top is halfway along, and the ball lands as fast as it was launched. The horizontal distance from launch to landing is called the **range**. The launch angle pulls the range two ways. Aim low, and most of the speed goes forward, but the ball comes down soon. Aim high, and it stays up long but moves forward slowly. With no air resistance the best balance is 45°, and at equal speed two angles equally far from 45°, such as 30° and 60°, reach the same spot.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Height (m) against distance (m)
    data:
      values:
      - x: 0
        "y": 0
      - x: 1.25
        "y": 1.17
      - x: 2.5
        "y": 2.19
      - x: 3.75
        "y": 3.05
      - x: 5
        "y": 3.75
      - x: 6.25
        "y": 4.3
      - x: 7.5
        "y": 4.69
      - x: 8.75
        "y": 4.92
      - x: 10
        "y": 5
      - x: 11.25
        "y": 4.92
      - x: 12.5
        "y": 4.69
      - x: 13.75
        "y": 4.3
      - x: 15
        "y": 3.75
      - x: 16.25
        "y": 3.05
      - x: 17.5
        "y": 2.19
      - x: 18.75
        "y": 1.17
      - x: 20
        "y": 0
    encoding:
      x:
        field: x
        type: quantitative
        title: Distance (m)
      "y":
        field: "y"
        type: quantitative
        title: Height (m)
        scale:
          domain:
          - 0
          - 9
    layer:
    - mark: line
      data:
        values:
        - x: 0
          "y": 0
        - x: 1.08
          "y": 0.59
        - x: 2.17
          "y": 1.09
        - x: 3.25
          "y": 1.52
        - x: 4.33
          "y": 1.875
        - x: 5.41
          "y": 2.15
        - x: 6.5
          "y": 2.34
        - x: 7.58
          "y": 2.46
        - x: 8.66
          "y": 2.5
        - x: 9.74
          "y": 2.46
        - x: 10.83
          "y": 2.34
        - x: 11.91
          "y": 2.15
        - x: 12.99
          "y": 1.875
        - x: 14.07
          "y": 1.52
        - x: 15.16
          "y": 1.09
        - x: 16.24
          "y": 0.59
        - x: 17.32
          "y": 0
    - mark: line
    - mark: line
      data:
        values:
        - x: 0
          "y": 0
        - x: 1.08
          "y": 1.76
        - x: 2.17
          "y": 3.28
        - x: 3.25
          "y": 4.57
        - x: 4.33
          "y": 5.625
        - x: 5.41
          "y": 6.45
        - x: 6.5
          "y": 7.03
        - x: 7.58
          "y": 7.38
        - x: 8.66
          "y": 7.5
        - x: 9.74
          "y": 7.38
        - x: 10.83
          "y": 7.03
        - x: 11.91
          "y": 6.45
        - x: 12.99
          "y": 5.625
        - x: 14.07
          "y": 4.57
        - x: 15.16
          "y": 3.28
        - x: 16.24
          "y": 1.76
        - x: 17.32
          "y": 0
    - mark: text
      data:
        values:
        - x: 8.66
          "y": 2.5
          label: "30°"
        - x: 10
          "y": 5
          label: "45°"
        - x: 8.66
          "y": 7.5
          label: "60°"
      encoding:
        text:
          field: label
caption: 'Three launches at 14 m/s: 30° and 60° both land at 17.3 m, and 45° lands at 20 m.'
```

![Height (m) against distance (m). Height (m) by Distance (m). Solid line: from 0 at 0 up to 2.5 at 8.66 and down to 0 at 17.32. Dashed line: from 0 at 0 up to 5 at 10 and down to 0 at 20. Dotted line: from 0 at 0 up to 7.5 at 8.66 and down to 0 at 17.32. Marked: 30°, 45° and 60°.](./assets/diagrams/range-and-flight-time-picture-1.svg)

## Why it works

The vertical column is a throw straight up at v_{0} sin θ, so the flight lasts T = [[2v_{0} sin θ|g]]. Multiply by the steady v_{0} cos θ, use 2 sin θ cos θ = sin 2θ, and the range is [[v_{0}² sin 2θ|g]]. No sine is larger than 1, and sin 2θ reaches 1 when 2θ = 90°. Changing θ to 90° − θ swaps the sine and the cosine, which leaves their product alone. The landing speed equals the launch speed because v_{x} never changed and v_{y} came back with only its sign turned.

## The rule

For a launch at speed v_{0} and angle θ between 0° and 90°, with the landing at the launch height and no air resistance: flight time T = [[2v_{0} sin θ|g]], greatest height above the launch H = [[v_{0}² sin²θ|2g]], range R = [[v_{0}² sin 2θ|g]]. For a given v_{0}, R is greatest at θ = 45°, where it is [[v_{0}²|g]], and it is the same for θ and 90° − θ.

## How to do it

1. Check that the ball lands at the height it left from. If it does not, use the two columns of the lesson before this one.
2. Find v_{0} sin θ. Divide it by g for the time to the top, and double that for T.
3. Find R from the formula, or as v_{0} cos θ × T, which also serves as a check.
4. To find the angle for a given range, solve sin 2θ = [[gR|v_{0}²]]. If the right side is more than 1, no angle reaches that far. If it is 1, the one angle is 45°.
5. If it lies between 0 and 1, use the key sin^{−1} with the calculator set to degrees. It turns a sine back into an angle between 0° and 90°, here 2θ. Halve that for θ, and take 90° − θ as the second answer.

## Table

```quarry-table
head:
- Angle at 14 m/s
- Forward speed
- Time in the air
- Range
rows:
- - "15°"
  - "13.5 m/s"
  - "0.74 s"
  - "10.0 m"
- - "30°"
  - "12.1 m/s"
  - "1.43 s"
  - "17.3 m"
- - "45°"
  - "9.9 m/s"
  - "2.02 s"
  - "20.0 m"
- - "60°"
  - "7.0 m/s"
  - "2.47 s"
  - "17.3 m"
- - "75°"
  - "3.6 m/s"
  - "2.76 s"
  - "10.0 m"
```

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/range-and-flight-time/example
title: A frog's leap
q: A frog leaps from level ground at 2.8 m/s, 40° above the horizontal, and lands at the same level. How long is it in the air, how high does it rise, and how far does it go?
steps:
- do: 'Upward part: 2.8 sin 40° ≈ 1.80 m/s. T ≈ [[2 × 1.80|9.8]] ≈ 0.367 s.'
  because: The launch and the landing are level, so the flight is twice the time to the top.
- do: H = [[2.8² sin²40°|19.6]] = 0.40 × sin²40° ≈ 0.40 × 0.413 ≈ 0.165 m.
  because: "2.8² = 7.84 and 7.84 ÷ 19.6 = 0.40."
- do: R = [[2.8² sin 80°|9.8]] ≈ 0.80 × 0.985 ≈ 0.788 m.
  because: "7.84 ÷ 9.8 = 0.80, and 2θ = 80°."
a: |-
  about 0.367 s in the air
  about 0.165 m high
  about 0.788 m far
check: 'The other route to the range: the forward speed is 2.8 cos 40° ≈ 2.145 m/s, and 2.145 × 0.367 ≈ 0.787 m, the same within the rounding. The height: a drop from rest for half the flight, 0.1835 s, covers 4.9 × 0.1835² ≈ 0.165 m.'
```

## The trap

Using R = [[v_{0}² sin 2θ|g]] when the landing is higher or lower than the launch. The formula was built from a flight that returns to its starting height. From a wall, off a table or onto a roof, find the time from the height equation instead.

## Other ways to see it

```quarry-ways
- label: As a trade
  text: 'Range is forward speed times time in the air. At 14 m/s, 30° gives 12.1 m/s forward for 1.43 s, and 60° gives 7.0 m/s forward for 2.47 s. One is fast and short, the other slow and long, and both products are 17.3 m. At 45° the trade is even: 9.9 m/s for 2.02 s, which is 20 m.'
- label: From the equation of the path
  text: 'For a launch that slants upward and lands at its own height, put t = [[x|v_{0} cos θ]] into the height, measured from the launch point: y = x tan θ − [[gx²|2v_{0}² cos²θ]]. This parabola has height 0 at x = 0, the launch, and once more at the landing. Solving for that second x gives [[2v_{0}² sin θ cos θ|g]], the range.'
```

## Common mistakes

```quarry-counter
- wrong: Twice the launch speed gives twice the range.
  why: The speed is squared in R. The ball moves forward twice as fast and also stays up twice as long.
  right: Twice the speed gives four times the range at the same angle.
- wrong: "45° is always the best angle."
  why: That is true for a landing at the launch height. From 4.0 m up at 14 m/s, 45° reaches 23.4 m and 40° reaches 23.7 m.
  right: When the landing is below the launch, the best angle is less than 45°. Air resistance also changes it.
```

## Tips

- At 45° the greatest height is a quarter of the range: with 20 m of range the ball rises 5 m.
- sin 2θ is not 2 sin θ. Double the angle first, then take the sine.

## Reminders

```quarry-remind
- skill: The double angle
  text: "2 sin θ cos θ = sin 2θ. At θ = 45°: 2 × [[√{2}|2]] × [[√{2}|2]] = 1 = sin 90°."
- skill: Projectile and relative motion
  text: Range is x = v_{0x}t with t set to the whole flight time.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/range-and-flight-time/ladder/rung-1-from-the-time-alone
  title: 'Rung 1: from the time alone'
  q: A ball kicked on a level field is in the air for 1.6 s. What was the upward part of its launch velocity, and how high did it go?
  steps:
  - do: It reached the top after 0.80 s, so the upward part was 9.8 × 0.80 = 7.84 m/s.
    because: The top is halfway in time, and v_{y} fell to 0 at 9.8 m/s each second.
  - do: 'Height: [[1|2]](7.84 + 0) × 0.80 ≈ 3.14 m.'
    because: The average upward velocity times the time of the rise.
  a: "7.84 m/s upward\nabout 3.14 m high"
  check: A drop from rest for 0.80 s covers 4.9 × 0.64 ≈ 3.14 m, the same height on the way down.
- id: physics-1/kinematics-and-vectors/range-and-flight-time/ladder/rung-2-the-partner-angle
  title: 'Rung 2: the partner angle'
  q: A ball is launched at 14 m/s, 35° above level ground. What is its range, and which other angle gives the same range?
  steps:
  - do: R = [[14² sin 70°|9.8]] ≈ 20 × 0.940 ≈ 18.8 m.
    because: "14² ÷ 9.8 = 196 ÷ 9.8 = 20."
  - do: The partner is 90° − 35° = 55°.
    because: sin 110° = sin 70°, since the sines of θ and 180° − θ are equal.
  a: about 18.8 m; 55° gives the same range
  check: 'At 35°: 14 cos 35° × [[28 sin 35°|9.8]] ≈ 11.47 × 1.639 ≈ 18.8 m. At 55°: 8.03 × 2.340 ≈ 18.8 m.'
- id: physics-1/kinematics-and-vectors/range-and-flight-time/ladder/rung-3-the-angles-for-a-distance
  title: 'Rung 3: the angles for a distance'
  q: A machine throws balls at 14 m/s over level ground. At which angles do they land 10 m away?
  steps:
  - do: sin 2θ = [[9.8 × 10|14²]] = [[98|196]] = 0.5.
    because: Solve R = [[v_{0}² sin 2θ|g]] for sin 2θ.
  - do: "2θ = 30° or 2θ = 150°."
    because: Between 0° and 180° two angles have the sine 0.5.
  - do: θ = 15° or θ = 75°.
    because: Halve both.
  a: "15° and 75°"
  check: The two add up to 90°, as partner angles must. The table above gives 10.0 m for both.
- id: physics-1/kinematics-and-vectors/range-and-flight-time/ladder/rung-4-the-least-speed-for-a-distance
  title: 'Rung 4: the least speed for a distance'
  q: What is the smallest launch speed that can carry a ball 6.4 m over level ground, with no air resistance?
  steps:
  - do: Take θ = 45°.
    because: For any speed 45° gives the greatest range, so it needs the least speed for a given range.
  - do: "6.4 = [[v_{0}²|9.8]], so v_{0}² = 62.72 and v_{0} ≈ 7.92 m/s."
    because: At 45°, sin 2θ = 1.
  a: about 7.92 m/s, at 45°
  check: '[[7.92²|9.8]] ≈ 6.4 m. At 35° the speed would have to be √{[[62.72|0.940]]} ≈ 8.17 m/s, which is more.'
- id: physics-1/kinematics-and-vectors/range-and-flight-time/ladder/rung-5-where-the-formula-stops
  title: 'Rung 5: where the formula stops'
  q: The machine of rung 3 stands on a wall and throws at 14 m/s, 45° above the horizontal, from 4.0 m above the field. Does the ball land 20 m away?
  steps:
  - do: 'No formula for R here: the landing is 4.0 m below the launch. Use the columns, with v_{0x} = v_{0y} = 14 cos 45° ≈ 9.90 m/s.'
    because: The range formula holds only for a landing at the launch height.
  - do: "0 ≈ 4.0 + 9.90t − 4.9t², so t ≈ [[9.90 + √{98.0 + 78.4}|9.8]] ≈ [[9.90 + 13.28|9.8]] ≈ 2.365 s."
    because: "9.90² ≈ 98 and 4 × 4.9 × 4.0 = 78.4. Take the root after the launch."
  - do: x ≈ 9.90 × 2.365 ≈ 23.4 m.
    because: The forward speed is steady.
  a: no, it lands about 23.4 m away
  check: 'At 45° and 14 m/s the path is y = 4.0 + x − [[x²|20]]. Put in x = 23.42: 4.0 + 23.42 − 27.42 ≈ 0, the height of the field.'
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/range-and-flight-time/flash/at-which-launch-angle-is-the
  q: At which launch angle is the range over level ground greatest, with no air resistance, and what is that range for a launch speed v_{0}?
  a: "45°, where R = [[v_{0}²|g]]."
- id: physics-1/kinematics-and-vectors/range-and-flight-time/flash/you-triple-the-launch-speed-and
  q: You triple the launch speed and keep the angle. What happens to the range over level ground?
  a: It is 9 times as long, because R depends on v_{0}².
- id: physics-1/kinematics-and-vectors/range-and-flight-time/flash/when-may-you-use-the-formula
  q: When may you use the formula R = [[v_{0}² sin 2θ|g]]?
  a: When the landing is at the launch height and air resistance is left out.
```
