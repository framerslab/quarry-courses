---
id: "0863b6ae-141d-5f75-8766-c51d8aea4710"
slug: direct-preference-optimization-and-grpo
title: Direct Preference Optimization and GRPO
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/post-training-sft-rlhf-and-dpo/direct-preference-optimization-and-grpo
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: dpo-2023
    publisher: arXiv / Stanford University
    title: 'Direct Preference Optimization: Your Language Model is Secretly a Reward Model'
    url: https://arxiv.org/pdf/2305.18290
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "4 Direct Preference Optimization"
  - id: deepseekmath-2024
    publisher: arXiv / DeepSeek-AI
    title: 'DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models'
    url: https://arxiv.org/pdf/2402.03300
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "4.1. Group Relative Policy Optimization"
  - id: deepseek-r1-2025
    publisher: arXiv / DeepSeek-AI
    title: 'DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning'
    url: https://arxiv.org/pdf/2501.12948
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2.2. Reward Design"
  - id: zheng-ppo-secrets
    publisher: arXiv
    title: 'Secrets of RLHF in Large Language Models Part I: PPO'
    url: https://arxiv.org/pdf/2307.04964
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: huang-ppo-details
    publisher: arXiv
    title: 'The N+ Implementation Details of RLHF with PPO: A Case Study on TL;DR Summarization'
    url: https://arxiv.org/pdf/2403.17031
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: razin-displacement
    publisher: arXiv
    title: 'Unintentional Unalignment: Likelihood Displacement in Direct Preference Optimization'
    url: https://arxiv.org/pdf/2410.08847
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: rlhf-book-direct
    publisher: Nathan Lambert / rlhfbook.com
    title: 'RLHF and Post-Training Book, chapter 8: Direct-Alignment Algorithms'
    url: https://rlhfbook.com/c/08-direct-alignment
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: trl-dpo
    publisher: Hugging Face
    title: 'TRL Documentation: DPO Trainer'
    url: https://huggingface.co/docs/trl/dpo_trainer
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: trl-grpo
    publisher: Hugging Face
    title: 'TRL Documentation: GRPO Trainer'
    url: https://huggingface.co/docs/trl/grpo_trainer
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: d2l-baselines
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 14.8: Baselines and Variance Reduction'
    url: https://d2l.ai/chapter_reinforcement-learning/baselines.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-rl-sequences
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 15.8: Reinforcement Learning for Sequence Generation'
    url: https://d2l.ai/chapter_deep-reinforcement-learning/rl-sequences.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "15.8.3.3 Group Relative Policy Optimization"
---

# Direct Preference Optimization and GRPO

## In plain words

Standard PPO RLHF keeps four large models in memory and tunes sensitive RL hyperparameters. [src:zheng-ppo-secrets] **Direct Preference Optimization (DPO)** derives a closed-form mapping from reward to policy directly from the KL-regularized RL objective. Maximizing `E[r(x, y)] - beta * KL(pi || pi_ref)` yields the analytical solution `pi*(y | x) = (1 / Z(x)) * pi_ref(y | x) * exp(r(x, y) / beta)`, where `Z(x)` is a prompt-level normalizing partition function. Rearranging gives `r(x, y) = beta * log(pi*(y | x) / pi_ref(y | x)) + beta * log Z(x)`. [src:dpo-2023]

Substituting this expression into the Bradley-Terry preference model cancels the intractable `beta * log Z(x)` term in the difference `r(x, y_w) - r(x, y_l)`. The resulting **DPO loss** optimizes the policy directly on static preference triples `(x, y_w, y_l)` without fitting a separate reward model or running online RL rollouts: `L_DPO = -log(sigmoid(beta * ((log pi_theta(y_w | x) - log pi_ref(y_w | x)) - (log pi_theta(y_l | x) - log pi_ref(y_l | x)))))`. [src:dpo-2023] Here `beta` controls KL stiffness: larger `beta` penalizes divergence from `pi_ref` more strongly and scales the implicit reward margin. [src:trl-dpo] [src:dpo-2023]

For tasks that a program can check (a mathematics problem with one right answer, code run against test cases, a required answer format), **Group Relative Policy Optimization (GRPO)** keeps sampling fresh answers from the model and needs no separate value critic. [src:deepseekmath-2024] [src:deepseek-r1-2025] For each prompt `x`, GRPO samples a group of `G` completions `{o_1, ..., o_G}` from `pi_old`, scores each with a **verifiable reward** `r_i` (such as `1` for correct and `0` for incorrect), and computes a group-standardized advantage `A_i = (r_i - mean(r)) / (std(r) + eps)`. Every token of completion `o_i` gets that same `A_i` in the clipped PPO surrogate that updates `pi_theta`, plus an explicit KL term toward `pi_ref`. [src:deepseekmath-2024] [src:d2l-rl-sequences] [src:d2l-baselines]

## Picture

