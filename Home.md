# skills-hub Wiki

Welcome. This wiki is the **user manual** for skills-hub — a skill & knowledge registry for Claude Code.

The [README](https://github.com/kjuhwa/skills-hub) is the 30-second pitch. This wiki is where you come when you actually want to do something.

## What is skills-hub?

A versioned, category-separated catalog of reusable **skills** (procedures Claude can execute) and **knowledge** (facts, decisions, pitfalls) — installable into any project's `~/.claude/` with slash commands.

- 217 skills across 19 canonical categories
- Round-trip workflow: **extract** from your projects → **review** → **publish** back to the hub
- Works with vanilla [Claude Code](https://github.com/anthropics/claude-code); integrates deeper with [oh-my-claudecode (OMC)](https://github.com/Yeachan-Heo/oh-my-claudecode)

## Quick paths

| If you want to… | Start here |
|---|---|
| Install skills-hub in your environment | [[Getting Started]] |
| Understand the skill ↔ knowledge distinction | [[Concepts Skill vs Knowledge]] |
| See every slash command at a glance | [[Slash Commands]] |
| Extract skills from a project you just finished | [[Workflows Extraction]] |
| Publish drafts back to the hub | [[Workflows Publishing]] |
| Troubleshoot | [[FAQ]] |
| Contribute a new skill/category | [[Contributing]] |

## Design principles

- **Progressive disclosure** — SKILL.md frontmatter is terse; body is opt-in detail.
- **Canonical categories** — curated list (`CATEGORIES.md`) over free-form tags. Tags handle the long tail.
- **Two kinds of memory** — skills are "how to do X", knowledge is "what we learned about X". They link, but they're distinct.
- **Review gates** — every extraction lands as a **draft**. Nothing enters the hub without a PR.
- **Reindex is a chore, not a feature** — `index.json` is auto-rebuilt by `/skills_cleanup --reindex`; don't hand-edit.

## Status

Last rebuild: **2026-04-15** · 217 skills · 194 knowledge entries

---
_Edit these pages directly via GitHub's wiki UI, or clone `skills-hub.wiki.git` and push._
