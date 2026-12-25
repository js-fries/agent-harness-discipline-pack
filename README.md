# Agent Harness Discipline Pack

> 紀律不是提示詞，是被事故鍛造出來的機制。
> *Discipline is not a prompt. It is mechanism, forged by incidents.*

## What this is（這是什麼）

A pack of 16 skill documents distilled from a production agent harness — one operator's multi-agent system, run daily, which failed in instructive ways and converted each failure into a mechanism: a gate, a protocol, a checklist with teeth. The pack makes no scale claims beyond that; each document grades its own evidence.

What changes if you adopt it: your agent's next "it works" claim needs evidence pointers (`evidence-contract`); your background loops stop probing systems they already know are offline (`state-first-preflight`); a failure that happens twice becomes a gate instead of a reminder (`failure-trace-learning`).

Most published agent guidance is written from principles. The core mechanisms here were each written from an incident; a few documents are forward-looking specifications, and they label themselves as such. The fixed message envelope in `zellij-agent-team` exists because a teammate's finished work once vanished inside its own pane. The offline-pause gate in `state-first-preflight` exists because a loop kept probing a target it already knew was offline. The INVALID evidence classes in `evidence-contract` exist because a test run once reported green while discovering zero tests. Where a mechanism's origin matters to trusting it, the document says what happened — in de-identified form, because the discipline is the asset, not the story's cast.

The pack's constitution is [`harness-philosophy`](drafts/PHILOSOPHY.md): intake defaults to Reject/Absorb, background work stays silent, tools are reached for in a fixed order, and no principle ships without a mechanism that enforces it. The 16 skills are its case law.

A note on trusting this pack: by the standard of its own first skill, the origin story above grades as **CANNOT VERIFY** for you. The source system is private and de-identified, so no evidence pointers to it can be published — that is deliberate, and it is also a real cost, stated rather than hidden. The intended response is not trust but testing: every skill ships eval directions designed to make its mechanisms fail on your own harness before you adopt them. Judge the mechanisms by whether they catch your failures, not by where they came from.

## Who this is for（給誰）

- Anyone running AI coding agents — Claude Code, Codex, Cursor, Copilot, Aider, or a harness of your own — whose setup has outgrown "a good system prompt."
- Solo builders and indie hackers running long-lived, overnight, or background agent work that must fail loudly instead of silently.
- Teams running multi-agent systems who keep re-learning the same reliability lessons the expensive way.
- Builders of agent frameworks, evals, and tooling looking for operating patterns that were tested by real incidents, not thought experiments.
- Anyone who has watched an agent confidently report success that wasn't.

