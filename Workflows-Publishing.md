# Publishing Workflow

From local drafts to a merged PR on `kjuhwa/skills-hub`.

## Commands

| Command | When |
|---|---|
| `/skills_publish` | Skill drafts only |
| `/knowledge_publish` | Knowledge drafts only |
| `/publish_all` | Both kinds from the same extraction round — one PR |

## The publish pipeline

Each command follows the same shape:

1. **Enumerate drafts** (walking `.skills-draft/` or `.knowledge-draft/`)
2. **Dry-run** — show a table of `NEW / UPDATE / NOOP` decisions
3. **Confirm** — publish all / per-row review / abort
4. **Branch** — cut a release branch from `origin/main`
5. **Commit** — per-draft commits (or a single batch commit for bulk imports)
6. **Tag** — annotated tag `skills/<name>/v<version>` for each new skill (knowledge gets no tags)
7. **Push + PR** — `gh pr create` with a body summarizing changes
8. **Archive** — move published drafts to `_published/<date>/`

## Branch naming

- `release/<date>-<slug>` — single-slice release
- `release/combined-<date>` — `/publish_all`
- `skills/cleanup-<date>` — `/skills_cleanup --apply`
- `skills/reindex-<date>` — reindex-only PR

## Version rules

- **NEW**: default to `0.1.0-draft`. Bumped to `1.0.0` in a follow-up PR after real use.
- **UPDATE**: SemVer bump based on impact — patch for wording fixes, minor for new triggers, major for breaking frontmatter.
- Never retag an existing version; always bump.

## NEW vs UPDATE vs NOOP

The dry-run classifies each draft:

- **NEW** — no existing entry with this slug on remote
- **UPDATE** — exists but content differs (ignore line-ending diff-only changes)
- **NOOP** — exists and byte-identical → skip, archive draft locally

A frequent source of false UPDATEs is CRLF vs LF. The publisher strips trailing CR before diffing.

## Publishing external imports

After `/skills_import_git`, drafts land in `_parking/external-<date>/<source>/`. These are **not** picked up by `/skills_publish` — you must first **promote** them to the active draft tree.

Promotion steps:

1. Review each draft in parking
2. Fix frontmatter (especially `category` — external categories often non-canonical)
3. Move to `.skills-draft/<category>/<name>/` or `.knowledge-draft/<category>/`
4. Run `/skills_publish` or `/publish_all` as usual

## Post-merge: reindex

`index.json` isn't touched by publish PRs — it's rebuilt separately:

```
/skills_cleanup --reindex --apply
```

This creates a follow-up PR that adds the new entries to the flat catalog. See [[Workflows Maintenance]].

## Don't

- **Don't push to `main` directly.** Always via PR.
- **Don't `--force-push`** on published branches.
- **Don't skip the dry-run.** The commands enforce it.
- **Don't hand-edit `index.json`.** Use `/skills_cleanup --reindex`.

## See also

- [[Workflows Maintenance]] — cleanup, reindex, merge, split
- [[Workflows Extraction]]
- [[Contributing]]
