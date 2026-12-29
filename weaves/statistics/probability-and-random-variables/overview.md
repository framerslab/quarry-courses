---
id: ee632bad-34fd-5e3e-9994-a4cfeb6a1f59
slug: overview
title: Probability and random variables
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/probability-and-random-variables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - probability-rules-and-independence
  - conditional-probability-and-bayes-theorem
  - random-variables-binomial-and-poisson
  - uniform-normal-distributions-and-z-scores
---

# Probability and random variables

## The story

Probability is the mathematics of long-run chance. This unit starts with sample spaces, the Law of Large Numbers, addition rules, and independence so you can combine events without double-counting. Next you narrow the sample space using conditional probability and Bayes' Theorem, learning why rare events produce surprising test results. You then model numerical outcomes with discrete random variables (expected value, binomial, geometric, and Poisson models) before moving to continuous density curves, the uniform model, the normal distribution, and z-scores.

## In picture-book words

```quarry-eli5
text: |-
  Flip a fair coin ten times and you might get seven heads; flip it ten thousand times and a substantial departure from one half becomes very unlikely. Individual random outcomes stay unpredictable, yet their long-run proportions follow crisp rules you can calculate in advance.

  To track multi-step chance without guessing, draw a branching tree of what happens first and what happens next. Multiplying along branches tracks sequences of events, while adding branches combines distinct paths. When new information arrives, you cross out the branches that cannot happen and rescale what remains.

  Once outcomes carry numbers, such as how many free throws go in or how long a battery lasts, probability turns into distributions. Discrete models sum probability masses over the possible discrete values (which can include nonintegers, such as dollar amounts); the continuous models taught here measure probabilities as areas under a density curve.
visual:
  kind: count_tree
  params:
    stages:
    - - Flip
      - - H
        - T
    - - Die parity
      - - Odd
        - Even
  caption: Independently flipping a fair coin and rolling a fair die (odd or even) creates 2 · 2 = 4 equally likely outcomes, each with probability [[1|4]].
```

## The plan

```quarry-plan
know:
- 'Addition rule: P(A ∪ B) = P(A) + P(B) − P(A ∩ B); complement rule: P(A^{c}) = 1 − P(A).'
- 'Conditional probability (for P(B) > 0): P(A | B) = [[P(A ∩ B)|P(B)]]; independence is defined by P(A ∩ B) = P(A) · P(B) (and when P(B) > 0, equivalently P(A | B) = P(A)).'
- 'Binomial: P(X = k) = C(n, k) p^{k} (1 − p)^{n − k} with μ = np and σ = √{np(1 − p)}.'
- 'Standard score (for σ > 0): z = [[x − μ|σ]]; for normal distributions, the Empirical Rule gives approximate shares of 68%, 95%, and 99.7% within 1, 2, and 3 standard deviations of the mean.'
rebuild:
- 'Bayes'' Theorem. Rebuild it with a 1,000-case natural-frequency tree: true positives divided by all positives.'
- Uniform probability P(c ≤ X ≤ d) for a ≤ c ≤ d ≤ b. Rebuild it as rectangle area = width (d − c) times height [[1|b − a]].
- Probability of 'at least one'. Rebuild it as 1 − P(none).
sheet:
- 'Geometric (first success on trial k): P(X = k) = (1 − p)^{k − 1} p, μ = [[1|p]].'
- 'Poisson (rate λ per interval): P(X = k) = [[λ^{k} e^{−λ}|k!]], μ = λ, σ = √{λ}.'
- 'Linear rules: E[aX + b] = aE[X] + b (when E[X] is finite), Var(aX + b) = a²Var(X) (when Var(X) is finite).'
- 'Independent sums/differences (finite variances): Var(X ± Y) = Var(X) + Var(Y).'
devices:
- Disjoint cannot happen together; independent do not inform each other.
- At least one = 1 minus none.
- Variances add even when independent random variables are subtracted.
```

## Refreshers

```quarry-refresh
id: statistics/probability-and-random-variables/refresh/multiplying-and-adding-fractions
title: Multiplying and adding fractions
plain: 'Multiplying two fractions multiplies tops across and bottoms across: [[1|2]] × [[1|3]] = [[1|6]]. Adding fractions requires a shared denominator first so every piece has the same size before you count them together.'
why: Probability trees multiply fractions along a sequence of branches and add fractions across separate disjoint branches. Mixing up those two rules produces wrong probabilities and can even yield impossible values larger than 1.
steps:
- 'The problem: compute [[1|2]] × [[2|5]] and [[1|2]] + [[1|5]].'
- 'Multiply tops and bottoms: [[1|2]] × [[2|5]] = [[2|10]] = [[1|5]] = 0.20.'
- 'For the sum, rewrite both fractions over the common denominator 10: [[1|2]] = [[5|10]] and [[1|5]] = [[2|10]].'
- 'Add numerators over the shared denominator: [[5|10]] + [[2|10]] = [[7|10]] = 0.70.'
- 'Check in decimals: 0.5 × 0.4 = 0.20 and 0.5 + 0.2 = 0.70.'
tryit:
- id: statistics/probability-and-random-variables/refresh/multiplying-and-adding-fractions/try/product
  q: Compute [[3|4]] × [[2|3]].
  a: '[[1|2]], because [[6|12]] reduces to [[1|2]].'
- id: statistics/probability-and-random-variables/refresh/multiplying-and-adding-fractions/try/sum
  q: Compute [[1|4]] + [[1|6]].
  a: '[[5|12]], because [[3|12]] + [[2|12]] = [[5|12]].'
counter:
- wrong: '[[1|2]] + [[1|5]] = [[2|7]].'
  why: Adding denominators shrinks the fraction instead of combining equal-sized parts.
  right: 'Use common denominator 10: [[5|10]] + [[2|10]] = [[7|10]].'
tips:
- Check fraction arithmetic by converting each piece to a quick decimal estimate.
visual:
  kind: fraction_bars
  params:
    fractions:
    - - 1
      - 2
    - - 1
      - 3
    - - 1
      - 6
  caption: 'Half of one third fills one sixth of the whole bar: [[1|2]] × [[1|3]] = [[1|6]].'
```

