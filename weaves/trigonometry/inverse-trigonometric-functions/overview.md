---
id: "5b67b39b-c49e-53a0-8d95-4fa5a1d87940"
slug: overview
title: Inverse trigonometric functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - why-a-trig-function-needs-its-domain-cut-before-it-can-have-an-inverse
  - the-inverse-sine
  - the-inverse-cosine
  - the-inverse-tangent
  - exact-values-by-the-sign-and-the-quadrant
  - a-function-and-its-inverse-undo-each-other-with-conditions
  - mixing-the-functions-with-a-right-triangle
  - inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers
---

# Inverse trigonometric functions

## The story

This unit runs sine, cosine and tangent backward: you start with a number and look for the angle. Because each trig function repeats, many angles share one value, so the unit first cuts each graph down to a piece that never repeats; the one angle that piece gives for a number is the principal value. With those cuts in place you meet the inverse sine, the inverse cosine and the inverse tangent, and a four-step way to find exact values from the special angles, the sign of the input and the quadrant. Then the functions are put together, one inside another, where they undo each other only under conditions, and inside a right triangle. The unit ends at the calculator, which shows the principal value and never the other answers.

## In picture-book words

```quarry-eli5
text: |-
  Picture a Ferris wheel with a radius of 1 that turns counterclockwise. Your seat starts on the right, level with the hub at the center. Turn the wheel through an angle: the sine of that angle is your height above the hub, the cosine is how far right of the hub you sit, and the tangent is how steep the spoke to your seat is. Below the hub or left of it counts as negative. This unit asks the question backward, the job of an **inverse function**: you hear a height and want the angle. But every lap passes most heights twice, and the laps never end, so many angles fit.

  So everyone agrees to watch one stretch where each value shows up once: a **restricted domain**. The one angle there that fits is the **principal value**. The **inverse sine** watches the climb up the right side, from −[[π|2]] at the bottom to [[π|2]] at the top. The **inverse cosine** watches the ride across the top, from 0 at the right end to π at the left. The **inverse tangent** watches the climb without its two ends, where the spoke has no run. For an exact value, a special angle gives the size of the turn, and the sign picks the side: below the hub for a negative sine or tangent, left of it for a negative cosine.

  Start from a height, find the agreed seat at that height and read its height: you get your height back whenever the wheel reaches it. Start from a seat, read its height and find the agreed seat: you get your own seat back only if you were on the agreed stretch. Your height, your distance right of the hub and the spoke make a right triangle. So by the Pythagorean theorem, a seat on the climb at height [[3|5]] sits [[4|5]] right of the hub: its cosine, found without naming the angle. A calculator names only the agreed seat. For every angle in a full lap, you find the twin seat at the same height yourself; only the very top and the very bottom have no twin.
visual:
  kind: unit_circle
  params:
    deg: 30
    label: seat
  caption: 'The seat after a 30° turn sits at height [[1|2]], since y = sin θ, and the inverse sine runs the other way: from the height [[1|2]] back to the 30° turn.'
```

## The plan

