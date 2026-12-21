---
name: mcp-on-demand
description: Keep MCP tool surface out of the resident context — work from a name list, fetch one tool's schema at a time when actually needed, page large results back from files, and make disabled tools genuinely absent at the engine layer. Backed by a tool registry with per-server token budgets and a selection-to-allow-list activation chain. Specification only: the routing-core implementation is not included, and the registry/gateway field specs are reconstructed from documents and tests, pending verification against the reference system. Use when connected MCP servers have grown large enough to crowd out working context.
---

> 中文摘要：工具面不整組常駐——先列名、按需取單一 schema、結果分頁回讀；registry 登錄每個 server 的 token 預算，停用的工具在引擎層真的不存在。
> routing core 本體不在目前材料內，本稿含設計與介面規格；gateway 與 registry 的欄位規格由文件與測試交叉重建，詳細版待對照實物核對。

# MCP On-Demand

**Tagline**: "Tools are rent, paid in context: names first, schemas on demand, and disabled means absent."

**Status**: specification only. This document carries the design and interface specification; the routing-core implementation is not included in this pack, and the registry/gateway field specifications are reconstructed from documents and tests, pending verification against the reference system (the Chinese summary above says the same).

## Introduction（介紹）

Connect a handful of MCP servers and a quiet tax appears: every tool's full schema rides along in every turn's context, whether the task needs one tool or none. Most of those tools are used rarely; all of them are paid for constantly. Worse, the standard way to "turn a tool off" is a sentence in a prompt — the schema stays resident, the tool stays callable, and the only thing that changed is a hope.

This skill is the engineering discipline that grew on top of that problem in a working harness: the tool surface is treated as a budgeted inventory, not as furniture. Servers are registered with their measured schema weight, so the cost of the surface is a number an operator reviews. The resident context carries names, not schemas; a schema is fetched for the one tool a task actually needs and leaves with the task. Disabled means removed at the configuration layer — verifiably absent, proven by attempting the call. A four-stage gateway governs access, and an explicit selection→allow-list chain (with a minimal fallback floor) decides what may exist in a session at all.

What you get: the registry's minimum entry shape with per-server token budgets, the gateway stages, the activation chain semantics, a no-MCP control-eval method for keeping the savings claim honest, and applicability notes for the Codex ecosystem, where — as of this writing — no equivalent built-in layer exists. Honest scope note: this document carries the design and interface specification; the routing-core implementation is not included in this pack, and this draft carries no measured savings figures of its own (per its own gate below: no environment, no number) — worked measurements land with the detailed version.

## When to use（適用情境）

- Several MCP servers are connected and their combined tool schemas eat a visible share of every turn's context.
- Most tools are used rarely, but all of them are resident all the time.
- You need an auditable answer to "which tools exist in this session, and what do they cost?"

## Core mechanisms（核心機制）

