---
id: d1f67345-9569-5073-b074-ef3859e04c0d
slug: react-loops-state-and-approvals
title: Agent loops, state, and approvals
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: berkeley-agents
    publisher: University of California, Berkeley
    title: 'UC Berkeley: Large Language Model Agents MOOC'
    url: https://llmagents-learning.org/f24
    accessed: "2026-12-09"
    license: All rights reserved
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: owasp-llm
    publisher: OWASP Foundation
    title: OWASP Top 10 for Large Language Model Applications
    url: https://genai.owasp.org/llm-top-10/
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
---

# Agent loops, state, and approvals

## In plain words

An **AI agent** pairs a foundation model with a runtime control loop (commonly the **ReAct**, or Reason-Act-Observe, pattern) so the system can plan multi-step work, invoke tools, inspect observations, and decide whether another step is needed. Production agent runtimes enforce hard step, token, and wall-clock time bounds, detect repeated failing or identical empty-result calls to exit with a deterministic fallback, and require **human-in-the-loop approval** before executing state-changing actions. [src:berkeley-agents] [src:huyen-ai-eng]

An agent control loop wraps repeated tool-calling turns inside a stateful runtime that tracks observations, enforces step limits, and pauses before state-mutating actions. Short-term working state holds the current scratchpad and tool results, while long-term memory persists structured facts or summaries in an external database across sessions. Every loop turn appends prior tool outputs into the conversation history, so long traces quickly grow toward the model's context window unless summarized or pruned. [src:huyen-ai-eng] [src:berkeley-agents]

Not every task needs an autonomous loop: when the workflow steps are known up front, a fixed pipeline (a deterministic chain or router) executes a fixed sequence of calls with bounded prompt turns instead of looping dynamically. Reserve open-ended agent loops for tasks where the sequence of tool calls genuinely depends on intermediate observations, and gate irreversible writes behind explicit user confirmation. [src:owasp-llm] [src:huyen-ai-eng]

## Picture

```quarry-visual
caption: Each turn checks step, token, and time budgets and blocks repeats of previously failed or empty calls with a deterministic fallback before pausing write tools for human approval or executing read tools. [src:berkeley-agents]
alt: State diagram starting at Plan, transitioning via next tool call to CheckBudget; over step, token, or time cap goes to Fallback and exits; within budget goes to CheckRepeat, where a repeated failed or empty call goes to Fallback and exits, a new write tool goes to Approve (approved to Act or rejected to exit), and a new read tool goes directly to Act; Act transitions via tool result (recording failed or empty results) to Observe, which loops back to Plan for more steps or exits when done.
drawing:
  kind: mermaid
  params:
    source: |-
      stateDiagram-v2
        [*] --> Plan
        Plan --> CheckBudget : next tool call
        CheckBudget --> Fallback : over step/token/time cap
        CheckBudget --> CheckRepeat : within budget
        CheckRepeat --> Fallback : repeated failed/empty call
        CheckRepeat --> Approve : new call, write tool
        CheckRepeat --> Act : new call, read tool
        Approve --> Act : approved
        Approve --> [*] : rejected
        Act --> Observe : tool result (record if failed/empty)
        Observe --> Plan : more steps
        Observe --> [*] : done
        Fallback --> [*] : deterministic fallback
    title: Bounded ReAct agent state machine
  alt: State diagram starting at Plan, transitioning via next tool call to CheckBudget; over step, token, or time cap goes to Fallback and exits; within budget goes to CheckRepeat, where a repeated failed or empty call goes to Fallback and exits, a new write tool goes to Approve (approved to Act or rejected to exit), and a new read tool goes directly to Act; Act transitions via tool result (recording failed or empty results) to Observe, which loops back to Plan for more steps or exits when done.
```

