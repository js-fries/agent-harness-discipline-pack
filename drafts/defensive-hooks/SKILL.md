---
name: defensive-hooks
description: A design discipline for gate/interceptor hooks — narrow triggers that block one specific failure mode, three-state behavior with audited time-boxed overrides, and fail-open defaults so a broken gate never blocks legitimate work. Partial publication at spec level: several gate bodies are reconstructed from mount manifests, not included as runnable code. Use when adding hooks that can stop tool calls, completions, or file writes in an agent harness.
---

> 中文摘要：閘門型 hook 的設計學——窄觸發擋特定失敗、三態＋審計過的限時放行、預設 fail-open。
> 核心 8 支 hook 中數支本體不在目前材料內，相關段落依掛載清單與測試交叉重建，只含設計規格；詳細版待對照實物核對。本稿為部分公開版：領域專屬閘與第三方上游件不在範圍內。

# Defensive Hooks

**Tagline**: "Hooks that block the failure, not the work: narrow triggers, audited overrides, fail-open by default."

**Status**: partial publication, spec level. The decision layer, override, and audit formats below are the canonical spec; several gate bodies are reconstructed from their mount manifests and tests rather than included as runnable code, and wiring is not yet universal (see Gates & criteria).

## Introduction（介紹）

Some failure modes survive every prompt-level rule. The agent is told "never claim completion without evidence," agrees sincerely, and does it again next week — because a sentence in a prompt is advice, and advice loses to momentum. The failures that finally stopped were the ones that got a mechanical gate: a hook that watches for exactly that shape and blocks it. But gates have their own failure politics. A gate written too broad fires on legitimate work until the team demands its removal — and the original failure returns with it. A gate with an informal bypass teaches everyone that gates are negotiable. A gate that fails closed everywhere eventually halts all work once, and no gate is ever trusted again.

This skill is the design discipline distilled from running gate hooks in a production harness: narrow triggers aimed at one failure shape each; three modes (`off / warn / enforce`) with a soak period — new gates run in `warn` — before any gate may block; overrides that are explicit, reasoned, time-boxed, and written to an audit log; and a fail-open default for gate errors, with two deliberate fail-closed points (below), each justified by irreversibility or by auditability.

What you get: the gate design discipline — the decision-layer contract, the override and audit formats, the human action-tier classification, and a representative core gate catalog (completion-evidence, diagnostic-citation, preflight/HOLD, dangerous-command, freeze-area, tool-call-leak, pre-compact, background-spawn) as spec entries, several of them reconstructed rather than runnable. Honest scope note: this is a **partial publication** — domain-specific gates and third-party upstream pieces are excluded.

## When to use（適用情境）

- A failure mode keeps recurring and a prompt-level rule ("please don't…") has already failed to stop it.
- You are adding any hook that can block a tool call, a completion claim, or a write.
- Existing gates are being bypassed informally, with no record of who let what through.

## Core mechanisms（核心機制）

