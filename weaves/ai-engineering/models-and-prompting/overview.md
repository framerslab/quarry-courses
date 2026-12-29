---
id: "6293eef9-10b2-5fd2-ab19-9def2821d55c"
slug: overview
title: Foundation models and prompting
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/models-and-prompting
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - how-llms-tokenize-and-generate
  - system-prompts-and-delimiters
  - few-shot-and-chain-of-thought
  - structured-outputs-and-validation
---

# Foundation models and prompting

## The story

Understand how autoregressive language models split text into subword tokens, attend within a fixed context window, sample next tokens, follow structured system instructions and few-shot examples, and validate model outputs against a JSON Schema with bounded retries.

## Vocabulary

```quarry-vocab
- id: bpe-tokenization
  term: Byte-Pair Encoding (BPE)
  plain: A subword tokenization algorithm that iteratively merges frequent adjacent byte or character pairs into vocabulary tokens so common words stay single tokens while rare strings split cleanly.
- id: context-window
  term: context window
  plain: The maximum total number of input and generated tokens a foundation model can process in one request.
- id: temperature
  term: temperature
  plain: 'A decoding divisor applied to next-token logits before softmax: low values sharpen probability onto top tokens, while high values flatten the distribution for more variety.'
- id: top-p-sampling
  term: top-p (nucleus) sampling
  plain: A decoding filter that keeps only the smallest set of highest-probability tokens whose cumulative probability reaches p before sampling.
- id: few-shot-prompting
  term: few-shot prompting
  plain: Supplying a handful of worked input-output examples inside the prompt to steer format, edge-case handling, and label boundaries without changing model weights.
- id: constrained-decoding
  term: constrained decoding
  plain: Masking invalid next-token logits during generation so every emitted token conforms to a grammar or JSON Schema.
```
