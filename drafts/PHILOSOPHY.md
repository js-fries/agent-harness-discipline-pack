# Harness Philosophy

> 中文摘要：全包宣言文件（非技能）——引進預設 Reject/Absorb、背景零打擾、工具優先序、外部研究政策。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊。本文件為技能包的 PHILOSOPHY 文件，不計入技能清單。

**Working name**: `harness-philosophy` — the pack's working constitution (an outline draft, amended by cross-check against the reference system); the skills are its case law.

**Status**: outline draft. The detailed version is pending cross-check against the reference system.

## Why this file exists（定位）

The skills in this pack each encode one discipline. This file holds the cross-cutting stances that produced all of them — too broad to be a skill, too load-bearing to leave implicit. It is a manifesto with mechanisms attached, not a set of procedures.

## Signature principles（招牌原則）

The pack in ten lines. Each principle is stated at slogan density — one line, then one paragraph. The load-bearing principles were forged by real failures, not adopted from a poster; this file does not retell the incidents — where an origin matters to trusting a principle, its linked skill tells it in de-identified form. The four deep principles that follow this chapter elaborate several of them (Deep 1 expands Signature 7; Deep 2 expands Signature 5; Deep 3 and Deep 4 have no signature line); the skills are where they become mechanisms.

**1. Huge system, precise strikes, lean tokens.（龐大的系統，精準的打擊，精簡的 token）**
Build the system as large as the problem demands — then make every action surgical and every token earn its place. Scale lives in the inventory (skills, memory, mechanisms on the shelf); economy lives in what is actually loaded, sent, and said. A harness that is small because it is afraid is under-built; a harness that loads everything it owns into every turn is bankrupt. The operational test is at load time: scale is counted in the inventory, economy is counted per turn — what was loaded, sent, and said. A component that cannot name the per-turn cost it imposes has not earned its place.

**2. No green without proof.（無證據，不判綠）**
"No error" is not a pass, "0 hits" is not "does not exist", and a number from an uncalibrated ruler is not a result. Every claim carries the evidence that would let someone else re-judge it, and every measuring tool proves it can measure — positive and negative controls — before its readings are believed. See `evidence-contract`.

**3. Rules are forged by incidents.（事故鍛造）**
A failure once is data; the same failure twice earns a rule. Every standing rule names the incident that put it there, and every new check must first go red on a real historical failure before it may enforce anything — a gate that has never caught anything is decoration. Never slim a protocol element until you know which accident it insures against. See `failure-trace-learning` and the Red-Light Admission rule in `evidence-contract`.

**4. Read the state first — and let it veto.（狀態先行）**
Before acting on anything outside yourself, read the current state from its source of truth — not from a summary, not from memory — and let what you read reshape or cancel the action. A missing precondition is a named stop (`NEEDS_CONTEXT`), never a hole filled with a plausible guess. See `state-first-preflight`.

**5. Silence is the success signal.（沉默即成功訊號）**
Background work does not knock, pop up, or narrate itself. Audits report only what is new against a frozen baseline and are silent when clean; loops that find nothing say nothing. Noise is not thoroughness — an alert channel that cries routinely trains its human to ignore the one alert that matters. See Principle 2 below.

**6. Dialogue is the price of automation.（對話是自動化的代價）**
Agent-to-agent communication costs tokens, and that cost is not waste — it is the price of a real automation loop. The alternative to agents talking is the human carrying messages between them, and a human message-porter is not automation. So the work is to make dialogue *cheaper* (short codes, ack-to-file, one-line reports), never to eliminate it. The techniques are graded, not proven, in `zellij-agent-team`'s evidence section; the stopping rule is Principle 1's — when a loop's dialogue costs more than the human doing the task, the loop has failed its purpose and is redesigned or retired. See `zellij-agent-team`.

**7. Intake defaults to Reject.（引進預設拒絕）**
Every candidate tool, skill, or mechanism is rejected by default; what survives is usually absorbed — its one valuable mechanism re-implemented in house style — not adopted whole. Resident net growth stays ≈ 0: a new resident mechanism names what it retires. See Principle 1 below.

