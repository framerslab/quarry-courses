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
  - id: openai-citations
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Citation formatting'
    url: https://developers.openai.com/api/docs/guides/citation-formatting
    accessed: "2026-12-24"
    license: All rights reserved
  - id: alce-paper
    publisher: arXiv
    title: 'Gao et al.: Enabling Large Language Models to Generate Text with Citations'
    url: https://arxiv.org/pdf/2305.14627
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
    section: Citation quality
  - id: ragas-faithfulness
    publisher: Ragas
    title: 'Ragas documentation: Faithfulness'
    url: https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: anthropic-hallucinations
    publisher: Anthropic
    title: 'Claude Platform Docs: Reduce hallucinations'
    url: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
    accessed: "2026-12-24"
    license: All rights reserved
  - id: instructor-citations
    publisher: Instructor
    title: 'Instructor documentation: Citation validation'
    url: https://python.useinstructor.com/examples/exact_citations/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-check-grounding
    publisher: Google Cloud
    title: 'Agent Search documentation: Check grounding with RAG'
    url: https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: citation-url-paper
    publisher: arXiv
    title: 'Rao, Wong & Callison-Burch: Detecting and Correcting Reference Hallucinations in Commercial LLMs and Deep Research Agents'
    url: https://arxiv.org/pdf/2604.03173
    accessed: "2026-12-24"
    license: CC0 1.0
  - id: citation-audit-paper
    publisher: arXiv
    title: 'Liu, Zhang & Liang: Evaluating Verifiability in Generative Search Engines'
    url: https://arxiv.org/pdf/2304.09848
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: trulens-triad
    publisher: TruLens
    title: 'TruLens documentation: RAG triad'
    url: https://www.trulens.org/getting_started/core_concepts/rag_triad/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-rag-evaluation
    publisher: Microsoft
    title: 'Azure Architecture Center: Develop a RAG solution, large language model end-to-end evaluation phase'
    url: https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-web-search
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Web search'
    url: https://developers.openai.com/api/docs/guides/tools-web-search
    accessed: "2026-12-24"
    license: All rights reserved
    section: Output and citations
---

# Citations and groundedness checks

## In plain words

**Citation grounding** ties each factual claim in a RAG answer to the identifiers of chunks in its prompt, so users and automated checks can look at the evidence. [src:alce-paper] [src:openai-citations] **Faithfulness** measures whether every statement stays within the retrieved passages, [src:ragas-faithfulness] while an explicit **abstention** rule instructs the model to report insufficient evidence rather than guessing when retrieved passages do not answer the question. [src:anthropic-hallucinations]

Structured claim-and-citation pairs let application code flag a missing citation, or an ID that was not in the prompt, before the answer is shown, [src:instructor-citations] [src:openai-citations] while a separate faithfulness check tests whether the cited text supports each claim. [src:google-check-grounding] A model that writes out long URLs can produce broken links, [src:citation-url-paper] so the prompt gives each chunk a short ID instead.

Evaluating RAG separates two failure modes: **context relevance** (did retrieval fetch the right passages?) and **answer faithfulness** (did the generator stay loyal to those passages?). [src:trulens-triad] [src:azure-rag-evaluation]

## Picture