```quarry-visual
caption: GRPO samples G completions per prompt, scores each outcome, and standardizes group advantages without a value critic. [src:deepseekmath-2024]
alt: 'A left-to-right flowchart showing four stages: sampling G completions from the policy, scoring each completion with a reward source, computing group-normalized advantages A_i = (r_i - mean(r)) / (std(r) + eps), and applying the clipped policy update with KL regularization toward the reference policy.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S["1. Sample G: o_1..o_G ~ pi"] --> V["2. Score rewards: r_1..r_G"]
        V --> N["3. Group norm: A_i = (r_i - mean(r)) / (std(r) + eps)"]
        N --> P["4. Policy step: Clip - beta * KL"]
    title: GRPO group-relative update loop
  alt: 'A left-to-right flowchart showing four stages: sampling G completions from the policy, scoring each completion with a reward source, computing group-normalized advantages A_i = (r_i - mean(r)) / (std(r) + eps), and applying the clipped policy update with KL regularization toward the reference policy.'
```

![A left-to-right flowchart showing four stages: sampling G completions from the policy, scoring each completion with a reward source, computing group-normalized advantages A_i = (r_i - mean(r)) / (std(r) + eps), and applying the clipped policy update with KL regularization toward the reference policy.](./assets/diagrams/direct-preference-optimization-and-grpo-picture-1.svg)

## Why it works

DPO removes reward-model training and online sampling from preference tuning by casting the KL-constrained RL optimum as a supervised binary classification loss over log-probability ratios, at the price of learning from stored answers of earlier or other models instead of the policy's own fresh ones. [src:dpo-2023] [src:rlhf-book-direct] GRPO removes the memory cost of PPO's value model (often equal in size to the policy) by using the group mean across `G` sibling completions as the baseline and scaling centered rewards by the group standard deviation, supporting online RL against programmatic verifiers or reward models. [src:deepseekmath-2024] [src:trl-grpo]

## The rule

For offline preference pairs, minimize `L_DPO = -log(sigmoid(beta * (delta_w - delta_l)))` where `delta_y = log pi_theta(y | x) - log pi_ref(y | x)`. [src:dpo-2023] For online verifiable tasks with group size `G`, compute `A_i = (r_i - mean(r)) / (std(r) + eps)` and apply the clipped policy ratio with an explicit `beta * KL(pi_theta || pi_ref)` penalty. [src:deepseekmath-2024] [src:d2l-rl-sequences] [src:deepseek-r1-2025]

## How to do it

1. In DPO, precompute or evaluate `log pi_ref(y_w | x)` and `log pi_ref(y_l | x)` once using the frozen SFT checkpoint, summing token log-probabilities over assistant response tokens only. [src:rlhf-book-direct] [src:trl-dpo] [src:dpo-2023]
2. Tune `beta` (the DPO paper used `0.1`, and `0.5` for summarization) and monitor both chosen log-probability `log pi_theta(y_w | x)` and rejected log-probability separately rather than only their margin. [src:dpo-2023] [src:trl-dpo]
3. Define deterministic programmatic verifiers (exact symbolic answer matching, unit-test execution, or strict format checks) that assign scalar rewards solely from rule-based pass/fail evaluation rather than a learned reward model, while auditing parser and test-suite edge cases. [src:deepseek-r1-2025]
4. In GRPO, choose group size `G` (for example `8` to `64` rollouts per prompt) large enough that prompts of medium difficulty produce both passing and failing samples within a group. [src:trl-grpo] [src:deepseekmath-2024] [src:d2l-baselines]
5. Give every token of completion `o_i` its group advantage `A_i` in the clipped PPO surrogate. Add `beta` times the non-negative KL estimator `(pi_ref / pi_theta) - log(pi_ref / pi_theta) - 1` to the GRPO loss rather than folding KL into the scalar reward. It is unbiased for tokens sampled from `pi_theta`; the rollouts come from `pi_old`, so it is an approximation once the two differ. [src:deepseekmath-2024]

## Worked example

