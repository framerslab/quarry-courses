---
id: a0301436-2c5f-5ef9-9eb1-83c8650da0c8
slug: sampling-bias-and-experimental-design
title: Sampling bias and experimental design
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/exploring-data-and-study-design/sampling-bias-and-experimental-design
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Sampling bias and experimental design

## In plain words

Statistical conclusions depend on the study that produced the data. **Random sampling** draws participants by chance from a **sampling frame** (the list used to reach the population) to reduce selection **bias** and support generalizing to that population. A **randomized controlled experiment** assigns treatments by chance to balance **confounding variables** on average across groups and support cause-and-effect conclusions. Stirring a pot of soup before dipping a spoon illustrates how random sampling gives every part of the population a known chance of selection, while randomly adding salt to half of identically poured bowls illustrates how random assignment isolates a treatment's effect.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Volunteers
    - "60 workers"
  - - Block by shift
    - "30 day, 30 night"
  - - Randomly assign
    - "15 vs 15 / shift"
  - - Measure errors
    - "60 worker rates"
caption: In the factory LED experiment, blocking separates day and night shifts first, then random assignment splits each shift into Daylight LED and Standard LED arms so comparing error rates isolates the lighting effect.
```

![A calculation drawn in stages](./assets/diagrams/sampling-bias-and-experimental-design-picture-1.svg)

## Why it works

Convenience and voluntary-response samples risk overrepresenting readily reached or strongly opinionated groups; whether bias occurs and which way it points depend on who is reached, who responds, and how selection relates to the outcome, and larger samples do not fix selection bias without valid weighting or design adjustments. In an observational study, researchers record existing choices without assigning treatments, leaving confounding variables tangled with the factor of interest; observational data can support causal claims only under explicit, justified assumptions, whereas random assignment in an experiment balances both known and unknown confounders across treatment and control groups on average.

## The rule

**Random sampling** (simple random sample (SRS), stratified, cluster, or systematic) supports generalizing from a sample to a population. **Random assignment** in a controlled experiment (comparing treatments against a control group or another active treatment, with replication, and using blinding or blocking where appropriate) supports cause-and-effect conclusions. An observational study alone shows association but cannot establish causation.

## How to do it

1. Identify the target population and check who gets selected and responds: look for convenience sampling, voluntary-response bias, undercoverage, and nonresponse bias.
2. Separately check measurement quality for response bias (such as wording bias from loaded phrasing or leading questions, as well as social pressure that can distort answers even when a question is neutrally worded), which can bias results even when the sample was selected at random.
3. Distinguish random sampling methods: a simple random sample (SRS) gives every group of size n an equal chance; stratified sampling divides the population into subgroups (strata, often chosen to be internally similar) and draws a random sample inside every stratum; one-stage cluster sampling randomly selects whole clusters and surveys everyone inside them (two-stage cluster sampling subsamples within selected clusters); systematic sampling chooses a random start uniformly from the first k positions on an ordered list and then selects every kth member (if the list has a periodic pattern aligned with the step size k, the sample can be unrepresentative and lose precision).
4. Ask whether researchers actively imposed treatments on subjects (an experiment) or recorded existing traits or choices without imposing treatments (an observational study).
5. In an experiment, verify the core design elements: comparison across treatments (such as an active treatment against another treatment, a control, or a placebo), random assignment, **replication** (applying each treatment to multiple experimental units), and where appropriate, **blocking** (grouping similar units into blocks before randomly assigning treatments within each block) and blinding (**single-blind** hides treatment assignment from either the participants or the evaluators, while **double-blind** hides treatment assignment from both the participants and the evaluators measuring outcomes).
6. Match conclusions to the design: random sampling provides a direct design-based foundation for generalizing to a population, and random assignment provides a direct design-based foundation for causal inference; drawing either conclusion without randomization requires additional, explicitly justified assumptions.

## Table

```quarry-table
head:
- Source of bias
- How it happens
- Typical effect
rows:
- - Convenience sampling
  - Choosing individuals who are nearest or quickest to reach
  - Overrepresents one local slice of the population
- - Voluntary-response bias
  - Inviting people to volunteer replies (open polls, call-ins)
  - Overrepresents people with strong opinions
- - Undercoverage
  - Leaving part of the target population out of the sampling frame
  - Excluded groups have zero chance of being selected
- - Nonresponse bias
  - Selected individuals cannot be reached or decline to answer (nonresponse), and nonrespondents differ from respondents on the outcome
  - Shifts the estimate away from the full selected sample
- - Response bias
  - Loaded wording (such as loaded adjectives or leading questions) or social pressure
  - Steers answers away from respondents' true views
```

## Worked example

```quarry-example
id: statistics/exploring-data-and-study-design/sampling-bias-and-experimental-design/example
title: Designing a randomized block experiment for workspace lighting
q: 'A factory wants to test whether daylight-spectrum LED lamps reduce assembly errors among 60 volunteers: 30 work the day shift and 30 work the night shift. Why is an observational comparison weak, and how should a randomized block experiment be set up?'
steps:
- do: 'Spot the weakness of an observational study: letting workers choose the new lamps could confound lighting with shift, workload, fatigue, experience, or motivation if those factors both affect errors and differ between the lamp groups.'
  because: Self-selected groups can differ systematically in factors that also affect error rates, so an unadjusted observational comparison cannot establish the lamps' causal effect on its own (an observational causal estimate requires justified identification assumptions).
