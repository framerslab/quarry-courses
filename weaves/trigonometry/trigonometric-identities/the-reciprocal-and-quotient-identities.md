---
id: "9af67990-de85-573d-86f2-566fba098e8b"
slug: the-reciprocal-and-quotient-identities
title: The reciprocal and quotient identities
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The reciprocal and quotient identities

## In plain words

Every trig function can be built from two: sine and cosine. Picture an arcade sign that says 4 tokens for 1 dollar. A second sign could say 1 token costs [[1|4]] of a dollar. Both signs give the same deal; the second is the first turned upside down. Turning a fraction upside down gives its **reciprocal**. Cosecant is sine turned upside down, secant is cosine turned upside down, and cotangent is tangent turned upside down. Tangent is a **quotient**, the result of a division: sine divided by cosine. Each of these facts, written as an equation, is a reciprocal identity or a quotient identity. One catch: whatever sits in the bottom of a fraction must not be 0.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 40
caption: 'Whatever the angle (called θ in the picture), the point''s x leg is the cosine and its y leg is the sine: secant flips the x leg, cosecant flips the y leg, tangent is y over x, and cotangent is x over y.'
```

![The unit circle with the point P at 40° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/the-reciprocal-and-quotient-identities-picture-1.svg)

## Why it works

On the unit circle all six trig functions are read from one point (x, y) at angle t: cos t = x, sin t = y, tan t = [[y|x]], csc t = [[1|y]], sec t = [[1|x]] and cot t = [[x|y]]. Write cos t in place of x and sin t in place of y, and the identities in the rule appear. Also [[x|y]] is [[y|x]] turned upside down, so cot t = [[1|tan t]]. Each new function is undefined where its bottom is 0, because dividing by 0 has no answer.

## The rule

Reciprocal identities: csc t = [[1|sin t]], sec t = [[1|cos t]], cot t = [[1|tan t]]; flipped back, sin t = [[1|csc t]], cos t = [[1|sec t]], tan t = [[1|cot t]].
Quotient identities: tan t = [[sin t|cos t]] and cot t = [[cos t|sin t]].
Each holds at every angle where both sides are defined. tan t and sec t are undefined (have no value) where cos t = 0: t = [[π|2]] + kπ, which is 90° + k · 180°. csc t and cot t are undefined where sin t = 0: t = kπ, which is k · 180°. Here k is any integer: …, −2, −1, 0, 1, 2, …

## How to do it

1. Say what the question asks: which angle goes in, and which function's value must come out.
2. Pick the identity: a flip of sine, cosine or tangent is a reciprocal identity; sine and cosine divided one by the other is a quotient identity.
3. Write the function as a fraction in sin t and cos t: csc t = [[1|sin t]], sec t = [[1|cos t]], tan t = [[sin t|cos t]], cot t = [[cos t|sin t]].
4. Look at the bottom. If it is 0 at your angle, the function is undefined there, and you are done.
5. Otherwise put in the numbers from the point (cos t, sin t) and divide: multiply by the flip, cancel, and rationalize any square root left in the bottom.
6. Check: multiply the answer by its partner at the same angle (sin with csc, cos with sec, tan with cot). The product must be 1. An answer of 0 is the one exception: its partner is undefined there, so check instead that the top of your fraction is 0 and the bottom is not.

## Table

```quarry-table
head:
- Identity
- Bottom
- The right side has no value when
- Those angles in degrees
- Those angles in radians
rows:
- - csc t = [[1|sin t]]
  - sin t
  - sin t = 0
  - …, −180°, 0°, 180°, 360°, …
  - 'kπ: …, −π, 0, π, 2π, …'
- - sec t = [[1|cos t]]
  - cos t
  - cos t = 0
  - …, −90°, 90°, 270°, 450°, …
  - '[[π|2]] + kπ: …, −[[π|2]], [[π|2]], [[3π|2]], …'
- - tan t = [[sin t|cos t]]
  - cos t
  - cos t = 0
  - …, −90°, 90°, 270°, 450°, …
  - '[[π|2]] + kπ: …, −[[π|2]], [[π|2]], [[3π|2]], …'
- - cot t = [[cos t|sin t]]
  - sin t
  - sin t = 0
  - …, −180°, 0°, 180°, 360°, …
  - 'kπ: …, −π, 0, π, 2π, …'
- - cot t = [[1|tan t]]
  - tan t
  - tan t = 0, or tan t has no value
  - 'every multiple of 90°: …, 0°, 90°, 180°, 270°, …'
  - '[[kπ|2]]: …, 0, [[π|2]], π, [[3π|2]], …'
```

## Worked example

```quarry-example
title: All four values at 150°
q: The point on the unit circle at 150° is (−[[√{3}|2]], [[1|2]]). Find tan 150°, csc 150°, sec 150° and cot 150° exactly.
steps:
- do: 'Say what it asks: the input is the angle 150°, and four outputs are wanted, the values of tan, csc, sec and cot there.'
  because: Naming the input and the outputs first tells you which identities to reach for.
- do: 'Read the point: cos 150° = −[[√{3}|2]] and sin 150° = [[1|2]]. Neither is 0.'
  because: The point at angle t is (cos t, sin t). With no 0 in either possible bottom, all four values exist.
- do: tan 150° = [[sin 150°|cos 150°]] = [[1|2]] ÷ (−[[√{3}|2]]) = [[1|2]] × (−[[2|√{3}]]) = −[[2|2√{3}]] = −[[1|√{3}]].
  because: 'Quotient identity: tangent is sine over cosine. Dividing by a fraction is multiplying by its flip; a positive times a negative is negative; then the 2s cancel.'
- do: −[[1|√{3}]] = −[[1 · √{3}|√{3} · √{3}]] = −[[√{3}|3]], so tan 150° = −[[√{3}|3]].
  because: 'Rationalize: multiplying top and bottom by √{3} keeps the value and clears the root from the bottom, since √{3} · √{3} = 3.'
