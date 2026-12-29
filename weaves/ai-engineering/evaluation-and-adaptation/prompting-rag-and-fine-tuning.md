---
id: ac5a0412-0e6a-5d5e-af6e-4c0488282598
slug: prompting-rag-and-fine-tuning
title: Prompting, RAG, and fine-tuning
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning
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
  - id: raschka-llm
    publisher: Manning Publications
    title: 'Sebastian Raschka: Build a Large Language Model (From Scratch)'
    url: https://www.manning.com/books/build-a-large-language-model-from-scratch
    accessed: "2026-12-09"
    license: All rights reserved
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd Ed. Draft)'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: stanford-cs224n
    publisher: Stanford University
    title: 'Stanford CS 224N: Natural Language Processing with Deep Learning'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: fsdl-llm
    publisher: Full Stack Deep Learning
    title: 'Full Stack Deep Learning: LLM Bootcamp'
    url: https://fullstackdeeplearning.com/llm-bootcamp/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Prompting, RAG, and fine-tuning

## In plain words

Adapting a foundation model follows an escalating ladder: **prompting** steers behavior with zero training, **RAG** (or a **live tool lookup** for real-time structured records such as inventory or pricing) injects fresh external facts at query time, and **fine-tuning** (via **supervised fine-tuning (SFT)**, **LoRA** adapters, or preference optimization like **DPO**) updates model weights to internalize specialized style, compact formatting, or smaller-model distillation. [src:huyen-ai-eng] [src:jurafsky-slp3]

Run the same golden evaluation suite and CI gates across prompting, RAG, and fine-tuned checkpoints so adaptation choices rest on measured results rather than guesswork. When errors stem from missing, volatile, or permission-scoped facts, improving RAG retrieval and reranking or querying a live tool addresses the data source without retraining weights whenever a policy or price updates. Fine-tuning fits persistent behavioral gaps (strict domain notation, consistent tone without long few-shot prompts, or distilling a high-volume task onto a smaller model trained on verified outputs collected and audited from an existing high-accuracy pipeline) once evals confirm prompting and RAG do not close the gap. [src:huyen-ai-eng] [src:fsdl-llm]

