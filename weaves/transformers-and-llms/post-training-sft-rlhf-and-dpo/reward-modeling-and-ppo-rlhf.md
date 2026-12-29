---
id: d7152f76-029c-5c1e-a0cb-a8bffddffe8c
slug: reward-modeling-and-ppo-rlhf
title: Reward modeling and PPO RLHF
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: instructgpt-2022
    publisher: arXiv / OpenAI
    title: Training language models to follow instructions with human feedback
    url: https://arxiv.org/abs/2203.02155
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: ppo-2017
    publisher: arXiv / OpenAI
    title: Proximal Policy Optimization Algorithms
    url: https://arxiv.org/abs/1707.06347
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: rm-overopt-2022
    publisher: arXiv / OpenAI
    title: Scaling Laws for Reward Model Overoptimization
    url: https://arxiv.org/abs/2210.10760
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
---

# Reward modeling and PPO RLHF

## In plain words

SFT trains on demonstrations of one reference answer per prompt, so every token error weighs equally even when a small factual slip is far worse than a phrasing difference. **Reinforcement Learning from Human Feedback (RLHF)** introduces a two-stage pipeline: first train a scalar **reward model** `r_phi(x, y)` on human preference comparisons `(x, y_w, y_l)` where `y_w` is preferred over `y_l`, then optimize the language model policy `pi_theta` against that learned score. [src:instructgpt-2022]

The reward model replaces the unembedding head of an SFT checkpoint with a single linear projection from the final hidden state to a scalar, trained with the **Bradley-Terry pairwise preference loss**: `L_RM = -E[ log(sigmoid(r_phi(x, y_w) - r_phi(x, y_l))) ]`. Because the loss depends only on score differences, adding a constant shift to all rewards leaves preference probabilities unchanged. [src:instructgpt-2022]

In the RL stage, **Proximal Policy Optimization (PPO)** samples completions `y ~ pi_theta(. | x)`, scores them with `r_phi`, and subtracts a sampled per-token **KL divergence penalty** relative to a frozen **reference policy** `pi_ref` (typically the SFT checkpoint), where each response token `y_t` contributes `log pi_theta(y_t | x, y_<t) - log pi_ref(y_t | x, y_<t)`, giving sequence-level penalized reward `r_total = r_phi(x, y) - beta * (log pi_theta(y | x) - log pi_ref(y | x))`. A separate **value model (critic)** estimates expected return to compute advantages `A_t`, and PPO clips the importance ratio `rho_t = pi_theta / pi_old` to `[1 - eps, 1 + eps]` inside `min(rho_t * A_t, clip(rho_t, 1 - eps, 1 + eps) * A_t)`, zeroing the surrogate gradient with respect to `rho_t` once the ratio moves past the clipped boundary in the advantage direction. [src:ppo-2017] [src:instructgpt-2022]

## Picture

```quarry-visual
caption: 'Standard PPO RLHF coordinates four models: actor policy, frozen reference, reward model, and critic. [src:instructgpt-2022]'
alt: A left-to-right flowchart showing prompt x entering policy pi_theta to produce sampled reply y, which branches to reward model r_phi and reference policy pi_ref, merges into a KL-penalized reward node, and feeds a clipped PPO update node with value critic V.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X[Prompt x] --> P[Policy pi_theta]
        P --> Y[Sampled reply y]
        Y --> RM[Reward model r_phi]
        Y --> REF[Ref policy pi_ref]
        RM --> TOT[r_phi - beta * KL]
        REF --> TOT
        TOT --> PPO[Clipped PPO + Critic V]
    title: KL-regularized PPO RLHF loop
  alt: A left-to-right flowchart showing prompt x entering policy pi_theta to produce sampled reply y, which branches to reward model r_phi and reference policy pi_ref, merges into a KL-penalized reward node, and feeds a clipped PPO update node with value critic V.
```

![A left-to-right flowchart showing prompt x entering policy pi_theta to produce sampled reply y, which branches to reward model r_phi and reference policy pi_ref, merges into a KL-penalized reward node, and feeds a clipped PPO update node with value critic V.](./assets/diagrams/reward-modeling-and-ppo-rlhf-picture-1.svg)