- do: csc 150° = [[1|sin 150°]] = 1 ÷ [[1|2]] = 1 × 2 = 2.
  because: 'Reciprocal identity: cosecant is the flip of sine, and the flip of [[1|2]] is 2.'
- do: sec 150° = [[1|cos 150°]] = 1 ÷ (−[[√{3}|2]]) = −[[2|√{3}]] = −[[2√{3}|3]].
  because: 'Reciprocal identity: secant is the flip of cosine. The flip of −[[√{3}|2]] is −[[2|√{3}]], and multiplying top and bottom by √{3} rationalizes it.'
- do: cot 150° = [[cos 150°|sin 150°]] = (−[[√{3}|2]]) ÷ [[1|2]] = (−[[√{3}|2]]) × 2 = −√{3}.
  because: 'Quotient identity: cotangent is cosine over sine. Multiply by the flip of [[1|2]], which is 2, and the 2s cancel.'
a: |-
  tan 150° = −[[√{3}|3]]
  csc 150° = 2
  sec 150° = −[[2√{3}|3]]
  cot 150° = −√{3}
check: Each value times its partner must be 1. sin 150° · csc 150° = [[1|2]] · 2 = 1. cos 150° · sec 150° = (−[[√{3}|2]]) · (−[[2|√{3}]]) = [[2√{3}|2√{3}]] = 1. tan 150° · cot 150° = (−[[√{3}|3]]) · (−√{3}) = [[3|3]] = 1. All three products are 1.
visual:
  kind: unit_circle
  params:
    deg: 150
  caption: 'At 150° the point sits up and to the left: its cosine is negative and its sine positive, so tangent, secant and cotangent come out negative while cosecant is positive.'
id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/example
```

## The trap

Matching by first letter. Secant starts with s like sine, so it is tempting to write sec t = [[1|sin t]]. It is the other way round: secant is the flip of cosine, and cosecant is the flip of sine. Use the memory device **each pair has one co** (sine with cosecant, cosine with secant, tangent with cotangent), then test with a number: sec 0° must be [[1|cos 0°]] = 1, while [[1|sin 0°]] = [[1|0]] has no value.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Stand at the point on the unit circle. Its x, how far it sits right of center (negative means left), is cos t. Its y, how far it sits above center (negative means below), is sin t. Secant is 1 over the x, cosecant is 1 over the y, tangent is the y over the x, and cotangent is the x over the y. When the point is straight up, at 90°, its x is 0, so the two functions with x in the bottom, tangent and secant, are undefined there.
  visual:
    kind: unit_circle
    params:
      deg: 90
    caption: 'At 90° the point is (0, 1): its x is 0, so tangent and secant, which divide by x, are undefined here.'
- label: As a story
  text: 'A farm stand sells 3 pounds of apples for 1 dollar. The same price can be written as [[1|3]] dollar per pound. Same deal, fraction flipped: know one and you know the other. A reciprocal identity says exactly this about angles: know sin t and you know csc t, the same number flipped. Now imagine free apples, 0 dollars a pound, and ask how many pounds 1 dollar buys. No number answers that. In the same way, flipping 0 has no answer, which is why every flip breaks where the number being flipped is 0.'
- label: As a rule of thumb
  text: 'Two short rules carry the whole lesson. First, each pair has one co: sine goes with cosecant, cosine with secant, tangent with cotangent. Second, the bottom decides where it breaks: tangent and secant have cosine in the bottom, so they are undefined where cosine is 0 (90° and 270° in one turn, and every angle a multiple of 180° away from them); cosecant and cotangent have sine in the bottom, so they are undefined where sine is 0 (0° and 180° in one turn, and every angle a multiple of 180° away from them).'
  visual:
    kind: note
    params:
      lines:
      - sine and cosecant
      - cosine and secant
      - tangent and cotangent
      - one co in every pair
      - 'cos t in the bottom: tan t, sec t'
      - 'sin t in the bottom: csc t, cot t'
    caption: Each pair has the letters co exactly once, and the function in the bottom tells where each one breaks.
- label: Why it must be true
  text: 'On the unit circle, sin t is the point''s y, and csc t is defined as [[1|y]]. Multiply them: y · [[1|y]] = [[y|y]] = 1 whenever y is not 0. Two numbers whose product is 1 are reciprocals, so sine and cosecant are reciprocals. The same steps work for cos t = x and sec t = [[1|x]], and for tan t = [[y|x]] and cot t = [[x|y]], whose product is [[xy|xy]] = 1. And since y is sin t and x is cos t, tan t = [[y|x]] is the same as [[sin t|cos t]].'
- label: With numbers
  text: 'At 60° the point is ([[1|2]], [[√{3}|2]]). So sec 60° = 1 ÷ [[1|2]] = 2 and csc 60° = 1 ÷ [[√{3}|2]] = [[2|√{3}]] = [[2√{3}|3]]. Tangent is [[√{3}|2]] ÷ [[1|2]] = √{3}, and cotangent is [[1|2]] ÷ [[√{3}|2]] = [[1|√{3}]] = [[√{3}|3]]. Each pair multiplies to 1: [[1|2]] · 2 = 1 and √{3} · [[√{3}|3]] = [[3|3]] = 1.'
  visual:
    kind: explorer
    name: unit-circle
    params:
      deg: 60
    caption: 'Pick 60° in the explorer: it shows cos 60° = [[1|2]], sin 60° = [[√{3}|2]] and tan 60° = √{3}, the same tangent found here.'
```

## Ways to say and write it

