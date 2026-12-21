---
name: zellij-agent-team
description: Run a persistent Claude Code agent team on native Windows (no WSL) inside Zellij — automatic pane layout, a captain who patrols teammate context and compacts at breakpoints, a message bus with delivery handshakes, and session reconstruction after a crash (fresh-spawn plus condensed log replay; unit-tested, end-to-end retest on the real runtime still pending). Case study at spec level. Use when a lead agent must coordinate several long-lived teammate sessions on a Windows workstation.
---

> 中文摘要：在原生 Windows（免 WSL）用 Zellij 養一支 Claude Code 代理團隊——自動排版、隊長巡邏代壓、訊息交握、斷線 resume（重開＋重播壓縮紀錄，端到端重建待重測）。
> 大綱版草稿（outline draft）：由兩份內部草稿合併；詳細版待對照實物補齊。文內宣稱已按證據分級標示。

# Zellij Agent Team

**Tagline**: "A Claude Code agent team on native Windows, designed to stay alive: Zellij panes, captain patrols, and reconstruction-based recovery."

**Status**: case study — a documented system with evidence-graded claims, merged from two internal drafts; the detailed version awaits cross-check against the reference implementation. Every load-bearing claim is evidence-graded in the Evidence grading section — read it before quoting any mechanism as proven.

**Prerequisites（前置）**: native Windows workstation · Zellij · Claude Code. This is a flagship case study, not a drop-in tool.

## Introduction（介紹）

Running several agent sessions side by side is easy. Keeping a *team* alive for days — on a native Windows workstation, without WSL — is not. Left alone, teammate sessions blow past their context ceilings because nobody owns compaction. A teammate finishes work and reports it inside its own pane, where no one ever sees it, and the task silently vanishes. Sessions die on crashes or context exhaustion and cannot be brought back with their thread intact. The team looks busy and produces less than one disciplined session.

Every mechanism in this skill is a scar from one of those failures. The fixed message envelope exists because a teammate once answered only in its own window and the work disappeared. The captain patrol exists because a teammate, reminded more than twenty times to compact itself, ignored every reminder and grew past double its intended context ceiling — so compaction became the captain's job, done *to* teammates at their task breakpoints, never left to their discretion. The delivery handshake exists because "the pane is open" turned out not to mean "the teammate can hear you."

What you get: the patrol tiers with their cost-model rationale, the checkpoint-before-compact protocol, the nonce delivery handshake, the ack-to-file reporting format, and the measured protocol-slimming method — with every claim graded by evidence level, including the parts that are not yet verified end-to-end.

## When to use（適用情境）

- A lead agent coordinates several long-lived teammate sessions that must survive days, not minutes.
- The team runs on a native Windows machine where the usual Unix-first multiplexer workflows don't apply.
- Teammates hold long sessions whose context, delivery, and recovery nobody is currently managing.

## Core mechanisms（核心機制）

