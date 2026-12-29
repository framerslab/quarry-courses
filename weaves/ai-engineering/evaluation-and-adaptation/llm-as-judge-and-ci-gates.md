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
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Evaluation Best Practices'
    url: https://developers.openai.com/api/docs/guides/evaluation-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
  - id: anthropic-evals
    publisher: Anthropic
    title: Demystifying evals for AI agents
    url: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
    accessed: "2026-12-24"
    license: All rights reserved
  - id: phoenix-code
    publisher: Arize AI
    title: 'Phoenix documentation: Code evaluators'
    url: https://arize.com/docs/phoenix/evaluation/concepts-evals/code-evaluators
    accessed: "2026-12-24"
    license: All rights reserved
  - id: claude-evals
    publisher: Anthropic
    title: 'Claude Platform Docs: Define success criteria and build evaluations'
    url: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
    accessed: "2026-12-24"
    license: All rights reserved
    section: Grade your evaluations
  - id: mt-bench
    publisher: arXiv
    title: 'Zheng et al.: Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena'
    url: https://arxiv.org/pdf/2306.05685
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: openai-structured
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Structured model outputs'
    url: https://developers.openai.com/api/docs/guides/structured-outputs
    accessed: "2026-12-24"
    license: All rights reserved
  - id: judge-cookbook
    publisher: OpenAI
    title: 'OpenAI Cookbook: Custom LLM as a Judge to Detect Hallucinations with Braintrust'
    url: https://developers.openai.com/cookbook/examples/custom-llm-as-a-judge
    accessed: "2026-12-24"
    license: All rights reserved
  - id: self-bias
    publisher: arXiv
    title: 'Spiliopoulou et al.: Play Favorites: A Statistical Method to Measure Self-Bias in LLM-as-a-Judge'
    url: https://arxiv.org/pdf/2508.06709
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: error-bars
    publisher: arXiv
    title: 'Miller: Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations'
    url: https://arxiv.org/pdf/2411.00640
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: agreeableness
    publisher: arXiv
    title: 'Jain et al.: Beyond Consensus: Mitigating the Agreeableness Bias in LLM Judge Evaluations'
    url: https://arxiv.org/pdf/2510.11822
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: judge-report
    publisher: arXiv
    title: 'Lee et al.: How to Correctly Report LLM-as-a-Judge Evaluations'
    url: https://arxiv.org/pdf/2511.21140
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: promptfoo-ci
    publisher: Promptfoo
    title: 'Promptfoo documentation: CI/CD Integration for LLM Eval and Security'
    url: https://www.promptfoo.dev/docs/integrations/ci-cd/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: databricks-align
    publisher: Databricks
    title: 'Databricks documentation: Align LLM judges with human feedback'
    url: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/align-judges
    accessed: "2026-12-24"
    license: All rights reserved
  - id: judge-temperature
    publisher: arXiv
    title: 'Tamba: Necessary, Not Sufficient, and No Longer Available: Grader Non-Determinism After the Withdrawal of Sampling Controls'
    url: https://arxiv.org/pdf/2606.26185
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: position-study
    publisher: arXiv
    title: 'Shi et al.: Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge'
    url: https://arxiv.org/pdf/2406.07791
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
---

# LLM judges and regression CI gates

## In plain words

**LLM-as-judge** grades open-ended properties (such as faithfulness, helpfulness, or tone) using a separate model guided by a concrete binary or narrow rubric. [src:phoenix-code] [src:claude-evals] Before relying on a judge inside **CI regression gates**, engineers calibrate it against human-labeled examples to measure agreement and test for position, verbosity, and self-preference biases. [src:anthropic-evals] [src:mt-bench]

A binary rubric states what passes and what fails, whereas a 1-to-10 scale leaves open what separates a `6` from a `7`. [src:judge-cookbook] [src:claude-evals]

Known judge biases include **position bias** (favoring a reply because of where it appears, such as in the first or second position), **verbosity bias** (rewarding longer answers even when padded), and **self-preference** (a model family scoring its own outputs higher). [src:mt-bench] [src:self-bias] Pick a strong judge model other than the one that wrote the outputs, so that it does not score its own work. [src:openai-pe] [src:claude-evals] [src:self-bias] As a separate step, compare candidate CI scores against a baseline with statistical margins across repeated runs, so that noise does not pass for a real change. [src:error-bars]

## Picture

```quarry-visual
caption: A prompt-change pull request blocks on failed deterministic checks and compares calibrated judge scores against the baseline before merging.
alt: 'Top-down flowchart: Prompt change flows to Run golden set, then decision Code checks pass?; no goes to Block release, while yes goes to Calibrated judge, then decision Statistically clear regression vs baseline?; yes goes to Block release and no goes to Merge change.'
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
  alt: 'Top-down flowchart: Prompt change flows to Run golden set, then decision Code checks pass?; no goes to Block release, while yes goes to Calibrated judge, then decision Statistically clear regression vs baseline?; yes goes to Block release and no goes to Merge change.'
```

![Top-down flowchart: Prompt change flows to Run golden set, then decision Code checks pass?; no goes to Block release, while yes goes to Calibrated judge, then decision Statistically clear regression vs baseline?; yes goes to Block release and no goes to Merge change.](./assets/diagrams/llm-as-judge-and-ci-gates-picture-1.svg)

