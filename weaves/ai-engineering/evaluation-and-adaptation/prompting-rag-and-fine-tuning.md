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
  - id: aws-customize
    publisher: Amazon Web Services
    title: 'AWS Well-Architected, Generative AI Lens: GENOPS05-BP01 Learn when to customize models'
    url: https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/genops05-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: sk-plugins
    publisher: Microsoft
    title: 'Semantic Kernel: Using plugins for Retrieval Augmented Generation (RAG)'
    url: https://learn.microsoft.com/en-us/semantic-kernel/concepts/plugins/using-data-retrieval-functions-for-rag
    accessed: "2026-12-24"
    license: All rights reserved
  - id: foundry-training
    publisher: Microsoft
    title: 'Microsoft Foundry: Training in Microsoft Foundry'
    url: https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/overview
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-accuracy
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Optimizing LLM Accuracy'
    url: https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy
    accessed: "2026-12-24"
    license: All rights reserved
  - id: foundry-rag
    publisher: Microsoft
    title: 'Microsoft Foundry: Retrieval augmented generation (RAG) and indexes in Microsoft Foundry'
    url: https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation
    accessed: "2026-12-24"
    license: All rights reserved
  - id: lora-paper
    publisher: arXiv
    title: 'Hu et al.: LoRA: Low-Rank Adaptation of Large Language Models'
    url: https://arxiv.org/pdf/2106.09685
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: forgetting
    publisher: arXiv
    title: 'Luo et al.: An Empirical Study of Catastrophic Forgetting in Large Language Models During Continual Fine-tuning'
    url: https://arxiv.org/pdf/2308.08747
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: azure-acl
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search): Document-Level Access Control'
    url: https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview
    accessed: "2026-12-24"
    license: All rights reserved
    section: Pattern for security trimming using filters
  - id: aws-rag-vs-ft
    publisher: Amazon Web Services
    title: 'AWS Prescriptive Guidance: Comparing Retrieval Augmented Generation and fine-tuning'
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/retrieval-augmented-generation-options/rag-vs-fine-tuning.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: bedrock-sync
    publisher: Amazon Web Services
    title: 'Amazon Bedrock User Guide: Sync your data with your Amazon Bedrock knowledge base'
    url: https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: google-tuning
    publisher: Google Cloud
    title: 'Gemini platform documentation: Introduction to tuning'
    url: https://docs.cloud.google.com/gemini/platform/models/capabilities/tuning
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: ft-safety
    publisher: arXiv
    title: 'Qi et al.: Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!'
    url: https://arxiv.org/pdf/2310.03693
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: robustft
    publisher: arXiv
    title: 'Luo et al.: RobustFT: Robust Supervised Fine-tuning for Large Language Models under Noisy Response'
    url: https://arxiv.org/pdf/2412.14922
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Prompting, RAG, and fine-tuning

## In plain words

Adapting a foundation model follows an escalating ladder: **prompting** steers behavior with zero training, **RAG** (or a **live tool lookup** for real-time structured records such as inventory or pricing) injects fresh external facts at query time, and **fine-tuning** trains the model on examples (**supervised fine-tuning (SFT)**) or on pairs of a better and a worse answer (**DPO**), often through small **LoRA** adapters, for a set style or format, or to teach a smaller model a task. [src:aws-customize] [src:sk-plugins] [src:foundry-training]

Run the same golden evaluation suite across prompting, RAG, and fine-tuned checkpoints so adaptation choices rest on measured results rather than guesswork. [src:openai-accuracy] When errors stem from missing, volatile, or permission-scoped facts, improving RAG retrieval or querying a live tool addresses the cause, and a changed policy or price needs no retraining. [src:foundry-rag] [src:sk-plugins] [src:aws-customize] Fine-tuning fits persistent behavioral gaps (domain-specific language, consistent tone without long few-shot prompts, or distilling a task onto a smaller model trained on a larger model's checked outputs) once evals confirm prompting and RAG do not close the gap. [src:aws-customize] [src:openai-accuracy] [src:foundry-training]

Full fine-tuning updates all of the model's weights and risks catastrophic forgetting of general skills. [src:lora-paper] [src:forgetting] **LoRA (Low-Rank Adaptation)** freezes the base matrix `W` (`d_out x d_in`) and learns two low-rank matrices `A` (`r x d_in`) and `B` (`d_out x r`) with small rank `r` (such as 8 or 16). Only `A` and `B` receive gradients, so the optimizer keeps state for them alone (for a 4096 x 4096 projection at rank 16, 0.78 percent of the full matrix's parameters). You can export the adapter by itself; a full training checkpoint can also hold the frozen weights. [src:lora-paper] Dataset quality (accurate, deduplicated, representative examples) can matter more than dataset size. [src:openai-accuracy] [src:foundry-training]

## Picture

```quarry-visual
caption: Climb from prompting to RAG or tool lookups for knowledge gaps, [src:aws-customize] [src:sk-plugins] reserving fine-tuning for persistent behavioral gaps backed by verified data. [src:foundry-rag] [src:foundry-training]
alt: 'Top-down decision flowchart: Gap in evals goes to Prompt fix?; yes goes to Refine prompt; no goes to Missing facts?; yes goes to Improve RAG or tool lookup; no goes to Persistent gap + verified data?; yes goes to Fine-tune (SFT, often with LoRA), and no goes to Collect data or revisit evals.'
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
        FT -->|yes| UseFT[Fine-tune: SFT, often with LoRA]
        FT -->|no| Audit[Collect data or revisit evals]
    title: Choosing prompting, RAG, or fine-tuning
  alt: 'Top-down decision flowchart: Gap in evals goes to Prompt fix?; yes goes to Refine prompt; no goes to Missing facts?; yes goes to Improve RAG or tool lookup; no goes to Persistent gap + verified data?; yes goes to Fine-tune (SFT, often with LoRA), and no goes to Collect data or revisit evals.'
```

