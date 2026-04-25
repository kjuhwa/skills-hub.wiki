# Paper Layer

A **paper** is a hypothesis-driven argument that examines existing corpus entries from multiple perspectives, proposes downstream builds, and — for `type: hypothesis` — closes the loop with concrete experiments and outcomes. Papers sit on the **exploration axis** of the hub, parallel to (not replacing) the enforcement axis where atoms and techniques live.

Path: `paper/<category>/<slug>/PAPER.md` · Schema: [`docs/rfc/paper-schema-draft.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/paper-schema-draft.md) · Current count: **15**.

---

## Why a separate axis?

Every other primitive has a pass/fail test:

| Primitive | Pass/fail test |
|---|---|
| skill | Does it run? Does the frontmatter parse? |
| knowledge | Does the frontmatter parse? |
| technique | Do `composes[]` refs resolve? Is there no nesting? |
| example | Does the build work? |

There was no first-class place for **"what if"** arguments — essays that examine multiple corpus entries together, apply multiple perspectives, propose new builds, and (since v0.2) actually run experiments to test the premise. Such arguments live elsewhere as RFCs, blog posts, or session transcripts — none of which are durable, cite-able, or schema-validated.

Papers fill that gap **without becoming an enforcement layer**. The verifier (`/hub-paper-verify`) checks structure, never substance. Whether a premise is *correct* is a reviewer judgment, never a lint rule.

---

## What a `PAPER.md` looks like

```yaml
---
version: 0.2.0
name: parallel-dispatch-breakeven-point
description: Above what prior-coverage % does parallel subagent dispatch become net negative?
category: workflow
tags: [parallelism, cost-curve, threshold, hypothesis]
type: hypothesis                        # hypothesis | survey | position

premise:                                 # REQUIRED — what makes this a paper
  if: A multi-agent orchestrator dispatches N parallel sub-agents
  then: Coordinator overhead grows with N while parallelism gain saturates …

examines:                                # cite the corpus
  - kind: skill | knowledge | technique | paper   # paper added in v0.2.1
    ref: workflow/parallel-build-sequential-publish
    role: orchestrator-baseline          # short label, ≤30 chars
    note: optional long-form prose

perspectives:                            # ≥ 2 required
  - name: Cost Model
    summary: …
  - name: Failure Modes
    summary: …

external_refs: []                        # URLs from /hub-research, may be empty
proposed_builds:                         # downstream apps/experiments
  - slug: coordinator-overhead-benchmark
    summary: …
    scope: poc                           # poc | demo | production
    requires:                            # non-triviality gate (see §13)
      - kind: skill
        ref: agents/basic-agent-runner
        role: harness-runtime

experiments:                             # NEW in v0.2 — closes the loop
  - name: coordinator-curve
    hypothesis: Wall-clock plateaus past N=4
    method: Dispatch annotate-100-files at N ∈ {1,2,4,6,8,12}…
    status: planned                      # planned | running | completed | abandoned
    built_as: null                       # ref to example/<slug> if shipped
    result: null                         # populated on completion
    supports_premise: null               # yes | no | partial
    observed_at: null                    # ISO date

outcomes: []                             # produced_skill | produced_knowledge | …
status: draft                            # draft | reviewed | implemented | retracted
retraction_reason: null
---
```

The body section `## References (examines)` and `## Build dependencies (proposed_builds)` are auto-generated from frontmatter, so the human-readable view doesn't depend on horizontal-scrolling YAML tables. See [PR #1111](https://github.com/kjuhwa/skills-hub/pull/1111).

---

## Three paper types

| `type:` | Premise shape | Experiments required for `status: implemented`? |
|---|---|---|
| `hypothesis` | Predictive — "if X, then Y" | **Yes** — at least one completed experiment with non-null `result` and `supports_premise` |
| `survey` | Synthetic — "across these N corpus entries, here is the landscape" | No |
| `position` | Argumentative — "we should adopt rule X because…" | No |

Missing `type` defaults to `hypothesis` for backward compatibility.

---

## The exploration loop (hypothesis papers)

```
draft  ──── propose premise ────►  reviewed  ──── design experiment ────►  running
                                                                              │
                                                                              ▼
                                                    completed (result + supports_premise)
                                                                              │
                                          ┌───────────────────────────────────┤
                                          ▼                                   ▼
                                  premise refined                    premise refuted
                                  via outcomes[]                     status: retracted
                                  + paper rewrite                    retraction_reason set
                                          │
                                          ▼
                                  status: implemented
                                  + new corpus entries via outcomes[]
                                  (produced_skill / produced_knowledge / produced_technique
                                   / produced_pitfall / produced_example)
```

The loop matters because it keeps the exploration layer **honest**. A paper that never runs an experiment is just an essay; the schema lets it stay there as `status: draft` indefinitely. A paper that completes an experiment that contradicts its own premise is *expected* to rewrite itself and emit refined corpus entries — that's the layer's whole point.

### Real example

`paper/workflow/parallel-dispatch-breakeven-point` shipped with a hypothesis premise. After the experiment ran:

- The original threshold (60% prior coverage) was **partially refuted** — the actual break-even varied with task type
- The paper rewrote its `premise.then` to capture the refined finding
- `outcomes[]` recorded `produced_knowledge: workflow/parallel-dispatch-task-class-thresholds`
- Status moved `draft → implemented`

This is what closing the loop looks like in practice.

---

## Schema rules (v0.2.1)

The verifier (`/hub-paper-verify`) checks 15 rules across two tiers:

### v0.1 base rules

1. Frontmatter parses; required keys present (`version`, `name`, `description`, `category`, `premise`, `examines`, `perspectives`, `status`)
2. `premise.if` and `premise.then` both non-empty
3. `examines[]` length ≥ 1; every `ref` resolves on disk
4. `perspectives[]` length ≥ 2 (warn at 1, fail under `--strict`)
5. `description` ≤ 120 chars (warn unless `--strict`)
6. `name` matches the containing folder
7. `status` ∈ {`draft`, `reviewed`, `implemented`, `retracted`}
8. `external_refs[]` URL reachability is **not** checked (too flaky)

### v0.2 additions

9. `type` ∈ {`hypothesis`, `survey`, `position`}; missing defaults to `hypothesis`
10. **Implemented-status proof**: `type: hypothesis` + `status: implemented` requires ≥ 1 `experiments[]` with `status: completed`, non-null `result`, `supports_premise` set
11. **Retraction requires reason**: `status: retracted` requires non-null `retraction_reason`
12. Every `proposed_builds[i].requires[j].ref` resolves (kind ∈ skill/knowledge/technique — no paper nesting in the requires path)
13. **Non-triviality WARN**: emits when any `proposed_builds[].requires[]` is empty or contains a single ref that also appears unchanged in `examines[]`
14. `experiments[i].built_as` if present must resolve to `example/<ref>/`
15. `experiments[i].status: completed` requires `result`, `supports_premise`, `observed_at` all non-null

### v0.2.1 additions

- `examines[].kind: paper` is now allowed — citations are flat references, not compositional nesting, so the v0 ban no longer applies. `proposed_builds[].requires[]` keeps the paper ban since that path is genuinely compositional.
- Duplicate top-level frontmatter keys FAIL (catches stack-merge residue from rebased PRs)

### What is **not** verified (intentionally)

- Premise correctness
- Perspective accuracy
- External-ref URL reachability or quality
- Whether an experiment's `result` actually supports its claim
- Whether `outcomes[]` were genuinely caused by the paper

These are reviewer judgments, not lint checks. Forcing them through the verifier would flatten the exploratory content the layer exists to hold.

---

## Body structure — IMRaD (v0.2.2)

The frontmatter is the structured surface. The **body** adopts the international scientific-paper convention so closed-loop papers stay portable to preprint venues (arXiv, OpenReview, workshop submissions) and read like research notes rather than blog posts.

| `type` | Required body sections |
|---|---|
| `hypothesis` | Introduction, Methods, Results, Discussion |
| `survey` | Introduction, Discussion |
| `position` | Introduction, Discussion |

Methods and Results apply only to `hypothesis` papers. While `status ∈ {draft, reviewed}`, Methods may carry the *planned* design and Results may say `(pending)`. Once `status: implemented`, both must be substantive (advisory length ≥ 80 chars).

The auto-injected `## References (examines)` and `## Build dependencies` block lands just before `## Provenance` in IMRaD bodies (managed by `_inject_references_section.py`). Compliance is **advisory** — `_audit_paper_imrad.py` flags non-compliant papers in `precheck.py` output, but the structural verifier `/hub-paper-verify` itself stays substance-blind.

Migration from the legacy 8-heading body (Premise / Background / Perspectives / External Context / Proposed Builds / Open Questions / Limitations / Provenance) is incremental — each closed-loop paper is a candidate for IMRaD migration when reviewed.

### Optional `preprint/` directory

A paper may carry a venue-ready LaTeX render alongside `PAPER.md`:

```
paper/<category>/<slug>/
  PAPER.md             # source of truth — frontmatter + IMRaD body
  preprint/            # optional, venue-ready render
    paper.tex          # arXiv-compatible LaTeX (article class)
    references.bib     # BibTeX, populates as external_refs[] grows
    build.sh           # pdflatex + bibtex pipeline
    README.md          # source-of-truth contract documented
    .gitignore         # paper.pdf + aux files excluded
```

The preprint is **hand-mirrored** from the IMRaD body — frontmatter remains canonical, and the preprint must be updated alongside body changes. The first preprint package lives at `paper/workflow/parallel-dispatch-breakeven-point/preprint/`. Future closed-loop papers can follow the same pattern.

## The non-triviality gate (rule 13)

When a paper proposes a downstream build, the build must depend on **something more than the paper's own examines list**. If `proposed_builds[].requires[]` is:

- **Empty** → WARN: the build is trivially derivable from the paper without any corpus integration
- **One ref already in `examines[]` unchanged** → WARN: the build adds nothing structural

This catches "paper that proposes itself" — useful as a quality signal, advisory only.

---

## The §11 retraction signal

The schema watches itself:

> If ≥ 5 papers exist AND ≥ 60 % of them carry empty `experiments[]` + empty `outcomes[]`, `/hub-paper-list` emits a **layer retraction signal** — a recommendation that the paper layer be archived because it's accumulating essays without closing loops.

This is the layer's self-corrective gate. It can be silenced manually by reviewers but is meant to fire honestly. As of 15 papers in the corpus, the layer has shipped its first completed loop and the signal has not fired.

---

## `examines[]` field details

Same shape as technique's `composes[]` but with paper-citation support:

| Field | Required | Notes |
|---|---|---|
| `kind` | yes | `skill`, `knowledge`, `technique`, or `paper` (v0.2.1+) |
| `ref` | yes | Kind-root-relative physical path |
| `role` | yes | Short label (≤30 chars), e.g. `subject`, `baseline`, `counter-evidence`, `prior-paper` |
| `note` | no | Optional long-form prose; rendered in the body's `## References (examines)` section |

Long roles are split via `bootstrap/tools/_compress_role.py` into `role` (label) + `note` (prose). The body section pulls `note` if present, falling back to `role`.

---

## Authoring flow

```
/hub-paper-compose <slug>        # premise-first interactive author flow
/hub-paper-verify <slug>         # 15-rule structural gate (auto-runs after compose)
/hub-paper-show   <slug>         # body + inline-expanded examines[] + experiments table
/hub-paper-list   [--status …]   # grouped-by-status; emits §11 retraction signal at scale
```

The compose flow enforces premise-first authoring — `if/then` must be present before any other field is collected. This is a structural choice: a paper without a premise isn't a paper, it's an essay.

Drafts land at `.paper-draft/<category>/<slug>/`. `/hub-publish --pr` ships them via the same flow as skills/knowledge/techniques — knowledge commits land first so papers can reference fresh slugs in the same branch.

---

## Examples

### Cost-curve hypothesis (with completed loop)
`paper/workflow/parallel-dispatch-breakeven-point` — hypothesizes a coverage threshold above which parallel dispatch goes net negative. Experiment ran, premise was partially refuted, paper rewrote itself, produced a new knowledge entry. **Implemented.**

### Meta paper
`paper/workflow/technique-layer-composition-value` — examines whether the technique layer itself produces durable value. Self-referential by design; counter-balanced by `paper/arch/technique-layer-roi-after-100-pilots` which measures citation distribution at scale.

### Boundary-conditions paper
`paper/testing/llm-ci-triage-boundary-conditions` — maps where LLM-based CI failure triage helps vs silently hurts. Multi-perspective (cost / escalation / silent-failure mode) without yet having a completed experiment.

### Tradeoff paper
`paper/ai/llm-fallback-cost-displacement` — argues that LLM fallback ladders displace cost into tail latency and schema drift rather than saving it. Cites a sibling paper (`testing/llm-ci-triage-boundary-conditions`) via the v0.2.1 paper-citation feature.

Browse all 15: [`paper/`](https://github.com/kjuhwa/skills-hub/tree/main/paper) or `/hub-paper-list`.

---

## What v0.2.1 does **not** support

- Substance verification of any kind. The premise can be wrong, the perspectives can be flawed, the external refs can be irrelevant — none of those fail the lint. Reviewer's job.
- Cross-paper transitive citation graphs (cycle detection). v0 trusts authors not to create citation cycles.
- Auto-rendering of `experiments[]` results as charts or tables in `/hub-paper-show`. The status table is rendered; the result text is shown verbatim.
- Auto-generation of `example/<slug>/` from `proposed_builds[]` (the planned `/hub-make-from-paper` deferred to a later RFC).

---

## Common questions

**Is a paper just an RFC?**
No. RFCs propose *changes to the hub itself*. Papers examine *content already in the hub* and propose downstream builds or experiments. RFCs live in `docs/rfc/`; papers live in `paper/`.

**Can I author a paper without running its experiment?**
Yes — for `type: hypothesis`, the paper can stay at `status: draft` indefinitely with `experiments[].status: planned`. To reach `status: implemented`, the experiment must complete. For `type: survey` or `type: position`, no experiment is required at all.

**What if my experiment refutes my premise?**
Expected — that's the loop working. Either rewrite the paper's `premise.then` to capture the refined finding (and emit refined corpus entries via `outcomes[]`), or move the paper to `status: retracted` with a `retraction_reason`.

**Can a paper cite another paper?**
Yes, in `examines[]` since v0.2.1. Not in `proposed_builds[].requires[]` (compositional path stays restricted to skill/knowledge/technique).

**What's the difference between `examines[]` and `proposed_builds[].requires[]`?**
`examines[]` is what the paper *analyzes* — the corpus entries the argument is about. `requires[]` is what a *proposed downstream build* depends on — the corpus entries the build would import. They overlap but aren't the same.

---

## See also

- [Technique Layer](Concepts-Technique-Layer) — the enforcement-axis sibling
- [Skill vs Knowledge](Concepts-Skill-vs-Knowledge) — the atomic layer beneath
- [Authoring Papers](Workflows-Authoring-Papers) — step-by-step compose flow
- [`docs/rfc/paper-schema-draft.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/paper-schema-draft.md) — full schema spec
- [`docs/rfc/paper-layer.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/paper-layer.md) — original RFC and pilot evidence