```quarry-plan
know:
- 'The three ranges, the stretches every principal value comes from: arcsin x lies in [−[[π|2]], [[π|2]]], arccos x lies in [0, π], and arctan x lies in (−[[π|2]], [[π|2]]) with both ends left out. In degrees: −90° to 90°, 0° to 180°, and strictly between −90° and 90°. These are agreements, not results, so nothing rebuilds them: know them cold.'
- 'What the notation means: sin⁻¹ x, also written arcsin x, is the one angle in that range whose sine is x. In symbols, y = sin⁻¹ x means sin y = x with y in the range. The same goes for cos⁻¹ x and tan⁻¹ x inside their own ranges. The −1 means "run it backward", not "one over": sin⁻¹ x is not [[1|sin x]].'
rebuild:
- Why each trig function is cut first. An inverse function hands each output back to the one input that made it, so no two inputs may share an output. On a graph, that is the horizontal line test, and a function that passes it is a one-to-one function. Sine, cosine and tangent repeat, so each fails until it is cut to a restricted domain, the same stretch its inverse uses as its range. Rebuild this from the Ferris wheel, where most heights come twice a lap; there is nothing here to memorize.
- The domains and the asymptotes. The inverse sine and inverse cosine take only inputs from −1 to 1, because a sine or a cosine is a height or a left-right position on a wheel of radius 1, so arcsin 2 has no value. The inverse tangent takes every real number, because the spoke can have any steepness. As the spoke tilts toward straight up, its steepness grows past any number while the angle never reaches [[π|2]]; toward straight down the same happens with negative numbers and −[[π|2]]. So the graph of arctan creeps toward its horizontal asymptotes, y = [[π|2]] and y = −[[π|2]], without touching them. Read all of this off the wheel instead of memorizing it.
- 'The sign rules arcsin(−x) = −arcsin x, arctan(−x) = −arctan x and arccos(−x) = π − arccos x. Rebuild them from the ranges rather than memorizing three formulas: a negative input sends the inverse sine and the inverse tangent below the hub, the same size of turn taken the other way, and it sends the inverse cosine left of the hub on the top half, a turn of π minus the reference angle.'
- 'Exact values in four steps. (1) Drop any minus sign from the input. (2) Find the reference angle r: the special angle from 0 to [[π|2]] whose sine, cosine or tangent (the one being undone) is that number. (3) Let the sign pick the side: r for a zero or positive input; for a negative input, −r with arcsin or arctan (below the hub: quadrant IV, or straight down for arcsin(−1)) and π − r with arccos (left of the hub: quadrant II, or the left end for arccos(−1)). (4) Check that the angle lies in the range and gives the input back. For arccos(−[[√{2}|2]]): r = [[π|4]], and the input is negative, so the answer is π − [[π|4]] = [[3π|4]].'
- 'When a function and its inverse cancel. Number to angle to number always works: sin(arcsin x) = x for every x from −1 to 1, because arcsin x is an angle whose sine is x (for other x there is no value). Angle to number to angle works only on the range: arcsin(sin x) = x only when x already lies in [−[[π|2]], [[π|2]]], because the inverse sine answers only from its range; for any other x, the answer is the angle in that range with the same sine. Cosine works the same way with [0, π]. Rebuild both cases from the range instead of memorizing them. Example: arcsin(sin [[5π|6]]) = arcsin [[1|2]] = [[π|6]], not [[5π|6]].'
- Mixing functions with a right triangle. For cos(arcsin a), let θ = arcsin a; draw θ in the quadrant its range and the sign of a allow; label the opposite side and the hypotenuse from a (for a = [[3|5]], 3 and 5), with a minus sign on a leg that points left or down; find the third side from adj² + opp² = hyp²; then read the ratio the outside function asks for, here [[4|5]]. The letter version, cos(arcsin x) = √{1 − x²}, comes out of the same triangle with opposite side x and hypotenuse 1, so do not memorize it.
- 'Every answer in one lap from one key press. Press the key on the number without its minus sign to get the reference angle α. The answers on [0, 2π) are the angles among α, π − α, π + α and 2π − α that sit in quadrants where the function has the sign you need. When the number is 0, or 1 or −1 for sine or cosine, the answers sit on the axes instead: keep each different angle of the four that lies in [0, 2π) and solves the equation. Rebuild the four from the wheel instead of memorizing them: α past the right end, α short of the left end, α past the left end, and α short of a full lap.'
- How many answers to expect in one lap. A level line at height k (for sine) or an upright line at left-right position k (for cosine) crosses the wheel twice when −1 < k < 1, touches it once when k = 1 or k = −1, and misses it when k > 1 or k < −1. A line through the hub meets the wheel at two opposite seats for any steepness, so tan t = k always has two answers. Count first, then hunt.
sheet:
- 'Domain and range: arcsin takes [−1, 1] and gives [−[[π|2]], [[π|2]]]; arccos takes [−1, 1] and gives [0, π]; arctan takes (−∞, ∞) and gives (−[[π|2]], [[π|2]]), with horizontal asymptotes y = −[[π|2]] and y = [[π|2]].'
- 'Negative inputs: arcsin(−x) = −arcsin x; arctan(−x) = −arctan x; arccos(−x) = π − arccos x.'
- 'Backward values, sine: arcsin 0 = 0, arcsin [[1|2]] = [[π|6]], arcsin [[√{2}|2]] = [[π|4]], arcsin [[√{3}|2]] = [[π|3]], arcsin 1 = [[π|2]].'
- 'Backward values, cosine: arccos 1 = 0, arccos [[√{3}|2]] = [[π|6]], arccos [[√{2}|2]] = [[π|4]], arccos [[1|2]] = [[π|3]], arccos 0 = [[π|2]], arccos(−1) = π.'
- 'Backward values, tangent: arctan 0 = 0, arctan [[√{3}|3]] = [[π|6]], arctan 1 = [[π|4]], arctan √{3} = [[π|3]].'
- 'Radians and degrees: [[π|6]] = 30°, [[π|4]] = 45°, [[π|3]] = 60°, [[π|2]] = 90°, π = 180°.'
- 'Undoing: sin(arcsin x) = x and cos(arccos x) = x for −1 ≤ x ≤ 1; arcsin(sin x) = x only for −[[π|2]] ≤ x ≤ [[π|2]]; arccos(cos x) = x only for 0 ≤ x ≤ π; otherwise answer with the angle in the range that has the same value.'
- 'Triangle: sin θ = [[opp|hyp]], cos θ = [[adj|hyp]], tan θ = [[opp|adj]], adj² + opp² = hyp²; a leg pointing left or down is negative; cos(arcsin x) = √{1 − x²} for −1 ≤ x ≤ 1.'
- 'Every answer on [0, 2π): α = the key pressed on the number without its minus sign; try α, π − α, π + α and 2π − α (in degrees α, 180° − α, 180° + α, 360° − α); keep the ones in quadrants with the right sign: sine positive in I and II, cosine positive in I and IV, tangent positive in I and III; for 0, and for 1 or −1 with sine or cosine, keep instead each different one in [0, 2π) that solves the equation.'
- 'How many on [0, 2π): sin t = k or cos t = k has two answers when −1 < k < 1, one when k = 1 or k = −1, none when k > 1 or k < −1; tan t = k has two for every k.'
- 'Calculator: set degrees or radians before pressing sin⁻¹, cos⁻¹ or tan⁻¹ (check: sin⁻¹ 0.5 shows 30 in degrees, about 0.5236 in radians); the screen shows only the principal value.'
devices:
- 'For the ranges: **sine and tangent climb, cosine crosses the top.** On the Ferris wheel, the inverse sine reads the climb up the right side, from the bottom (−90°) to the top (90°). The inverse tangent reads the same climb but never sits at the very bottom or top, where the spoke has no run. The inverse cosine reads the ride across the top, from the right end (0°) to the left end (180°). Each stretch is half a lap.'
- 'For the notation: **arc means angle.** Read arcsin x as "the arc whose sine is x". On a wheel of radius 1, the arc your seat travels is as long as the turn measured in radians, so what comes out is an angle. The −1 sits on the function''s name and means backward; one over sine is written (sin x)⁻¹ or [[1|sin x]].'
```