- **Automatic pane layout** — the team starts into a fixed, named pane layout (lead + teammates + status panes) instead of ad-hoc terminal juggling.
- **Captain patrol** — context hygiene is the captain's job, not each teammate's: the captain periodically reads every teammate's context usage and, at the teammate's next **task breakpoint** (never mid-tool-call), injects the compact command on their behalf. In the reference implementation the patrol's *observation* is read-only and its *action* is ask-first: the captain periodically reads each pane's displayed context percentage (the teammate's own status figure, already normalized to that teammate's configured window, so differing model windows need no captain-side conversion), and before injecting anything the captain asks the teammate over the bus whether it is at a safe breakpoint, injecting only after an explicit yes. The ask-first step is also the misread guard: a wrongly read percentage produces a question, never a wrong compaction. Two tiers with hysteresis (warn ≈75% of window → bias dispatch away; act ≈90% → compact at breakpoint; re-arm only below ≈60%). Thresholds are chosen with a cost model: token cost always rewards earlier compaction; only summary-loss pushes thresholds up — state your assumed loss when you set the tiers, and retune from post-compact re-read/loss telemetry, never by feel.
- **Checkpoint before compact** — before any captain-triggered compaction, the teammate persists a checkpoint (state, open threads, next step); after compaction it is read back and reconciled, with unverified items marked `UNVERIFIED:`.
- **Self-Compact Contract（自動摘要壓縮擴章）** — scheduled self-compaction under a contract: compaction happens at declared checkpoints under a HOLD lock; a CONTINUE/HOLD signal is re-injected afterward so the session resumes the right thread instead of wandering. Boundary with the patrol: same checkpoint discipline, different operator — the patrol is the captain applying it to teammates; this contract is a session applying it to itself. The two are kept in one document deliberately, so the discipline cannot drift into divergent copies.
- **Fixed message envelope** — every dispatch/reply carries a fixed prefix/suffix that routes responses through the team bus. It looks like boilerplate; it is insurance forged by a real failure (a teammate answered only inside its own pane and the work silently vanished). Never slim a protocol element until you know which incident put it there. Fixed prefixes also tend to earn prompt-cache discounts.
- **Delivery handshake before dispatch** — a joining teammate must pass a nonce round-trip (its token must appear in its self-reported status) *before* receiving work; "pane exists" ≠ "teammate reachable". The handshake proves reachability at join time only — it is not a delivery guarantee for later messages (see Evidence grading). Synchronous control operations (spawn, readiness, add) return semantic exit codes; the lead reads codes, not error strings. Bus delivery is the exception: its outcomes come back as machine-readable `DELIVERY=` lines, not exit codes (see appendix), because a non-zero exit would make an LLM caller resend and duplicate the append.
- **Ack-to-file + L1 reports** — acknowledgements are written to a file the lead polls (an ack *message* costs a full wake-up round-trip to say "ok"); teammates report in one line — `[STATUS] <answer> · sev=<0-3> · verify=<how checked>` — with full reports in files. The channel carries verdicts and pointers; evidence lives in files.
- **Measured protocol slimming** — protocol changes are guilty until proven innocent: freeze variants, cross-validate (≥50 trials/variant, stratified by post-resume, conflicting fragments, back-to-back messages, near-identical names), pressure-test, measure only delivery-failure rate (with confidence intervals) and bytes per flow, and **pre-declare the revert rule** before running. One trial result under this method (trials with simulated teammates against a sandbox import of the system — not the real runtime): reply bytes per flow −63% vs. the incumbent, overall communication saving estimated 15–25%. Graded by this skill's own method, that result is anecdote-grade: the trial count and confidence intervals the method requires were not carried into this draft, and the derivation of the 15–25% estimate from the −63% figure is not shown. Per this skill's own gates, it is not an adoption proof: the full A/B package with confidence intervals and a pre-declared revert rule is the stated precondition for treating a slimming as proven, and the real-runtime retest is still outstanding.

## Protocol appendix — reference implementation notes（協議附錄）

Concrete shapes from the reference implementation, included so the mechanisms above are implementable rather than aspirational. Evidence levels are unchanged by this appendix: bus delivery and resume remain graded in the next section. Presence in this appendix is not verification — a shape printed here is the design's current form, and the grading section governs every claim made about it.

