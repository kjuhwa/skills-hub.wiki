# Skill vs Knowledge

The hub's **two atomic layers**. Skills and knowledge are the foundation that [[Concepts Technique Layer|techniques]] compose and [[Concepts Paper Layer|papers]] examine. They share machinery (frontmatter, categories, git) but solve different problems at the atomic level.

> Looking for the higher-level layers? See [[Concepts Technique Layer]] (composition recipes that reference 2+ atoms) and [[Concepts Paper Layer]] (hypothesis-driven analyses that close their own loops via experiments).

## Skill — "how to do X"

A **procedure** Claude follows when triggered. Has steps, inputs, outputs, tests.

```
skills/backend/audit-change-data-capture-pattern/
  SKILL.md        # frontmatter + instructions
  examples/       # optional
```

- **Frontmatter**: `name`, `description`, `category`, `tags`, `triggers`, `version`
- **Triggers**: keywords or patterns that auto-invoke the skill
- **Versioned**: tagged `skills/<name>/v<X.Y.Z>` on publish
- **Installable**: `/init_skills <kw>` copies it into a project

## Knowledge — "what we learned about X"

A **fact**, **decision**, **pitfall**, or **reference** — prose, not a procedure. Claude reads it to inform its own work.

```
knowledge/decision/udp-for-throughput-tcp-for-reliability.md
```

- **Frontmatter**: `slug`, `category`, `summary`, `confidence`, `source`
- **No triggers, no version tags** — knowledge is content, not a callable unit
- **Categories are freer** than skills (e.g., `api`, `decision`, `pitfall`, `domain`, `reference` in addition to the canonical skill set)
- **Searchable**: `/knowledge_search <kw>` pulls matches into context

## When do I use which?

| Question | Kind |
|---|---|
| "How do I implement rate limiting in Redis?" | **Skill** — `backend/redis-rate-limit` |
| "Why did we choose Redis over Memcached in project X?" | **Knowledge** — `decision/redis-over-memcached` |
| "What broke last time we used `SET NX` with a trailing space?" | **Knowledge** — `pitfall/set-nx-trailing-space` |
| "Scaffold a k6 load test against our API" | **Skill** — `testing/k6-scaffold` |

Rule of thumb: if you can write it as "**Given X, do Y**", it's a skill. If it's "**X is true / happened / was decided**", it's knowledge.

## Cross-linking

A skill can declare `linked_knowledge: [<slug>]` in its frontmatter. When Claude invokes the skill, it auto-pulls the linked knowledge as context. The reverse link (`linked_skills: [<name>]`) is maintained in the knowledge's frontmatter too.

Example:

```yaml
# skills/backend/audit-change-data-capture-pattern/SKILL.md
linked_knowledge:
  - audit-changed-prev-after-field-swap-bug
```

## See also

- [[Concepts Technique Layer]] — composition recipes built on top of skills + knowledge
- [[Concepts Paper Layer]] — hypothesis-driven analyses that examine the corpus and close their own loops
- [[Concepts Frontmatter Spec]] — exact schema for both kinds
- [[Workflows Extraction]] — how to mine a project for both skills and knowledge in one pass
