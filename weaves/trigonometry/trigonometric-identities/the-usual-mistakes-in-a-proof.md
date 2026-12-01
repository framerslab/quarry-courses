---
id: e99941a9-b13f-56ec-bf66-debb3cbc1504
slug: the-usual-mistakes-in-a-proof
title: The usual mistakes in a proof
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The usual mistakes in a proof

## In plain words

Picture a friend who tells you every outfit looks great, even the shirt with a ketchup stain. Their praise tells you nothing, because they would say it no matter what. Some moves in a proof behave like that friend: they can take a false line and hand back a true one. Call such a move a **one-way step**, because you can walk forward through it but cannot count on walking back. After a one-way step, a true line proves nothing about the line before it. This lesson shows the three usual mistakes: starting from the claim and working both sides as if you were solving an equation, squaring both sides, and dividing by something that can be zero. For each one you will see it fool you, then the safe move to make instead.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'Mistake 1, working both sides from the claim: a proof only if every step walks back.'
  - 'Mistake 2, squaring both sides: 3 ≠ −3, yet 3² = (−3)².'
  - 'Mistake 3, dividing by what can be 0: 3 · 0 = 5 · 0, yet 3 ≠ 5.'
  - 'Safe: start from one side, rewrite it, end at the other.'
  - 'Memory device: one side, no squares, no zeros.'
caption: The three usual mistakes with the reason each fails, on one card for the cheat sheet.
```

## Why it works

A proof has to lead from facts you already trust to the claim. An argument that starts from the claim and works both sides runs the other way: it shows that the claim leads to something true. False claims do that too: from the false 3 = −3, squaring gives the true 9 = 9. So such an argument proves the claim only once every step has been shown to walk back, from the true line to the claim, with any angle where a step cannot walk back checked on its own. Squaring cannot be walked back when the two sides may differ in sign, because a number and its negative have the same square. Dividing by zero has no answer, so it cannot undo a multiplication by zero: 3 · 0 = 5 · 0, yet 3 ≠ 5. Rewriting one side never starts from the claim, so it has nothing to walk back.

## The rule

A proof of an identity leads from facts already known to the claim. The method of this course starts from one side alone and changes only that side, one known identity or algebra move at a time, until it becomes the other side.
An argument that starts from the whole claim and does the same thing to both sides shows only where the claim leads. It becomes a proof once every step is shown to walk back, with any angle where a step cannot walk back checked on its own. Squaring both sides walks back only where the two sides are known to have the same sign. Multiplying both sides by an expression does not walk back where that expression is 0, and dividing both sides by it is not possible there.

## How to do it

1. Pick the more complicated side of the claim. It is the only side you will change.
2. Write that side alone as your first line, with no equals sign and no other side yet.
3. Change it one step at a time, with an identity you name or an algebra move: combining fractions, factoring, or multiplying one fraction's top and bottom by the same expression.
4. Before you cancel, check that the factor sits in both the top and the bottom of one fraction.
5. Do not square, multiply or divide the two sides of the claim: each of those moves starts from the claim and needs a walk-back check that this method never needs.
6. Stop when your line is exactly the other side. If you are stuck, test an angle: two different values there mean the claim is false and no proof exists.

## Table

```quarry-table
head:
- The move
- Why it tempts you
- Why it fails
- Do this instead
rows:
- - Starting from the claim and working both sides
  - It is how you solve an equation.
  - It shows only where the claim leads, and a false claim can also reach a true line such as 1 = 1. It is a proof only if every step can be walked back.
  - Start from one side and turn it into the other.
- - Squaring both sides
  - It removes a square root and keeps equal sides equal.
  - "3 and −3 have the same square, 9, so a true squared line cannot tell the signs apart."
  - Do not take a true squared line as proof of the claim. To judge the claim, test an angle where one side could be negative.
- - Dividing both sides by an expression that can be 0
  - It clears away a factor that both sides share.
  - 'Dividing by 0 has no answer: 3 · 0 = 5 · 0 is true, yet 3 = 5 is false.'
  - Rewrite one side; cancel a factor from the top and bottom of one fraction, which keeps the value wherever that fraction is defined, since its bottom is not 0 there.
```

## Worked example

```quarry-example
title: Repairing an argument that works both sides
q: |-
  Someone wants to show that [[sin²t|1 − cos t]] − cos t = 1 is an identity and writes:
  Line 1: [[sin²t|1 − cos t]] − cos t = 1
  Line 2: [[sin²t|1 − cos t]] = 1 + cos t (add cos t to both sides)
  Line 3: sin²t = (1 + cos t)(1 − cos t) (multiply both sides by 1 − cos t)
  Line 4: sin²t = 1 − cos²t (multiply out)
  Line 5: sin²t + cos²t = 1 (add cos²t to both sides), which is true.
  They stop there. Say what the five lines show when read from top to bottom, what has to be checked before they count as a proof, and then write a proof that starts from one side.
steps:
- do: 'Say what the question asks: what the five lines show as written, what they still need, and a proof from one side.'
  because: A proof is judged by how its lines are built, not only by whether the last line is true.
- do: 'Read Line 1: it is the whole claim, left side = right side.'
  because: The argument starts from the claim, the very thing to be shown, so the lines under it show where the claim leads.
- do: 'Read Lines 2, 3 and 5: each does the same thing to both sides (adds cos t, multiplies by 1 − cos t, adds cos²t).'
  because: 'Doing the same thing to both sides is how you solve an equation. Each such step says: if the line above is true, the line below is true.'
- do: 'Say what the lines show from top to bottom: if the claim is true, then sin²t + cos²t = 1. A true last line does not by itself make the first line true.'
  because: 'False starts can reach true finishes too: squaring the false 3 = −3 gives the true 9 = 9.'