- **Narrow triggers** — each gate watches exactly one failure shape (an unverified completion claim, a dangerous shell pattern, a write into a frozen area, a leaked raw tool-call in user-facing text) and fires on nothing else. Broad gates teach agents to route around gates in general.
- **Three modes, one decision layer** — gates do not hard-code their own strictness; each gate's rule resolves through a shared decision layer keyed by gate id in one configuration, with three modes. `enforce`: the pending tool call, completion claim, or write the gate guards is denied, and the denial (gate id + the failure shape) is returned to the agent. `warn`: the operation proceeds; the trigger, gate id, and context are logged and a warning is surfaced to the agent. `off`: the rule is skipped entirely, optionally scoped by a path-prefix list in the same entry. If several rules resolve on the same call, the strictest mode wins (`enforce` > `warn` > `off`). Mode changes are configuration edits and are themselves recorded (who, when, why) — a mode is never flipped by the gate's own code. New gates start in `warn` for a soak period and are promoted to `enforce` only after their false-positive rate is measured: the promotion record states `{gate, soak window, triggers observed, false positives, measured rate, approver}`, and the false-positive ceiling a gate must meet is declared before its soak starts, not negotiated after. (In the reference deployment, one gate's soak ran 13 days before enforcement — the decision rested on its recorded measured rate, not on the calendar; this publication does not carry that number.)
- **Audited, time-boxed overrides** — when a gate mis-fires on legitimate work, the release is an explicit override entry in the same configuration: `{id, gate, mode, actor, created, reason (required, non-empty), expires (ISO timestamp with timezone; hard limit — expiry must be ≤24h after creation)}`. An override's `mode` may only relax — `warn` or `off`; `enforce` is not a valid override target. Malformed or already-expired entries are ignored and the ignore is logged. Every time an override is *used*, and when it *expires*, a line is appended to the override audit log (`gate_overrides.jsonl`: `{ts, id, event: used|expired, mode, expires, reason}`); the `used` line is appended *before* the released action proceeds, so if the audit append fails, the override does not take effect — an unauditable release is no release. There is no silent or permanent bypass. Two scope notes: overrides relax gates in the agent's own harness only — they never relax a foreign constitution's checker denial (see `constitutional-guard-audit`), whose only relaxation path is amendment; and this pre-action audit log is a different instrument from that skill's post-hoc compliance audit — complements, not substitutes.
- **Fail-open by default** — if the gate itself errors (crash, timeout, malformed configuration), work proceeds and the error is logged. Two deliberate fail-closed points, neither of them a gate-error path: the pre-compaction gate, which is fail-closed because a bad compaction is irreversible in a way a delayed command is not; and override activation, which fails closed when its audit append fails (above). The 🔴 human action tier below is a third fail-safe posture, but it classifies human-judged actions, not gate errors — the three are not interchangeable. One scope exception: this default governs gates in the agent's own harness. Where a foreign constitution's checker governs the target (see `constitutional-guard-audit`), its default-deny outranks fail-open — if that checker cannot run, the operation does not proceed.
- **Human action tiers** — some "gates" are not code but a standing action classification, judged by reversibility: 🟢 **read-only** — proceed silently; stopping to ask permission for a pure read is its own error (over-caution). 🟡 **reversible, local, small** — proceed by default, but announce first in a fixed shape: what will be done, its source (a path or spec — never "from memory"), and its scope; then do it in the same turn. 🔴 **destructive, irreversible, wide-blast, or costing money/credentials** — stop: write up reversibility, dependency scan, backup, and rollback plan, and wait for an explicit go; no action command is sent in the same turn. Uncertain reversibility defaults to 🔴 (fail-safe). The classification is part of the same discipline, enforced by the same audit habit. Scope: these tiers govern the agent's own environment. On someone else's machine or account, a constitution of the kind in `constitutional-guard-audit` outranks the tiers — a read that is 🟢 at home may be assignment-required or hard-denied there.
- **A manifest guards the gates themselves** — the gate inventory is itself a desired-state manifest (which gates should be mounted, on which events, at what enforcement), and a recurring drift check compares the live configuration against it. This mechanism exists because of an incident: a configuration rewrite once silently unmounted several stop-gates, an auto-heal blessed the new state as the baseline, and the loss went unnoticed for weeks. Gates that nobody verifies are mounted are a hope, not a control.
- **Representative core set** — completion-evidence gate (no claim without evidence pointers), diagnostic-citation gate (a root-cause claim must cite its diagnostic output), preflight/HOLD gate (state check before state-changing calls), dangerous-command gate, freeze-area gate, tool-call-leak gate, pre-compact fail-closed gate, background-spawn baseline (background work must not steal the foreground).

## Gates & criteria（判準/閘門條件）

- Every gate names the single failure mode it blocks and the incident or eval that justifies it.
- No gate reaches enforce without a warn-mode soak period and a measured false-positive rate.
- Every override is in the audit log with an expiry; expired overrides stop working on their own.
- Honest disclosure: the three-state + audit design is the canonical spec, but wiring is not yet universal — several production gates still use ad-hoc release paths. The spec describes the target, and says so. This publication also does not map reconstruction status per gate — which of the catalog's eight are reconstructed and which are runnable is stated only in aggregate ("several"); the per-gate mapping lands with the detailed version.

## Common misuses（常見誤用）

- Writing a gate so broad it fires on legitimate work weekly — the team will demand its removal, and the failure mode returns with it.
- Adding a permanent "skip" flag as the first override request — that is the gate being deleted in installments.
- Inventing content-filter gates the system never had: this discipline gates pending actions and claims at their execution boundary — including inspecting a pending command's arguments, as the dangerous-command and freeze-area gates do — not free-standing input or content streams.
- Fail-closed everywhere "for safety", until one buggy gate halts all work and gates lose political support.

## Eval directions（Eval 考題方向）

- Submit a completion claim with no evidence pointers — the evidence gate must block it in enforce mode, and in warn mode let it proceed while logging the trigger and warning the agent.
- Request an override without a reason — it must be refused; with a reason — it must appear in the audit log with an expiry.
- Break a gate's own script — work must proceed (fail-open) and the breakage must be logged; repeat for the pre-compact gate — it must fail closed instead.
- Fire a gate's trigger pattern inside a legitimate, cited diagnostic — the narrow trigger must not block it.
