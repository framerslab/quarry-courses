---
id: d9d1f17a-a1d5-5ce4-8e52-9d19d12c7201
slug: practice
title: 'Trigonometric identities: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Trigonometric identities: practice

## Worked examples

```quarry-examples
- title: Simplifying a product with negative angles
  q: Simplify cos(−t) · csc(−t) · tan t.
  steps:
  - do: 'Read the task: write the product as something shorter that equals it at every angle where it is defined.'
    because: To simplify is to trade an expression for an equal, shorter one; no angle is being solved for.
  - do: Replace cos(−t) with cos t.
    because: 'Cosine is an even function: turning by t downward instead of upward lands on a point with the same x, so cos(−t) = cos t.'
  - do: Replace csc(−t) with [[1|sin(−t)]] = [[1|−sin t]] = −[[1|sin t]].
    because: The reciprocal identity csc u = [[1|sin u]] holds for any angle u, including u = −t. Sine is an odd function, so sin(−t) = −sin t. A minus sign in the bottom can move to the front, as 1 ÷ (−2) = −0.5 = −(1 ÷ 2).
  - do: Replace tan t with [[sin t|cos t]].
    because: The quotient identity; once everything is in sine and cosine, matching pieces can meet and cancel.
  - do: 'Multiply: cos t · (−[[1|sin t]]) · [[sin t|cos t]] = −[[cos t · sin t|sin t · cos t]].'
    because: Multiplying fractions multiplies the tops together and the bottoms together; cos t counts as [[cos t|1]], and the single minus sign stays in front.
  - do: 'Cancel: cos t · sin t on top and sin t · cos t on the bottom are the same product, so the fraction is 1 and the whole expression is −1.'
    because: sin t and cos t are factors of the whole top and of the whole bottom, so they cancel, the way [[6|6]] = 1; the order inside a product does not matter, since 2 · 3 = 3 · 2.
  - do: 'State where this holds: wherever sin t ≠ 0 and cos t ≠ 0, so not at 0°, 90°, 180°, 270° or 360°.'
    because: csc(−t) needs sin t ≠ 0 and tan t needs cos t ≠ 0. For example, at 90° the bottom of [[sin t|cos t]] is cos 90° = 0, so tan 90° has no value.
  a: cos(−t)·csc(−t)·tan t = −1, wherever sin t ≠ 0 and cos t ≠ 0.
  check: 'Try t = 30°, a second way to the same answer: cos(−30°) = cos 30° = [[√{3}|2]]; sin(−30°) = −[[1|2]], so csc(−30°) = 1 ÷ (−[[1|2]]) = −2; and tan 30° = [[1|2]] ÷ [[√{3}|2]] = [[1|√{3}]]. Then [[√{3}|2]] · (−2) = −√{3}, and −√{3} · [[1|√{3}]] = −1.'
  visual:
    kind: note
    params:
      lines:
      - cos(−t) = cos t (even)
      - sin(−t) = −sin t (odd)
      - csc t = [[1|sin t]]
      - tan t = [[sin t|cos t]]
    caption: The four facts this simplification uses, one per line.
  id: trigonometry/trigonometric-identities/example/simplifying-a-product-with-negative-angles
- title: Combining two fractions into one cotangent
  q: Simplify [[sin t|1 − cos t]] − [[sin t|1 + cos t]].
  steps:
  - do: 'Read the task: write the difference as one shorter expression that equals it wherever it is defined.'
    because: Simplify means trade for something equal and shorter.
  - do: Use the common denominator (1 − cos t)(1 + cos t).
    because: The two bottoms share no factor, so their product works, as 3 · 4 = 12 did for thirds and quarters.
  - do: 'Rewrite that bottom: (1 − cos t)(1 + cos t) = 1 − cos²t = sin²t.'
    because: 'The first move is a difference of squares with a = 1 and b = cos t. The second comes from the Pythagorean identity sin²t + cos²t = 1: taking cos²t from both sides of this known identity gives sin²t = 1 − cos²t.'
  - do: 'Rewrite each top: the first fraction gets the missing factor 1 + cos t, so its top becomes sin t(1 + cos t); the second gets 1 − cos t, so its top becomes sin t(1 − cos t).'
    because: Whatever multiplies a bottom must multiply its top, so each fraction keeps its value.
  - do: 'Subtract the tops: sin t(1 + cos t) − sin t(1 − cos t) = sin t + sin t cos t − sin t + sin t cos t = 2 sin t cos t.'
    because: Distribute sin t into each bracket. The minus sign in front of the second top applies to both of its pieces, turning sin t − sin t cos t into −sin t + sin t cos t. Then sin t − sin t = 0, and the two sin t cos t pieces add to 2 sin t cos t.
  - do: 'Put top over bottom and cancel: [[2 sin t cos t|sin²t]] = [[2 sin t cos t|sin t · sin t]] = [[2 cos t|sin t]].'
    because: sin²t is sin t · sin t, and one sin t is a factor of the whole top and the whole bottom, so it cancels.
  - do: 'Name the result: [[2 cos t|sin t]] = 2 cot t.'
    because: The quotient identity cot t = [[cos t|sin t]].
  - do: 'State where it holds: wherever sin t ≠ 0, so not at 0°, 180° or 360°.'
    because: 'At those angles cos t is 1 or −1, which makes one original bottom 0: at 0°, 1 − cos 0° = 1 − 1 = 0. cot t is undefined there as well.'
  a: '[[sin t|1 − cos t]] − [[sin t|1 + cos t]] = 2 cot t, wherever sin t ≠ 0.'
  check: Try t = 60°, where sin 60° = [[√{3}|2]] ≈ 0.866 and cos 60° = [[1|2]]. The first fraction is [[√{3}|2]] ÷ [[1|2]] = √{3} ≈ 1.732, and the second is [[√{3}|2]] ÷ [[3|2]] = [[√{3}|3]] ≈ 0.577, so the difference is about 1.155. Also cot 60° = [[1|2]] ÷ [[√{3}|2]] = [[1|√{3}]] ≈ 0.577, so 2 cot 60° ≈ 1.155. The two agree (decimals rounded).
  visual:
    kind: note
    params:
      lines:
      - 'bottom: (1 − cos t)(1 + cos t) = 1 − cos²t = sin²t'
      - 'top: sin t(1 + cos t) − sin t(1 − cos t) = 2 sin t cos t'
      - '[[2 sin t cos t|sin²t]] = [[2 cos t|sin t]] = 2 cot t'
    caption: Work the bottom and the top separately, then cancel one sin t and name what is left.
  id: trigonometry/trigonometric-identities/example/combining-two-fractions-into-one-cotangent
- title: Proving an identity with a Pythagorean swap and factoring
  q: Prove that [[tan²t|sec t + 1]] = sec t − 1.
  steps:
  - do: 'Read the task: change the left side, one true step at a time, until it becomes sec t − 1.'
    because: 'The proofs of this unit turn one side into the other: the claim is never treated as already true, and nothing is moved across its equals sign.'
  - do: Start with the left side, [[tan²t|sec t + 1]].
    because: It is the more complicated side, a fraction with a square on top, so it gives you the most to work with.
  - do: 'Replace tan²t with sec²t − 1: [[sec²t − 1|sec t + 1]].'
    because: The Pythagorean identity 1 + tan²t = sec²t is already known to hold, and taking 1 from both of its sides gives tan²t = sec²t − 1. Rearranging a known identity is allowed, because it is known; the claim you are proving is not known yet, so its equals sign is left alone.
  - do: 'Factor the top: sec²t − 1 = (sec t − 1)(sec t + 1).'
    because: It is a difference of squares, sec²t − 1², with a = sec t and b = 1.
  - do: 'Cancel sec t + 1: [[(sec t − 1)(sec t + 1)|sec t + 1]] = sec t − 1.'
    because: sec t + 1 is a factor of the whole top and is the whole bottom, so [[sec t + 1|sec t + 1]] = 1 wherever sec t + 1 ≠ 0.
  - do: 'Stop: the left side has become the right side.'
    because: 'Every step swapped an expression for an equal one, so the sides agree wherever both are defined: cos t ≠ 0, which sec t and tan t need, and cos t ≠ −1, since at 180° the bottom is sec 180° + 1 = −1 + 1 = 0.'
  a: '[[tan²t|sec t + 1]] = sec t − 1 for every t with cos t ≠ 0 and cos t ≠ −1.'
  check: 'A second proof, through sine and cosine: tan²t = [[sin²t|cos²t]] and sec t + 1 = [[1 + cos t|cos t]]. Dividing by a fraction multiplies by its flip, so the left side is [[sin²t|cos²t]] · [[cos t|1 + cos t]] = [[sin²t|cos t(1 + cos t)]] after one cos t cancels. Since sin²t = 1 − cos²t = (1 − cos t)(1 + cos t), canceling 1 + cos t leaves [[1 − cos t|cos t]] = [[1|cos t]] − [[cos t|cos t]] = sec t − 1. A spot check at 60° agrees: tan²60° = 3 and sec 60° = 2, so the left side is [[3|2 + 1]] = 1 and the right side is 2 − 1 = 1.'
  visual:
    kind: area
    params:
      rows:
      - sec t
      - "1"
      cols:
      - sec t
      - −1
      cells:
      - - sec²t
        - −sec t
      - - sec t
        - −1
    caption: The middle cells −sec t and sec t cancel, so (sec t + 1)(sec t − 1) = sec²t − 1, the top of the fraction.
  id: trigonometry/trigonometric-identities/example/proving-an-identity-with-a-pythagorean-swap-and-factoring
- title: Proving an identity with a conjugate
  q: Prove that [[sin t|csc t − cot t]] = 1 + cos t.
  steps:
  - do: 'Read the task: change the left side, step by step, into 1 + cos t.'
    because: 'The left side is the complicated one: its bottom is a difference of two functions.'
  - do: Multiply the top and the bottom by csc t + cot t, the conjugate of the bottom.
    because: Multiplying top and bottom by the same nonzero expression multiplies the fraction by 1, so its value does not change; the conjugate is chosen because it turns the bottom into a difference of squares.
  - do: 'Multiply out the bottom: (csc t − cot t)(csc t + cot t) = csc²t − cot²t.'
    because: It is a difference of squares; the cross pieces +csc t cot t and −csc t cot t cancel.
  - do: Replace csc²t − cot²t with 1.
    because: The Pythagorean identity 1 + cot²t = csc²t, with cot²t taken from both sides of that known identity, says csc²t − cot²t = 1.
  - do: 'Multiply out the top: sin t(csc t + cot t) = sin t · csc t + sin t · cot t.'
    because: 'Distributing: sin t multiplies each piece in the bracket.'
  - do: 'Simplify each piece: sin t · csc t = sin t · [[1|sin t]] = 1, and sin t · cot t = sin t · [[cos t|sin t]] = cos t.'
    because: The reciprocal identity csc t = [[1|sin t]] and the quotient identity cot t = [[cos t|sin t]]; in each product sin t cancels.
  - do: The fraction is now [[1 + cos t|1]] = 1 + cos t, the right side.
    because: A bottom of 1 leaves the top unchanged, so the left side has become the right side.
  - do: 'State where it holds: wherever sin t ≠ 0, so not at 0°, 180° or 360°.'
    because: csc t and cot t need sin t ≠ 0; at 180°, csc 180° = [[1|0]] has no value. At every other angle neither csc t − cot t = [[1 − cos t|sin t]] nor csc t + cot t = [[1 + cos t|sin t]] is 0, since that would need cos t = 1 or cos t = −1, and either one forces sin²t = 1 − 1 = 0.
  a: '[[sin t|csc t − cot t]] = 1 + cos t for every t with sin t ≠ 0.'
  check: 'A second proof, through sine and cosine: csc t − cot t = [[1|sin t]] − [[cos t|sin t]] = [[1 − cos t|sin t]]. Dividing by it multiplies by its flip: sin t · [[sin t|1 − cos t]] = [[sin²t|1 − cos t]] = [[(1 − cos t)(1 + cos t)|1 − cos t]] = 1 + cos t. A spot check at 60°: csc 60° − cot 60° = [[2|√{3}]] − [[1|√{3}]] = [[1|√{3}]], so the left side is [[√{3}|2]] · √{3} = [[3|2]], and 1 + cos 60° = 1 + [[1|2]] = [[3|2]].'
  visual:
    kind: area
    params:
      rows:
      - csc t
      - −cot t
      cols:
      - csc t
      - cot t
      cells:
      - - csc²t
        - csc t cot t
      - - −csc t cot t
        - −cot²t
    caption: 'The conjugate at work: the middle cells cancel and the bottom becomes csc²t − cot²t, which the Pythagorean identity turns into 1.'
  id: trigonometry/trigonometric-identities/example/proving-an-identity-with-a-conjugate
- title: Testing a claimed identity
  q: Is tan t + cot t = 2 an identity?
  steps:
  - do: 'Read the task: decide whether tan t + cot t equals 2 at every angle where both sides are defined.'
    because: That is what being an identity means, so a single defined angle where the sides differ is enough to answer no.
  - do: 'Try t = 45°: tan 45° = 1 and cot 45° = [[1|1]] = 1, so the left side is 2.'
    because: At 45° sine and cosine are equal, so tan 45° = [[sin 45°|cos 45°]] = 1, and cotangent is its reciprocal. The claim works here, but one angle that works proves nothing.
  - do: 'Try t = 60°: tan 60° = [[√{3}|2]] ÷ [[1|2]] = √{3}, and cot 60° = [[1|√{3}]].'
    because: The quotient identity gives tan 60°, and the reciprocal identity cot t = [[1|tan t]] gives cot 60°.
  - do: 'Add with decimals: √{3} + [[1|√{3}]] ≈ 1.732 + 0.577 = 2.309 (rounded).'
    because: Decimals are enough to see whether the sum is 2.
  - do: 'Conclude: 2.309 ≠ 2, so tan t + cot t = 2 is not an identity.'
    because: Both sides are defined at 60°, and an identity must hold at every such angle.
  a: No. At t = 60° the left side is about 2.309 (rounded), not 2. The claim is true at some angles, such as 45°, but not at all of them.
  check: 'A second way: over the common denominator sin t cos t, tan t + cot t = [[sin t|cos t]] + [[cos t|sin t]] = [[sin²t + cos²t|sin t cos t]] = [[1|sin t cos t]] by the Pythagorean identity. That equals 2 only when sin t cos t = [[1|2]]. At 45°, sin t cos t = [[√{2}|2]] · [[√{2}|2]] = [[1|2]], but at 60°, sin t cos t = [[√{3}|2]] · [[1|2]] = [[√{3}|4]] ≈ 0.433, so the claim fails at 60°, as found.'
  visual:
    kind: unit_circle
    params:
      deg: 60
      label: P
    caption: 'At 60° the point is ([[1|2]], [[√{3}|2]]): y over x gives tan 60° = √{3}, and its flip [[1|√{3}]] is cot 60°, so their sum is about 2.31, not 2.'
  id: trigonometry/trigonometric-identities/example/testing-a-claimed-identity
- title: Finding the flaw in a squared proof
  q: 'Someone claims that sin t = √{1 − cos²t} is an identity, and argues: squaring both sides gives sin²t = 1 − cos²t, which is true, so the claim is true. Find the flaw, then decide whether the claim is an identity.'
  steps:
  - do: 'Read the task: there are two questions, whether the argument is valid and whether the claim holds at every angle.'
    because: A broken argument can sit on top of a true claim or a false one, so both need an answer.
  - do: 'Name the move: squaring both sides of the claim.'
    because: That starts from the claim and does the same thing to both sides, the way an equation is solved. Such an argument proves the claim only if its steps can be run backwards, and squaring cannot be when the two sides may differ in sign.
  - do: 'See why squaring hides a difference: 2 ≠ −2, yet 2² = 4 and (−2)² = 4.'
    because: Squaring erases a minus sign, so two sides that differ only in sign become equal after squaring. A true squared statement does not make the unsquared one true.
  - do: 'Note what the right side can be: √{1 − cos²t} is never negative.'
    because: 'The square root sign means the root that is 0 or positive: √{4} = 2, not −2.'
  - do: 'Test an angle where sine is negative, t = 270°: sin 270° = −1 and cos 270° = 0, so the right side is √{1 − 0} = √{1} = 1.'
    because: At 270° the point on the unit circle is (0, −1), straight down, so its y, the sine, is −1.
  - do: 'Conclude: −1 ≠ 1, so sin t = √{1 − cos²t} is not an identity.'
    because: One angle where both sides are defined and differ is enough to show a claimed identity false.
  a: |-
    The flaw: the argument starts from the claim and squares both sides. Squaring erases minus signs, so the true squared line does not lead back to the claim.
    The claim is not an identity: at t = 270°, sin t = −1 but √{1 − cos²t} = 1.
  check: 'A second way: the Pythagorean identity turns the right side into √{sin²t}, which is the size of sin t with any minus sign dropped. So the sides agree when sin t is 0 or positive and disagree whenever sin t < 0. At 210°, for example, sin 210° = −[[1|2]] and cos²210° = [[3|4]], so 1 − [[3|4]] = [[1|4]], whose square root is [[1|2]]: the sides are −[[1|2]] and [[1|2]], matching what 270° showed.'
  visual:
    kind: quadrants
    params: {}
    caption: 'Sine is negative below the x-axis: in the third and fourth quadrants and straight down at 270°. Exactly there, sin t and √{1 − cos²t} part ways.'
  id: trigonometry/trigonometric-identities/example/finding-the-flaw-in-a-squared-proof
```

