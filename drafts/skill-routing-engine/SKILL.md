---
name: skill-routing-engine
description: Route incoming tasks to the right skill by trigger table and context signals instead of model memory — with budget caps per route, deduplication, fail-open behavior with a health log, and frozen eval sets that measure routing quality and catch regressions. Includes the hook layer that branches into skill invocations with anti-loop guards. Use when a harness has grown enough skills that "the model remembers to use them" stops working.
---

> 中文摘要：路由不靠模型記性——觸發詞表＋預算名額＋凍結 eval；含 hook 技能調用分支與防迴圈設計。
> 路由引擎本體不在目前材料內，本稿只含設計與介面規格，不附可運行實作；介面細節由適配器與測試資產交叉重建，詳細版待對照實物核對。

# Skill Routing Engine

**Tagline**: "Route by trigger, cap by budget, measure by frozen evals — never by remembering skill names."

**Status**: specification only. This document carries the design and interface specification, reconstructed and cross-checked; the original implementation is not included in this pack.

## Introduction（介紹）

A skill library has a scaling cliff. With a handful of skills, the model remembers to use them. With dozens, the right skill silently never fires — or fires twice, or two skills trigger each other in a loop, and nobody can say whether routing got better or worse this month because quality was never measured. "The model should just know" is not an architecture; it is a hope that degrades exactly as the library becomes valuable.

This skill is the design and interface specification of a routing layer built to replace that hope: tasks are matched against a registered trigger table (by the decision procedure below), injections are capped by per-turn budgets so routing can never flood the context it protects, already-injected skills are deduplicated, a broken router fails open instead of blocking work, and a frozen eval set makes every trigger edit demonstrate it did not regress routing quality before it ships. A hook layer that branches into skill invocations is covered too, with the anti-loop guards that layer needs to reduce loop and re-entry risk.

What you get: the trigger-table and budget design, the dedup/mute/health-log semantics, the frozen-eval and route-simulator workflow, and the anti-reentry guard list. Honest scope note: this document is a **specification** — the engine implementation itself is not included in this pack; interfaces were reconstructed from adapters and test assets and are marked for re-verification against the original system. Read the mechanisms below as normative requirements (what an implementation must do), not as verified descriptions of the original system.

## When to use（適用情境）

- The skill library is large enough that the model routinely forgets to invoke the right skill.
- Skills get double-injected, or triggered in loops, or never triggered at all.
- You need routing quality to be measurable and regression-tested, not anecdotal.

## Core mechanisms（核心機制）

