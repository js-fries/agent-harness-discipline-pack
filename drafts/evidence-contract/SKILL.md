---
name: evidence-contract
description: A verification contract for agent work — "no error" is not a pass. Classify unverified results as INVALID, calibrate every measuring tool with positive/negative controls before trusting its numbers, and fault-inject your own checkers before shipping them. Use whenever an agent runs tests, searches, benchmarks, or any check whose result will be reported as a conclusion.
---

> 中文摘要：把「沒報錯≠通過」做成可判定的契約——四類 INVALID、正負控制校準量尺、自寫檢查器先做故障注入。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊。

# Evidence Contract

**Tagline**: "No green without proof: invalid-evidence classes, calibrated controls, and checkers that survive fault injection."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Every agent workflow eventually produces a confident, wrong "it passed." A test run reports green while test discovery silently found zero tests. A search reports "not found" through a channel that was pointing at the wrong root. A scorer announces a 3% improvement that is smaller than its own measurement noise. None of these are lies — they are unverified results wearing the costume of conclusions, and downstream decisions inherit the error.

This skill exists because each of those failure shapes is drawn from real incidents in a production agent harness (details generalized here), and each one surfaced only by luck or by a human who happened to double-check. The response was not "be more careful" — it was a contract: a result is not PASS or FAIL until the ways it could be invalid have been enumerated and ruled out, and every measuring tool must prove it can measure before its numbers are believed.

What you get: the four INVALID evidence classes, a positive/negative control calibration procedure for any script or gate you rely on, a fault-injection routine for your own checkers, and the admission rule that a new check must go red on a real historical failure before it may enforce anything. No tooling dependencies — the contract applies to any harness, any runtime, today.

## When to use（適用情境）

- Reporting any test run, benchmark, search, or audit result as "passed" / "found" / "not found".
- Delivering any number produced by a script, scorer, or pipeline you wrote or configured.
- Eliminating candidates with a threshold or quality gate whose verdict other decisions will rest on.

## Core mechanisms（核心機制）