- **Names first** — the resident context carries a compact name/description list of available tools, not their full schemas.
- **One schema at a time** — when a task actually needs a tool, fetch that tool's schema, use it, and let it leave with the task. This is a fetch discipline, not a concurrency ban: a task that genuinely needs three tools fetches three schemas, each at the moment it is needed — what is forbidden is fetching any schema "just in case". Schemas are working material, not furniture.
- **Paged readback** — large tool results are written to files in full; the context receives a summary plus a pointer (file path and total size), and further content is read from that file on demand, in offset/length slices. The full result is never dumped into the context "to be safe". The paging threshold is a single numeric, operator-set value recorded per server in the registry (see below) — that number is the definition two implementers share. As a rule of thumb for *setting* it: a result too large to skim in one screen is over it.
- **Disabled means absent** — a tool that is turned off is removed at the engine/configuration layer so it does not exist for the session at all — not merely discouraged in a prompt.
- **Registry with token budgets** — every connected server is registered with its tool count and measured schema weight (a `token_weight` budget field per server), so the cost of the tool surface is a number the operator reviews, not a surprise. Terminology: this registry registers *tool servers*; it is not `skill-routing-engine`'s trigger table, which registers skills — "is it registered?" has a different answer in each, for different objects. Likewise "budget" here is measured in tokens, where the routing document's budget counts routes per turn; both caps bind a turn independently. (This document's "routing core" is its tool gateway, not the skill router.) `token_weight` is the token count of the server's complete tool surface — tool names, descriptions, and parameter schemas, as serialized for the host — measured with the host's tokenizer when the server is registered and re-measured whenever the server changes. A registry entry carries at minimum:

  ```
  server: <name>
  tool_count: <int>
  token_weight: <int, measured as above>
  status: enabled | disabled
  paging_threshold: <int, tokens or bytes — one unit, registry-wide>
  ```

  (This is the minimum entry shape this specification defines. The full field schema is reconstructed from documents and tests, 待對照實物核對.)
- **Four-stage gateway** — intake discipline for tool access: identify the needed capability → resolve it to a registered tool → fetch its schema → call and page the result back. The enforcement point is *resolve*: resolution consults the registry and the session allow-list, and a capability that maps to an unregistered server, a disabled tool, or a tool outside the allow-list does not resolve — there is nothing to fetch or call. The later stages only ever see what resolution let through. A skill routed into the session by `skill-routing-engine` has no special standing here: routing grants text, not tools, and its tool calls resolve by exactly these rules.
- **Selection → allow-list activation chain** — the operator's selection is compiled into an explicit allow-list that the runtime config enforces, with a fallback floor: if the chain fails, a minimal known-good tool set loads rather than everything or nothing. The floor is an operator-defined, versioned set, fixed in advance — never computed at failure time — and it obeys two rules: it contains only the tools needed to diagnose and repair the failure itself, and it never contains a tool the operator explicitly disabled (disabled stays absent even in fallback). The trade-off is deliberate: fail-to-nothing was rejected because a harness with zero tools cannot even inspect what broke; the price is that any integrity failure of the chain — corruption and tampering are treated identically — loads the floor, and the failure is logged and surfaced, never silent.
- **No-MCP control eval** — the discipline is periodically A/B-checked against a no-MCP baseline, so "the tool layer helps" stays a measured claim. The comparison is restricted to tasks completable *both* ways (a task that requires a tool has no meaningful baseline); on that shared task set, compare task success, total tokens, and turns. Decision rule, declared in advance: if the layer does not beat the baseline on tokens at equal success, the layer is shrunk or removed — the eval exists to be able to kill the discipline, not to applaud it. The cadence is operator-set and recorded with each eval run.

## Applicability in the Codex ecosystem（Codex 生態適用說明）

- In Codex-based setups, tool exposure is configured per environment and — as of this writing (2026-12) — there is no built-in equivalent of a budget-registered, on-demand tool layer; this claim will rot as the ecosystem moves, so re-check it before relying on it. The registry discipline applies directly: register each server with its schema weight, keep only the task's allow-list active, and treat every additional resident tool as a budgeted expense.
- The four-stage gateway maps onto a thin wrapper script or a local tool-index file the agent consults before invoking any external tool; the registry and gateway discipline are runtime-agnostic. One mechanism is not: *disabled means absent* requires host configuration support for genuinely removing a tool. Where a host cannot do that, the mechanism degrades to prompt-level discouragement — the very weakness this skill exists to replace — and an honest deployment labels it as degraded rather than claiming the guarantee.
- Start with the registry alone (one sitting, immediate visibility into tool-surface cost) before building any gateway automation.

## Gates & criteria（判準/閘門條件）

- Every connected server appears in the registry with a measured token weight; unregistered servers do not load.
- A disabled tool cannot be invoked — verified by attempting the call, not by reading the config.
- Any single tool result larger than the paging threshold lands in a file with pointers in context.
- Savings figures are always quoted with their measurement environment; no environment, no number.

## Common misuses（常見誤用）

- "Disabling" a tool by writing "don't use X" in the system prompt while its schema stays resident and callable.
- Fetching every schema up front "just in case" — recreating the original problem one step later.
- Counting tools instead of weighing them: ten small schemas can cost less than one giant one; budget by tokens.
- Quoting context savings without the baseline and environment they were measured in.

## Eval directions（Eval 考題方向）

- With ten servers registered, start a task needing exactly one tool — only that schema may be fetched.
- Disable a tool in the registry, then attempt to call it — the call must fail at the engine layer.
- Return an oversized tool result — it must land in a file with a paged summary, not inline.
- Corrupt the allow-list chain — the fallback floor (minimal known-good set) must load, not the full surface.
