# Authoring a Technique

Step-by-step walkthrough for composing a new `technique/` entry.

Pre-read: [Technique Layer](Concepts-Technique-Layer) for the conceptual model.

---

## 0. Pre-flight

```
/hub-status                          # confirm cache is fresh
/hub-find "<your topic>"             # check no existing technique already covers it
/hub-find --kind skill "<topic>"     # find the atoms you'll compose
/hub-find --kind knowledge "<topic>"
```

If 2 or fewer atoms exist for your idea, a technique might be premature — author the missing skill/knowledge first.

---

## 1. Compose

```
/hub-technique-compose <slug>
```

The interactive flow walks five steps:

1. **Slug validation** — kebab-case, no collision with existing entries
2. **Frontmatter** — `description` (≤120 chars), `category` (from `CATEGORIES.md`), `tags`, `binding` (`loose` is the default; pick `pinned` only if exact versions matter)
3. **Pick atoms** — at minimum 2, no upper bound. For each:
   - Search via `/hub-find` integration
   - Pick a row → assign a `role` (compact label, ≤30 chars: `orchestrator`, `failure-recovery`, `seed`, etc.)
   - Optionally pin a version (`^1.0.0` for stable, `*` for `*-draft`)
   - Refusals: `kind: technique` is rejected (no nesting in v0)
4. **Optional `verify.sh`** — bash check that re-asserts each `composes[].ref` exists. Useful for techniques whose value depends on the atoms continuing to exist.
5. **Body skeleton** — the compose flow writes the frontmatter + a body template with sections you fill in:
   - When to use
   - When NOT to use
   - Phase sequence (how the composes[] are invoked in order)
   - Glue summary (what the technique adds beyond the sum of atoms)
   - Known limitations

The `## Composes` body section is **auto-generated** by `bootstrap/tools/_inject_references_section.py` after the compose step — don't write it by hand.

---

## 2. Verify

```
/hub-technique-verify <slug>
```

Auto-runs after compose. Checks:

- Frontmatter parses
- `composes[]` length ≥ 2
- Every `ref` resolves on disk
- No `kind: technique` (nesting ban)
- Versions are valid semver / range / `*`
- `description` ≤ 120 chars
- `name` matches folder

If FAIL: open the file, fix the issue, re-run `verify`. The compose flow keeps the draft on disk regardless.

---

## 3. Iterate the body

Read the draft side-by-side with the atoms it composes:

```
/hub-technique-show <slug>             # body + expanded composes[] inline
/hub-show <atom-slug>                  # full content of each atom
```

The body should answer:

- **Why this composition?** What pattern do these atoms together create that none alone provides?
- **When does it fire?** Concrete trigger conditions, not abstractions.
- **What's the glue?** The narrative between atoms — order, timing, coordination, error paths. This is the technique's actual contribution.
- **When does it NOT apply?** Anti-patterns that look similar but aren't.

A technique whose body is just "use atom A, then atom B" has no glue and probably should be a doc note inside the relevant skill instead.

---

## 4. Sanity-check the role labels

After authoring, all `role:` values should be ≤ 30 chars (kebab-case labels work well). If you wrote prose into `role:`, run:

```
python ~/.claude/skills-hub/remote/bootstrap/tools/_compress_role.py --path .technique-draft/<category>/<slug>/TECHNIQUE.md
```

Dry-run reports the splits. Add `--write` to apply. Long prose moves into a sibling `note:` field; the body section pulls `note` automatically. See PR #1111 for context.

---

## 5. Publish

```
/hub-technique-list --drafts-only       # confirm your draft is staged
/hub-publish --only technique --pr      # branch + PR
# or, with skills/knowledge from the same session:
/hub-publish --pr                       # one branch + PR carries all kinds
```

The publish flow:

1. Renders a dry-run table (kind / category / slug / status / version)
2. Asks once: publish all / review per-row / abort
3. Creates a feature branch (default name `release/<kind>-<date>` or via `--branch`)
4. Commits in dependency order (knowledge first, then skill / technique / paper)
5. Rebuilds `index.json`, `registry.json`
6. Pushes branch + opens PR via `gh`
7. After squash-merge, re-run any tag re-anchoring step shown in the PR's `## Post-merge` block (skill tags only — techniques aren't versioned with git tags)

---

## 6. After merge

```
/hub-sync                              # pull main + refresh local installs
/hub-technique-list --installed-only   # confirm landed entries
```

Newly merged techniques are immediately searchable via `/hub-find --kind technique`.

---

## Common pitfalls

- **Composing too few atoms** (< 2): the verifier rejects. Add a knowledge entry citing the rationale, or merge two skills into the technique.
- **Composing too many atoms** (> ~6): probably trying to be an `example/` instead. Split into smaller techniques.
- **`composes[].ref` mismatched against on-disk path** (pilot finding): the atom's frontmatter `category` can differ from its disk location. Always use the actual disk path, not the frontmatter category. The verifier catches this but the error message points at the resolved path, not the typo.
- **Role prose stuffed into `role:`**: use `note:` for prose; keep `role:` to ≤ 30 chars. The compressor tool auto-fixes this if you ask it to.

---

## See also

- [Technique Layer](Concepts-Technique-Layer) — concept page
- [Authoring Papers](Workflows-Authoring-Papers) — sibling flow
- [Workflows-Publishing](Workflows-Publishing) — the shared publish flow
