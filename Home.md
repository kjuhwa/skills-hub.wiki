# skills-hub Wiki

Welcome. This wiki is the **user manual** for skills-hub — a 4-tier knowledge stack for Claude Code.

The [README](https://github.com/kjuhwa/skills-hub) is the 30-second pitch. This wiki is where you come when you actually want to do something.

## What is skills-hub?

A versioned, schema-validated catalog spanning four layers:

| Layer | What it is | Count |
|---|---|---|
| **`paper/`** | Hypothesis-driven argument with experiments and outcomes (the **exploration axis**) | 15 |
| **`technique/`** | Composition recipe — references 2+ atoms, never copies (the **enforcement axis**) | 17 |
| **`skill/`** | Atomic, executable procedure (recipe with triggers) | 1,105 |
| **`knowledge/`** | Atomic, non-executable fact / decision / pitfall | 894 |
| **`example/`** | Ready-to-install reference projects | 29 |

The atoms (`skill` + `knowledge`) are the **foundation**. Techniques compose them into reusable patterns. Papers examine the corpus, propose downstream builds, and — for `type: hypothesis` — close the loop with experiments that can refute or refine their own premise.

```mermaid
graph TB
  subgraph exploration["exploration axis (loop-closing)"]
    direction LR
    P[("📄 paper<br/>premise → experiment → outcomes")]
  end
  subgraph enforcement["enforcement axis (pass/fail lint)"]
    direction LR
    T(["🔗 technique<br/>composes 2+ atoms"])
    subgraph atoms["atoms"]
      direction LR
      S[/"⚡ skill"/]
      K[/"💡 knowledge"/]
    end
  end
  E[(["🧪 example"])]
  P -.examines.-> T
  P -.examines.-> S
  P -.examines.-> K
  P -.examines.-> P
  T --composes--> S
  T --composes--> K
  P --proposed_builds--> E
```

The **live citation graph** is auto-generated from `citations.json` and committed to the repo at [`docs/citation-graph.mmd`](https://github.com/kjuhwa/skills-hub/blob/main/docs/citation-graph.mmd). It currently spans 15 papers · 17 techniques · 54 cited atoms; implemented papers are solid-blue, drafts are dashed. View it rendered by GitHub at [the raw .mmd file](https://github.com/kjuhwa/skills-hub/blob/main/docs/citation-graph.mmd) (GitHub auto-renders Mermaid in `.mmd` files since 2022).

Round-trip workflow: **extract** from your projects → **review** → **publish** back to the hub. Works with vanilla [Claude Code](https://github.com/anthropics/claude-code); integrates deeper with [oh-my-claudecode (OMC)](https://github.com/Yeachan-Heo/oh-my-claudecode).

## Quick paths

| If you want to… | Start here |
|---|---|
| Install skills-hub in your environment | [[Getting Started]] |
| Understand the four-layer model | [[Concepts Skill vs Knowledge]] |
| Author a composition recipe | [[Concepts Technique Layer]] · [[Workflows Authoring Techniques]] |
| Run a hypothesis through to outcomes | [[Concepts Paper Layer]] · [[Workflows Authoring Papers]] |
| See every slash command at a glance | [[Slash Commands]] |
| Extract patterns from a project you just finished | [[Workflows Extraction]] |
| Publish drafts back to the hub | [[Workflows Publishing]] |
| Troubleshoot | [[FAQ]] |
| Contribute a new skill / category | [[Contributing]] |

## Design principles

- **Two axes, four layers** — the enforcement axis (atoms → techniques) holds patterns that pass/fail a structural lint; the exploration axis (papers) holds hypotheses that close their own loops via experiments. Each layer has a distinct schema gate; none is allowed to substantively validate another's content.
- **Composition over absorption** — `/hub-merge` *absorbs* atoms when they're true duplicates. `technique/` *references* atoms when they still have independent lives. Pick the right tool.
- **Premise-first authoring** — papers cannot start without a non-empty `if/then`. The compose flow refuses any other field collection until the premise is in place.
- **Closing loops is the point** — for `type: hypothesis` papers, `status: implemented` requires at least one completed experiment with a non-null `result` and `supports_premise`. The schema watches itself: ≥ 5 papers with ≥ 60 % empty experiments + outcomes triggers a layer-retraction signal.
- **Progressive disclosure** — frontmatter is terse and machine-readable; body sections are opt-in detail. Long `role:` prose lives in optional `note:` fields and gets rendered in body sections automatically.
- **Canonical categories** — curated list (`CATEGORIES.md`) over free-form tags. Tags handle the long tail.
- **Review gates** — every extraction lands as a **draft**. Nothing enters the hub without a PR.
- **Reindex is a chore, not a feature** — `index.json` is auto-rebuilt by post-merge / post-commit / post-checkout git hooks; don't hand-edit.

## Status

Last refresh: **2026-04-25** · 1,105 skills · 894 knowledge entries · 17 techniques · 15 papers · 29 examples

The paper layer has now shipped **two closed loops**:

1. `paper/workflow/parallel-dispatch-breakeven-point` — premise partially refuted by its own experiment, paper rewrote itself, produced a new knowledge entry
2. `paper/arch/technique-layer-roi-after-100-pilots` — power-law citation hypothesis empirically supported (11.8% techniques cited 2+ times at N=17, predicted ≤20%); long-tail finding generalized to atom layer (97.3% orphan at N=2000)

§11 retraction signal: 2/15 implemented + 13 draft → empty-loop ratio well under the 60% threshold. Citation density: 54 of 2000 atoms cited (2.7%) — the long-tail prediction holds at scale.

---
_Edit these pages directly via GitHub's wiki UI, or clone `skills-hub.wiki.git` and push._
