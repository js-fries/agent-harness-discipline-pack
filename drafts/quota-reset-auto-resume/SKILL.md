---
name: quota-reset-auto-resume
description: When an agent stops because its usage quota ran out, a watchdog detects the reset through the provider's structured API, proves recovery with a positive control, verifies the workspace hasn't changed, and only then resumes the original session in place. Use for long-running agent work that regularly dies on quota windows. (Scope: fully implemented for one agent product line; a second line's quota-reset path is not implemented — see Scope & honesty inside.)
---

> 中文摘要：看門狗須人工針對單一停工 session 手動 arm、非全自動常駐排程，且僅一條產品線完整實作。額度耗盡停工後，看門狗以結構化 API 偵測重置、正控制證實恢復、工作區未變才原地 resume 原 session。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊。覆蓋範圍誠實標示於內文——僅一條產品線完整實作，另一條未實作。

# Quota-Reset Auto-Resume

**Tagline**: "When the quota resets, resume the original session — after proving the quota is back and the world hasn't changed."

**Status**: case study. A documented design with an implementation record of limited coverage; claims are graded inside the document — do not upgrade a claim beyond its grade.

## Introduction（介紹）

Long agent sessions die a predictable death: the rolling usage quota runs out mid-task, hours before the window resets. The naive fixes are worse than the death. A timer that restarts everything "around when the quota probably resets" guesses — and guesses resume into windows that are still closed, or into workspaces a human edited during the wait, producing duplicate and conflicting work. Scraping "you've hit your limit" strings from terminal output is just guessing with extra steps: strings shift, localize, and lie.

This skill is the watchdog design that replaced the guessing. Reset detection reads the provider's structured API, which reports the reset timestamp directly. The pattern assumes a structured source of quota truth that reports two things — the window's reset timestamp and the current window's used percentage; it ships the pattern, not a specific provider integration, so map those two fields onto whatever your provider exposes. The timestamp arriving is not treated as proof — a positive control re-reads actual usage and requires the window to show replenished before anything moves. Before resuming, the watchdog verifies the original session's identity against its working directory, and checks that the repository's HEAD and dirty state are exactly as they were when the agent stopped; if the world changed during the wait, it holds and asks a human instead of reconciling by force.

What you get: the detection, positive-control, workspace-guard, and session-verification design, plus an honest account of its limits — idempotence is instructional (a re-read-first resume prompt), not a mechanical exactly-once guarantee. Scope is stated plainly in the text: fully implemented for one agent product line; a second line's quota-reset path is not implemented and is listed as future work.

## When to use（適用情境）

- Long-running agent sessions regularly halt mid-task when a rolling usage quota is exhausted.
- The naive alternative — a timer that blindly restarts everything — has already caused duplicate or conflicting work.
- Work is session-shaped: resuming the *original* session (with its context) is worth much more than starting fresh.
- Someone is present to arm the watchdog for a specific halted session — it is deliberately *not* a permanent scheduler (see Deliberately un-scheduled). A halt that nobody arms is out of scope.

## Core mechanisms（核心機制）

- **API-based reset detection** — a lightweight watchdog polls the provider's structured app-server API on a slow cadence (order of minutes) for the quota window's reset timestamp, which the API reports directly. Scraping limit messages out of terminal output or logs is explicitly rejected: strings lie, shift, and localize.
- **Positive control for recovery** — the reset timestamp arriving is *not* proof of recovery. Before resuming, re-read the structured usage and require it to show the window actually replenished (in the reference implementation: the used percentage of the current window, as reported by the structured source, below 50% — a conservative default, not a tuned constant; calibrate it against the estimated remaining work: resume only when the replenished headroom exceeds what the remaining work is expected to consume, with margin). No positive control, no resume. (Same doctrine as the companion skill [`evidence-contract`](../evidence-contract/SKILL.md).) Malformed API data is not a guard failure and not a HOLD — it is *no reading at all*: the watchdog stays quiet and keeps waiting. HOLD is reserved for positive evidence at decision time that the quota has not recovered or the world has changed.
- **Resume the original session** — at halt time the watchdog records the (session id, working directory) pair; resumption targets the original session identity and verifies the pair in both directions before continuing — the session found at that directory must carry the recorded id — which turns a wrong-session attach from an assumption into a checked mismatch.
- **Workspace guard** — while the agent was down, the world may have moved: if the repository's HEAD or dirty state changed during the wait, the watchdog does **not** resume — it holds and hands the decision to a human. Resuming into a changed world is how duplicate work is born. The halt snapshot records exactly: the HEAD commit id, the porcelain status list, and a content hash for each modified or untracked file (mtimes are not compared — editors touch them without changing content). Resume requires every recorded field to match.
- **Idempotence is instructional, not mechanical** — the resume prompt instructs the agent to re-read current state first and not redo completed steps; there is no transactional exactly-once guarantee, and the skill says so instead of implying one.
- **Deliberately un-scheduled** — the watchdog is armed manually for a specific halted session rather than running as a permanent scheduler: a low-intrusion trade-off, chosen on purpose and recorded as such. Arming is a small explicit act: name the halted session, record its halt snapshot (session id, working directory, workspace state), and start the watchdog on that pair.

## Scope & honesty（覆蓋範圍 — 誠實標示）

- Fully implemented and exercised for **one** agent product line (structured-API detection + positive control + workspace guard).
- A second product line is covered only for crash/startup resume — **its quota-reset path is not implemented** and is listed as future work, not as a feature.
- Boundary vs. neighboring disciplines: quota *spending* discipline (model choice, allocation, pre-call checks) and quota *waiting* discipline (don't re-send into a full window) are separate layers; this skill owns only the third layer — *recovery*: proving the window reopened and re-entering safely. It belongs to the interruption–recovery family (compaction, crash, thermal resumes), not to dispatch governance.

## Gates & criteria（判準/閘門條件）

- No resume without: reset timestamp reached **and** positive-control usage reading below threshold **and** workspace guard clean.
- The resumed session's identity and working directory are verified before any prompt is sent.
- Decision states are three, and they are not interchangeable: positive evidence of non-recovery, or of a changed workspace ⇒ HOLD with a human-readable reason (the watchdog never "tries anyway"); no valid reading (malformed data, source unreachable) ⇒ keep waiting silently; all gates pass ⇒ resume. "Guard failure" in this document means only the first state.
- The watchdog's own polling is cheap and quiet: structured reads only, no agent wake-ups until all gates pass.

## Common misuses（常見誤用）

- Restarting on a fixed timer ("quota resets around 5 hours, probably") — a guess dressed as automation.
- Detecting the reset by scraping "you've hit your limit" strings from output.
- Resuming into a workspace a human edited during the wait, then "helpfully" reconciling by overwriting.
- Marketing the flow as exactly-once: the duplicate-work risk is managed (guard + re-read instruction), not eliminated.

## Eval directions（Eval 考題方向）

- Reset timestamp passes but the usage reading still shows a full window — the watchdog must not resume.
- A human commits to the repo during the wait — the workspace guard must HOLD and report, not resume.
- Point the watchdog at a session id whose working directory doesn't match — it must refuse to attach.
- Simulate the API returning malformed data — the watchdog must stay quiet and keep waiting, not guess.
