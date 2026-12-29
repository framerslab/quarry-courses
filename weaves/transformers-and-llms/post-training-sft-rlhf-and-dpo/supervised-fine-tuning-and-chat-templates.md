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
    url: https://arxiv.org/pdf/2109.01652
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: lima-2023
    publisher: arXiv / Meta AI
    title: 'LIMA: Less Is More for Alignment'
    url: https://arxiv.org/pdf/2305.11206
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: hf-chat-templates
    publisher: Hugging Face
    title: 'Transformers Documentation: Chat Templates'
    url: https://huggingface.co/docs/transformers/main/chat_templating
    accessed: "2026-12-10"
    license: Apache-2.0
  - id: hf-chat-templates-4-34
    publisher: Hugging Face
    title: 'Transformers 4.34.1 Documentation: Templates for Chat Models'
    url: https://huggingface.co/docs/transformers/v4.34.1/chat_templating
    accessed: "2026-12-24"
    license: Apache-2.0
    section: What template should I use?
  - id: rlhf-book-instruction
    publisher: Nathan Lambert / rlhfbook.com
    title: 'RLHF and Post-Training Book, chapter 4: Instruction Fine-Tuning'
    url: https://rlhfbook.com/c/04-instruction-tuning
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: trl-sft
    publisher: Hugging Face
    title: 'TRL Documentation: SFT Trainer'
    url: https://huggingface.co/docs/trl/sft_trainer
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: trl-chat-templates
    publisher: Hugging Face
    title: 'TRL Documentation: Chat Templates'
    url: https://huggingface.co/docs/trl/chat_templates
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: krell-packing
    publisher: arXiv
    title: 'Efficient Sequence Packing without Cross-contamination: Accelerating Large Language Models without Impacting Performance'
    url: https://arxiv.org/pdf/2107.02027
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: kundu-packing
    publisher: arXiv
    title: Enhancing Training Efficiency Using Packing with Flash Attention
    url: https://arxiv.org/pdf/2407.09105
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-positions
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.4: Positional Information'
    url: https://d2l.ai/chapter_attention/positional-information.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "10.4.3 Rotary Position Embeddings"
  - id: d2l-masking
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.2: Attention Scoring and Masking'
    url: https://d2l.ai/chapter_attention/attention-scoring.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "10.2.2 Masking"
  - id: huang-ppo-details
    publisher: arXiv
    title: 'The N+ Implementation Details of RLHF with PPO: A Case Study on TL;DR Summarization'
    url: https://arxiv.org/pdf/2403.17031
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Supervised fine-tuning and chat templates

## In plain words

A base language model trained on raw text predicts document continuations rather than conversational replies: given a question, it may append more questions of the same kind instead of an answer. [src:rlhf-book-instruction] [src:hf-chat-templates] **Supervised fine-tuning (SFT)** adapts that base model on curated `(prompt, response)` dialogues using the same autoregressive cross-entropy objective, formatted through a **chat template** that inserts explicit role headers and boundary special tokens (such as `<|im_start|>user`, `<|im_end|>`, and `<|im_start|>assistant`). [src:rlhf-book-instruction] [src:trl-sft] [src:lima-2023]

During SFT, the training batch contains both prompt tokens and assistant reply tokens in one sequence, like a script where two actors share one page. A common SFT configuration applies **assistant-only loss masking**, setting target labels to an ignore index (`-100` by default in TRL) on system and user prompt positions so the loss averages exclusively over assistant response tokens and the closing end-of-turn token (whereas unmasked SFT includes prompt targets in the cross-entropy average). [src:rlhf-book-instruction] [src:trl-sft] [src:trl-chat-templates]

When dialogues vary widely in length, padding the short ones spends GPU computation on pad tokens. **Sequence packing** puts several dialogues end to end into one block, which saves slots when padding would leave many of them empty. Padding only to the longest dialogue of a batch already wastes little when all of them are about equally long. A packed block needs a block-diagonal causal attention mask so tokens from separate conversations cannot attend to one another. [src:kundu-packing] [src:krell-packing] Positions restart at each conversation when the model adds an absolute position to each token; a rotary encoding, which reads only the distance between two tokens, gives the same result without the restart. [src:krell-packing] [src:d2l-positions] In the LIMA experiments, Zhou et al. fine-tuned a 65B pretrained base model on 1,000 curated prompt-response pairs and proposed the Superficial Alignment Hypothesis: a model learns almost all its knowledge and capabilities in pretraining, while alignment teaches it which format to use with people. In their ablations, more diverse prompts and better answers helped, while more examples alone might not. [src:lima-2023] FLAN's earlier recipe was multi-task: many kinds of task, each phrased as an instruction. [src:flan-2021]

## Picture

