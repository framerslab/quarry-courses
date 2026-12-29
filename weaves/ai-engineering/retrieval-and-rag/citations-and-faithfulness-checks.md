---
id: f682b2d7-a318-5886-994d-83b4e5217906
slug: citations-and-faithfulness-checks
title: Citations and groundedness checks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks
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
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd Ed. Draft)'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: anthropic-pe
    publisher: Anthropic
    title: 'Anthropic Documentation: Prompt Engineering Overview'
    url: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
    accessed: "2026-12-09"
    license: All rights reserved
  - id: fsdl-llm
    publisher: Full Stack Deep Learning
    title: 'Full Stack Deep Learning: LLM Bootcamp'
    url: https://fullstackdeeplearning.com/llm-bootcamp/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: berkeley-agents
    publisher: University of California, Berkeley
    title: 'UC Berkeley: Large Language Model Agents MOOC'
    url: https://llmagents-learning.org/f24
    accessed: "2026-12-09"
    license: All rights reserved
---

# Citations and groundedness checks

## In plain words

**Citation grounding** binds every factual claim in a RAG answer back to specific retrieved chunk identifiers so users and automated verifiers can check the evidence directly. **Faithfulness** measures whether every statement stays within the retrieved passages, while an explicit **abstention** rule instructs the model to report insufficient evidence rather than guessing when retrieved passages do not answer the question. [src:huyen-ai-eng] [src:jurafsky-slp3]

Inline citation IDs point directly to the chunk identifiers injected during context assembly so every factual sentence can be audited against its retrieved source. Requiring structured claim-and-citation pairs in a JSON Schema lets application code flag missing or unknown source IDs before rendering, while a separate faithfulness check tests whether the cited text supports each claim. Rather than asking a model to reproduce long URLs from memory (which can hallucinate broken links), assign short numeric or slug IDs (`c1`, `c2`) in the prompt and resolve them to canonical URLs on the server. [src:huyen-ai-eng] [src:anthropic-pe]

Evaluating RAG separates two failure modes: **context relevance** (did retrieval fetch the right passages?) and **answer faithfulness** (did the generator stay loyal to those passages?). Automated post-generation checks verify both citation-ID existence in code and semantic entailment against the cited chunk before rendering. [src:fsdl-llm] [src:berkeley-agents]

## Picture

```quarry-visual
caption: A supported draft claim receives a chunk ID, while an unsupported draft claim leads to abstention or revision. [src:huyen-ai-eng]
alt: 'Top-down flowchart: Draft claim leads to decision Supported by chunk?; yes branches to Attach chunk ID, and no branches to Abstain or revise.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        C[Draft claim] --> G{Supported by chunk?}
        G -->|yes| Cit[Attach chunk ID]
        G -->|no| Abs[Abstain or revise]
    title: Claim-level grounding decision
  alt: 'Top-down flowchart: Draft claim leads to decision Supported by chunk?; yes branches to Attach chunk ID, and no branches to Abstain or revise.'
```

![Top-down flowchart: Draft claim leads to decision Supported by chunk?; yes branches to Attach chunk ID, and no branches to Abstain or revise.](./assets/diagrams/citations-and-faithfulness-checks-picture-1.svg)

## Why it works

An abstention message explicitly signals when retrieved passages do not answer the query, whereas an ungrounded reply emits unsupported text indistinguishable in formatting from cited facts. [src:huyen-ai-eng] Separating retrieval relevance from generator faithfulness directs debugging to the right subsystem: inspecting chunking and search when evidence is absent, or tightening prompts and grounding checks when evidence was retrieved yet ignored. [src:fsdl-llm]

## The rule

Map short prompt-assigned chunk IDs to canonical links on the server, instruct explicit abstention when context lacks evidence, and verify in code that every cited ID exists in the retrieved set before display. [src:huyen-ai-eng] [src:anthropic-pe]

## How to do it