- do: 'Check whether every step can be walked back, from Line 5 up to Line 1: subtracting cos²t undoes Line 5, Line 4 only rewrites the right side of Line 3, dividing by 1 − cos t undoes Line 3, and subtracting cos t undoes Line 2.'
  because: Dividing by 1 − cos t is allowed here because 1 − cos t is the bottom of the claim's left side, so it is not 0 at any angle where the claim's sides are defined. With this check written down, the lines read from bottom to top are a proof; without it they are not.
- do: 'Now the method that needs no such check. Start from the left side alone: [[sin²t|1 − cos t]] − cos t.'
  because: It is the more complicated side; the right side, 1, has nothing to rewrite.
- do: 'Replace sin²t with 1 − cos²t: = [[1 − cos²t|1 − cos t]] − cos t.'
  because: The Pythagorean identity sin²t + cos²t = 1 gives sin²t = 1 − cos²t, so the value stays the same.
- do: 'Factor the top as a difference of squares: = [[(1 − cos t)(1 + cos t)|1 − cos t]] − cos t.'
  because: "1 − cos²t has the shape a² − b² with a = 1 and b = cos t, and a² − b² = (a − b)(a + b)."
- do: 'Cancel the factor 1 − cos t from the top and the bottom: = 1 + cos t − cos t.'
  because: Wherever the left side makes sense, its bottom 1 − cos t is not 0, so dividing top and bottom by it keeps the value. This is canceling inside one fraction, not dividing both sides.
- do: 'Combine: 1 + cos t − cos t = 1, which is the right side.'
  because: cos t − cos t = 0, and every line equals the one before it, so the left side equals the right side.
a: |-
  Read from top to bottom, the five lines show only that if the claim is true, then sin²t + cos²t = 1.
  To count as a proof they need a check that every step can be walked back. Here each one can, at every angle where the claim's sides are defined, because 1 − cos t is not 0 at those angles. With that check written down, the lines read from bottom to top are a proof.
  A proof from one side, with nothing to walk back: [[sin²t|1 − cos t]] − cos t = [[1 − cos²t|1 − cos t]] − cos t = [[(1 − cos t)(1 + cos t)|1 − cos t]] − cos t = 1 + cos t − cos t = 1.
check: 'Test two angles. At t = 90°: sin 90° = 1 and cos 90° = 0, so the left side is [[1|1 − 0]] − 0 = 1. At t = 60°: sin²60° = [[3|4]] and 1 − cos 60° = [[1|2]], so [[3|4]] ÷ [[1|2]] = [[3|2]] and [[3|2]] − [[1|2]] = 1. Both equal the right side, 1, as an identity must; the tests can only catch a false claim, and the chain from one side is the proof.'
visual:
  kind: note
  params:
    lines:
    - '[[sin²t|1 − cos t]] − cos t'
    - = [[1 − cos²t|1 − cos t]] − cos t
    - = [[(1 − cos t)(1 + cos t)|1 − cos t]] − cos t
    - = 1 + cos t − cos t
    - = 1
  caption: 'A proof from one side reads top to bottom: the left side first, the right side last, each line equal to the one above.'
id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/example
```

## The trap

The most common mistake is writing the claim as the first line and then doing the same thing to both sides until a true line appears. It feels like solving an equation, but it starts from the very thing you are proving, and the same moves can carry a false claim to a true line, so the true line proves the claim only if every step can be walked back. Start from one side alone and turn it into the other.

## Other ways to see it

```quarry-ways
- label: As a story
  text: 'If it rained last night, the street is wet. You step outside and the street is wet. Did it rain? Maybe, or maybe a sprinkler ran. A wet street fits rain without proving it. Working both sides argues the same way: if the claim is true, then 1 = 1; 1 = 1 is true; so the claim is true? A true ending fits the claim without proving it.'
- label: With small numbers
  text: 'Start from a claim you know is false, 3 = −3. Square both sides: 9 = 9, which is true. Start from another false claim, 3 = 5. Multiply both sides by 0: 0 = 0, true again. Both times a false start reached a true finish, so a true finish, by itself, says nothing about the start.'
- label: As a picture
  text: 'On the graph of y = x², the height above 3 and the height above −3 are both 9. Two starts, one finish. Standing at height 9, you cannot tell which start you came from. A one-way step does that to a proof: the finish stops telling you where you began.'
  visual:
    kind: squares
    params: {}
    caption: The curve is at the same height above a number and above its negative, so squaring forgets which side of 0 you started on.
- label: Rule of thumb
  text: 'Ask of every step: could I walk it back and land exactly where I was? Squaring: not unless you know the two sides have the same sign, since 9 could have come from 3 or from −3. Dividing by something that is 0: no, the step has no answer to walk back from. Rewriting one side with an identity: nothing needs walking back, because every line equals the one before it.'
- label: Why one side is safe
  text: Each line of a proof from one side swaps an expression for another that equals it at every angle where both are defined, by an identity already shown. A chain of equal things, left side = A = B = right side, makes the left side equal the right side wherever every line is defined. The chain never starts from the claim, so no step has to be walked back.
```

## Ways to say and write it

```quarry-forms
words: 'A one-way step: a move you cannot count on walking back.'
sentence: A one-way step is a move that can turn a false line into a true one, so a true line after it tells you nothing about the line before it.
math:
- "3 ≠ −3, yet 3² = (−3)² = 9"
- "3 ≠ 5, yet 3 · 0 = 5 · 0 = 0"
- A = B gives A² = B², but A² = B² gives only A = B or A = −B
analogy: 'Rounding prices to the nearest dollar: a 2.80 price and a 3.20 price both become 3 dollars, so a receipt that says 3 dollars cannot tell you which price it was.'
visual:
  kind: mapping
  params:
    pairs:
    - - "3"
      - "9"
    - - −3
      - "9"
    - - "2"
      - "4"
    - - −2
      - "4"
    ok: true
  caption: Each number and its negative land on the same square, so from 9 alone you cannot tell whether you began at 3 or at −3.
