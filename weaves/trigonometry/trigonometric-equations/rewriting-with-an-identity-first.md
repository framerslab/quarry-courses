---
id: fbc4ded3-24d4-5751-8a94-f02eeab29b4a
slug: rewriting-with-an-identity-first
title: Rewriting with an identity first
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rewriting with an identity first

## In plain words

Picture a wallet with dollars and euros, and a bill to pay in dollars. You cannot pay with the money as it is. First you change the euros into dollars at a fixed rate, and now there is one kind of money to count. A trigonometric equation with both sin t and cos t is that wallet. Your methods so far handle one trigonometric function at a time. So you convert first, with an identity: a fact true at every angle, like a rate that never changes. The identity sin²t + cos²t = 1 trades cos²t for 1 − sin²t. When one sin t faces one cos t, dividing by cos t turns the pair into tan t, as long as cos t is not 0.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - sin²t + cos²t = 1
  - sin²t = 1 − cos²t
  - cos²t = 1 − sin²t
  - Keep the lonely one, swap the squared one.
  - tan t = [[sin t|cos t]] where cos t ≠ 0
  - 'Before dividing by cos t, test where cos t = 0: [[π|2]] and [[3π|2]] on one turn.'
  - 'Same function in every term: factor, do not divide.'
  - Check every answer in the original.
caption: 'The card for this lesson: three ways to write the identity, the tangent move, and the warnings that go with them.'
```

## Why it works

Your earlier methods work because one trigonometric function can act as a single unknown, like u. With sin t and cos t together there are two unknowns. The identity removes one without changing the answers: the point (cos t, sin t) sits on a circle of radius 1, so the Pythagorean theorem makes cos²t + sin²t = 1 at every angle, and trading cos²t for 1 − sin²t cannot change whether the equation is true. Dividing by cos t is safe except where cos t = 0, since nothing can be divided by zero, so t = [[π|2]] and t = [[3π|2]] are tested by hand.

## The rule

sin²t + cos²t = 1 at every angle, so sin²t = 1 − cos²t and cos²t = 1 − sin²t: replace the squared function and keep the lonely one.
Where cos t ≠ 0, [[sin t|cos t]] = tan t, so sin t = cos t becomes tan t = 1, and a·sin t = b·cos t (a ≠ 0) becomes tan t = [[b|a]]. First test t = [[π|2]] and t = [[3π|2]] in the original, because a division by cos t would lose them if they were solutions.

## How to do it

1. Say what the equation asks: every solution on one turn, each t in [0, 2π) that makes the two sides equal.
2. Rewrite with an identity until one trigonometric function of t is left; the strategy in this lesson says which identity. Write each swap inside parentheses.
3. If you divide by cos t, first put t = [[π|2]] and t = [[3π|2]] into the original equation and keep any that work.
4. Get a 0 on one side. If the equation is a quadratic in the function or has a common factor, factor it, treating the function as a single unknown.
5. Solve each piece with the reference angle and the quadrants. Throw out any value of sine or cosine outside [−1, 1].
6. Put every answer into the original equation, not the rewritten one.

## Worked example

```quarry-example
title: Swap the squared sine, then factor
q: Solve 2 sin²t + 5 cos t = 4 for every t in [0, 2π).
steps:
- do: 'Say what it asks: find every angle t on one turn, from 0 up to but not including 2π, that makes 2 sin²t + 5 cos t equal to 4.'
  because: Solving a trigonometric equation on one turn means finding all such angles, not only one.
- do: 'Spot the two functions: sin²t is squared, and cos t stands alone.'
  because: The methods you have need one function. The lonely one, cosine, is the one to keep, so the squared sine is the one to trade.
- do: 'Replace sin²t with (1 − cos²t): 2(1 − cos²t) + 5 cos t = 4.'
  because: Subtracting cos²t from both sides of sin²t + cos²t = 1 gives sin²t = 1 − cos²t at every angle, so the swap changes no answer. The parentheses keep the 2 on both pieces.
- do: 'Multiply out: 2 − 2 cos²t + 5 cos t = 4.'
  because: The 2 multiplies both the 1 and the −cos²t.
- do: 'Subtract 4 from both sides: −2 cos²t + 5 cos t − 2 = 0.'
  because: The zero-product rule needs a zero on one side, and 2 − 4 = −2.
- do: 'Multiply both sides by −1: 2 cos²t − 5 cos t + 2 = 0.'
  because: Every sign flips and 0 stays 0, so the solutions do not change, and a positive first term is friendlier to factor.