![State diagram starting at Plan, transitioning via next tool call to CheckBudget; over step, token, or time cap goes to Fallback and exits; within budget goes to CheckRepeat, where a repeated failed or empty call goes to Fallback and exits, a new write tool goes to Approve (approved to Act or rejected to exit), and a new read tool goes directly to Act; Act transitions via tool result (recording failed or empty results) to Observe, which loops back to Plan for more steps or exits when done.](./assets/diagrams/react-loops-state-and-approvals-picture-1.svg)

## Why it works

Without explicit stopping criteria, an agent that hits a repeating tool error can burn through tens of thousands of tokens in a tight loop while accomplishing nothing. [src:huyen-ai-eng] Pausing for human approval before external writes, refunds, or deletions places an explicit operator check in front of state-changing actions so model errors or indirect prompt injections do not execute them autonomously. [src:owasp-llm] [src:berkeley-agents]

## The rule

Use a deterministic workflow whenever steps are fixed; when an agent loop is needed, enforce hard caps on `max_steps`, total tokens, and wall-clock time, detect repeated identical failing or empty-result calls to exit with a deterministic fallback, and require explicit human approval before executing write actions. [src:huyen-ai-eng] [src:owasp-llm]

## How to do it

1. Classify every declared tool as `read` (auto-executed within budget) or `write` (paused for explicit human confirmation before execution). [src:owasp-llm]
2. Configure hard loop limits (`max_steps`, `max_total_tokens`, and `timeout_seconds`) outside the model prompt inside application code. [src:huyen-ai-eng]
3. Track failed (`ok: False`) or empty `(tool, args)` calls across the run and break early with a deterministic fallback or escalate to the user before executing any repeat of a previously failed or empty call. [src:berkeley-agents]
4. Serialize loop state (`step`, `tokens_used`, `seen_calls`, `pending_approval`) when pausing so the runtime can reload the saved checkpoint, verify an explicit approval decision, execute the approved write action, and continue remaining steps within the same budget. [src:berkeley-agents]
5. Compact older verbose tool outputs into short structured summaries once working memory crosses a token threshold. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/bounded-react-controller
  title: Simulate a bounded controller pausing for an external approval gate (deny vs. approve)
  code: |-
    import json

    WRITE_TOOLS = {"issue_refund", "send_email"}
    plan = [
        ("lookup_order", {"id": "ORD-104"}, 1200, 1200, {"ok": True, "status": "delivered"}),
        ("check_policy", {"id": "ORD-104"}, 1500, 1500, {"ok": True, "eligible": True}),
        ("issue_refund", {"id": "ORD-104"}, 900, 800, {"ok": True, "refunded": True}),
        ("check_refund_status", {"id": "ORD-104"}, 600, 400, {"ok": True, "refund_status": "posted"}),
    ]
    max_steps, max_tokens, timeout_ms = 4, 6000, 10000

    def is_failed_or_empty(result) -> bool:
        return not result or (isinstance(result, dict) and result.get("ok") is False)

    def is_valid_approval(decision, pending) -> bool:
        return (
            isinstance(decision, dict)
            and decision.get("approved") is True
            and bool(decision.get("reviewer"))
            and decision.get("tool") == pending["tool"]
            and decision.get("args") == pending["args"]
        )

    def run_controller(plan, checkpoint=None, approval_gate=None):
        if checkpoint is not None:
            saved = json.loads(checkpoint)
            pending = saved["pending_approval"]
            decision = approval_gate(pending) if callable(approval_gate) else None
            if not is_valid_approval(decision, pending):
                reviewer = decision.get("reviewer", "none") if isinstance(decision, dict) else "none"
                print(f"step {saved['step']}: write_blocked ({pending['tool']}, reviewer={reviewer})")
                return None
            start_idx = saved["next_idx"]
            tokens, elapsed_ms = saved["tokens_used"], saved["elapsed_ms"]
            seen_calls = list(saved["seen_calls"])
            failed_or_empty_calls = {tuple(item) for item in saved["failed_or_empty_calls"]}
            approved_call = (pending["tool"], json.dumps(pending["args"], sort_keys=True))
            approved_by = decision["reviewer"]
        else:
            start_idx, tokens, elapsed_ms = 0, 0, 0
            seen_calls, failed_or_empty_calls, approved_call, approved_by = [], set(), None, None

        for idx in range(start_idx, len(plan)):
            step = idx + 1
            tool, args, cost, dt_ms, result = plan[idx]
            if step > max_steps or tokens + cost > max_tokens or elapsed_ms + dt_ms > timeout_ms:
                print(f"step {step}: fallback_stopped_by_budget")
                return None
            call_key = (tool, json.dumps(args, sort_keys=True))
            if call_key in failed_or_empty_calls:
                print(f"step {step}: fallback_duplicate_failed_call ({tool})")
                return None
            if tool in WRITE_TOOLS and call_key != approved_call:
                saved_json = json.dumps({
                    "next_idx": idx,
                    "step": step,
                    "pending_approval": {"tool": tool, "args": args},
                    "seen_calls": seen_calls,
                    "failed_or_empty_calls": [list(k) for k in sorted(failed_or_empty_calls)],
                    "tokens_used": tokens,
                    "elapsed_ms": elapsed_ms,
                })
                print(f"step {step}: paused_for_approval {saved_json}")
                return saved_json
            was_approved = call_key == approved_call
            tag = f" [approved by {approved_by}]" if was_approved else ""
            approved_call, approved_by = None, None
            tokens += cost
            elapsed_ms += dt_ms
            seen_calls.append({"tool": tool, "args": args})
            if is_failed_or_empty(result):
                failed_or_empty_calls.add(call_key)
            print(f"step {step}: {tool}{tag} -> {result} (tokens={tokens}, elapsed_ms={elapsed_ms})")
        return None

    def operator_decision_table(decisions):
        return lambda pending: decisions.get((pending["tool"], pending["args"].get("id")))

    checkpoint = run_controller(plan)
    if checkpoint is not None:
        deny_gate = operator_decision_table({
            ("issue_refund", "ORD-104"): {"approved": False, "reviewer": "ops-oncall", "tool": "issue_refund", "args": {"id": "ORD-104"}},
        })
        run_controller(plan, checkpoint=checkpoint, approval_gate=deny_gate)
        approve_gate = operator_decision_table({
            ("issue_refund", "ORD-104"): {"approved": True, "reviewer": "ops-oncall", "tool": "issue_refund", "args": {"id": "ORD-104"}},
        })
        run_controller(plan, checkpoint=checkpoint, approval_gate=approve_gate)
  stdin: ""
  output: |
    step 1: lookup_order -> {'ok': True, 'status': 'delivered'} (tokens=1200, elapsed_ms=1200)
    step 2: check_policy -> {'ok': True, 'eligible': True} (tokens=2700, elapsed_ms=2700)
    step 3: paused_for_approval {"next_idx": 2, "step": 3, "pending_approval": {"tool": "issue_refund", "args": {"id": "ORD-104"}}, "seen_calls": [{"tool": "lookup_order", "args": {"id": "ORD-104"}}, {"tool": "check_policy", "args": {"id": "ORD-104"}}], "failed_or_empty_calls": [], "tokens_used": 2700, "elapsed_ms": 2700}
    step 3: write_blocked (issue_refund, reviewer=ops-oncall)
    step 3: issue_refund [approved by ops-oncall] -> {'ok': True, 'refunded': True} (tokens=3600, elapsed_ms=3500)
    step 4: check_refund_status -> {'ok': True, 'refund_status': 'posted'} (tokens=4200, elapsed_ms=3900)
  text: 'This simulated controller runs a fixed four-step plan with preset turn token costs and millisecond durations (a live runtime reads actual API token usage and monotonic wall-clock time). It enforces step, simulated token, and simulated elapsed-time limits, tracks a `failed_or_empty_calls` set across the run (persisted in checkpoints) so it stops with a deterministic fallback before repeating any previously failed (`ok: False`) or empty `(tool, args)` call even if another call occurred in between, and pauses before the write tool `issue_refund` without charging that step''s 900 tokens or 800 ms yet (saving `tokens_used: 2700` and `elapsed_ms: 2700` in the checkpoint). Because the controller never self-approves writes, resuming requires an injected `approval_gate` callback that returns an explicit operator decision with `approved: True`, a truthy `reviewer` value, and `tool` and `args` matching the pending request. Since this self-contained example reads no live stdin, the test harness at the bottom replays the saved checkpoint against two stubbed external operator decision tables: first a denial (`approved: False`) that blocks the write, and then an explicit matching operator approval (`approved: True`) that executes `issue_refund` (charging +900 tokens and +800 ms) and continues to `check_refund_status` under the same budget; in production, that decision arrives from an out-of-band human approval UI or webhook. [src:owasp-llm] [src:berkeley-agents]'