1. Label each retrieved chunk with a short deterministic ID (`c1`, `c2`, `c3`) and store its URL and quote span in server memory. [src:anthropic-pe]
2. Require the generator to output structured `{claim, citations}` items or inline `[c1]` markers and return an explicit `insufficient_evidence` status when the context does not answer the question. [src:anthropic-pe]
3. Run a deterministic post-check rejecting any response that cites an unknown chunk ID or omits citations on factual claims. [src:huyen-ai-eng]
4. Pair deterministic ID verification with a faithfulness check confirming each cited chunk actually entails its paired claim. [src:fsdl-llm]
5. Render verified citations as clickable chips showing the exact source snippet so readers can inspect the evidence in one click. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/verify-citation-ids
  title: Verify every generated claim cites only retrieved chunk IDs
  code: |-
    retrieved_ids = {"c4", "c1", "c2"}
    claims = [
        {"text": "Refunds take 5 business days.", "cites": ["c4"]},
        {"text": "Weekend shipping is free.", "cites": ["c9"]},
        {"text": "Support replies by email.", "cites": []},
    ]

    for i, item in enumerate(claims, 1):
        cites = item["cites"]
        if not cites:
            print(f"Claim {i}: invalid missing_citation")
        elif not set(cites).issubset(retrieved_ids):
            bad = sorted(set(cites) - retrieved_ids)
            print(f"Claim {i}: invalid unknown_id ({bad})")
        else:
            print(f"Claim {i}: valid ({cites})")
  stdin: ""
  output: |
    Claim 1: valid (['c4'])
    Claim 2: invalid unknown_id (['c9'])
    Claim 3: invalid missing_citation
  text: 'This deterministic check verifies citation presence and ID membership, flagging missing citations (`Claim 3`) and unknown chunk IDs (`c9`). It does not test semantic entailment: a claim citing a retrieved chunk that does not support it still passes this step and needs a separate faithfulness check. [src:huyen-ai-eng]'
```

## Trace

```quarry-trace
caption: Diagnose RAG failures by separating retrieval from faithfulness [src:fsdl-llm]
columns:
- Context retrieved?
- Answer faithful?
- Root cause
- Correct fix
rows:
- cells:
  - "No"
  - Abstains
  - Possible retrieval recall miss if relevant evidence exists in the corpus
  - Audit corpus coverage, chunking, or hybrid search
  text: The generator abstained when evidence was absent; verify corpus coverage and inspect retrieval recall. [src:fsdl-llm]
- cells:
  - "No"
  - Invents an answer
  - Missing or ignored abstention rule
  - Add relevance floor and abstention checks
  text: An invented answer alone does not show whether the prompt lacked an abstention rule or the model ignored it; tighten both retrieval cutoffs and grounding checks. [src:huyen-ai-eng]
- cells:
  - "Yes"
  - Contradicts chunk
  - Unfaithful generation
  - Require quote extraction and checks
  text: Evidence was present; constrain generation and add citation verification. [src:anthropic-pe]
```

## The trap

Treating the presence of a `[c1]` bracket as proof of truth: a model can attach a real chunk ID to a claim that the chunk never mentions (citation misattribution). Pair deterministic ID checks with semantic entailment or quote-matching checks on sensitive answers. [src:huyen-ai-eng] [src:berkeley-agents]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/qc-short-ids
  q: Why should prompts pass short chunk IDs like `c1` and resolve URLs on the server instead of asking the model to print full URLs?
  a: Models frequently alter or hallucinate long URL paths, whereas short IDs are trivial to validate against the retrieved map on the server.
  why: Server-side lookup maps each validated short ID to the URL stored for that retrieved chunk instead of relying on model-generated URL text.
  cite: huyen-ai-eng
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/qc-misattribution
  q: Your code confirms every `[c1]` tag belongs to the retrieved chunk set, yet users report wrong numbers. What check is missing?
  a: A semantic faithfulness (entailment) check confirming that chunk `c1` actually supports the claim attached to it.
  why: ID validation proves a chunk existed in the prompt, not that the chunk entails the generated statement.
  cite: berkeley-agents
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/qc-triage-split
  q: A RAG answer is wrong, and inspecting the trace shows the true answer paragraph was never retrieved. Should you tune the system prompt or the retrieval pipeline first?
  a: Fix the retrieval pipeline (chunking, hybrid search, or reranking) first.
  why: Prompt edits cannot supply missing evidence; the generator can only stay faithful to facts placed in its context.
  cite: fsdl-llm
```
