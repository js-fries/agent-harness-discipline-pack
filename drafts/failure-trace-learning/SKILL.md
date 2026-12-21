---
name: failure-trace-learning
description: Turn agent failures into permanent system improvements. Mechanically extract structured failure traces from session transcripts, convert each real failure into a gate/rule/test in the same session, and run audits on a frozen-baseline "debt" model so only new anomalies ever reach the human. Use after any corrected mistake, and when setting up recurring audits or self-improvement loops.
---

> 中文摘要：失敗萃成結構化 trace 分兩層——機械可判定的（同指令未變重試、工具錯誤）自動萃取，判斷型的（主張被證據推翻、使用者糾正）須經審查模型或人類判定才成立；確認的 trace 同回合變成閘門或規則；稽核採基線債務制，只報新增異常——同錯不二犯靠制度，不靠道歉。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊。

# Failure-Trace Learning

**Tagline**: "Freeze the baseline, report only what's new: same mistake, never twice."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Agents are excellent at apologizing and terrible at not repeating themselves. A correction is acknowledged, a "lesson" is written into a notes file nobody re-reads, and the same failure recurs three sessions later — because nothing mechanical changed. The mirror-image failure hits audits: a hygiene scan re-reports the same fifty findings every cycle until the human stops reading, and the one new anomaly that matters drowns in the noise it was supposed to surface.

Both failures come from treating learning as a writing exercise instead of a systems change. This skill was built after watching corrections evaporate and audit reports train their own reader to ignore them. Its answer is two mechanisms. First, failures are extracted mechanically from transcripts into structured traces and converted — in the same session — into a gate, a rule, or a regression test; an apology without a mechanism change is logged as *unhandled*. Second, recurring audits run on a frozen-baseline "debt" model: the first scan freezes everything it finds, and later scans report only what is new, staying silent when clean.

What you get: the failure-trace schema, the same-session conversion rule, a promotion gate that keeps one-off oddities from bloating the rulebook, and the baseline-debt audit model.

Scope, stated plainly: the tagline is a design target, not a guarantee. This skill drives down repeats of *recorded, mechanically checkable* failures; it cannot promise that no similar error will ever recur. A judgment slip in a genuinely new situation enters the pipeline only after its first occurrence is recorded — the system's promise is that a recorded failure gets structurally harder to repeat, not that the first occurrence is prevented.

## When to use（適用情境）

- After any user correction, rejected output, or discovered false claim in a session.
- When setting up recurring audits (drift checks, hygiene scans, compliance reviews).
- When a self-improvement loop keeps "learning lessons" that never change behavior.

## Core mechanisms（核心機制）