```

## Trace

```quarry-trace
caption: 'Trace simulated agent controller state (budget: 4 steps, 6,000 tokens, 10,000 ms) [src:berkeley-agents]'
columns:
- Step
- Tool
- Category
- Controller action
rows:
- cells:
  - "1"
  - '`lookup_order`'
  - Read
  - Execute (+1,200 tokens, +1,200 ms; running total 1,200 / 6,000 tokens, 1,200 / 10,000 ms) [src:berkeley-agents]
  text: 'Simulated read-only lookup runs automatically and returns `{''ok'': True, ''status'': ''delivered''}` within budget. [src:berkeley-agents]'
- cells:
  - "2"
  - '`check_policy`'
  - Read
  - Execute (+1,500 tokens, +1,500 ms; running total 2,700 / 6,000 tokens, 2,700 / 10,000 ms) [src:berkeley-agents]
  text: 'Simulated policy check adds 1,500 tokens and 1,500 ms, returning `{''ok'': True, ''eligible'': True}` while staying under the 6,000-token and 10,000-ms caps. [src:berkeley-agents]'
- cells:
  - "3"
  - '`issue_refund`'
  - Write
  - Pause and checkpoint at 2,700 / 6,000 tokens, 2,700 / 10,000 ms; charge +900 tokens, +800 ms on approved execution (3,600 / 6,000 tokens, 3,500 / 10,000 ms) [src:owasp-llm]
  text: State-mutating action cannot fire autonomously; runtime saves `seen_calls`, `pending_approval`, and the 2,700-token and 2,700-ms running totals until an operator approves, then charges the step's 900 tokens and 800 ms upon execution. [src:owasp-llm]