```quarry-forms
words: Cosecant is one over sine. Secant is one over cosine. Cotangent is one over tangent. Tangent is sine over cosine, and cotangent is cosine over sine. Read csc t out loud as cosecant of t (koh-SEE-kant), sec t as secant of t (SEE-kant), and cot t as cotangent of t (koh-TAN-jent).
sentence: At every angle t where the bottom is not zero, the cosecant of t equals 1 divided by the sine of t, the secant of t equals 1 divided by the cosine of t, the cotangent of t equals 1 divided by the tangent of t, the tangent of t equals the sine of t divided by the cosine of t, and the cotangent of t equals the cosine of t divided by the sine of t.
math:
- csc t = [[1|sin t]], for sin t ≠ 0
- sec t = [[1|cos t]], for cos t ≠ 0
- cot t = [[1|tan t]], where tan t is defined and tan t ≠ 0
- tan t = [[sin t|cos t]], for cos t ≠ 0
- cot t = [[cos t|sin t]], for sin t ≠ 0
- sin t · csc t = 1, cos t · sec t = 1, tan t · cot t = 1
- 'Unit circle point (x, y): tan t = [[y|x]], csc t = [[1|y]], sec t = [[1|x]], cot t = [[x|y]]'
- 'Where tan t and sec t exist: {t | cos t ≠ 0}; where csc t and cot t exist: {t | sin t ≠ 0}'
- 'Graph words: tan t and sec t break apart where the graph of cos t crosses 0; csc t and cot t break apart where the graph of sin t crosses 0'
analogy: 'An arcade sign that says 4 tokens per dollar and one that says [[1|4]] dollar per token describe one deal, flipped: that is a reciprocal. A ramp''s steepness, its climb divided by its run, is a quotient, the way tangent is sine divided by cosine.'
visual:
  kind: note
  params:
    lines:
    - csc t = [[1|sin t]]
    - sec t = [[1|cos t]]
    - cot t = [[1|tan t]]
    - tan t = [[sin t|cos t]]
    - cot t = [[cos t|sin t]]
    - a bottom of 0 means undefined
  caption: The first three lines are the reciprocal identities and the next two are the quotient identities; each right side has no value where its bottom is 0, and [[1|tan t]] has none where tan t itself is undefined either.
```

## Strategy

```quarry-strategy
title: Finding csc, sec, tan or cot at one angle
steps:
- Name the input angle and the function whose value you want.
- Get the point (cos t, sin t) for that angle from the unit circle, or read it from the question.
- Rewrite the function in sine and cosine with its reciprocal identity or quotient identity.
- 'Check the bottom: if it is 0 at this angle, the function is undefined there, and you are done.'
- 'Otherwise divide: multiply by the flip of the bottom, cancel, and rationalize any square root left in the bottom.'
- 'Check: multiply the answer by its partner function at the same angle; the product must be 1. If the answer is 0, its partner is undefined there, so check instead that the top of your fraction is 0 and the bottom is not.'
flow:
- ask: Is the function tangent or secant?
  "yes": Its bottom is cos t. If cos t = 0 (at 90°, 270°, or any angle a multiple of 180° away from them), the function is undefined there. Otherwise go on to the division.
  "no": Go to the next question.
- ask: Is the function cosecant or cotangent?
  "yes": Its bottom is sin t. If sin t = 0 (at 0°, 180°, 360°, or any angle a multiple of 180° away from them), the function is undefined there. Otherwise go on to the division. For cotangent at a multiple of 90°, use [[cos t|sin t]], never [[1|tan t]].
  "no": 'It is sine or cosine: read it from the point; both are defined at every angle.'
- ask: Is the bottom a fraction?
  "yes": Multiply the top by the flip of the bottom.
  "no": Divide the top by the bottom as usual.
- ask: Is a square root left in the bottom?
  "yes": Rationalize. If the bottom is a number times one root, such as 2√{3}, multiply the top and the bottom by that root. If a root is added to or taken from another number, such as √{2} − 1, multiply the top and the bottom by the same two terms with the sign between them flipped, here √{2} + 1, since (√{2} − 1)(√{2} + 1) = 2 − 1 = 1.
  "no": Go to the check.
- ask: Is the answer 0?
  "yes": Its partner is undefined at this angle, so there is no product to check. Make sure the top of your fraction is 0 and the bottom is not, as in cot 90° = [[cos 90°|sin 90°]] = [[0|1]] = 0. Then the answer is right.
  "no": Go on to the partner check.
- ask: Does the answer times its partner equal 1?
  "yes": The answer is right.
  "no": Look for a fraction flipped the wrong way or a lost minus sign, and redo the division.
```

## Going further

