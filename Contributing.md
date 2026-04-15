# Contributing

Thanks for considering a contribution. The hub grows by **curation**, not accumulation — PRs that make it sharper beat PRs that make it bigger.

## What's welcome

- **New skills** extracted from real projects (use `/skills_extract_project`)
- **Knowledge** — decisions, pitfalls, references from your domain
- **Fixes** to existing SKILL.md frontmatter, descriptions, or content
- **Bootstrap command improvements** under `bootstrap/commands/`
- **Category proposals** with justification
- **Wiki edits** — this wiki is the user manual

## What's not

- Drafts still tagged `0.1.0-draft` with no real-world use — promote to `1.0.0` first
- Skills that only work in one specific codebase — those belong in the project, not the hub
- Duplicates of existing skills without a clear "this supersedes that" story

## PR workflow

1. **Extract or author** your draft locally (`/skills_extract_project` or hand-authored SKILL.md)
2. **Review** — does it generalize? Does it pass `/skills_cleanup` dry-run?
3. **Publish** via `/skills_publish` or `/publish_all` — creates the PR for you
4. **Address review comments** — push new commits to the same branch
5. **Squash on merge** if history is noisy; keep per-skill commits if meaningful

## Frontmatter checklist

Before opening a PR, ensure each SKILL.md has:

- [ ] `name`, `description`, `category`, `version`
- [ ] `category` is in `CATEGORIES.md` (use `misc` if unsure)
- [ ] `description` reads as a single clear sentence
- [ ] `tags` has at least 3 meaningful entries
- [ ] `triggers` — if auto-invoke makes sense

For knowledge:

- [ ] `slug`, `category`, `summary`, `confidence`, `source`
- [ ] `confidence: high` only if verified in production

## Proposing a new category

See [[Concepts Categories]]. TL;DR:

1. Check tags first — they usually suffice
2. If truly new, add a row to `CATEGORIES.md` in the same PR
3. PR description must justify why existing categories + tags are insufficient
4. At least one skill must use the new category in the same PR

## Style

- **Description** — one sentence, present tense, starts with a verb or a noun phrase
- **Body** — headings use `##` (not `#`), bullets over prose where possible
- **Code blocks** — specify language for syntax highlighting
- **Links** — relative within the hub; absolute for external

## Review expectations

PRs are reviewed on:

- **Fit** — is this worth promoting across projects?
- **Clarity** — could a stranger use this skill without knowing your codebase?
- **Scope** — is it one skill or should it be split?
- **Overlap** — does this duplicate an existing skill? (dedupe on merge)

Reviews aim to be fast. If a PR sits >7 days without review, ping on the issue tracker.

## Licensing

Contributions are released under the repo's MIT license. Don't PR content you don't have rights to redistribute. External imports (`/skills_import_git`) must cite source + license in the import PR body.

## Code of conduct

Be kind. Assume good faith. Critique ideas, not people.

## See also

- [[Getting Started]]
- [[Workflows Publishing]]
- [[Concepts Frontmatter Spec]]