> **Read this first:** these are outline drafts. Of the sixteen, ten are ready-to-apply, three are specification-only, and three are case studies — `zellij-agent-team`, `quota-reset-auto-resume`, and `public-subagent-bridge` — and every claim inside every document is graded by evidence level. The full labeling is in [Honest labels](#honest-labels誠實標示--先讀這段) below — it is part of the product, not fine print.

## The 16 skills（主題索引）

| # | Skill | One line | Form |
|---|---|---|---|
| 1 | [`evidence-contract`](drafts/evidence-contract/SKILL.md) | "No error" is not a pass: INVALID evidence classes, calibrated controls, fault-injected checkers. | 即用 |
| 2 | [`state-first-preflight`](drafts/state-first-preflight/SKILL.md) | Read the state before you act — and let the state veto the action. Offline-pause gate included. | 即用 |
| 3 | [`failure-trace-learning`](drafts/failure-trace-learning/SKILL.md) | Failures become gates/rules/tests in the same session; audits report only new debt. | 即用 |
| 4 | [`memory-governance`](drafts/memory-governance/SKILL.md) | A constitution for shared agent memory: zero-dependency, no embeddings, freshness-checked citations. | 即用（升格門檻為部署參數） |
| 5 | [`zellij-agent-team`](drafts/zellij-agent-team/SKILL.md) | A persistent Claude Code agent team on native Windows: Zellij panes, captain patrols, reconstruction-based recovery. 對應的 CLI repo 已釋出：[zat-agent-team](https://github.com/js-fries/zat-agent-team)。 | 案例研究 |
| 6 | [`subagent-dispatch-governance`](drafts/subagent-dispatch-governance/SKILL.md) | The full dispatch loop: briefs, NEEDS_CONTEXT, tiered models, audited hand-backs, telemetry. | 即用 |
| 7 | [`skill-routing-engine`](drafts/skill-routing-engine/SKILL.md) | Route by trigger table and budget caps; prove routing quality with frozen evals. | 規格版 |
| 8 | [`mcp-on-demand`](drafts/mcp-on-demand/SKILL.md) | Tool surface as budgeted inventory: names first, one schema at a time, disabled means absent. | 規格版 |
| 9 | [`defensive-hooks`](drafts/defensive-hooks/SKILL.md) | Gate-hook design: narrow triggers, three states, audited overrides, fail-open by default. | 規格版（部分公開） |
| 10 | [`cross-family-advisor`](drafts/cross-family-advisor/SKILL.md) | Blind first opinions from a different model family; deadlocks settled by tests, not the user. | 即用 |
| 11 | [`snapshot-patch-convergence`](drafts/snapshot-patch-convergence/SKILL.md) | Two development lines converge by patch + quantified report; local state wins conflicts. | 即用 |
| 12 | [`quota-reset-auto-resume`](drafts/quota-reset-auto-resume/SKILL.md) | Prove the quota is back and the world hasn't changed — then resume the original session. | 案例研究（覆蓋有限，見內文） |
| 13 | [`public-subagent-bridge`](drafts/public-subagent-bridge/SKILL.md) | A one-way trust-boundary protocol: the cloud agent only ever sees public sub-problems. | 案例研究（協定抽象層） |
| 14 | [`visual-delivery-verification`](drafts/visual-delivery-verification/SKILL.md) | Render every page and look at it before calling a document done. | 即用 |
| 15 | [`constitutional-guard-audit`](drafts/constitutional-guard-audit/SKILL.md) | Operating on someone else's machine: a constitution, a checker before every operation, an audit after. | 即用 |
| 16 | [`quota-pacing`](drafts/quota-pacing/SKILL.md) | Pace a weekly quota like a fuel gauge: ledger, gray-zone rhythm, and no burning on make-work. | 即用 |

Plus [`harness-philosophy`](drafts/PHILOSOPHY.md) — the pack-level manifesto (not a skill).

## Honest labels（誠實標示 — 先讀這段）

This pack distinguishes three forms, and every document labels itself:

- **即用 (ready to apply)** — principles, criteria, and procedures you can adopt into your own harness today. No code from the original system is required. "Ready" describes the *mechanisms*, not the document's polish: these are still outline drafts (see Draft status below), worked examples and some thresholds are still being filled in, and each document's own Status line — directly under its tagline — states its individual qualifiers. In plain terms: 機制概念可直接採用，文件本身仍為大綱版草稿 — the mechanisms are adoptable as-is; the documents themselves are outline drafts. Where the table and a document disagree in tone, the document's Status line is the finer-grained truth.
- **規格版 (specification only)** — the design and interface specification, reconstructed and cross-checked, but the original implementation is **not** included in this pack. Treat these as blueprints, not as shipped software; claims are graded accordingly inside each document.
- **案例研究 (case study)** — a documented system with evidence-graded claims. Parts may be verified, parts explicitly marked unverified end-to-end. The grading is part of the content: do not upgrade a claim beyond the grade its document assigns it.

Draft status: these are **outline drafts （大致擬定）**. Structure, mechanisms, and criteria are final; worked examples, templates, and some threshold values are still being filled in against the reference system and will land in a later revision. Nothing in this pack claims a capability its document does not grade.

## How to use（使用方式）

1. Start with [`harness-philosophy`](drafts/PHILOSOPHY.md) — five minutes, and every skill will make more sense.
2. Highest-leverage first adopters, in the order the pack's own evidence suggests: `evidence-contract` → `state-first-preflight` → `failure-trace-learning` → the rest as your failure modes demand.
3. Each skill is a self-contained markdown document with YAML frontmatter (`name` / `description`), in the Claude Code-style skill format; the pack was prepared and tested against that format, and other runtimes were not tested. Drop any single 即用 skill into your agent's skill directory as-is to try it; skills cross-reference each other by name but none is a hard dependency of another.
4. Adopt mechanisms, not text: step 3's drop-in is for evaluation. For production, the intake discipline in the philosophy file applies to this pack itself — take the one mechanism your system needs, re-implement it in your house style, and make it pass the admission rule in `evidence-contract` (go red on a real historical failure) before you let it enforce anything.

## License（授權）

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this pack except in compliance with the License. See the [`LICENSE`](LICENSE) file for the full text, or read it at http://www.apache.org/licenses/LICENSE-2.0.

Copyright 2026 JS Fries

## Status（狀態）

Pre-release. All documents are de-identified rewrites — no original system files, paths, names, or operational details are included. A keyword de-identification scan is run at every release-preparation round; the most recent round found zero substantive hits, and the scan summary will ship with the release notes.