```quarry-parts
- title: 'Cosecant: the flip of sine'
  plain: 'Sine is the height of the point on the unit circle. Cosecant is that height turned upside down: 1 divided by it. A height of [[1|2]] gives a cosecant of 2, and a height of [[1|3]] gives 3. Think of a cake cut so each slice is [[1|8]] of it: flip [[1|8]] and you learn the cake makes 8 slices. Because sine sits in the bottom, cosecant is undefined wherever the height is 0, where the point lies straight right or straight left of center, at 0°, 180° and 360°.'
  facts:
  - 'Formula: csc t = [[1|sin t]]; flipped back, sin t = [[1|csc t]]'
  - 'On the unit circle: csc t = [[1|y]], the flip of the point''s height'
  - 'Undefined where sin t = 0: t = kπ, that is …, −180°, 0°, 180°, 360°, …'
  - 'Sign: always the same as the sign of sin t'
  - 'Size: csc t <= −1 or csc t >= 1; it is never strictly between −1 and 1'
  visual:
    kind: graph
    params:
      fn: csc
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -1
      - 7
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      compare:
        fn: sin
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: 'Solid: cosecant; dashed: sine. Wherever sine crosses 0, at 0, π and 2π, the cosecant curve breaks apart, and where sine reaches 1 or −1, cosecant touches it.'
  example:
    title: Cosecant at 30° and at 180°
    q: The point at 30° on the unit circle is ([[√{3}|2]], [[1|2]]), and the point at 180° is (−1, 0). Find csc 30° and csc 180°.
    steps:
    - do: 'Say what it asks: two inputs, 30° and 180°; for each, find the output of cosecant, or show there is none.'
      because: Naming the inputs and the output first tells you to use csc t = [[1|sin t]] twice.
    - do: sin 30° = [[1|2]] and sin 180° = 0.
      because: Sine is the second coordinate of each point.
    - do: csc 30° = [[1|sin 30°]] = 1 ÷ [[1|2]] = 1 × 2 = 2.
      because: Reciprocal identity; dividing by a fraction is multiplying by its flip, and the flip of [[1|2]] is 2.
    - do: csc 180° = [[1|sin 180°]] = [[1|0]], so csc 180° is undefined.
      because: The bottom is 0, and no number times 0 gives 1, so dividing by 0 has no answer.
    a: |-
      csc 30° = 2
      csc 180° is undefined
    check: sin 30° · csc 30° = [[1|2]] · 2 = 1, as partners must give. The point at 180° lies straight left with height 0, one of the angles in the table where cosecant is undefined.
    visual:
      kind: unit_circle
      params:
        deg: 30
      caption: At 30° the point's height is [[1|2]], so its flip, the cosecant, is 2.
    id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/parts/cosecant-the-flip-of-sine/example
  counter:
  - wrong: csc 0° = 0, because sin 0° = 0.
    why: Flipping 0 does not give 0. csc 0° = 1 ÷ sin 0° = 1 ÷ 0, and no number times 0 gives 1.
    right: csc 0° is undefined.
  tips:
  - 'Cosecant copies sine at the top and bottom of the circle: where sine is 1 (at 90°) cosecant is 1, and where sine is −1 (at 270°) cosecant is −1.'
- title: 'Secant: the flip of cosine'
  plain: 'Cosine is how far the point on the unit circle sits to the right of center; a negative cosine means it sits to the left. Secant is that number turned upside down: 1 divided by it. A cosine of [[1|2]] gives a secant of 2. Think of a car that covers [[1|2]] mile each minute: flipped, that is 2 minutes for each mile. Because cosine sits in the bottom, secant is undefined wherever the point is straight up or straight down from center, at 90° and 270°, where cosine is 0.'
  facts:
  - 'Formula: sec t = [[1|cos t]]; flipped back, cos t = [[1|sec t]]'
  - 'On the unit circle: sec t = [[1|x]], the flip of the point''s x'
  - 'Undefined where cos t = 0: t = [[π|2]] + kπ, that is …, −90°, 90°, 270°, 450°, …'
  - 'Sign: always the same as the sign of cos t'
  - 'Size: sec t <= −1 or sec t >= 1; it is never strictly between −1 and 1'
  visual:
    kind: graph
    params:
      fn: sec
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -1
      - 7
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      compare:
        fn: cos
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: 'Solid: secant; dashed: cosine. Each break in the secant curve sits where cosine crosses 0, at [[π|2]] and [[3π|2]].'
  example:
    title: Secant at 45°, and where secant breaks
    q: The point at 45° on the unit circle is ([[√{2}|2]], [[√{2}|2]]). Find sec 45°. Then find every angle t from 0° to 360° where sec t is undefined.
    steps:
    - do: 'Say what it asks: first an output, the secant at the input 45°; then every input from 0° to 360° that has no output.'
      because: 'Two jobs: evaluate at one angle, then hunt for the trouble spots.'
    - do: sec 45° = [[1|cos 45°]] = 1 ÷ [[√{2}|2]] = 1 × [[2|√{2}]] = [[2|√{2}]].
      because: Reciprocal identity; cos 45° is the first coordinate, [[√{2}|2]]; dividing by a fraction is multiplying by its flip.
    - do: '[[2|√{2}]] = [[2 · √{2}|√{2} · √{2}]] = [[2√{2}|2]] = √{2}.'
      because: 'Rationalize: multiply top and bottom by √{2}, since √{2} · √{2} = 2; then the 2s cancel.'
    - do: 'Set the bottom equal to 0: cos t = 0.'
      because: This finds the angles that would put 0 in the bottom of [[1|cos t]], so we can throw them out.
    - do: 'cos t is the point''s x, and x = 0 only where the point is straight up or straight down: t = 90° and t = 270°.'
      because: Going once around from 0° to 360°, the circle crosses the vertical axis at exactly these two places.
    - do: 'Plug them back in: cos 90° = 0 gives sec 90° = [[1|0]], and cos 270° = 0 gives sec 270° = [[1|0]]. Neither has a value.'
      because: Seeing the 0 in each bottom confirms these two angles are the trouble spots.
    a: |-
      sec 45° = √{2}
      sec t is undefined at t = 90° and t = 270°
    check: cos 45° · sec 45° = [[√{2}|2]] · √{2} = [[2|2]] = 1. In decimals, √{2} ≈ 1.414 and 1 ÷ 0.7071 ≈ 1.414 (both rounded).
    visual:
      kind: unit_circle
      params:
        deg: 45
      caption: At 45° the x leg is [[√{2}|2]], about 0.71, so its flip, the secant, is about 1.41 (rounded).
    id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/parts/secant-the-flip-of-cosine/example
  counter:
  - wrong: sec 60° = [[1|2]], the same as cos 60°.
    why: 'Secant is the flip of cosine, not a copy of it: 1 ÷ [[1|2]] = 2. A secant of [[1|2]] cannot happen anyway, since a secant is never strictly between −1 and 1.'
    right: sec 60° = 2.
  tips:
  - 'Secant equals cosine only where cosine is 1 or −1: at 0°, at 180° and at the angles that land on those points after full turns. At every other angle where secant has a value, the flip pushes secant farther from 0 than cosine.'
- title: 'Tangent: sine divided by cosine'
  plain: 'Draw the line from the center of the unit circle out to the point. Tangent says how steep that line is: how far it climbs for each 1 it runs sideways. The climb is sine and the run is cosine, so tangent is sine divided by cosine. A ramp that climbs 1 foot over a 12 foot run has steepness [[1|12]]. When the line stands straight up or straight down, at 90° and 270°, the run is 0; a wall has no steepness number, so tangent is undefined there.'
  facts:
  - 'Formula: tan t = [[sin t|cos t]]'
  - 'On the unit circle: tan t = [[y|x]], the climb over the run'
  - 'Undefined where cos t = 0: t = [[π|2]] + kπ, that is …, −90°, 90°, 270°, 450°, …'
  - 'Equal to 0 where sin t = 0: t = kπ, that is …, −180°, 0°, 180°, 360°, …'
  - 'Sign: positive where sine and cosine share a sign, negative where their signs differ'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -1
      - 7
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      compare:
        fn: cos
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: 'Solid: tangent; dashed: cosine. Tangent shoots off and breaks exactly where cosine crosses 0, at [[π|2]] and [[3π|2]].'
  example:
    title: Tangent at 120°
    q: The point at 120° on the unit circle is (−[[1|2]], [[√{3}|2]]). Find tan 120°.
    steps:
    - do: 'Say what it asks: the input is 120°; find the output of tangent.'
      because: Tangent is a quotient, so both sine and cosine at 120° are needed.
    - do: cos 120° = −[[1|2]] and sin 120° = [[√{3}|2]].
      because: 'The point is (cos t, sin t): first coordinate cosine, second sine.'
    - do: tan 120° = [[sin 120°|cos 120°]] = [[√{3}|2]] ÷ (−[[1|2]]).
      because: Quotient identity. The bottom is −[[1|2]], not 0, so the value exists.
    - do: '[[√{3}|2]] ÷ (−[[1|2]]) = [[√{3}|2]] × (−2) = −√{3}.'
      because: Multiply by the flip of −[[1|2]], which is −2; a positive times a negative is negative; the 2s cancel.
    a: tan 120° = −√{3}
    check: 'Undo the division: tan 120° times cos 120° should give back sin 120°. (−√{3}) · (−[[1|2]]) = [[√{3}|2]], which is sin 120°.'
    visual:
      kind: unit_circle
      params:
        deg: 120
      caption: At 120° the line from the center climbs [[√{3}|2]] while running [[1|2]] to the left, so its steepness is negative.
    id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/parts/tangent-sine-divided-by-cosine/example
  counter:
  - wrong: tan 90° = [[sin 90°|cos 90°]] = [[1|0]] = 0.
    why: '[[1|0]] is not 0: no number times 0 gives 1, so it has no value. Only a 0 on top makes a fraction 0, as in [[0|1]] = 0.'
    right: tan 90° is undefined.
  tips:
  - 'Sign test: tangent is positive where the point''s two coordinates share a sign (upper right, lower left) and negative where they differ (upper left, lower right).'
- title: 'Cotangent: the flip of tangent, or cosine over sine'
  plain: 'Cotangent is tangent turned upside down: the run of the line from the center divided by its climb. Read the ramp the other way: 12 feet of run for each foot of climb is a cotangent of 12. On the unit circle that is cosine divided by sine. The two formulas agree at almost every angle, with one catch. At 90° the point is straight up: tangent is undefined there, yet cosine over sine is [[0|1]] = 0. So cot 90° = 0, and cosine over sine is the safe formula. Cotangent is undefined only where sine is 0, at 0°, 180° and 360°.'
  facts:
  - 'Formula: cot t = [[cos t|sin t]], and cot t = [[1|tan t]] wherever tan t is defined and not 0'
  - 'On the unit circle: cot t = [[x|y]], the run over the climb'
  - 'Undefined where sin t = 0: t = kπ, that is …, −180°, 0°, 180°, 360°, …'
  - 'Equal to 0 where cos t = 0: t = [[π|2]] + kπ, that is …, −90°, 90°, 270°, …'
  - 'Sign: the same as the sign of tan t, wherever both have a value'
  visual:
    kind: graph
    params:
      fn: cot
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -1
      - 7
      yr:
      - -4
      - 4
      marks:
      - asymptotes
      compare:
        fn: tan
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: 'Solid: cotangent; dashed: tangent. Where tangent crosses 0, cotangent breaks, and where tangent breaks, at [[π|2]], cotangent crosses 0.'
  example:
    title: Cotangent at 135° and at 90°
    q: The point at 135° on the unit circle is (−[[√{2}|2]], [[√{2}|2]]), and the point at 90° is (0, 1). Find cot 135° and cot 90°.
    steps:
    - do: 'Say what it asks: two inputs, 135° and 90°; for each, find the output of cotangent.'
      because: Naming the inputs first warns you that 90° is a multiple of 90°, where cosine over sine is the formula to use.
    - do: cot 135° = [[cos 135°|sin 135°]] = (−[[√{2}|2]]) ÷ [[√{2}|2]].
      because: 'Quotient identity: cotangent is cosine over sine, and sin 135° = [[√{2}|2]] is not 0.'
    - do: (−[[√{2}|2]]) ÷ [[√{2}|2]] = −1.
      because: A number divided by itself is 1, and the minus sign stays.
    - do: cot 90° = [[cos 90°|sin 90°]] = [[0|1]] = 0.
      because: The point at 90° is (0, 1), so the top is 0 and the bottom is 1. A 0 on top is fine; only a 0 in the bottom is trouble.
    a: |-
      cot 135° = −1
      cot 90° = 0
    check: 'For 135° use the other identity: tan 135° = [[√{2}|2]] ÷ (−[[√{2}|2]]) = −1, and [[1|tan 135°]] = [[1|−1]] = −1, the same. At 90° the other identity cannot be used, because tan 90° has no value; cosine over sine is the one that works there.'
    visual:
      kind: unit_circle
      params:
        deg: 135
      caption: At 135° the point is up and to the left with legs of equal length, so cosine over sine is −1.
    id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/parts/cotangent-the-flip-of-tangent-or-cosine-over-sine/example
  counter:
  - wrong: cot 0° = 0, because tan 0° = 0.
    why: 'Cotangent is the flip of tangent, and 0 has no flip. With cosine over sine: [[cos 0°|sin 0°]] = [[1|0]], no value.'
    right: 'cot 0° is undefined: where tangent is 0, cotangent breaks.'
  tips:
  - 'Where one of tangent and cotangent is 0, the other is undefined: at 0° tangent is 0 and cotangent is undefined; at 90° tangent is undefined and cotangent is 0.'
```

