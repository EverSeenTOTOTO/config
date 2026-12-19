---
name: archive
description: Fold shipped changes back into the baseline so it stays true — read each change's appendix 「对基线的影响」, check it against what the code actually does, merge the state sections into spec.md / tech.md and their layers, move the files to archive/. Never merges history, never guesses a missing merge instruction, touches the baseline only after a go.
---

# Archive

The baseline is only as good as its last archive. Close the loop: take what shipped, make the baseline say exactly that, and leave the history where it belongs.

## In the flow

Step 5 of [the flow](../spec/flow.md). Run it when an iteration has shipped. There is no status field to check — `changes/` holds the pending sets, `archive/` the absorbed ones, and the user decides when the time has come. Upstream: every change file's appendix 「对基线的影响」 (the author's merge instructions, kept current while developing) and the code. Downstream: the baseline that the next `/spec` reads — if this step is sloppy, every later change inherits the sloppiness.

## Conventions

- **Location** — the feature directory as `/spec` resolves it: `spec.md` + `tech*.md` at the root, `changes/` in flight, `archive/` absorbed. The directory is the list — no index, no status field.
- **The appendix is the intent, the code is the check.** The author keeps the change docs current while developing, so the appendix should match what shipped; still check — a divergence means a doc drifted. Where they differ, the baseline follows the code and the report names the difference loudly.
- **Only state sections merge.** Numbered body sections land in the baseline by the appendix's instruction (replace / append / add rows). 「变更概要」, §10 「上线准备」, §11 「迁移、灰度与回滚」 and 「待确认」 are history or pre-ship: they never merge, they travel to `archive/` inside the change file.
- **Numbers are an API — keep the baseline contiguous.** Merging can insert or remove a section; renumber the baseline so it stays contiguous (no gaps), then update every in-flight change that cites the old numbers (its appendix, its 「现状」 pointers, its 落点对照) in the same run.
- **Never guess a merge.** A missing appendix, or a line that points at a section that no longer exists or matches two, is a stop: say what you found, propose the merge from the change's own body, and wait. A wrong merge poisons the baseline silently.
- **One change set moves together.** A spec and its `.tech.md`, `.tech.api.md`, `.tech.frontend.md`; a small change is its own set. Filenames unchanged; the baseline's 更新 date becomes today. Nothing is written into the headers — the directory says the rest.
- **Strip pre-ship sections from the baseline.** A `tech.md` still carrying §10 or §11 after launch is stale — remove them while you are there.

## Workflow

1. **Gather.** `/archive <feature>` (or `/archive <feature> <change>`). List `changes/` and group the files into sets. No status to read — the plan in step 4 is where the user confirms every set has shipped.
2. **Plan the merge.** For each set, read every file's appendix and map each line to its baseline counterpart (spec → `spec.md`, tech layers → same-suffix baseline files, small change → both `spec.md` and `tech.md`). Resolve section numbers against the current baseline headings — by heading text when numbers have drifted. Every 「基线未覆盖」 flagged in a change's 「现状」 becomes a baseline addition.
3. **Check against the code.** For each section about to merge, look at what shipped: the modules named in the change's code map, the migration, the endpoints. Divergences → the baseline gets the code's version; the report gets the difference.
4. **Confirm the plan.** One message: per set — files, the sections each appendix lands, divergences, citations to fix, ambiguities. The user confirms each set has shipped and excludes any that has not; ambiguities are resolved in that exchange. Apply only after a go.
5. **Apply.** Edit the baseline files per the plan; fix citations in the remaining in-flight files; strip stale §10 / §11 from the baseline; move the sets to `archive/`; bump the baseline's 更新 date.
6. **Report.** Per set: sections merged, divergences resolved, citations fixed; what stays in `changes/`; anything left for a human — an open question that never got answered, a flag still on.

## Modes

- **`/archive <feature>`** — every set in the feature; exclude unshipped ones in the plan.
- **`/archive <feature> <change>`** — one set, by slug or title.
- **`/archive`** — ask which feature, naming the spec root you found.
- **A change the user calls dead** — move it to `archive/` with one line at the top, 「已废弃，未合并」, and merge nothing; say so in the report.

## Notes

- **Several sets on one section** — archive in slug order, oldest first; each merge lands on the baseline the previous one just produced. If a later appendix contradicts what an earlier merge wrote, the code decides and the report says so.
- **A baseline nobody trusts is worse than no baseline.** The check against the code should find nothing; when it finds something, that is the most valuable thing this step produces.
