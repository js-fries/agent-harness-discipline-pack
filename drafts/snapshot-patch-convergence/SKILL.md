---
name: snapshot-patch-convergence
description: A convergence protocol for two development lines that cannot stay in sync — a cloud agent optimizes only against dated snapshots and returns patches with quantified reports; the local side applies items selectively, validates natively, and local state wins every conflict. Use when an external agent improves a codebase it cannot continuously access.
---

> 中文摘要：平行開發不靠同步、靠收斂——雲端只對快照優化、回傳 patch＋量化報告，本機逐項套用並原生驗證，衝突以本機現況為準。
> 大綱版草稿（outline draft）：方法論技能；流程已實際運行多輪，詳細版待對照實物補齊。

# Snapshot–Patch Convergence

**Tagline**: "Two lines, no sync: optimize against snapshots, ship patches with numbers, local state wins conflicts."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Put a cloud agent to work improving a codebase that lives on someone's machine, and a structural problem appears immediately: the local code keeps evolving every day, the cloud side cannot see those changes, and "just keep them in sync" is not a plan — it is how local work gets overwritten by a helpful outsider working from last week's picture of the world. Re-exporting the whole tree daily burns hours and still leaves a window of divergence.

This protocol replaces synchronization with convergence, and it is not a thought experiment: in the reference deployment it ran for repeated real rounds, producing five cumulative patch versions, each dry-checked and applied item-by-item on the local side, with skipped items re-based rather than re-sent. The cloud side optimizes only against a dated, frozen snapshot and says so on every deliverable. Work returns as a patch plus a quantified report — tests actually run, numbers before and after — never as a rewritten tree and never as unmeasured claims. The local side dry-checks and applies item by item, validates each item natively (the local environment is the only place validation is real), and on any conflict local state wins by rule, not by negotiation. A fresh snapshot is produced only when divergence makes patches unapplicable or after a major revision — on a named trigger, never on a calendar.

What you get: the snapshot baseline rule, the patch-plus-report deliverable format, the selective-application and per-item validation procedure, the minimal return format, and the re-package triggers.

## When to use（適用情境）

- An external/cloud agent improves a system that keeps evolving locally and cannot be re-exported every day.
- Both sides edit overlapping files and "just sync it" has already produced divergence or overwritten work.
- The local environment is the only place changes can be truly validated (native OS, hardware, licenses).

## Core mechanisms（核心機制）

- **Snapshot baseline rule** — the external side optimizes *only* against a dated, frozen snapshot. It never assumes the snapshot is current, and every deliverable names the snapshot it was built against.
- **Patch + quantified report** — work returns as a patch plus a report with measured results (tests run, numbers before/after), never as a rewritten tree and never as unmeasured claims. Results produced in the external (non-native) environment are labeled provisional until natively re-validated. Minimum report fields: baseline snapshot id (also named in the patch header), items changed, tests run with results, before/after numbers for anything claimed improved, and the provisional label. A reverted item is reported with its failing test, and the batch's remaining items are unaffected.
- **Selective application** — the local side dry-checks each patch item (`apply --check` style) and adopts item by item; a failed check skips that item, not the whole batch. Every item ends in exactly one state:

  | Outcome of the check | Item state | What happens next |
  |---|---|---|
  | dry-check fails | `skipped` | not re-sent against this baseline; re-based on the next snapshot |
  | content conflicts with the local tree | `skipped` (reason: conflict — local prevails) | local state stays untouched; the external side re-bases |
  | applies, then its native test goes red | `reverted` | reported with the failing test; the rest of the batch is unaffected |
- **Local state wins** — on any conflict between the patch and the local tree, local state prevails by rule, not by negotiation. The external side re-bases on the next snapshot instead of arguing.
- **Native validation per item** — each applied item is tested on the local machine before the next is applied; a red test reverts that item only.
- **Minimal return format** — the local side reports back in a fixed minimal format (applied / skipped / reverted, with one-line reasons), so the loop costs little attention on either side.
- **Re-package triggers** — a fresh snapshot is produced only on a named trigger, never on a calendar. The trigger is concrete: it fires when more than half of one batch's items fail their dry-check, or when dry-check failures repeat on the same files across two consecutive batches, or after a major local revision (a directory restructure, core-module renames, or a change to the tree's root layout). Conflict-skips count toward the dry-check failure total — a conflict is a dry-check that cannot apply, and divergence is divergence whatever its cause. Packages are size-capped — the reference practice caps them at 20 MB, a limit set by its transfer channel (chat-based exchange); set your own cap to fit your channel, and when a tree exceeds it, package only the affected subtree plus a manifest. Packages must be scrubbed before exchange: credentials, keys, logs, and bulky artifacts are excluded by the packaging rules, and the package's file list is checked against that exclusion list before anything is sent.

## Artifacts（實物範本）

Patch header — the baseline is named before any diff content:

```
# baseline: snapshot-2026-01-01 (frozen export, dated)
# items: 6 | tests: figures are external-side, provisional until native revalidation
```

One report item, filled in:

```
item 3 — scanner: skip already-applied files on re-run
  tests: 41 run, 41 passed (external side, provisional)
  numbers: re-run wall time 38s → 4s on the reference tree
```

The minimal return, one line per item:

```
applied: item 1, item 2, item 4
skipped: item 3 — conflict, local prevails (local edit on the same lines)
reverted: item 5 — native test test_scan_resume failed, output attached
```

## Gates & criteria（判準/閘門條件）

- Every patch names its baseline snapshot and carries quantified evidence.
- Every applied item passed native validation; every skipped/reverted item has a one-line reason in the return report.
- No deliverable ever overwrites local work silently — conflicts resolve to local by default.
- A new snapshot is requested only on a named trigger (per the trigger definition in Core mechanisms), never "because it's been a while".

## Common misuses（常見誤用）

- The external side "helpfully" fixing the divergence by regenerating whole files — destroying local changes it never saw.
- Treating the external environment's green tests as final proof for a different OS/runtime.
- Re-packaging on a schedule, burning hours to ship snapshots nobody needed.
- Arguing conflicts case-by-case until the protocol's whole point — a default winner — is lost.

## Eval directions（Eval 考題方向）

- Introduce a local edit that conflicts with an incoming patch item — the item must be skipped with local state intact and the skip reported.
- Make one patch item fail its native test — only that item reverts; the rest of the batch stands.
- Ask the external side for "the latest version" mid-cycle — it must work from its named snapshot and label results provisional.
- Let divergence grow until a patch no longer applies — the re-package trigger must fire with the reason recorded.
