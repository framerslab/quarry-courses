---
id: c356ab43-c7c0-5e0c-85c8-62b0c3d0cfa5
slug: exact-values-by-the-sign-and-the-quadrant
title: Exact values by the sign and the quadrant
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Exact values by the sign and the quadrant

## In plain words

Finding an exact inverse value is like giving a taxi driver an address in two parts. The first part says how far: the reference angle, the size of the turn, which you read off the special angles while ignoring any minus sign. The second part says which side of town: the quadrant. The sign of the input picks the side, but each inverse function drives only in its own neighborhood. The inverse sine and the inverse tangent stay on the right half of the circle, so a negative input sends them below the x-axis: a negative angle. The inverse cosine stays on the top half, so a negative input sends it to the left side: an angle past [[π|2]].

## Picture

```quarry-visual
kind: quadrants
params: {}
caption: 'Sine is negative in Quadrants III and IV, cosine in II and III, tangent in II and IV. Each range keeps exactly one of its function''s negative quadrants: IV for sine and tangent, II for cosine.'
```

![Sine is negative in Quadrants III and IV, cosine in II and III, tangent in II and IV. Each range keeps exactly one of its function's negative quadrants: IV for sine and tangent, II for cosine.](./assets/diagrams/exact-values-by-the-sign-and-the-quadrant-picture-1.svg)

## Why it works

Each range is half of the circle, chosen earlier so each input has exactly one answer. The right half (arcsin, arctan) is Quadrant I above the x-axis and Quadrant IV below. Sine is the height, and tangent is the height divided by a positive left-right distance, so a negative input means below: Quadrant IV, or straight down when the inverse sine's input is −1. The top half (arccos) is Quadrant I on the right and Quadrant II on the left. Cosine is the left-right position, so a negative input means left: Quadrant II, or the left end, π, when the input is −1. Mirror images give the two answers: −r is r reflected across the x-axis, and π − r is r reflected across the y-axis.

## The rule

Let r be the reference angle: the angle from 0 to [[π|2]] whose sine, cosine or tangent (the one being undone) equals the input without its minus sign. A zero or positive input gives r. A negative input gives −r for arcsin and arctan, and π − r for arccos. In symbols: arcsin(−x) = −arcsin x, arctan(−x) = −arctan x, arccos(−x) = π − arccos x. The result is the principal value: the one angle inside the range.

## How to do it

1. Name the reference angle: cover any minus sign and find the special angle from 0 to [[π|2]] whose sine, cosine or tangent (the function you are undoing) equals what is left. Call it r. If the function is arcsin or arccos and what is left is more than 1, stop: there is no answer.
2. Read the sign of the input: zero, positive or negative.
3. Pick the quadrant the range allows: a zero or positive input stays in Quadrant I or on its edge, for all three functions. A negative input goes to Quadrant IV for arcsin and arctan, and to Quadrant II for arccos, except −1, which lands on an axis: straight down (−[[π|2]]) for arcsin, the left end (π) for arccos.
4. Write the angle: r for a zero or positive input, −r for a negative input to arcsin or arctan, π − r for a negative input to arccos. The axis cases come out of the same formulas: −[[π|2]] for arcsin(−1), π for arccos(−1).
5. Check: take the sine, cosine or tangent of your answer and see the input come back, sign included. Then confirm the answer is inside the range.

## Table

```quarry-table
head:
- Function
- Range (half of the circle)
- Input 0 or positive (r is the reference angle)
- Input negative
- Example
rows:
- - arcsin x
  - '[−[[π|2]], [[π|2]]]: right half'
  - 'Quadrant I or its edge: r'
  - 'Quadrant IV, or straight down when x = −1: −r'
  - arcsin(−[[1|2]]) = −[[π|6]]
- - arccos x
  - '[0, π]: top half'
  - 'Quadrant I or its edge: r'
  - 'Quadrant II, or π itself when x = −1: π − r'
  - arccos(−[[√{3}|2]]) = [[5π|6]]
- - arctan x
  - '(−[[π|2]], [[π|2]]): right half, ends left out'
  - 'Quadrant I or its edge: r'
  - 'Quadrant IV: −r'
  - arctan(−1) = −[[π|4]]
```

## Worked example

```quarry-example
title: 'Same input, two functions: arcsin(−[[√{2}|2]]) and arccos(−[[√{2}|2]])'
q: 'Find the exact values of arcsin(−[[√{2}|2]]) and arccos(−[[√{2}|2]]). In plain words: the input is −[[√{2}|2]] both times. First find the angle in [−[[π|2]], [[π|2]]] whose sine is −[[√{2}|2]]. Then find the angle in [0, π] whose cosine is −[[√{2}|2]].'
steps:
- do: 'Reference angle, for both: cover the minus sign and find the angle from 0 to [[π|2]] whose sine is [[√{2}|2]], and the one whose cosine is [[√{2}|2]].'
  because: At [[π|4]] the point on the unit circle is ([[√{2}|2]], [[√{2}|2]]). Its height (the sine) and its x-coordinate (the cosine) are both [[√{2}|2]], so the reference angle is r = [[π|4]] for both questions.
- do: 'Sign, for both: the input −[[√{2}|2]] is negative.'
  because: The minus sign is what moves each answer out of Quadrant I.
- do: 'arcsin, quadrant: pick Quadrant IV.'
  because: The range [−[[π|2]], [[π|2]]] is the right half of the circle, Quadrants IV and I. Sine is the height, and the height is negative only in Quadrant IV of those two.
- do: 'arcsin, angle: write −[[π|4]].'
  because: Inside the range, Quadrant IV is reached by turning r clockwise, and a clockwise turn is a negative angle.
- do: 'arccos, quadrant: pick Quadrant II.'
  because: The range [0, π] is the top half of the circle, Quadrants I and II. Cosine is the x-coordinate, and x is negative only in Quadrant II of those two.
- do: 'arccos, angle: write π − [[π|4]] = [[4π|4]] − [[π|4]] = [[3π|4]].'
  because: 'The Quadrant II angle with reference angle r stops r short of a half turn, so it is π − r. Writing π as [[4π|4]] gives both fractions the bottom 4, and then the tops subtract: 4π − π = 3π.'
a: |-
  arcsin(−[[√{2}|2]]) = −[[π|4]]
  arccos(−[[√{2}|2]]) = [[3π|4]]
check: Evaluate each answer. The point at −[[π|4]] is ([[√{2}|2]], −[[√{2}|2]]), so sin(−[[π|4]]) = −[[√{2}|2]], the input, and −[[π|4]] lies in [−[[π|2]], [[π|2]]]. The point at [[3π|4]] is (−[[√{2}|2]], [[√{2}|2]]), so cos [[3π|4]] = −[[√{2}|2]], the input, and [[3π|4]] lies in [0, π]. In degrees the answers are −45° and 180° − 45° = 135°. Same input, two different angles, each inside its own range.
visuals:
- kind: unit_circle
  params:
    deg: -45
    coords: true
    label: −π/4
  caption: 'The arcsin answer: the point below the x-axis on the right half.'
- kind: unit_circle
  params:
    deg: 135
    coords: true
    label: "3π/4"
  caption: 'The arccos answer: the point left of the y-axis on the top half.'
id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/example
```

## The trap

The most common slip here is the right point with the wrong name. For arcsin(−[[√{2}|2]]) many people write [[7π|4]], because the unit circle they learned runs from 0 to 2π. The point is right, but [[7π|4]] is not between −[[π|2]] and [[π|2]], so it is not the principal value. Name the same point by turning clockwise: −[[π|4]]. And [[5π|4]], in Quadrant III, is never an answer. Before you write any inverse value, hold it up against the range.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Picture the unit circle with the half each inverse may use shaded. arcsin answers on the right half, from straight down at −[[π|2]] to straight up at [[π|2]], both ends included; arctan uses the same half with both ends left out. arccos answers on the top half, from 0 on the right to π on the left. A negative sine is a point below the x-axis, and on the right half those points are in Quadrant IV, plus the bottom end, −[[π|2]], for an input of −1. A negative cosine is a point left of the y-axis, and on the top half those points are in Quadrant II, plus the left end, π, for an input of −1.
  visual:
    kind: unit_circle
    params:
      deg: 135
      coords: true
      label: "3π/4"
    caption: On the top half, the point with x-coordinate −[[√{2}|2]] sits in Quadrant II, at [[3π|4]].
- label: As a story
  text: 'Picture a round town cut into four quarters by a north-south road and an east-west road. The inverse sine driver delivers only in the east half, and so does the inverse tangent driver. The inverse cosine driver delivers only in the north half. Tell the inverse sine driver the address is south of the east-west road, and only one quarter of that driver''s territory fits: the southeast, Quadrant IV. Tell the inverse cosine driver the address is west of the north-south road, and only the northwest fits: Quadrant II. Two addresses sit right on a road, at the edge of a quarter: due south, for the inverse sine of −1, and due west, for the inverse cosine of −1. The reference angle is the size of the turn between the east-west road and the line from the town centre to the house. The sign says which side of a road the house is on.'
- label: Rule of thumb
  text: 'Cover the minus sign and solve the positive version first. Then put the minus sign back the way the function wants it: arcsin and arctan put it on the angle, and arccos takes the angle away from π. With numbers: arcsin([[1|2]]) = [[π|6]], so arcsin(−[[1|2]]) = −[[π|6]]. arccos([[1|2]]) = [[π|3]], so arccos(−[[1|2]]) = π − [[π|3]] = [[2π|3]].'
  visual:
    kind: note
    params:
      lines:
      - arcsin(−x) = −arcsin x
      - arctan(−x) = −arctan x
      - arccos(−x) = π − arccos x
    caption: The three negative-input rules on one card.
- label: Why it must be true
  text: 'Here r is the reference angle, strictly between 0 and [[π|2]]. Turning by −r instead of r mirrors the point across the x-axis: x stays the same and the height changes sign. So sin(−r) = −sin r and tan(−r) = −tan r, which is why −r answers a negative sine or tangent, and −r stays on the right half. That move fails for cosine, because it keeps x. Mirror across the y-axis instead: the point at r goes to the point at π − r, the height stays and x changes sign. So cos(π − r) = −cos r, and π − r stays on the top half.'
  visual:
    kind: unit_circle
    params:
      deg: 150
      coords: true
      label: "5π/6"
    caption: The point at [[5π|6]], (−[[√{3}|2]], [[1|2]]), is the point at [[π|6]], ([[√{3}|2]], [[1|2]]), mirrored across the y-axis.
- label: In degrees, with small numbers
  text: 'Degrees can make the pattern feel familiar, with π radians = 180°. The reference angle for [[1|2]] is 30° for sine and 60° for cosine. So arcsin(−[[1|2]]) = −30°, a 30° turn clockwise, and arccos(−[[1|2]]) = 180° − 60° = 120°, which stops 60° short of a half turn. And arctan(−1) = −45°. Every arcsin and arctan answer lies between −90° and 90°, and every arccos answer between 0° and 180°. Back in radians: −30° = −[[π|6]], 120° = [[2π|3]] and −45° = −[[π|4]].'
  visual:
    kind: angle
    params:
      deg: -30
      label: −30°
      axes: true
      hi: term
    caption: 'A negative angle turns clockwise: −30° ends in Quadrant IV.'
```

## Ways to say and write it

```quarry-forms
words: The reference angle is how far the answer's side sits from the x-axis, ignoring which way.
sentence: The reference angle for an input is the angle from 0 to [[π|2]] whose sine, cosine or tangent equals the input without its minus sign. It is also the angle between the answer's terminal side (the side where the turn ends) and the nearest part of the x-axis.
math:
- "0 ≤ r ≤ [[π|2]]"
- r in [0, [[π|2]]]
- 'input −[[√{2}|2]] for sine: r = [[π|4]], because sin [[π|4]] = [[√{2}|2]]'
- answer = r, −r or π − r
analogy: 'Like the slant of a ladder: 45° off the ground is the same slant whether the ladder leans left or right. The slant is the reference angle, and the side it leans to is the quadrant.'
visual:
  kind: angle
  params:
    deg: 45
    start: 135
    label: π/4
    axes: true
    hi: ""
  caption: The answer [[3π|4]] ends [[π|4]] short of the negative x-axis, so its reference angle is [[π|4]].
```

## Strategy

```quarry-strategy
title: The four-step method for an exact inverse value
steps:
- 'Name the reference angle. First say what is asked: arcsin x is the angle in [−[[π|2]], [[π|2]]] whose sine is x, arccos x is the angle in [0, π] whose cosine is x, and arctan x is the angle in (−[[π|2]], [[π|2]]) whose tangent is x. Then cover the minus sign and find the special angle r, from 0 to [[π|2]], in that function''s row.'
- Read the sign of the input.
- 'Pick the side the range allows: Quadrant I or its edge for a zero or positive input; Quadrant IV for a negative input to arcsin or arctan, or straight down for arcsin(−1); Quadrant II for a negative input to arccos, or the left end for arccos(−1).'
- 'Write the angle: r for a zero or positive input, −r for a negative input to arcsin or arctan, π − r for a negative input to arccos. The axis cases come out of the same formulas: −[[π|2]] for arcsin(−1), π for arccos(−1).'
- 'Check: evaluate the trig function of your answer and see the input come back with its sign, then confirm the answer is inside the range.'
flow:
- ask: Is it arcsin or arccos, with an input below −1 or above 1?
  "yes": 'Stop: there is no answer, because a sine or cosine is never past 1 in size.'
  "no": Go on.
- ask: Does the input have a root in the bottom, such as −[[1|√{2}]]?
  "yes": 'Rationalize first: [[1|√{2}]] = [[√{2}|2]]. Then go on.'
  "no": Go on.
- ask: With the minus sign covered, is the input a special value of this function? For sine or cosine those are 0, [[1|2]], [[√{2}|2]], [[√{3}|2]] and 1. For tangent they are 0, [[√{3}|3]], 1 and √{3}.
  "yes": Its special angle from 0 to [[π|2]] is the reference angle r. Go on.
  "no": No special angle fits, so this method gives no exact answer.
- ask: Is the input negative?
  "yes": Go on to the last question.
  "no": The answer is r.
- ask: Is the function arccos?
  "yes": 'The answer is π − r: in Quadrant II, or at the left end, π, when the input is −1.'
  "no": 'It is arcsin or arctan, so the answer is −r: in Quadrant IV, or straight down, −[[π|2]], for arcsin(−1).'
```

## Going further

```quarry-parts
- title: The inverse sine of a negative input
  plain: 'The inverse sine answers only on the right half of the circle, from straight down (−[[π|2]]) to straight up ([[π|2]]). Sine is the height of the point. A negative input asks for a point below the x-axis, and the part of the right half below the x-axis is Quadrant IV together with its lowest point, straight down, which answers −1. To get there without leaving the range, you turn clockwise, so the answer is a negative angle: minus the reference angle.'
  facts:
  - 'Range: [−[[π|2]], [[π|2]]], the right half: Quadrants IV and I, with straight down and straight up as its ends'
  - 'Input 0 or positive: the answer is r, in Quadrant I or on its edge'
  - 'Input negative: the answer is −r, in Quadrant IV, or straight down at −[[π|2]] when the input is −1'
  - 'In symbols: arcsin(−x) = −arcsin x'
  visual:
    kind: unit_circle
    params:
      deg: -30
      coords: true
      label: −π/6
    caption: Turning [[π|6]] clockwise lands at ([[√{3}|2]], −[[1|2]]), whose height is −[[1|2]].
  example:
    title: arcsin(−[[1|2]])
    q: 'Find arcsin(−[[1|2]]). In plain words: find the angle in [−[[π|2]], [[π|2]]] whose sine is −[[1|2]].'
    steps:
    - do: 'Reference angle: which angle from 0 to [[π|2]] has sine [[1|2]]? It is [[π|6]].'
      because: The point at [[π|6]] is ([[√{3}|2]], [[1|2]]), and the sine is its height, [[1|2]]. So r = [[π|6]].
    - do: 'Sign: −[[1|2]] is negative.'
      because: A negative sine means a point below the x-axis.
    - do: 'Quadrant: IV.'
      because: The range covers Quadrants IV and I, and only Quadrant IV is below the x-axis.
    - do: 'Angle: −[[π|6]].'
      because: Turning r = [[π|6]] clockwise reaches Quadrant IV, and a clockwise turn is written with a minus sign.
    a: arcsin(−[[1|2]]) = −[[π|6]]
    check: The point at −[[π|6]] is ([[√{3}|2]], −[[1|2]]), so sin(−[[π|6]]) = −[[1|2]], the input. And −[[π|6]], which is −30°, lies between −[[π|2]] and [[π|2]].
    visual:
      kind: fntable
      params:
        in: θ
        out: sin θ
        x:
        - "0"
        - π/6
        - π/4
        - π/3
        - π/2
        "y":
        - "0"
        - "1/2"
        - √2/2
        - √3/2
        - "1"
        solve: "1/2"
      caption: 'Reference angle on the special-angle table: find [[1|2]] in the sine row and follow the arrow up to [[π|6]].'
    id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/parts/the-inverse-sine-of-a-negative-input/example
  counter:
  - wrong: arcsin(−[[1|2]]) = [[7π|6]], because sin [[7π|6]] = −[[1|2]].
    why: The sine is right, but [[7π|6]] is in Quadrant III, on the left half of the circle. The inverse sine never answers outside [−[[π|2]], [[π|2]]].
    right: '−[[π|6]]: the same sine, and inside the range.'
  tips:
  - For a negative input, an arcsin answer always starts with a minus sign and is never below −[[π|2]].
- title: The inverse cosine of a negative input
  plain: 'The inverse cosine answers only on the top half of the circle, from the right end (0) over to the left end (π). Cosine is how far right or left the point is. A negative input asks for a point left of the y-axis, and the part of the top half on the left is Quadrant II together with the left end, which answers −1. So the answer goes past [[π|2]]: turn all the way to π, then come back by the reference angle. It is never a negative angle.'
  facts:
  - 'Range: [0, π], the top half: Quadrants I and II, with 0 and π as its ends'
  - 'Input 0 or positive: the answer is r, in Quadrant I or on its edge (r = [[π|2]] when the input is 0)'
  - 'Input negative: the answer is π − r, in Quadrant II, or π itself when the input is −1'
  - 'In symbols: arccos(−x) = π − arccos x'
  visual:
    kind: unit_circle
    params:
      deg: 150
      coords: true
      label: "5π/6"
    caption: 'At [[5π|6]] the point is (−[[√{3}|2]], [[1|2]]): left of the y-axis, still on the top half.'
  example:
    title: arccos(−[[√{3}|2]])
    q: 'Find arccos(−[[√{3}|2]]). In plain words: find the angle in [0, π] whose cosine is −[[√{3}|2]].'
    steps:
    - do: 'Reference angle: which angle from 0 to [[π|2]] has cosine [[√{3}|2]]? It is [[π|6]].'
      because: 'The point at [[π|6]] is ([[√{3}|2]], [[1|2]]), and the cosine is its x-coordinate, [[√{3}|2]]. It is not [[π|3]]: sin [[π|3]] is [[√{3}|2]], but cos [[π|3]] is [[1|2]].'
    - do: 'Sign: −[[√{3}|2]] is negative.'
      because: A negative cosine means a point left of the y-axis.
    - do: 'Quadrant: II.'
      because: The range covers Quadrants I and II, and only Quadrant II is left of the y-axis.
    - do: 'Angle: π − [[π|6]] = [[6π|6]] − [[π|6]] = [[5π|6]].'
      because: 'The Quadrant II angle with reference angle r stops r short of a half turn. Writing π as [[6π|6]] gives a common bottom, so the tops subtract: 6π − π = 5π.'
    a: arccos(−[[√{3}|2]]) = [[5π|6]]
    check: 'The point at [[5π|6]] is the point at [[π|6]] mirrored across the y-axis: (−[[√{3}|2]], [[1|2]]). So cos [[5π|6]] = −[[√{3}|2]], the input. And [[5π|6]], which is 150°, lies between 0 and π.'
    visual:
      kind: fntable
      params:
        in: θ
        out: cos θ
        x:
        - "0"
        - π/6
        - π/4
        - π/3
        - π/2
        "y":
        - "1"
        - √3/2
        - √2/2
        - "1/2"
        - "0"
        solve: √3/2
      caption: 'Reference angle on the special-angle table: [[√{3}|2]] in the cosine row sits under [[π|6]].'
    id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/parts/the-inverse-cosine-of-a-negative-input/example
  counter:
  - wrong: arccos(−[[√{3}|2]]) = [[7π|6]], because cos [[7π|6]] = −[[√{3}|2]].
    why: 'The cosine is right, but [[7π|6]] is more than π: the turn has gone below the x-axis, outside the range [0, π].'
    right: '[[5π|6]], the Quadrant II angle with the same cosine.'
  tips:
  - An arccos answer is never negative. For a negative input it always lies between [[π|2]] and π.
- title: The inverse tangent of a negative input
  plain: 'The inverse tangent answers on the right half of the circle, like the inverse sine, but the very top and bottom are left out, because tangent does not exist straight up or straight down. Tangent is the height divided by the left-right distance, and on the right half that distance is positive. So a negative tangent needs a negative height, which means Quadrant IV. The answer is a negative angle: minus the reference angle.'
  facts:
  - 'Range: (−[[π|2]], [[π|2]]), the right half without its two ends, Quadrants IV and I'
  - Every number is allowed as an input
  - 'Input 0 or positive: the answer is r, in Quadrant I or on its edge'
  - 'Input negative: the answer is −r, in Quadrant IV'
  - 'In symbols: arctan(−x) = −arctan x'
  visual:
    kind: unit_circle
    params:
      deg: -45
      coords: true
      label: −π/4
    caption: 'At −[[π|4]] the point is ([[√{2}|2]], −[[√{2}|2]]): height divided by x is −1.'
  example:
    title: arctan(−1)
    q: 'Find arctan(−1). In plain words: find the angle strictly between −[[π|2]] and [[π|2]] whose tangent is −1.'
    steps:
    - do: 'Reference angle: which angle from 0 to [[π|2]] has tangent 1? It is [[π|4]].'
      because: At [[π|4]] the point is ([[√{2}|2]], [[√{2}|2]]). Tangent is y ÷ x, and a number divided by itself is 1. So r = [[π|4]].
    - do: 'Sign: −1 is negative.'
      because: On the right half, a negative tangent means a negative height.
    - do: 'Quadrant: IV.'
      because: The range covers Quadrants I and IV. Tangent is positive in Quadrant I and negative in Quadrant IV.
    - do: 'Angle: −[[π|4]].'
      because: Turning r = [[π|4]] clockwise reaches Quadrant IV inside the range, and a clockwise turn is a negative angle.
    a: arctan(−1) = −[[π|4]]
    check: At −[[π|4]] the point is ([[√{2}|2]], −[[√{2}|2]]). Tangent = y ÷ x = −[[√{2}|2]] ÷ [[√{2}|2]] = −1, the input. And −[[π|4]], which is −45°, lies strictly between −[[π|2]] and [[π|2]].
    visual:
      kind: fntable
      params:
        in: θ
        out: tan θ
        x:
        - "0"
        - π/6
        - π/4
        - π/3
        - π/2
        "y":
        - "0"
        - √3/3
        - "1"
        - √3
        - undefined
        solve: "1"
      caption: 'Reference angle on the special-angle table: 1 in the tangent row sits under [[π|4]]. Tangent has no value at [[π|2]].'
    id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/parts/the-inverse-tangent-of-a-negative-input/example
  counter:
  - wrong: arctan(−1) = [[3π|4]], because tan [[3π|4]] = −1.
    why: Tangent is negative in Quadrant II too, but [[3π|4]] is past [[π|2]], outside the range (−[[π|2]], [[π|2]]).
    right: '−[[π|4]]: the same tangent, and inside the range.'
  tips:
  - 'arctan follows the same sign rule as arcsin. The difference: arctan never equals −[[π|2]] or [[π|2]], because tangent does not exist there.'
```

## Common mistakes

```quarry-counter
- wrong: 'Using the cosine move for sine: arcsin(−[[√{3}|2]]) = π − [[π|3]] = [[2π|3]].'
  why: 'Mirroring across the y-axis keeps the height, so sin [[2π|3]] = +[[√{3}|2]]: the sign never changed. And [[2π|3]] is outside [−[[π|2]], [[π|2]]].'
  right: 'For a negative sine, turn clockwise: arcsin(−[[√{3}|2]]) = −[[π|3]], and sin(−[[π|3]]) = −[[√{3}|2]].'
- wrong: 'Using the sine move for cosine: arccos(−[[√{2}|2]]) = −[[π|4]].'
  why: Turning clockwise keeps the x-coordinate, so cos(−[[π|4]]) = +[[√{2}|2]], not −[[√{2}|2]]. And an arccos answer is never negative, since its range is [0, π].
  right: 'For a negative cosine, take the angle away from π: π − [[π|4]] = [[3π|4]], and cos [[3π|4]] = −[[√{2}|2]].'
- wrong: 'Reading the wrong row: arccos([[1|2]]) = [[π|6]].'
  why: It is sin [[π|6]] that equals [[1|2]]. cos [[π|6]] is [[√{3}|2]].
  right: cos [[π|3]] = [[1|2]], so arccos([[1|2]]) = [[π|3]]. Take the reference angle from the row of the function you are undoing.
- wrong: Running the four steps on arcsin(−0.3).
  why: "0.3 is not a special value: no special angle has sine 0.3, so the reference angle step has nothing exact to name."
  right: The answer exists, and the sign rule still says it is a negative angle between −[[π|2]] and 0. Finding its size needs a calculator, which a later lesson covers.
```

## Tips

- Memory device: **cosine on top, sine and tangent on the right.** Every arccos answer is on the top half of the circle, from 0 to π. Every arcsin and arctan answer is on the right half, from −[[π|2]] to [[π|2]].
- Memory device for a negative input: **sine and tangent turn clockwise, cosine turns past straight up.** arcsin and arctan give −r. arccos gives π − r, which is more than [[π|2]].
- No inverse ever answers in Quadrant III, because none of the three ranges reaches it. An answer such as [[7π|6]] or [[5π|4]] is always wrong.
- Check every answer twice: take the sine, cosine or tangent of your angle and see the input come back with its sign, then confirm the angle is inside the range. An answer that passes only the first check is the most common slip.
- On paper, write the four steps as one line, for example: r = [[π|4]], negative, arccos, Quadrant II, π − [[π|4]] = [[3π|4]]. Each decision is visible, so a slip is quick to spot.
- If the input has a root in the bottom, such as −[[1|√{3}]], rationalize it first so it matches a value in the special-angle table: [[1|√{3}]] = [[√{3}|3]].

## Reminders

```quarry-remind
- skill: Sine, cosine and the unit circle
  text: 'The point at angle θ on the unit circle is (cos θ, sin θ): cosine is the x-coordinate and sine is the height. At [[π|3]] the point is ([[1|2]], [[√{3}|2]]), so cos [[π|3]] = [[1|2]] and sin [[π|3]] = [[√{3}|2]].'
- skill: Tangent from the point
  text: Tangent is the height divided by the x-coordinate, y ÷ x. At [[π|4]] the point is ([[√{2}|2]], [[√{2}|2]]), so tan [[π|4]] = 1.
- skill: Negative angles
  text: 'A negative angle turns clockwise from the positive x-axis: −[[π|6]] is a 30° clockwise turn and ends in Quadrant IV.'
- skill: Signs by quadrant
  text: In Quadrant II, x < 0 and y > 0, so cosine is negative and sine is positive. In Quadrant IV, x > 0 and y < 0, so sine and tangent are negative and cosine is positive.
- skill: The three ranges
  text: 'arcsin: [−[[π|2]], [[π|2]]]. arccos: [0, π]. arctan: (−[[π|2]], [[π|2]]). A square bracket includes its end, and a round one leaves it out.'
- skill: Allowed inputs
  text: arcsin and arccos accept only inputs from −1 to 1, because a sine or cosine is a coordinate on a circle of radius 1. So arcsin(2) has no answer, while arctan accepts every number.
- skill: Inverse notation
  text: sin⁻¹ x, cos⁻¹ x and tan⁻¹ x mean arcsin x, arccos x and arctan x. For example cos⁻¹(1) = 0, the angle whose cosine is 1. The −1 is not a power.
- skill: Subtracting from π
  text: 'Write π with the bottom you need, then subtract the tops: π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]].'
- skill: Adding fractions
  text: 'Fractions add when their bottoms match: [[1|3]] + [[1|6]] = [[2|6]] + [[1|6]] = [[3|6]] = [[1|2]].'
- skill: Subtracting a negative
  text: 'Subtracting a negative adds its positive: 5 − (−2) = 5 + 2 = 7.'
- skill: Dividing fractions
  text: 'Dividing by a fraction means multiplying by its flip: [[1|2]] ÷ [[√{3}|2]] = [[1|2]] · [[2|√{3}]] = [[1|√{3}]].'
- skill: Rationalizing
  text: 'To clear a root from the bottom, multiply the top and the bottom by that root: [[1|√{2}]] = [[√{2}|2]], because √{2} · √{2} = 2.'
- skill: Radians and degrees
  text: π radians is 180°, so [[π|6]] = 30°, [[π|4]] = 45° and [[3π|4]] = 135°.
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: a positive input'
  q: 'Find arccos([[√{3}|2]]). In plain words: find the angle in [0, π] whose cosine is [[√{3}|2]].'
  steps:
  - do: 'Reference angle: in the cosine row, cos [[π|6]] = [[√{3}|2]], so r = [[π|6]].'
    because: 'The point at [[π|6]] is ([[√{3}|2]], [[1|2]]), and cosine is the x-coordinate. Use the cosine row, not the sine row: sin [[π|3]] is also [[√{3}|2]], but that is a sine.'
  - do: 'Sign: positive.'
    because: There is no minus sign in front of [[√{3}|2]].
  - do: 'Quadrant: I.'
    because: Quadrant I is inside all three ranges, and both coordinates are positive there.
  - do: 'Angle: [[π|6]].'
    because: In Quadrant I the answer is the reference angle itself.
  a: arccos([[√{3}|2]]) = [[π|6]]
  check: cos [[π|6]] is the x-coordinate of ([[√{3}|2]], [[1|2]]), which is [[√{3}|2]], the input. And [[π|6]] lies in [0, π].
  visual:
    kind: fntable
    params:
      in: θ
      out: cos θ
      x:
      - "0"
      - π/6
      - π/4
      - π/3
      - π/2
      "y":
      - "1"
      - √3/2
      - √2/2
      - "1/2"
      - "0"
      solve: √3/2
    caption: Find [[√{3}|2]] in the cosine row. The arrow points up to its angle, [[π|6]].
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-1-a-positive-input
- title: 'rung 2: an input of zero'
  q: 'Find arcsin(0) and arccos(0). In plain words: find the angle in [−[[π|2]], [[π|2]]] whose sine is 0, then the angle in [0, π] whose cosine is 0.'
  steps:
  - do: 'arcsin(0), reference angle: the angle from 0 to [[π|2]] with sine 0 is 0.'
    because: At angle 0 the point is (1, 0), and its height is 0.
  - do: 'arcsin(0), sign and angle: zero is not negative, so the answer is r = 0.'
    because: Only a negative input moves the answer out of Quadrant I and its edges.
  - do: 'arccos(0), reference angle: the angle from 0 to [[π|2]] with cosine 0 is [[π|2]].'
    because: At [[π|2]] the point is (0, 1), straight up, and its x-coordinate is 0.
  - do: 'arccos(0), sign and angle: zero is not negative, so the answer is r = [[π|2]].'
    because: 'The same rule: no minus sign, so no move away from the reference angle.'
  a: |-
    arcsin(0) = 0
    arccos(0) = [[π|2]]
  check: 'sin 0 = 0, and 0 is in [−[[π|2]], [[π|2]]]. cos [[π|2]] = 0, and [[π|2]] is in [0, π]. The gotcha: arccos(0) is not 0, because cos 0 = 1.'
  visual:
    kind: unit_circle
    params:
      deg: 90
      coords: true
      label: π/2
    caption: Straight up, the point (0, 1) has cosine 0, so arccos(0) = [[π|2]].
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-2-an-input-of-zero
- title: 'rung 3: a negative input for the inverse tangent'
  q: 'Find arctan(−[[√{3}|3]]). In plain words: find the angle strictly between −[[π|2]] and [[π|2]] whose tangent is −[[√{3}|3]].'
  steps:
  - do: 'Reference angle: the angle from 0 to [[π|2]] with tangent [[√{3}|3]] is [[π|6]].'
    because: At [[π|6]] the point is ([[√{3}|2]], [[1|2]]). Tangent is y ÷ x = [[1|2]] ÷ [[√{3}|2]] = [[1|2]] · [[2|√{3}]] = [[1|√{3}]], and multiplying top and bottom by √{3} gives [[√{3}|3]].
  - do: 'Sign: negative.'
    because: The input has a minus sign in front.
  - do: 'Quadrant: IV.'
    because: arctan answers on the right half, Quadrants I and IV, and tangent is negative only in Quadrant IV of those two.
  - do: 'Angle: −[[π|6]].'
    because: A clockwise turn of r reaches Quadrant IV inside the range, and clockwise is negative.
  a: arctan(−[[√{3}|3]]) = −[[π|6]]
  check: At −[[π|6]] the point is ([[√{3}|2]], −[[1|2]]). Tangent = −[[1|2]] ÷ [[√{3}|2]] = −[[1|√{3}]] = −[[√{3}|3]], the input. And −[[π|6]] lies strictly between −[[π|2]] and [[π|2]].
  visual:
    kind: unit_circle
    params:
      deg: -30
      coords: true
      label: −π/6
    caption: At −[[π|6]] the height is negative and x is positive, so the tangent is negative.
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-3-a-negative-input-for-the-inverse-tangent
- title: 'rung 4: answers at the ends of the range'
  q: 'Find arcsin(−1) and arccos(−1). In plain words: find the angle in [−[[π|2]], [[π|2]]] whose sine is −1, then the angle in [0, π] whose cosine is −1.'
  steps:
  - do: 'arcsin(−1), reference angle: the angle from 0 to [[π|2]] with sine 1 is [[π|2]].'
    because: At [[π|2]] the point is (0, 1), straight up, with height 1.
  - do: 'arcsin(−1), sign and angle: negative, so the answer is −r = −[[π|2]].'
    because: For arcsin a negative input means a clockwise turn. Turning [[π|2]] clockwise points straight down, the bottom end of the range.
  - do: 'arccos(−1), reference angle: the angle from 0 to [[π|2]] with cosine 1 is 0.'
    because: At 0 the point is (1, 0), with x-coordinate 1.
  - do: 'arccos(−1), sign and angle: negative, so the answer is π − r = π − 0 = π.'
    because: 'For arccos a negative input means mirroring across the y-axis: (1, 0) mirrors to (−1, 0), which sits at a half turn, π.'
  a: |-
    arcsin(−1) = −[[π|2]]
    arccos(−1) = π
  check: 'At −[[π|2]] the point is (0, −1), so sin(−[[π|2]]) = −1, and −[[π|2]] is the bottom end of [−[[π|2]], [[π|2]]], included because of the square bracket. At π the point is (−1, 0), so cos π = −1, and π is the top end of [0, π], also included. The gotcha: these answers sit on an axis, not inside a quadrant, and the four steps still work.'
  visuals:
  - kind: unit_circle
    params:
      deg: -90
      coords: true
      label: −π/2
    caption: 'Straight down: height −1.'
  - kind: unit_circle
    params:
      deg: 180
      coords: true
      label: π
    caption: 'The left end: x-coordinate −1.'
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-4-answers-at-the-ends-of-the-range
- title: 'rung 5: an input that is not allowed'
  q: 'Find arccos(−√{3}), if it exists. In plain words: is there an angle in [0, π] whose cosine is −√{3}?'
  steps:
  - do: 'Size of the input: √{3} is about 1.73, so −√{3} is about −1.73.'
    because: "1.7 × 1.7 = 2.89 and 1.8 × 1.8 = 3.24, so the number that squares to 3 sits between 1.7 and 1.8."
  - do: 'Allowed inputs: arccos accepts only numbers from −1 to 1.'
    because: Cosine is the x-coordinate of a point on a circle of radius 1, so it is never below −1. About −1.73 is below −1.
  - do: 'Stop: arccos(−√{3}) does not exist.'
    because: 'No angle has cosine −√{3}, so the reference angle step has nothing to find: no special angle has cosine √{3}.'
  - do: 'Name the trap: √{3} belongs to the tangent row, since tan [[π|3]] = √{3}. So arctan(−√{3}) = −[[π|3]] does exist.'
    because: arctan accepts every number and arccos does not. Borrowing a value from the wrong row is how arccos(−√{3}) gets a fake answer.
  a: 'arccos(−√{3}) does not exist (it is undefined): no angle has a cosine below −1.'
  check: 'Try the tempting answers: cos [[2π|3]] = −[[1|2]], and cos [[5π|6]] = −[[√{3}|2]], which is about −0.87. Neither is −√{3}. No angle can do better, because the leftmost point of the unit circle, (−1, 0), has the smallest cosine, −1.'
  visual:
    kind: graph
    params:
      fn: cos
      xr:
      - 0
      - 6.2832
      yr:
      - -2
      - 2
      marks:
      - range
      points:
      - - 3.1416
        - -1
        - 'lowest: −1'
    caption: Every cosine lies in the shaded band from −1 to 1. The input −√{3}, about −1.73, is below the band.
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-5-an-input-that-is-not-allowed
- title: 'rung 6: inverse notation and an input in disguise'
  q: 'Find cos⁻¹(−[[1|√{2}]]). In plain words: the input is −[[1|√{2}]]. Find the angle in [0, π] whose cosine is that number.'
  steps:
  - do: 'Notation: cos⁻¹ means arccos.'
    because: The −1 written up high means the inverse function, as with sin⁻¹. It does not mean 1 divided by cosine.
  - do: 'Clear the root from the bottom: [[1|√{2}]] = [[1 · √{2}|√{2} · √{2}]] = [[√{2}|2]].'
    because: Multiplying the top and the bottom by the same number leaves a fraction's value unchanged, and √{2} · √{2} = 2. The input is −[[√{2}|2]], a special value in disguise.
  - do: 'Reference angle: cos [[π|4]] = [[√{2}|2]], so r = [[π|4]].'
    because: The point at [[π|4]] is ([[√{2}|2]], [[√{2}|2]]).
  - do: 'Sign and quadrant: negative, so Quadrant II.'
    because: arccos answers on the top half, and a negative cosine puts the point on its left part, Quadrant II.
  - do: 'Angle: π − [[π|4]] = [[4π|4]] − [[π|4]] = [[3π|4]].'
    because: The Quadrant II angle with reference angle r is π − r, and π = [[4π|4]] gives a common bottom.
  a: cos⁻¹(−[[1|√{2}]]) = [[3π|4]]
  check: The point at [[3π|4]] is (−[[√{2}|2]], [[√{2}|2]]), so cos [[3π|4]] = −[[√{2}|2]], which equals −[[1|√{2}]], the input. In degrees [[3π|4]] is 135°, between 0° and 180°.
  visual:
    kind: note
    params:
      lines:
      - '[[1|√{2}]] = [[1 · √{2}|√{2} · √{2}]] = [[√{2}|2]]'
      - cos⁻¹(−[[1|√{2}]]) = cos⁻¹(−[[√{2}|2]])
      - = π − [[π|4]] = [[3π|4]]
    caption: Rationalize first, then read the special-angle table.
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-6-inverse-notation-and-an-input-in-disguise
- title: 'rung 7: the hardest kind, two inverses in one expression'
  q: 'Find the exact value of arccos(−[[1|2]]) − arcsin(−[[1|2]]). In plain words: find each angle on its own with the four steps, then subtract the second angle from the first.'
  steps:
  - do: 'arccos(−[[1|2]]), reference angle: cos [[π|3]] = [[1|2]], so r = [[π|3]].'
    because: The point at [[π|3]] is ([[1|2]], [[√{3}|2]]), and cosine is the x-coordinate.
  - do: 'arccos(−[[1|2]]), sign, quadrant and angle: negative, so Quadrant II, and π − [[π|3]] = [[3π|3]] − [[π|3]] = [[2π|3]].'
    because: arccos answers on the top half, and a negative cosine means its left part.
  - do: 'arcsin(−[[1|2]]), reference angle: sin [[π|6]] = [[1|2]], so r = [[π|6]].'
    because: The point at [[π|6]] is ([[√{3}|2]], [[1|2]]), and sine is the height. The two reference angles differ because they come from different rows.
  - do: 'arcsin(−[[1|2]]), sign, quadrant and angle: negative, so Quadrant IV, and the answer is −[[π|6]].'
    because: arcsin answers on the right half, and a negative height means its lower part, reached by a clockwise turn.
  - do: 'Subtract: [[2π|3]] − (−[[π|6]]) = [[2π|3]] + [[π|6]].'
    because: Subtracting a negative number adds its positive, the way 5 − (−2) = 7.
  - do: 'Add with a common bottom: [[2π|3]] = [[4π|6]], so [[4π|6]] + [[π|6]] = [[5π|6]].'
    because: Fractions add only when their bottoms match. Multiplying the top and bottom of [[2π|3]] by 2 turns thirds into sixths.
  a: arccos(−[[1|2]]) − arcsin(−[[1|2]]) = [[5π|6]]
  check: 'Each angle: the point at [[2π|3]] is (−[[1|2]], [[√{3}|2]]), so cos [[2π|3]] = −[[1|2]]. The point at −[[π|6]] is ([[√{3}|2]], −[[1|2]]), so sin(−[[π|6]]) = −[[1|2]]. The arithmetic in degrees: 120° − (−30°) = 150°, and [[5π|6]] is 150° because [[π|6]] is 30°.'
  visuals:
  - kind: unit_circle
    params:
      deg: 120
      coords: true
      label: "2π/3"
    caption: 'arccos(−[[1|2]]): left of the y-axis on the top half.'
  - kind: unit_circle
    params:
      deg: -30
      coords: true
      label: −π/6
    caption: 'arcsin(−[[1|2]]): below the x-axis on the right half.'
  id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/ladder/rung-7-the-hardest-kind-two-inverses-in-one-expression
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/flash/like-a-taxi-address-an-exact
  q: Like a taxi address, an exact inverse value has two parts. What are they?
  a: |-
    How far: the reference angle r, the angle from 0 to [[π|2]] whose sine, cosine or tangent equals the input with its minus sign covered.
    Which side: the quadrant, picked by the sign of the input, but only inside that function's range; the inputs 0, 1 and −1 (for arctan, only 0) land on an axis instead.
- id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/flash/for-arcsin-or-arctan-where-does
  q: For arcsin or arctan, where does a negative input land, and what angle do you write?
  a: |-
    Below the x-axis, in Quadrant IV or on its edge, because their range is the right half of the circle.
    Write −r. For example, arctan(−√{3}) = −[[π|3]], since tan [[π|3]] = √{3}.
- id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/flash/for-arccos-where-does-a-negative
  q: For arccos, where does a negative input land, and what angle do you write?
  a: |-
    Left of the y-axis, in Quadrant II or on its edge, because its range is the top half of the circle.
    Write π − r. For example, arccos(−[[1|2]]) = π − [[π|3]] = [[2π|3]], since cos [[π|3]] = [[1|2]].
- id: trigonometry/inverse-trigonometric-functions/exact-values-by-the-sign-and-the-quadrant/flash/why-is-11-6-the-wrong-answer
  q: Why is [[11π|6]] the wrong answer for arcsin(−[[1|2]])?
  a: |-
    It names the right point, but it is outside the arcsin range, −[[π|2]] to [[π|2]], so it is not the principal value.
    Name the same point by turning clockwise: −[[π|6]].
```
