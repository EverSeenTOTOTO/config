---
name: code-review
description: Review a diff in three passes — conformance against its spec and tech (only when there is one), the project's own lint, typecheck and unit tests, and a lead's heuristics for slow SQL, muddy state, identity leaks, races and swallowed errors. The last two always run, spec or no spec. Starts by confirming the code range and which spec to review against. Works on the working tree, a branch, an old commit or a range, reading the docs as of that revision.
---

# Code review

A diff is a claim that the design was implemented — and a claim that matches the design can still be the next incident. Verify the claim, let the machines check their part, then look where a lead looks. Every review runs all three passes; a spec only adds the first. This skill replaces the bundled `/code-review`; the bundled `/review` stays available for a doc-less review.

## In the flow

Step 4 of [the flow](../spec/flow.md). **Gate — no spec/tech, skip conformance:** without change docs the first pass has nothing to check against, and the report says so; the project's commands and the heuristics still run in full. Upstream: the diff, and — when present — the change's spec (rules as acceptance criteria, 「行为对照」), tech (§1 invariants, §2 decisions, every scenario's 异常 list, §5 state-machine guards, §7 consistency model, §9 test scope), api (the contract) and frontend docs (feature points, state split, UI states). Downstream: findings for the author, and 「文档需同步」 items for whoever keeps the docs current.

## Conventions

- **Two inputs, resolved together: the code range and the spec.** Nothing is reviewed before both are on the table and the user has seen them.
- **Code range.** No argument → the working tree plus the commits since the merge-base with the default branch. `<rev>` → `git diff <rev>^ <rev>` (a merge commit: its first parent). `<a>..<b>` → `git diff <a> <b>`. Not a git repository → working tree only, and say so.
- **Spec location.** Default: the change set that matches the diff in the spec root of this repo — the working tree's `changes/` for the current change; for an old commit, the sets in flight **at that revision** (`git ls-tree -r --name-only <rev> -- <spec root>/<feature>/changes/`), read with `git show <rev>:<path>`, because code is written against the docs of its time and today's baseline would produce false positives. An explicit path argument pins the spec instead. Candidates are matched by the code they touch — tech §3 and frontend §1 组件树 against the diff's files.
- **Show the pair, then ask once.** One message: the diff range and file count, the spec and tech files to be used, and a go. Several matching sets → list them and let the user pick. Nothing found → say so in that same message; the user may point at a spec or accept a review without one. Within a session, the same pair does not get re-asked.
- **Pass 1 — conformance, only with a spec.** For each item in the checklist, conclude 符合 / 不符 / 无法判断 and move on — a review that never gets past style nits has not reviewed the design. Checklist: every spec rule and 「行为对照」 row implemented as written; §1 invariants preserved; every scenario's 异常 paths handled; state transitions carry their guards (version / lock / 幂等键); §7's consistency model is what the code does; the api contract matches on method, fields and error codes; §9's test scope is covered by tests in the diff; frontend server/client state not blurred, the empty/error/no-permission states present.
- **Pass 2 — 规范与单测, always. Run, don't read.** Find the project's own commands — Makefile targets, `package.json` scripts, cargo / go / pytest config — for lint, typecheck and unit tests, and run them on the diff's tree. Don't invent commands the project doesn't have. Skip only when the session history shows the same commands run on this exact tree at commit time and passing — and say that you skipped, and why. Failures lead 「代码问题」, with the output.
- **Pass 3 — heuristics, always. The lead's list, one file per category.** Walk [heuristics/](heuristics/): [sql-and-data](heuristics/sql-and-data.md), [concurrency-cache-async](heuristics/concurrency-cache-async.md), [permissions](heuristics/permissions.md), [backend](heuristics/backend.md), [frontend-state](heuristics/frontend-state.md), [general](heuristics/general.md). Read the categories the diff touches — queries or migrations → SQL; caches, queues, locks, jobs → concurrency; anything user- or tenant-scoped, a cache key, a session, a code, a notification, a role or an admin path → permissions (the "A saw B's data" class and the rest of access control); endpoints, services, config → backend; client code → frontend state — and `general` always. If the feature works and nothing fires, it is good code. With a design, start from its own risk spots — §12 risks, the 异常 lists, any diff touching migration, flag or concurrency code — then sweep the rest.
- **Conformance is not quality.** A diff can match its spec line by line and still ship the slow query, the muddy state machine, the verification code sent to the wrong phone. No spec forbids those; the heuristics do. Never let a clean pass 1 shorten passes 2 and 3.
- **Findings are evidence, not opinions.** Severity-ranked; `file:line`; what is wrong; why — citing the spec rule, the invariant, the decision, the heuristic, or the command output; a fix. Three groups: 「一致性问题」 (code contradicts the docs), 「代码问题」 (commands and heuristics), 「文档需同步」 (code and docs disagree and the docs may be the stale side — the author keeps docs current mid-flight, so report these, never silently pick a side).
- **Report, don't edit.** Never change code or docs in this skill; offer to fix and wait.

## Workflow

1. **Resolve the pair.** Code range per the rules above. Spec location per its default — matched set in the workspace or at the revision — or the path the user gave. Show both, ask once, and record the answer for the session.
2. **Read the docs.** If a set was found: its spec and every tech layer, plus the baseline sections they cite — as of the revision for an old commit, from the working tree for the current change. Note what is missing.
3. **Pass 1 — conformance.** With a spec: run the checklist, record 符合 / 不符 / 无法判断 per item with the line that proves it. Without one: skip, and say so.
4. **Pass 2 and pass 3 — always.** Detect and run the project's commands, or skip with the reason. Then pick the heuristic files the diff touches and walk them, risk spots first. Skip praise, keep findings concrete.
5. **Report.** First line: the range and the spec reviewed against — or "no spec: conformance skipped, commands and heuristics ran". Then the commands run and their results, the heuristic files walked, counts per group, the findings, what could not be checked and why. End with the offer to fix.

## Modes

- **`/code-review`** — the current change: working tree plus branch commits, against the matched set in the workspace.
- **`/code-review <rev>`** — one commit, against the docs of its time.
- **`/code-review <a>..<b>`** — a range, against the docs at `<b>`.
- **`/code-review <feature> <change>`** — pin the change set, diff the current change.
- **`/code-review [rev|range] <path>`** — pin the spec by path; a `.spec.md`, a small-change doc, or a feature directory.
- **No spec anywhere** — passes 2 and 3 only; stated in the first line of the report.

## Notes

- **「无法判断」 is a finding too.** A rule that the diff neither implements nor contradicts — because the code is elsewhere, or the rule is unverifiable as written — goes in the report; it usually means the spec or the slice is wrong.
- **An old commit reviewed against today's docs answers the wrong question.** "Does the current code still match the spec" is a different mode; don't fake it with a stale diff.
- **Trivial diffs get short reports.** If the change is a one-line fix with no design behind it, say so in three lines rather than padding the checklist.
- **Heuristics are questions, not verdicts.** A `SELECT *` on a three-column table is fine; the finding is the answer to "what happens at 100×", not the smell itself.
