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
    url: https://arxiv.org/pdf/2203.02155
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.5 Models"
  - id: ppo-2017
    publisher: arXiv / OpenAI
    title: Proximal Policy Optimization Algorithms
    url: https://arxiv.org/pdf/1707.06347
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3 Clipped Surrogate Objective"
  - id: rm-overopt-2022
    publisher: arXiv / OpenAI
    title: Scaling Laws for Reward Model Overoptimization
    url: https://arxiv.org/pdf/2210.10760
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: stiennon-summarize
    publisher: arXiv
    title: Learning to summarize from human feedback
    url: https://arxiv.org/pdf/2009.01325
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: christiano-preferences
    publisher: arXiv
    title: Deep Reinforcement Learning from Human Preferences
    url: https://arxiv.org/pdf/1706.03741
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: rlhf-book-overview
    publisher: Nathan Lambert / rlhfbook.com
    title: 'RLHF and Post-Training Book, chapter 3: Training Overview'
    url: https://rlhfbook.com/c/03-training-overview
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: rlhf-book-reward
    publisher: Nathan Lambert / rlhfbook.com
    title: 'RLHF and Post-Training Book, chapter 5: Reward Modeling'
    url: https://rlhfbook.com/c/05-reward-models
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Training a Bradley-Terry Reward Model
  - id: rlhf-book-rl
    publisher: Nathan Lambert / rlhfbook.com
    title: 'RLHF and Post-Training Book, chapter 6: Reinforcement Learning'
    url: https://rlhfbook.com/c/06-policy-gradients
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Proximal Policy Optimization (PPO)
  - id: rlhf-book-overopt
    publisher: Nathan Lambert / rlhfbook.com
    title: 'RLHF and Post-Training Book, chapter 14: Over-Optimization'
    url: https://rlhfbook.com/c/14-over-optimization
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: d2l-ppo
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 15.2: Trust Regions and Proximal Policy Optimization'
    url: https://d2l.ai/chapter_deep-reinforcement-learning/ppo.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "15.2.3.3 The Clipped Objective"
  - id: deepseekmath-2024
    publisher: arXiv / DeepSeek-AI
    title: 'DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models'
    url: https://arxiv.org/pdf/2402.03300
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "4.1.1. From PPO to GRPO"
---

# Reward modeling and PPO RLHF

## In plain words

SFT makes a set of human demonstrations as likely as possible, and that objective does not tell a serious error, such as a made-up fact, from a harmless one, such as a synonym in place of another. [src:stiennon-summarize] **Reinforcement Learning from Human Feedback (RLHF)** introduces a two-stage pipeline: first train a scalar **reward model** `r_phi(x, y)` on human preference comparisons `(x, y_w, y_l)` where `y_w` is preferred over `y_l`, then optimize the language model policy `pi_theta` against that learned score. [src:instructgpt-2022]

The reward model replaces the unembedding head of an SFT checkpoint with a single linear projection from the final hidden state to a scalar, trained with the **Bradley-Terry pairwise preference loss**: `L_RM = -E[ log(sigmoid(r_phi(x, y_w) - r_phi(x, y_l))) ]`. Because the loss depends only on score differences, adding a constant shift to all rewards leaves preference probabilities unchanged. [src:instructgpt-2022] [src:rlhf-book-reward]

In the RL stage, **Proximal Policy Optimization (PPO)** samples completions `y ~ pi_theta(. | x)`, scores them with `r_phi`, and subtracts a sampled per-token **KL divergence penalty** relative to a frozen **reference policy** `pi_ref` (typically the SFT checkpoint), where each response token `y_t` contributes `log pi_theta(y_t | x, y_<t) - log pi_ref(y_t | x, y_<t)`, giving sequence-level penalized reward `r_total = r_phi(x, y) - beta * (log pi_theta(y | x) - log pi_ref(y | x))`. [src:instructgpt-2022] [src:rlhf-book-rl] [src:deepseekmath-2024] A separate **value model (critic)** estimates expected return to compute advantages `A_t`, and PPO clips the importance ratio `rho_t = pi_theta / pi_old` to `[1 - eps, 1 + eps]` inside `min(rho_t * A_t, clip(rho_t, 1 - eps, 1 + eps) * A_t)`, zeroing the surrogate gradient with respect to `rho_t` once the ratio moves past the clipped boundary in the advantage direction. [src:ppo-2017] [src:rlhf-book-rl]

## Picture

