# Extraction Workflow

Extraction mines a project (or a session, or a diff) for **reusable** patterns and drafts them as skills and/or knowledge under `.skills-draft/` and `.knowledge-draft/`.

Nothing enters the hub directly — extraction is **always draft-first**.

## The extraction commands

| Command | Scope | Output |
|---|---|---|
| `/skills_extract_session` | Current conversation | Drafts from just this session's changes |
| `/skills_extract` | Git diff/commit range you specify | Drafts tied to a specific slice |
| `/skills_extract_project` | Full project scan | Drafts for **both** skills AND knowledge |
| `/skills_extract_knowledge` | Session / diff / commit range | Drafts for both kinds |

Start with `/skills_extract_project` — it's the most thorough and produces the best baseline.

## Layout after extraction

```
<your-project>/
  .skills-draft/
    <category>/<name>/SKILL.md     # drafts ready for review
    _parking/                       # staging area for drafts needing triage
    _published/<date>/              # archive after publish
  .knowledge-draft/
    <category>/<slug>.md
    _parking/
    _published/<date>/
```

## Review loop

Before you publish:

1. **Read every draft**. Extraction uses heuristics; it can over-extract or mislabel.
2. **Fix frontmatter** — category, tags, version, description.
3. **Prune** — delete drafts that are too project-specific to generalize.
4. **Promote** `_parking/` items that pass review into the active draft tree.

## Publish

Once drafts look good:

- Skills only → `/skills_publish`
- Knowledge only → `/knowledge_publish`
- Both in one PR → `/publish_all`

See [[Workflows Publishing]] for the full publish mechanics.

## Extracting from a session

If you just solved a tricky problem in the current session:

```
/skills_extract_session
```

This scans only the current conversation's reasoning + file changes. Fast, low-noise, great for one-off "that was a nice pattern — save it" moments.

## Extracting from external git

See [[Workflows Importing External]].

## Cleanup

Extracted drafts that sit in `_parking/` too long are noise. After publishing:

```bash
# manual archive
mv .skills-draft/_parking/<session-name> .skills-draft/_published/<date>/
```

Or just delete if already confirmed on remote.

## See also

- [[Workflows Publishing]]
- [[Workflows Maintenance]] — `/skills_cleanup`, `/skills_refactor`
- [[Slash Commands]]