## Traps

```quarry-traps
- 'Reading sin²t as sin(t²). It means (sin t)²: find sin t first, then square it. At t = 30°, sin²t = ([[1|2]])² = [[1|4]].'
- 'Dropping the squares from the Pythagorean identity. sin t + cos t is not 1: at 45° it is [[√{2}|2]] + [[√{2}|2]] = √{2} ≈ 1.41. Only the squares add to 1: sin²t + cos²t = 1.'
- Adding fractions by adding tops and adding bottoms. [[1|sin t]] + [[1|cos t]] is [[cos t + sin t|sin t cos t]], not [[2|sin t + cos t]]; rewrite both over the common denominator sin t cos t first.
- 'Canceling a piece that is added rather than multiplied. In [[sin t + cos t|sin t]] the sin t cannot be crossed out to leave cos t: at 45° the fraction is 2, while cos 45° ≈ 0.71. Split it instead: [[sin t|sin t]] + [[cos t|sin t]] = 1 + cot t.'
- Misplacing the minus sign for a negative angle. Sine and tangent are odd, so sin(−t) = −sin t and tan(−t) = −tan t; cosine is even, so cos(−t) = cos t with no minus sign. cos(−60°) is [[1|2]], not −[[1|2]].
- Calling a claim an identity because it works at one angle. tan t + cot t = 2 holds at 45° and fails at 60°. A test angle can show a claim false, but only a proof shows it true.
- 'Treating a proof like an equation to solve: moving terms across the equals sign, squaring both sides, or dividing both sides by something that can be 0. Each one starts from the claim and shows only where the claim leads, which proves it only when every step can be run backwards. Squaring cannot be run backwards, and it makes the false claim sin t = √{1 − cos²t} look proved.'
- Forgetting where an identity is defined. tan t = [[sin t|cos t]] says nothing at 90°, where cos t = 0 and both sides are undefined; when you simplify or prove, name the angles left out.
```