## Common mistakes

```quarry-counter
- wrong: sec t = [[1|sin t]], because secant and sine both start with s.
  why: 'Secant is 1 over the point''s x, and x is cosine. The two formulas give different answers: at 0° the point is (1, 0), so [[1|cos 0°]] = [[1|1]] = 1, while [[1|sin 0°]] = [[1|0]] has no value.'
  right: 'sec t = [[1|cos t]] and csc t = [[1|sin t]]: each pair has one co. So sec 0° = 1.'
- wrong: tan 90° is undefined, so cot 90° = [[1|tan 90°]] is undefined too.
  why: 'An identity only speaks at angles where both of its sides are defined. At 90° the right side [[1|tan 90°]] has no value, so cot t = [[1|tan t]] tells you nothing there. The point at 90° is (0, 1), and cosine over sine still works: [[0|1]] = 0.'
  right: cot 90° = [[cos 90°|sin 90°]] = 0. At multiples of 90°, find cotangent with cosine over sine.
- wrong: tan t = [[cos t|sin t]], with the fraction upside down.
  why: Tangent is the climb over the run, y over x. At 0° the line from the center lies flat, so its steepness is 0, and [[sin 0°|cos 0°]] = [[0|1]] = 0 agrees. The upside-down version gives [[cos 0°|sin 0°]] = [[1|0]], no value.
  right: tan t = [[sin t|cos t]]. The upside-down fraction [[cos t|sin t]] is cot t.
- wrong: sec 0° is undefined, because there is a 0 in it.
  why: The danger is a 0 in the bottom of the fraction, not an angle of 0°. cos 0° = 1, so the bottom of [[1|cos 0°]] is 1.
  right: sec 0° = [[1|1]] = 1. The function that is undefined at 0° is csc 0° = [[1|sin 0°]] = [[1|0]], because sin 0° = 0.
- wrong: The reciprocal of [[1|2]] is −[[1|2]].
  why: That is the opposite, with the sign switched. A reciprocal is the fraction flipped, and a number times its reciprocal is 1, but [[1|2]] · (−[[1|2]]) = −[[1|4]].
  right: The reciprocal of [[1|2]] is 2, since [[1|2]] · 2 = 1. So if sin t = [[1|2]], then csc t = 2.
```