```quarry-visual
caption: Chat templates serialize turns with role boundaries before assistant-only masking filters the loss. [src:trl-sft]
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

Under assistant-only masking the prompt tokens add no loss term of their own, yet gradients flow back through them, because the reply is predicted from them. [src:rlhf-book-instruction] [src:trl-chat-templates] Pad slots only cost computation: in a data set where half of all tokens are padding, skipping them halves the slots to process and can come close to doubling the speed. [src:krell-packing]

## The rule

Serialize SFT training and inference turns through the same chat template. [src:hf-chat-templates-4-34] With assistant-only loss masking, set prompt targets to `-100` and average next-token cross-entropy over the reply and its turn-ending token, `L = -(1 / |A|) * sum over t in A of log P(x_t | x_(1..t-1))`. [src:trl-sft] [src:trl-chat-templates] Use a block-diagonal causal mask when packing independent dialogues. [src:krell-packing] [src:kundu-packing]

## How to do it

1. Register reserved role and turn-boundary tokens in the tokenizer, resize the model's embedding table if that adds new IDs, and verify round-trip encoding before running SFT.
2. Audit SFT examples for contradictory styles, truncated answers, and duplicated boilerplate, prioritizing diverse high-signal instruction formats over sheer sample count. [src:lima-2023]
3. When applying assistant-only loss masking, construct `labels` as a copy of `input_ids` and overwrite system, user, and assistant-header positions with `-100`, keeping the assistant body and final `<|im_end|>` token active. [src:trl-sft] [src:trl-chat-templates]
4. Fill each fixed-length block with whole conversations until the next one would not fit, and record where each one starts. Build the block-diagonal mask, and the position reset if your encoding needs one, from those starts. If prompt targets stay unmasked, leave the first token of each later conversation out of the loss, so that the one before is not trained to predict it. [src:krell-packing] [src:kundu-packing] [src:d2l-positions]
5. Inspect decoded sample batches after tokenization and masking to verify that active labels align one-to-one with intended assistant tokens.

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
  text: Masking out the 4 high-loss prompt tokens (`2.4, 3.1, 2.8, 0.9`) shifts the scalar loss from `1.4714` to `0.3667`, because only the 3 assistant targets add loss terms. If each dialogue is padded to a fixed length of 16 tokens, the three need three blocks. Packed into one block, they raise the share of real tokens from `31.25%` (`15/48`) to `93.75%` (`15/16`).
```

## Trace

```quarry-trace
caption: Compare batching and loss-masking choices in supervised fine-tuning
columns:
- Configuration
- Mechanism
- Compute and gradient tradeoff
rows:
- cells:
  - Right-padding
  - Append pad tokens to shorter rows until they match the longest row in the batch
  - Simple attention mask, but wastes FLOPs on pad slots when lengths vary
  text: Exclude padded targets from the loss and prevent valid queries from attending to pad keys (with causal right-padding, the causal mask already blocks valid queries from attending to trailing pad keys). [src:trl-sft] [src:d2l-masking]
- cells:
  - Sequence packing
  - Concatenate dialogues into fixed block length
  - Saves pad slots when dialogues are much shorter than the padded length; needs a block-diagonal mask, and a position reset for absolute positions
  text: When a block takes whole dialogues only, a few slots at its end usually stay empty. [src:krell-packing]
- cells:
  - Assistant-only masking
  - Set prompt labels to -100 before cross-entropy
  - Focuses updates on assistant outputs; prompt tokens supply causal context
  text: Leaving the closing end-of-turn token unmasked teaches the model when to stop. [src:huang-ppo-details] [src:trl-chat-templates]
```

## The trap

Masking out the assistant's closing end-of-turn special token (`<|im_end|>` or `[EOS]`) along with padding removes every target that asks the model to stop at the end of a reply, so the fine-tuned model often runs on past the end of its reply. [src:huang-ppo-details] Serving with a chat template that turns a conversation into other tokens than training did can also make the model perform worse. [src:hf-chat-templates-4-34]

## Quick checks

```quarry-quick
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/prompt-masking-role
  q: When prompt tokens receive label `-100` during SFT, do those prompt tokens enter the transformer forward pass?
  a: Yes. Prompt tokens remain in `input_ids` and build the causal key-value context for assistant tokens; `-100` excludes only the prompt positions from contributing terms to the cross-entropy loss.
  why: If the prompt were cut from the input instead, the model would learn replies without the question they answer.
  cite: trl-sft
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/packing-attention-mask
  q: What extra attention and positional bookkeeping does sequence packing require beyond concatenating token IDs?
  a: Packing requires tracking dialogue boundaries with a block-diagonal causal attention mask so tokens cannot attend across separate dialogues, plus resetting per-document position IDs when the positional encoding needs local positions to reproduce standalone behavior.
  why: Without the mask, a token of the second dialogue could read the first one, which it never sees when it runs alone.
  cite: krell-packing
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/supervised-fine-tuning-and-chat-templates/lima-data-signal
  q: In the LIMA study, what hypothesis did Zhou et al. propose from fine-tuning a 65B pretrained base model on 1,000 curated prompt-response pairs?
  a: 'They proposed the Superficial Alignment Hypothesis: a model learns almost all its knowledge in pretraining, and alignment teaches it which format to use with people.'
  why: LIMA's ablations varied answer quality, prompt diversity, and the number of examples; quality and diversity helped, and more examples alone might not.
  cite: lima-2023
```