- do: 'Form two blocks by shift: Block 1 (30 day-shift workers) and Block 2 (30 night-shift workers).'
  because: Grouping workers by shift sets up separate blocks for the next step's 15-versus-15 random assignment inside each shift, which ensures both lighting treatments appear equally in each shift and accounts for possible shift differences in fatigue or error rates.
- do: Place each worker at an individual, shielded workstation (with partitions or hooded task lamps so one worker's lamp does not spill light onto a neighbor's bench). Within Block 1, randomly assign 15 workers to daylight LEDs and 15 to standard LEDs; repeat the same 15 versus 15 random split inside Block 2.
  because: The 15-versus-15 split guarantees equal treatment counts within each shift, and random assignment balances other potential confounders (such as skill, experience, and eyesight) in expectation, though realized groups can still differ by chance.
- do: Send finished assemblies with coded workstation labels to an off-floor inspector who cannot see the lamps or treatment assignments (single-blind assessment). Ensure every worker completes a positive number of units (for example, at least 100 assembled units during the shift) so every worker's error rate = (errors ÷ assembled units) × 100 has a positive denominator, then take the mean of those 15 worker-level error rates for daylight LEDs and for standard LEDs within each shift so the analysis matches worker-level random assignment even if workers assemble different positive numbers of units. Finally, average the two equal-size within-shift differences to estimate the overall lamp effect.
  because: Visible daylight color can make participant blinding impractical in this setup, so blinding the off-floor inspector reduces assignment-related scoring bias (though it cannot guarantee completely unbiased scoring); 30 workers per lighting type supplies replication. Comparing treatments within each shift accounts for baseline differences between day and night shifts, and the two shift estimates receive equal weight because both blocks have the same size (30 workers each).
a: An observational comparison is weak because lighting choice can be confounded with shift, workload, or worker experience. Instead, block by day and night shift, randomly assign 15 volunteers per shift to daylight LEDs and 15 to standard LEDs at shielded workstations, and have assessors unaware of the lamp assignments count errors per 100 assembled units from coded batches. Within each shift, compute each worker's error rate and give every worker equal weight when averaging the 15 rates for each lamp group; then average the two within-shift differences with equal weight because both shifts have the same size (30 workers each). Causal claims apply directly to these volunteers, while generalizing to the wider workforce requires further justification.
check: 'For the observational comparison, verify that a plausible confounding factor such as fatigue could influence both which lamp a worker chooses and that worker''s error rate, so an unadjusted comparison of self-selected groups cannot establish causation on its own. For the randomized block experiment, check total headcount (15 + 15 + 15 + 15 = 60) and balanced allocation: each shift has 15 daylight-LED workers and 15 standard-LED workers (30 per shift and 30 per treatment overall), each 15-versus-15 split is assigned at random within its shift, workstations isolate each worker''s lamp, and off-floor inspectors score coded units without seeing lamp assignments. Finally, verify the analysis computes four separate shift-by-treatment means of worker-level error rates (daylight and standard separately in each shift), takes the daylight-minus-standard difference inside each shift, and takes the equal-weight average of those two within-shift differences.'
```

## The trap

Believing that a huge sample size fixes sampling bias. Collecting 100,000 voluntary replies from a partisan website describes those volunteers, and the large count alone establishes neither representativeness nor precision for the general public.

## Other ways to see it

```quarry-ways
- label: As a branching plan
  text: Blocking first groups subjects by known sources of variation, and random assignment within each block assigns subjects to treatment or control arms (equal arm sizes require an explicit balanced allocation rule, such as randomly assigning half of each block to each arm).
  visual:
    kind: count_tree
    params:
      stages:
      - - Block
        - - Day
          - Night
      - - Random
        - - Daylight
          - Std LED
    caption: The tree shows four possible shift-treatment combinations, with both lighting treatments as options within each shift; to ensure both treatments appear in each shift, the assignment rule must allocate at least one subject to each treatment inside each shift.
- label: The two-question scope grid
  text: 'Two questions frame a study''s design-based scope, and each condition governs its own conclusion: (1) Were subjects chosen at random from the target population (with sound coverage and response)? If so, the design directly supports generalizing to that population (even in an observational study); without a sound random sample, generalizing to a wider population requires additional justified assumptions. (2) Were treatments assigned at random? If so, the design directly supports cause-and-effect inference among the enrolled subjects (even volunteers); without random assignment, causal claims require additional justified assumptions.'
- label: Stratified versus cluster sampling
  text: Stratified sampling draws a sample from every stratum (which can include part or all of a stratum; helpful when strata differ from each other, like grade levels). Cluster sampling first selects a subset of clusters, then either includes every subject in the selected clusters (one-stage cluster sampling) or draws a sample within each selected cluster (two-stage cluster sampling; helpful when clusters resemble mini-populations, like city blocks).
