---
id: "8279ca2e-14c7-56cc-b509-353819332bd4"
slug: llm-as-judge-and-ci-gates
title: LLM judges and regression CI gates
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: berkeley-agents
    publisher: University of California, Berkeley
    title: 'UC Berkeley: Large Language Model Agents MOOC'
    url: https://llmagents-learning.org/f24
    accessed: "2026-12-09"
    license: All rights reserved
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Evals and Model Grading'
    url: https://developers.openai.com/api/docs/guides/prompt-engineering
    accessed: "2026-12-09"
    license: All rights reserved
  - id: fsdl-llm
    publisher: Full Stack Deep Learning
    title: 'Full Stack Deep Learning: LLM Bootcamp'
    url: https://fullstackdeeplearning.com/llm-bootcamp/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: nist-ai-rmf
    publisher: National Institute of Standards and Technology (NIST)
    title: Artificial Intelligence Risk Management Framework (AI RMF 1.0)
    url: https://www.nist.gov/itl/ai-risk-management-framework
    accessed: "2026-12-09"
    license: Public domain (US Government)
---

# LLM judges and regression CI gates

## In plain words

**LLM-as-judge** grades open-ended properties (such as faithfulness, completeness, or policy adherence) using a separate model guided by a concrete binary or narrow rubric. Before relying on a judge inside **CI regression gates**, engineers calibrate it against human-labeled examples to measure agreement and test for position, verbosity, and self-preference biases. [src:huyen-ai-eng] [src:berkeley-agents]

Use an LLM judge only for open-ended criteria like faithfulness or tone that deterministic golden-set assertions cannot capture. Constrain every judge call to a strict JSON Schema with a brief rationale before a binary pass/fail verdict so CI pipelines parse scores cleanly. Binary pass/fail rubrics check each criterion against explicit pass and fail conditions, whereas 1-to-10 scales assign graded numeric scores with intermediate values such as `6` and `7` between endpoints. [src:huyen-ai-eng] [src:openai-pe]

Known judge biases include **position bias** (favoring a reply because of where it appears, such as in the first or second position), **verbosity bias** (rewarding longer answers even when padded), and **self-preference** (a model family scoring its own outputs higher). Mitigate them by swapping candidate order in pairwise runs, using a distinct strong judge model, and comparing candidate CI scores against a baseline with statistical margins across repeated runs. [src:berkeley-agents] [src:huyen-ai-eng]

## Picture

```quarry-visual
caption: A prompt-change pull request blocks on failed deterministic checks and compares calibrated judge scores against the baseline before merging. [src:huyen-ai-eng]
alt: 'Top-down flowchart: Prompt change flows to Run golden set, then decision Code checks pass?; no goes to Block release, while yes goes to Calibrated judge, then decision Statistically clear regression vs baseline?; yes goes to Block release and no goes to Merge change. [src:huyen-ai-eng]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        PR[Prompt change] --> Run[Run golden set]
        Run --> Det{Code checks pass?}
        Det -->|no| Block[Block release]
        Det -->|yes| Jdg[Calibrated judge]
        Jdg --> Gate{Statistically clear regression vs baseline?}
        Gate -->|yes| Block
        Gate -->|no| Ship[Merge change]
    title: Automated AI regression CI gate
  alt: 'Top-down flowchart: Prompt change flows to Run golden set, then decision Code checks pass?; no goes to Block release, while yes goes to Calibrated judge, then decision Statistically clear regression vs baseline?; yes goes to Block release and no goes to Merge change. [src:huyen-ai-eng]'
```

![Top-down flowchart: Prompt change flows to Run golden set, then decision Code checks pass?; no goes to Block release, while yes goes to Calibrated judge, then decision Statistically clear regression vs baseline?; yes goes to Block release and no goes to Merge change.](./assets/diagrams/llm-as-judge-and-ci-gates-picture-1.svg)

## Why it works

Human review cannot grade 500 outputs on every pull request, yet uncalibrated judges can quietly approve fabricated answers or reward wordy fluff. [src:huyen-ai-eng] Measuring judge true-positive and true-negative rates on a small human-graded calibration set records how often the judge agrees with human labels on both passing and failing outputs before gating merges. [src:berkeley-agents] [src:nist-ai-rmf]

## The rule

Write concrete binary rubrics (one criterion per judge), calibrate the judge against human labels for true-positive and true-negative rates before trusting it, swap order on pairwise comparisons, and block CI merges on failed deterministic checks or statistically clear regressions against the baseline. [src:huyen-ai-eng] [src:berkeley-agents]

## How to do it

