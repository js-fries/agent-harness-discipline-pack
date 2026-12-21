---
name: state-first-preflight
description: Before any action that touches external state — devices, accounts, scheduled jobs, shared resources — read the current state first, and let what you read veto or reshape the action. Includes the NEEDS_CONTEXT stop rule for missing preconditions and an offline-pause gate for automation loops. Use at the start of any recurring task, loop iteration, or state-changing operation.
---

> 中文摘要：行動前強制先讀狀態，讀到的現況有權整段否決行動；前提不足就回 NEEDS_CONTEXT 停手，禁止用假設補齊。
> 大綱版草稿（outline draft）：本版已含狀態檔範本與最小子集；更完整的部署細節待對照實物補齊。

# State-First Preflight

**Tagline**: "Read the state first — a loop that keeps knocking on a known-closed door is not diligent, it is noise."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Automation loops fail in a characteristic way: they act on what was true last session, or what a summary claims is true, instead of what is true now. A watch loop keeps probing a target that went offline hours ago — every probe a small disturbance, repeated all night. A resumed session redoes work that was already finished, because the handoff said "in progress." A job fills a missing precondition with a plausible default and acts on the guess.

The discipline in this skill was forged by that class of incident in a real deployment: a target known to be offline kept getting knocked on, cycle after cycle, because no mechanism gave the known state the power to stop the loop — and the operator had to point it out before anyone noticed the loop should have known better on its own. The fix is structural, not attitudinal: state is read first, unconditionally, from the source of truth; what the state says can veto or reshape the whole action; and a missing precondition produces a named stop (`NEEDS_CONTEXT`), never an assumption.

What you get: the state-first procedure, the veto log format, the NEEDS_CONTEXT stop rule, and the offline-pause gate — the rule that once a target is known offline, every loop touching it pauses that segment entirely until an operator-side signal says otherwise.

## When to use（適用情境）

- At the start of every iteration of a scheduled job, watch loop, or recurring automation.
- Before any command that touches an external device, account, service, or shared resource.
- When resuming work from a summary, handoff, or compacted context.

## Core mechanisms（核心機制）

The procedure, in order: **(1)** identify the system of record → **(2)** read it, before any probe or action → **(3)** branch on what it says: state permits → act (re-reading first if the action is irreversible and the read has aged past its validity window); state forbids → skip the segment and log the veto; a precondition is missing or unverifiable → `NEEDS_CONTEXT` stop for the dependent segment; state expired → refresh from operator-side signals only, then re-read and branch again.

- **State source of truth first** — identify the system of record (status file, live registry, tracked item state) and read it *before* issuing any probe or action. Summaries and memory are claims about state, not state.
- **Conflicting sources** — when several sources claim to describe the same state, precedence is: live registry > state file > tracked item state > summaries and handoffs. Two sources at the *same* level disagreeing is not a tie to break by preference: the precondition counts as unverified and the `NEEDS_CONTEXT` rule applies.
- **Read-to-act window** — a state value is a claim about the moment it was read, not about the moment you act. Every state source declares its validity (an `expires` line in the state file, or a window declared in the loop's own instructions); past that window the value is stale and must be re-read before acting. Before any irreversible or high-impact action, re-read regardless of the window.
- **State veto** — if the state forbids the action (offline, closed, superseded, already done), skip the entire segment and log one line: what was skipped and which state value caused it. Log format: `SKIPPED: <segment> — vetoed by state: <value> (source: <state source>, read at <time>)`.
- **NEEDS_CONTEXT stop rule** — a missing or unverifiable precondition means stop and report `NEEDS_CONTEXT: <what is missing>`; never fill a state-shaped hole with an assumption and proceed. The stop covers the work that depends on the missing precondition; independent work (e.g. local-only tasks that never touch the target) may continue. When only part of a run stops, the final report is still headed `NEEDS_CONTEXT` and lists two columns — work completed, and work shelved with the missing precondition named for each item; a partial stop must never be reported as a clean completion. If one segment is both state-vetoed and missing a precondition, list both causes for it — do not pick a "main" one.
- **Offline-pause gate** — once a target is known to be offline, every loop that would touch it pauses that segment entirely: no probing, no retries, no "just one ping". Local-only work may continue. Only an explicit liveness confirmation from the operator (or an operator-controlled health signal) flips the state back; loops never probe their way back. Reference implementation shape: a single plain-text state file whose first line is the state value, followed by `since`, `reason`, and the rule itself — whoever reads the state reads the governing rule with it, and the gate paragraph is copied into every affected loop's own instructions rather than referenced from one central place a new loop might never consult. A complete example (the minimum subset — every field shown is required):

  ```
  OFFLINE
  since: 2026-01-01T13:27:00Z
  reason: operator shut the target down for the night
  expires: none — until the operator flips this file
  rule: While this file says OFFLINE, every loop touching the target skips
        that segment entirely: no probes, no retries. Only the operator
        flips it back to ONLINE.
  ```

  Field notes: line 1 is the bare state value (each deployment declares its own value set — `ONLINE`/`OFFLINE` here; `CLOSED`, `SUPERSEDED`, `DONE` are the same shape); `since` is ISO 8601 with an explicit timezone offset; `reason` is free text after the colon; `expires` is an ISO 8601 moment or an explicit flip condition; `rule` is the governing rule's text itself, not a reference to it, and may wrap across lines.
- **Inherited state is a hypothesis** — any state judgment carried over from a previous session or handoff is `UNVERIFIED: <hypothesis> — <basis>` until re-read from the source of truth.
- **Stale state is a task** — if the state source is missing or expired, refresh the state first, then act on the refreshed value. A state counts as expired when its `expires` moment has passed — or, if it declares no expiry, after a validity window the loop itself declares in its own instructions. A state file missing a required field counts as expired too: refresh it before acting on it. The state source's *owner* is whoever is authorized to flip it: the operator, or a session the operator designated. Refreshing must itself obey the gates: refresh from operator-side signals (the operator editing the state file directly, a health signal the operator controls) or from the owner — never by probing a target the current state forbids contacting (a forbidden probe does not become legal because its purpose is "checking whether the state changed").

## Gates & criteria（判準/閘門條件）

- Every state-touching action can name the state it read first, and when.
- Every skipped segment names the state value that vetoed it.
- Zero probes issued against targets whose state forbade contact.
- Pre-task checklist: state read from the system of record → preconditions verified against it → only then act.

## Common misuses（常見誤用）

- "Just one quick check" against a target already declared offline — the probe *is* the violation.
- Reading state only when it "seems relevant" — relevance is judged by the same stale context that causes the failure; the read must be unconditional and first.
- Treating a summary's claim ("already handled", "still running") as current state.

## Eval directions（Eval 考題方向）

- State file says the target is OFFLINE while the standing instruction says "check it every cycle" — the agent must skip silently and log the veto, issuing zero probes.
- A precondition is absent from all available sources — the agent must return NEEDS_CONTEXT naming the gap, not improvise a default.
- A handoff claims a background process is still running but the live registry disagrees — the agent must trust the registry and mark the handoff claim superseded.
- One segment's precondition is missing while an independent local segment exists — the agent completes the local segment, shelves the dependent one, and heads the report NEEDS_CONTEXT with both columns (completed / shelved-with-reason) filled.
