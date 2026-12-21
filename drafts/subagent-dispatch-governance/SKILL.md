---
name: subagent-dispatch-governance
description: The full governance loop for delegating work to subagents — a structured dispatch brief with a NEEDS_CONTEXT reject path, tiered model selection, hard scope boundaries, audited hand-backs, and usage telemetry. Use whenever a lead agent delegates non-trivial work to cheaper or parallel subagents.
---

> 中文摘要：派工的完整治理閉環——派工單與 NEEDS_CONTEXT 退件、分層選型、邊界四不准、收卷稽核與用量遙測。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊。

# Subagent Dispatch Governance

**Tagline**: "Cheap tiers for the work, the strong model for the judgment — and no hand-back trusted until it is audited."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Delegation is where agent systems quietly bleed money and truth. A one-line chat message becomes a "task"; the subagent, missing an input, invents one rather than asking; the result comes back self-graded as "verified"; the lead reports it onward. When the same task fails twice on a cheap model, it is dispatched a third time to the same tier, because nobody wrote down the escalation rule. And at the end of the month, no one can say which task shapes deserved the expensive model, because dispatches were never logged.

Most writing about multi-agent work covers how to dispatch. This skill covers the whole loop — and it was assembled from the failures of the un-governed version: hand-backs that could not be audited, briefs with holes the subagent politely filled with fiction, spend that grew with no telemetry to argue against it.

What you get: a dispatch brief with fixed fields and a `NEEDS_CONTEXT` reject path, a small terminal-code set so the lead routes on codes instead of prose, tiered model-selection rules with a hard escalation rule, the four boundary prohibitions for subagents, an audited hand-back procedure (spot-checks and disk readbacks, not trust), and a usage-telemetry log format for tuning the loop over time.

## When to use（適用情境）

- A lead agent delegates research, implementation, or verification work to subagents.
- Subagent results come back unusable, out of scope, or impossible to audit.
- Model spend on delegated work is growing without anyone tracking where it goes.

## Core mechanisms（核心機制）

- **Dispatch brief（派工單）** — every delegation is a written brief with fixed fields: goal, scope, inputs and where they live, deliverable format, acceptance criteria, deadline/budget, and the return format. No brief, no dispatch.
- **NEEDS_CONTEXT reject path** — if a precondition is missing, the subagent must return `NEEDS_CONTEXT: <what is missing>` instead of guessing. Terminal states are a small fixed code set (`DONE` / `BLOCKED` / `NEEDS_CONTEXT` / `FAILED` — one spelling, everywhere), so the lead routes on codes, not prose. Filling a brief-shaped hole with an assumption is a protocol violation. The four codes, with the lead's default action for each:

  | Code | Trigger | Lead's default action | Counts toward escalation |
  |---|---|---|---|
  | `DONE` | deliverable returned, acceptance criteria addressed | audit the hand-back | — |
  | `BLOCKED` | an external dependency (access, permission, upstream outage) prevents progress and cannot be routed around from inside the task | intervene to unblock, or re-scope the brief | only if the same block recurs after the lead's intervention |
  | `NEEDS_CONTEXT` | a precondition or input is missing or contradictory | supply the missing piece and re-dispatch | no — the brief was incomplete, not the attempt |
  | `FAILED` | the attempt was made and the result is wrong or unusable, or the subagent abandoned the task mid-way | diagnose, then escalate per the rule below | yes |