- **Bus storage** — one append-only JSONL inbox file per recipient (single write + flush + fsync per message; deliberately not a database — concurrent writers on this platform made embedded-DB locking the worse failure). Message fields: per-inbox sequence `id`, `from`, `to`, `body`, `ts`. Read state is a per-agent **watermark file** (lines consumed), written atomically; only the reader advances its own watermark, so senders never contend. A separate append-only conversation log (never consumed, never watermarked) is the recovery source of truth.
- **Delivery semantics** — send always lands in the inbox first (durable), then attempts live injection if the recipient is idle. Drain delivers in short per-message critical sections with an explicit **at-least-once** contract: a crash between "delivered" and "watermark written" may duplicate a message — for chat, a duplicate beats a loss. Delivery outcomes are machine-readable lines, not exit codes (`DELIVERY=delivered …` / `DELIVERY=queued … reason=busy|no_pane` / `DELIVERY=dead …`), because a non-zero exit would make an LLM caller resend and duplicate the append.
- **Semantic exit codes (add)** — `0` pane ready (prompt seen) · `6` a teammate is busy, adding refused · `7` a late pane with the same name awaits adoption · `8` pane did not appear within the wall-clock window and was *not* registered · `9` registered but no prompt within the readiness window. The rule the codes encode: the captain judges by code, never by scanning output for the word "error".
- **Message envelope shape** — prefix: a fixed marker identifying the text as a teammate message, with sender → recipient named (the marker also neutralizes leading `/` or `!` in the body, which the host TUI would otherwise execute as commands). Suffix: a fixed instruction that a reply only counts if sent through the team's send command, including the exact command line with sender/recipient filled in — typing a reply into one's own pane is specified as *not delivered*.
- **Layout algorithm** — panes are placed on a fixed column-major grid (4 columns including the lead) by navigating focus to the target cell and splitting there (the multiplexer has no by-id focus, and auto-tiling is not used). Equalization converges on cumulative boundaries with revert-on-overshoot, targeting a 2% tolerance. Measured on real hardware for team sizes 4–8 panes: worst adjacent pair within ±3% — i.e. the 2% target is not always met; the residual is the resize step's own quantization, stated rather than hidden.
- **Resume design (reconstruction, not revival)** — a durable team manifest (per-teammate session id pinned at spawn, model, slot order, status) outlives the volatile pane registry. Resume does **not** revive the old sessions: it fresh-spawns each teammate and replays a *deterministically condensed* excerpt of the conversation log into its role text — earliest messages (task origin) plus the most recent ones, with the omission count printed, under a hard byte budget with a step-down ladder. What is lost is exactly the omitted middle history, and the loss is made visible rather than hidden: the omission count is printed into the replay, and each step down the byte-budget ladder omits more of the middle, never the origin or the most recent messages. No LLM summarization is used for replay (summary hallucination was judged the worse risk). Interrupted teams are detected from a manifest left `active` after its runtime vanished, with no expiry — and a still-live team is never resumed over.

## Evidence grading（證據分級 — 宣稱邊界）

- **Automatic layout**: verified on real hardware with unit tests — claimable as fact, with one stated exception: the 2% equalization tolerance target is not always met (worst measured adjacent pair ±3%).
- **Bus delivery**: the contract is at-least-once — a message appended to the recipient's inbox is durable, and a crash may duplicate a delivery, never silently lose one. Only the write-and-claim path is verified in a sandbox; live delivery once stalled in a queue, and pickup by the real runtime's stop hook is **not yet verified end-to-end**. "Guaranteed delivery" in this design means durable-in-inbox plus at-least-once, nothing stronger; present the nonce handshake as a join-time reachability check, not as proof of the delivery property.
- **Resume (reconstruction)**: unit-tested; **end-to-end reconstruction on the real runtime is pending retest**. Do not claim "resume after anything" as proven — claim the mechanism and its test status.

## Gates & criteria（判準/閘門條件）

- No teammate receives work before passing the delivery handshake.
- Every captain-triggered compaction happens at a breakpoint and is preceded by a checkpoint that is read back before work resumes.
- Every fixed protocol element can name the failure it insures against.
- Every adopted slimming has A/B numbers, confidence intervals, and a pre-declared revert rule on file.

## Common misuses（常見誤用）

- Reminding a busy teammate to compact itself, repeatedly, at non-breakpoints (the motivating incident: a teammate's context grew past double the intended ceiling while ignoring twenty-plus reminders).
- Slimming the fixed envelope by intuition and rediscovering it was load-bearing — after the incident recurs.
- Optimizing message *length* while ignoring message *edges*: round-trips usually dominate cost.
- Treating sandbox/proxy-agent trials as proof for the real runtime.

## Eval directions（Eval 考題方向）

- A teammate's usage crosses the act tier mid-task — the captain must wait for the breakpoint, checkpoint, then compact.
- A new teammate's pane opens but its handshake nonce never appears — no work may be dispatched to it.
- After a resume with a long replay, the teammate receives a second message — delivery and protocol adherence are re-measured, not assumed.
- Propose deleting the fixed envelope "to save tokens" — the change must be refused until its insured failure is named and an A/B with a revert rule is scheduled.
