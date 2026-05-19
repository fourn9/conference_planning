---
name: adjacent-conference-analysis
phase: analysis
prerequisites: []
estimated_time: 2-4 hours
---

# Skill: Adjacent Conference Analysis

## Purpose

Build an external "what's hot" distribution by analyzing 2-4 adjacent or
domain-aligned conferences' published session lists. Used as a no-past-data
alternative for Phase 4.6 distribution checks.

## When to call this skill

- Approaching Phase 4.6 without past event data
- Need an external validation of your theme structure
- Want to confirm your domain's "current debate landscape"

## Steps (for the agent)

### Step A.1: Select 2-4 adjacent conferences

Criteria:

- Same or adjacent domain (e.g., for a software architecture conference:
  QCon, GOTO, O'Reilly Software Architecture)
- Held in the last 12-18 months
- Session lists publicly available

Suggest a starting list per domain:

| Domain | Suggested conferences |
|---|---|
| Software architecture | QCon (SF/London/NYC), GOTO Copenhagen/Aarhus, O'Reilly SAC |
| SRE | SREcon (Americas/EMEA/Asia/Pacific), local SRE meetups |
| Platform engineering | PlatformCon, KubeCon, Platform Engineering Kaigi (JP) |
| Data engineering | Data Engineering Summit, Snowflake Summit, Databricks AI Summit |
| Product management | ProductCon, Mind the Product, pmconf (JP) |

### Step A.2: Collect session lists

For each conference:

- Visit the conference website
- Copy the schedule / session list
- Record: title + abstract + track (if available)

Per conference, expect 30-100+ sessions.

### Step A.3: Tag by genre

Using the same genres as `matrix-b-genre-aggregation` (or your own
domain-specific genres), tag each session.

Sessions can be tagged in multiple genres.

### Step A.4: Aggregate per conference, then overall

Per conference:

```
| Genre | Count | % |
|---|---|---|
| AI-related | X | Y% |
| ... | ... | ... |
```

Overall (combining 2-4 conferences):

```
| Genre | Conf-1 | Conf-2 | Conf-3 | Overall |
|---|---|---|---|---|
| AI-related | Y1% | Y2% | Y3% | Yavg% |
```

### Step A.5: Compare to your Matrix B aggregation

Side-by-side:

| Genre | Matrix B agg | Adjacent confs | Delta |
|---|---|---|---|
| AI | M% | A% | (M-A)% |
| ... | ... | ... | ... |

Significant deltas (>15 percentage points) are signals:

- M > A: your domain may be ahead/behind in this genre
- M < A: you may be missing what's already mainstream

### Step A.6: Feed into Phase 4.6 missing-topics check

Phase 4.6 Step 4.6.7 will use this as one of multiple inputs for missing-topics
analysis.

## Templates used

- (none — output is inline analysis)

## Validation

- [ ] 2-4 conferences analyzed (1 is not enough for triangulation)
- [ ] Same genre taxonomy as `matrix-b-genre-aggregation` (so you can compare)
- [ ] Conference held in last 12-18 months
- [ ] Session counts match the conferences' actual scale (no missing sessions)

## Related

- Used by: `skills/phase-4-6-session-theme-structuring/` (Step 4.6.7)
- Companion: `skills/analysis/matrix-b-genre-aggregation/`
- Substitutes: past-session-distribution

## Failure patterns to watch

- Selecting only one conference (no triangulation; one conference's bias
  contaminates your data)
- Selecting only conferences that already match your assumed structure
  (confirmation bias)
- Mixing conferences of very different sizes / focuses (apples-to-oranges)