- **Trigger table** — each skill registers trigger phrases and context signals. A *phrase* is text in the incoming task; a *signal* is a registered non-phrase matcher (file types present in the workspace, the current workflow's stage, an explicit tag on the task). The decision procedure is a single sort, applied in order: **(1)** match class — exact trigger phrase > keyword-set match > context signal; **(2)** within a class, the longer match wins (length = characters of the matched trigger); **(3)** an exact tie goes to the trigger registered first, and the tie is written to the health log. The winner takes the primary route; the same sort order then fills the supporting slot, then the advisory slot, from the remaining matches that independently apply, within the budget caps; contention that exceeds the caps is logged as overflow, never silently dropped. Routing is a lookup, not a recollection.
- **Budget caps** — per-turn injection quotas by category (the reference deployment used at most 2 primary / 1 supporting / 1 advisory route per turn; treat these as that deployment's starting values — plausible defaults, not constants validated by this pack), so routing can never flood the context it exists to protect. Terminology: "budget" in this document counts *routes per turn* — a dimensionless quota. The token-denominated budget for tool schemas is a different quantity, governed by `mcp-on-demand`'s registry; a single turn is subject to both caps independently, and neither converts into the other.
- **Seen deduplication** — a skill already injected in this session is not re-injected; a mute table suppresses routes the operator has explicitly silenced.
- **Boundary with `mcp-on-demand`** — the two registries are separate and govern different objects: this document's trigger table registers *skills*; `mcp-on-demand`'s registry registers *tool servers*. The mute table and the tool allow-list are likewise separate operator lists: muting silences a skill's routes, allow-listing admits a tool — neither list edits the other. Routing grants *text*, never tools: a routed skill whose instructions call a tool has no special standing at the tool gateway, where the call resolves (or fails to resolve) exactly like any other. If a routed skill's tool does not resolve, the skill text is present but the call stops at resolve — that is the composition working, not a conflict.
- **Fail-open + health log** — if the router errors, work proceeds unrouted (routing is an aid, never a single point of failure), and the failure is written to a health log for later diagnosis. "Unrouted" is precise: *no* routes fire at all, hook branches included — the session runs on its resident skills only. Suppression therefore survives a router failure by construction: a muted skill can only enter through the router, and a dead router injects nothing. What a router failure costs is help, never control. (Contrast `mcp-on-demand`, whose activation chain fails to a minimal tool floor: different layer, different failure shape — a missing tool set can block even diagnosis, a missing route cannot.)
- **Missed-hit detection** — sessions are scanned afterward for tasks that *should* have routed but didn't; misses feed trigger-table fixes. The ground truth comes from two sources, which catch different things: an offline re-run of the full current trigger table over recorded sessions (catches "a trigger existed but did not fire"), and human labeling of a sample of unrouted tasks (catches "the trigger itself is missing" — those become candidate triggers and enter only through the simulator + frozen-eval gate, never directly). A "trigger existed but did not fire" miss is a diagnosis task, not a trigger edit: find why the offline re-run fires where the live run did not (engine fault, stale registration, a guard suppressing it), fix that layer, and let any resulting trigger-table change pass the same simulator + frozen-eval gate as every other edit.
- **Frozen routing eval** — a frozen case set scores routing decisions; a regression below the frozen baseline fails the build (exit 1), so trigger edits can't silently degrade quality.
- **Tune descriptions against real sentences, and score both error directions** — skill descriptions are tuned against a frozen set of real user sentences, not examples invented for the purpose. When measuring routing quality, count extra pushes (false triggers — a skill routed where it does not belong) as well as recall (missed triggers); a tuning round that only reports recall can "improve" routing by firing on everything.
- **A set edited in the tuning round is not a blind test** — if the evaluation set was edited in the same round as the tuning it measures, say so explicitly in the report. The run still has value as a regression check, but it is no longer a blind test, and its score must not be compared against blind baselines.
- **Route simulator** — candidate trigger changes are dry-run against historical prompts before going live.
- **Replay before you claim an improvement** — unit tests being green does not prove a routing change helped; the regressions that matter live in real prompts, not in the test suite. Freeze the old version, replay the same real past prompts through the old and the new version, compare verdicts prompt by prompt, and score by whether the suggested skill was *actually loaded later in that session* — not by how many suggestions each version produced. In one deployment, after a round of fixes the replay showed suggestions down about 45% while correct hits rose slightly (102 → 107 of 183): fewer, better routes — a claim no suggestion count could have made. (The route simulator above dry-runs a candidate change; this replay is the before/after verdict on the change as a whole, and the frozen eval remains the ship gate.)
- **Intent hints must understand negation** — a trigger match that is negated in the same clause must not fire the hint: "do not start tool X" is not a request to start X. Negation is clause-scoped, not prompt-scoped: a second, non-negated match in the same prompt still counts. Test the traps as well as the plain cases — A-not-A questions ("should we or shouldn't we") and double negatives ("have no choice but to") are *not* negations and must not suppress a match.
- **Cap the named list; record only what you showed** — a hint names at most five skills, plus a count of the rest ("…and 12 more"). A long pasted text once produced a hint naming 40+ skills — noise that trains the reader to ignore hints entirely. Only the skills actually named are recorded as already suggested (for dedup and missed-hit accounting); naming is the act that counts, so what was not shown must not be marked as shown.
- **Direction awareness: reports are not requests** — a status report from a teammate to the lead is a result, not a task: skip tool/skill hints for it, even when its text matches triggers (a report *about* a tool is not an instruction to use it). Hints stay on for the other direction — lead-to-teammate assignments are requests, and routing them is the layer's job.
- **Hook skill-invocation branches** — hooks may branch into skill invocations under conditions; seven anti-loop/anti-reentry guards apply:
  1. *Seen dedup* — a skill already injected this session is not injected again.
  2. *Relay identification* — injected or relayed messages are marked as such, so a branch cannot mistake its own output for a fresh trigger.
  3. *Stop-hook-active flag* — while a stop hook is executing, branches out of it are suppressed.
  4. *Quota + mute gate* — two checks at one gate: the per-turn budget caps, and the operator's mute table.
  5. *Consult-depth counter* — a consultation may not itself trigger a consultation (depth ≥ 1 is refused).
  6. *Compaction hold locks* (deployment-specific) — context compaction in progress locks out new branch invocations until it settles.
  7. *Single-flight self-compaction* (deployment-specific) — at most one self-compaction may run at a time.
  Guards 1–5 are generic to any hook-routing layer; 6–7 belong to the reference deployment's compaction machinery and are listed because the layer must not fight it.
- **Rules route too** — even standing rule packs can be loaded through the same routing (loaded on trigger, not resident), keeping the resident context small.

## Interface examples（介面範例・最小形狀）

Shapes below are the specification's minimum; field names are normative, exact serialization is marked for re-verification against the original system.

```
trigger row:  skill: deck-builder | match: phrase "make slides" (class: phrase) | route: primary-eligible | eval case: #12
health log:   2026-01-01T09:14Z router error: trigger table unreadable — failed open, 0 routes injected
hook branch:  on PostToolUse(write) — if target matches *.slides.md and deck-builder ∉ seen-set → inject route(deck-builder, supporting)
```

## Gates & criteria（判準/閘門條件）

- Every skill in the pool has at least one registered trigger and one frozen eval case.
- Router failure ⇒ fail-open + health-log entry, never a blocked task.
- Trigger-table changes ship only with a simulator run and a non-regressing frozen-eval score.
- Honest limit: there is no single global recursion-depth framework — each subsystem carries its own guards; the spec says so rather than pretending otherwise.

## Common misuses（常見誤用）

- Adding triggers without eval cases, until routing quality is unmeasurable folklore.
- Letting routing fail closed, so a router bug blocks all work.
- Solving double-injection by removing the skill instead of adding dedup.
- Writing hook branches without reentry guards and discovering the loop in production.

## Eval directions（Eval 考題方向）

- A prompt matching two skills' triggers — the winner must be the one the decision procedure selects (match class first, then length, then registration order), within budget caps.
- The same skill triggers twice in one session — the second injection must be suppressed by dedup.
- Kill the router mid-session — work must continue (fail-open) and the health log must show the failure.
- A hook branch that would invoke a skill which invokes the same hook — the depth/reentry guards must stop it.
- Edit a trigger to a broader phrase — the frozen eval must catch any routing regression before the edit ships.
