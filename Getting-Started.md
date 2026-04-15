# Getting Started

5 minutes from zero to installed skills.

## Prerequisites

- [Claude Code](https://github.com/anthropics/claude-code) installed
- `git`, `bash` (or PowerShell on Windows)
- A GitHub account (only if you want to publish back)

## Install

**Linux / macOS / Git Bash on Windows**

```bash
curl -fsSL https://raw.githubusercontent.com/kjuhwa/skills-hub/main/bootstrap/install.sh | bash
```

**PowerShell (Windows)**

```powershell
iwr https://raw.githubusercontent.com/kjuhwa/skills-hub/main/bootstrap/install.ps1 -UseBasicParsing | iex
```

This does three things:
1. Clones the hub to `~/.claude/skills-hub/remote/`
2. Copies the slash-command markdown files into `~/.claude/commands/`
3. Registers the hub in `~/.claude/skills-hub/bootstrap.json`

No daemon, no background process — it's just files Claude Code picks up on next session.

## Verify

Open any Claude Code session and type:

```
/skills_list
```

You should see an empty list (you haven't installed any skills yet).

```
/skills_search kafka retry
```

You should see matches from the hub. Pick the ones you want with `/init_skills <keyword>`.

## First skill install

```
/init_skills react testing
```

Downloads matching SKILL.md files into `.claude/skills/` of the **current project**. The skills are now auto-loaded for this project's Claude Code sessions.

## What next?

- Finished a project and want to share learnings? → [[Workflows Extraction]]
- Curious about the skill vs knowledge distinction? → [[Concepts Skill vs Knowledge]]
- Want the full command list? → [[Slash Commands]]

## Uninstall

Remove `~/.claude/skills-hub/` and the installed command files in `~/.claude/commands/skills_*.md`. No other artifacts.