## Refreshers

```quarry-refresh
title: The special angles on the unit circle
plain: 'Picture a Ferris wheel with radius 1 and its hub at (0, 0). You board at the far right, (1, 0), and the wheel turns counterclockwise through an angle θ (theta). Where your seat stops, its left-right position x is cos θ, its height y is sin θ, and tan θ = [[y|x]]. Three stops carry the special numbers: [[π|6]] (30°) puts the seat at ([[√{3}|2]], [[1|2]]), [[π|4]] (45°) at ([[√{2}|2]], [[√{2}|2]]), and [[π|3]] (60°) at ([[1|2]], [[√{3}|2]]); 0 and [[π|2]] give (1, 0) and (0, 1). The four quarters of the plane are the quadrants, numbered I to IV counterclockwise from the upper right. Every other special stop mirrors one of these into another quadrant: same two numbers, new signs. A negative angle turns the wheel clockwise.'
steps:
- 'The question: find cos([[5π|6]]), sin([[5π|6]]) and tan([[5π|6]]). In plain words, stop the wheel at [[5π|6]] and read the seat''s position.'
- 'Locate the angle: π is [[6π|6]], so [[5π|6]] = π − [[π|6]]. The seat stops [[π|6]] short of the half turn, in quadrant II, the upper left quarter.'
- 'Name the special stop it mirrors: the gap between the seat and the nearest part of the x-axis is [[π|6]], and the seat at [[π|6]] is at ([[√{3}|2]], [[1|2]]). So the two numbers to use are [[√{3}|2]] and [[1|2]].'
- 'Choose the signs from the quadrant: in quadrant II the seat is left of the hub, so x is negative, and above the hub, so y is positive. The seat is at (−[[√{3}|2]], [[1|2]]).'
- 'Read off two answers: cos([[5π|6]]) = −[[√{3}|2]], because cosine is the x-coordinate, and sin([[5π|6]]) = [[1|2]], because sine is the y-coordinate.'
- 'Divide for the third: tan([[5π|6]]) = [[1|2]] ÷ (−[[√{3}|2]]) = [[1|2]] × (−[[2|√{3}]]) = −[[1|√{3}]] = −[[√{3}|3]], because dividing by a fraction is multiplying by its flip, and multiplying top and bottom by √{3} clears the root from the bottom.'
- 'Check against the picture: a seat above the hub and to its left has a positive height and a negative left-right position, so a negative tangent makes sense.'
why: 'Why are the coordinates the cosine and the sine? Take a seat in Quadrant I and drop a line from it straight down to the x-axis. That makes a right triangle whose hypotenuse is the radius, 1, and whose legs are x and y. SOH-CAH-TOA gives cos θ = [[adjacent|hypotenuse]] = [[x|1]] = x and sin θ = [[opposite|hypotenuse]] = [[y|1]] = y. For every other angle the wheel itself is the definition: cos θ is the seat''s x and sin θ is its y, signs and all. Why do the other quadrants reuse the same numbers? Fold the picture across the y-axis or the x-axis: the triangle keeps its side lengths, |x| and |y|, and its angle at the hub becomes the reference angle, the sharp angle to the x-axis. SOH-CAH-TOA on the reference angle gives the sizes, and the quadrant gives the signs. The seat is always 1 from the hub, so x² + y² = 1 and cos²θ + sin²θ = 1 for every angle.'
tryit:
- q: Find cos([[4π|3]]) and sin([[4π|3]]).
  a: |-
    cos([[4π|3]]) = −[[1|2]]
    sin([[4π|3]]) = −[[√{3}|2]]
    [[4π|3]] = π + [[π|3]] lands in quadrant III, where both coordinates are negative.
  id: trigonometry/inverse-trigonometric-functions/refresh/the-special-angles-on-the-unit-circle/try/find-cos-4-3-and-sin-4-3
- q: Find tan([[7π|4]]).
  a: |-
    tan([[7π|4]]) = −1
    [[7π|4]] = 2π − [[π|4]] lands in quadrant IV at ([[√{2}|2]], −[[√{2}|2]]), and [[y|x]] = −1.
  id: trigonometry/inverse-trigonometric-functions/refresh/the-special-angles-on-the-unit-circle/try/find-tan-7-4
- q: Find sin(−[[π|3]]).
  a: |-
    sin(−[[π|3]]) = −[[√{3}|2]]
    Turning [[π|3]] clockwise lands in quadrant IV at ([[1|2]], −[[√{3}|2]]).
  id: trigonometry/inverse-trigonometric-functions/refresh/the-special-angles-on-the-unit-circle/try/find-sin-3
visual:
  kind: unit_circle
  params:
    deg: 150
    coords: true
    label: "5π/6"
  caption: 'The seat at [[5π|6]] mirrors the seat at [[π|6]] across the y-axis: the legs are still [[√{3}|2]] and [[1|2]] long, and the left one now counts as negative.'
counter:
- wrong: sin([[5π|6]]) = −[[1|2]], because the angle is past [[π|2]].
  why: Past [[π|2]] the seat moves to the left of the hub, which makes x, the cosine, negative. The seat is still above the hub, so its height stays positive.
  right: sin([[5π|6]]) = [[1|2]]; the negative one is cos([[5π|6]]) = −[[√{3}|2]].
- wrong: sin([[π|3]]) = [[1|2]].
  why: At 60° the seat is high on the wheel, so its height is the larger of the two numbers. [[1|2]] = 0.5, while [[√{3}|2]] ≈ 0.87 (rounded).
  right: sin([[π|3]]) = [[√{3}|2]] and cos([[π|3]]) = [[1|2]].
tips:
- 'All Silver Tea Cups: counterclockwise from the upper right, All three of sine, cosine and tangent are positive in quadrant I, only Sine in II, only Tangent in III, only Cosine in IV.'
- 'Steep angle, tall seat: at [[π|3]] the larger number, [[√{3}|2]], is the height; at [[π|6]] the larger number is the left-right position.'
- 'To place an angle with 6, 4 or 3 on the bottom, compare it with π or 2π: [[2π|3]] = π − [[π|3]] sits in quadrant II, [[5π|4]] = π + [[π|4]] in quadrant III, [[11π|6]] = 2π − [[π|6]] in quadrant IV.'
remind:
- skill: Dividing fractions
  text: 'Multiply by the flip of the second fraction: [[1|2]] ÷ [[√{3}|2]] = [[1|2]] × [[2|√{3}]] = [[1|√{3}]].'
- skill: Clearing a root from the bottom
  text: 'Multiply top and bottom by the root: [[1|√{3}]] = [[√{3}|√{3} × √{3}]] = [[√{3}|3]], because √{3} × √{3} = 3.'
id: trigonometry/inverse-trigonometric-functions/refresh/the-special-angles-on-the-unit-circle
```

