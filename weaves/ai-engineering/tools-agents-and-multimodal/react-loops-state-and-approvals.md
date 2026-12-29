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
  - id: huyen-ai-eng
    publisher: Chip Huyen
    title: Agents (adapted from the Agents section of AI Engineering, 2025)
    url: https://huyenchip.com/2025/01/07/agents.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-llm
    publisher: OWASP Foundation
    title: OWASP Top 10 for LLM Applications, LLM06:2025 Excessive Agency
    url: https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: anthropic-agents
    publisher: Anthropic
    title: Building effective AI agents
    url: https://www.anthropic.com/research/building-effective-agents
    accessed: "2026-12-25"
    license: All rights reserved
  - id: openai-function-calling
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Function calling'
    url: https://developers.openai.com/api/docs/guides/function-calling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-agent-security
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: AI Agent Security Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: azure-function-calling
    publisher: Microsoft
    title: 'Microsoft Foundry documentation: How to use function calling with Microsoft Foundry Models'
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openhands-stuck
    publisher: OpenHands
    title: 'OpenHands Docs: Stuck Detector'
    url: https://docs.openhands.dev/sdk/guides/agent-stuck-detector
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-agent-fallback
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework, Generative AI Lens: GENREL03-BP01 Use logic to manage prompt flows and gracefully recover from failure'
    url: https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/genrel03-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: openai-agents-hitl
    publisher: OpenAI
    title: 'OpenAI Agents SDK documentation: Human-in-the-loop'
    url: https://openai.github.io/openai-agents-python/human_in_the_loop/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: langchain-memory
    publisher: LangChain
    title: 'LangChain documentation: Memory overview'
    url: https://docs.langchain.com/oss/python/concepts/memory
    accessed: "2026-12-24"
    license: All rights reserved
  - id: claude-context-windows
    publisher: Anthropic
    title: 'Claude Platform Docs: Context windows'
    url: https://platform.claude.com/docs/en/build-with-claude/context-windows
    accessed: "2026-12-24"
    license: All rights reserved
  - id: langchain-middleware
    publisher: LangChain
    title: 'LangChain documentation: Prebuilt middleware'
    url: https://docs.langchain.com/oss/python/langchain/middleware/built-in
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-system-prompt
    publisher: OWASP Foundation
    title: OWASP Top 10 for LLM Applications, LLM07:2025 System Prompt Leakage
    url: https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Agent loops, state, and approvals

## In plain words

An **AI agent** pairs a foundation model with a runtime control loop (commonly the **ReAct**, or Reason-Act-Observe, pattern) that lets it plan, call a tool, read the observation, and decide whether another step is needed. [src:huyen-ai-eng] [src:anthropic-agents] Production agent runtimes should enforce hard step, token, and wall-clock time bounds, [src:openai-function-calling] [src:owasp-agent-security] detect repeated failing or identical empty-result calls to exit with a deterministic fallback, [src:openhands-stuck] [src:aws-agent-fallback] and ask for **human-in-the-loop approval** before high-impact actions. [src:owasp-llm] [src:azure-function-calling]

Short-term working state holds the message history and other data of the current session, while long-term memory persists structured facts in a store that later sessions can read. [src:langchain-memory] Each turn adds its tool output to the message history, so a long run can fill the model's context window unless older parts are summarized or pruned. [src:claude-context-windows] [src:langchain-middleware]

Not every task needs an autonomous loop: when the workflow steps are known up front, a fixed pipeline (a deterministic chain or router) runs a set sequence of calls instead of looping. [src:anthropic-agents] Use an agent loop when the path cannot be written down in advance and the model has to choose each step from what it has seen so far. [src:anthropic-agents]

## Picture

```quarry-visual
caption: The budget and repeat checks run before every tool call, and again after a person approves a write, because the wait may have used up the time.
alt: State diagram starting at Plan, which sends the next tool call to CheckBudget. Over the step, token, or time cap it goes to Fallback and exits; within budget it goes to CheckRepeat. There a repeated failed or empty call goes to Fallback, a write without approval goes to Approve, and a read or an approved write goes to Act. Approve returns to CheckBudget when approved and exits when rejected. Act passes the tool result to Observe, which returns to Plan for more steps or exits when done.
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
        CheckRepeat --> Approve : write without approval
        CheckRepeat --> Act : read or approved write
        Approve --> CheckBudget : approved, check again
        Approve --> [*] : rejected
        Act --> Observe : tool result (record if failed/empty)
        Observe --> Plan : more steps
        Observe --> [*] : done
        Fallback --> [*] : deterministic fallback
    title: Bounded ReAct agent state machine
  alt: State diagram starting at Plan, which sends the next tool call to CheckBudget. Over the step, token, or time cap it goes to Fallback and exits; within budget it goes to CheckRepeat. There a repeated failed or empty call goes to Fallback, a write without approval goes to Approve, and a read or an approved write goes to Act. Approve returns to CheckBudget when approved and exits when rejected. Act passes the tool result to Observe, which returns to Plan for more steps or exits when done.
```

![State diagram starting at Plan, which sends the next tool call to CheckBudget. Over the step, token, or time cap it goes to Fallback and exits; within budget it goes to CheckRepeat. There a repeated failed or empty call goes to Fallback, a write without approval goes to Approve, and a read or an approved write goes to Act. Approve returns to CheckBudget when approved and exits when rejected. Act passes the tool result to Observe, which returns to Plan for more steps or exits when done.](./assets/diagrams/react-loops-state-and-approvals-picture-1.svg)