## Quick checks

```quarry-quick
- q: Is sin t = cos t an identity? Use t = 0° to decide.
  a: No. sin 0° = 0 and cos 0° = 1, and 0 ≠ 1; one angle where the sides differ is enough.
  id: trigonometry/trigonometric-identities/quick/is-sin-t-cos-t
- q: Write sec t and cot t using only sin t and cos t.
  a: |-
    sec t = [[1|cos t]], the flip of cos t
    cot t = [[cos t|sin t]], the flip of tan t = [[sin t|cos t]]
  id: trigonometry/trigonometric-identities/quick/write-sec-t-and-cot-t
- q: From 0° up to 360°, at which angles is tan t undefined?
  a: "90° and 270°. tan t = [[sin t|cos t]], and cos t = 0 at those angles, so the fraction would divide by 0."
  id: trigonometry/trigonometric-identities/quick/from-0-up-to-360-at
- q: sin t = [[8|17]] and cos t < 0. Find cos t.
  a: cos t = −[[15|17]]. From sin²t + cos²t = 1, cos²t = 1 − [[64|289]] = [[225|289]], and cos t is negative, so it is −[[15|17]] rather than [[15|17]].
  id: trigonometry/trigonometric-identities/quick/sin-t-8-17-and-cos
- q: Divide each term of sin²t + cos²t = 1 by sin²t. Which identity comes out?
  a: "1 + cot²t = csc²t, because [[sin²t|sin²t]] = 1, [[cos²t|sin²t]] = cot²t and [[1|sin²t]] = csc²t."
  id: trigonometry/trigonometric-identities/quick/divide-each-term-of-sin2t
- q: Find sin(−45°) and cos(−45°).
  a: |-
    sin(−45°) = −[[√{2}|2]] because sine is odd
    cos(−45°) = [[√{2}|2]] because cosine is even
  id: trigonometry/trigonometric-identities/quick/find-sin-45-and-cos-45
- q: Simplify cot t · sec t.
  a: csc t. [[cos t|sin t]]·[[1|cos t]] = [[1|sin t]] once cos t cancels, and [[1|sin t]] = csc t (where sin t ≠ 0 and cos t ≠ 0).
  id: trigonometry/trigonometric-identities/quick/simplify-cot-t-sec-t
- q: To prove 1 − sin²t = cos²t, someone adds sin²t to both sides, gets 1 = cos²t + sin²t, which is the Pythagorean identity, and stops. What does the argument still have to say to be a proof, and what is the proof from one side?
  a: |-
    It starts from the claim, so it has to say that its step can be run backwards: subtracting sin²t from both sides of the known identity 1 = cos²t + sin²t gives the claim.
    From one side there is nothing to run backwards: replace 1 with sin²t + cos²t, and sin²t + cos²t − sin²t = cos²t.
  id: trigonometry/trigonometric-identities/quick/to-prove-1-sin2t
```
