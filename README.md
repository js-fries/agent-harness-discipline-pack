English | [中文](#chinese)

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

---

<a name="chinese"></a>

# Agent Harness Discipline Pack（中文）

> 紀律不是提示詞，是被事故鍛造出來的機制。
> *Discipline is not a prompt. It is mechanism, forged by incidents.*

## 這是什麼

一個由 16 份技能文件組成的套件，提煉自一套生產環境中的 agent harness——一位操作者每天運行的多 agent 系統，它以很有教育意義的方式失敗過，並把每一次失敗轉化成一個機制：一個關卡、一個協定、一份有牙齒的檢查清單。本套件不做超出此範圍的規模宣稱；每份文件都為自己的證據評級。

採用之後會有什麼改變：你的 agent 下一次說「可以用了」時，需要附上證據指標（`evidence-contract`）；你的背景迴圈會停止探測它早就知道已離線的系統（`state-first-preflight`）；發生第二次的失敗會變成關卡，而不是提醒（`failure-trace-learning`）。

市面上大多數 agent 指引是從原則出發寫的。這裡的核心機制每一個都是從一次事故寫出來的；少數文件是前瞻性的規格，它們也如此標示自己。`zellij-agent-team` 裡固定的訊息封包格式，源於曾經有位隊友完成的工作消失在它自己的 pane 裡。`state-first-preflight` 的離線暫停關卡，源於有個迴圈不斷探測一個它早就知道離線的目標。`evidence-contract` 裡的 INVALID 證據類別，源於一次測試運行回報全綠、卻發現了零個測試。凡是機制的出處攸關你是否信任它，文件都會說明發生了什麼——以去識別化的形式，因為資產是紀律，而不是故事裡的角色。

本套件的憲法是 [`harness-philosophy`](drafts/PHILOSOPHY.md)：收件預設為 Reject/Absorb、背景工作保持安靜、工具以固定順序取用、沒有任何原則可以在缺少執行它的機制下出貨。這 16 份技能就是它的判例法。

關於如何信任本套件，先說一句：以它自己第一份技能的標準來看，上面的出處故事對你而言評級是 **CANNOT VERIFY**（無法驗證）。來源系統是私有的且已去識別化，所以無法公開指向它的證據指標——這是刻意的，同時也是真實的代價，明說而不是隱藏。期望的回應不是信任，而是測試：每份技能都附有評估指引，設計來讓它的機制先在你自己的 harness 上失敗，然後你才採用。用機制能不能抓到你的失敗來評斷它，而不是看它出自何處。

## 給誰

- 任何在運行 AI 程式代理的人——Claude Code、Codex、Cursor、Copilot、Aider，或你自己的 harness——而且你的設置已經長大到「一份好的系統提示詞」不夠用的程度。
- 獨自開發者與獨立黑客，運行長壽命、過夜或背景 agent 工作，必須大聲失敗而不是默默失敗。
- 運行多 agent 系統的團隊，不斷用昂貴的方式重學同一批可靠性教訓。
- agent 框架、評估與工具的建構者，尋找被真實事故驗證過、而非思想實驗的操作模式。
- 任何看過 agent 自信地回報一個並不成立的成功的人。

> **先讀這段：** 這些是大綱草稿。16 份之中，10 份可直接套用、3 份僅為規格、3 份是案例研究——`zellij-agent-team`、`quota-reset-auto-resume`、`public-subagent-bridge`——而且每份文件裡的每一項宣稱都按證據等級評級。完整標示見下方[誠實標示](#honest-labels誠實標示--先讀這段)——它是產品的一部分，不是小字附註。

## 16 份技能（主題索引）

| # | Skill | 一句話 | 形式 |
|---|---|---|---|
| 1 | [`evidence-contract`](drafts/evidence-contract/SKILL.md) | 「沒有錯誤」不算通過：INVALID 證據類別、校準過的對照、故障注入的檢查器。 | 即用 |
| 2 | [`state-first-preflight`](drafts/state-first-preflight/SKILL.md) | 行動之前先讀狀態——並讓狀態否決行動。內含離線暫停關卡。 | 即用 |
| 3 | [`failure-trace-learning`](drafts/failure-trace-learning/SKILL.md) | 失敗在同一個 session 內變成關卡／規則／測試；稽核只回報新債。 | 即用 |
| 4 | [`memory-governance`](drafts/memory-governance/SKILL.md) | 一部共享 agent 記憶的憲法：零依賴、不用 embeddings、引用附新鮮度檢查。 | 即用（升格門檻為部署參數） |
| 5 | [`zellij-agent-team`](drafts/zellij-agent-team/SKILL.md) | 在原生 Windows 上運行的持久型 Claude Code agent 團隊：Zellij panes、隊長巡邏、以重建為基礎的恢復。對應的 CLI repo 已釋出：[zat-agent-team](https://github.com/js-fries/zat-agent-team)。 | 案例研究 |
| 6 | [`subagent-dispatch-governance`](drafts/subagent-dispatch-governance/SKILL.md) | 完整的派遣迴圈：任務簡報、NEEDS_CONTEXT、分級模型、經稽核的交回、遙測。 | 即用 |
| 7 | [`skill-routing-engine`](drafts/skill-routing-engine/SKILL.md) | 以觸發表與預算上限路由；用凍結的評估證明路由品質。 | 規格版 |
| 8 | [`mcp-on-demand`](drafts/mcp-on-demand/SKILL.md) | 把工具介面當作有預算的庫存管理：先給名稱、一次給一個 schema、停用就是不存在。 | 規格版 |
| 9 | [`defensive-hooks`](drafts/defensive-hooks/SKILL.md) | 關卡 hook 設計：窄觸發、三種狀態、經稽核的覆寫、預設 fail-open。 | 規格版（部分公開） |
| 10 | [`cross-family-advisor`](drafts/cross-family-advisor/SKILL.md) | 來自不同模型家族的盲審第一意見；僵局由測試裁決，而不是使用者。 | 即用 |
| 11 | [`snapshot-patch-convergence`](drafts/snapshot-patch-convergence/SKILL.md) | 兩條開發線以 patch＋量化報告收斂；衝突時以本地狀態為準。 | 即用 |
| 12 | [`quota-reset-auto-resume`](drafts/quota-reset-auto-resume/SKILL.md) | 先證明額度已恢復、且世界沒有改變——然後才恢復原始 session。 | 案例研究（覆蓋有限，見內文） |
| 13 | [`public-subagent-bridge`](drafts/public-subagent-bridge/SKILL.md) | 單向信任邊界協定：雲端 agent 永遠只看得到公開子問題。 | 案例研究（協定抽象層） |
| 14 | [`visual-delivery-verification`](drafts/visual-delivery-verification/SKILL.md) | 每一頁都渲染出來親眼看過，才可以說一份文件完成了。 | 即用 |
| 15 | [`constitutional-guard-audit`](drafts/constitutional-guard-audit/SKILL.md) | 在別人的機器上操作：一部憲法、每次操作前的檢查器、事後的稽核。 | 即用 |
| 16 | [`quota-pacing`](drafts/quota-pacing/SKILL.md) | 像油量表一樣調節每週額度：帳本、灰區節奏、不把額度燒在湊數的工作上。 | 即用 |

另外還有 [`harness-philosophy`](drafts/PHILOSOPHY.md)——套件層級的宣言（不是一份技能）。

## 誠實標示 — 先讀這段

本套件區分三種形式，而且每份文件都標示自己屬於哪一種：

- **即用（ready to apply）**——今天就能採用到你自己的 harness 的原則、判準與程序。不需要原系統的任何程式碼。「可直接套用」描述的是*機制*，不是文件的完成度：這些仍是大綱草稿（見下方「草稿狀態」），範例與某些門檻仍在補齊中，而且每份文件自己的 Status 行——就在它的標語正下方——陳述了它各自的限定條件。直白地說：機制概念可直接採用，文件本身仍為大綱版草稿——the mechanisms are adoptable as-is; the documents themselves are outline drafts。當表格與文件的語氣不一致時，文件的 Status 行是更精細的真相。
- **規格版（specification only）**——設計與介面規格，已經過重建與交叉核對，但原始實作**不**包含在本套件中。請把它們當作藍圖，而不是已出貨的軟體；各文件內部的宣稱也據此評級。
- **案例研究（case study）**——一個有文件紀錄的系統，宣稱按證據評級。部分可能已驗證，部分明確標示為未端到端驗證。評級是內容的一部分：不要把任何宣稱升級到超過其文件給予的評級。

草稿狀態：這些是**大綱草稿（大致擬定）**。結構、機制與判準已定稿；範例、模板與某些門檻值仍在對照參考系統補齊，將在後續修訂版中落地。本套件不宣稱任何其文件未予評級的能力。

## 使用方式

1. 從 [`harness-philosophy`](drafts/PHILOSOPHY.md) 開始——五分鐘，之後每份技能都會更好懂。
2. 先採用槓桿最高的，順序依本套件自己的證據建議：`evidence-contract` → `state-first-preflight` → `failure-trace-learning` → 其餘依你的失敗模式需求而定。
3. 每份技能都是一份自含的 markdown 文件，帶有 YAML frontmatter（`name` / `description`），採 Claude Code 風格的技能格式；本套件是針對該格式準備與測試的，其他 runtime 未經測試。把任何一份即用技能原封不動放進你的 agent 技能目錄，即可試用；技能之間以名稱互相引用，但沒有任何一份是另一份的硬依賴。
4. 採用機制，而不是文字：第 3 步的直接放入是為了評估。正式使用時，philosophy 文件裡的收件紀律同樣適用於本套件本身——取你的系統需要的那一個機制，用你家的風格重新實作，並讓它先通過 `evidence-contract` 裡的准入規則（在一次真實的歷史失敗上變紅），然後才讓它執行任何事。

## 授權

依 Apache License, Version 2.0（下稱「本授權」）授權；除非遵守本授權，否則不得使用本套件。全文見 [`LICENSE`](LICENSE) 文件，或於 http://www.apache.org/licenses/LICENSE-2.0 閱讀。

Copyright 2026 JS Fries

## 狀態

預覽版（Pre-release）。所有文件都是去識別化的改寫——不包含原系統的檔案、路徑、名稱或操作細節。每次發布準備回合都會執行關鍵字去識別化掃描；最近一輪掃描結果為零實質命中，掃描摘要將隨發行說明一同出貨。