## Tips

- Memory device: **each pair has one co**. Sine goes with **co**secant, **co**sine goes with secant, tangent goes with **co**tangent.
- Check every answer by multiplying it by its partner at the same angle: the product must be 1. For example sin 30° · csc 30° = [[1|2]] · 2 = 1. An answer of 0 is the one exception: cot 90° = [[0|1]] = 0 is right, but its partner tan 90° is undefined, so there is no product to take.
- A function and its partner always share a sign, because flipping a fraction never changes its sign: if cos t is negative, sec t is negative too.
- Sine and cosine never go below −1 or above 1, so their flips never land strictly between −1 and 1: always csc t <= −1 or csc t >= 1, and the same for sec t. A secant of [[1|2]] signals a mistake.
- Picture the trouble spots: tangent and secant break where the point is straight up or straight down (x = 0, at 90° and 270°); cosecant and cotangent break where it is straight right or straight left (y = 0, at 0° and 180°).
- Shortcut: when two fractions share a bottom, dividing them leaves the tops: [[√{3}|2]] ÷ [[1|2]] = [[√{3}|1]] = √{3}, because the two 2s cancel after the flip.
- Most calculators have no csc, sec or cot key. For csc or sec, find sin or cos first, then press 1 ÷ that value. For cot, divide cos by sin: 1 ÷ tan gives the same number wherever tan has a value other than 0, but it fails at an angle such as 90°, where tan 90° is undefined and cot 90° = 0. The key marked sin^{−1} is not cosecant: it turns a number back into an angle, a different job.

## Reminders