```quarry-refresh
id: statistics/probability-and-random-variables/refresh/binomial-coefficients-and-pascals-triangle
title: Binomial coefficients and Pascal's triangle
plain: For any positive integer n, the factorial n! is the product n · (n − 1) · ... · 2 · 1, and by definition 0! = 1. The combination C(n, k) = [[n!|k!(n − k)!]] counts how many unordered ways you can place k successes among n trials (using 0! = 1 at the edges k = 0 and k = n). Row n of Pascal's triangle lists C(n, 0) through C(n, n) in order, starting from row 0.
why: In n independent yes-or-no trials that each have the same success probability p, every distinct sequence with k successes has the same probability p^{k}(1 − p)^{n − k}. Counting how many such sequences exist is exactly C(n, k).
steps:
- 'The problem: find C(5, 2), the number of ways to get 2 heads in 5 coin flips.'
- 'Write the combination formula: C(5, 2) = [[5!|2! · 3!]].'
- 'Cancel 3! from top and bottom: [[5 · 4 · 3!|2 · 1 · 3!]] = [[20|2]] = 10.'
- 'Check with Pascal''s triangle: start each row with 1 at both edges and fill each interior entry by adding the two entries directly above it (row 0: 1; row 1: 1, 1; row 2: 1, 2, 1; row 3: 1, 3, 3, 1; row 4: 1, 4, 6, 4, 1; row 5: 1, 5, 10, 10, 5, 1). Reading from k = 0, entry k = 2 in row 5 is 4 + 6 = 10.'
tryit:
- id: statistics/probability-and-random-variables/refresh/binomial-coefficients-and-pascals-triangle/try/c-4-2
  q: Find C(4, 2).
  a: "6, because [[4 · 3|2 · 1]] = 6."
- id: statistics/probability-and-random-variables/refresh/binomial-coefficients-and-pascals-triangle/try/c-5-4
  q: Find C(5, 4).
  a: "5, because choosing 4 successes out of 5 is the same as choosing which 1 trial fails."
counter:
- wrong: C(5, 2) = 5 × 4 = 20.
  why: "5 × 4 counts ordered pairs; swapping the two chosen slots produces the same set of 2 heads."
  right: 'Divide by 2! = 2 to remove duplicate orderings: C(5, 2) = 10.'
tips:
- 'Symmetry shortcut: C(n, k) = C(n, n − k), so C(5, 4) equals C(5, 1) = 5.'
visual:
  kind: pascal
  params:
    rows: 5
    mark: 4
  caption: 'Row 4 of Pascal''s triangle lists C(4, 0) through C(4, 4): 1, 4, 6, 4, 1.'
```

## Vocabulary