1. Split grading into single-criterion binary checks (for example `faithful: pass/fail`, `addresses_question: pass/fail`) rather than one overloaded 1-to-10 score. [src:huyen-ai-eng]
2. Hand-label 30 to 50 diverse model outputs (both passing and subtle failures) as a calibration set. [src:huyen-ai-eng]
3. Run the judge prompt at `T = 0` with JSON Schema output (`rationale` before `pass`) and compute human agreement, true-positive rate (TPR), and true-negative rate (TNR). [src:openai-pe]
4. For A/B pairwise judging, run both `(A, B)` and `(B, A)` orders and record any comparison whose winner flips under the swapped order as a tie rather than a win. [src:berkeley-agents]
5. Wire the calibrated eval suite into CI so prompt, model, or chunking changes block release when deterministic checks fail or pass rate shows a statistically clear regression against the baseline. [src:fsdl-llm]

## Worked example

```quarry-example
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/calibrate-judge-against-humans
  title: Measure judge agreement, TPR, and TNR against human labels
  code: |-
    # Pairs of (human_pass, judge_pass) on 10 calibration outputs
    pairs = [
        (1, 1), (1, 1), (1, 1), (1, 1), (1, 1),
        (0, 0), (0, 0), (0, 0), (0, 0), (0, 1),
    ]
    tp = sum(1 for h, j in pairs if h == 1 and j == 1)
    fn = sum(1 for h, j in pairs if h == 1 and j == 0)
    tn = sum(1 for h, j in pairs if h == 0 and j == 0)
    fp = sum(1 for h, j in pairs if h == 0 and j == 1)

    print("Agreement:", (tp + tn) / len(pairs))
    print("TPR:", tp / (tp + fn), "TNR:", tn / (tn + fp))
  stdin: ""
  output: |
    Agreement: 0.9
    TPR: 1.0 TNR: 0.8
  text: The judge catches 4 of 5 human-flagged failures (`TNR = 0.8`) and passes all 5 good answers (`TPR = 1.0`), revealing one false-positive failure mode to inspect and tighten in the rubric. [src:huyen-ai-eng]
```

## Trace

```quarry-trace
caption: Common LLM-as-judge biases and concrete mitigations [src:berkeley-agents]
columns:
- Bias
- How it distorts evals
- Mitigation
rows:
- cells:
  - Position bias
  - Favors a reply because of where it appears, such as in the first or second position
  - Run `(A, B)` and `(B, A)`; require consistency
  text: Swapping candidate order flags pairs with inconsistent preferences across `(A, B)` and `(B, A)`, and running each pair in both orders across repeated comparisons is a method used to test for position bias alongside run-to-run judge variability. [src:berkeley-agents]
- cells:
  - Verbosity bias
  - Tends to favor longer answers even when the extra length adds no quality.
  - Use binary factuality rubrics penalizing fluff
  text: Explicitly instruct the judge not to reward extra length. [src:huyen-ai-eng]
- cells:
  - Self-preference
  - Judge favors outputs generated by itself or related models
  - Grade with an independent model family
  text: Self-preference occurs when a judge tends to favor outputs generated by itself (sometimes extending to related models); stylistic preference alone does not establish self-preference. Grading with an independent model family uses different model weights, though it can still share stylistic preferences. [src:huyen-ai-eng]
```

## The trap

Measuring a 1-to-10 judge score without calibrating against human labels often hides a lenient judge that scores nearly every output `8` or `9`, including hallucinated ones. Include deliberate failure cases in calibration and track true-negative rate (how often the judge flags human-rejected outputs on the calibration set). [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/qc-binary-vs-ten-point
  q: How do binary pass/fail rubrics differ from 1-to-10 Likert scales in LLM-as-judge CI gates?
  a: Binary rubrics assign pass or fail per explicit criterion, whereas 1-to-10 scales assign graded numeric scores with intermediate values such as 6 and 7 between endpoints.
  why: Binary verdicts map directly to pass/fail counts and threshold checks in CI gates, whereas numeric scales require mapping intermediate scores to a gate decision.
  cite: huyen-ai-eng
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/qc-position-swap
  q: In a pairwise A/B judge evaluation, Prompt A wins in order `(A, B)` and Prompt B wins when swapped to `(B, A)`. How should you record that comparison?
  a: Record it as a tie (or inconsistent), not a win for either prompt.
  why: A single verdict flip across swapped orders does not prove a genuine quality difference or isolate display order from ordinary judge variability; record it as a tie and run repeated comparisons to test for systematic position bias.
  cite: berkeley-agents
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/qc-tnr-meaning
  q: A judge achieves `TPR = 1.0` and `TNR = 0.2` on your human calibration set. What is wrong with it?
  a: It passes every human-approved output while incorrectly passing 80 percent of human-rejected outputs, making it poor at catching failures.
  why: True-negative rate measures the share of human-rejected outputs the judge correctly flags; catching only 20 percent of bad outputs leaves most regressions undetected.
  cite: huyen-ai-eng
```