```quarry-remind
- skill: The point on the unit circle
  text: 'The point at angle t is (cos t, sin t): first coordinate cosine, second coordinate sine, and x² + y² = 1. At 90° the point is (0, 1), so cos 90° = 0 and sin 90° = 1.'
- skill: What an identity is
  text: An identity is true at every angle where both sides are defined. One angle where it fails proves it false; one angle where it works proves nothing.
- skill: Dividing by a fraction
  text: 'Multiply by its flip: 1 ÷ [[2|3]] = 1 × [[3|2]] = [[3|2]].'
- skill: Dividing by zero
  text: 'Dividing by 0 has no answer: 6 ÷ 0 would need a number that gives 6 when multiplied by 0, and none does. A fraction with 0 in the bottom is undefined; a 0 on top is fine, [[0|5]] = 0.'
- skill: Signs in multiplying and dividing
  text: 'Same signs give a positive, different signs give a negative: [[1|2]] ÷ (−[[1|4]]) = [[1|2]] × (−4) = −2, and (−3) × (−2) = 6.'
- skill: Reducing a fraction
  text: 'Divide the top and the bottom by the same number: [[20|15]] = [[4|3]] after dividing both by 5.'
- skill: Rationalizing a denominator
  text: 'Multiply the top and the bottom by the root in the bottom: [[2|√{3}]] = [[2 · √{3}|√{3} · √{3}]] = [[2√{3}|3]].'
- skill: Radians and degrees
  text: "180° = π, so 90° = [[π|2]], 270° = [[3π|2]] and 30° = [[π|6]]."
- skill: Squaring a fraction
  text: 'Square the top and the bottom: ([[3|5]])² = [[9|25]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a flip of 1'
  q: The point at 90° on the unit circle is (0, 1). Find csc 90°.
  steps:
  - do: 'Say what it asks: the input is 90°; find the output of cosecant.'
    because: Cosecant is the flip of sine, so the only number needed is sin 90°.
  - do: sin 90° = 1.
    because: Sine is the second coordinate of the point (0, 1).
  - do: csc 90° = [[1|sin 90°]] = [[1|1]] = 1.
    because: Reciprocal identity; the bottom is 1, not 0, and 1 divided by 1 is 1.
  a: csc 90° = 1
  check: sin 90° · csc 90° = 1 · 1 = 1, so the two are partners as they must be.
  visual:
    kind: unit_circle
    params:
      deg: 90
    caption: At 90° the point is straight up at height 1, so its flip is 1 too.
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-1-a-flip-of-1
- title: 'Rung 2: a flip of a fraction'
  q: At some angle t, sin t = [[2|7]]. Find csc t.
  steps:
  - do: 'Say what it asks: the sine at some angle is given; find the cosecant at the same angle.'
    because: 'The angle itself is never needed: csc t = [[1|sin t]] uses only sin t.'
  - do: csc t = [[1|sin t]] = 1 ÷ [[2|7]].
    because: Reciprocal identity.
  - do: "1 ÷ [[2|7]] = 1 × [[7|2]] = [[7|2]]."
    because: Dividing by a fraction is multiplying by its flip, and the flip of [[2|7]] is [[7|2]].
  a: csc t = [[7|2]]
  check: 'sin t · csc t = [[2|7]] · [[7|2]] = [[14|14]] = 1. Also [[7|2]] = 3.5 is above 1, as it must be: a sine is at most 1, so its positive flip is at least 1.'
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-2-a-flip-of-a-fraction
- title: 'Rung 3: flipping back'
  q: At some angle t, sec t = −[[9|4]]. Find cos t.
  steps:
  - do: 'Say what it asks: this time the secant is given; find the cosine at the same angle.'
    because: The question runs the reciprocal identity in the other direction.
  - do: cos t = [[1|sec t]] = 1 ÷ (−[[9|4]]).
    because: 'Reciprocals work both ways: if secant is the flip of cosine, then cosine is the flip of secant.'
  - do: "1 ÷ (−[[9|4]]) = 1 × (−[[4|9]]) = −[[4|9]]."
    because: Multiply by the flip. The flip of −[[9|4]] is −[[4|9]]; flipping never changes the sign.
  a: cos t = −[[4|9]]
  check: cos t · sec t = (−[[4|9]]) · (−[[9|4]]) = [[36|36]] = 1. And −[[4|9]] lies between −1 and 1, where every cosine must lie.
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-3-flipping-back
- title: 'Rung 4: all four from a point'
  q: The point ([[3|5]], [[4|5]]) lies on the unit circle at some angle t. Find csc t, sec t, tan t and cot t.
  steps:
  - do: 'Say what it asks: the point is given; find four outputs at its angle.'
    because: The angle itself is never needed, only its cosine and sine, and the point gives both.
  - do: 'Check the point: ([[3|5]])² + ([[4|5]])² = [[9|25]] + [[16|25]] = [[25|25]] = 1.'
    because: Every point on the unit circle has x² + y² = 1, so this confirms the point really lies on it.
  - do: cos t = [[3|5]] and sin t = [[4|5]]. Neither is 0.
    because: The point is (cos t, sin t), and bottoms that are not 0 mean all four values exist.
  - do: csc t = 1 ÷ [[4|5]] = [[5|4]] and sec t = 1 ÷ [[3|5]] = [[5|3]].
    because: 'Reciprocal identities: cosecant flips sine and secant flips cosine; dividing 1 by a fraction gives its flip.'
  - do: tan t = [[4|5]] ÷ [[3|5]] = [[4|5]] × [[5|3]] = [[20|15]] = [[4|3]].
    because: 'Quotient identity, sine over cosine: multiply by the flip, then divide top and bottom by 5.'
  - do: cot t = [[3|5]] ÷ [[4|5]] = [[3|5]] × [[5|4]] = [[15|20]] = [[3|4]].
    because: 'Quotient identity, cosine over sine: the same steps the other way up, then divide top and bottom by 5.'
  a: |-
    csc t = [[5|4]]
    sec t = [[5|3]]
    tan t = [[4|3]]
    cot t = [[3|4]]
  check: 'tan t · cot t = [[4|3]] · [[3|4]] = [[12|12]] = 1. The other route agrees: cot t = [[1|tan t]] = 1 ÷ [[4|3]] = [[3|4]].'
  visual:
    kind: unit_circle
    params:
      deg: 53.13010235415598
    caption: 'The point ([[3|5]], [[4|5]]) sits at an angle of about 53.13° (rounded): its x leg, [[3|5]], is the cosine and its y leg, [[4|5]], is the sine.'
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-4-all-four-from-a-point
- title: 'Rung 5: a square root in the bottom'
  q: The point at 30° on the unit circle is ([[√{3}|2]], [[1|2]]). Find sec 30° exactly.
  steps:
  - do: 'Say what it asks: the input is 30°; find the output of secant as an exact number.'
    because: Exact means fractions and roots, not a rounded decimal.
  - do: sec 30° = [[1|cos 30°]] = 1 ÷ [[√{3}|2]].
    because: Reciprocal identity; cos 30° is the first coordinate, [[√{3}|2]], which is not 0.
  - do: "1 ÷ [[√{3}|2]] = 1 × [[2|√{3}]] = [[2|√{3}]]."
    because: Dividing by a fraction is multiplying by its flip.
  - do: '[[2|√{3}]] = [[2 · √{3}|√{3} · √{3}]] = [[2√{3}|3]].'
    because: 'Rationalize: multiplying top and bottom by √{3} keeps the value and turns the bottom into 3.'
  a: sec 30° = [[2√{3}|3]]
  check: cos 30° · sec 30° = [[√{3}|2]] · [[2√{3}|3]] = [[2 · 3|2 · 3]] = 1. In decimals, [[2√{3}|3]] ≈ 1.155 and 1 ÷ 0.8660 ≈ 1.155 (both rounded).
  visual:
    kind: unit_circle
    params:
      deg: 30
    caption: At 30° the x leg is [[√{3}|2]], a little less than 1, so its flip, the secant, is a little more than 1.
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-5-a-square-root-in-the-bottom
- title: 'Rung 6: an angle where two have no value'
  q: The point at 270° on the unit circle is (0, −1). Find tan 270°, sec 270°, csc 270° and cot 270°, or say which ones are undefined.
  steps:
  - do: 'Say what it asks: the input is 270°; for each of four functions, find the output or show there is none.'
    because: At angles on the axes some bottoms are 0, so each function must be tested on its own.
  - do: cos 270° = 0 and sin 270° = −1.
    because: 'Read the point (0, −1): first coordinate cosine, second sine.'
  - do: tan 270° = [[sin 270°|cos 270°]] = [[−1|0]], so tan 270° is undefined.
    because: Quotient identity; the bottom is 0, and dividing by 0 has no answer.
  - do: sec 270° = [[1|cos 270°]] = [[1|0]], so sec 270° is undefined.
    because: Reciprocal identity with the same bottom, cos 270° = 0.
  - do: csc 270° = [[1|sin 270°]] = [[1|−1]] = −1.
    because: Reciprocal identity; the bottom is −1, not 0, and 1 divided by −1 is −1.
  - do: cot 270° = [[cos 270°|sin 270°]] = [[0|−1]] = 0.
    because: Quotient identity; a 0 on top is allowed, and 0 divided by any number that is not 0 is 0.
  a: |-
    tan 270° is undefined
    sec 270° is undefined
    csc 270° = −1
    cot 270° = 0
  check: sin 270° · csc 270° = (−1) · (−1) = 1, so cosecant passes the partner test. The point is straight down, where x = 0, which is exactly where the table says tangent and secant are undefined; cosecant and cotangent have sine, −1, in the bottom and are fine.
  visuals:
  - kind: unit_circle
    params:
      deg: 270
    caption: 'At 270° the point is straight down at (0, −1): its x leg has length 0, so anything with cosine in the bottom breaks.'
  - kind: divzero
    params:
      "n": 12
    caption: Sharing 12 among 3, 2 or 1 groups works, but sharing among 0 groups has no answer, which is why [[1|0]] and [[−1|0]] have no value.
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-6-an-angle-where-two-have-no-value
- title: 'Rung 7: radians, negatives and roots together'
  q: The point at t = [[7π|6]] on the unit circle is (−[[√{3}|2]], −[[1|2]]). Find csc t, sec t, tan t and cot t exactly.
  steps:
  - do: 'Say what it asks: the input is [[7π|6]]; find four outputs there.'
    because: Naming the input and the outputs tells you to use all four identities.
  - do: '[[7π|6]] = 7 · [[π|6]] = 7 · 30° = 210°.'
    because: Since π = 180°, [[π|6]] = 30°. Seeing 210° helps you picture the point down and to the left.
  - do: cos t = −[[√{3}|2]] and sin t = −[[1|2]]. Neither is 0.
    because: The point is (cos t, sin t), so all four values exist.
  - do: csc t = 1 ÷ (−[[1|2]]) = −2.
    because: Reciprocal identity; the flip of −[[1|2]] is −2.
  - do: sec t = 1 ÷ (−[[√{3}|2]]) = −[[2|√{3}]] = −[[2√{3}|3]].
    because: Reciprocal identity; flip, then rationalize by multiplying top and bottom by √{3}.
  - do: tan t = (−[[1|2]]) ÷ (−[[√{3}|2]]) = (−[[1|2]]) × (−[[2|√{3}]]) = [[2|2√{3}]] = [[1|√{3}]] = [[√{3}|3]].
    because: Quotient identity; a negative times a negative is positive; cancel the 2s; rationalize.
  - do: cot t = (−[[√{3}|2]]) ÷ (−[[1|2]]) = (−[[√{3}|2]]) × (−2) = √{3}.
    because: Quotient identity, cosine over sine; negative times negative is positive, and the 2s cancel.
  a: |-
    csc [[7π|6]] = −2
    sec [[7π|6]] = −[[2√{3}|3]]
    tan [[7π|6]] = [[√{3}|3]]
    cot [[7π|6]] = √{3}
  check: 'Partners multiply to 1: (−[[1|2]]) · (−2) = 1; (−[[√{3}|2]]) · (−[[2√{3}|3]]) = [[6|6]] = 1; [[√{3}|3]] · √{3} = [[3|3]] = 1. The signs agree too: sine and cosine are negative here and so are their flips, while tangent and cotangent are both positive.'
  visuals:
  - kind: unit_circle
    params:
      deg: 210
    caption: '[[7π|6]] is 210°: the point sits down and to the left, so both its cosine and its sine are negative.'
  - kind: quadrants
    params: {}
    caption: In the third quadrant sine and cosine are negative and tangent is positive; cosecant, secant and cotangent carry the same signs as the functions they flip.
  id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/ladder/rung-7-radians-negatives-and-roots-together
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/flash/is-secant-the-reciprocal-of-sine
  q: Is secant the reciprocal of sine or of cosine?
  a: |-
    Cosine: sec t = [[1|cos t]].
    Remember **each pair has one co**: sine with cosecant, cosine with secant, tangent with cotangent.
- id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/flash/how-do-you-write-cot-t
  q: How do you write cot t using only sin t and cos t?
  a: |-
    cot t = [[cos t|sin t]]. This is a quotient identity.
    Cotangent is tangent turned upside down. Since tan t = [[sin t|cos t]], the top and bottom trade places.
- id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/flash/at-which-angles-are-tan-t
  q: At which angles are tan t and sec t undefined, and why?
  a: |-
    Where cos t = 0: t = [[π|2]] + kπ, which is 90° + k · 180°, for any integer k.
    Both have cos t in the bottom (tan t = [[sin t|cos t]] and sec t = [[1|cos t]]), and dividing by 0 has no answer.
- id: trigonometry/trigonometric-identities/the-reciprocal-and-quotient-identities/flash/if-sin-45-2-2-what
  q: If sin 45° = [[√{2}|2]], what is csc 45°?
  a: |-
    csc 45° = [[1|sin 45°]] = 1 ÷ [[√{2}|2]] = [[2|√{2}]], because dividing by a fraction means multiplying by its flip.
    Rationalize to clear the root from the bottom: [[2|√{2}]] × [[√{2}|√{2}]] = [[2√{2}|2]] = √{2}.
    Check: [[√{2}|2]] × √{2} = [[2|2]] = 1.
```