```quarry-refresh
title: Reflecting a graph over the line y = x
plain: 'A function is a machine: one input goes in, one output comes out. Its inverse is the same machine run backward: feed in the output and get back the input. On a graph, every point (a, b) swaps its two numbers and becomes (b, a). Picture the graph drawn in wet ink, then fold the paper along the diagonal line y = x, the line through (0, 0), (1, 1) and (2, 2): each point prints onto its mirror image, with its coordinates swapped. The trouble comes when two inputs share an output. Run backward, that output would have to return two different inputs, like a vending machine button that drops two different snacks, and a function is not allowed to do that.'
steps:
- 'The question: take the points of y = x² at x = −2, −1, 0, 1 and 2, reflect them over the line y = x, and decide whether the reflection is a function.'
- 'Find the points by squaring each input, because the rule is y = x²: (−2, 4), (−1, 1), (0, 0), (1, 1) and (2, 4).'
- 'Swap the numbers in each pair, because reflecting over y = x trades x and y: (4, −2), (1, −1), (0, 0), (1, 1) and (4, 2).'
- 'Look for a repeated first number: the input 1 now has two outputs, −1 and 1, and the input 4 has two outputs, −2 and 2. A function gives each input one output, so this reflection is not a function.'
- 'Find the cause on the original graph: the horizontal line y = 1 crosses y = x² twice, at x = −1 and at x = 1. A horizontal line that hits twice turns, after the swap, into a vertical line that hits twice.'
- 'Repair it by keeping part of the graph: keep only the inputs x ≥ 0. The points (0, 0), (1, 1) and (2, 4) swap to (0, 0), (1, 1) and (4, 2), and no input repeats. That reflection is the graph of y = √{x}, and you can check it: √{4} = 2.'
why: Why swap? If the machine sends a to b, the backward machine must send b to a, so the point (a, b) becomes (b, a). Why is that a reflection over y = x? Points on that line have equal coordinates, so swapping leaves them in place, and every other point jumps to the matching spot on the far side, the same distance from the line. Why does the horizontal line test matter? Two points at the same height share an output. After the swap they share an input, which a function forbids.
tryit:
- q: The points (0, 1), (2, 3) and (5, −1) lie on the graph of a function. Write the points of its reflection over the line y = x.
  a: |-
    (1, 0), (3, 2) and (−1, 5)
    Each point keeps its two numbers and swaps their order.
  id: trigonometry/inverse-trigonometric-functions/refresh/reflecting-a-graph-over-the-line-y-x/try/the-points-0-1-2-3
- q: A horizontal line crosses a graph at (−2, 5) and at (4, 5). Can the reflection of the whole graph over y = x be a function?
  a: |-
    No
    The two points become (5, −2) and (5, 4), so the input 5 would have two outputs.
  id: trigonometry/inverse-trigonometric-functions/refresh/reflecting-a-graph-over-the-line-y-x/try/a-horizontal-line-crosses-a-graph
visual:
  kind: graph
  params:
    fn: square
    xr:
    - -3
    - 5
    yr:
    - -3
    - 5
    compare:
      fn: line
      m: 1
      c: 0
    points:
    - - -1
      - 1
      - (−1, 1)
    - - 1
      - 1
      - (1, 1)
    - - 2
      - 4
      - (2, 4)
    - - 4
      - 2
      - (4, 2)
  caption: Folding along the dashed line y = x sends (2, 4) to (4, 2). The points (−1, 1) and (1, 1) sit at the same height, so after the swap they would share the input 1.
counter:
- wrong: 'To undo y = x², reflect over the x-axis: (2, 4) becomes (2, −4).'
  why: 'That changes the sign of the output. It does not run the machine backward: the backward machine should take 4 and give back 2.'
  right: 'Swap the coordinates: (2, 4) becomes (4, 2).'
- wrong: f^{−1}(4) means [[1|f(4)]].
  why: The −1 is a label meaning run backward, not a power. For f(x) = x² with x ≥ 0, [[1|f(4)]] = [[1|16]], but the input that gives 4 is 2.
  right: f^{−1}(4) = 2, because f(2) = 4.
tips:
- 'To check a swapped point, run it forward: (4, 2) belongs on the inverse because the original machine sends 2 to 4.'
- 'A flat line that crosses twice means no inverse yet: keep a piece of the graph that every flat line crosses at most once, then swap.'
remind:
- skill: The vertical line test
  text: A graph is a function when no vertical line crosses it twice. The line x = 1 passes through both (1, −1) and (1, 1), so a graph holding both points is not a function.
id: trigonometry/inverse-trigonometric-functions/refresh/reflecting-a-graph-over-the-line-y-x
```