```quarry-visual
caption: 'Standard PPO RLHF coordinates four models: actor policy, frozen reference, reward model, and critic. [src:rlhf-book-rl]'
alt: A left-to-right flowchart showing prompt x entering policy pi_theta to produce sampled reply y, which goes to reward model r_phi and reference policy pi_ref. The reward score, the reference log-probabilities, and the policy's own log-probabilities merge into a KL-penalized reward node, which feeds a clipped PPO update node with value critic V.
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
        REF -->|log pi_ref| TOT
        P -->|log pi_theta| TOT
        TOT --> PPO[Clipped PPO + Critic V]
    title: KL-regularized PPO RLHF loop
  alt: A left-to-right flowchart showing prompt x entering policy pi_theta to produce sampled reply y, which goes to reward model r_phi and reference policy pi_ref. The reward score, the reference log-probabilities, and the policy's own log-probabilities merge into a KL-penalized reward node, which feeds a clipped PPO update node with value critic V.
```

![A left-to-right flowchart showing prompt x entering policy pi_theta to produce sampled reply y, which goes to reward model r_phi and reference policy pi_ref. The reward score, the reference log-probabilities, and the policy's own log-probabilities merge into a KL-penalized reward node, which feeds a clipped PPO update node with value critic V.](./assets/diagrams/reward-modeling-and-ppo-rlhf-picture-1.svg)

## Why it works

In a pairwise comparison the annotator says which of two answers is better instead of giving an absolute score, and the Bradley-Terry likelihood uses only the score difference `r_phi(x, y_w) - r_phi(x, y_l)`. [src:christiano-preferences] [src:rlhf-book-reward] During RL optimization, however, the reward model is an imperfect proxy trained to predict human preferences: in Gao et al.'s synthetic-oracle experiments, as policy KL distance from `pi_ref` grows, **reward hacking (overoptimization)** appears: the proxy reward keeps climbing while the gold-model reward first rises, then falls. [src:rm-overopt-2022] [src:rlhf-book-overopt]

## The rule

Fit the scalar reward model with the pairwise Bradley-Terry loss `-log(sigmoid(r(x, y_w) - r(x, y_l)))`. [src:instructgpt-2022] [src:rlhf-book-reward] Then maximize `E[r_phi(x, y)] - beta * KL(pi_theta || pi_ref)` with the clipped PPO surrogate `min(rho_t * A_t, clip(rho_t, 1 - eps, 1 + eps) * A_t)`. [src:instructgpt-2022] [src:ppo-2017] A larger `beta` keeps the policy closer to the reference. [src:rlhf-book-overview]

## How to do it

1. Initialize the reward model from the SFT backbone with a scalar linear head reading the final end-of-turn hidden vector, and evaluate all `K` ranked completions for one prompt in the same batch to compute all `K * (K - 1) / 2` pairwise Bradley-Terry loss terms with a single forward pass per completion. [src:instructgpt-2022] [src:rlhf-book-reward]
2. Hold four model roles in the PPO loop: trainable actor `pi_theta`, trainable value critic `V_psi`, frozen reference `pi_ref`, and frozen reward model `r_phi`. [src:rlhf-book-rl] [src:rm-overopt-2022]
3. Build one reward per response token: minus `beta` times its KL term `log pi_theta(y_t | x, y_(1..t-1)) - log pi_ref(y_t | x, y_(1..t-1))`, with the log-probabilities recorded when the policy sampled the token, plus the score `r_phi(x, y)` on the last token. Then run generalized advantage estimation (GAE). [src:rlhf-book-rl] [src:deepseekmath-2024]
4. Update actor weights using the PPO clipped surrogate `min(rho_t * A_t, clip(rho_t, 1 - eps, 1 + eps) * A_t)` (commonly `eps = 0.2`) over a small number of PPO epochs per rollout batch, and train the critic in the same epochs to predict the estimated returns. [src:ppo-2017] [src:d2l-ppo]
5. Plot proxy reward alongside KL divergence `KL(pi_theta || pi_ref)` and periodic held-out human or gold-reward checks. Overoptimization shows when the held-out score falls while the proxy reward rises; go back to a checkpoint from before the fall. [src:rlhf-book-overopt]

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

    # One-token completion: log-ratio KL estimate and clipped PPO surrogate (eps=0.2, beta=0.1)
    r_rm, beta, eps = 1.8, 0.1, 0.2
    # log_old: the policy that sampled the token; log_pi: the policy after some updates
    log_pi, log_ref, log_old = -0.5, -2.4, -0.9
    kl_sample = log_old - log_ref
    r_total = r_rm - beta * kl_sample
    value = 1.05  # the critic's estimate before the token
    adv = r_total - value
    rho = float(np.exp(log_pi - log_old))
    unclipped = rho * adv
    clipped = float(np.clip(rho, 1.0 - eps, 1.0 + eps) * adv)
    ppo_obj = min(unclipped, clipped)
    print(f"KL_sample={kl_sample:.2f}, r_total={r_total:.4f} | rho={rho:.4f}, unclipped={unclipped:.4f}, ppo_obj={ppo_obj:.4f}")
  stdin: ""
  output: |
    BT probs: [0.832, 0.4013] | BT loss=0.5485
    KL_sample=1.50, r_total=1.6500 | rho=1.4918, unclipped=0.8951, ppo_obj=0.7200
  text: The Bradley-Terry model assigns `0.8320` probability to the correctly ordered pair (`2.4 - 0.8 = 1.6`) and `0.4013` to the misordered pair (`1.1 - 1.5 = -0.4`), giving mean loss `0.5485`. In the PPO step for a one-token completion, the single-sample log-ratio estimate `log_old - log_ref = 1.50` scaled by `beta = 0.1` reduces the penalized reward from `1.8000` to `1.6500`. The critic expected `1.05`, so the advantage is `0.6`, and because `rho = 1.4918` exceeds `1 + eps = 1.2`, clipping caps the surrogate objective at `1.2 * 0.6 = 0.7200` rather than `0.8951`.
```

## Trace

```quarry-trace
caption: Four model roles coordinated during standard PPO RLHF [src:rlhf-book-rl]
columns:
- Model role
- Weights updated
- Computation in each PPO iteration
rows:
- cells:
  - Actor policy pi_theta
  - "Yes"
  - Samples rollout completions and receives clipped PPO policy gradients
  text: Initialized from the SFT checkpoint so rollout sampling starts from the supervised policy. [src:instructgpt-2022] [src:stiennon-summarize]
- cells:
  - Reference policy pi_ref
  - No (frozen)
  - Evaluates log pi_ref(y_t | x, y_<t) at each response token; sampled per-token KL uses actor minus reference log probability
  text: Costs one more forward pass over every sampled reply, but no gradients. [src:rlhf-book-rl]
- cells:
  - Reward model r_phi
  - No (frozen)
  - Produces scalar sequence score r_phi(x, y) on each sampled completion
  text: Gives one number for the whole reply, so it does not say which token earned it. [src:instructgpt-2022] [src:rlhf-book-reward]
- cells:
  - Value critic V_psi
  - "Yes"
  - Predicts expected return per token to estimate variance-reduced advantages
  text: Adds one more large language model to hold in GPU memory and to train. [src:rlhf-book-rl]
```

## The trap

A KL coefficient `beta` near zero leaves the optimizer free to chase the proxy reward, and too much optimization against that reward leads to **reward hacking**: the actor finds patterns (long, confident answers, hedging, or repeated rare tokens) that raise `r_phi` while the answers get less useful. [src:rlhf-book-overview] [src:rlhf-book-overopt] Track the KL divergence, averaged over many sampled tokens, together with held-out evaluations and the proxy reward.

## Quick checks

```quarry-quick
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/bt-shift-invariance
  q: In the Bradley-Terry reward loss `-log(sigmoid(r(x, y_w) - r(x, y_l)))`, what happens to the loss if you add `+5.0` to every reward score?
  a: 'Nothing changes: the `+5.0` cancels in the difference `r(x, y_w) - r(x, y_l)`, leaving both preference probabilities and loss identical.'
  why: Because training sees only differences, a single reward score has no absolute meaning; only comparisons for the same prompt do.
  cite: instructgpt-2022
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/ppo-clip-purpose
  q: When advantage `A_t > 0` and importance ratio `rho_t = 1.5` with `eps = 0.2`, what value does the clipped PPO objective take?
  a: '`1.2 * A_t`, because `min(1.5 * A_t, 1.2 * A_t)` selects the clipped term at `1 + eps = 1.2`, which is flat in `rho_t` above `1.2`.'
  why: Beyond the clip range a larger ratio brings no gain, so the update has no reason to push this token's probability further.
  cite: ppo-2017
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/reward-modeling-and-ppo-rlhf/overoptimization-curve
  q: How do proxy reward and true (gold) reward behave as KL distance from `pi_ref` grows large in Gao et al.'s overoptimization study?
  a: The proxy reward keeps climbing, whereas the gold reward rises at first, reaches a peak, and then falls as the policy exploits flaws in the proxy model.
  why: The proxy learned from a limited set of comparisons, and optimization moves the policy toward replies unlike those, where its score is least reliable.
  cite: rm-overopt-2022
```