## Why it works

Human review is too slow and expensive to grade every output on every pull request, yet an uncalibrated judge can approve wrong answers or reward length. [src:openai-pe] [src:agreeableness] [src:mt-bench] Its true-positive and true-negative rates on human-graded outputs show which of the two mistakes it makes, and how often. [src:judge-report] [src:agreeableness]

## The rule

Write binary rubrics with one criterion per judge. [src:claude-evals] [src:anthropic-evals] Measure the judge's true-positive and true-negative rates against human labels before you trust it. [src:judge-report] [src:agreeableness] Swap the order in pairwise comparisons. [src:mt-bench] Block merges on failed deterministic checks or a statistically clear regression. [src:promptfoo-ci] [src:error-bars]

## How to do it

1. Split grading into single-criterion binary checks (for example `faithful: pass/fail`, `addresses_question: pass/fail`) rather than one overloaded 1-to-10 score. [src:anthropic-evals] [src:openai-pe]
2. Hand-label 50 to 100 diverse model outputs, at least 30 percent of them failures. Use most of them to bring the judge into line with the human labels. Keep about a fifth aside to measure it, and make sure that this part holds both passes and failures. [src:databricks-align]
3. Give the judge a strict JSON Schema for its output, with a brief `rationale` before `pass`, so that CI can parse the verdict, [src:openai-structured] and `T = 0` where the model accepts it. Verdicts can still flip between runs, so grade each output an odd number of times and take the majority. Compute agreement, true-positive rate (TPR), and true-negative rate (TNR) from the majority verdicts, and use the same rule in CI. [src:judge-cookbook] [src:judge-report] [src:judge-temperature]
4. For A/B pairwise judging, run both `(A, B)` and `(B, A)` orders and record any comparison whose winner flips under the swapped order as a tie rather than a win. [src:mt-bench]
5. Run the suite in CI and block the release when a deterministic check fails. For the judge's verdicts, take the candidate's result minus the baseline's on each case (1 for pass, 0 for fail). With mean difference `d` and standard deviation `s` over `n` independent cases, block when `d + 1.96 * s / sqrt(n)` is below 0: the 95 percent interval then lies wholly on the worse side. [src:error-bars] [src:promptfoo-ci] The formula needs a good number of cases whose verdict changed; with only a few, add cases or use an exact paired test. A real drop can also stay inside the margin of a small suite.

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
  text: The judge catches 4 of 5 human-flagged failures (`TNR = 0.8`) and passes all 5 good answers (`TPR = 1.0`). Read the one wrong pass, tighten the rubric for it, and measure the judge again on freshly labeled outputs.
```

## Trace

```quarry-trace
caption: Common LLM-as-judge biases and concrete mitigations
columns:
- Bias
- How it distorts evals
- Mitigation
rows:
- cells:
  - Position bias
  - Favors a reply because of where it appears
  - Run `(A, B)` and `(B, A)`; require consistency
  text: A winner that flips once can also be ordinary judge noise. Repeated runs in both orders help to tell the two apart. [src:position-study]
- cells:
  - Verbosity bias
  - Tends to favor longer answers even when the extra length adds nothing
  - Tell the judge to ignore length
  text: If padding matters to you, give it a check of its own. A factuality judge that punishes it would mix two criteria in one verdict.
- cells:
  - Self-preference
  - Judge favors outputs generated by itself or related models
  - Grade with an independent model family
  text: A higher score for its own output is no proof of bias, since that output may be better. A judge from another family does not score its own work, though it can have other biases. [src:self-bias] [src:claude-evals]
```

## The trap

Trusting a judge score without calibrating it against human labels can hide a lenient judge that passes most of the outputs a human would reject. [src:agreeableness] Include deliberate failure cases in calibration and track true-negative rate (how often the judge flags human-rejected outputs on the calibration set). [src:databricks-align] [src:agreeableness]

## Quick checks

```quarry-quick
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/qc-binary-vs-ten-point
  q: How do binary pass/fail rubrics differ from 1-to-10 Likert scales in LLM-as-judge CI gates?
  a: A binary rubric gives pass or fail on one explicit criterion. A 1-to-10 scale gives a number, and someone has to say what separates a 6 from a 7.
  why: A CI gate needs a yes or a no, so a numeric score also needs a cutoff that has to be chosen and defended.
  cite: judge-cookbook
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/qc-position-swap
  q: In a pairwise A/B judge evaluation, Prompt A wins in order `(A, B)` and Prompt B wins when swapped to `(B, A)`. How should you record that comparison?
  a: Record it as a tie (or inconsistent), not a win for either prompt.
  why: The verdict followed the order or the judge's own noise. Neither says that one prompt is better.
  cite: mt-bench
- id: ai-engineering/evaluation-and-adaptation/llm-as-judge-and-ci-gates/qc-tnr-meaning
  q: A judge achieves `TPR = 1.0` and `TNR = 0.2` on your human calibration set. What is wrong with it?
  a: 'It is too lenient: it passes every output that humans approved, and also 80 percent of the outputs that humans rejected.'
  why: Overall agreement could hide this. On 100 outputs, 90 good and 10 bad, this judge would agree with the humans on 92.
  cite: agreeableness
```
