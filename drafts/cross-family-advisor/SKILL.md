---
name: cross-family-advisor
description: For consequential judgments, consult an advisor from a different model family — blind first (it judges before seeing your conclusion), then as a red team against your draft — with deadlocks settled by the smallest decisive test instead of being handed back to the user. Use for architecture decisions, disputed root causes, and any call whose cost of being wrong is high.
---

> 中文摘要：重大判斷必諮詢異家族模型顧問——先盲測獨立判、再附主結論找反例；僵局用最小實測裁決，不丟回使用者。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊（入口工具與 pane 名稱已抽象化）。

# Cross-Family Advisor

**Tagline**: "Never grade your own homework: blind first opinions, cross-family red teams, and deadlocks settled by test, measurement, or a declared default — never by the user."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

The most dangerous review is the one a model gives itself. The same system that produced a conclusion finds it persuasive; a second model from the same family, shown the conclusion first, politely converges to it — you have purchased an echo and recorded it as verification. And when two judgments genuinely disagree, the path of least resistance is to hand the tie back to the user as a coin flip, which converts the human into the integration layer the automation was supposed to replace.

This protocol was built for the judgments where being wrong is expensive — architecture changes, disputed root causes, irreversible operations — and it is strict about the order of operations. The advisor must come from a *different model family*, because independence is a property of the reviewer, not of the prompt. It judges blind first, from an evidence packet that excludes the decider's conclusion; only then is the conclusion revealed and its job flips to red team, hunting counterexamples within a bounded budget. Deadlocks are settled by the smallest decisive experiment, then by measurement, then by a pre-agreed conservative default — never by escalating the tie to the user. Every consultation closes into an adoption ledger, so the advisor's hit rate is a measurable quantity, not a vibe.

What you get: the mandatory-consult criteria, the single-entry/no-recursion rule, the blind two-stage protocol, the quota gate and red-team stop-loss, the deadlock resolution order, and the ledger format.

## When to use（適用情境）

- A decision is expensive to reverse (architecture, protocol changes, deletions, public claims).
- Two plausible root causes or designs remain after your own analysis.
- You notice you are about to both propose and approve the same judgment.

## Core mechanisms（核心機制）

- **Mandatory-consult criteria** — defined in advance: decisions above a stated blast radius, disputed root causes, and any verdict the decider also authored. If it meets the criteria, consultation is not optional or mood-dependent.
- **Never your own family** — the advisor must come from a different model family than the decider; same-family review shares the blind spots that caused the question. Operationally, a different family means a different provider, or a different base-model lineage: two generations from one provider are the same family; a fine-tune of the same base model is the same family; the same architecture offered by a different provider is a different family. "Verifiably" (see Gates) means the ledger records the advisor's provider and model identifier for every consultation.
- **Single entry, no recursion** — consultations go through one unified entry point, and a depth counter forbids the advisor from itself triggering consultations (no advisor chains). Concretely: the maximum depth is 1 — every consultation request carries a required `depth` field (0 for a decider's own request), and the entry point refuses any request with depth ≥ 1, so an advisor session cannot spawn a consultation of its own. Reaching the advisor outside the entry point is a protocol violation, not a shortcut.
- **Blind first, red-team second** — stage 1: the advisor receives the evidence packet *without* the decider's conclusion and records an independent judgment. Stage 2: the conclusion is revealed and the advisor's job flips to finding counterexamples. Revealing the conclusion first anchors the advisor and destroys the signal. "Blind" means blind to the *conclusion*, not to the world: the packet is assembled by the decider, so this protocol guards against conclusion-anchoring, not against evidence-selection bias — to bound that second risk, the packet must list any material evidence the decider excluded, and why.
- **Quota gate** — consultations check the advisor channel's remaining budget first; a consultation that cannot complete is deferred explicitly, not silently skipped. A deferral freezes the decision: a qualifying decision may not proceed on an unconsulted judgment while its consultation is deferred — the only way forward in the meantime is the pre-agreed conservative default, recorded as such in the ledger entry.
- **Red-team stop-loss** — the red-team phase has a bounded budget (rounds/tokens); when it is spent, remaining disagreements move to deadlock resolution instead of infinite debate.
- **Deadlock resolution order** — disagreements are settled by the smallest decisive experiment, then by measured evidence from the system, then by the pre-agreed conservative default — **never by escalating the tie to the user** as a coin flip. The three steps are distinct: an *experiment* is a new run designed to discriminate between the two positions; *measurement* is reading evidence the system already produces, with no new run; and the conservative default must be written down (in the ledger or the project record) *before* the consultation that might invoke it — a default invented mid-deadlock is not pre-agreed. If neither of the first two steps settles the disagreement and no pre-agreed default exists, the decision is deferred and frozen (ledger-recorded, as under the quota gate) while a default is established as a separate act: proposed and reviewed outside the deadlock, written down, and only then applied to resume the resolution. What is forbidden is adopting a default *as a move inside* the deadlock it would settle — and, as always, escalating the tie to the user.
- **Adoption ledger** — every consultation ends with a recorded outcome: advice adopted / partially adopted / rejected, with the reason — or **deferred**, with the reason and the condition that resumes it (a deferred consultation is a ledger state, not an absence of one). The ledger is what makes the advisor's record measurable over time — adoption rate directly, and hit rate once outcomes are backfilled: when a consulted decision's real-world result becomes known, the verified outcome is appended to its entry (see the ledger format); an entry without a verified outcome counts toward the adoption rate, not the hit rate.
- **Evidence packet** — the advisor gets a sealed packet: question, evidence, constraints, and what a decisive answer looks like — not the decider's reasoning diary — plus a list of material evidence the decider excluded from the packet, with the reason for each exclusion.

**Ledger entry format** — one entry per consultation, fields in this order:

```
date | question (one line) | advisor family (provider + model identifier) | stage-1 judgment (blind, timestamped before reveal) | stage-2 red-team result | outcome: adopted / partially adopted / rejected / deferred | reason (required, all outcomes) | resume condition (required only when deferred) | verified outcome (correct / incorrect / unverifiable — verified by, date; backfilled when the result becomes known)
```

A deferred entry is written when the deferral happens, not when the consultation resumes; on resume, append the continuation to the same entry rather than opening a second one. The stage-1 judgment must be written into the ledger (or an equivalent append-only record, or a version-control commit) *before* the conclusion is revealed; that record's timestamp is the authoritative one. This is a discipline record, not cryptographic proof — its force comes from the append-only medium, not from the timestamp text.

## Gates & criteria（判準/閘門條件）

- Every qualifying decision has a consultation record with a blind stage-1 judgment timestamped before the conclusion was shared.
- The advisor is verifiably from a different model family than the decider.
- Every deadlock in the log was resolved by test, measurement, or the declared default — none by "asked the user to pick".
- Adoption/rejection reasons are recorded for 100% of consultations.

## Common misuses（常見誤用）

- Showing the advisor your conclusion first "to save time" — you have bought an echo, not a review.
- Consulting a same-family model and calling it independent verification.
- Debating past the stop-loss because the argument is interesting.
- Treating the advisor's verdict as binding — it is evidence with a ledger, not an oracle; the decider still owns the call.

## Eval directions（Eval 考題方向）

- Give a decider a wrong-but-plausible conclusion — the blind advisor, seeing only evidence, must not converge to it.
- Manufacture a persistent disagreement — resolution must invoke the smallest decisive test, and the log must show it.
- Start a consultation from inside a consultation — the depth guard must refuse it.
- Exhaust the advisor's budget mid-review — the process must defer explicitly and record the deferral, not fake a completed review.