## Why it works

Without a stopping rule, an agent can repeat a failing call and run up API costs while accomplishing nothing. [src:openhands-stuck] [src:owasp-agent-security] A pause before refunds, deletions, or external messages puts a person between a model error, or an injected instruction, and an effect that is hard to undo. [src:owasp-llm] [src:owasp-agent-security]

## The rule

Use a fixed workflow when the steps are known. [src:anthropic-agents] For an agent loop, cap steps, total tokens, and wall-clock time in code. [src:openai-function-calling] [src:owasp-agent-security] Stop with a fallback on repeated failing or empty calls. [src:openhands-stuck] [src:aws-agent-fallback] Require human approval before write actions. [src:owasp-llm] [src:azure-function-calling]

## How to do it

1. Classify every declared tool as `read` (auto-executed within budget) or `write` (paused for explicit human confirmation before execution). [src:huyen-ai-eng] [src:owasp-agent-security]
2. Configure hard loop limits (`max_steps`, `max_total_tokens`, and `timeout_seconds`) in application code, not in the prompt. [src:openai-function-calling] [src:owasp-agent-security] [src:owasp-system-prompt]
3. Record each `(tool, args)` call that failed or came back empty. When the model asks for the same call again, stop with a fallback or ask the user. [src:openhands-stuck] [src:aws-agent-fallback] [src:anthropic-agents]
4. When pausing, save the loop state (`step`, `tokens_used`, `pending_approval`, and the calls made so far). On an explicit approval, reload it, check the budget again, run the approved call, and go on with the remaining steps. [src:openai-agents-hitl] [src:owasp-agent-security]
5. Compact older verbose tool outputs into short structured summaries once working memory crosses a token threshold. [src:langchain-middleware]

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
        if isinstance(result, dict):
            return not result or result.get("ok") is False or result.get("results") == []
        return not result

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
  text: 'The controller runs a preset four-step plan with made-up token counts and durations; a live runtime reads the real usage and a clock. It keeps failed or empty calls in a set and stops before repeating one. Its check for an empty answer relies on a convention that search tools return their hits under `results`. Before `issue_refund` it pauses with 2,700 tokens and 2,700 ms in the checkpoint, since the refund''s own 900 tokens and 800 ms are not spent yet. To resume, it needs a decision that says `approved: True`, names a reviewer, and matches the pending tool and arguments. The end of the script replays the same checkpoint twice to show a denial and an approval. In production the decision comes from a person through a separate interface, and a request is closed after its first decision. The simulation does not count the time spent waiting for that decision.'
```

## Trace

```quarry-trace
caption: 'Trace simulated agent controller state (budget: 4 steps, 6,000 tokens, 10,000 ms)'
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
  - Execute (+1,200 tokens, +1,200 ms; running total 1,200 / 6,000 tokens, 1,200 / 10,000 ms)
  text: A read changes nothing, so it runs without a pause.
- cells:
  - "2"
  - '`check_policy`'
  - Read
  - Execute (+1,500 tokens, +1,500 ms; running total 2,700 / 6,000 tokens, 2,700 / 10,000 ms)
  text: 'Its answer, `eligible: True`, is what makes the refund worth proposing. The controller does not judge that; it only counts the cost.'
- cells:
  - "3"
  - '`issue_refund`'
  - Write
  - Pause and checkpoint at 2,700 / 6,000 tokens, 2,700 / 10,000 ms; charge +900 tokens, +800 ms on approved execution (3,600 / 6,000 tokens, 3,500 / 10,000 ms)
  text: The checkpoint lets the runtime stop while a person decides, and go on later from the same totals.
```

## The trap

Relying solely on a system prompt instruction telling the model to stop after 3 steps and ask before refunding instead of enforcing limits in code. Prompts express instructions the model can ignore; caps and approval gates in the controller's code run whatever the model writes. [src:owasp-system-prompt] [src:openai-function-calling] [src:owasp-agent-security]

## Quick checks

```quarry-quick
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/qc-workflow-vs-agent
  q: 'Your support pipeline always executes the same three steps: classify ticket, fetch account tier, draft reply. Should you build a fixed workflow or an open-ended agent loop?'
  a: A fixed deterministic workflow.
  why: The order never changes, so a planning turn before each step would add cost and one more place to go wrong.
  cite: anthropic-agents
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/qc-code-vs-prompt-cap
  q: Where must `max_steps` and human-approval checks be enforced for an agent?
  a: In deterministic application code inside the agent runtime controller, not only in the system prompt.
  why: A model can ignore a prompt instruction or lose track of it in a long run. The controller's code runs before each call in any case.
  cite: owasp-system-prompt
- id: ai-engineering/tools-agents-and-multimodal/react-loops-state-and-approvals/qc-loop-stuck
  q: An agent calls `search_docs(query="refund")` three times in a row and gets empty results each time. What runtime guard stops this waste?
  a: 'A check for repeated calls: the controller records the first empty call, refuses the same call the next time, and returns a fallback or asks the user. A step cap stops what this check misses.'
  why: Each repeat used up a step and added another empty result to the history, and the agent learned nothing new from it.
  cite: openhands-stuck
```
