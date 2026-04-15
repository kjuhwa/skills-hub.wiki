# Importing External Skills

Bring skills and knowledge from an **arbitrary git repo** — authored by someone else, or mined from one of your own projects — into the hub as drafts.

## Command

```
/skills_import_git <url> [--branch <name>] [--as-knowledge]
```

Examples:

```
/skills_import_git https://github.com/mattpocock/skills
/skills_import_git https://github.com/bitcoin/bitcoin --as-knowledge
```

## What it does

1. Shallow-clones the remote at the specified branch
2. Scans for SKILL.md files (or mines for knowledge-worthy patterns with `--as-knowledge`)
3. Copies/synthesizes drafts into `_parking/external-<date>/<source>/`

Drafts land in `_parking/`, **not** the active draft tree, so they're isolated until you explicitly promote them.

## Parking layout

```
.skills-draft/_parking/external-2026-04-15/
  <source-project>/
    <source-category>/<name>/SKILL.md

.knowledge-draft/_parking/external-2026-04-15/
  <source-project>/
    <source-category>/<slug>.md
```

## Review gate

Before promoting any parking draft:

1. **Verify source attribution** — frontmatter must include `source_url`, `source_commit`, and `imported_at`
2. **Check license compatibility** — external content carries its original license. MIT/Apache/BSD are safe to re-host; GPL/AGPL may not be
3. **Remap categories** — external categories rarely match our canonical set (see [[Concepts Categories]])
4. **Sanitize** — strip project-specific code references, fix links, normalize style

## Promotion

Once a draft passes review:

```bash
# Move to active draft tree under the remapped canonical category
mv .skills-draft/_parking/external-<date>/<src>/<old-cat>/<name>/ \
   .skills-draft/<new-cat>/<name>/
```

Then edit the SKILL.md frontmatter to set `category: <new-cat>` and add any missing fields (`tags`, `version: 0.1.0-draft`).

## Publish

Same as any other draft — `/skills_publish` or `/publish_all`. The PR body should note the external source explicitly so reviewers can verify licensing.

Example from PR #51:

> Bulk import of 19 skills from mattpocock/skills @ 651eab03.
> Categories remapped: design→misc, devtools→cli, meta→misc, planning→workflow, writing→docs.

## Common pitfalls

- **NOOP flood** — if you import a repo you've already imported before, all drafts will be NOOP. That's a signal the parking round isn't needed; archive it.
- **CRLF diffs** — `git` sometimes inserts CRLF on Windows. The diff tool treats them as UPDATE but content is identical. The publish dry-run ignores line-ending-only diffs.
- **License drift** — always re-check the source's LICENSE file. A repo can relicense; your fork/import might predate the change.

## See also

- [[Workflows Publishing]]
- [[Contributing]]
