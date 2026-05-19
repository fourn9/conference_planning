# Skills

Executable skills the LLM agent calls during each phase of conference
planning.

## How skills are called

Claude Code (or another agent) reads `CLAUDE.md` at startup, which references
this directory. When the user is at Phase X, the agent reads
`skills/phase-X-*/skill.md` and follows the numbered steps.

Each skill's `skill.md` has a standard shape:

```markdown
---
name: <skill-name>
phase: <phase-number>
prerequisites: [<other-skills>]
estimated_time: <range>
---

## Purpose
What this skill produces.

## When to call this skill
Trigger conditions.

## Steps
Numbered procedure for the agent.

## Templates used
References to templates/

## Validation
Hard gates and failure patterns to check.

## Related
ADR, methodology, failure pattern references.
```

## Skill index

### Phase skills (sequential)

| Skill | Path | Phase |
|---|---|---|
| Axis Definition | `phase-1-axis-definition/` | 1 |
| Matrix A Creation | `phase-2-matrix-a/` | 2 |
| Matrix B Creation | `phase-3-matrix-b/` | 3 |
| Core Theme Extraction | `phase-4-core-themes/` | 4 |
| Internal Validation | `phase-4-5-internal-validation/` | 4.5 |
| Session Theme Structuring | `phase-4-6-session-theme-structuring/` | 4.6 |

### Analysis skills (called as needed)

| Skill | Path | Purpose |
|---|---|---|
| Matrix B Genre Aggregation | `analysis/matrix-b-genre-aggregation/` | Substitute for past-session-distribution when no past data |
| Adjacent Conference Analysis | `analysis/adjacent-conference-analysis/` | External distribution proxy from related conferences |

### Validation skills (called from any phase)

| Skill | Path | Purpose |
|---|---|---|
| Hard-Gate Evaluation | `validation/hardgate-evaluation/` | Apply G1-G7 to a research candidate |

## Adding your own skill

To extend the framework:

1. Create `skills/<category>/<skill-name>/skill.md`
2. Follow the standard shape above
3. Reference it from `CLAUDE.md` if it should be auto-discoverable
4. Open a PR sharing the skill

See `CONTRIBUTING.md`.