- do: 'Write u for cos t: 2u² − 5u + 2 = 0. Factor it: (2u − 1)(u − 2) = 0.'
  because: 'This is a quadratic in cos t, like the ones in the last lesson. Multiply back to check: 2u² − 4u − u + 2 = 2u² − 5u + 2.'
- do: 'Set each factor to 0: 2u − 1 = 0 gives u = [[1|2]], and u − 2 = 0 gives u = 2.'
  because: 'This finds the values of cos t that make a bracket zero, which makes the whole product zero. Plug back in: 2·[[1|2]] − 1 = 0 and 2 − 2 = 0.'
- do: So cos t = [[1|2]] or cos t = 2. Throw out cos t = 2.
  because: Cosine is the x coordinate of a point on a circle of radius 1, so it is never larger than 1. No angle has cos t = 2.
- do: 'Solve cos t = [[1|2]]: the reference angle is [[π|3]], and cosine is positive in quadrants I and IV, so t = [[π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
  because: 'cos [[π|3]] = [[1|2]]. In quadrant IV the angle is a full turn minus the reference angle: [[6π|3]] − [[π|3]] = [[5π|3]].'
a: |-
  t = [[π|3]]
  t = [[5π|3]]
check: 'Put each answer into the original equation. At t = [[π|3]]: sin t = [[√{3}|2]], so sin²t = [[3|4]] and 2 sin²t = [[3|2]]; cos t = [[1|2]], so 5 cos t = [[5|2]]; and [[3|2]] + [[5|2]] = [[8|2]] = 4. At t = [[5π|3]]: sin t = −[[√{3}|2]], whose square is again [[3|4]], and cos t = [[1|2]] again, so the total is 4 again. Both work. An angle off the list fails: at t = π, 2·0 + 5·(−1) = −5, not 4.'
visuals:
- kind: unit_circle
  params:
    deg: 60
  caption: 'At [[π|3]], which is 60°, the point sits [[1|2]] to the right of center: cos t = [[1|2]].'
- kind: unit_circle
  params:
    deg: 300
  caption: At [[5π|3]], which is 300°, the point is the mirror image below the x-axis, with the same cos t = [[1|2]].
id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/example
```

## The trap

Dividing both sides by cos t, or by sin t, without testing where it is zero. Division by zero is not allowed, so every solution with cos t = 0, at t = [[π|2]] or t = [[3π|2]], disappears without any warning; for sin t the angles are t = 0 and t = π. In 2 sin t cos t = cos t, a division loses [[π|2]] and [[3π|2]]. Test those angles in the original equation before dividing, and when the function sits in every term, factor it out instead of dividing.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Put the point P for the angle t on the unit circle and drop a line from P straight to the x-axis. Away from the axes you get a right triangle: the flat leg has length |cos t|, the upright leg has length |sin t|, and the slanted side is the radius, 1. The Pythagorean theorem says leg² + leg² = slanted side², and a square is the same with or without the sign, so cos²t + sin²t = 1. On an axis the triangle flattens, and the identity still holds there: one of cos t and sin t is 0 and the other is 1 or −1. That is why knowing cos t pins down sin²t: the two squares share the 1 between them.'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: sin t
        adj: cos t
        hyp: "1"
    caption: 'For an angle t in quadrant I the legs are cos t and sin t, with slanted side 1: leg squared plus leg squared is 1.'
- label: As a slope
  text: 'tan t = [[sin t|cos t]] is the height of P divided by its x coordinate: rise over run, the steepness of the radius. sin t = cos t says P is exactly as high as it is far to the right, like a ramp that climbs 1 foot for every foot forward. That ramp has slope 1, so tan t = 1. On the circle this happens at 45°, which is [[π|4]], and on the opposite side at 225°, which is [[5π|4]], where both coordinates are negative and their quotient is again 1. Where cos t = 0 the radius stands straight up or down, a ramp with no run and no slope at all, and that is the angle a division by cos t cannot handle.'
  visual:
    kind: unit_circle
    params:
      deg: 45
    caption: At 45° the two legs are equal, so sin t = cos t there and the slope tan t is 1.
- label: With small numbers
  text: 'Try the swap at t = [[π|6]]: cos²t = ([[√{3}|2]])² = [[3|4]], and 1 − sin²t = 1 − [[1|4]] = [[3|4]]. Same number, so putting one in place of the other cannot change whether an equation is true. Now try dividing at t = [[π|2]]: sin t = 1 and cos t = 0, and 1 ÷ 0 has no answer. Tangent does not exist there, so a solution sitting at [[π|2]] or [[3π|2]] would vanish in a division. That is why those two angles are tested first.'
  visual:
    kind: divzero
    params:
      "n": 6
    caption: Sharing 6 among 0 groups has no answer; dividing by cos t fails the same way where cos t = 0.
- label: As a rule of thumb
  text: Keep the lonely one, swap the squared one. If an equation has cos²t and a lone sin t, it will end up in sine; if it has sin²t and a lone cos t, it ends up in cosine. If one sin t faces one cos t, knock on the doors at [[π|2]] and [[3π|2]], then divide to get tan t. If the same function sits in every term, factor it out instead of dividing.
```