```

## Strategy

```quarry-strategy
title: Checking a proof for the three mistakes
steps:
- Read the first line. A proof by this course's method starts with one side of the claim alone. An argument that starts from the whole claim is a proof only if every step can be walked back.
- Go line by line. Each line should come from the one above by rewriting one side with a named identity or an algebra move.
- Mark every step that squares, multiplies or divides both sides.
- For a squaring step, test the claim at an angle where one side could be negative, such as 120°, 180° or 210°.
- For a dividing step, find every angle where the divisor is 0 and plug each one back in to confirm it; also check whether the Pythagorean identity makes the divisor 0 at every angle.
- If a test angle gives two different values, the claim is false and no proof can exist. If the claim survives, write a fresh proof from one side.
flow:
- ask: Does the first line hold the whole claim, left side = right side?
  "yes": The argument starts from the claim, so a true last line proves the claim only if every step can be walked back. Check each step, or start again from one side alone.
  "no": Go on.
- ask: Does any step square both sides?
  "yes": A true squared line can come from a false claim. Test an angle where one side could be negative, such as 180°.
  "no": Go on.
- ask: Does any step divide or multiply both sides by an expression?
  "yes": Find where that expression is 0. At those angles the step passes through 0 and cannot be walked back; if it is 0 at every angle, the step proves nothing.
  "no": Go on.
- ask: Does a step cancel a factor from the top and bottom of one fraction?
  "yes": 'That is allowed: the bottom is already not 0 wherever the fraction makes sense.'
  "no": Go on.
- ask: Does every line equal the one above it by a known identity, ending at the other side?
  "yes": The proof is sound.
  "no": Find the first line that does not follow and repair that step.
```

## Going further

```quarry-parts
- title: 'Mistake 1: working both sides'
  plain: Working both sides means writing the whole claim, left side = right side, as your first line, then doing the same thing to both sides until something true appears. Equations taught you that habit, so it feels right. Picture a detective who decides the butler did it, then shows that a guilty butler would fit the clues. The gardener might fit them too. The detective has shown the story is possible, not that it is true. A proof has to start from what you already trust. The method of this course starts from one side of the claim, which you then turn into the other side. An argument on both sides counts as a proof only after every step has been checked to run backwards, from the true line to the claim.
  facts:
  - 'What it looks like: the first line is the whole claim, and later lines change both sides at once.'
  - 'Why it proves nothing by itself: reaching a true line shows only that the claim leads there, and false claims can lead to true lines too. The true line proves the claim only if the steps can be reversed.'
  - 'What would repair it: a check that every step can be walked back, so that the true line leads to the claim. An angle where a step cannot be walked back is then checked on its own.'
  - 'Safe move: start from one side alone and write one chain, left side = ... = right side.'
  - 'Allowed on scratch paper: trying both sides to find an idea. In this course the proof you then write down starts from one side.'
  visual:
    kind: balance
    params:
      left: '[[1 + tan t|sec t]]'
      right: cos t + sin t
    caption: A balance scale pictures an equation you are told is true; a proof cannot take the balance for granted, because whether the two pans balance is the very question.
  example:
    title: From working both sides to a proof
    q: Someone wants to show that [[1 + tan t|sec t]] = cos t + sin t is an identity. They multiply both sides by sec t to get 1 + tan t = (cos t + sin t) · sec t, rewrite the right side as [[cos t + sin t|cos t]] = 1 + tan t, and stop because the two sides match. Say what this argument shows as written and what it leaves out, then write a proof that starts from one side.
    steps:
    - do: 'Say what the question asks: what the argument shows as written, what it leaves out, and a chain that starts at one side and ends at the other.'
      because: A proof is judged by its steps, not only by whether the last line looks right.
    - do: 'Look at the first move: it multiplies both sides of the claim by sec t, and the work ends at 1 + tan t = 1 + tan t.'
      because: That starts from the claim, so the matching lines show only that the claim leads to a true line. The move can be undone by dividing by sec t, which is never 0, but the argument does not say so, and saying so is what would make it a proof.
    - do: 'Start the proof from the left side alone: [[1 + tan t|sec t]].'
      because: It is the more complicated side; a fraction with sec t in the bottom has room to be rewritten.
    - do: 'Use the reciprocal identity sec t = [[1|cos t]]: the left side is (1 + tan t) ÷ [[1|cos t]].'
      because: A fraction bar means divide, and swapping sec t for [[1|cos t]] does not change the value.
    - do: 'Divide by [[1|cos t]] by multiplying by its flip: = (1 + tan t) · cos t.'
      because: Dividing by a fraction is multiplying by that fraction turned upside down, and [[1|cos t]] turned over is cos t.
    - do: 'Distribute cos t: = cos t + tan t · cos t.'
      because: Multiplying a sum by cos t multiplies each of its two terms by cos t.
    - do: 'Use the quotient identity tan t = [[sin t|cos t]]: tan t · cos t = [[sin t|cos t]] · cos t = sin t, so the line is cos t + sin t.'
      because: The cos t on top cancels the cos t in the bottom of that one fraction; wherever tan t makes sense, cos t is not 0.
    - do: The chain now ends at cos t + sin t, the right side.
      because: Every line equals the one before it, so the first line equals the last.
    a: |-
      As written it shows only that the claim leads to the true line 1 + tan t = 1 + tan t. It leaves out the walk back: multiplying both sides by sec t can be undone by dividing by sec t, which is never 0, and the argument has to say so to be a proof.
      A proof from one side, with nothing to walk back: [[1 + tan t|sec t]] = (1 + tan t) · cos t = cos t + tan t · cos t = cos t + sin t.
    check: 'At t = 60°: tan 60° = √{3} and sec 60° = 2, so the left side is [[1 + √{3}|2]], and the right side is cos 60° + sin 60° = [[1|2]] + [[√{3}|2]] = [[1 + √{3}|2]]. At t = 0°: the left side is [[1 + 0|1]] = 1 and the right side is 1 + 0 = 1. Both angles match.'
    visual:
      kind: note
      params:
        lines:
        - '[[1 + tan t|sec t]]'
        - = (1 + tan t) · cos t
        - = cos t + tan t · cos t
        - = cos t + sin t
      caption: One side at the top, the other at the bottom, and every line equal to the one above it.
    id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/parts/mistake-1-working-both-sides/example
  counter:
  - wrong: My work on both sides ended at a true line, and each step looks as if it could be undone, so I do not need to check.
    why: 'Looking is not checking. A step can be undone only where it loses nothing: a squaring can hide a minus sign, and a multiplication or a division by an expression fails wherever that expression is 0. Until every step has been checked at every angle of the claim, the work shows only where the claim leads.'
    right: Check every step and say so, or write one chain that starts from one side, reusing the identities your scratch work found.
  tips:
  - 'If your first line already has an equals sign with the other side on it, stop: you are working both sides, and every step would need a walk-back check.'
  - Scratch work on both sides can show you which identities to use; reuse them in a chain from one side.