```quarry-refresh
title: Interval notation and the two kinds of bracket
plain: 'An interval is an unbroken stretch of the number line, like the stretch of highway between two exits. Interval notation writes it in shorthand: the left end, a comma, the right end, wrapped in brackets. The bracket on each side tells you whether that end belongs. A square bracket, [ or ], means the end is included, like a ride open to ages 13 to 19 with both ages allowed. A round bracket, ( or ), means you may come as close as you like to that end but never stand on it. Infinity, ∞, always gets a round bracket, because it is a direction, not a number you can land on.'
steps:
- 'The question: write the numbers x with −1 ≤ x ≤ 1, and then the numbers y with −[[π|2]] < y < [[π|2]], as intervals.'
- 'Read the first inequality: x lies between −1 and 1, and the bar under each ≤ means x may equal that end. Both ends belong.'
- 'Write the smaller end first, then the larger, with a square bracket at each included end: [−1, 1].'
- 'Read the second: y lies between −[[π|2]] and [[π|2]], and each < has no bar, so y may not equal either end. Neither end belongs.'
- 'Write it with round brackets at both ends: (−[[π|2]], [[π|2]]).'
- 'Check one number in each, to see the brackets at work: 1 is in [−1, 1] because the square bracket includes it, while [[π|2]] is not in (−[[π|2]], [[π|2]]) because the round bracket leaves it out.'
why: 'Interval notation is a convention: a short code for a long sentence, agreed on so that everyone reads it the same way. The square bracket has corners you can lean against, so its end is held; the round bracket curves away, so its end is never reached. Mixing them up changes the set. [0, π] contains π and (0, π) does not, and later in this unit that one number decides whether an answer is allowed.'
tryit:
- q: Write −3 < x ≤ 5 as an interval.
  a: |-
    (−3, 5]
    −3 is left out, so its bracket is round; 5 is included, so its bracket is square.
  id: trigonometry/inverse-trigonometric-functions/refresh/interval-notation-and-the-two-kinds-of-bracket/try/write-3-x-5
- q: Write 0 ≤ y ≤ π as an interval.
  a: |-
    [0, π]
    Both ends are included.
  id: trigonometry/inverse-trigonometric-functions/refresh/interval-notation-and-the-two-kinds-of-bracket/try/write-0-y
- q: Write all real numbers as an interval.
  a: |-
    (−∞, ∞)
    Neither end is a number you can reach, so both brackets are round.
  id: trigonometry/inverse-trigonometric-functions/refresh/interval-notation-and-the-two-kinds-of-bracket/try/write-all-real-numbers-as-an
- q: Is [[π|2]] in the interval (0, π)? Is π?
  a: |-
    [[π|2]] is in it, because 0 < [[π|2]] < π.
    π is not, because the round bracket leaves that end out.
  id: trigonometry/inverse-trigonometric-functions/refresh/interval-notation-and-the-two-kinds-of-bracket/try/is-2-in-the-interval-0
visual:
  kind: number_line
  params:
    lo: -1
    hi: 1
    lo_closed: true
    hi_closed: true
    marks:
    - - -1
      - −1
    - - 0
      - "0"
    - - 1
      - "1"
    notation: true
  caption: 'Filled dots at −1 and 1 mean both ends belong, which the notation writes with square brackets: [−1, 1].'
counter:
- wrong: '[−1, ∞]'
  why: ∞ is not a number on the line, so it cannot be included.
  right: '[−1, ∞)'
- wrong: (5, −3] for the numbers above −3 and up to 5
  why: Interval notation reads left to right, smaller end first; written backward it describes nothing.
  right: (−3, 5]
tips:
- 'The bar under ≤ turns into the corners of the square bracket: both mean the end is included.'
- Filled dot in the picture, square bracket in the notation; open dot, round bracket.
remind:
- skill: Reading an inequality
  text: '−1 ≤ x ≤ 1 says x is at least −1 and at most 1: the numbers −1, 0, 0.5 and 1 all qualify, and 1.2 does not.'
id: trigonometry/inverse-trigonometric-functions/refresh/interval-notation-and-the-two-kinds-of-bracket
```

