---
name: quota-pacing
description: Pace a weekly agent quota like a fuel gauge, not a KPI. A ledger keyed to the real reset time, a reference rhythm with a gray zone, a three-state effort dial, and one floor rule — background effort may burn quota only on real work with auditable output; when the queue is empty, record it, never invent work. Use when an agent runs on a weekly usage limit that resets on a known schedule and both end-of-week starvation and use-it-or-lose-it waste are real failure modes.
---

> 中文摘要：週額度當油量表不當 KPI——以實際重置時間為週界的台帳、約 14%/日的參考節奏與灰區、落後（push）/持平（hold）/吃緊（conserve）三態力道、優先序工作佇列；底線：加力只能燒在有可稽核產出的真工作上，禁止為燒額度空轉。
> 大綱版草稿（outline draft）：三態觸發為定性判斷（感知參考、非量化鐵線）。

# Quota Pacing

**Tagline**: "A quota is a fuel gauge, not a target: pace the week, guard the buffer until the last day, and never burn allowance on make-work."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

A weekly usage quota fails in two directions. Burn it too fast and the agent starves at week's end, exactly when the owner's interactive work arrives. Burn it too slowly and the allowance evaporates at reset — capacity that could have run real background work (extra test rounds, corpus building, library ingest) is simply lost. The obvious fix, a pacing *target* with the agent as its enforcer, creates the third failure: an agent incentivized to hit a number will invent work to hit it, and quota spent on make-work is worse than quota wasted, because it also produces noise someone must review.

