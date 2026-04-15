# Categories

The hub uses a **curated canonical list** (`CATEGORIES.md`) rather than free-form tags. Target: ≤20 broad categories. Tags handle fine-grained attributes.

## Current canonical set (19)

| Category | Scope |
|---|---|
| `ai` | LLM patterns, RAG, agents, embeddings, prompt engineering |
| `apm` | APM, observability, tracing, metrics, logging |
| `arch` | System design, boundaries, scaling, consistency |
| `backend` | Server-side patterns, API design, middleware |
| `cli` | Command-line tooling, shell scripting, argument parsing |
| `data` | ETL, pipelines, streaming, batch, analytics |
| `db` | Schema design, migrations, query patterns, indexing |
| `debug` | Debugging workflows, profiling, root-cause analysis |
| `devops` | CI/CD, infrastructure-as-code, deployment, containers |
| `docs` | Documentation writing, API docs, diagrams, changelog |
| `frontend` | UI frameworks, rendering, state management |
| `game-dev` | Game engines, combat, RNG/gacha, status effects |
| `git` | Branching, hooks, rebase patterns, monorepo workflows |
| `misc` | Doesn't fit above — revisit during `/skills_cleanup` |
| `mobile` | iOS, Android, React Native, cross-platform |
| `refactor` | Code transformation, migration patterns |
| `security` | Auth, crypto, OWASP, secret management |
| `testing` | Unit, integration, e2e, fixtures, mocking |
| `workflow` | Process/team patterns, review protocols, release flows |

## Rules

1. **Skills must use a canonical category**. Check `CATEGORIES.md` or this page before inventing one.
2. **Knowledge has a wider vocabulary**: `api`, `decision`, `pitfall`, `domain`, `reference` are valid in addition to the skill set. Knowledge is inherently diverse and the strict canonical list would force mislabeling.
3. **Tags carry nuance** — use them for language, framework, layer, technique. Example: a skill in `testing` with `tags: [playwright, flakiness, retry]`.

## Proposing a new category

Before adding one:

1. **Check tags first** — many "new categories" are better expressed as tags. Would `backend` + `tags: [async]` do?
2. **Check misc** — if this is a one-off, `misc` is fine. Categories earn their spot by having ≥3 members.
3. **Open a PR** with:
   - A new row in `CATEGORIES.md`
   - At least one skill using the new category (in the same PR)
   - A justification explaining why existing categories + tags don't fit

## Remapping

When importing external skills (e.g., via `/skills_import_git`) whose categories don't match canonical, remap at import time. Example mapping used for the mattpocock import:

| Source | → | Canonical |
|---|---|---|
| `design` | → | `misc` |
| `devtools` | → | `cli` |
| `meta` | → | `misc` |
| `planning` | → | `workflow` |
| `writing` | → | `docs` |

Document the remapping in the import PR body.

## See also

- [[Concepts Skill vs Knowledge]]
- [[Concepts Frontmatter Spec]]
- [[Contributing]]