## Why it works

Pairwise comparisons avoid requiring annotators to calibrate absolute numerical ratings across prompts because the Bradley-Terry likelihood depends only on relative score differences `r_phi(x, y_w) - r_phi(x, y_l)`. [src:instructgpt-2022] During RL optimization, however, the reward model is an imperfect proxy trained on finite preference data: in Gao et al.'s synthetic-oracle experiments, as policy KL distance from `pi_ref` grows, **reward hacking (overoptimization)** appears when proxy reward climbs while gold-model reward rises initially, peaks, and then declines. [src:rm-overopt-2022]

## The rule

Fit the scalar reward model with pairwise Bradley-Terry loss `-log(sigmoid(r(x, y_w) - r(x, y_l)))`, then maximize `E[r_phi(x, y)] - beta * KL(pi_theta || pi_ref)` via the clipped PPO surrogate `min(rho_t * A_t, clip(rho_t, 1 - eps, 1 + eps) * A_t)`, where `beta > 0` penalizes KL divergence from the reference policy without guaranteeing a fixed upper bound on policy drift. [src:instructgpt-2022] [src:ppo-2017]

## How to do it

1. Initialize the reward model from the SFT backbone with a scalar linear head reading the final end-of-turn hidden vector, and evaluate all `K` ranked completions for one prompt in the same batch to compute all `K * (K - 1) / 2` pairwise Bradley-Terry loss terms with a single forward pass per completion. [src:instructgpt-2022]
2. Hold four model roles in the PPO loop: trainable actor `pi_theta`, trainable value critic `V_psi`, frozen reference `pi_ref`, and frozen reward model `r_phi`. [src:instructgpt-2022]
3. Compute per-token KL terms `log pi_theta(y_t | x, y_(1..t-1)) - log pi_ref(y_t | x, y_(1..t-1))` and apply `beta` scaling to fold the divergence penalty into token rewards before generalized advantage estimation (GAE). [src:ppo-2017]
4. Update actor weights using the PPO clipped surrogate `min(rho_t * A_t, clip(rho_t, 1 - eps, 1 + eps) * A_t)` (commonly `eps = 0.2`) over a small number of PPO epochs per rollout batch. [src:ppo-2017]
5. Plot proxy reward alongside KL divergence `KL(pi_theta || pi_ref)` and periodic held-out human or gold-reward checks to detect overoptimization before quality turns downward. [src:rm-overopt-2022]

## Worked example

```quarry-example
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/bradley-terry-and-ppo-kl-numpy
  title: Compute Bradley-Terry preference loss and KL-penalized clipped PPO objective in NumPy
  code: |-
    import numpy as np

    def sigmoid(x):
        return 1.0 / (1.0 + np.exp(-x))

    # Two preference pairs: pair 0 ranks chosen higher; pair 1 misranks
    r_w = np.array([2.4, 1.1])
    r_l = np.array([0.8, 1.5])
    probs = sigmoid(r_w - r_l)
    bt_loss = -np.mean(np.log(probs))
    print("BT probs:", np.round(probs, 4).tolist(), f"| BT loss={bt_loss:.4f}")

    # Single-sample log-ratio KL estimate and clipped PPO surrogate (eps=0.2, beta=0.1)
    r_rm, beta, eps = 1.8, 0.1, 0.2
    log_pi, log_ref, log_old = -10.5, -12.0, -10.9
    kl_sample = log_pi - log_ref
    r_total = r_rm - beta * kl_sample
    adv = 0.6
    rho = float(np.exp(log_pi - log_old))
    unclipped = rho * adv
    clipped = float(np.clip(rho, 1.0 - eps, 1.0 + eps) * adv)
    ppo_obj = min(unclipped, clipped)
    print(f"KL_sample={kl_sample:.2f}, r_total={r_total:.4f} | rho={rho:.4f}, unclipped={unclipped:.4f}, ppo_obj={ppo_obj:.4f}")
  stdin: ""
  output: |
    BT probs: [0.832, 0.4013] | BT loss=0.5485
    KL_sample=1.50, r_total=1.6500 | rho=1.4918, unclipped=0.8951, ppo_obj=0.7200
  text: The Bradley-Terry model assigns `0.8320` probability to the correctly ordered pair (`2.4 - 0.8 = 1.6`) and `0.4013` to the misordered pair (`1.1 - 1.5 = -0.4`), giving mean loss `0.5485`. In the PPO step, the single-sample log-ratio estimate `log_pi - log_ref = 1.50` scaled by `beta = 0.1` reduces the penalized reward from `1.8000` to `1.6500`, and because `rho = 1.4918` exceeds `1 + eps = 1.2`, clipping caps the surrogate objective at `1.2 * 0.6 = 0.7200` rather than `0.8951`. [src:instructgpt-2022] [src:ppo-2017]
```

