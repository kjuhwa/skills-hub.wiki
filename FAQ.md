# FAQ

## Why another skill registry?

Because prior art is the cheapest form of productivity. A skill extracted from one project usually works across many — but only if you have a **durable, searchable place** to put it. Memory files in `~/.claude/` solve the durability; skills-hub adds search, versioning, and portability across machines.

## How is this different from MCP servers?

- **MCP servers** are runtime plugins Claude talks to over a protocol
- **Skills** are **markdown recipes** Claude reads as context

MCP is great for integrating external systems (databases, APIs, tools). Skills are great for codifying **how you work**. They're complementary — most projects use both.

## Is this Claude-specific?

The frontmatter schema and file layout are generic markdown. The slash commands are Claude Code-specific. You could adapt the registry to other LLM clients by writing your own loader.

## Why not just use tags instead of categories?

Categories give you a tree you can browse; tags give you a graph you can search. Both are valuable. The hub uses categories for broad strokes (≤20) and tags for nuance. Browsing `skills/backend/` should feel coherent.

## My skill description got flagged as "similar" to another — now what?

`/skills_cleanup` flags description similarity ≥ 0.80 as a **dedupe candidate**, not a guaranteed duplicate. Review the two:

- Genuinely duplicated → `/skills_merge <a> <b>`
- Distinct but badly described → rewrite one description to be more specific

False positives are common. The flag is a prompt, not a verdict.

## My frontmatter looks right but cleanup says it's malformed

- Check for stray whitespace in keys: `name :` instead of `name:`
- Check for CRLF mixing (publish tool normalizes, cleanup doesn't always)
- Make sure the frontmatter block ends with `---\n`, not just `---`

## How do I move a skill from `draft` to `1.0.0`?

After the skill has been **used in anger** — meaning you actually installed it somewhere and it did its job — open a PR that:

1. Bumps `version: 1.0.0` in frontmatter
2. Adds an annotated tag `skills/<name>/v1.0.0` on the merge commit
3. Optionally: expands triggers, tightens description

`/skills_sync` pulls tagged versions by default; `0.1.0-draft` skills are excluded from defaults.

## Can I import skills from a private repo?

Yes — `/skills_import_git` respects your `gh auth` credentials. But **don't publish imported private content** to the hub without permission. The import lands in `_parking/` precisely so you can review licensing first.

## What about secrets that snuck into a SKILL.md?

Rotate immediately. Then:
1. `git filter-repo` or BFG to purge from history
2. Force-push main (rare exception to the no-force-push rule — announce it first)
3. Recreate affected branches

Prevention: `/skills_cleanup` doesn't scan for secrets. Add a pre-commit hook if this is a real concern.

## I extracted 40 drafts from one project — publishing all feels excessive

Two options:

1. **Publish in batches** — one PR per category. Reviewer fatigue is real.
2. **Be harsh about pruning** — if a skill wouldn't help a *different* project, it's really project-local knowledge, not a hub skill. Delete the draft; the hub will be healthier.

## Where's the roadmap?

GitHub Issues and Milestones. Pin issues are the "currently active" list.

## Nothing works

- Confirm `~/.claude/commands/skills_*.md` exists after bootstrap install
- Try `/skills_search test` — if that fails, commands aren't loaded
- Re-run the bootstrap installer; it's idempotent
- Open an issue with the output