```quarry-vocab
- id: statistics/probability-and-random-variables/term/sample-space
  term: sample space
  pronunciation: SAM-pul spays
  plain: The complete set S of all possible individual outcomes of a random process.
  like: The entire menu of possible results before you spin a wheel.
  example: Flipping two coins has sample space S = {HH, HT, TH, TT}.
  visual:
    kind: count_tree
    params:
      stages:
      - - Coin 1
        - - H
          - T
      - - Coin 2
        - - H
          - T
    caption: Four leaves list the full sample space {HH, HT, TH, TT} for two coin flips.
- id: statistics/probability-and-random-variables/term/law-of-large-numbers
  term: Law of Large Numbers
  pronunciation: law uv larj NUM-berz
  plain: The principle that as independent repetitions n of a trial grow larger, with the event having the same probability on every trial, its observed relative frequency converges to that true probability.
  like: A blurry photo sharpening into its true picture as more pixels arrive.
  example: Fair-coin heads proportions approach 0.50 as tosses grow from 10 to 1,000.
  visual:
    kind: fntable
    params:
      in: Flips n
      out: Heads rate
      x:
      - 10
      - 50
      - 200
      - 1000
      "y":
      - 0.7
      - 0.44
      - 0.52
      - 0.498
      eval:
      - 1000
    caption: 'One possible sequence of running heads proportions as n grows: in the long run the proportion approaches 0.50, though individual updates can temporarily move farther from 0.50 as more flips are added.'
- id: statistics/probability-and-random-variables/term/independent-events
  term: independent events
  pronunciation: in-dih-PEN-dent ih-VENTS
  plain: Two events A and B satisfying P(A ∩ B) = P(A) · P(B); when P(B) > 0, this is equivalent to P(A | B) = P(A), meaning knowing B occurred leaves the probability of A unchanged.
  like: Rolling two separate dice where neither die can know what the other showed.
  example: News (0.40) and Sports (0.35) subscriptions are independent when P(both) = 0.14.
  visual:
    kind: area
    params:
      rows:
      - A (0.40)
      - Not A (0.60)
      cols:
      - B (0.35)
      - Not B (0.65)
      cells:
      - - "0.14"
        - "0.26"
      - - "0.21"
        - "0.39"
    caption: When A and B are independent, every joint cell equals its row margin times its column margin.
- id: statistics/probability-and-random-variables/term/conditional-probability
  term: conditional probability
  pronunciation: kun-DISH-uh-nul prob-uh-BIL-ih-tee
  plain: 'For an event B with P(B) > 0, the probability of event A after restricting the sample space to outcomes where B occurred: P(A | B) = [[P(A ∩ B)|P(B)]].'
  like: Zooming in on one branch of a tree and making that branch your new 100%.
  example: Among 80 Express shipments, 72 arrived on time, so P(On-time | Express) = 0.90.
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 9
        - 10
      - - 4
        - 5
    caption: Conditional on-time rates differ between Express (90%) and Standard (80%) shipping.
- id: statistics/probability-and-random-variables/term/bayes-theorem
  term: Bayes' Theorem
  pronunciation: bayz THEER-um
  plain: A formula that updates a prior probability P(A) into a posterior probability P(A | B) after observing evidence B.
  like: Combining a weather base rate with a radar reading to revise the chance of rain.
  example: On a 2% fault rate, an alert that flags 90% of faulty packs and 5% of sound ones yields a 26.9% chance of a true fault.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Prior
        - P(F) = 0.02
      - - True pos
        - "0.02 × 0.90"
      - - Total pos
        - P(+) = 0.067
      - - Posterior
        - P(F|+) ≈ 0.269
    caption: Bayes' Theorem divides the true-positive share (0.018) by all positives (0.067).
- id: statistics/probability-and-random-variables/term/expected-value
  term: expected value
  pronunciation: ek-SPEK-tid VAL-yoo
  plain: For a discrete random variable X with a finite mean, the probability-weighted average E[X] = Σ x · P(X = x), which equals the long-run sample average across independent repetitions with the same distribution.
  like: The average prize per ticket if you played the same game thousands of times.
  example: Payouts $0 (0.5), $4 (0.3), and $10 (0.2) give E[X] = $3.20.
  visual:
    kind: value_rows
    params:
      headings:
      - Payout x
      - Prob P(X = x)
      - x · P(X = x)
      rows:
      - - $0
        - "0.5"
        - $0.00
      - - $4
        - "0.3"
        - $1.20
      - - $10
        - "0.2"
        - $2.00
      - - Mean E[X]
        - Sum = 1.0
        - $3.20
      focus:
      - 4
    caption: Discrete payout distribution for $0 (0.5), $4 (0.3), and $10 (0.2), with the highlighted bottom row showing the mean E[X] = $3.20 (which is not itself one of the three possible payouts).
- id: statistics/probability-and-random-variables/term/binomial-distribution
  term: binomial distribution
  pronunciation: by-NOH-mee-ul dis-trih-BYOO-shun
  plain: The probability distribution for the count X of successes in n fixed independent yes-or-no trials with constant success chance p.
  like: Counting how many of 5 identical free throws go in when each shot has an 80% chance.
  example: For n = 5, p = 0.8, P(X = 4) = C(5, 4)(0.8)^{4}(0.2) = 0.4096.
  visual:
    kind: pascal
    params:
      rows: 5
      mark: 5
    caption: Row 5 (1, 5, 10, 10, 5, 1) counts the distinct paths for k = 0 through 5 successes.
- id: statistics/probability-and-random-variables/term/z-score
  term: z-score
  pronunciation: ZEE-skor
  plain: 'For a distribution with σ > 0, the signed number of standard deviations an observation x lies above or below the mean: z = [[x − μ|σ]] (undefined when σ = 0).'
  like: Converting feet and meters into one shared unit so heights from different scales compare fairly.
  example: With μ = 500 and σ = 40, x = 580 has z = [[580 − 500|40]] = +2.0.
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      lo_closed: false
      hi_closed: false
      marks:
      - - -2
        - −2
      - - -1
        - −1
      - - 0
        - "0 (μ)"
      - - 1
        - "+1"
      - - 2
        - "+2"
    caption: The z-score scale is a real-number ruler with 0 at the original mean μ and reference ticks at −2, −1, 0, +1, and +2; a specific variable's possible z-scores depend on its support (for example, a variable that takes values 0 and 1 with probability 1/2 each has mean 1/2 and standard deviation 1/2, so its only z-scores are −1 and +1).
```
