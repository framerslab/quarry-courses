---
id: c248aa8b-eac9-56c3-af34-d055d7213cbc
slug: how-llms-tokenize-and-generate
title: Tokenization, context, and sampling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate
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
---

# Tokenization, context, and sampling

## In plain words

An **autoregressive language model** generates text one subword **token** at a time by predicting a probability distribution over its vocabulary from all prior tokens in its **context window**. Understanding how text maps to tokens and how decoding controls select each next token governs latency, billing, truncation bugs, and output repeatability. [src:jurafsky-slp3] [src:huyen-ai-eng]

Before attention runs, a tokenizer using **Byte-Pair Encoding (BPE)** turns raw strings into integer token IDs. Byte-level BPE starts from a base vocabulary covering all 256 raw UTF-8 byte values of Unicode text, so any character sequence encodes as merged or single-byte tokens without unknown-word gaps. Common English words often occupy one token, whereas non-English scripts, whitespace-heavy JSON, and long numbers split into several tokens per word. [src:raschka-llm] [src:jurafsky-slp3]

At each decoding step the transformer outputs raw scores called **logits** across the vocabulary and turns them into probabilities via softmax. Dividing logits by **temperature** reshapes that curve: `T = 0` selects a highest-scoring token greedily, low nonzero `T` concentrates mass on top tokens for more repeatable extraction while still allowing sampling, and higher `T` spreads probability across alternatives. **Top-p (nucleus) sampling** trims the low-probability tail, and inspecting **logprobs** reveals model confidence on classification labels. Passing a random seed initializes the sampler's pseudorandom number generator to a fixed state for a request, though floating-point batching can still shift tie breaks across runs. [src:huyen-ai-eng] [src:stanford-cs224n]

## Picture

```quarry-visual
caption: Raising temperature flattens next-token probability across candidate cities for the same fixed logits. [src:huyen-ai-eng]
alt: Illustrative grouped bar chart comparing softmax next-token probabilities computed from fixed logits for four candidate tokens (Paris, Lyon, Nice, Rome) at T=0.2 versus T=1.2. At T=0.2, Paris takes 88 percent while Lyon, Nice, and Rome take 7, 3, and 2 percent. At T=1.2, taking the sixth root of each probability and renormalizing spreads mass to 36.3, 23.8, 20.7, and 19.3 percent. [src:huyen-ai-eng]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Temperature reshapes token odds
      data:
        values:
        - token: Paris
          prob: 88
          temp: T=0.2
        - token: Lyon
          prob: 7
          temp: T=0.2
        - token: Nice
          prob: 3
          temp: T=0.2
        - token: Rome
          prob: 2
          temp: T=0.2
        - token: Paris
          prob: 36.3
          temp: T=1.2
        - token: Lyon
          prob: 23.8
          temp: T=1.2
        - token: Nice
          prob: 20.7
          temp: T=1.2
        - token: Rome
          prob: 19.3
          temp: T=1.2
      mark: bar
      encoding:
        x:
          field: token
          type: nominal
          sort: null
          title: Candidate token
        "y":
          field: prob
          type: quantitative
          title: Probability (%)
        color:
          field: temp
          type: nominal
        xOffset:
          field: temp
          type: nominal
  alt: Illustrative grouped bar chart comparing softmax next-token probabilities computed from fixed logits for four candidate tokens (Paris, Lyon, Nice, Rome) at T=0.2 versus T=1.2. At T=0.2, Paris takes 88 percent while Lyon, Nice, and Rome take 7, 3, and 2 percent. At T=1.2, taking the sixth root of each probability and renormalizing spreads mass to 36.3, 23.8, 20.7, and 19.3 percent. [src:huyen-ai-eng]
```

![Illustrative grouped bar chart comparing softmax next-token probabilities computed from fixed logits for four candidate tokens (Paris, Lyon, Nice, Rome) at T=0.2 versus T=1.2. At T=0.2, Paris takes 88 percent while Lyon, Nice, and Rome take 7, 3, and 2 percent. At T=1.2, taking the sixth root of each probability and renormalizing spreads mass to 36.3, 23.8, 20.7, and 19.3 percent.](./assets/diagrams/how-llms-tokenize-and-generate-picture-1.svg)

## Why it works

Every inference call pays for both input tokens (prefill) and generated tokens (decode), and exceeding the context window either errors out or silently drops earlier instructions. [src:huyen-ai-eng] Knowing that models operate on BPE subwords rather than characters also explains why character-counting tasks fail unless delegated to code, and why tuning temperature without pinning `max_tokens` leads to runaway costs or inconsistent classifications. [src:raschka-llm] [src:stanford-cs224n]

## The rule

Budget `input_tokens + max_output_tokens <= context_window` using the model's real tokenizer, use low temperature (`0` to `0.2`) for factual extraction and classification, and adjust either temperature or top-p rather than both aggressively at once. [src:huyen-ai-eng] [src:jurafsky-slp3]

## How to do it

