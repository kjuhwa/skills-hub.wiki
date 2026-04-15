# Maintenance Workflows

Keep the hub healthy as it grows. All maintenance commands default to **dry-run** — they report, they don't write, unless you pass `--apply`.

## `/skills_cleanup`

Scans the remote for quality issues:

- **Malformed SKILL.md** — missing required frontmatter fields
- **Orphans** — skill directories without a SKILL.md
- **Duplicates** — same name across categories, or ≥80% description similarity
- **Stale** — no commits touching the skill in `--stale-days=<n>` (default 365)
- **Index drift** — `index.json` doesn't match actual files on disk
- **Category violations** — `category:` field not in `CATEGORIES.md` (skills only; knowledge has a wider vocabulary)

```
/skills_cleanup                 # full dry-run report
/skills_cleanup --reindex       # focus the report on index drift
/skills_cleanup --apply         # act on the findings (creates a PR)
```

With `--apply`, fixes are bundled into a PR on branch `skills/cleanup-<date>` — one commit per category of fix. **Never auto-deletes a stale skill** — that's always a human call in PR review.

### Reindex

A common chore after any publish PR:

```
/skills_cleanup --reindex --apply
```

Rebuilds `index.json` (the flat catalog at repo root) from actual SKILL.md files. Regenerated list is sorted alphabetically by `name`. Existing entries are preserved byte-for-byte when possible.

## `/skills_refactor`

Scans the remote for **merge and split candidates** in one pass:

- **Merge candidates** — skills with near-duplicate descriptions and overlapping tags
- **Split candidates** — skills whose body covers multiple distinct concerns

Produces draft refactor plans under `.skills-draft/` (not the remote). Review and publish via the usual pipeline.

## `/skills_merge`

Combines 2+ remote skills into a single new draft:

```
/skills_merge <slug-a> <slug-b> [<slug-c>...]
```

Result: a new `skills/<cat>/<merged-name>/SKILL.md` draft. The source skills aren't deleted yet — the publish PR can supersede them by adding `supersedes: [<old-slugs>]` to the merged skill's frontmatter.

## `/skills_split`

Opposite of merge — decompose one skill into N focused drafts:

```
/skills_split <slug> --into <new-slug-a>,<new-slug-b>
```

Each new draft covers one concern. The original stays in place until you publish and mark it `superseded_by: [<new-slugs>]`.

## `/skills_sync`

Refresh installed skills in your current project to latest versions from the remote:

```
/skills_sync                     # latest
/skills_sync <skill-name>@v1.2.0 # pin a specific version
/skills_sync --rollback          # revert to previous-synced set
```

## Cadence

Suggested rhythm:

- **After each publish PR** → `/skills_cleanup --reindex --apply`
- **Monthly** → `/skills_cleanup` (full dry-run), address malformed + duplicates
- **Quarterly** → `/skills_refactor`, evaluate merge/split candidates
- **Before a major release** → `/skills_cleanup --apply` with all categories of fix

## See also

- [[Workflows Publishing]]
- [[Slash Commands]]