```

## Common mistakes

```quarry-counter
- wrong: Because observational data shows ice cream sales and drownings rise together in summer, ice cream causes drownings.
  why: Hot weather is a plausible confounding variable if it increases both ice cream purchases and drowning risk through increased swimming.
  right: Observational correlation alone cannot establish causation; look for confounding variables or a randomized experiment.
- wrong: A placebo is used only to trick patients so fewer people drop out.
  why: People often report improvement from expecting a treatment to work (the placebo effect).
  right: A placebo provides a baseline for comparing the active treatment's effect against expectation and routine care.
```

## Tips

- Stratified = Some from every stratum; One-stage cluster = Complete groups chosen at random (two-stage cluster samples within chosen groups).
- Never say an observational study 'proves' a cause; write 'is associated with' or 'is linked to'.

## Reminders

```quarry-remind
- skill: Confounding variables in two-way tables
  text: In the previous lesson, bike type (standard vs electric) was linked to both shop mix and observed same-day rates, reversing the overall comparison; random assignment balances such third variables across treatment groups on average before data is collected.
```

## Practice ladder

```quarry-ladder
- id: statistics/exploring-data-and-study-design/sampling-bias-and-experimental-design/ladder/rung-1-spot-bias
  title: 'Rung 1: diagnosing sampling bias in a city poll'
  q: A city posts an open poll on its cycling blog asking, 'Should the city replace a car lane with a safe bike lane?' and gets 4,200 replies, 88% yes. Identify two sources of bias and predict their direction.
  steps:
  - do: 'Spot voluntary-response bias (compounded by undercoverage of non-readers): respondents choose to opt in on a cycling blog that misses many drivers and other residents, though the poll itself does not measure who saw it.'
    because: Open polls on a topic-specific blog attract self-selected visitors who are likely more favorable toward cycling than the city as a whole.
  - do: 'Spot wording bias: calling the bike lane ''safe'' frames one option favorably and can push neutral readers toward ''yes''.'
    because: Loaded adjectives tilt respondents toward approving the proposed change even when their underlying view is mixed.
  - do: 'Predict the likely direction: both mechanisms plausibly push the reported 88% yes rate above true citywide support, though this poll alone cannot prove the exact size or direction of the error (estimating citywide support requires a random sample drawn from a citywide list using neutral wording).'
    because: Pro-cycling self-selection and favorable wording both tilt replies upward, and a large reply count of 4,200 does not undo systematic bias.
  a: Two sources of bias, (1) voluntary-response self-selection on a cycling blog (which also undercovers non-readers) and (2) loaded wording ('safe bike lane'), plausibly push the 88% yes rate above true citywide support.
  check: 'Verify both mechanisms independently: (1) an opt-in poll on a cycling blog selects for engaged cyclists while leaving out non-readers, and (2) inserting ''safe'' tilts the prompt toward approval. Both point upward, and gathering 4,200 biased replies still leaves true citywide support unmeasured.'
- id: statistics/exploring-data-and-study-design/sampling-bias-and-experimental-design/ladder/rung-2-stratified-vs-cluster
  title: 'Rung 2: distinguishing stratified and cluster sampling'
  q: A high school has 4 grades of 300 students each (1,200 total), grouped into 48 homerooms of 25 students. Method 1 picks 25 students at random from each grade. Method 2 picks 4 homerooms at random and surveys all 25 students in each. Name both methods and note when each works best.
  steps:
  - do: Method 1 is stratified random sampling (4 × 25 = 100 students, sampling inside every grade).
    because: Sampling inside every grade fixes the exact count drawn from each grade level when opinions differ by age.
  - do: Method 2 is cluster random sampling (4 × 25 = 100 students, surveying every student in chosen homerooms).
    because: Surveying intact homerooms simplifies travel and scheduling, while having each homeroom resemble the wider school limits how much estimates vary across selected homerooms.
  a: Method 1 is stratified sampling (stratifying by grade can improve precision when responses differ across grades); Method 2 is cluster sampling (sampling whole homerooms can simplify logistics, and its precision depends on how much responses vary from one homeroom to another).
  check: Both methods sample 100 students (4 × 25 = 100), with Method 1 drawing 25 from each of the 4 grades (strata) and Method 2 taking all 25 students from each of 4 homerooms (clusters). Method 1 guarantees every grade's exact share (25 of 100), which can improve precision when responses differ across grades (though a difference between grade means alone does not guarantee a precision gain); Method 2 visits only 4 intact rooms to ease logistics, while its precision depends on how much responses differ from one homeroom to another.
```

## Flash cards

```quarry-flash
- id: statistics/exploring-data-and-study-design/sampling-bias-and-experimental-design/flash/cause-vs-generalize
  q: What conclusion does random sampling support versus what conclusion does random assignment support?
  a: Random sampling supports generalizing to the population; random assignment supports cause-and-effect conclusions.
- id: statistics/exploring-data-and-study-design/sampling-bias-and-experimental-design/flash/double-blind
  q: What does 'double-blind' mean in a clinical experiment?
  a: Neither the participants nor the evaluators measuring the outcome know which treatment each participant was assigned (whether comparing an active treatment to a placebo or comparing two active treatments).
```