![Top-down decision flowchart: Gap in evals goes to Prompt fix?; yes goes to Refine prompt; no goes to Missing facts?; yes goes to Improve RAG or tool lookup; no goes to Persistent gap + verified data?; yes goes to Fine-tune (SFT, often with LoRA), and no goes to Collect data or revisit evals.](./assets/diagrams/prompting-rag-and-fine-tuning-picture-1.svg)

## Why it works

Fine-tuning adds data-curation, training, checkpoint-hosting, and upgrade maintenance costs and is a poor fit for facts that change often, [src:foundry-training] [src:aws-rag-vs-ft] whereas a retrieval system can enforce caller ACL predicates on indexed metadata at query time and show updated documents after re-indexing. [src:azure-acl] [src:bedrock-sync] Prompting alone can fall short when you want a smaller model to match a large model's results without sending long few-shot examples (say, 3,000 tokens) on every request. [src:openai-accuracy] [src:foundry-training]

## The rule

Try prompting first, and use RAG or tool lookups when the task needs external facts. [src:aws-customize] [src:foundry-rag] [src:sk-plugins] Choose fine-tuning when evals still show a gap in behavior or cost and you have a checked training dataset. [src:openai-accuracy] [src:foundry-training]

## How to do it

1. Inspect eval failures and test whether targeted prompt or few-shot revisions resolve the gap against the golden eval set first (for example, clearer instructions, output schemas, or boundary rules). [src:openai-accuracy]
2. If the failures come from missing facts, improve retrieval or add a live lookup, and run the suite again. [src:openai-accuracy] [src:foundry-rag] [src:sk-plugins]
3. If persistent behavioral gaps (wrong format, tone, domain notation, or cost-distillation targets) remain after prompt iteration (and retrieval iteration where needed), curate hundreds to thousands of checked, deduplicated `(input, ideal_output)` examples (labeling them, or logging and pruning the outputs of a prompt that already works) before running SFT, with or without LoRA. [src:google-tuning] [src:foundry-training] [src:openai-accuracy]
4. Use preference tuning (such as DPO over chosen vs rejected pairs) when you want to steer tone, helpfulness, or completeness beyond SFT. [src:google-tuning] [src:foundry-training]
5. Evaluate every fine-tuned checkpoint on both the target task eval set and a general-capability regression set (covering general knowledge, reasoning, and safety refusals) to measure score shifts against the base model. [src:foundry-training] [src:forgetting] [src:ft-safety]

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
  text: The two rank-16 matrices have 131,072 weights in place of the 16,777,216 of the full matrix, or 0.78 percent. The optimizer keeps state for those weights only. The share is for this one layer; the whole model's share depends on which layers get an adapter. [src:lora-paper]
```

## Trace

```quarry-trace
caption: Match adaptation technique to root failure mode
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
  text: No weights change, so a test costs minutes rather than a training run. A task that needs current or access-controlled facts may use retrieval from the start. [src:aws-customize] [src:aws-rag-vs-ft] [src:foundry-rag]
- cells:
  - RAG
  - Private, dynamic, cited facts
  - Index refresh + per-user ACLs
  - Index + retrieval latency
  text: Re-indexing updated documents changes available context without retraining model weights. [src:bedrock-sync] [src:aws-customize]
- cells:
  - Fine-tuning (SFT or DPO)
  - Style, format, and adapting a smaller model to meet task-quality targets
  - Frozen at train snapshot
  - Data curation + retraining
  text: It can be combined with RAG when a task needs both a set style and external facts. [src:openai-accuracy]
```

## The trap

Fine-tuning a model on messy, unverified logs or trying to memorize volatile catalog prices into weights. Wrong training pairs can lower accuracy on the task you train for, and baked-in facts go stale when a price or policy changes. [src:robustft] [src:aws-rag-vs-ft] [src:foundry-rag]

## Quick checks

```quarry-quick
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/qc-volatile-prices
  q: Your product catalog updates inventory and prices every ten minutes. Should you store catalog facts in fine-tuned weights or a RAG/tool lookup?
  a: A RAG index or live tool lookup.
  why: Trained weights hold the prices of the training day. A live lookup reads the current record, and an index can keep up if it is refreshed as often as the catalog changes.
  cite: foundry-rag
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/qc-lora-why
  q: How does LoRA change the number of trained parameters and the optimizer state compared with full supervised fine-tuning?
  a: It freezes the base weights and trains only the low-rank `A` and `B` matrices of each adapted layer, so fewer parameters are trained and the optimizer keeps state only for those.
  why: The count is `r * (d_in + d_out)` instead of `d_in * d_out`. At rank 16 on a 4096 x 4096 layer that is 131,072 instead of 16,777,216.
  cite: lora-paper
- id: ai-engineering/evaluation-and-adaptation/prompting-rag-and-fine-tuning/qc-distillation
  q: Your 3,000-token few-shot prompt works accurately on a large expensive model, but latency and spend are too high at scale. When does SFT help?
  a: When a smaller model, trained on checked outputs of the working pipeline, meets the golden eval targets with a shorter prompt.
  why: The saving is not certain. Training, hosting, and later upgrades cost money too, so measure quality, latency, and cost against the setup you have.
  cite: foundry-training
```
