# Authoring a Paper

Step-by-step walkthrough for composing a new `paper/` entry — including how to actually run the experiment loop and close it.

Pre-read: [Paper Layer](Concepts-Paper-Layer) for the conceptual model, types, and schema rules.

---

## 0. Decide your `type` first

| Picking… | When |
|---|---|
| `hypothesis` | You can write `if X, then Y` and a measurable experiment that would prove or refute it |
| `survey` | You're synthesising the current landscape across N existing entries — no experiment, just structure |
| `position` | You're arguing for a hub-wide rule or convention based on existing evidence — no experiment |

A paper without one of these shapes is probably a blog post or RFC. The compose flow will refuse to start without a non-empty `premise.if/then`.

---

## 1. Pre-flight

```
/hub-status
/hub-paper-list                         # browse existing papers in your category
/hub-find --kind paper "<topic>"        # check no sibling paper covers the same thesis
/hub-find "<topic>"                     # scan all kinds for the entries you'll cite
```

If you discover an existing paper covering the same thesis, prefer adding a perspective to it (via PR) rather than creating a near-duplicate.

---

## 2. Compose

```
/hub-paper-compose <slug>
```

The interactive flow walks **premise-first** — `premise.if/then` is collected before anything else. This is structural by design: a paper without a premise isn't a paper.

Order:

1. **Slug + category** — kebab-case, from `CATEGORIES.md`
2. **Type** — `hypothesis` / `survey` / `position`
3. **Premise** — `if` and `then`, both non-empty after stripping whitespace
4. **`examines[]`** — at least 1, can be many. For each:
   - Pick `kind: skill | knowledge | technique | paper` (paper added in v0.2.1)
   - Pick `ref` (must resolve on disk)
   - Assign a compact `role` label (≤ 30 chars: `subject`, `baseline`, `counter-evidence`, `prior-paper`)
   - Optionally add a `note:` for long-form prose — the body section will display `note` if present
5. **`perspectives[]`** — at least 2. Each is `{ name, summary }`. Aim for genuinely different angles (cost vs cognition, enforcement vs migration, optimist vs pessimist) — repeating the same angle in different words is a smell.
6. **`proposed_builds[]`** — optional but expected. For each:
   - `slug`, `summary`, `scope` (`poc | demo | production`)
   - `requires[]` — non-triviality gate: list the corpus refs the build would actually consume. Empty `requires[]` triggers a WARN.
7. **`experiments[]`** — for `type: hypothesis`, plan at least one. Each is `{ name, hypothesis, method, status: planned, … }`. Leave `result` / `supports_premise` / `observed_at` null until the experiment actually completes.
8. **`outcomes[]`** — empty at compose time. Populated later when an experiment completes and produces corpus changes.
9. **`status: draft`**, `retraction_reason: null`.

The compose flow then writes the frontmatter + a body template:

```
# <Title>

## Premise
(see frontmatter)

## Background
Cite examines[]. Explain why this paper exists.

## Perspectives
### <name 1>
### <name 2>

## External Context
## Proposed Builds
## Open Questions
## Limitations
```

The `## References (examines)` and `## Build dependencies` body sections are **auto-generated** by `bootstrap/tools/_inject_references_section.py` after the compose step — don't write them by hand.

---

## 3. Verify

```
/hub-paper-verify <slug>
```

Auto-runs after compose. Checks 15 rules:

- Frontmatter parses; required keys present
- Premise non-empty
- `examines[]` refs resolve
- `perspectives[]` length ≥ 2
- `description` ≤ 120 chars
- `type` valid; `status` valid
- For `hypothesis` papers reaching `status: implemented`: at least one completed experiment with non-null `result` and `supports_premise`
- `retracted` papers carry a `retraction_reason`
- `proposed_builds[].requires[]` refs resolve (kind ∈ skill/knowledge/technique — paper banned in this path)
- Non-triviality WARN: empty `requires[]` or `requires[]` that just echoes `examines[]`
- `experiments[].built_as` resolves to `example/<ref>/`
- Completed experiments have `result`, `supports_premise`, `observed_at`

The verifier is **structural only**. Whether your premise is *correct* is reviewer judgment.

---

## 4. Iterate the body

```
/hub-paper-show <slug>                  # body + inline-expanded examines/requires + experiments table
```

A good paper body:

- **States the premise as a falsifiable claim** in the Background section, not just by reference to the frontmatter
- **Justifies each perspective** with a concrete reasoning chain — not just "Cost Model: it costs more". *Why* does it cost more, *under what conditions*, and *what would make the answer change*?
- **Ties proposed builds to specific corpus refs** — this is what `requires[]` formalizes; the body explains *why* those refs are the dependency
- **Names limitations honestly** — what assumptions, what data is missing, what would invalidate the conclusion. Limitations sections that read like "everything is fine" usually fail review.