## Ways to say and write it

```quarry-forms
words: 'Rewrite first: trade the squared function using sine squared plus cosine squared equals one, or divide sine by cosine to get tangent, so only one trig function is left.'
sentence: Before solving a trigonometric equation that contains both sin t and cos t, rewrite it with an identity so that only one trigonometric function of t remains, then solve that equation.
math:
- sin²t + cos²t = 1
- sin²t = 1 − cos²t
- cos²t = 1 − sin²t
- tan t = [[sin t|cos t]] where cos t ≠ 0
- a·sin t = b·cos t becomes tan t = [[b|a]] (a ≠ 0)
- sin t = cos t becomes tan t = 1 (no solution has cos t = 0), so t = [[π|4]] or t = [[5π|4]] on [0, 2π)
analogy: 'Like a recipe that lists flour in cups and in tablespoons: change the tablespoons into cups (16 tablespoons make 1 cup) before you add, and the amount of flour stays the same.'
visual:
  kind: unit_circle
  params:
    deg: 120
  caption: 'Even where cos t is negative, the legs squared add to 1: (−[[1|2]])² + ([[√{3}|2]])² = [[1|4]] + [[3|4]] = 1.'
```

## Strategy

```quarry-strategy
title: Choosing the identity that leaves one function
steps:
- 'Circle every trigonometric function in the equation and note its power: squared, like cos²t, or alone, like sin t.'
- 'If the same function is a factor of every term, do not divide by it: move every term to one side and factor it out.'
- If one function is squared and the other is alone, keep the lonely one and swap the squared one with the identity, in parentheses.
- If both are squared and neither is alone, swap either one.
- If one sin t term faces one cos t term, test t = [[π|2]] and t = [[3π|2]] in the original, then divide by cos t to reach tan t.
- Solve the one-function equation with the earlier methods, then check every answer in the original.
flow:
- ask: Is only one trigonometric function of t in the equation?
  "yes": Solve it with the reference angle and the quadrants, factoring first if it is a quadratic.
  "no": Go on.
- ask: Is the same function a factor of every term, like cos t in 2 sin t cos t = cos t?
  "yes": Do not divide. Move every term to one side, factor that function out, and solve each factor.
  "no": Go on.
- ask: Is one function squared while the other appears alone?
  "yes": 'Swap the squared one: sin²t = 1 − cos²t or cos²t = 1 − sin²t, in parentheses.'
  "no": Go on.
- ask: Are both functions squared, with neither appearing alone?
  "yes": Swap either one; then every term uses the same function.
  "no": Go on.
- ask: Is it one sine term against one cosine term, like a·sin t = b·cos t with neither a nor b equal to 0?
  "yes": Test t = [[π|2]] and t = [[3π|2]] in the original and keep any that work. Then divide both sides by a·cos t to get tan t = [[b|a]].
  "no": Neither move of this lesson fits. Do not force a swap on a lone sin t or cos t.
```

## Common mistakes

```quarry-counter
- wrong: 'Solving 2 sin t cos t = cos t by dividing both sides by cos t: 2 sin t = 1, so sin t = [[1|2]], and the answers are [[π|6]] and [[5π|6]].'
  why: Dividing by cos t is not allowed where cos t = 0. At t = [[π|2]] and t = [[3π|2]], cos t = 0 and both sides equal 0, so those angles are solutions, and the division threw them away without any warning.
  right: 'Move every term to one side and factor: 2 sin t cos t − cos t = 0, so cos t (2 sin t − 1) = 0. Then cos t = 0 gives [[π|2]] and [[3π|2]], and sin t = [[1|2]] gives [[π|6]] and [[5π|6]]: four solutions.'
- wrong: 'Using the identity on a lone sine: replacing sin t with 1 − cos t.'
  why: The identity is about squares, and without the squares it is false. At t = π, sin t = 0 but 1 − cos t = 1 − (−1) = 2.
  right: 'Swap only a squared function: sin²t = 1 − cos²t or cos²t = 1 − sin²t. A lone sin t stays as it is; it tells you which function to keep.'
- wrong: Writing 2 cos²t as 2 − sin²t.
  why: The 2 multiplies all of cos²t, so it must multiply all of 1 − sin²t. At t = [[π|2]], 2 cos²t = 2·0 = 0, but 2 − sin²t = 2 − 1 = 1.
  right: 'Put the swap in parentheses first: 2 cos²t = 2(1 − sin²t) = 2 − 2 sin²t. At t = [[π|2]] this gives 2 − 2 = 0, which matches.'
```

