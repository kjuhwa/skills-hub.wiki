# Frontmatter Spec

Every `SKILL.md` and knowledge file starts with YAML frontmatter between `---` fences. This is what the registry indexes on.

## Skill frontmatter

```yaml
---
name: skill-slug-kebab-case             # REQUIRED, globally unique
description: One-sentence purpose.      # REQUIRED, used in search ranking
category: backend                       # REQUIRED, must be in CATEGORIES.md
tags: [redis, rate-limit, token-bucket] # RECOMMENDED
triggers: ["rate limit exceeded", "429"] # OPTIONAL, auto-invoke hints
version: 0.1.0-draft                    # REQUIRED, SemVer or X.Y.Z-draft
source_project: project-name            # OPTIONAL, where it was extracted from
scope: project | user                   # OPTIONAL, default "project"
linked_knowledge:                       # OPTIONAL, list of knowledge slugs
  - redis-nx-set-trailing-space
---
```

### Field notes

| Field | Purpose |
|---|---|
| `name` | Acts as the slug. Must match the parent directory name. Lowercase, kebab-case, ≤60 chars. |
| `description` | Single sentence. Used verbatim in `/skills_search` result ranking. |
| `category` | Enforced against `CATEGORIES.md`. Skills in non-canonical categories fail `/skills_cleanup`. |
| `tags` | Array of lowercase kebab-case strings. No hierarchy. |
| `triggers` | Array. Each entry is either a literal keyword or a short pattern. Used by Claude Code's auto-invoke. |
| `version` | SemVer. Drafts end with `-draft` and are excluded from default `/init_skills` installs. |
| `scope` | `project` = installed per-repo; `user` = installed at `~/.claude/`. Default `project`. |

## Knowledge frontmatter

```yaml
---
slug: circular-dependency-detection-script  # REQUIRED, unique per category
category: decision                           # REQUIRED, wider vocabulary than skills
summary: Short why/what                      # REQUIRED
confidence: high | medium | low              # REQUIRED
source:                                      # REQUIRED
  kind: project | manual | extracted-from-git
  ref: https://... or project-name@<sha>
source_project: bitcoin                      # OPTIONAL, for git imports
imported_at: 2026-04-15                      # OPTIONAL, ISO date
linked_skills: [skill-name]                  # OPTIONAL
---
```

### Field notes

| Field | Purpose |
|---|---|
| `slug` | Unique identifier. Files are named `<slug>.md`. |
| `category` | Accepts canonical categories AND knowledge-specific ones: `api`, `decision`, `pitfall`, `domain`, `reference`. |
| `confidence` | Signals how much to trust this. `high` = verified in production; `medium` = seen once; `low` = theoretical or speculative. |
| `source` | Required so later readers can verify the claim. `kind: project` + `ref: <project>@<sha>` is the common shape. |

## Validation

`/skills_cleanup` (dry-run by default) reports:
- Missing required fields (malformed)
- Category not in canonical list (for skills)
- Duplicate slug/name
- Index drift (`index.json` doesn't match disk)

Run it before a publish PR if you're unsure.

## Examples

### Skill
See `skills/backend/audit-change-data-capture-pattern/SKILL.md`.

### Knowledge (decision)
See `knowledge/decision/udp-for-throughput-tcp-for-reliability.md`.

### Knowledge (pitfall)
See `knowledge/pitfall/span-lifetime-safety-documentation.md`.
