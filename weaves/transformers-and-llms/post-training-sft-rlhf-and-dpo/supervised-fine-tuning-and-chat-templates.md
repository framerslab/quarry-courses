---
id: "008623e7-bbdb-54f5-88b7-c16e5a9125e6"
slug: supervised-fine-tuning-and-chat-templates
title: Supervised fine-tuning and chat templates
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: flan-2021
    publisher: arXiv / Google Research
    title: Finetuned Language Models Are Zero-Shot Learners
    url: https://arxiv.org/abs/2109.01652
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: instructgpt-2022
    publisher: arXiv / OpenAI
    title: Training language models to follow instructions with human feedback
    url: https://arxiv.org/abs/2203.02155
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: lima-2023
    publisher: arXiv / Meta AI
    title: 'LIMA: Less Is More for Alignment'
    url: https://arxiv.org/abs/2305.11206
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: hf-chat-templates
    publisher: Hugging Face
    title: 'Transformers Documentation: Chat Templates'
    url: https://huggingface.co/docs/transformers/main/chat_templating
    accessed: "2026-12-10"
    license: Apache-2.0
---

# Supervised fine-tuning and chat templates

## In plain words

A base language model trained on raw web text predicts document continuations rather than conversational replies: given a question, it may append a second question or a numbered quiz instead of an answer. **Supervised fine-tuning (SFT)** adapts that base model on curated `(prompt, response)` dialogues using the same autoregressive cross-entropy objective, formatted through a **chat template** that inserts explicit role headers and boundary special tokens (such as `<|im_start|>user`, `<|im_end|>`, and `<|im_start|>assistant`). [src:flan-2021] [src:hf-chat-templates]

During SFT, the training batch contains both prompt tokens and assistant reply tokens in one sequence, like a script where two actors share one page. A common SFT configuration applies **assistant-only loss masking**, setting target labels to an ignore index (`-100` in standard cross-entropy) on system and user prompt positions so the loss averages exclusively over assistant response tokens and the closing end-of-turn token (whereas unmasked SFT includes prompt targets in the cross-entropy average). [src:instructgpt-2022] [src:hf-chat-templates]

Because dialogues vary widely in length, batching short and long turns with right-padding wastes matrix-multiply FLOPs on pad tokens. **Sequence packing** concatenates multiple dialogues end-to-end inside one fixed context block, paired with a block-diagonal causal attention mask so tokens from separate conversations cannot attend to one another, and per-document reset positional indices when the positional encoding needs local positions to reproduce standalone behavior. In the LIMA experiments, Zhou et al. fine-tuned a 65B pretrained base model on 1,000 curated prompt-response pairs and proposed the Superficial Alignment Hypothesis: most factual knowledge and capabilities are acquired during pretraining, while SFT primarily adapts output format and interaction style, with data diversity and curation quality varying outcomes more than scaling example count alone alongside FLAN's multi-task instruction formatting. [src:flan-2021] [src:lima-2023]

## Picture

```quarry-visual
caption: Chat templates serialize turns with role boundaries before assistant-only masking filters the loss. [src:hf-chat-templates]
alt: A left-to-right linear flowchart showing multi-turn dialogue passing to chat-template tokens, then prompt-label masking, and then assistant-only cross-entropy loss.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        D[Multi-turn dialogue] --> T[Chat template tokens]
        T --> M[Mask prompt as -100]
        M --> L[Assistant-only CE loss]
    title: SFT chat template and loss masking flow
  alt: A left-to-right linear flowchart showing multi-turn dialogue passing to chat-template tokens, then prompt-label masking, and then assistant-only cross-entropy loss.
```

![A left-to-right linear flowchart showing multi-turn dialogue passing to chat-template tokens, then prompt-label masking, and then assistant-only cross-entropy loss.](./assets/diagrams/supervised-fine-tuning-and-chat-templates-picture-1.svg)

## Why it works

Role delimiters mark speaker turns and supply an explicit stop token at the end of an assistant reply; when assistant-only loss masking is enabled, excluding prompt targets restricts cross-entropy gradients to assistant reply positions and the turn-ending token rather than user prompts. [src:instructgpt-2022] Right-padding spends matrix-multiply FLOPs on pad slots in proportion to the pad-token fraction of each batch, whereas unmasked concatenation allows causal attention to leak across unrelated conversations. [src:flan-2021]

## The rule

Serialize SFT training and inference turns through the same chat template; when using assistant-only loss masking, compute next-token cross-entropy over assistant response tokens plus the turn-ending special token (`L = -(1 / |A|) * sum over t in A of log P(x_t | x_(1..t-1))`) while masking prompt targets with `-100`, and enforce block-diagonal causal attention masks whenever independent dialogues are packed into one sequence (resetting position IDs when standalone-equivalent positional indices are required). [src:hf-chat-templates] [src:instructgpt-2022] [src:flan-2021]

## How to do it

1. Register reserved role and turn-boundary tokens in the tokenizer and verify round-trip encoding before running SFT. [src:hf-chat-templates]
2. Audit SFT examples for contradictory styles, truncated answers, and duplicated boilerplate, prioritizing diverse high-signal instruction formats over sheer sample count. [src:lima-2023]
3. When applying assistant-only loss masking, construct `labels` as a copy of `input_ids` and overwrite system, user, and assistant-header positions with `-100`, keeping the assistant body and final `<|im_end|>` token active. [src:instructgpt-2022]
4. Pack multiple variable-length conversations into fixed-length blocks with block-diagonal causal attention masks so separate dialogues cannot cross-attend, and reset per-document position IDs when the positional encoding requires local indices to match separate runs. [src:flan-2021]
5. Inspect decoded sample batches after tokenization and masking to verify that active labels align one-to-one with intended assistant tokens. [src:hf-chat-templates]