```quarry-example
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/direct-preference-optimization-and-grpo/dpo-loss-and-grpo-advantage-numpy
  title: Evaluate DPO implicit reward margins across beta and GRPO group advantages in NumPy
  code: |-
    import numpy as np

    # Sequence log-probabilities for chosen (w) and rejected (l) completions
    logp_w, logp_ref_w = -12.0, -13.5
    logp_l, logp_ref_l = -14.2, -13.8
    delta_w = logp_w - logp_ref_w
    delta_l = logp_l - logp_ref_l

    for beta in (0.1, 0.5):
        margin = beta * (delta_w - delta_l)
        loss = float(-np.log(1.0 / (1.0 + np.exp(-margin))))
        grad_wt = float(1.0 / (1.0 + np.exp(margin)))
        print(f"DPO beta={beta:.1f}: margin={margin:.4f}, loss={loss:.4f}, grad_weight={grad_wt:.4f}")

    # GRPO group-relative advantages for mixed vs all-pass outcomes (G=4)
    for name, rewards in [("mixed", np.array([1.0, 0.0, 1.0, 0.0])), ("all_pass", np.array([1.0, 1.0, 1.0, 1.0]))]:
        mean_r = rewards.mean()
        std_r = rewards.std()
        adv = (rewards - mean_r) / (std_r + 1e-8)
        print(f"GRPO {name}: mean={mean_r:.2f}, std={std_r:.2f}, adv={np.round(adv, 2).tolist()}")
  stdin: ""
  output: |
    DPO beta=0.1: margin=0.1900, loss=0.6027, grad_weight=0.4526
    DPO beta=0.5: margin=0.9500, loss=0.3270, grad_weight=0.2789
    GRPO mixed: mean=0.50, std=0.50, adv=[1.0, -1.0, 1.0, -1.0]
    GRPO all_pass: mean=1.00, std=0.00, adv=[0.0, 0.0, 0.0, 0.0]
  text: Because `delta_w - delta_l = 1.5 - (-0.4) = 1.9`, raising `beta` from `0.1` to `0.5` scales the implicit reward margin fivefold from `0.1900` to `0.9500` and shrinks the DPO gradient weighting `sigmoid(-margin)` from `0.4526` to `0.2789` (the full gradient also carries the factor `beta`). In GRPO, the mixed group yields symmetric `+1.0` and `-1.0` advantages, whereas the all-pass group has zero reward variance and produces `0.0` advantage on every completion.
```

## Trace

```quarry-trace
caption: Compare model footprint and update signals across PPO RLHF, DPO, and GRPO
columns:
- Method
- Models required in training
- Sampling and baseline structure
rows:
- cells:
  - PPO RLHF
  - Policy, ref, reward model, value critic (4)
  - Online rollouts; learned value network supplies per-token baseline
  text: Supports online exploration with learned preference models at high memory and tuning cost. [src:huang-ppo-details] [src:zheng-ppo-secrets]
- cells:
  - DPO
  - Policy and frozen ref (2)
  - Offline static preference pairs; implicit reward via log-probability ratio
  text: 'Each pair needs four sequence log-probabilities: chosen and rejected, each under the policy and under the reference. [src:dpo-2023]'
- cells:
  - GRPO
  - Policy, frozen ref (when KL is used), and reward source (verifier or reward model)
  - Online group of G rollouts per prompt; group mean is baseline and group std scales centered rewards
  text: Pays for the missing critic with `G` generated completions per prompt in every batch of rollouts. [src:deepseekmath-2024] [src:trl-grpo]
```

## The trap

Two distinct failure modes appear in DPO and GRPO. In DPO, the preference margin `delta_w - delta_l` can increase while *both* `log pi_theta(y_w | x)` and `log pi_theta(y_l | x)` fall (likelihood displacement), and the probability they lose goes to other answers, some of them unwanted. [src:razin-displacement] [src:rlhf-book-direct] In GRPO, prompts where all `G` rollouts pass or all `G` fail have zero reward variance and `A_i = 0` for every completion, so the clipped policy-advantage term contributes zero reward-driven gradient (only the separate KL regularization term toward `pi_ref`, when `beta > 0`, can still contribute a gradient), spending rollout compute without reward signal. [src:d2l-baselines] [src:d2l-rl-sequences] [src:trl-grpo]

## Quick checks

```quarry-quick
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/direct-preference-optimization-and-grpo/partition-cancellation
  q: Why does DPO not need to evaluate the intractable partition function `Z(x)` when reparameterizing reward as `beta * log(pi*(y | x) / pi_ref(y | x)) + beta * log Z(x)`?
  a: Because `Z(x)` depends only on the prompt `x` and not on the response `y`, so `beta * log Z(x)` cancels out exactly in the Bradley-Terry difference `r(x, y_w) - r(x, y_l)`.
  why: Computing `Z(x)` would mean summing over every possible response to `x`, so this cancellation is what makes the loss computable.
  cite: dpo-2023
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/direct-preference-optimization-and-grpo/grpo-no-critic
  q: How does GRPO estimate completion-level advantages (applied to each completion's tokens) without training a separate neural value critic?
  a: GRPO samples a group of `G` completions for the same prompt, scores each completion, and assigns the group-standardized z-score `(r_i - mean(r)) / (std(r) + eps)` as the advantage for every token in completion `i`.
  why: 'The group mean estimates the reward to expect for the prompt as a whole. PPO''s critic is finer: it estimates the return from each point of the reply.'
  cite: deepseekmath-2024
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/direct-preference-optimization-and-grpo/grpo-zero-variance-group
  q: What gradient signal does a GRPO group of `G = 8` completions produce when every completion fails the verifier (`r_i = 0` for all `i`)?
  a: All eight advantages are zero (`A_i = 0`) because `r_i - mean(r) = 0`, so the clipped policy term produces zero reward-driven gradient; when `beta > 0`, the explicit KL penalty toward `pi_ref` can still contribute a gradient.
  why: With binary rewards, a prompt gives a reward signal only when some samples pass and others fail, so a prompt that is far too hard gives none.
  cite: d2l-baselines
```
