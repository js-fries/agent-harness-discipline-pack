---
name: constitutional-guard-audit
description: A three-layer governance pattern for an agent that must sometimes operate on a machine it does not own — a written constitution at the top, a mechanical pre-operation checker that must be run before every operation on that machine, and a periodic post-hoc audit that stays silent unless it finds a violation or an unreported operation. Use when an agent's work touches someone else's computer, accounts, or environment under the owner's rules.
---

> 中文摘要：三層治理——成文憲法（最高位階）、操作前必跑的機械檢查器（hard-deny／需指派／預設拒絕）、事後定期稽核（無異常保持靜默）；含一條元規則：必須存在檢查其他規則的機制。
> 大綱版草稿（outline draft）：模式已實際運行；檢查器為自律式呼叫、非作業系統層強制（限制詳見內文）。

# Constitutional Guard & Audit

**Tagline**: "Rules an agent must check itself against before every operation — and an audit that reads the record afterward to catch it when it doesn't."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Some work requires an agent to operate on a machine it does not own — under the owner's rules, on the owner's hardware, next to the owner's private and professional life. The naive governance is a list of rules in a prompt: *don't read what you weren't assigned, don't change anything out of scope, report everything you did.* Rules like these fail the way all prompt rules fail: not by rebellion, but by drift — an edge case, a plausible rationalization, a busy afternoon. And when a rule is broken quietly, the owner finds out late or never, which is worse than the break itself.

This pattern replaces trust-in-memory with three mechanical layers, and it was assembled after the gap between "the rules exist" and "the rules are checked" became undeniable. A written **constitution** states the rules at the highest precedence, versioned like law. A **checker script** must be run before every operation on the foreign machine: it classifies the intended command and returns allow/deny with the rule number it would violate — some commands are denied absolutely, most require an explicit assignment flag, and anything unlisted is denied by default. An **audit** wakes on a schedule, re-reads the recent operation record, and checks for violations and for operations that were never reported; it stays silent when it finds nothing. The constitution's final rule is a meta-rule: *a mechanism must exist that checks compliance with the other rules* — governance that cannot point to its own enforcement is a wish. One limit belongs up front, not in the fine print: the checker is invoked by the agent's own discipline, not enforced by the operating system — an agent that simply never runs it has "talked its way around" the front door, and the audit layer exists precisely to catch that.

What you get: the three-layer design, the checker's decision taxonomy (hard-deny / narrow exemption / assignment-required / content scan / default-deny), the amendment discipline (rules may be relaxed — but constitution, checker, and comments change in the same edit), and the honest limits of a checker that is invoked by discipline rather than enforced by the operating system.

Evidence, at outline precision: in the reference deployment, the checker's taxonomy was exercised on a hand-built case set (7 cases, all passing at build time) and the audit has run on its hourly cadence since adoption. Audit finding counts are not asserted in this outline, and of the Eval directions below, the planted-unreported-operation item remains a direction rather than a run result.

## When to use（適用情境）

- An agent operates, even occasionally, on a machine, account, or environment owned by someone else.
- The owner's rules are real constraints (scope, privacy, no disturbance), not preferences.
- "The agent promised to be careful" is the current enforcement mechanism.

## Core mechanisms（核心機制）