```quarry-visual
caption: A supported draft claim receives a chunk ID, while an unsupported draft claim leads to abstention or revision.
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

An abstention message explicitly signals when retrieved passages do not answer the query, whereas an ungrounded reply can read as fluent and informative while no source supports it. [src:anthropic-hallucinations] [src:citation-audit-paper] Separating retrieval relevance from generator faithfulness directs debugging to the right subsystem: inspecting chunking and search when evidence is absent, or tightening prompts and grounding checks when evidence was retrieved yet ignored. [src:azure-rag-evaluation]

## The rule

Map short chunk IDs to canonical links on the server. [src:openai-citations] Instruct the model to abstain when the context lacks evidence. [src:anthropic-hallucinations] Verify in code that every cited ID was in the final prompt, and check separately that the chunk supports the claim. [src:openai-citations] [src:alce-paper]

## How to do it

1. Label each chunk that goes into the prompt with a short ID (`c1`, `c2`, `c3`), and store its URL and text on the server under that ID. [src:openai-citations]
2. Require structured `{claim, citations}` items from the generator, [src:instructor-citations] [src:openai-citations] and an explicit `insufficient_evidence` status when the context does not answer the question. [src:anthropic-hallucinations]
3. Run a deterministic check that rejects a response when a claim has no citation or cites an ID that was not in the final prompt. A chunk that was retrieved and then skipped during packing does not count. [src:openai-citations] [src:instructor-citations]
4. Add a faithfulness check that tests whether each cited chunk entails its claim. [src:alce-paper]
5. Render checked citations as links that show the source snippet, so readers can inspect the evidence. [src:openai-web-search] [src:openai-citations]

## Worked example

```quarry-example
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/verify-citation-ids
  title: Verify that every generated claim cites only chunk IDs from the prompt
  code: |-
    prompt_ids = {"c4", "c1", "c2"}
    claims = [
        {"claim": "Refunds take 5 business days.", "citations": ["c4"]},
        {"claim": "Weekend shipping is free.", "citations": ["c9"]},
        {"claim": "Support replies by email.", "citations": []},
    ]

    for i, item in enumerate(claims, 1):
        cites = item["citations"]
        if not cites:
            print(f"Claim {i}: invalid missing_citation")
        elif not set(cites).issubset(prompt_ids):
            bad = sorted(set(cites) - prompt_ids)
            print(f"Claim {i}: invalid unknown_id ({bad})")
        else:
            print(f"Claim {i}: valid ({cites})")
  stdin: ""
  output: |
    Claim 1: valid (['c4'])
    Claim 2: invalid unknown_id (['c9'])
    Claim 3: invalid missing_citation
  text: 'The check flags the claim with no citation (`Claim 3`) and the claim that cites `c9`, a chunk that was not in the prompt. It does not test the meaning: a claim that cites `c4` passes even if `c4` says something else, so a separate faithfulness check has to follow.'
```

## Trace

```quarry-trace
caption: Diagnose RAG failures by separating retrieval from faithfulness
columns:
- Evidence in the prompt?
- Answer faithful?
- Root cause
- Correct fix
rows:
- cells:
  - "No"
  - Abstains
  - Retrieval miss, a chunk dropped before the prompt, or no such document
  - Audit corpus coverage, chunking, search, and packing
  text: Abstaining was right for what the generator was given. Changing the instructions alone cannot supply the missing evidence.
- cells:
  - "No"
  - Invents an answer
  - Abstention rule absent, weak, or not followed
  - Add a relevance floor and an abstention branch in code
  text: The logged prompt shows whether a rule was there. A branch in code does not depend on the model following it.
- cells:
  - "Yes"
  - Contradicts chunk
  - Unfaithful generation
  - Tighten the prompt; check entailment
  text: The evidence was in the prompt, so look at the generation step first.
```

## The trap

Treating the presence of a `[c1]` tag as proof of truth: a model can attach a real chunk ID to a claim that the chunk never supports (citation misattribution). [src:citation-audit-paper] Check on sensitive answers that the cited chunk entails the claim. [src:alce-paper] Finding a quoted sentence in the chunk shows only that the words are there; the claim built on them can say the opposite.

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/qc-short-ids
  q: Why should prompts pass short chunk IDs like `c1` and resolve URLs on the server instead of asking the model to print full URLs?
  a: Models can alter or invent long URL paths, whereas a short ID can be checked against the list of chunks that went into the prompt.
  why: The link the reader gets is then the URL stored with the chunk, not text that the model wrote.
  cite: openai-citations
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/qc-misattribution
  q: Your code confirms that every `[c1]` tag names a chunk that was in the prompt, yet users report wrong numbers. What check is missing?
  a: A semantic faithfulness (entailment) check confirming that chunk `c1` actually supports the claim attached to it.
  why: A valid ID shows that the chunk was in the prompt. It does not show that the chunk contains the number.
  cite: citation-audit-paper
- id: ai-engineering/retrieval-and-rag/citations-and-faithfulness-checks/qc-triage-split
  q: A RAG answer is wrong, and inspecting the trace shows the true answer paragraph was never retrieved. Should you tune the system prompt or the retrieval pipeline first?
  a: 'Fix the retrieval pipeline first: corpus coverage, chunking, or search.'
  why: Changing the instructions alone cannot add the missing paragraph to the context.
  cite: azure-rag-evaluation
```
