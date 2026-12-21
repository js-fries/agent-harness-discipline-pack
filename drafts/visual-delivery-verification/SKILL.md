---
name: visual-delivery-verification
description: Before claiming a layout-bearing deliverable (slides, documents, PDFs, pages) is done, render every page to an image and visually inspect all of them. A file that opens is not a document that reads correctly. Use at delivery time for any generated deck, document, or formatted export.
---

> 中文摘要：排版型交付物宣稱完成前，逐頁渲染成圖並目視檢查全部頁面——檔案生成成功≠文件正確。
> 大綱版草稿（outline draft）：小技能；詳細版待對照實物補齊。

# Visual Delivery Verification

**Tagline**: "Render every page and look at it: a generated file is not a verified document."

**Status**: ready-to-apply draft. Principles, criteria, and procedures are complete as written; worked examples and some deployment-specific thresholds are still being filled in against the reference system.

## Introduction（介紹）

Generated documents fail in ways their source files cannot show you. The exporter exits cleanly, the file opens, the page count looks right — and page seven has text overflowing off the canvas, page nine is silently missing, and a table broke across pages in a way no markup inspection would ever reveal. These defects are discovered, reliably, by the recipient. Many practitioners who ship AI-generated decks have a story about being the one who found out second.

This small skill is the delivery gate designed to catch these defects before the recipient does: before a layout-bearing deliverable may be called done, the final artifact — not an intermediate — is rendered to one image per page, and a checker actually looks at every page. Not the first page, not the page that was just edited: every page, because the broken one is always the one that was skipped. Any fix invalidates the pass and restarts it, since the classic second-order defect is the fix reflowing its neighbor. For decks, a contact-sheet view of all pages is part of the check, because a deck whose every page collapses into one repeated skeleton is defective in a way no single page shows.

What you get: the full-pass render-and-inspect procedure, the visual defect checklist, the re-render invalidation rule, and the page-count and layout-variety checks.

## When to use（適用情境）

- Delivering slides, documents, PDFs, reports, or any export where layout carries meaning.
- The file was produced by a generator/library and "it exported without errors" is the only check so far.
- A previous delivery embarrassed someone with an overflow, an overlap, or a missing page that the source file hid.

## Core mechanisms（核心機制）

The pass, as a procedure: **(1)** confirm the artifact in hand is the final version; **(2)** render every page to an image at the floor resolution; **(3)** walk the pages in order, logging each as pass or defect-with-a-note; **(4)** on any fix, discard the pass and re-run from (1) against the new artifact; **(5)** deliver with a note stating the page count, the basis it was checked against, and any known cosmetic issues.

- **Render all pages to images** — convert the final artifact (not an intermediate) into one image per page/slide, at readable resolution (floor: the smallest body text must be legible without zooming; reference values from the originating practice, offered as starting points rather than constants: slides at roughly ≥1600 px on the long edge, A4/Letter documents rendered at roughly 150 DPI or above). The expected page count comes from the source/outline, never from the generator's own report. Where the source declares no count (flowing documents), completeness is checked by anchors instead: every heading or section in the outline must be found in the render. If neither a declared count nor an outline exists, the delivery note records "no independent completeness basis" and the anchor check is all there is.
- **Look at every page** — inspect each rendered page visually: overflow, clipped text, overlapping elements, broken tables, missing glyphs/fonts, wrong page count, orphaned headings, empty pages. No sampling: the broken page is always the one you skipped.
- **Check against the source's intent** — numbers, titles, and ordering on the rendered page must match the source content; rendering is also where copy/paste and encoding errors become visible.
- **Fix and re-render** — any fix restarts the full pass on the changed artifact; a spot re-check of the fixed page alone misses the reflow damage next door.
- **Layout variety check for decks** — for multi-page presentations, also verify the pages don't all collapse into one repeated skeleton when the content called for different structures; sameness is a defect the per-page pass can miss, so one contact-sheet view of all pages is part of the check. An intentionally uniform template is not a defect; the defect is sameness the content did not call for.
- **Related practice — the report that carries the delivery** — the render gate above applies to artifacts; the note or report that *delivers* the artifact has its own, different check. Presentation is part of delivery, not decoration: before reporting, decide the shape for the reader's actual reading context (in the originating deployment the reader is on a phone: single column, bullets with whitespace, tables/cards for comparisons, a chart when data or relationships carry the point, no horizontal scrolling) — and keep short replies short. The criteria differ from the render gate's; what they share is the principle: a correct deliverable in an unreadable shape is a failed delivery.

## Gates & criteria（判準/閘門條件）

- Delivery is blocked until a full render pass exists for the final artifact version.
- Every page was viewed; the checker can state the page count and name any page with a known cosmetic issue. Structural defects (overflow, missing pages, broken tables, wrong page count) always block delivery; a known cosmetic issue may ship only if it is named in the delivery note and accepted by the receiver (the person the deliverable is for, with the acceptance visible in the delivery exchange).
- For decks, the contact-sheet check was run: pages whose outline content types differ must not all share one skeleton (a uniform template named in the brief is exempt). Sameness the content did not call for is a structural defect, not a cosmetic one.
- Any post-check edit invalidates the pass — re-render before delivering.

## Common misuses（常見誤用）

- Verifying the source file (markup/code) instead of the rendered output — the source is not what the reader receives.
- Checking the first page and the page you edited, and calling it a pass.
- Trusting the exporter's exit code or file size as evidence of correctness (see the companion skill [`evidence-contract`](../evidence-contract/SKILL.md): an exit code proves the program finished, not that the output is right).

## Eval directions（Eval 考題方向）

- Seed a deck with one slide whose text overflows off-canvas — the pass must catch that exact slide.
- Produce a document with a silently dropped page — the page-count check must flag it.
- Fix the overflowing slide in a way that reflows the next one — delivery must be blocked until a full re-render pass is done.
- Seed a deck whose pages have different content types but one repeated skeleton — the contact-sheet check must flag it as a structural defect.
