---
name: core-theme-extraction
phase: 4
prerequisites: [phase-3-matrix-b]
estimated_time: 2-4 hours
---

# Skill: Phase 4 — Core Theme Extraction

## Purpose

Extract cross-cutting themes from Matrix B that will become session topics.
Layer them with a heatmap and audience-shape clustering to surface clusters
that wouldn't be visible from raw cell data.

## When to call this skill

- Phase 3 is `completed`
- `conference-planning.yml` shows `phase_4_core_themes: pending`

## Steps (for the agent)

### Step 4.1: Mechanical extraction (4-a)

For each "things to explore" entry across all Matrix B cells, identify
themes that appear in 2+ cells (different jobs × purposes).

These are candidate cross-cutting themes (T1, T2, T3, …).

### Step 4.2: Topic-origin heatmap (4-b)

For each candidate theme, assign a per-job × per-size temperature mark:

| Temperature | Meaning |
|---|---|
| ◎ | Self-relevant; will attend |
| ○ | Interested |
| △ | Watches peripherally |
| × | Not applicable |

Build one heatmap per topic (T1, T2, …, T16). Topics typically settle to
10-16 cross-cutting themes.

### Step 4.3: Audience-shape clustering (4-c)

Group topics not by topic similarity but by **who would attend**:

- Topics with similar temperature patterns (same hot zones) belong in the
  same audience cluster
- Topics with broad ◎ across multiple sizes/jobs are KEYNOTE candidates
- Topics with narrow ◎ are TRACK candidates

Common clusters (your domain will produce its own):
- Legacy / regulation axis (non-tech ↔ tech enterprise)
- Platform / governance axis (tech enterprise ↔ growth-stage)
- First-specialization axis (growth-stage ↔ startup)
- Pre-PMF axis (startup ↔ pre-PMF)
- AI common (horizontal across all sizes)

### Step 4.4: Rank by reach

| Reach | Condition | Use |
|---|---|---|
| Widest | 6 jobs × 5 sizes | Keynote axis |
| Wide | 4-5 jobs × 4-5 sizes | Main-track |
| Narrow / hot | 2-3 jobs × 1-2 sizes | Sub-track / pickup |

### Step 4.5: Identify keynote-axis candidates

Topics in the "widest" category that fit a thought-leadership angle.
These will pair with Phase 5 speaker research.

### Step 4.6: Genre balance check

If your Phase 3 already flagged AI overrepresentation, actively scout for
non-AI cross-cutting themes (e.g., "evolutionary architecture", "audit logs",
"event-driven backends") to add to candidate pool.

### Step 4.7: Update state

```yaml
phases:
  phase_4_core_themes:
    status: completed
    notes: "16 cross-cutting themes. 3 widest-reach keynote candidates. 4 audience-shape clusters."
```

Log to `decisions-log.md` with the keynote-candidate count and the cluster
structure.

## Templates used

- `templates/session-theme-structure.md` (later — Phase 4.6 fills it)

## Validation

- [ ] Each candidate theme has a heatmap, not just a count
- [ ] Audience-shape clusters are documented (which sizes × jobs anchor each)
- [ ] Keynote candidates flagged with rationale
- [ ] AI bias check applied (if flagged in Phase 3)

## Related

- ADR: `decisions/0002-3d-research-framework.md`
- Methodology: `methodology/conference-planning-framework.md` (Phase 4)
- Next skill: `skills/phase-4-5-internal-validation/`

## Failure patterns to watch

- Settling for a "clean 3-cluster split" (#7) — the actual audience structure
  often has 4-5 cluster shapes
- Grouping topics by superficial similarity (#8) — use the heatmap, not the
  topic name
- AI dominance crowding out non-AI clusters (#18)