## Vocabulary

```quarry-vocab
- term: one-to-one function
  plain: A function in which no two inputs share an output, so every output comes from exactly one input. Only a one-to-one function can be run backward without confusion.
  like: A coat check where each ticket number belongs to exactly one coat.
  example: 'y = x³ is one-to-one: the output 8 comes only from 2. y = x² is not: the output 4 comes from 2 and from −2.'
  visual:
    kind: mapping
    params:
      pairs:
      - - -1
        - -1
      - - 1
        - 1
      - - 2
        - 8
      ok: true
    caption: Under y = x³ each output receives exactly one arrow, so every arrow can be turned around.
  id: trigonometry/inverse-trigonometric-functions/term/one-to-one-function
- term: horizontal line test
  plain: 'A picture check for one-to-one: if some horizontal line crosses a graph more than once, two inputs share an output and the function has no inverse as it stands.'
  like: Sliding a level ruler up a graph and watching for a double hit.
  example: The line y = [[1|2]] crosses y = sin x at x = [[π|6]] and at x = [[5π|6]], so sine fails the test.
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -6.2832
      - 6.2832
      yr:
      - -1.5
      - 1.5
      compare:
        fn: line
        m: 0
        c: 0.5
      points:
      - - 0.5236
        - 0.5
        - π/6
      - - 2.618
        - 0.5
        - "5π/6"
    caption: The dashed line y = [[1|2]] crosses the sine wave again and again; two of the crossings are at [[π|6]] and [[5π|6]].
  id: trigonometry/inverse-trigonometric-functions/term/horizontal-line-test
- term: restricted domain
  plain: A smaller set of inputs chosen on purpose, keeping only a piece of the graph that passes the horizontal line test, so the function gets an inverse.
  like: Trimming a looping road to one stretch that never doubles back.
  example: Sine with its inputs cut to [−[[π|2]], [[π|2]]] rises from −1 to 1 and reaches each height in between exactly once.
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -1.5708
      - 1.5708
      yr:
      - -1.5
      - 1.5
      marks:
      - domain
      - range
    caption: Cut to [−[[π|2]], [[π|2]]], the sine graph climbs from −1 to 1 without repeating a height; the shaded shadows show the domain and the range.
  id: trigonometry/inverse-trigonometric-functions/term/restricted-domain
- term: inverse function
  plain: 'The function that runs another one backward: if f sends a to b, the inverse f^{−1} sends b back to a. Its graph is the mirror image across the line y = x.'
  like: 'Retracing your steps home: the same path, walked in the opposite direction.'
  example: If f(x) = 2x + 1, then f(3) = 7, so f^{−1}(7) = 3.
  visual:
    kind: compose
    params:
      x: "3"
      inner: 'f: double, then add 1'
      mid: "7"
      outer: 'f^{−1}: subtract 1, then halve'
      out: "3"
    caption: f turns 3 into 7, and the inverse takes 7 straight back to 3.
  id: trigonometry/inverse-trigonometric-functions/term/inverse-function
- term: principal value
  plain: The one answer an inverse trig function gives, picked by an agreed rule from the infinitely many angles that share a sine, cosine or tangent. Principal means main.
  like: A building has many doors, but its street address names one main entrance.
  example: sin x = [[1|2]] for x = [[π|6]], [[5π|6]], [[13π|6]] and many more, but the principal value, arcsin([[1|2]]), is [[π|6]].
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -1.5708
      - 7.854
      yr:
      - -1.5
      - 1.5
      compare:
        fn: line
        m: 0
        c: 0.5
      points:
      - - 0.5236
        - 0.5
        - π/6, principal
      - - 2.618
        - 0.5
        - "5π/6"
      - - 6.8068
        - 0.5
        - "13π/6"
    caption: Many angles have sine [[1|2]]; the principal value, [[π|6]], is the one that lies between −[[π|2]] and [[π|2]].
  id: trigonometry/inverse-trigonometric-functions/term/principal-value
- term: inverse sine (arcsin)
  plain: The function that takes a number from −1 to 1 and gives back the angle from −[[π|2]] to [[π|2]] whose sine is that number. Written arcsin x or sin^{−1} x; said ark-SINE.
  like: 'A height-to-angle machine: give it a height on the unit circle, and it gives back the turn.'
  example: arcsin(−[[1|2]]) = −[[π|6]], because sin(−[[π|6]]) = −[[1|2]] and −[[π|6]] lies between −[[π|2]] and [[π|2]].
  visual:
    kind: unit_circle
    params:
      deg: -30
      coords: true
      label: −π/6
    caption: The point at −[[π|6]] sits [[1|2]] below the x-axis, so its sine is −[[1|2]].
  id: trigonometry/inverse-trigonometric-functions/term/inverse-sine-arcsin
- term: inverse cosine (arccos)
  plain: The function that takes a number from −1 to 1 and gives back the angle from 0 to π whose cosine is that number. Written arccos x or cos^{−1} x; said ark-KOH-sine.
  like: 'A left-right-to-angle machine: give it a left-right position on the unit circle, and it gives back the turn.'
  example: arccos(−1) = π, because cos π = −1 and π lies in [0, π], end included.
  visual:
    kind: unit_circle
    params:
      deg: 180
      coords: true
      label: π
    caption: The point at π is (−1, 0), as far left as the circle goes, so its cosine is −1.
  id: trigonometry/inverse-trigonometric-functions/term/inverse-cosine-arccos
- term: inverse tangent (arctan)
  plain: The function that takes any real number and gives back the angle strictly between −[[π|2]] and [[π|2]] whose tangent is that number. Written arctan x or tan^{−1} x; said ark-TAN-jent.
  like: 'A steepness-to-angle machine: tell it how steep a ramp is, and it gives the ramp''s angle.'
  example: arctan(1) = [[π|4]], because a ramp that rises 1 for every 1 across makes a 45° angle, and tan([[π|4]]) = 1.
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: "1"
        adj: "1"
    caption: Rise 1 over run 1 gives tan θ = 1, and the angle θ is [[π|4]].
  id: trigonometry/inverse-trigonometric-functions/term/inverse-tangent-arctan
- term: reference angle
  plain: The angle between an angle's ending side and the nearest part of the x-axis, always from 0 to [[π|2]]. Angles with the same reference angle share the same trig values, up to sign.
  like: How far a clock hand sits from the nearer of the 3 and the 9.
  example: '[[7π|6]] = π + [[π|6]] has reference angle [[π|6]], so sin([[7π|6]]) = −sin([[π|6]]) = −[[1|2]], negative because quadrant III lies below the x-axis.'
  visual:
    kind: unit_circle
    params:
      deg: 210
      coords: true
      label: "7π/6"
    caption: 'The point at [[7π|6]] sits [[π|6]] past the negative x-axis: that gap is the reference angle, and in quadrant III both legs count as negative.'
  id: trigonometry/inverse-trigonometric-functions/term/reference-angle
```
