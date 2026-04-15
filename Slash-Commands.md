# Slash Commands Reference

All commands installed by skills-hub's bootstrap. Prefix each with `/` in a Claude Code session.

## Discovery & install

| Command | Purpose |
|---|---|
| `skills_search <kw>` | Preview matching skills without installing |
| `init_skills <kw>` | Search + install into current project |
| `skills_list` | List locally installed skills with source and scope |
| `knowledge_search <kw>` | Search knowledge; optionally inject matches into context |
| `knowledge_list` | List locally installed knowledge entries |
| `skills_sync [<name>@<ver>]` | Refresh installed skills to latest / pin / rollback |
| `skills_remove <name>` | Uninstall a local skill |

## Extraction

| Command | Source |
|---|---|
| `skills_extract` | Git diff or commit range |
| `skills_extract_session` | Current conversation only |
| `skills_extract_knowledge` | Session / diff / commits → both kinds |
| `skills_extract_project` | Full project scan → both kinds |
| `skills_import_git <url>` | Arbitrary git repo → drafts under `_parking/` |

## Publishing

| Command | Scope |
|---|---|
| `skills_publish` | Skill drafts only |
| `knowledge_publish` | Knowledge drafts only |
| `publish_all` | Both kinds → one PR |
| `skills_finalize` | End-of-project wrap-up (extract + review + publish + cleanup) |

## Maintenance

| Command | Purpose |
|---|---|
| `skills_cleanup` | Report malformed, orphans, duplicates, stale, index drift, category violations |
| `skills_cleanup --reindex --apply` | Rebuild `index.json` via PR |
| `skills_refactor` | Scan for merge + split candidates |
| `skills_merge <a> <b>` | Combine skills into one new draft |
| `skills_split <slug>` | Decompose one skill into N focused drafts |

## Bootstrap (self-maintenance)

| Command | Purpose |
|---|---|
| `skills_bootstrap_update` | Pull latest slash-command files from the hub |
| `skills_bootstrap_publish` | Publish local command edits back to the hub |

## Defaults and flags

- **Dry-run is the default** for maintenance commands. Add `--apply` to write.
- **Confirmation is required** before pushing a branch or creating a PR.
- **Never force-push** — commands refuse it.
- **Never push to `main`** — always via a feature branch + PR.

## See also

- [[Getting Started]]
- [[Workflows Publishing]]
- [[Workflows Maintenance]]

For the authoritative source of each command's behavior, see `bootstrap/commands/<name>.md` in the repo. This wiki page is a quick index; the bootstrap files are the spec.