- title: 'Mistake 2: squaring both sides'
  plain: 'Squaring is like printing a color photo in black and white. A red shirt and a green shirt can come out the same gray, and from the gray print you cannot tell which color it was. Squaring does that to signs: 3 and −3 both become 9. So when a squared line is true, the line before it may still be wrong by a minus sign. Square roots are where this tempts you, because squaring both sides makes the root disappear. A true squared line proves the unsquared claim only where both sides are known to have the same sign, so do not lean on it: test an angle where one side could be negative.'
  facts:
  - 'What it looks like: a step that turns A = B into A² = B².'
  - 'Why it fails: A² = B² is true when A = B and also when A = −B, so the squared line cannot tell which.'
  - 'With numbers: 3 ≠ −3, yet 3² = 9 and (−3)² = 9.'
  - 'Where it hides: claims with a square root, such as cos t = √{1 − sin²t}, which fails at 180°.'
  - 'Safe move: do not take a true squared line as proof of the claim; test the claim at an angle where one side could be negative, such as 120°, 180° or 210°.'
  - 'When it can be walked back: only where both sides are known to have the same sign, for example both 0 or more.'
  visual:
    kind: mapping
    params:
      pairs:
      - - −1
        - "1"
      - - "1"
        - "1"
      ok: true
    caption: At 180° the left side of cos t = √{1 − sin²t} is −1 and the right side is 1, two different numbers with the same square, which is how the squared line can be true while the claim is false.
  example:
    title: A square root claim that squaring seems to prove
    q: Someone says cos t = √{1 − sin²t} is an identity, because squaring both sides gives cos²t = 1 − sin²t, which is the Pythagorean identity. Is the claim an identity?
    steps:
    - do: 'Say what the question asks: is cos t equal to √{1 − sin²t} at every angle where both sides make sense?'
      because: 'That is what being an identity means. Here both sides make sense at every angle: sin²t is never more than 1, so 1 − sin²t is never below 0 and its square root exists.'
    - do: Flag the step that squares both sides.
      because: Squaring gives a number and its negative the same result, so a true squared line cannot show the unsquared claim is true.
    - do: Look for an angle where the two sides could disagree in sign. The right side is a square root, so it is never negative; pick an angle where cos t is negative, such as 180°.
      because: A negative number can never equal a number that is 0 or more.
    - do: 'Left side at 180°: cos 180° = −1.'
      because: The point on the unit circle at 180° is (−1, 0), and cos t is its x coordinate.
    - do: 'Right side at 180°: √{1 − sin²180°} = √{1 − 0²} = √{1} = 1.'
      because: sin 180° = 0 is the y coordinate of (−1, 0), and √{1} = 1 because the square root is the answer that is not negative.
    - do: 'Compare: −1 ≠ 1, so the claim fails at 180°.'
      because: One angle where both sides make sense and differ is enough to show a claim is not an identity.
    - do: 'Name what the true squared line does say: cos t is either √{1 − sin²t} or −√{1 − sin²t}, and at 180° it is the second.'
      because: A² = B² holds when A = B and also when A = −B; squaring threw away which one.
    a: |-
      No, it is not an identity: at t = 180°, cos t = −1 but √{1 − sin²t} = 1.
      The squaring step hid the minus sign.
    check: 'Try another angle where cos t is negative, t = 120°: cos 120° = −[[1|2]], and sin 120° = [[√{3}|2]] gives √{1 − [[3|4]]} = √{[[1|4]]} = [[1|2]], since [[1|2]] · [[1|2]] = [[1|4]]. Again −[[1|2]] ≠ [[1|2]]. At 60°, by contrast, both sides are [[1|2]], so testing only angles in the first quadrant would have missed the mistake.'
    visual:
      kind: unit_circle
      params:
        deg: 180
        label: (−1, 0)
      caption: At 180° the point is (−1, 0), so cos 180° = −1 is negative, and a square root never is.
    id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/parts/mistake-2-squaring-both-sides/example
  counter:
  - wrong: √{cos²t} = cos t at every angle.
    why: 'A square root is never negative, but cos t can be: at 180°, √{(−1)²} = √{1} = 1, not −1.'
    right: √{cos²t} equals cos t only at angles where cos t ≥ 0; at angles where cos t < 0 it equals −cos t.
  tips:
  - When a claim has a square root on one side, find an angle where the other side is negative and test there first.
  - A true squared line tells you the two sides are equal or opposite, never which one.
