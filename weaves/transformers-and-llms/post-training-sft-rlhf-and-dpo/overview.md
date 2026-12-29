---
id: "1de4fb1f-1a41-57df-92e9-7c51fc9dd0fc"
slug: overview
title: 'Post-training: SFT, RLHF, DPO, and reasoning'
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/post-training-sft-rlhf-and-dpo
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - supervised-fine-tuning-and-chat-templates
  - reward-modeling-and-ppo-rlhf
  - direct-preference-optimization-and-grpo
  - lora-qlora-and-test-time-reasoning
---

# Post-training: SFT, RLHF, DPO, and reasoning

## The story

Trace how pretrained language models are adapted for multi-turn instruction following and verifiable reasoning through chat templates, assistant-only loss masking, Bradley-Terry reward modeling, KL-regularized PPO, closed-form DPO, group-relative GRPO, low-rank adapters (LoRA and QLoRA), and test-time compute scaling.

## Vocabulary

```quarry-vocab
- id: chat-template
  term: chat template
  plain: A deterministic serialization rule that wraps system, user, and assistant turns with role markers and end-of-turn special tokens before tokenization.
- id: assistant-only-loss-masking
  term: assistant-only loss masking
  plain: Assigning an ignore index such as -100 to prompt and system token targets so cross-entropy gradients update parameters only on assistant reply positions.
- id: kl-regularization-penalty
  term: KL regularization penalty
  plain: A weighted divergence term beta * KL(pi_theta || pi_ref) subtracted from the policy objective to penalize drift away from a frozen reference policy.
- id: dpo-implicit-reward
  term: DPO implicit reward
  plain: The closed-form score beta * log(pi_theta(y | x) / pi_ref(y | x)) obtained by rewriting the KL-constrained RL objective directly in terms of the policy.
- id: lora-adapter
  term: LoRA (Low-Rank Adaptation)
  plain: A fine-tuning parameterization that freezes a base weight matrix W_0 and adds a scaled product of two low-rank trainable matrices (alpha / r) * B @ A.
```
