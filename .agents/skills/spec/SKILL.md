---
name: spec
description: Write a product spec in product language the whole team can read — behavior, rules, trade-offs, goals, with no implementation detail (that is /tech). Covers a feature's baseline `spec.md`, change specs under `changes/`, and the combined small-change doc; always loads the baseline and in-flight changes before writing. Step 1 of the SDD flow.
---

# Spec

Write specs as a product owner would: what the system does for whom, and what it deliberately does not do. The spec only hands questions to `/tech`; it never answers them — except for a small change, where one doc carries both.

## In the flow

Step 1 of [the flow](flow.md). **Gate — no baseline, no change:** a change needs a baseline `spec.md` to quote and to be archived into. If the feature has none, stop and ask which case applies — a new feature (write the baseline first), existing code that was never spec'd (generate the baseline from the code first, owner skims it, then the change), or something tiny (the smallest honest baseline is 「背景与目标」+「边界与取舍」+「功能描述」). Never write a change against nothing.

Downstream: `/tech` consumes 「行为对照」, 「留给技术设计的问题」 and 「非功能性需求」; `/code-review` takes the rules as acceptance criteria; `/archive` executes the appendix 「对基线的影响」.

## Conventions

- **Location** — follow the repo's existing convention if there is one (an existing `specs/` or `docs/specs/` tree, or a note in CLAUDE.md); otherwise `docs/specs/`. One directory per feature: `spec.md` + `tech.md` at its root, `changes/` for in-flight work, `archive/` for absorbed changes.
- **Title and filename** — `<功能名> · 需求说明` for a baseline, `<功能名> · <变更名> · 变更说明` for a change: feature first, so titles group and grep by feature, and 变更 marks a delta at a glance. The change file is `<yyyy-mm-dd>-<slug>.spec.md`, the slug a short form of 变更名 shared with its `.tech.md`. A small change is `<功能名> · <变更名> · 小变更`, file `changes/<yyyy-mm-dd>-<slug>.md` — no suffix, it is both. No 类型 or 状态 field in the header — the title, the path and the directory already say it. `/tech` uses the same shape with 技术方案.
- **One template, two fillings** — baseline and change share [spec-template.md](spec-template.md). The baseline is the complete current behavior, never a changelog. A change carries only the deltas: untouched sections are deleted outright, and the sections that stay hold the **post-change full text** of the smallest affected unit (a feature point, or a single rule), so `/archive` can paste them straight into the baseline. The change's own context (why, before/after, risk) lives in the unnumbered 「变更概要」 at the top; its merge instructions live in the appendix 「对基线的影响」 at the bottom. Sections marked 可选 may be deleted even in a baseline when their condition is unmet; the rest are the minimum honest baseline.
- **A baseline is not a code mirror.** When deriving a baseline from existing code, the code only tells you what happens — never why it matters or what was rejected. Extract the behaviors, turn them into rules, then ask the owner for the intent and the trade-offs behind them. Rules, logic and 取舍 come first; a baseline that merely restates the code is a second copy with none of the insight, and anything a reader could get from `git blame` is not the point.
- **Product language only** — test each sentence with one question: does it say *what the system does for someone*, or *how it is built*? 「并发下单不能超发」 is a rule, keep it; 「用乐观锁防超发」 is a design, move it to 「留给技术设计的问题」. Non-functional items are targets the business can feel, never solutions. Don't lint by keyword — 「服务」 can be customer service, 「重试」 can be a user-visible action.
- **Rules are verifiable** — a reader can mark each one right or wrong. No 「合理」「友好」「尽量」. Rules double as the acceptance criteria `/code-review` checks the code against.
- **Diagrams are optional** — a feature point with a business state machine gets a Mermaid `stateDiagram-v2`, states in business words (`state "未使用" as Unused` — Chinese ids break in some versions), each transition labeled with who and on what condition; an interaction whose branches outgrow prose gets a `flowchart` of what the user sees and does, never system internals. A rule that fits one line needs no diagram; a diagram drawn for its own sake is a second copy of the prose.
- **Quote the baseline** — a change's 「现状」 cells copy baseline text. Where the baseline is silent, write 「基线未覆盖」 and flag it in your report: that is a gap in the baseline to fix, not a reason to drop the row.
- **Interview with a cap** — one batch, at most five questions, only what the draft cannot reasonably assume (who / what's not in scope / success metric / scariest edge). Everything else becomes a marked assumption in the draft. A draft to correct beats an interrogation.

## Workflow

1. **Locate and load context.** Resolve the feature and the mode (below). If it is a change and the baseline `spec.md` is missing, apply the gate above before anything else. Then read the baseline `spec.md` and `tech.md`, and everything under `changes/` — each file's header and appendix 「对基线的影响」, in full where it touches the same area — because the baseline alone is stale between archives. For a brand-new feature, read the neighboring specs instead: reuse their glossary, catch overlap. If the feature already has code but no spec, extract the rules from the code in product terms and ask the owner for the why and the trade-offs — a transcription of the code is not a baseline.
2. **Interview** — only the gaps, in one batch, per the cap above. When deriving from code, the batch is about intent: why this rule, what was tried and dropped, what must never happen.
3. **Draft** into [spec-template.md](spec-template.md) — or [small-change-template.md](small-change-template.md) for a small change. Baseline: every section filled or deleted — 可选 sections by their condition, the rest are the minimum. Change: 「变更概要」 first, then only the sections that differ, each as post-change full text, then the appendix 「对基线的影响」 — one line per body section present, saying how it lands (replace / append / add rows).
4. **Self-check.** Reader test — could ops, design, or a new hire follow it without engineering context? Tech-detail scan per the one-question test. Every rule verifiable. 「不做」 non-empty. Every assumption marked. Every 「现状」 cell traced to baseline text. Diagrams, if any, in business vocabulary only — no module names, no tables. A derived baseline: no paragraph that a reader could have written from the code alone. Small change: all four criteria still hold — if one broke while drafting, stop and split into `.spec.md` + `.tech.md`.
5. **Write.** Baseline → `<feature>/spec.md`. Change → `changes/<yyyy-mm-dd>-<slug>.spec.md`. Small change → `changes/<yyyy-mm-dd>-<slug>.md`. Report honestly: confirmed vs assumed, what the baseline was missing, what is still open.

## Modes

- **Baseline** — `/spec <feature>` with no `spec.md` yet, or an explicit rewrite. Output `<feature>/spec.md`.
- **Change** — a delta on an existing baseline. Output `changes/<yyyy-mm-dd>-<slug>.spec.md`.
- **Small change** — when all four hold: no new business state, no existing rule's semantics changed, single feature point, no new dependency or tech choice. Write one combined doc from [small-change-template.md](small-change-template.md) — the spec half in product language, the 方案 half in tech language, reading the code before writing it. Idempotent with `/tech`: both skills use these criteria and this one file; if `changes/<yyyy-mm-dd>-<slug>.md` already exists, don't write — stop and point at it, and improve your half in place only if asked.
- Ambiguous from the request? Ask once, naming the path you intend to write.

## Notes

- **No derived documents.** An index of what the directory already lists is a second copy that drifts. `changes/` is the in-flight list and `archive/` the absorbed one — there is no status field; the directory says where a change is. The appendix 「对基线的影响」 is its merge plan. `/archive` reads these directly.
- **Section numbers are contiguous and are an API.** Deleting a section renumbers everything after it — never leave a gap, a gap reads like something was removed by mistake — and every § reference in the same file and in neighboring docs is updated in the same pass. Change specs cite the baseline's current numbers in the appendix; `/archive` re-checks them when it merges and renumbers again if the merge removes a section.
- **The appendix is the archive contract.** The change author writes it while the intent is fresh and keeps it current while developing; `/archive` executes the list instead of re-deriving the merge.
- **Never fill a section for the template's sake.** An empty section is a bug; a deleted section is a decision.