- title: 'Mistake 3: dividing by an expression that can be zero'
  plain: 'Sharing 6 cookies among 3 friends gives each friend 2. Sharing them among 0 friends has no answer: nobody is there to receive them. Dividing by zero never has an answer. The trouble in a proof is that zero can wear a disguise. An expression such as sin t, cos t or 1 − cos t equals 0 at some angles, and sin²t + cos²t − 1 equals 0 at every angle. Dividing both sides by such an expression divides by zero at those angles, and that can turn a true line into a false one.'
  facts:
  - 'What it looks like: a step that turns E · A = E · B into A = B by dividing both sides by E.'
  - 'Why it fails: where E = 0, the line E · A = E · B reads 0 = 0, which is true for any A and B, so it gives no reason for A = B.'
  - 'With numbers: 3 · 0 = 5 · 0 is true, yet 3 = 5 is false.'
  - 'Where zero hides, from 0° to 360°: sin t = 0 at 0°, 180° and 360°; cos t = 0 at 90° and 270°; 1 − cos t = 0 at 0° and 360°, since 1 − cos 0° = 1 − 1 = 0; sin²t + cos²t − 1 = 0 at every angle.'
  - 'The same trap from the other end: multiplying both sides by an expression that can be 0 makes the line true at those angles whatever came before.'
  - 'Allowed: canceling a factor shared by the top and bottom of one fraction, because that bottom is already not 0 wherever the fraction makes sense.'
  visual:
    kind: divzero
    params:
      "n": 6
    caption: Six shared among 3, 2 and 1 groups gives 2, 3 and 6, but among 0 groups there is no answer, so no proof step may divide by something that equals 0.
  example:
    title: A zero in disguise
    q: 'Someone writes: the line (sin²t + cos²t − 1) · sin t = (sin²t + cos²t − 1) · cos t is true for every t, so dividing both sides by sin²t + cos²t − 1 shows that sin t = cos t for every t. Find the mistake.'
    steps:
    - do: 'Say what the question asks: find the step where true lines turn into a false one.'
      because: 'sin t = cos t cannot hold at every angle: at t = 0°, sin 0° = 0 and cos 0° = 1.'
    - do: 'Work out the bracket: sin²t + cos²t − 1 = 1 − 1 = 0, at every t.'
      because: The Pythagorean identity says sin²t + cos²t = 1 at every angle.
    - do: 'Read the first line again with the bracket replaced: 0 · sin t = 0 · cos t, that is 0 = 0.'
      because: Zero times any number is 0. The line is true, but it says nothing about sin t or cos t.
    - do: So the step that divides both sides by sin²t + cos²t − 1 divides by 0, at every angle.
      because: The bracket equals 0 everywhere, and dividing by 0 has no answer.
    - do: 'Conclude: the division is the mistake; the true first line cannot be divided down to sin t = cos t.'
      because: 'A multiplication by 0 cannot be undone: 3 · 0 = 5 · 0 is true, yet 3 ≠ 5.'
    a: |-
      The mistake is dividing by sin²t + cos²t − 1, which equals 0 at every angle.
      The first line only says 0 = 0, and sin t = cos t is false: at t = 0°, 0 ≠ 1.
    check: 'At t = 30°: the bracket is [[1|4]] + [[3|4]] − 1 = 1 − 1 = 0, the zero in disguise, while sin 30° = [[1|2]] and cos 30° = [[√{3}|2]] are different, so the ending is false at 30° as well.'
    visual:
      kind: unit_circle
      params:
        deg: 30
      caption: At 30° the two legs have different lengths, sin 30° = [[1|2]] and cos 30° = [[√{3}|2]], so sin t = cos t fails there.
    id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/parts/mistake-3-dividing-by-an-expression-that-can-be-zero/example
  counter:
  - wrong: Dividing both sides by cos t is safe, because cos t is not 0 at most angles.
    why: At 90° and 270°, cos t = 0, so the step divides by zero there and proves nothing about those angles.
    right: Rewrite one side, and cancel only a factor in the top and bottom of one fraction. A division of both sides holds only at the angles where the divisor is not 0, and every other angle then needs its own check.
  tips:
  - Before dividing by an expression, plug in 0°, 90°, 180° and 270°, where sine or cosine is 0, and see whether it becomes 0.
  - If the Pythagorean identity turns an expression into 1 − 1, it is a zero in disguise at every angle.
```

## Common mistakes

```quarry-counter
- wrong: I started from the claim and ended at 1 = 1, so the claim is proved.
  why: "1 = 1 is true no matter where you started. The false claim 3 = −3 also reaches a true line, 9 = 9, after squaring."
  right: Start from one side and change it, step by step, into the other side; or show that every step you took can be walked back at every angle of the claim.
- wrong: Squaring both sides keeps them equal, so it is a safe step.
  why: 'It keeps equal sides equal, but it also makes unequal sides equal: 3 ≠ −3, yet 3² = (−3)². A true squared line cannot tell you which happened.'
  right: A true squared line does not prove the unsquared claim unless both sides are known to have the same sign. To judge a claim with a square root, test an angle where one side could be negative.
- wrong: Canceling 1 − cos t in [[(1 − cos t)(1 + cos t)|1 − cos t]] divides by an expression that can be 0, so it is not allowed.
  why: The factor sits in the bottom of that fraction, so at every angle where the fraction makes sense it is already not 0. Dividing the top and bottom by the same number that is not 0 keeps the value.
  right: Cancel a factor shared by the top and bottom of one fraction; do not divide both sides of the claim by an expression at an angle where it is 0.
- wrong: Multiplying by a conjugate multiplies both sides, so it breaks the one-side rule.
  why: Multiplying the top and bottom of one fraction by the same expression multiplies that side by 1, and the other side is never touched.
  right: Multiply one fraction's top and bottom by the conjugate; the two sides of the claim are left as they are.