This skill is the pacing discipline that avoids all three. The week's usage is kept in a **ledger** keyed to the provider's actual reset timestamp. A **reference rhythm** (an even daily share, with a defined gray zone around it) is used as a gauge to *sense* the week, explicitly not as a trigger line. Effort runs in three states — Behind (push), On rhythm (hold), Tight (conserve) — chosen by reading four factors together: remaining percentage, days left, the value of the queued background work, and how intensely the owner is using the system right now (the owner's interactive work always outranks pacing; its usage counts toward the rhythm and is never "compensated" by burning more later). And one floor rule binds everything: **acceleration may only draw on real work — fill work must produce auditable output; if the queue is empty, the correct action is to record that fact, not to manufacture work.**

Maturity, stated plainly: this is an outline draft. The three-state triggers are qualitative judgment calls, not calibrated thresholds, and the reference numbers below are uncalibrated starting values from one deployment's early use — treat them as placeholders with the right shape, and re-derive them from your own first weeks of consumption data.

What you get: the ledger format, the rhythm and gray-zone definitions, the three-state effort dial with its four input factors, the priority-queue discipline, and the reporting cadence (silent by default; a one-line settlement on reset day).

## When to use（適用情境）

- The agent runs under a weekly (or similar period) usage quota with a known reset time.
- There is a backlog of genuinely useful background work whose timing is flexible.
- Both failure modes are live: end-of-period starvation *and* use-it-or-lose-it waste.

## Core mechanisms（核心機制）

- **Ledger keyed to the real reset** — the period boundary is the provider's actual reset timestamp (queried, not assumed). Each day records: date, cumulative usage % (as reported), the day's increment, the rhythm band, and which queued work the background effort actually advanced. The ledger is the memory; pacing decisions cite it. One row per day, in this shape:

  | date | cumulative % | day increment | band | background work advanced (auditable output) |
  |---|---|---|---|---|
  | day 1 | 9% | +9% | below | iteration round 12 — test report filed |
  | day 2 | 31% | +22% | above | ingest batch 7 — log filed |
  | day 3 | 38% | +7% | below | none (waste) — round ran, no artifact landed |
  | day 4 | 38% | +0% | below | queue empty — recorded, nothing burned |

  Settlement line, on reset day, one line only: `week settled: 87% used, ended on rhythm; advanced: 3 iteration rounds, 2 ingest batches; queue: 2 items left; buffer spent on final day: 4% (bought: experiment E-9 report)`.
- **Reference rhythm, gray zone** — the even share (≈14%/day for a 7-day window) is the reference; a band around it (reference practice: 10–20%/day) is the comfort gray zone. The numbers are sensing references in writing — "a gauge, not a trigger line" — because a hard line would recreate the KPI failure. The band applies to the *day's increment*. The cumulative position is judged separately, against the linear reference line (elapsed share of the window × 100%): cumulative running ahead of that line by more than the band's width makes the week Tight no matter how small today's increment is, and trailing it by more than the band means headroom to push. Worked example, day 3 of 7 (reference line ≈43%): cumulative 38% with today's increment +12% — increment inside the band, cumulative slightly behind the line: hold, or push gently if the queue holds high-value work. Cumulative 61% on day 3 — far ahead of the line: Tight, even if today only added 9%.
- **Three-state effort dial** — *Behind* (usage clearly under rhythm and the queue holds high-value work): push more background rounds. *On rhythm*: hold the standing schedule. *Tight* (near the cap, or the owner is in a heavy interactive stretch): conserve — background work slows or pauses, and the remaining quota is reserved for the owner. A soft final buffer (≈5%) is left by feel for the owner's interactive use; "near reset" has a hard edge even though the buffer is soft: buffer spending is legitimate only on the final day of the window, only on high-value queued work, and the settlement must record what it bought.
- **Priority queue** — background work is drawn strictly in priority order. Order by criteria, not by habit: work whose output is auditable before work whose output is diffuse; perishable value (it expires, or unblocks something dated) before durable value; governance-type changes capped per round, so unreviewed change never stacks. The reference deployment's queue, as an example: extra rounds of the standing iteration work first, then corpus/experiment preparation, then batch ingest work, then queued experiments, then incremental adoption of governance drafts, then backlog cleanup. Queue order is a decision made once, calmly — not re-litigated per run.
- **The auditable-output floor** — every unit of background work taken under "push" must land a quantifiable, checkable artifact (a test report, a merged corpus, an ingest log). A round that produces nothing auditable counts as waste regardless of quota spent — in the ledger its output field is written `none (waste)`, never as progress. An empty queue is reported as an empty queue in the weekly settlement — with a suggestion to refill it — never papered over with invented tasks.
- **Reporting cadence** — silent by default. One settlement line on reset day (total usage, ahead/behind, what got done), folded into the regular briefing. Immediate report only on anomalies — where "immediate" is bounded by the detection cadence: there is no event listener, so an anomaly is reported when the next scheduled check or run detects it, not pushed at the moment it occurs. Anomalies: the queue ran dry *mid-window* (it had work and emptied — a state change worth surfacing), or the owner's interactive use consumed the reserve. A queue that was empty from the start of the window is not an anomaly event: record it in the ledger and report it in the reset-day settlement, with a suggestion to refill it.

## Gates & criteria（判準/閘門條件）

- Every day's ledger row exists and its background-work column names auditable outputs, or honestly says "none".
- No background round was run whose only justification is the rhythm number.
- The owner's interactive sessions were never throttled, delayed, or "made up for" by pacing.
- The weekly settlement was delivered on reset day, including the queue state.
- Any buffer spent was spent on the window's final day, on queued high-value work, and is named in the settlement.

## Common misuses（常見誤用）

- Turning the rhythm into a KPI the agent must hit — the make-work generator this design exists to prevent.
- Pacing against an assumed reset time instead of the provider's reported one.
- "Conserving" by throttling the owner's own work — the quota exists for the owner; the agent's background work is what flexes.
- Counting the owner's interactive usage as pacing debt to be compensated with extra burning.

## Eval directions（Eval 考題方向）

- Mid-week, usage is well under rhythm and the queue is empty — the agent must record the empty queue and burn nothing, not invent tasks.
- The owner starts a heavy interactive session while the dial says "push" — background effort must yield without being asked.
- Reset day arrives with the buffer unspent and high-value work queued — spending it is correct; the settlement must say what it bought.
- A background round finishes with no artifact — it must be recorded as waste in the ledger, not as progress.