**8. The measured never calibrates the ruler.（被評者不校準量尺）**
Whoever is being scored does not tune the rubric, pick the calibration samples, or edit the eval. A gate with no calibration log is uncalibrated and its verdicts are advisory only, no matter how confident they sound. Boundary with Principle 2: Principle 2 governs whether a measurement is believed at all (controls, a tool proving it can measure); this principle governs *who may hold the calibrating hand* when the measured party has an interest in the reading — the independence of the calibrator, not the validity of the calibration. See `evidence-contract`.

**9. Deadlocks are settled by tests, not by the user.（僵局不丟使用者）**
When two judgments disagree about a measurable fact and argument is exhausted, the smallest decisive experiment decides (an experiment is a measurement with an intervention); if no experiment is feasible, compare measurements; then fall back to a pre-agreed conservative default. Escalating such a tie to the user as a coin flip converts the human into the integration layer the system exists to replace. Scope limit: this governs disagreements about facts. Disagreements about values, risk appetite, or what the user wants are not deadlocks to settle by experiment — those belong to the user, and escalating them is the correct move, not a failure of the loop. See `cross-family-advisor`.

**10. Convergence, not synchronization.（收斂而非同步）**
Two development lines that cannot stay in sync do not pretend otherwise. Work against frozen snapshots, ship patches with quantified reports, apply item by item with native validation, and let local state win every conflict by rule. See `snapshot-patch-convergence`.

## Principle 1 — Intake defaults to Reject / Absorb（引進與瘦身紀律）

- Every candidate tool, skill, or mechanism is **rejected by default**. The burden of proof is on the addition, not on the status quo.
- What survives review is usually not adopted whole but **absorbed**: the one valuable mechanism is extracted and re-implemented in the house style; the rest is discarded.
- **Resident net growth ≈ 0**: a new resident mechanism must name what it retires or absorbs. A harness that only grows eventually collapses under its own context weight.
- Retirement is atomic: when a mechanism is replaced, the old one is removed in the same change — no zombie rules, no "deprecated but still loaded".

## Principle 2 — Silent background work（背景零打擾）

- Background automation must never steal the foreground: no popups, no focus theft, no notification noise for routine operation. If it can be done from the command line in the background, it must not be done in a GUI in the foreground.
- The mechanical companion of this principle is a spawn gate: background processes are launched without visible console windows, enforced by a hook (see `defensive-hooks`), not by hoping each script remembers.
- Silence is the success signal: a healthy background system is one the operator forgets exists, except for its scheduled reports and its genuine alerts.

## Principle 3 — Tool priority order（工具優先序）

- Reach for tools in a fixed order: dedicated connected tooling first, then an existing skill, then the platform's native helpers, and only lastly a hand-written script.
- Writing a new script to do what a maintained tool already does is a defect, not craftsmanship — it creates an unmaintained private fork of a solved problem.
- The order is a default, not a religion: deviations are fine when recorded with their reason.

## Principle 4 — External research policy（外部研究政策）

- Stand on shoulders in a fixed order: practitioners' published experience first, official guides second, code repositories last.
- Research that cannot change a decision is not run; every research task names the decision it feeds.
- Findings enter the harness only through the same intake gate as tools (Principle 1): absorbed as mechanisms, not pasted as inspiration.

## How the principles show up in the skills（與技能的關係）

- Intake discipline → the registry and budget rules in `mcp-on-demand`; the promotion gates in `failure-trace-learning` and `memory-governance`.
- Silent background → the spawn baseline in `defensive-hooks`; the offline-pause restraint in `state-first-preflight`.
- Tool priority → the gateway stages in `mcp-on-demand`; the routing defaults in `skill-routing-engine`.
- Research policy → the evidence standards in `evidence-contract`; the adoption ledger in `cross-family-advisor`.

## Anti-principles（明確不做的事）

- No growth without retirement. No foreground noise from background work. No hand-rolled replacement for a maintained tool without a recorded reason. No principle without at least one mechanism that enforces it — an unenforced principle is a wish, and wishes are not infrastructure. (The enforcing mechanism for each stance is named in "How the principles show up in the skills" above; a stance whose mapping names no mechanism fails this test and must be cut or demoted to a preference.)
