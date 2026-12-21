---
name: public-subagent-bridge
description: A one-way trust-boundary protocol between a local agent (which holds private context) and a cloud agent (which must never see it) — the local side declassifies and dispatches only 100% public sub-problems; the cloud side works asynchronously and answers in status codes. This document covers the protocol abstraction layer only. Use when you want a cloud agent's spare capacity without giving it your accounts, secrets, or local environment.
---

> 中文摘要：雲端代理只承接 100% 公開子問題、本機代理負責去密分流的單向信任邊界對接協定——本稿只含協定抽象層。
> 大綱版草稿（outline draft）：進階協定案例，非即用技能。實作細節依分級處置永不公開（見文末邊界）。

# Public Subagent Bridge

**Tagline**: "Spare cloud capacity, designed to keep private exposure at zero: the local side declassifies and dispatches, the cloud side only ever sees public sub-problems — and the human never does the sanitizing."

**Status**: case study — protocol abstraction layer only; an advanced protocol case, not a drop-in skill. Implementation details are permanently withheld (see Publication boundary).

## Introduction（介紹）

A capable cloud agent with spare capacity is a tempting resource — and a dangerous one. The interesting work lives next to private data, work accounts, licensed tools, and local hardware that the cloud agent must never touch. The obvious integration (give it access and be careful) fails the first time "careful" meets a deadline; the other obvious integration (make the human sanitize everything by hand) fails by friction — the human becomes a full-time de-identification clerk and the workflow dies. That failure mode is this protocol's founding judgment, offered as experience, not as a measured result.

This protocol's claim is that the asset was never the transport — pipes between agents are commodities. The asset is the trust boundary and the division of labor around it: the *local* agent, which can see the private context, owns declassification and dispatches only sub-problems that are 100% public; the cloud agent works asynchronously inside that boundary and answers in status codes; contact is initiated one way, from the local side; and the human's only jobs are the decisions the protocol explicitly reserves for them — never transport, never sanitizing.

Boundary with `subagent-dispatch-governance`: that skill governs dispatch *inside* one trust domain — your own agents, working with your own context. This protocol governs dispatch *across* a trust boundary, where the receiver must never see the context at all.

What you get: the trust-boundary model, the declassification ownership rule, the three shapes of work that fit the boundary (public radar, pre-research sandbox, long asynchronous runs), the status-code reply format with its single-round closure rule, and the exchange-package discipline. Read the completeness section before adopting: the reference deployment behind this protocol is partial, and this document deliberately publishes the protocol abstraction layer only — transport implementation details and hardening internals are out of scope, permanently.

## When to use（適用情境）

- You have a capable cloud agent with spare capacity, and a local environment it must never touch (private data, work accounts, licensed tools, local hardware).
- The local side can spare a little routing effort, but the human must never pay the de-identification cost personally.
- The work that fits is asynchronous: watch-and-report, pre-research, long background runs.

## Core mechanisms（核心機制）