## Tips

- Memory device: **keep the lonely one, swap the squared one**. The function that appears without a square is the one the equation will end up in.
- Test a swap at one angle: the old form and the new form must give the same number. If you kept cosine, use t = 0, where cos t = 1; if you kept sine, use t = [[π|2]], where sin t = 1. For 2 sin²t + 5 cos t at t = 0, the old form gives 0 + 5 = 5 and the new form 2 − 2 cos²t + 5 cos t gives 2 − 2 + 5 = 5.
- Before you divide by cos t, knock on two doors: put t = [[π|2]] and t = [[3π|2]] into the original equation. Any that works stays in the answer list. Dividing by sin t has the same two doors at t = 0 and t = π.
- Tangent's answers on one turn come in pairs exactly π apart, because its period is half a turn: [[π|3]] and [[4π|3]]. The general solution of tan t = √{3} is t = [[π|3]] + kπ for any integer k.
- Check in the original equation, not the rewritten one. The original is the question you were asked, and checking there also catches a slip made while rewriting.

## Reminders

```quarry-remind
- skill: What sin²t means
  text: 'sin²t is (sin t)²: find the sine, then square it. At t = [[7π|6]], sin t = −[[1|2]], so sin²t = [[1|4]].'
- skill: Why sin²t + cos²t = 1
  text: 'The point (cos t, sin t) is on the circle of radius 1, so the Pythagorean theorem gives cos²t + sin²t = 1. At t = [[π|3]]: [[1|4]] + [[3|4]] = 1.'
- skill: Tangent is sine over cosine
  text: 'tan t = [[sin t|cos t]]. At t = [[π|3]]: [[√{3}|2]] ÷ [[1|2]] = √{3}.'
- skill: Dividing by a fraction
  text: 'Multiply by its flip: [[1|2]] ÷ [[√{3}|2]] = [[1|2]] × [[2|√{3}]] = [[1|√{3}]], the same number as [[√{3}|3]].'
- skill: Doing the same to both sides
  text: 'An equation stays balanced when both sides get the same move: subtract 3 from both sides of x + 3 = 5 to get x = 2, or multiply both sides of −2u² + u = 0 by −1 to get 2u² − u = 0. The one move never allowed is dividing by 0.'
- skill: No dividing by zero
  text: "6 ÷ 0 has no answer. cos t = 0 at t = [[π|2]] and t = [[3π|2]]; sin t = 0 at t = 0 and t = π."
- skill: Distributing
  text: 'A number in front of parentheses multiplies every term inside: 2(1 − cos²t) = 2 − 2 cos²t.'
- skill: Factoring out a common factor
  text: 'Pull out what every term shares: 2u² − u = u(2u − 1). Multiply back to check: u·2u − u·1 = 2u² − u.'
- skill: The zero-product rule
  text: 'If A·B = 0, then A = 0 or B = 0, and it needs a zero on one side: (2u − 1)(u − 2) = 0 gives u = [[1|2]] or u = 2.'
- skill: Sine and cosine stay in [−1, 1]
  text: 'Both are coordinates of a point that sits on the unit circle, whose radius is 1, so no angle has cos t = 2: throw it out.'
- skill: Angles from a reference angle
  text: 'Quadrant I: α; II: π − α; III: π + α; IV: 2π − α. Sine is positive in I and II, cosine in I and IV, tangent in I and III (All Students Take Calculus). With α = [[π|6]]: [[π|6]], [[5π|6]], [[7π|6]], [[11π|6]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: one sine against one cosine'
  q: Solve sin t = √{3} cos t for every t in [0, 2π).
  steps:
  - do: 'Say what it asks: find every angle on one turn where sin t, the height of the point, equals √{3} times cos t, its x coordinate.'
    because: On the unit circle, cos t and sin t are the two coordinates of the point for the angle t.
  - do: Test where cos t = 0. At t = [[π|2]] the left side is 1 and the right side is √{3}·0 = 0. At t = [[3π|2]] the left side is −1 and the right side is 0. Neither works.
    because: We are about to divide by cos t, which is not allowed where cos t = 0, so those two angles are checked by hand. At the top and bottom of the circle sin t is 1 or −1, never 0, so dividing loses nothing.
  - do: 'Divide both sides by cos t: [[sin t|cos t]] = √{3}, that is, tan t = √{3}.'
    because: tan t means [[sin t|cos t]], so now only one function is left.
  - do: 'Find the reference angle: tan [[π|3]] = [[√{3}|2]] ÷ [[1|2]] = √{3}, so it is [[π|3]].'
    because: Dividing by [[1|2]] is multiplying by 2, and [[√{3}|2]] × 2 = √{3}.
  - do: 'Tangent is positive in quadrants I and III: t = [[π|3]] and t = π + [[π|3]] = [[4π|3]].'
    because: In quadrant III both coordinates are negative, and a negative divided by a negative is positive. π + [[π|3]] = [[3π|3]] + [[π|3]] = [[4π|3]].
  a: |-
    t = [[π|3]]
    t = [[4π|3]]
  check: 'At t = [[π|3]]: sin t = [[√{3}|2]] and √{3} cos t = √{3}·[[1|2]] = [[√{3}|2]]. At t = [[4π|3]]: sin t = −[[√{3}|2]] and √{3} cos t = √{3}·(−[[1|2]]) = −[[√{3}|2]]. The sides match both times. The two answers are also exactly π apart, as tangent''s answers on one turn always are, because its period is half a turn.'
  visual:
    kind: quadrants
    params: {}
    caption: Tangent is positive in quadrants I and III, where sine and cosine have the same sign.
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/ladder/rung-1-almost-trivial-one-sine-against-one-cosine
- title: 'rung 2: move a term first, and the tangent comes out negative'
  q: Solve √{3} sin t + cos t = 0 for every t in [0, 2π).
  steps:
  - do: 'Say what it asks: find every angle on one turn that makes √{3} sin t + cos t equal to 0.'
    because: Solving means finding all the angles that make the equation true.
  - do: 'Subtract cos t from both sides: √{3} sin t = −cos t.'
    because: Now one sine term faces one cosine term, the shape that turns into tangent.
  - do: 'Test where cos t = 0. At t = [[π|2]]: √{3}·1 + 0 = √{3}, not 0. At t = [[3π|2]]: √{3}·(−1) + 0 = −√{3}, not 0.'
    because: These are the only angles a division by cos t could lose. Neither is a solution, so dividing is safe.
  - do: 'Divide both sides by √{3} cos t: tan t = −[[1|√{3}]].'
    because: On the left, √{3} sin t ÷ (√{3} cos t) leaves [[sin t|cos t]], which is tan t. On the right, −cos t ÷ (√{3} cos t) leaves −[[1|√{3}]].
  - do: 'Find the reference angle: tan [[π|6]] = [[1|2]] ÷ [[√{3}|2]] = [[1|√{3}]], so it is [[π|6]].'
    because: Dividing by [[√{3}|2]] is multiplying by [[2|√{3}]], and the 2s cancel. [[1|√{3}]] is the same number as [[√{3}|3]], the form your table may show.
  - do: 'Tangent is negative in quadrants II and IV: t = π − [[π|6]] = [[5π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
    because: There sine and cosine have opposite signs, so their quotient is negative. [[6π|6]] − [[π|6]] = [[5π|6]] and [[12π|6]] − [[π|6]] = [[11π|6]].
  a: |-
    t = [[5π|6]]
    t = [[11π|6]]
  check: 'At t = [[5π|6]]: sin t = [[1|2]] and cos t = −[[√{3}|2]], so √{3}·[[1|2]] − [[√{3}|2]] = 0. At t = [[11π|6]]: sin t = −[[1|2]] and cos t = [[√{3}|2]], so −[[√{3}|2]] + [[√{3}|2]] = 0. Both work, and they sit π apart, as tangent''s answers should.'
  visual:
    kind: unit_circle
    params:
      deg: 150
    caption: At 150° the point is [[1|2]] up and [[√{3}|2]] to the left, so √{3}·sin t and cos t cancel.
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/ladder/rung-2-move-a-term-first-and-the-tangent-comes-out-negative
- title: 'rung 3: the swap, then a common factor'
  q: Solve 2 cos²t + sin t = 2 for every t in [0, 2π).
  steps:
  - do: 'Say what it asks: find every angle on one turn that makes 2 cos²t + sin t equal to 2.'
    because: Every such angle is a solution on one turn, and we want them all.
  - do: 'cos²t is squared and sin t is alone, so keep sine and replace cos²t with (1 − sin²t): 2(1 − sin²t) + sin t = 2.'
    because: Subtracting sin²t from both sides of sin²t + cos²t = 1 gives cos²t = 1 − sin²t at every angle, so the answers do not change.
  - do: 'Multiply out: 2 − 2 sin²t + sin t = 2.'
    because: The 2 multiplies both pieces inside the parentheses.
  - do: 'Subtract 2 from both sides: −2 sin²t + sin t = 0. Multiply by −1: 2 sin²t − sin t = 0.'
    because: The zero-product rule needs a zero on one side, and multiplying by −1 keeps the same solutions.
  - do: 'Pull out the common factor sin t: sin t (2 sin t − 1) = 0.'
    because: 'Both terms contain sin t. Multiply back to check: sin t·2 sin t − sin t·1 = 2 sin²t − sin t.'
  - do: 'Set each factor to 0: sin t = 0, or 2 sin t − 1 = 0, which gives sin t = [[1|2]].'
    because: 'This finds the values of sine that make one factor zero. For the second, add 1 and divide by 2; plug back in: 2·[[1|2]] − 1 = 0.'
  - do: sin t = 0 at t = 0 and t = π.
    because: The height is 0 at the right and left ends of the circle. 2π is the same point as 0 and is not in [0, 2π).
  - do: 'sin t = [[1|2]]: the reference angle is [[π|6]], and sine is positive in quadrants I and II, so t = [[π|6]] and t = π − [[π|6]] = [[5π|6]].'
    because: sin [[π|6]] = [[1|2]], and the quadrant II angle is half a turn minus the reference angle.
  a: |-
    t = 0
    t = [[π|6]]
    t = [[5π|6]]
    t = π
  check: 'At t = 0: cos t = 1, so 2·1 + 0 = 2. At t = π: cos t = −1 and cos²t = 1, so 2·1 + 0 = 2. At t = [[π|6]]: cos²t = [[3|4]], so 2·[[3|4]] + [[1|2]] = [[3|2]] + [[1|2]] = 2. At t = [[5π|6]]: cos t = −[[√{3}|2]], so cos²t is [[3|4]] again and the total is 2 again. All four work.'
  visual:
    kind: unit_circle
    params:
      deg: 30
    caption: At 30° the height is [[1|2]] and cos t = [[√{3}|2]], so 2 cos²t + sin t = 2·[[3|4]] + [[1|2]] = 2.
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/ladder/rung-3-the-swap-then-a-common-factor
- title: 'rung 4: the same function in every term, so factor instead of dividing'
  q: Solve 2 sin t cos t = √{3} sin t for every t in [0, 2π).
  steps:
  - do: 'Say what it asks: find every angle on one turn where 2 sin t cos t equals √{3} sin t.'
    because: Each such angle is a solution, and a division could hide some of them.
  - do: 'Notice that sin t is a factor of both sides, and test where sin t = 0. At t = 0: 2·0·1 = 0 and √{3}·0 = 0. At t = π: 2·0·(−1) = 0 and √{3}·0 = 0. Both are solutions.'
    because: Dividing by sin t is not allowed where sin t = 0, and here those angles are solutions, so a division would lose them. Factor instead.
  - do: 'Subtract √{3} sin t from both sides: 2 sin t cos t − √{3} sin t = 0.'
    because: A zero on one side lets the zero-product rule work.
  - do: 'Pull out sin t: sin t (2 cos t − √{3}) = 0.'
    because: 'Both terms contain sin t. Multiply back to check: sin t·2 cos t − sin t·√{3} = 2 sin t cos t − √{3} sin t.'
  - do: 'First factor: sin t = 0 at t = 0 and t = π.'
    because: These are the two angles found in the test, now found by the method.
  - do: 'Second factor: 2 cos t − √{3} = 0 gives cos t = [[√{3}|2]].'
    because: 'This finds the value of cosine that makes the second factor zero: add √{3}, then divide by 2. Plug back in: 2·[[√{3}|2]] − √{3} = 0.'
  - do: 'cos t = [[√{3}|2]]: the reference angle is [[π|6]], and cosine is positive in quadrants I and IV, so t = [[π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
    because: cos [[π|6]] = [[√{3}|2]], and [[12π|6]] − [[π|6]] = [[11π|6]].
  a: |-
    t = 0
    t = [[π|6]]
    t = π
    t = [[11π|6]]
  check: 'At t = 0 and t = π, sin t = 0, so both sides are 0. At t = [[π|6]]: 2·[[1|2]]·[[√{3}|2]] = [[√{3}|2]] and √{3}·[[1|2]] = [[√{3}|2]]. At t = [[11π|6]]: 2·(−[[1|2]])·[[√{3}|2]] = −[[√{3}|2]] and √{3}·(−[[1|2]]) = −[[√{3}|2]]. All four work. Dividing by sin t would have left 2 cos t = √{3}, which finds only [[π|6]] and [[11π|6]] and misses 0 and π.'
  visual:
    kind: unit_circle
    params:
      deg: 180
    caption: At 180° the height sin t is 0, so every term with sin t in it is 0 and the two sides match.
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/ladder/rung-4-the-same-function-in-every-term-so-factor-instead-of-dividing
- title: 'rung 5: the swap gives a full quadratic with three answers'
  q: Solve 2 cos²t = 3 sin t + 3 for every t in [0, 2π).
  steps:
  - do: 'Say what it asks: find every angle on one turn where 2 cos²t equals 3 sin t + 3.'
    because: All such angles are the solutions on one turn.
  - do: 'Keep the lonely sine and replace cos²t with (1 − sin²t): 2(1 − sin²t) = 3 sin t + 3.'
    because: cos²t = 1 − sin²t at every angle, so no answer changes, and afterward sine is the only function left.
  - do: 'Multiply out: 2 − 2 sin²t = 3 sin t + 3.'
    because: The 2 multiplies both pieces inside the parentheses.
  - do: 'Add 2 sin²t to both sides and subtract 2 from both sides: 0 = 2 sin²t + 3 sin t + 1.'
    because: Moving every term to the right leaves a zero on the left and keeps the squared term positive; 3 − 2 = 1.
  - do: 'Write u for sin t and factor: 2u² + 3u + 1 = (2u + 1)(u + 1).'
    because: 'Multiply back to check: 2u·u + 2u·1 + 1·u + 1·1 = 2u² + 3u + 1.'
  - do: 'Set each factor to 0: 2u + 1 = 0 gives sin t = −[[1|2]], and u + 1 = 0 gives sin t = −1.'
    because: 'This finds the values of sine that make each factor zero. Plug back in: 2·(−[[1|2]]) + 1 = 0 and −1 + 1 = 0. Both values lie in [−1, 1], so both stay.'
  - do: sin t = −1 at t = [[3π|2]].
    because: The height is −1 only at the bottom of the circle.
  - do: 'sin t = −[[1|2]]: the reference angle is [[π|6]], and sine is negative in quadrants III and IV, so t = π + [[π|6]] = [[7π|6]] and t = 2π − [[π|6]] = [[11π|6]].'
    because: Below the x-axis the height is negative. [[6π|6]] + [[π|6]] = [[7π|6]] and [[12π|6]] − [[π|6]] = [[11π|6]].
  a: |-
    t = [[7π|6]]
    t = [[3π|2]]
    t = [[11π|6]]
  check: 'At t = [[3π|2]]: cos t = 0, so the left side is 0, and the right side is 3·(−1) + 3 = 0. At t = [[7π|6]]: cos t = −[[√{3}|2]], so 2 cos²t = 2·[[3|4]] = [[3|2]], and the right side is 3·(−[[1|2]]) + 3 = −[[3|2]] + 3 = [[3|2]]. At t = [[11π|6]]: cos²t is [[3|4]] and sin t is −[[1|2]] again, so both sides are [[3|2]]. All three work.'
  visual:
    kind: unit_circle
    params:
      deg: 270
    caption: 'At 270° the point is at the bottom of the circle: sin t = −1 and cos t = 0.'
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/ladder/rung-5-the-swap-gives-a-full-quadratic-with-three-answers
- title: 'rung 6, genuinely hard: both functions squared, solved two ways'
  q: Solve sin²t = 3 cos²t for every t in [0, 2π).
  steps:
  - do: 'Say what it asks: find every angle on one turn where the square of the sine is 3 times the square of the cosine.'
    because: Solving means finding all such angles.
  - do: 'Both functions are squared, so either one can be swapped. Replace sin²t with (1 − cos²t): 1 − cos²t = 3 cos²t.'
    because: sin²t = 1 − cos²t at every angle, and after the swap only cosine is left.
  - do: 'Add cos²t to both sides: 1 = 4 cos²t. Then subtract 1 from both sides and turn the equation around: 4 cos²t − 1 = 0.'
    because: This gathers the cos²t terms on one side and leaves a zero on the other.
  - do: 'Write u for cos t and factor: 4u² − 1 = (2u − 1)(2u + 1).'
    because: 'Multiply back to check: 4u² + 2u − 2u − 1 = 4u² − 1, since the middle terms cancel.'
  - do: 'Set each factor to 0: 2u − 1 = 0 gives cos t = [[1|2]], and 2u + 1 = 0 gives cos t = −[[1|2]].'
    because: 'This finds the values of cosine that make each factor zero. Plug back in: 2·[[1|2]] − 1 = 0 and 2·(−[[1|2]]) + 1 = 0.'
  - do: 'cos t = [[1|2]]: the reference angle is [[π|3]], and cosine is positive in quadrants I and IV, so t = [[π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
    because: cos [[π|3]] = [[1|2]], and [[6π|3]] − [[π|3]] = [[5π|3]].
  - do: 'cos t = −[[1|2]]: the reference angle is again [[π|3]], and cosine is negative in quadrants II and III, so t = π − [[π|3]] = [[2π|3]] and t = π + [[π|3]] = [[4π|3]].'
    because: Left of the y-axis the x coordinate is negative. [[3π|3]] − [[π|3]] = [[2π|3]] and [[3π|3]] + [[π|3]] = [[4π|3]].
  a: |-
    t = [[π|3]]
    t = [[2π|3]]
    t = [[4π|3]]
    t = [[5π|3]]
  check: 'Solve it the other way, with tangent. Where cos t = 0, at t = [[π|2]] and t = [[3π|2]], sin²t = 1 but 3 cos²t = 0, so dividing by cos²t loses nothing. Dividing gives tan²t = 3, because [[sin²t|cos²t]] is ([[sin t|cos t]])². Then tan²t − 3 = (tan t − √{3})(tan t + √{3}) = 0 (multiply back: tan²t + √{3} tan t − √{3} tan t − 3), so tan t = √{3} gives [[π|3]] and [[4π|3]], and tan t = −√{3} gives [[2π|3]] and [[5π|3]]. The same four angles. A spot check at t = [[2π|3]]: sin²t = [[3|4]] and 3 cos²t = 3·[[1|4]] = [[3|4]].'
  visual:
    kind: unit_circle
    params:
      deg: 240
    caption: 'At 240° the point is [[1|2]] to the left and [[√{3}|2]] down: sin²t = [[3|4]] and 3 cos²t = 3·[[1|4]] = [[3|4]].'
  id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/ladder/rung-6-genuinely-hard-both-functions-squared-solved-two-ways
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/flash/why-rewrite-an-equation-that-has
  q: Why rewrite an equation that has both sin t and cos t with an identity before you solve it?
  a: Your methods solve for one trigonometric function at a time, and sin t with cos t is two unknowns. An identity is true at every angle, so a swap with it removes one of the two and keeps the same solutions, like changing euros into dollars at a fixed rate so there is one kind of money to count.
- id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/flash/in-2-sin2t-3-cos
  q: In 2 sin²t + 3 cos t = 3, which function do you replace, and with what?
  a: |-
    Replace sin²t with (1 − cos²t) and keep the lonely cos t, because the identity sin²t + cos²t = 1 trades a square for a square.
    The parentheses make the 2 multiply both terms: 2(1 − cos²t) + 3 cos t = 3, and cosine is the only function left.
- id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/flash/how-do-you-solve-sin-t
  q: How do you solve sin t = √{3} cos t on [0, 2π)?
  a: |-
    First test t = [[π|2]] and t = [[3π|2]], where cos t = 0, since a division by cos t would lose them if they were solutions. There sin t is 1 or −1 while √{3} cos t is 0, so neither works.
    Then divide both sides by cos t: tan t = √{3}.
    The reference angle is [[π|3]], and tangent is positive in quadrants I and III.
    t = [[π|3]]
    t = [[4π|3]]
- id: trigonometry/trigonometric-equations/rewriting-with-an-identity-first/flash/in-2-sin-t-cos-t
  q: In 2 sin t cos t = sin t on [0, 2π), why factor out sin t instead of dividing both sides by it?
  a: |-
    Nothing can be divided by zero, so dividing by sin t throws away t = 0 and t = π, where sin t = 0, and both are solutions. Factoring keeps them:
    2 sin t cos t − sin t = 0, so sin t (2 cos t − 1) = 0
    sin t = 0 gives t = 0 and t = π
    cos t = [[1|2]] gives t = [[π|3]] and t = [[5π|3]]
```