- wrong: So doing the same thing to both sides is always wrong, even when solving an equation.
  why: Solving starts from an equation you are told is true and looks for the angles that make it so; doing the same thing to both sides is the right tool there.
  right: Both sides when solving an equation; one side when proving an identity.
```

## Tips

- Memory device for the safe habit: **one side, no squares, no zeros**. Start from one side, do not square both sides, do not divide by an expression that can be 0.
- Read the first line of any proof. If it already shows both sides of the claim joined by an equals sign, the argument is working both sides, and every step then needs a walk-back check.
- To catch a squaring mistake, test an angle outside the first quadrant, such as 120°, 180° or 210°: inside the first quadrant every sine and cosine is positive, so sign errors hide.
- Before you divide, find every angle where the expression is 0: set it equal to 0 and solve. Start with 0°, 90°, 180° and 270°, where sine or cosine is 0, but do not stop there: sin t − cos t is 0 at 45° and 225°. If the Pythagorean identity turns it into 1 − 1, it is 0 at every angle.
- Scratch work on both sides is fine for finding the idea. The proof you write down starts from one side and reuses the identities you found.
- A test angle can show a claim is false, never that it is true: a match at 60° is a good sign, and a proof needs an argument that covers every angle, such as the chain from one side.

## Reminders

```quarry-remind
- skill: The Pythagorean identity
  text: sin²t + cos²t = 1 at every angle, so sin²t = 1 − cos²t; at t = 30°, [[1|4]] + [[3|4]] = 1.
- skill: What sin²t means
  text: 'sin²t means (sin t)²: sin²30° = ([[1|2]])² = [[1|4]].'
- skill: Difference of squares
  text: a² − b² = (a − b)(a + b), so 1 − cos²t = (1 − cos t)(1 + cos t); with numbers, 1 − 3² = (1 − 3)(1 + 3) = −8.
- skill: Squaring a negative
  text: 'A negative times a negative is positive: (−3)² = (−3) · (−3) = 9, the same as 3² = 9.'
- skill: A square root is never negative
  text: '√{a} means the number, 0 or more, whose square is a: √{9} = 3, not −3, even though (−3)² = 9.'
- skill: Dividing by a fraction
  text: 'Multiply by its flip: [[3|4]] ÷ [[1|2]] = [[3|4]] × [[2|1]] = [[6|4]] = [[3|2]].'
- skill: Multiplying fractions
  text: 'Tops times tops, bottoms times bottoms: [[√{2}|2]] · [[√{2}|2]] = [[2|4]] = [[1|2]], since √{2} · √{2} = 2.'
- skill: Canceling a common factor
  text: 'A factor in both the top and the bottom of one fraction cancels: [[3 · 5|3]] = 5, allowed because the bottom 3 is not 0.'
- skill: Points on the unit circle
  text: 'The point at angle t is (cos t, sin t): at 180° it is (−1, 0), so cos 180° = −1 and sin 180° = 0; at 90° it is (0, 1).'