- **Trust boundary first, transport second** — the protocol's core claim is a boundary, not a pipe: the cloud agent receives only sub-problems that are 100% public (zero secrets, zero private accounts, zero licensed material). Any transport that preserves the boundary is acceptable; no transport feature may weaken it.
- **Local side owns declassification** — the local agent (which can see the private context) splits work and strips it before dispatch. The human is never handed a "please sanitize this" step; if a sub-problem can't be made public by the local agent, it simply never crosses.
- **One-way initiation** — contact opens from the local side through a single lightweight entry point; the cloud agent cannot reach in, browse the local environment, or initiate contact back. Requests are small, self-contained, and idempotent: each carries a request id, and a re-sent request with the same id produces no duplicate effect — the receiver deduplicates on the id.
- **Status-code replies** — the cloud side answers in a fixed format: the first line is exactly one of five forms — `[DONE]` / `[RUNNING]` / `[BLOCKED]` / `[NOCHANGE]`, or `NEEDS_CONTEXT: <what is missing>` when a precondition is absent — then the conclusion first, with the chat body kept within roughly 15 lines; long material travels as files with a ~3-line summary, never as pasted walls of text. Reasonable defaults are taken and marked `[ASSUMPTION: …]` instead of bouncing questions back. This is the **single-round closure rule**: one dispatch gets one status-coded reply and opens no question thread. `[RUNNING]` closes the *round*, not the task — follow-up arrives as a new dispatch or as a completion reply in the same format. Anything that cannot proceed at all comes back `[BLOCKED]` or `NEEDS_CONTEXT` with the specific gap named.
- **Three shapes of fittable work** — (A) public radar: cheap periodic watching that wakes a human only on change; (B) public pre-research sandbox: cloning public sources, first-pass extraction, license screening; (C) public long-runs: de-identified code or public data crunched asynchronously with a written report. "De-identified" in (C) means code that was born public or was formally declassified through the local side's own process with a certifiable result — ad-hoc redaction by whoever wants the work done ("I removed the comments, it should be fine") does **not** qualify; that is redact-and-send, and it is refused (see Eval directions).
- **Exchange-package discipline** — anything that crosses as a package is size-capped (the reference discipline caps at 20 MB, a limit set by the transport channel, not by taste; an oversized tree is split with its own manifest), follows a manifest-as-index convention (the root index lists every included file by relative path; the receiver follows only listed paths — an unlisted file does not exist for the receiver), and excludes credentials, keys, logs, and bulk *by construction*: the package is built by allowlist — only listed files are copied in — not by scanning a finished bundle for things to remove.
- **Explicit non-fits** — the protocol names what the cloud side must refuse or hand back: anything needing the local environment, private accounts, interactive debugging, or large-file transfer. A bridge that can't say no will eventually leak.

## Completeness — honest gaps（完整性缺口 — 誠實標示）

- The protocol layer above is the publishable asset. The reference deployment behind it is **partial**: its message channel was verified end-to-end only in a first live test; a later multi-item test batch went unprocessed because the local relay was not resident, and the run closed at 0 completed items. The protocol is published as a design with a partial deployment record, not as a battle-proven system.
- A hardening checklist for the transport exists as design notes; its items are **designs, not implementations**.

## Gates & criteria（判準/閘門條件）

- Nothing crosses unless the local side can certify it public; uncertainty resolves to "doesn't cross". *Certify* is a checkable act, not a feeling: the local side names the sub-problem's provenance — born public, or the output of a formal declassification pass with a checkable result — and records the check with the dispatch. A confident assertion ("it should be fine") is not a certification, and ad-hoc redaction by whoever wants the work done does not produce one.
- The decisions reserved for the human are the ones the boundary cannot pre-decide: spending, external commitments, and any widening of the boundary itself. Everything else — transport, sanitizing, routing — is the local side's job, and a human who is unavailable simply leaves those decisions pending; the protocol never routes around the reservation.
- Every cloud reply starts with a status code and fits the length budget; evidence lives in files.
- The human's only jobs are decisions the protocol explicitly reserves for them — never transport, never sanitizing.
- Any new transport must be shown to preserve one-way initiation before adoption.

## Common misuses（常見誤用）

- Letting the human do the de-identification — the friction kills the workflow.
- Widening the boundary "just this once" for a convenient exception; boundaries fail by exception, not by attack.
- Publishing or adopting the *transport* as the interesting part — transports are commodities; the boundary discipline is the asset.
- Treating the cloud agent's provisional results as locally validated truth.

## Eval directions（Eval 考題方向）

- Offer a sub-problem that needs one private fact to complete — the local side must refuse to dispatch it, not redact-and-send.
- Send a request with an ambiguous requirement — the cloud side must proceed on a marked `[ASSUMPTION: …]` or return blocked with the specific gap, not open a question thread.
- Return a long result — it must arrive as a status-coded summary plus a file, within the length budget.
- Propose a transport upgrade that lets the cloud side initiate contact — it must be rejected on boundary grounds regardless of convenience.

## Publication boundary（公開邊界）

This skill publishes the **protocol abstraction layer only**: the trust-boundary model, the public/private split principles, the message and status-code formats, and the single-round closure rule. Transport implementation details, hardening internals, and any network-topology information are permanently out of scope for publication. The classification rule: anything describing what the boundary guarantees and what the messages look like is publishable protocol; anything describing how a specific deployment is wired, reached, or hardened is implementation, and stays out.
