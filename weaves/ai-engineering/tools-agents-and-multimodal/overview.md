---
id: "4286df47-b4fc-5339-aa22-74f08866506e"
slug: overview
title: Tools, agents, and multimodal AI
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/tools-agents-and-multimodal
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - function-schemas-and-tool-calling
  - react-loops-state-and-approvals
  - multimodal-models-and-rag
---

# Tools, agents, and multimodal AI

## The story

Connect foundation models to live systems and non-text inputs: declare strict tool schemas with allowlisted dispatch, orchestrate bounded ReAct agent loops with human approval gates, and parse images, tables, and audio into multimodal retrieval pipelines.

## Vocabulary

```quarry-vocab
- id: tool-calling
  term: tool calling (function calling)
  plain: An API contract where a model outputs a structured request naming a declared function and JSON arguments, which application code validates and executes.
- id: react-loop
  term: ReAct loop
  plain: An iterative Reason-and-Act agent pattern where a model plans the next step, invokes a tool, reads the tool observation, and repeats until done or bounded.
- id: human-in-the-loop
  term: human-in-the-loop approval
  plain: A control gate that pauses an agent before irreversible or high-impact actions (such as payments, deletions, or external emails) until a person approves.
- id: idempotency-key
  term: idempotency key
  plain: A unique request identifier attached to a tool call so a receiving system that tracks and deduplicates keys can recognize timeout retries and avoid repeating the side effect.
- id: vision-language-model
  term: vision-language model (VLM)
  plain: A multimodal foundation model that encodes image patches alongside text tokens into a shared representation for visual reasoning and extraction.
- id: layout-aware-ocr
  term: layout-aware OCR
  plain: Document parsing that detects columns, headings, tables, and figure regions before extracting text, designed to preserve multi-column reading order and table structure depending on the document and parser.
```