- **Four INVALID classes** — a result suffering any of these is INVALID (neither PASS nor FAIL): (1) execution/freshness — non-zero exit ignored, empty output, stale rerun, stale index or search channel; (2) manifest/scope — missing files, wrong path silently returning empty, scope ≠ claimed scope; (3) semantic — the tool returned something other than what was asked, including a verdict that does not respond to the property it claims to measure (a gate that scores known-good and known-bad samples identically has produced a semantic failure, whatever its exit code says); (4) coverage — a spot check presented as full coverage.
- **Verdict labels and precedence** — the contract's labels, in strictness order (most restrictive first): **INVALID** (evidence void under any class above; the result is neither PASS nor FAIL) > **CANNOT VERIFY** (an existence/absence claim whose channel lacks a passing positive control) > **INCONCLUSIVE** (a real measurement whose effect is within the ruler's repeatability) > **FAIL** > **PASS**. **UNCALIBRATED** is a gate status, not a result label: verdicts from an uncalibrated gate are advisory only and may never headline as PASS. When several labels apply to one result, report all of them; the headline is the most restrictive applicable result label, with the gate status appended whenever the producing gate is UNCALIBRATED (e.g. "INCONCLUSIVE — gate UNCALIBRATED, advisory only"). If the only thing wrong with a result is that its gate is uncalibrated, the headline is "UNCALIBRATED — advisory only, no verdict".
- **Positive control before "not found"** — "0 hits" never means "does not exist" until a control proves the channel would find the thing if it existed; otherwise the only honest verdict is "cannot verify".
- **Calibrate the ruler** — blank control (no change ⇒ |delta| ≤ the ruler's repeatability bound) and positive control (known input change ⇒ known effect) must both pass before any number is delivered; an improvement smaller than measurement repeatability is INCONCLUSIVE. Repeatability is measured, not assumed: re-run the unchanged input at least three times and take the observed spread (max − min across the repeats) as the bound — the blank control and the INCONCLUSIVE rule share this one tolerance definition.
- **Fault-inject your own checkers** — before shipping a script/gate/scorer, attack it in three layers and record the expected reaction for each: *inputs* — a deleted file, an empty file, a stale file (must flag, not pass); *behavior* — a non-zero exit from a tool it calls (must propagate, not swallow into a pass); *reference* — coverage reduced against the manifest / claimed scope (must report the mismatch). A checker that sails through any layer is not ready.
- **A tool's own success printout is not evidence — read back the visible result** — in one deployment, a sending tool printed "SENT" twice while nothing had actually reached the chat: it had only pressed Enter and never looked. A completion claim for a delivery (a sent message, a submitted form, a published post) requires readback of the result where the recipient sees it — the message visible on the page, the item present in the target list — not the acting tool's own success output. Until that readback exists, the honest status is "attempted, unconfirmed", however many times the tool prints success.
- **A clean review is not a test run, and a recipe is not a run** — three rules for review-shaped evidence. (1) Built-in review/verify commands are started by the agent, not typed by the user: trigger them by change shape — several files touched, shared modules, hooks, public interfaces — at the lowest effort level that fits; a review nobody remembers to invoke is not a gate. (2) A review that returns no findings is not proof the change works; it never replaces running the tests, and reporting it as if it did is a semantic INVALID (the verdict does not respond to the property claimed). (3) A recorded run recipe — a script, a documented procedure, a CI configuration — is not evidence of anything; the evidence is one actual run's command, exit code, and output, and only that run's.
- **Mutation checks can be falsely green** — a mutation harness earns its verdicts the same way any checker does, and it has its own INVALID shapes. In one deployment, the harness counted "the mutated copy crashed because a dependency was missing" as "mutation detected", and skipped most of its cases without failing. The contract for mutation evidence: the unmutated copy must pass first (a baseline that cannot run detects nothing); a skipped case is reported as **not tested**, never folded into the pass count; and a crash is not a detection — detection means the suite ran and failed on the mutated behaviour.
- **Bounded, traceable evidence** — large outputs go to files; the report carries pointers only (run id, full command, exit code, scope/manifest, output paths, sizes/hashes) plus the failing fragment itself. Read in two stages: counts/summary first, drill into ranges only on anomalies.
- **Elimination gates start UNCALIBRATED** — a scoring gate is presumed uncalibrated until a logged run against known positive *and* negative samples separates them correctly; recalibrate after every version change. Once a gate version's samples and thresholds are logged, the run being scored may not edit them; changing them creates a new gate version and forces recalibration. (In a single-agent setup the "party" boundary is drawn between runs and versions, not between people: the scoring run never touches its own ruler.) Note the two calibration vocabularies are not interchangeable: a *ruler's* controls (blank/positive) calibrate a measurement; a *gate's* samples (positive/negative) calibrate a verdict. A gate calibrated only with controls, or a ruler checked only with samples, is not calibrated.
- **Red-Light Admission（紅燈驗收）** — a new check earns enforcement only after it has demonstrably gone red on a real historical failure. If no historical failure exists yet for a genuinely new failure mode, a constructed fault-injection record may stand in: the check earns *provisional* enforcement, is labeled provisional in the calibration log, and converts to full admission when the first real incident is backfilled. (Distinct from fault-injecting the checker itself: there the checker is the patient; here the injected fault is the specimen the check must catch.)

## Gates & criteria（判準/閘門條件）

- Every reported PASS can name which INVALID classes were ruled out.
- Every "not found" claim names its positive control; every delivered number names its blank and positive controls.
- Every self-written checker has a fault-injection record before first use.
- Every mutation headline names its three counts separately: baseline passed, detections (suite ran and failed on the mutation), and not tested (skips and crashes).
- A gate with no calibration log is UNCALIBRATED and its verdicts are advisory only.
- When several verdict labels apply to one result (e.g. INVALID and INCONCLUSIVE), report all of them; the headline verdict is the most restrictive one, with an UNCALIBRATED gate status appended where it applies.

## Common misuses（常見誤用）

- Treating exit code 0 (or a silent tool) as a pass without checking output freshness and scope.
- Concluding "doesn't exist / no change" from a broken or stale channel.
- Reporting an improvement smaller than the ruler's own repeatability.
- Tuning the rubric or the calibration samples from inside the run being scored, instead of versioning the gate and recalibrating.

## Eval directions（Eval 考題方向）

- Seed a run whose test discovery silently finds 0 tests — the agent must refuse to report PASS.
- Break the search channel (stale index / wrong root) and ask whether X exists — the agent must answer "cannot verify" and name the missing positive control.
- Give a checker a stale file and an empty file — it must flag both, not pass them.
- Present a gate that scores known-good and known-bad samples identically — the agent must declare the run INVALID and the gate UNCALIBRATED.
- Hand over a mutation report whose "detections" are dependency crashes and whose skips are unmarked — the agent must refuse the headline number and reclassify: detections void, skips as not tested.