1. Count tokens for system instructions, retrieved context, and user input with the target model's tokenizer rather than guessing by word count. [src:huyen-ai-eng]
2. Set an explicit `max_output_tokens` ceiling inside the remaining context window to cap generated token length per call. [src:huyen-ai-eng]
3. Set temperature near `0` for extraction, classification, and tool calls, and raise temperature (`0.7` to `1.0`) only when diverse drafts are wanted. [src:jurafsky-slp3]
4. Record model version, temperature, top-p, and seed in request logs so later runs can replay the same request parameters when investigating regressions, noting that batching can still shift ties. [src:huyen-ai-eng]
5. Inspect token logprobs on short label outputs when you need a calibrated confidence threshold to trigger fallbacks. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/token-budget-and-temperature
  title: Check a context budget and compare temperature softmax
  code: |-
    import math

    context_limit = 8192
    prompt_tokens = 450 + 2400 + 342
    max_output = 1024
    headroom = context_limit - prompt_tokens - max_output
    print("Prompt:", prompt_tokens, "Headroom:", headroom)

    logits = [4.0, 2.5, 1.5, 1.0]
    for temp in (0.5, 1.5):
        scaled = [z / temp for z in logits]
        top = max(scaled)
        exps = [math.exp(s - top) for s in scaled]
        probs = [round(e / sum(exps), 2) for e in exps]
        print(f"T={temp}:", probs)
  stdin: ""
  output: |
    Prompt: 3192 Headroom: 3976
    T=0.5: [0.94, 0.05, 0.01, 0.0]
    T=1.5: [0.59, 0.22, 0.11, 0.08]
  text: Subtracting max(scaled) before exp keeps softmax numerically stable. Lowering temperature to 0.5 concentrates 94 percent of probability onto the highest logit, whereas raising it to 1.5 lifts the trailing three tokens to 41 percent combined. [src:jurafsky-slp3] [src:raschka-llm]
```

## Trace

```quarry-trace
caption: Trace how decoding parameters alter selection on the same logits [src:huyen-ai-eng]
columns:
- Setting
- Top token share
- Tail behavior
- Best fit
rows:
- cells:
  - '`T = 0` (greedy)'
  - Selects a highest-logit token with 100% probability; a deterministic tie-breaking rule is needed when multiple tokens share the maximum
  - All non-selected tokens dropped
  - Extraction and JSON fields
  text: Eliminates sampling across lower-scoring candidates at each decoding step. [src:jurafsky-slp3]
- cells:
  - '`T = 0.2`, `top_p = 1`'
  - Depends on logits (peaked when logits differ; `1/n` if equal)
  - Narrower tail than `T = 1` when logits differ (unchanged uniform distribution if equal)
  - Grounded Q&A and summaries
  text: Dividing unequal logits by 0.2 shifts more probability mass onto higher-scoring tokens while leaving lower-ranked tokens selectable. [src:huyen-ai-eng]
- cells:
  - '`T = 1.0`, `top_p = 0.9`'
  - Depends on logits and retained nucleus mass
  - Keeps smallest prefix summing to >= 90% (discards <= 10%)
  - Brainstorming and variants
  text: Nucleus sampling retains the smallest ranked set of tokens whose cumulative probability reaches at least `p` (0.9), discarding the remaining tail (at most 10%) before renormalizing and sampling. [src:jurafsky-slp3]
```

## The trap

Estimating context usage with a fixed rule like "one word equals one token" fails badly on minified JSON, code, URLs, and non-English scripts where a single word or symbol sequence can expand to three to six tokens. Always count tokens with the target model's tokenizer before truncating or packing context. [src:huyen-ai-eng] [src:raschka-llm]

## Quick checks

```quarry-quick
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/qc-budget-overflow
  q: A model has a 16,384-token context window. Your prompt uses 14,500 tokens and `max_output_tokens` is set to 2,048. By how many tokens does the requested total exceed the window, and how many output tokens fit if the full prompt is kept?
  a: The requested total is 16,548 tokens, exceeding the 16,384-token window by 164 tokens; retaining the full prompt leaves room for at most 1,884 output tokens.
  why: Context windows bound the sum of input and output tokens (`14,500 + 2,048 = 16,548`, which is 164 above `16,384`; `16,384 - 14,500 = 1,884`). API overflow behavior varies by provider, such as returning a validation error or truncating input.
  cite: huyen-ai-eng
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/qc-temperature-direction
  q: You want more repeatable classification labels across repeated API calls. Should you lower temperature toward `0` or raise it toward `1.5`?
  a: Lower temperature toward `0`.
  why: Dividing logits by a smaller temperature widens gaps before softmax, concentrating probability onto the highest-scoring token.
  cite: jurafsky-slp3
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/qc-bpe-bytes
  q: Why does byte-level BPE avoid producing unknown-token placeholders even when given rare emojis or new code identifiers?
  a: Its base vocabulary includes all 256 raw UTF-8 byte values, so any character falls back to valid byte tokens.
  why: Because every Unicode string encodes cleanly to UTF-8 bytes, byte-level BPE can represent arbitrary text as merged or single-byte tokens.
  cite: raschka-llm
```