```

## The trap

Relying solely on a system prompt instruction telling the model to stop after 3 steps and ask before refunding instead of enforcing limits in code. Prompts express instructions the model can ignore; placing step caps, token budgets, and write-approval gates in runtime controller code checks every tool call outside the model. [src:owasp-llm] [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/qc-workflow-vs-agent
  q: 'Your support pipeline always executes the same three steps: classify ticket, fetch account tier, draft reply. Should you build a fixed workflow or an open-ended agent loop?'
  a: A fixed deterministic workflow.
  why: A fixed workflow executes the exact three steps in coded order without extra planning turns or dynamic tool selection when the control flow does not vary.
  cite: huyen-ai-eng
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/qc-code-vs-prompt-cap
  q: Where must `max_steps` and human-approval checks be enforced for an agent?
  a: In deterministic application code inside the agent runtime controller, not only in the system prompt.
  why: Models can ignore or lose track of prompt instructions across long loops or adversarial inputs, whereas runtime controller code checks every step and tool call before execution.
  cite: owasp-llm
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/qc-loop-stuck
  q: An agent calls `search_docs(query="refund")` three times in a row and gets empty results each time. What runtime guard stops this waste?
  a: Duplicate-call detection combined with a low `max_steps` cap that breaks the loop and returns a deterministic fallback or escalates to the user.
  why: Detecting repeated identical tool calls halts further token spend when repeated empty observations make no progress.
  cite: berkeley-agents
```