## Trace

```quarry-trace
caption: Four model roles coordinated during standard PPO RLHF [src:instructgpt-2022]
columns:
- Model role
- Weights updated
- Computation in each PPO iteration
rows:
- cells:
  - Actor policy pi_theta
  - "Yes"
  - Samples rollout completions and receives clipped PPO policy gradients
  text: Initialized from the SFT checkpoint so rollout sampling starts from the supervised policy. [src:instructgpt-2022]
- cells:
  - Reference policy pi_ref
  - No (frozen)
  - Evaluates log pi_ref(y_t | x, y_<t) at each response token; sampled per-token KL uses actor minus reference log probability
  text: Supplies frozen reference log-probabilities for the KL divergence penalty relative to the SFT checkpoint. [src:rm-overopt-2022]
- cells:
  - Reward model r_phi
  - No (frozen)
  - Produces scalar sequence score r_phi(x, y) on each sampled completion
  text: Trained beforehand via Bradley-Terry loss on human preference pairs. [src:instructgpt-2022]
- cells:
  - Value critic V_psi
  - "Yes"
  - Predicts expected return per token to estimate variance-reduced advantages
  text: Adds substantial GPU memory and hyperparameter sensitivity to PPO runs. [src:ppo-2017]
```

## The trap

Setting the KL coefficient `beta` near zero or optimizing PPO far past the reward model's training distribution triggers **reward hacking**: the actor discovers degenerate patterns (excessive verbosity, formulaic hedging, or keyword repetition) that drive proxy `r_phi` up while true human preference drops. Track `sqrt(KL)` against held-out evaluations alongside proxy reward. [src:rm-overopt-2022]

## Quick checks

```quarry-quick
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/bt-shift-invariance
  q: In the Bradley-Terry reward loss `-log(sigmoid(r(x, y_w) - r(x, y_l)))`, what happens to the loss if you add `+5.0` to every reward score?
  a: 'Nothing changes: the `+5.0` cancels in the difference `r(x, y_w) - r(x, y_l)`, leaving both preference probabilities and loss identical.'
  why: Pairwise Bradley-Terry probabilities depend solely on score differences, so reward models are shift-invariant.
  cite: instructgpt-2022
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/ppo-clip-purpose
  q: When advantage `A_t > 0` and importance ratio `rho_t = 1.5` with `eps = 0.2`, what value does the clipped PPO objective take?
  a: '`1.2 * A_t`, because `min(1.5 * A_t, 1.2 * A_t)` selects the clipped term at `1 + eps = 1.2`, which is flat in `rho_t` above `1.2`.'
  why: Taking the minimum with the clipped ratio zeroes the surrogate's derivative with respect to `rho_t` past `1 + eps` when `A_t > 0`, replacing second-order trust-region constraints with a first-order clipped objective.
  cite: ppo-2017
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/overoptimization-curve
  q: How do proxy reward and true (gold) reward behave as KL distance from `pi_ref` grows large in Gao et al.'s overoptimization study?
  a: Proxy reward continues climbing monotonically with KL distance, whereas true gold reward rises initially, reaches a peak, and then falls as the policy exploits flaws in the proxy reward model.
  why: Finite-data proxy reward models deviate from true preferences outside their training distribution (Goodhart's law).
  cite: rm-overopt-2022
```