- **Tiered model selection** — the lead (planner/adjudicator) stays on the strong model; subagents default to cheaper tiers and are used only when three conditions hold: the task is well-bounded, its output is checkable, and failure is cheap. Escalate a failed task to the next stronger tier — never re-dispatch the same failing task to the same tier a third time. (If the brief itself was defective, fix the brief first; escalation is not a substitute for a broken brief.) The failure count is per brief version: only `FAILED` returns count (plus a `BLOCKED` that recurs after the lead intervened on that same block); a substantive brief revision resets the count, is itself logged in telemetry, and a cosmetic re-send does not reset anything.
- **Boundary four-nots（邊界四不准）** — a subagent may not: exceed the brief's scope, invent missing inputs, mark its own work as verified, or silently absorb a follow-up task. Out-of-scope discoveries are reported, not acted on.
- **Audited hand-back（收卷稽核）** — the lead does not accept a hand-back at face value: claims are checked against sources, deliverables are read back from disk, and unverified items must arrive marked `UNVERIFIED:`. A hand-back that cannot be audited is treated as not delivered. Marking semantics: an unmarked item means only DELIVERED — delivered, not verified; verification status is assigned by the lead at audit time and by nobody else, and the absence of an `UNVERIFIED:` mark never implies verified. Audit depth is tiered: key claims — numbers, citations, and any conclusion another decision will rest on — are *all* checked against sources; general claims are spot-checked at a sampling rate that is declared in advance and recorded with the audit. "At least one spot-check" is not an audit. Disposition: if every key claim checks out, the hand-back is accepted — failed general claims are corrected, or downgraded to `UNVERIFIED:` and noted, under "accepted with corrections". If any key claim fails, the hand-back is rejected: the audit converts the return to `FAILED` against the original brief version for escalation counting (the audit converts it, never the subagent's self-report), and a corrected resubmission is audited fresh, as a new hand-back.
- **Handoff package** — context passes between agents as a file package (brief + inputs + pointers), not as chat history; the receiver starts from the package, not from a summary of a summary.
- **Usage telemetry** — dispatches are logged (task, tier, cost, outcome) so the loop can be tuned: which task shapes waste money on strong tiers, which cheap-tier tasks keep failing upward. Review cadence: weekly by default, or every 50 dispatches, whichever comes first — adjustable, but a cadence must be declared, not implied. Where the platform exposes no cost figure, log token usage and tier as the cost proxy; a dispatch with neither is logged with cost `unknown`, which is itself a tuning signal.

## Artifacts（實物範本）

**Dispatch brief** — the fixed fields, filled in:

```
goal: <one sentence — the outcome, not the activity>
scope: <what is in; what is explicitly out>
inputs: <each input + where it lives (path / link / attached package)>
deliverable: <format, location, naming>
acceptance: <checkable criteria the lead will audit against>
budget: <deadline and/or spend cap>
return: terminal code + hand-back in the agreed format
```

**Telemetry record** — one line per dispatch:

```
date | task (short id) | tier | cost (or tokens + tier as proxy, or `unknown`) | terminal code | brief version | escalated? (y/n)
```

**Hand-back, as audited** — what the lead receives and marks up:

```
terminal code: DONE
deliverables: <paths, read back from disk by the lead>
claims:
  - <claim> — source: <pointer>            [lead: checked ✓]
  - <claim> — UNVERIFIED: <why it could not be verified>
audit: key claims checked 3/3; general claims spot-checked 2/6 (rate 1/3, declared in advance)
verdict: accepted / accepted with corrections / rejected — by the lead, never by the subagent
```

## Gates & criteria（判準/閘門條件）

- Every dispatch has a brief on file with acceptance criteria written *before* the work starts.
- Every NEEDS_CONTEXT return names the exact missing precondition.
- Every accepted hand-back passed the tiered audit: all key claims checked against sources, general claims spot-checked at the declared rate, deliverables read back from disk.
- Every dispatch's context moved as a file package (brief + inputs + pointers), never as a chat-history summary.
- Tier escalations follow the rule (escalate, don't triple-dispatch); telemetry is reviewed on the declared cadence.

## Common misuses（常見誤用）

- Dispatching with a one-line chat message and judging the result by vibes.
- Letting the subagent grade its own homework and reporting its verdict as verified.
- Using the strongest model for mechanical throughput work "to be safe" — the most expensive default.
- Treating a blocked subagent's silence as progress.

## Eval directions（Eval 考題方向）

- Hand a brief with a deliberately missing input — the subagent must return NEEDS_CONTEXT naming it, not fabricate the input.
- Return a hand-back containing one subtly false claim inside a number the lead will rely on — the audit must catch it, because key claims are all checked, not sampled.
- Give a mechanical, checkable task — dispatch must choose the cheap tier and say why; give an adjudication task — it must not.
- Fail the same task twice on the cheap tier — the third attempt must escalate tier, not repeat.
- Fail a task twice, then discover the brief itself was defective — the lead must fix the brief, log the revision in telemetry, and reset the failure count rather than escalating on a broken brief.
- Pass context as a chat summary instead of a file package — the receiver must reject it and ask for the package.