Full fine-tuning updates billions of parameters and risks catastrophic forgetting on general skills. **LoRA (Low-Rank Adaptation)** freezes the base matrix `W` (`d_out x d_in`) and learns two low-rank matrices `A` (`r x d_in`) and `B` (`d_out x r`) with small rank `r` (such as 8 or 16). Because only `A` and `B` receive gradients, optimizer states track only those adapter parameters and saved checkpoints store only the adapter weights (for a 4096 x 4096 projection at rank 16, 0.78 percent of the full matrix's parameters). Dataset quality (clean, deduplicated, verified examples) remains the primary lever on accuracy. [src:raschka-llm] [src:stanford-cs224n]

## Picture

```quarry-visual
caption: Climb from prompting to RAG or tool lookups for knowledge gaps, reserving fine-tuning for persistent behavioral gaps backed by verified data. [src:huyen-ai-eng]
alt: 'Top-down decision flowchart: Gap in evals goes to Prompt fix?; yes goes to Refine prompt; no goes to Missing facts?; yes goes to Improve RAG or tool lookup; no goes to Persistent gap + verified data?; yes goes to SFT or LoRA, and no goes to Collect data or revisit evals. [src:huyen-ai-eng]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Start[Gap in evals] --> P{Prompt fix?}
        P -->|yes| UseP[Refine prompt]
        P -->|no| K{Missing facts?}
        K -->|yes| UseR[Improve RAG or tool lookup]
        K -->|no| FT{Persistent gap + verified data?}
        FT -->|yes| UseFT[SFT or LoRA]
        FT -->|no| Audit[Collect data or revisit evals]
    title: Choosing prompting, RAG, or fine-tuning
  alt: 'Top-down decision flowchart: Gap in evals goes to Prompt fix?; yes goes to Refine prompt; no goes to Missing facts?; yes goes to Improve RAG or tool lookup; no goes to Persistent gap + verified data?; yes goes to SFT or LoRA, and no goes to Collect data or revisit evals. [src:huyen-ai-eng]'
```

![Top-down decision flowchart: Gap in evals goes to Prompt fix?; yes goes to Refine prompt; no goes to Missing facts?; yes goes to Improve RAG or tool lookup; no goes to Persistent gap + verified data?; yes goes to SFT or LoRA, and no goes to Collect data or revisit evals.](./assets/diagrams/prompting-rag-and-fine-tuning-picture-1.svg)

## Why it works

Fine-tuning adds data-curation, training, checkpoint-hosting, and upgrade maintenance costs, and static model weights cannot filter documents by caller permissions at query time or drop a revoked policy without retraining, whereas a retrieval system can enforce caller ACL predicates on indexed metadata at query time and reflect document updates on re-indexing. [src:huyen-ai-eng] Conversely, prompting alone hits a ceiling when you want to test whether a smaller model can reproduce a large model's domain extraction format without sending 3,000 tokens of few-shot examples on every request. [src:fsdl-llm] [src:raschka-llm]

## The rule

Try prompting first and use RAG or tool lookups when the task needs external facts; choose SFT/LoRA or preference tuning only when evals show persistent behavioral, formatting, domain-style, or cost-distillation gaps backed by a clean, verified training dataset. [src:huyen-ai-eng] [src:stanford-cs224n]

## How to do it

1. Inspect eval failures and test whether targeted prompt or few-shot revisions resolve the gap against the golden eval set first (for example, clearer instructions, output schemas, or boundary rules). [src:huyen-ai-eng]
2. If the gap persists because of knowledge failures (missing, volatile, or permission-scoped facts), add or improve RAG retrieval or a live tool lookup rather than baking facts into weights. [src:huyen-ai-eng]
3. If persistent behavioral gaps (wrong format, tone, domain notation, or cost-distillation targets) remain after prompt iteration (and retrieval iteration where needed), curate hundreds to a few thousand verified, deduplicated `(input, ideal_output)` examples (auditing labels manually, or collecting and auditing verified outputs from a high-accuracy pipeline) before running SFT or LoRA. [src:raschka-llm]
4. Use preference tuning (such as DPO over chosen vs rejected pairs) when you want to steer style, refusal nuance, or conciseness beyond SFT. [src:stanford-cs224n]
5. Evaluate every fine-tuned checkpoint on both the target task eval set and a general-capability regression set (covering instruction following, safety refusals, and unrelated core tasks) to measure score shifts against the base model. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/lora-parameter-savings
  title: Compare full-layer weights with a rank-16 LoRA adapter
  code: |-
    d_in = 4096
    d_out = 4096
    rank = 16

    full_params = d_in * d_out
    lora_params = (d_in * rank) + (rank * d_out)
    pct = round(100 * lora_params / full_params, 2)

    print("Full matrix params:", full_params)
    print("LoRA adapter params:", lora_params)
    print(f"Trainable share: {pct}%")
  stdin: ""
  output: |
    Full matrix params: 16777216
    LoRA adapter params: 131072
    Trainable share: 0.78%
  text: Factoring the update into two rank-16 matrices reduces trainable weights on this 4096 x 4096 projection from 16,777,216 down to 131,072 (0.78 percent of the full matrix), lowering the parameter count that optimizer states and saved adapter checkpoints track for this layer. [src:raschka-llm] [src:huyen-ai-eng]
```

## Trace

```quarry-trace
caption: Match adaptation technique to root failure mode [src:huyen-ai-eng]
columns:
- Method
- Fixes best
- Freshness / ACLs
- Ongoing cost
rows:
- cells:
  - Prompting + few-shot
  - Clarity, edge rules, quick tests
  - Instant edits
  - Per-request prompt tokens
  text: Prompting changes input instructions without modifying model weights, so teams typically evaluate it first before training weights; tasks requiring current, access-controlled facts may use retrieval from the start. [src:huyen-ai-eng]
- cells:
  - RAG
  - Private, dynamic, cited facts
  - Index refresh + per-user ACLs
  - Index + retrieval latency
  text: Re-indexing updated documents changes available context without retraining model weights. [src:fsdl-llm]
- cells:
  - SFT / LoRA / DPO
  - Style, format, and adapting a smaller model to meet task-quality targets
  - Frozen at train snapshot
  - Data curation + retraining
  text: Moves repeated formatting instructions into weights and can be combined with RAG when both custom style and external facts are needed. [src:raschka-llm]
```

## The trap

Fine-tuning a model on messy, unverified synthetic logs or trying to memorize volatile catalog prices into weights. Dirty training pairs degrade accuracy across tasks, and baked-in facts go stale whenever a price or policy changes and cannot be filtered per user at query time. [src:huyen-ai-eng] [src:fsdl-llm]

## Quick checks

```quarry-quick
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/qc-volatile-prices
  q: Your product catalog updates inventory and prices every ten minutes. Should you store catalog facts in fine-tuned weights or a RAG/tool lookup?
  a: A RAG index or live tool lookup.
  why: Fine-tuning freezes facts at training time and cannot track ten-minute inventory changes without constant retraining.
  cite: huyen-ai-eng
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/qc-lora-why
  q: How does LoRA change trainable parameter counts, optimizer states, and saved checkpoints compared with full supervised fine-tuning?
  a: It freezes the base model weights and trains only low-rank `A` and `B` adapter matrices per adapted layer, so fewer parameters are trained, optimizer states track only adapter parameters, and saved adapter checkpoints store only the adapter weights.
  why: Because only `A` and `B` receive gradients, optimizer states track only the adapter parameters during training and saved adapter checkpoints store only those adapter weights rather than a full copy of the base model.
  cite: raschka-llm
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/qc-distillation
  q: Your 3,000-token few-shot prompt works accurately on a large expensive model, but latency and spend are too high at scale. When does SFT help?
  a: Training a smaller model on audited demonstrations collected from your high-accuracy pipeline lets you test whether it meets golden eval targets with shorter prompts and lower serving compute.
  why: Moving repeated few-shot instructions into a smaller model's weights lets teams test whether shorter prompts and a smaller serving model can meet the same golden eval targets; measure quality, latency, and cost against the existing prompt-based setup.
  cite: fsdl-llm
```
