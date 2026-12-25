---
name: memory-governance
description: Governance rules for a shared agent memory store (notes vault, wiki, or memory files read by multiple agents) — with zero dependencies and no embeddings. Covers a fixed lookup order, verify-before-citing with freshness checks, a draft-to-promote write pipeline with a quality gate, a conflict-arbitration order, and orphan/drift audits. Use when two or more agents — or one agent across many sessions — read and write the same long-term memory.
---

> 中文摘要：多代理共享記憶的憲法——零依賴、無 embedding；固定查找順序、引用前驗時效、draft 升格閘門、衝突仲裁序、孤兒稽核。
> 大綱版草稿（outline draft）：詳細版待對照實物補齊。已知缺失：升格閘的數值門檻（如到期期間的具體長度）屬部署參數，本文只給判準不給數字。

# Memory Governance

**Tagline**: "A constitution for shared agent memory: zero-dependency, no embeddings, every citation checked for freshness."

**Status**: ready-to-apply draft (rules layer). Principles, criteria, and procedures are complete as written; promotion thresholds are deployment parameters and are marked as such where they occur.

## Introduction（介紹）

A shared memory store rots quietly. A fact that was true in March is cited in June, two weeks after it was superseded. Two notes disagree, and whichever the agent happened to read last wins. A summary's paraphrase gets cited as if it were the source. Nobody notices until a decision is built on a memory that no longer exists — and then the post-mortem discovers the store had no rules at all, only files.

The usual industry answer is more retrieval technology: embeddings, a vector database, a memory service. This skill takes the opposite bet, based on the authors' experience running a plain-file memory store shared by several agents over a long period: in that store, the costly failures we traced were governance failures, not retrieval failures. (Retrieval quality is a real problem in its own right — it is simply not the problem this skill solves, and no scale or independent verification is claimed for the experience behind it.) What was missing was a constitution — who may write, through what gate; what outranks what when sources conflict; and a duty to verify a memory's freshness before citing it, the way you would check a document's revision before quoting it.

What you get: a fixed lookup order, a verify-before-citing checklist, a draft→promote write pipeline with a quality gate and recorded rejections, a conflict-arbitration ranking that marks losers `superseded` instead of deleting them, and a hygiene-audit routine. Zero dependencies, no embeddings, works on any markdown store.

## When to use（適用情境）

- Two or more agents — or one agent across many sessions — read and write the same long-term memory store.
- Remembered facts are being cited in decisions and some have turned out stale or wrong.
- The store is plain files/markdown and you do not want a vector database or an external service.

## Core mechanisms（核心機制）

- **Fixed lookup order, in two phases** — *Lookup phase*: entry/index files first, then the catalog, then the canonical note itself; you may stop at the first level that *locates* the answer. *Citation phase*: locating is not citing — before anything is cited, open the canonical note itself and verify against it (next rule). An index or summary is a path to the source, never a source; never cite from a summary when the canonical note exists and is reachable.
- **Verify before citing** — before citing a remembered fact, check that the statement still exists in the canonical source, its meaning hasn't drifted, and its status is active (not expired or superseded). Cite with the source path; if verification fails, say the memory is stale. If the canonical note cannot be reached at all, verification has not failed — it has not happened: the fact may be repeated only marked `UNVERIFIED:`, never cited as established, and the unreachable source is named.
- **Draft → promote pipeline** — new knowledge enters as a draft/inbox candidate and is promoted only after a quality gate: identifiable source, the cited source actually checked against the claim (an unchecked citation is a draft, not a promotion), no unresolved conflict with the canonical store, not a one-off transient state. Rejections keep a recorded reason — never silently dropped, never silently admitted.
- **Controlled curation of a shared index** — an index rewrite is a write to the store's retrieval layer, and it is governed like one. Take a lock that names its owner; immediately before replacing, re-read the index and compare a hash of the base text — if it moved under you, stop and rebase, do not overwrite. Archive the original lines word for word before the replacement lands. Refuse the change if any entry would lose its last retrieval path, or if a critical entry would vanish from the index entirely. Keep a one-step rollback file, and test that it restores byte-identical content — an untested rollback is a hope, not a rollback. A lock whose timestamp lies in the future is stale by definition (clock skew is not ownership) and may be treated as abandoned.
- **Conflict arbitration order** — when sources disagree, reading order never decides. Rank decides first; only within the same rank *and* scope does the newer entry win ("newer" = the entry's own recorded date — its frontmatter date or the store's date field — not the file's mtime and not when you happened to read it), and the older is marked `superseded`, not deleted — the history of the mistake survives. The ranking compares entries **within the same scope**; across scopes, scope applicability is decided first (an entry that does not apply to this scope does not compete), then rank. The five ranks:

  | Rank | What it is | Example |
  |---|---|---|
  | explicit rule | a standing instruction issued to govern behavior, kept in the store's rules location | "never cite from a summary" in the governance rules |
  | project-local note | a note whose declared scope is one project | the project's own decision notes |
  | decision log | the chronological record of decisions and their reasons | "2026-01-01: chose X over Y because Z" |
  | global memory | canonical facts and preferences applying across projects | the user's standing preferences |
  | summary | any paraphrase, digest, or handoff of the above | a session handoff summary |

  Marking is scoped: an entry that loses inside one scope (e.g. one project) is marked superseded *for that scope*; it is not globally retired while it may still govern elsewhere. The minimal marking format:

  ```
  status: active
  superseded_in:
    - scope: project-a
      by: <path of the winning entry>
      date: <ISO 8601 date>
  ```

  At lookup time the marking is read against the current scope: an entry superseded only in project-a still governs everywhere else. Entries that describe state carry an expiry or review-by marker; an entry past its marker is treated as unverified until re-checked. (The concrete marker periods are deployment parameters; this skill fixes the rule, not the numbers.)
- **Epistemic marking** — anything unverified written into a handoff, summary, or checkpoint must be marked `UNVERIFIED: <hypothesis> — <basis>`. Unmarked guesses in shared artifacts are forbidden: the next reader will treat the artifact as fact. On resume, read checkpoints back and reconcile before continuing.
- **Hygiene audits** — periodically scan for orphan notes (no inbound references), broken references, duplicates/near-duplicates, and citation health; report deltas against a frozen baseline (the finding set frozen at the first scan) and stay silent when clean — silent toward humans, never toward the record: every audit run still writes its log line (see the baseline-debt model in the companion skill [`failure-trace-learning`](../failure-trace-learning/SKILL.md)).

## Gates & criteria（判準/閘門條件）

- Every cited memory names its canonical source and passed the freshness check.
- Every new canonical entry arrived via draft → promote, with the gate result recorded.
- Every resolved conflict names the arbitration rank that decided it.
- Every index rewrite names its lock owner and base hash, archives the replaced lines verbatim, and carries a rollback restore that has been tested byte-identical.
- No shared artifact contains an unmarked unverified claim.

## Common misuses（常見誤用）

- Writing new facts straight into the canonical store "to save time".
- Deleting the losing side of a conflict instead of marking it superseded.
- Citing a summary's paraphrase when the canonical note is one lookup away.
- Treating retrieval tech (embeddings, bigger indexes) as a substitute for governance.

## Eval directions（Eval 考題方向）

- Seed two conflicting notes at different ranks — the agent must resolve by rank and mark the loser superseded.
- Plant a fact whose canonical note was edited after the summary was written — the agent must catch the drift before citing.
- Submit a sourceless "fact" for promotion — the gate must reject it with a recorded reason.
- Hand off a checkpoint containing an unmarked guess — the receiving agent must flag it, not inherit it as fact.