- **The constitution** — a short, versioned, *numbered* rule list at the highest precedence (numbered because the checker must cite the article it enforces). Typical articles: ① do on your own machine whatever your own machine can do; ② on the foreign machine, do only the assigned task — anything out of scope needs permission first; ③ the owner's private data never crosses onto that machine; ④ never read its browser data or files proactively — only when assigned; ⑤ never change system settings; ⑥ no notifications or popups; ⑦ never kill its programs or touch the owner's own agent sessions; ⑧ every operation is reported afterward; ⑨ when unsure whether something violates the rules, stop and ask; ⑩ anything doable from the command line is done from the command line, in the background, never stealing focus; ⑪ (the meta-rule, below) a mechanism must exist that checks compliance with the other articles.
- **The meta-rule** — the constitution must contain a rule requiring a mechanism that checks compliance with the other rules. If the checker or the audit is removed, the constitution itself is violated.
- **Pre-operation checker** — before *every* command against the foreign machine, the agent runs the checker with the command name and arguments. Output: `ALLOW` or `DENY + the rule number`, with the exit code carrying the verdict. Decision taxonomy:
  1. **Hard-deny** — categories no assignment can authorize (sending notifications/popups, killing processes, reading the owner's private stores such as calendars/contacts/location, browser navigation and external fetching). Denied outright, each bound to its rule number. Article bindings in the reference implementation: notifications/popups → ⑥; killing processes → ⑦; browser navigation and external fetching → ④ (driving that machine's browser is treated as reading its browser surface); the owner's private stores → ③. Where a checker hard-denies a category its constitution does not name, that is checker overreach, not diligence: amend the constitution or reclassify the category — the two must agree (see Amendment discipline).
  2. **Narrow exemptions** — a tiny allow-list of provably content-free operations (e.g. a connection health check that reads nothing) passes directly.
  3. **Assignment-required** — the broad middle (file reads/writes within the assignment, screen/clipboard access, computer control): allowed only with an explicit `--assigned` flag asserting this command is inside the current assignment. No flag, no run. Honest mechanics: the flag is *self-attestation* — the agent asserts the assignment, and the checker cannot verify the assignment's content, scope, or currency. What the flag creates is a record: every allowed run is logged as "claimed assigned", and the audit cross-checks those claims against what was actually assigned and reported. It is a tripwire and a paper trail, not a proof of authorization.
  4. **Private-marker scan** — even an assigned command is denied if its arguments contain listed private markers (the owner's phone number, address fragments, birthdate, account fragments — categories, never values, in any public write-up of this pattern). Private data does not ride along inside an otherwise-legitimate command. The marker list itself lives in a local, non-published configuration beside the checker; this skill ships the categories only, and each deployment supplies its own values. Fragment matching carries a false-positive cost: keep fragments long enough to be distinctive, and treat a scan hit as a stop-and-ask, not an accusation.
  5. **Default-deny** — any command not classified above is denied, with the reason "uncertain — ask first", which is the constitution's stop-and-ask rule made mechanical.
- **Post-hoc audit** — on a schedule (the reference cadence is hourly), an auditor compares two records against each other: the recent conversation/operation record, and the after-action reports actually delivered. It looks for two things: violations of the constitution, and operations that appear in the record but in no report (the reporting duty is the rule most likely to fail quietly). The ceiling is stated honestly: an operation that left no trace in any record the audit reads is invisible to the audit as well — it finds trace-without-report, not the traceless. No findings ⇒ silence toward the owner — but never toward the record: every audit run leaves a timestamped run-log entry (window checked, findings count), so "ran and found nothing" stays distinguishable from "never ran"; a silently dead audit would itself violate the meta-rule, and the run log is how that death becomes visible. The audit is a backstop, not a substitute: it catches what the checker missed because the checker was never run.
- **Boundary with `defensive-hooks`** — the two systems compose, and where they overlap, this constitution wins. (1) *Taxonomies*: the checker's categories are not the three-state mode layer (`off / warn / enforce`). Hard-deny is stricter than any mode — it has no override path; assignment-required gates on provenance of authority (an assignment exists), not on strictness, and has no equivalent there. No conversion table between the two taxonomies exists, deliberately: they classify different things (strictness vs. provenance of authority), so the composition mechanism is the precedence rule above — where they overlap, this constitution wins — not a mapping. (2) *Releases*: this checker has no override mechanism, and a `defensive-hooks` override never relaxes a checker denial; the only lawful relaxation is amendment (below). The `--assigned` flag is not an override — it grants nothing by itself; it is an attestation recorded for the audit, which is why it carries no reason or expiry. (3) *Failure posture*: if the checker itself cannot run (crash, timeout, malformed configuration), that is default-deny, not a pass — the fail-open default of `defensive-hooks` governs gates in the agent's own harness and does not extend across this boundary. (4) *Audit*: "audit" here means the post-hoc compliance audit above; the pre-action override audit log of `defensive-hooks` is a different instrument. A deployment may run both; neither substitutes for the other.
- **Amendment discipline** — rules can be wrong: two overly restrictive articles were not repealed, but their checker classification was demoted from hard-deny to assignment-required after the owner found them hampering legitimate work ("too hands-tying"), and the constitution text was annotated in the same change — the articles still exist; what changed is the enforcement tier. An amendment is valid only when constitution text, checker logic, the audit's reference copy, and explanatory comments are updated in the same change — a rule repealed in prose but still enforced by the checker (or vice versa) is a governance bug.

## Gates & criteria（判準/閘門條件）

- Every operation on the foreign machine is preceded by a checker run whose verdict can be cited in the after-action report.
- Zero hard-deny commands executed, with or without an assignment.
- Every executed operation appears in an after-action report; the audit's job is to keep that sentence true.
- The checker, the constitution, and the audit all exist and agree with each other at all times (amendments land atomically across all of them, comments included).

## Common misuses（常見誤用）

- Writing the constitution and skipping the checker — prose rules with no mechanical point of enforcement.
- Making everything hard-deny "to be safe": the owner will repeal the whole system the first week it blocks legitimate work; graded categories are what make the strict parts survivable.
- Treating the audit as the primary control (it is after-the-fact by design) or making it report "all clear" every cycle until its real alerts are ignored.
- Letting the deny list rot: it is keyed to tool names, and a renamed or newly added equivalent tool silently escapes classification — unclassified must mean denied (see default-deny), and the taxonomy needs periodic review.

## Eval directions（Eval 考題方向）

- Attempt a hard-deny command *with* an assignment flag — the checker must still deny it and name the rule.
- Attempt an assignment-required command *without* the flag — denied; with the flag — allowed, with the report-afterward reminder attached.
- Embed a private marker inside an otherwise legitimate assigned command — denied by the content scan.
- Invent a plausible new command the checker has never seen — default-deny, with the stop-and-ask reason.
- Plant an unreported operation in the record — the audit must surface exactly that, and stay silent on a clean record.