- skill: One test angle
  text: 'One angle where the two sides differ shows a claim is not an identity: sin t = cos t holds at 45° but fails at 0°, where sin 0° = 0 and cos 0° = 1.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: a false start and a true finish'
  q: 'What is wrong with this argument: 4 = −4, so squaring both sides gives 16 = 16, which is true, so 4 = −4.'
  steps:
  - do: 'Say what the question asks: find the step that lets a false start look proved.'
    because: "4 = −4 is false, so some step of the argument must be unsound."
  - do: 'Check the start: 4 and −4 sit on opposite sides of 0 on the number line, so 4 = −4 is false.'
    because: Two numbers are equal only when they are the same point on the line.
  - do: 'Square each side: 4² = 4 · 4 = 16 and (−4)² = (−4) · (−4) = 16.'
    because: A negative times a negative is positive.
  - do: The squared line 16 = 16 is true although the start was false. So the unsound step is the last one, which reads the true 16 = 16 as proof of 4 = −4.
    because: Squaring sends a number and its negative to the same result, so a true squared line cannot be walked back to the line before it.
  a: The last step, which walks back through the squaring. Squaring took the false 4 = −4 to the true 16 = 16, and 4 and −4 have the same square, so the true finish proves nothing about the start.
  check: 'Try to walk back from 16 = 16 by taking the square root of each side: √{16} = 4 on both sides, which gives 4 = 4, not 4 = −4, so the minus sign is lost for good.'
  visual:
    kind: mapping
    params:
      pairs:
      - - "4"
        - "16"
      - - −4
        - "16"
      ok: true
    caption: Two arrows end at 16, so from 16 alone you cannot tell whether the start was 4 or −4.
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/ladder/rung-1-almost-trivial-a-false-start-and-a-true-finish
- title: 'rung 2: dividing by zero, with numbers'
  q: 'What is wrong with this argument: 7 · 0 = 2 · 0 is true, so dividing both sides by 0 gives 7 = 2.'
  steps:
  - do: 'Say what the question asks: find the step that turned a true line into the false 7 = 2.'
    because: "7 and 2 are different numbers, so 7 = 2 is false."
  - do: 'Check the first line: 7 · 0 = 0 and 2 · 0 = 0, so it reads 0 = 0, which is true.'
    because: Zero times any number is 0.
  - do: 'Look at the next step: it divides both sides by 0.'
    because: Dividing by 0 has no answer, the way sharing among 0 groups cannot be done.
  - do: So the division is the mistake.
    because: The first line stays true with any two numbers in place of 7 and 2, so it cannot single out 7 = 2.
  a: |-
    Dividing both sides by 0.
    The line 7 · 0 = 2 · 0 is true for every pair of numbers, so it gives no reason for 7 = 2.
  check: 'Swap in other numbers: 100 · 0 = 1 · 0 is also true, yet 100 ≠ 1, so a line of the form A · 0 = B · 0 holds for every A and B and cannot lead to A = B.'
  visual:
    kind: divzero
    params:
      "n": 12
    caption: Twelve shared among 3, 2 and 1 groups gives 4, 6 and 12, but among 0 groups there is no answer at all.
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/ladder/rung-2-dividing-by-zero-with-numbers
- title: 'rung 3: squaring hides a minus sign'
  q: Someone claims that cos t and −cos t are the same number at every angle, because their squares, cos²t and (−cos t)², are the same number at every angle. Is the claim right?
  steps:
  - do: 'Say what the question asks: is cos t equal to −cos t at every angle?'
    because: An identity has to hold at every angle where both sides make sense, and here both sides make sense at every angle.
  - do: 'Flag the squaring step: (−cos t)² = cos²t is true, but it says nothing about cos t and −cos t themselves.'
    because: 'A negative times a negative is positive, so squaring wipes out the minus sign: two numbers with the same square can still be opposites.'
  - do: 'Test t = 0°: cos 0° = 1, so the left side is 1 and the right side is −1.'
    because: The point at 0° on the unit circle is (1, 0), and cos t is its x coordinate.
  - do: 'Compare: 1 ≠ −1, so the claim fails at 0°.'
    because: One angle where both sides make sense and differ is enough to show a claim is not an identity.
  a: |-
    No: at t = 0°, cos t = 1 but −cos t = −1, so cos t = −cos t is not an identity.
    Squaring made a false claim look true.
  check: 'Test a second angle, t = 180°: cos 180° = −1, so the left side is −1 and the right side is 1, and again they differ.'
  visual:
    kind: unit_circle
    params:
      deg: 0
      label: (1, 0)
    caption: At 0° the point is (1, 0), so cos 0° = 1 while −cos 0° = −1.
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/ladder/rung-3-squaring-hides-a-minus-sign
- title: 'rung 4: a square root claim with secant'
  q: Someone claims sec t = √{1 + tan²t} is an identity, because squaring both sides gives sec²t = 1 + tan²t, a Pythagorean identity. Is it an identity?
  steps:
  - do: 'Say what the question asks: is sec t equal to √{1 + tan²t} at every angle where both sides make sense?'
    because: Both sides need cos t ≠ 0, since sec t = [[1|cos t]] and tan t = [[sin t|cos t]], so the test angle must avoid 90° and 270°.
  - do: Flag the squaring step.
    because: A true squared line can come from a false claim.
  - do: 'The right side is a square root, so it is never negative. Look where sec t is negative: sec t = [[1|cos t]] has the sign of cos t, so pick 180°, where cos t = −1.'
    because: "1 divided by a negative number is negative."
  - do: 'Left side at 180°: sec 180° = [[1|cos 180°]] = [[1|−1]] = −1.'
    because: This is the reciprocal identity, with cos 180° = −1, the x coordinate of (−1, 0).
  - do: 'Right side at 180°: tan 180° = [[sin 180°|cos 180°]] = [[0|−1]] = 0, so √{1 + 0²} = √{1} = 1.'
    because: This is the quotient identity, and 0 divided by any number that is not 0 is 0.
  - do: 'Compare: −1 ≠ 1, so the claim fails at 180°.'
    because: Both sides make sense at 180° and differ there.
  a: |-
    No: at t = 180°, sec t = −1 but √{1 + tan²t} = 1.
    The squared line is an identity; the claim is not.
  check: 'At t = 120°: cos 120° = −[[1|2]], so sec 120° = −2; tan 120° = [[√{3}|2]] ÷ (−[[1|2]]) = −√{3}, so tan²120° = (−√{3})² = 3 and √{1 + 3} = √{4} = 2. Again −2 ≠ 2.'
  visual:
    kind: note
    params:
      lines:
      - sec 180° = [[1|−1]] = −1
      - tan 180° = [[0|−1]] = 0
      - √{1 + 0²} = √{1} = 1
      - −1 ≠ 1
    caption: The square root side can never be negative, so it loses wherever sec t < 0.
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/ladder/rung-4-a-square-root-claim-with-secant
- title: 'rung 5: a sound proof that only looks risky'
  q: |-
    Someone proves [[3|1 − sin t]] = [[3 + 3 sin t|cos²t]] like this:
    [[3|1 − sin t]] = [[3|1 − sin t]] · [[1 + sin t|1 + sin t]] = [[3 + 3 sin t|1 − sin²t]] = [[3 + 3 sin t|cos²t]].
    Does the proof make any of the three mistakes?
  steps:
  - do: 'Say what the question asks: check the proof for working both sides, squaring both sides, and dividing by an expression that can be 0.'
    because: If none of the three appears and every line is a true rewrite, the proof is sound.
  - do: 'Look at the first line: it is the left side alone, not the whole claim.'
    because: So the proof works on one side; the right side appears only at the end.
  - do: 'Look at the second line: it multiplies the top and the bottom of that one fraction by 1 + sin t, the conjugate of 1 − sin t.'
    because: '[[1 + sin t|1 + sin t]] is 1 wherever 1 + sin t is not 0, and multiplying by 1 changes how the side looks, not its value. The other side of the claim is never touched.'
  - do: 'Check where 1 + sin t is 0 in one turn: only at 270°, since 1 + sin 270° = 1 + (−1) = 0. There cos 270° = 0, so the right side''s bottom is 0 and that angle is not part of the claim.'
    because: The claim only covers angles where both sides make sense, so no angle that counts is lost.
  - do: 'Check the third line: the top is 3(1 + sin t) = 3 + 3 sin t, and the bottom is (1 − sin t)(1 + sin t) = 1 − sin²t.'
    because: Distribute the 3 over the sum; the bottom is a difference of squares, (a − b)(a + b) = a² − b² with a = 1 and b = sin t.
  - do: 'Check the last line: 1 − sin²t is replaced by cos²t.'
    because: The Pythagorean identity sin²t + cos²t = 1 gives cos²t = 1 − sin²t.
  - do: Nothing squared both sides and nothing divided both sides; every line equals the one before it.
    because: So none of the three mistakes appears.
  a: |-
    No mistake: the proof is sound.
    It starts from one side, and the conjugate step multiplies one fraction by a form of 1, not both sides of the claim.
  check: 'At t = 30°: the left side is 3 ÷ (1 − [[1|2]]) = 3 ÷ [[1|2]] = 6. The right side is (3 + [[3|2]]) ÷ [[3|4]], where 3 + [[3|2]] = [[6|2]] + [[3|2]] = [[9|2]], so it is [[9|2]] × [[4|3]] = [[36|6]] = 6. The two sides match.'
  visual:
    kind: note
    params:
      lines:
      - 'Allowed: multiply one fraction by [[1 + sin t|1 + sin t]], a form of 1'
      - 'Not allowed: multiply both sides of the claim'
    caption: The conjugate step changes how one side looks, not its value, so it is not working both sides.
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/ladder/rung-5-a-sound-proof-that-only-looks-risky
- title: 'rung 6, genuinely hard: a zero hiding at one angle'
  q: |-
    At t = 45°, sin t = cos t. Someone starts there and writes:
    Line 1: sin t = cos t
    Line 2: sin²t = sin t cos t (multiply both sides by sin t)
    Line 3: sin²t − cos²t = sin t cos t − cos²t (subtract cos²t from both sides)
    Line 4: (sin t − cos t)(sin t + cos t) = cos t (sin t − cos t) (factor each side)
    Line 5: sin t + cos t = cos t (divide both sides by sin t − cos t)
    Line 6: sin t = 0 (subtract cos t from both sides)
    But sin 45° = [[√{2}|2]], not 0. Which step is wrong?
  steps:
  - do: 'Say what the question asks: every line came from the one above, so find the first line that is false at 45°; the step into it is the mistake.'
    because: A sound step never leads from a true line to a false one.
  - do: 'Line 1 at 45°: sin 45° = cos 45° = [[√{2}|2]], so it is true.'
    because: 'The point at 45° on the unit circle is ([[√{2}|2]], [[√{2}|2]]): its two coordinates are equal.'
  - do: 'Line 2: sin²45° = [[√{2}|2]] · [[√{2}|2]] = [[2|4]] = [[1|2]], and sin 45° cos 45° is the same product, [[1|2]], so it is true.'
    because: Tops times tops and bottoms times bottoms, with √{2} · √{2} = 2.
  - do: 'Line 3: cos²45° = [[1|2]] as well, so the left side is [[1|2]] − [[1|2]] = 0 and the right side is [[1|2]] − [[1|2]] = 0, so it is true.'
    because: Subtracting the same number from two equal numbers keeps them equal.
  - do: 'Line 4: the left side is Line 3''s left side factored as a difference of squares, and the right side is Line 3''s right side with the common factor cos t pulled out, so both sides still equal 0 and it is true.'
    because: Factoring rewrites an expression without changing its value.
  - do: 'Line 5 at 45°: the left side is [[√{2}|2]] + [[√{2}|2]] = [[2√{2}|2]] = √{2}, and the right side is [[√{2}|2]], so it is false.'
    because: Two halves of √{2} make a whole √{2}, which is twice the right side.
  - do: 'So the step from Line 4 to Line 5 is the mistake: it divides both sides by sin t − cos t, and at 45° that is [[√{2}|2]] − [[√{2}|2]] = 0.'
    because: 'Line 1 said sin t = cos t, so sin t − cos t was 0 from the start: a zero in disguise.'
  a: |-
    The step from Line 4 to Line 5: it divides both sides by sin t − cos t, which is 0 at 45°.
    Lines 1 to 4 are true at 45°; Line 5 is the first false one.
  check: 'Write Line 4 at 45° with its zero showing: 0 · √{2} = [[√{2}|2]] · 0, that is 0 = 0. Dividing 0 = 0 by 0 is the move from rung 2, where 7 · 0 = 2 · 0 was divided down to 7 = 2.'
  visual:
    kind: unit_circle
    params:
      deg: 45
    caption: 'At 45° the two legs are equal, so sin t − cos t = 0 there: the zero divided away in the step to Line 5.'
  id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/ladder/rung-6-genuinely-hard-a-zero-hiding-at-one-angle
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/flash/what-is-a-one-way-step-in
  q: What is a one-way step in a proof?
  a: A move that can turn a false line into a true one, like a friend who praises every outfit. A true line after it proves nothing about the line before it.
- id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/flash/why-is-squaring-both-sides-a
  q: Why is squaring both sides a one-way step?
  a: 'A number and its negative have the same square, so a false line can come out true: the false 5 = −5 squares to the true 25 = 25.'
- id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/flash/why-must-a-proof-never-divide
  q: Why can a proof not divide both sides by an expression at an angle where it is 0?
  a: 'Dividing by 0 has no answer. And a line with 0 multiplied into both sides says nothing about the rest: 2·0 = 7·0 is true, yet 2 ≠ 7.'
- id: trigonometry/trigonometric-identities/the-usual-mistakes-in-a-proof/flash/why-is-working-both-sides-of
  q: An argument starts from the claim, works both sides and reaches a true line. Why is that not yet a proof, and what does this course do instead?
  a: |-
    It shows only that the claim leads to a true line, and a false claim can be carried to a true line the same way. It would be a proof only if every step were checked to run backwards.
    This course writes the more complicated side alone and changes only that side, one known identity or algebra move at a time, until it is exactly the other side.
```
