# SDD flow

Spec-driven development: say what and why before how, review code against both, and fold shipped changes back into the baseline so it stays true.

This is the map, not a router. Drive the steps directly — `/spec`, `/tech`, `/code-review`, `/archive`. Each checks its own gate and loads its own inputs; none acts through here. This file exists so the flow is described once: read it when a step points here, or for the whole picture.

## Steps

```mermaid
flowchart LR
    nf["new feature, once:<br/>1 /spec then 2 /tech write the baseline directly"] --> B[("baseline<br/>spec.md + tech.md")]
    B -->|"read · gate: no baseline, no change"| S1["1 /spec<br/>change spec"]
    S1 -->|"gate: no spec, no tech"| S2["2 /tech<br/>change tech"]
    S2 -->|"gate: build against spec + tech"| S3["3 implement<br/>code"]
    S3 -->|"no spec/tech → basic review only"| S4["4 /code-review<br/>reviewed code"]
    S4 -->|"after the iteration ships"| S5["5 /archive<br/>absorbed"]
    S5 -->|"write · absorb + check against code"| B
```

The gate on each edge is checked before entering the step it leads to; a failed one stops there. Every iteration is one lap around the baseline; the new-feature path exists only to create the thing the laps read from. What each step hands to the next is stated in the step's own skill.

A small change — no new state, no changed rule semantics, single feature point, no new tech choice — collapses steps 1 and 2 into one doc. Either skill may write it; the other recognizes it and does not write a second one.

## Artifacts

```text
<spec root>/<feature>/
├── spec.md                     # baseline — the complete current behavior
├── tech.md                     # baseline design — overview + backend
├── tech.api.md                 # baseline contract, if the feature exposes one
├── tech.frontend.md            # baseline client design, if any
├── changes/                    # in flight — the directory is the list; no status field
│   ├── <date>-<slug>.spec.md
│   ├── <date>-<slug>.tech.md   # + .tech.api.md / .tech.frontend.md, only the layers touched
│   └── <date>-<slug>.md        # small change — one doc, spec + tech
└── archive/                    # absorbed, filenames unchanged
```

Where a change is in its life is told by its directory, not by a field: `changes/` in flight, `archive/` absorbed, shipped-or-not a human fact.

## Gates

Each step checks its own gate first and stops when it fails — never write downstream of a missing upstream.

- **No baseline, no change.** A change spec without a baseline `spec.md` has no 「现状」 to quote and nothing to be archived into. If it is missing, stop and ask which case applies:
  1. **New feature** → write the baseline first and ship it; changes come later.
  2. **Feature exists in code but was never spec'd** → generate the baseline from the code first (`/spec <feature>` extracts the rules in product language and asks the owner for the why and the trade-offs — a transcription of the code is not a baseline), have the owner skim it, then write the change against it. One extra step now beats a baseline nobody trusts.
  3. **It's tiny** → the smallest honest baseline is 「背景与目标」+「边界与取舍」+「功能描述」; everything else may be deleted. Then the change.
- **No spec, no tech.** A missing baseline `tech.md` follows the same pattern: derive it from the code, don't skip it.
- **Small change, one doc.** `/spec` and `/tech` share the four criteria and the one combined file; whoever runs second finds it and stops. If a criterion breaks mid-draft, split into `.spec.md` + `.tech.md`.
- **No spec/tech, basic review only.** `/code-review` without them falls back to best practice — and says so, because conformance could not be checked.
- **Archive after the iteration ships.** No status field to read: the user runs `/archive` when the iteration is live, the skill lists what it will absorb and waits for a go, and an unshipped change is simply excluded from that run.