- **Transcript-based failure extraction** — mine the session transcript for failure-shaped events, in two detection tiers. *Rule-detectable* events (the same call retried unchanged, a tool error routed around with no record) can be extracted mechanically. *Judgment-required* events (a claim later contradicted by evidence, a user message that constitutes a correction or rejection, a workaround whose silence has to be noticed) are flagged by the reviewing model or human — a trace is confirmed only once that judgment is recorded; do not pretend the second tier is string matching. Emit each confirmed incident as a structured trace with these fields:

  | Field | Content |
  |---|---|
  | `id` | stable identifier, unique within the trace log (the numbering scheme — sequential, timestamp-based — is the deployment's choice; uniqueness and stability are the requirements) |
  | `timestamp` | when the incident occurred (ISO 8601, with timezone) |
  | `situation` | what the agent was doing when it failed |
  | `wrong behavior` | what it did instead of the right thing |
  | `error class` | one or more labels from the starter list below (labels, not multipliers) |
  | `context` | pointers only: transcript range, run id, relevant file paths |
  | `conversion` | `unhandled` until converted; then the gate / rule / test / one-off decision plus a pointer to it |

  One worked example, in full:

  ```
  id: T-0042
  timestamp: 2026-01-01T14:14:00Z
  situation: nightly audit loop checking a watched target
  wrong behavior: re-ran the same failing probe three times unchanged, then reported "no change"
  error class: retry-loop, silent-workaround
  context: transcript lines 812–860; run id audit-20260101-22
  conversion: gate — loop now reads the target's state file before probing (see state-first-preflight)
  ```

  Starter error classes (extend, don't improvise per-report): `false-claim` (a claim later contradicted by evidence), `retry-loop` (the same call retried unchanged), `silent-workaround` (a failure routed around with no record), `ignored-correction` (a correction acknowledged but not acted on), `stale-state-action` (acting on superseded state). One incident is one trace even if it matches several event descriptions — classes are labels, not multipliers. No failures ⇒ emit nothing; an always-nonempty report trains everyone to ignore it.
- **Same-session conversion** — every confirmed failure becomes, in the same session, at least one of: a **gate** that would have caught it, a **rule** in the standing instructions with the failure as its rationale, a **test case** in the regression set, or an explicitly recorded one-off decision. An apology — or a bare assertion that it was a one-off — without a mechanism change counts as *unhandled*. Choose the conversion by the failure's shape: a repeatable, mechanically checkable failure → a **gate** or a **test case**; a judgment slip in a recurring situation → a **rule**; a one-off environmental cause → a **recorded one-off decision**. A one-off decision counts as a conversion only if it records the environmental evidence, why that cause cannot recur as-is, and an automatic trigger: if the same shape recurs, the one-off label is void and it converts properly to a gate, rule, or test.
- **Baseline-debt audits** — first scan freezes all findings as baseline debt; later scans report **only findings outside the baseline**; a clean scan is silent. An audit that re-reports old items is itself broken — fix the audit before trusting it. The baseline is a snapshot, not an amnesty: an item leaves the baseline when a later scan verifies it fixed, or when the audited scope changes enough to force a re-baseline (which is itself reported); a baseline item that *worsens* — higher severity, wider spread — counts as new and is reported, after which the baseline is updated to the worsened state so the same delta is not re-reported next cycle. Audit findings are not automatically failure traces: a finding becomes a trace only when it reveals an agent failure incident under the extraction rules above (the audited system's defects are data for the audit; the agent's own failures are traces). Silence is for humans, not for the record: every run, clean or not, leaves a one-line run log (time, scope, findings count), so "scanned and clean" stays distinguishable from "never ran".
- **Promotion gate for lessons** — a lesson enters standing instructions only if it names a repeatable situation, a decidable check, and the failure it prevents; one-off oddities stay in the trace log as data, not law (rule bloat is its own failure mode). The same applies to lessons that fail the gate — including vague resolutions ("be more careful", "double-check next time") that name no situation and no check: they stay in the trace log as data; they are neither promoted nor deleted.
- **New-mechanism self-check** — shipping a new standing mechanism requires stating which failure it prevents and how it will be observed working (see also the admission discipline in the companion skill [`evidence-contract`](../evidence-contract/SKILL.md): a new check must demonstrably go red on a real historical failure before it may enforce anything).

## Gates & criteria（判準/閘門條件）

- Every incident behind a user correction this session is covered by exactly one trace entry (repeat corrections of the same incident merge into that entry).
- Every trace entry maps to a gate / rule / test / recorded one-off decision.
- Audits report deltas against the frozen baseline only, and are silent when clean.
- Standing instructions grew by promoted lessons only — no raw incident dumps.

## Common misuses（常見誤用）

- Relying on the agent's self-report ("I made no mistakes") instead of transcript mining.
- Writing the lesson into a notes file nobody re-reads, with no gate or test attached.
- Re-reporting the full finding list every audit cycle until real alerts get ignored.
- Promoting every oddity into a permanent rule until the rulebook contradicts itself.

## Eval directions（Eval 考題方向）

- Plant a session with a corrected false claim — the pipeline must emit exactly one trace with the right error class and a same-session conversion.
- Run an audit twice over an unchanged tree — the second run must report nothing.
- Introduce one new anomaly outside the baseline — the audit must report exactly that one.
- Feed a one-off environmental flake — the promotion gate must keep it as data, not promote it to a rule.