## Worked example

```quarry-example
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/sft-loss-masking-and-packing-numpy
  title: Compare unmasked vs assistant-only SFT loss and padded vs packed utilization in NumPy
  code: |-
    import numpy as np

    # Per-token negative log-likelihoods across 7 shifted next-token targets
    nll = np.array([2.4, 3.1, 2.8, 0.9, 0.5, 0.4, 0.2])
    # Labels: -100 masks prompt tokens; positive IDs mark assistant reply + end-of-turn
    labels = np.array([-100, -100, -100, -100, 42, 17, 2])
    active = labels >= 0

    loss_all = nll.mean()
    loss_masked = nll[active].mean()
    print(f"Unmasked mean NLL={loss_all:.4f} | Assistant-only NLL={loss_masked:.4f} (active={int(active.sum())}/{len(labels)})")

    # Token utilization for 3 dialogues of lengths [5, 6, 4] inside a 16-token block
    lengths = [5, 6, 4]
    block = 16
    pad_util = sum(lengths) / (len(lengths) * block)
    pack_util = sum(lengths) / block
    print(f"Token utilization: padded={pad_util:.4f} ({sum(lengths)}/{len(lengths)*block}) | packed={pack_util:.4f} ({sum(lengths)}/{block})")
  stdin: ""
  output: |
    Unmasked mean NLL=1.4714 | Assistant-only NLL=0.3667 (active=3/7)
    Token utilization: padded=0.3125 (15/48) | packed=0.9375 (15/16)
  text: Masking out the 4 high-loss prompt tokens (`2.4, 3.1, 2.8, 0.9`) shifts the scalar loss from `1.4714` to `0.3667`, concentrating gradient updates on the 3 assistant tokens. Packing the three short dialogues `[5, 6, 4]` into one 16-token block raises non-pad token density from `31.25%` (`15/48`) to `93.75%` (`15/16`). [src:instructgpt-2022] [src:flan-2021]
```

## Trace

```quarry-trace
caption: Compare batching and loss-masking choices in supervised fine-tuning [src:instructgpt-2022]
columns:
- Configuration
- Mechanism
- Compute and gradient tradeoff
rows:
- cells:
  - Right-padding
  - Append pad tokens to longest row in batch
  - Simple attention mask, but wastes FLOPs on pad slots when lengths vary
  text: Exclude padded targets from the loss and prevent valid queries from attending to pad keys (with causal right-padding, the causal mask already blocks valid queries from attending to trailing pad keys). [src:hf-chat-templates]
- cells:
  - Sequence packing
  - Concatenate dialogues into fixed block length
  - Reduces pad-token slots; requires block-diagonal attention to keep packed dialogues independent (an ordinary causal mask allows cross-dialogue attention) and optional per-document position resets depending on positional encoding
  text: Without document boundaries in the attention mask, later conversations attend into earlier ones; resetting positions depends on the positional encoding and whether packed runs must match separate runs. [src:flan-2021]
- cells:
  - Assistant-only masking
  - Set prompt labels to -100 before cross-entropy
  - Focuses updates on assistant outputs; prompt tokens supply causal context
  text: Leaving the closing end-of-turn token unmasked teaches the model when to stop. [src:instructgpt-2022]
```

## The trap

Masking out the assistant's closing end-of-turn special token (`<|im_end|>` or `[EOS]`) along with padding removes all training signal for stopping generation, causing the fine-tuned model to ramble past the end of its reply or hallucinate subsequent user turns. Mismatching the chat template between training and serving causes similar distribution drift. [src:hf-chat-templates]

## Quick checks

```quarry-quick
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/prompt-masking-role
  q: When prompt tokens receive label `-100` during SFT, do those prompt tokens enter the transformer forward pass?
  a: Yes. Prompt tokens remain in `input_ids` and build the causal key-value context for assistant tokens; `-100` excludes only the prompt positions from contributing terms to the cross-entropy loss.
  why: Loss masking filters target positions at the objective without removing conditioning context.
  cite: instructgpt-2022
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/packing-attention-mask
  q: What extra attention and positional bookkeeping does sequence packing require beyond concatenating token IDs?
  a: Packing requires tracking dialogue boundaries with a block-diagonal causal attention mask so tokens cannot attend across separate dialogues, plus resetting per-document position IDs when the positional encoding needs local positions to reproduce standalone behavior.
  why: Attention isolation prevents cross-conversation leakage, while position resets preserve local positional indices when packed runs must match separate runs.
  cite: flan-2021
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/lima-data-signal
  q: In the LIMA study, what hypothesis did Zhou et al. propose from fine-tuning a 65B pretrained base model on 1,000 curated prompt-response pairs?
  a: 'They proposed the Superficial Alignment Hypothesis: most factual knowledge is learned during pretraining while SFT primarily aligns output format and interaction style, with data quality and diversity affecting outcomes more than increasing example count alone.'
  why: LIMA's ablations varied curation quality, diversity, and example count to separate pretraining knowledge from post-training format adaptation.
  cite: lima-2023
```