A paper whose body restates its frontmatter without elaboration probably should be a knowledge entry instead.

---

## 5. Run the experiment (`hypothesis` papers only)

This is the loop the layer exists for. Two paths:

### Path A — experiment fits inside the hub

```
/hub-make <hypothesis-name>             # creative build that may produce example/<slug>/
/hub-publish-example <slug> --pr        # ship the example
```

Then update the paper:

```yaml
experiments:
  - name: <existing>
    status: completed                   # was: planned
    result: |
      Wall-clock decreased 38% at N=4, plateaued at N=6,
      regressed 12% at N=8 vs N=1 baseline.
    supports_premise: partial            # was: null — yes | no | partial
    observed_at: 2026-04-25
    built_as: example/coordinator-overhead-benchmark   # path under example/
```

### Path B — experiment is external

External benchmark, prod metric, retrospective analysis. Same frontmatter update, with `built_as: null` and a body section pointing to where the data lives (Grafana board, postmortem doc, internal repo).

Either path: re-run `/hub-paper-verify` after updating. Rule 15 (completed-experiment completeness) catches missing fields.

---

## 6. Close the loop

If the experiment **supports** the premise:

- Move to `status: implemented`
- Optionally add to `outcomes[]`: `produced_skill` / `produced_knowledge` / `produced_example` / `produced_technique` / `produced_pitfall` references that the experiment caused to ship

If the experiment **partially supports** the premise:

- Rewrite `premise.then` to capture the refined finding
- Add to `outcomes[]` the refined corpus entry (often a new knowledge entry with the precise condition)
- Move to `status: implemented` with the rewritten premise

If the experiment **refutes** the premise:

- Either rewrite the premise (and document the rewrite in the Provenance section), or
- Move to `status: retracted` with a non-null `retraction_reason` describing what was learned and why the paper is now archived

The schema doesn't enforce which path you take — that's reviewer judgment. It just enforces that *one of them happens* before `status: implemented` is allowed.

### Real example

`paper/workflow/parallel-dispatch-breakeven-point` shipped as `draft` with a single hypothesis. After running the experiment:

- Result: the threshold varied by task type, not by a single coverage %
- `supports_premise: partial`
- Action: rewrote `premise.then` to express the task-type-conditional threshold; emitted `outcomes[]: [produced_knowledge: workflow/parallel-dispatch-task-class-thresholds]`
- Status: `draft → implemented`

---

## 7. Publish

```
/hub-paper-list --drafts-only           # confirm staged
/hub-publish --only paper --pr          # branch + PR (paper-only)
# or:
/hub-publish --pr                       # one branch + PR for skill / knowledge / technique / paper
```

Knowledge commits land first so papers can reference fresh slugs in the same branch (this also applies to outcomes[] that produce new knowledge in the same session).

---

## 8. After merge

```
/hub-sync
/hub-paper-list                         # confirm landed
```

Newly merged papers are searchable via `/hub-find --kind paper`. The §11 retraction signal recomputes — if it's silent, you're good. If it fires (≥ 5 papers, ≥ 60 % empty experiments + outcomes), the layer is asking for either more closed loops or an honest archival.

---

## Common pitfalls

- **Premise that isn't falsifiable** — "the technique layer is good" cannot be proven or disproven. Rewrite to "the technique layer's citation distribution at N=100 is power-law with top-20% receiving ≥ 80% of citations" — same intuition, falsifiable.
- **Single perspective dressed as 2-3** — three sub-headings of the same argument fail the spirit of `perspectives[] ≥ 2`. The verifier doesn't catch this; review will.
- **`proposed_builds[]` that propose the paper itself** — rule 13 WARN. If your build is just "write this paper", the build adds nothing structural; remove it or expand to actual downstream work.
- **`status: implemented` without a completed experiment** for `type: hypothesis` papers — rule 10 FAIL. Either complete the experiment (the loop the layer exists for) or stay at `draft`.
- **Citing a paper that doesn't exist yet** — v0.2.1 allows `examines[].kind: paper`, but the ref must resolve. Compose the cited paper first, or remove the citation.
- **Empty `external_refs[]`** — common, not a bug. The verifier doesn't check URL reachability; populate via `/hub-research` later if useful.

---

## See also

- [Paper Layer](Concepts-Paper-Layer) — concept page (types, schema rules, exploration loop)
- [Authoring Techniques](Workflows-Authoring-Techniques) — sibling flow
- [Workflows-Publishing](Workflows-Publishing) — the shared publish flow
- [`docs/rfc/paper-schema-draft.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/paper-schema-draft.md) — full schema spec
