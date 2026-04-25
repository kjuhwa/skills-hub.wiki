# Technique Layer

A **technique** is a composition recipe that references 2 or more atoms (`skill/`, `knowledge/`) and gives them a coordinated shape. Techniques sit between atoms and complete examples on the **enforcement axis** — like atoms, they pass or fail a structural lint, but they capture *patterns of combination* that are too small to be a full example and too large to live inside a single skill.

Path: `technique/<category>/<slug>/TECHNIQUE.md` · Schema: [`docs/rfc/technique-schema-draft.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/technique-schema-draft.md) · Current count: **17**.

---

## Why exist (and not `/hub-merge`)

`/hub-merge` consolidates overlapping entries by **absorbing** them — the source skills disappear, their `Pattern` sections collapse into one, and the new merged entry is the canonical home for the procedure. Good for true duplicates, lossy when the atoms still have independent lives.

A technique **references** atoms by path. Each atom keeps its own version, its own evolution, its own use elsewhere. The technique is the canonical home for *the pattern of combination*, not for the procedure itself.

Practical test:

| Question | Use |
|---|---|
| "Are these two skills basically the same procedure?" | `/hub-merge` |
| "These three skills + one knowledge entry compose a pattern I keep reaching for, but each of them stands on its own." | `technique/` |
| "I just discovered a brand-new procedure not yet in the hub." | `skill/` |

---

## What a `TECHNIQUE.md` looks like

```yaml
---
version: 0.1.0
name: safe-bulk-pr-publishing
description: Author N PRs serially, anchor a rollback tag, then merge in batch with conflict recovery.
category: workflow
tags: [bulk-publish, rollback, conflict-recovery]

composes:
  - kind: skill
    ref: workflow/parallel-build-sequential-publish
    role: orchestrator
    note: optional long-form prose for the body section
    version: "^1.0.0"
  - kind: skill
    ref: workflow/rollback-anchor-tag-before-destructive-op
    role: failure-recovery
    version: "^1.0.0"
  - kind: knowledge
    ref: workflow/batch-pr-conflict-recovery
    role: conflict-resolution
    version: "*"

binding: loose          # loose: semver range | pinned: exact version

verify:
  - "every composes[].ref resolves on disk"
  - { cmd: ./verify.sh }
---

# Safe Bulk PR Publishing
> One-line positioning paragraph.

## When to use
…

## When NOT to use
…

## Phase sequence
(describe how the composes[] are invoked in order)
```

The body section `## Composes` is auto-generated from frontmatter by `bootstrap/tools/_inject_references_section.py` so the human-readable view doesn't depend on horizontal-scrolling frontmatter tables. See [PR #1111](https://github.com/kjuhwa/skills-hub/pull/1111).

---

## Schema rules (v0.1)

The verifier (`/hub-technique-verify`) is **structural only**:

1. Frontmatter parses; required fields present (`name`, `description`, `category`, `composes`, `binding`)
2. `composes[]` length ≥ 2
3. Every `composes[].ref` resolves on disk relative to its kind root (`skills/<ref>/SKILL.md`, `knowledge/<ref>.md`)
4. `composes[].kind` ∈ {`skill`, `knowledge`} — **technique-to-technique nesting is forbidden in v0** (the absorbing/composition collision is hard to reason about; revisit when ≥ 5 real techniques call for it)
5. `description` ≤ 120 chars (warn unless `--strict`)
6. `name` matches the containing folder name
7. Versions: `loose` accepts semver ranges (`^1.0.0`, `~1.2`, `*`), `pinned` requires exact

The verifier never checks whether the *composition makes sense*. That's reviewer judgment.

---

## `composes[]` field details

| Field | Required | Notes |
|---|---|---|
| `kind` | yes | `skill` or `knowledge`. Enforced at lint. |
| `ref` | yes | Kind-root-relative physical path. Pilot finding: this can diverge from frontmatter `category` of the atom — always use the actual disk path. |
| `role` | yes | Short label (≤30 chars), e.g. `orchestrator`, `failure-recovery`. The compact label keeps frontmatter tables narrow on GitHub preview. |
| `note` | no | Optional long-form prose. The body's `## Composes` section displays `note` if present, falling back to `role`. |
| `version` | no | Semver range (loose) or exact (pinned). Default `*`. |

The `role` / `note` split was added so YAML frontmatter renders narrow on GitHub previews while preserving full prose in the body section. See `bootstrap/tools/_compress_role.py` and the [authoring workflow](Workflows-Authoring-Techniques).

---

## When to choose technique over skill

```
                     "Is this a single procedure that produces one output?"
                                          │
                              ┌───── yes ──────┐
                              ▼                ▼
                          skill          "Does it combine ≥ 2 existing
                                          atoms in a recurring shape?"
                                                   │
                                       ┌──── yes ────┐
                                       ▼              ▼
                                   technique     "Are the atoms
                                                  still independently
                                                  useful elsewhere?"
                                                      │
                                              ┌── no ───┐
                                              ▼         ▼
                                          /hub-merge  technique
```

Heuristic: if removing the technique would leave the atoms equally useful, you've found the right layer. If the atoms only make sense in this combination, consider `/hub-merge`.

---

## Authoring flow

```
/hub-technique-compose <slug>      # interactive — pick atoms, assign roles, write body
/hub-technique-verify <slug>       # structural gate (auto-runs after compose)
/hub-technique-show  <slug>        # body + expanded composes[] with inline atom descriptions
/hub-technique-list                # local drafts + installed
```

Composition happens against the already-synced `~/.claude/skills-hub/remote/` cache. Stale cache → `/hub-sync` first.

The compose flow:

1. Validate slug (must be kebab-case; must not collide with installed or drafts)
2. Collect frontmatter (description ≤120 chars, category from `CATEGORIES.md`, tags, binding)
3. Iteratively pick atoms — for each, search via `/hub-find`, assign a `role`, optionally pin a `version`. Refuses `kind: technique` (no nesting). Minimum 2 atoms required.
4. Optionally scaffold `verify.sh`
5. Write `TECHNIQUE.md` + auto-inject `## Composes` body section
6. Run `/hub-technique-verify` immediately

Drafts land at `.technique-draft/<category>/<slug>/`. `/hub-publish --pr` ships them via the same flow as skills/knowledge.

---

## Examples

### Linear pipeline
`technique/workflow/safe-bulk-pr-publishing` composes orchestrator + rollback anchor + conflict-recovery.

### Hierarchical ladder (fan-in retry)
`technique/ai/agent-fallback-ladder` composes 2-tier baseline + tier-ordering rule + circuit-breaker pitfall + retry-strategy pitfall.

### Saga with compensation chain
`technique/arch/saga-with-compensation-chain` composes a forward-step skill + a compensation-step skill + a compensation-trigger pitfall.

### Strangler fig
`technique/arch/strangler-fig-traffic-shifting` composes traffic-router skill + canary skill + rollback knowledge.

### Multi-peer quorum
`technique/arch/multi-peer-quorum-decision-loop` composes vote-collector skill + tie-break rule + quorum-config knowledge.

Browse all 17: [`technique/`](https://github.com/kjuhwa/skills-hub/tree/main/technique) or `/hub-technique-list`.

---

## What v0 does **not** support

- Technique-to-technique composition (nesting). Forbidden until ≥ 5 real techniques exist and the absorption semantics are settled.
- Cross-version pinning across atoms (a technique cannot say "skill A at v1.0 paired with skill B at exactly v2.3").
- `verify.sh` is single-line bash sanity only — no integration test framework yet.
- Auto-installation of all `composes[]` atoms when a technique is installed (planned; today the user installs them individually).

---

## See also

- [Skill vs Knowledge](Concepts-Skill-vs-Knowledge) — the atomic layer beneath
- [Paper Layer](Concepts-Paper-Layer) — the exploration axis sibling
- [Authoring Techniques](Workflows-Authoring-Techniques) — step-by-step compose flow
- [`docs/rfc/technique-schema-draft.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/technique-schema-draft.md) — full schema spec
- [`docs/rfc/technique-layer.md`](https://github.com/kjuhwa/skills-hub/blob/main/docs/rfc/technique-layer.md) — original RFC and pilot evidence
