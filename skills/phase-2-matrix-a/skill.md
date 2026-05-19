---
name: matrix-a-creation
phase: 2
prerequisites: [phase-1-axis-definition]
estimated_time: half a day
---

# Skill: Phase 2 — Matrix A Creation (Size × Purpose)

## Purpose

Build the 2D matrix of *company size × purpose*, sourced from IR documents,
mid-term plans, and executive interviews — **not** from technical blogs.

This anchors all later work in real business strategy, not tech hype.

## When to call this skill

- Phase 1 is `completed`
- `conference-planning.yml` shows `phase_2_matrix_a: pending`
- User has confirmed they want to proceed with Matrix A

## Steps (for the agent)

### Step 2.1: Select 25 companies (5 per size segment)

Selection criteria (filterable from public data):

- IR / mid-term plan / earnings calls reference "next-generation platform",
  "AI", "modernization", or "software" as a strategy pillar
- Executive interviews / press confirm 2024-2025+ direction
- Domain-relevant industry awareness

Ask the user for their region and domain. Suggest 5 representative companies
per segment as a starting list. The user adjusts.

### Step 2.2: Prepare the claude.ai Deep Research prompt

Generate a prompt (the agent does this) using this template:

```
# [Conference name] — Company-size purpose investigation

## Goal
Classify Japanese (or [region]) software companies into 5 size segments and
determine each segment's current purpose investment, validated from
business-strategy sources, not tech blogs.

## Target segments (5)
1. Non-tech enterprise: [list 5]
2. Tech enterprise: [list 5]
3. Growth-stage: [list 5]
4. Startup: [list 5]
5. Pre-PMF: [list 5]

## Purpose categories (P1-P6, activity level ◎○△×)
P1: New launch
P2: Scaling
P3: Multi-product integration
P4: Modernization
P5: AI add-on
P6: AI-native rebuild

## Sources (NOT tech blogs)
- IR / earnings / mid-term plan
- Executive interviews / press
- Recruiting JDs
- General-press tech news
- Industry reports
- Recent conference panels by executives
Tech blogs only as corroborating evidence, not primary.

## Time window
2024-01 onward (or 2021 onward for startups with limited coverage).

## Expected output, per segment
- Main battlefield (◎) with rationale
- Specific examples: company × what × source URL
- Sub battlefield (○) with rationale
- Limited / N/A (△, ×) with rationale
- Architectural implications (links to Matrix B)

## Rules
- Verify URLs are live
- Exclude pre-2024 content unless evergreen
- IR is "official" tone — cross-check with multiple sources
- Mark unknown / unverified explicitly
```

The user pastes this into claude.ai Deep Research mode.

### Step 2.3: Receive and integrate the output

When the user shares the deep-research output:

1. Save to their working directory (NOT to this repo)
2. Restructure into `templates/matrix-a.md` format
3. For each cell, verify ◎○△× has at least one source URL

### Step 2.4: Critical review (×2)

- "Is this really correct?"
- Check: same-company concentration, generic phrases, missing
  industry-specific signals
- Surface: cells where ◎ was assigned without strong evidence

### Step 2.5: Update state

Update `conference-planning.yml`:

```yaml
phases:
  phase_2_matrix_a:
    status: completed
    notes: "25 companies, X cells with strong evidence, Y cells flagged low-confidence"
```

Log to `decisions-log.md`.

### Step 2.6: Flag low-confidence cells for later

If any cells are marked low-confidence (only 1 source, generic language),
note them for re-research after Phase 3 may add evidence.

## Templates used

- `templates/matrix-a.md`

## Validation

- [ ] All 30 cells (5×6) have a mark
- [ ] Activity-level marks are justified by IR / executive sources
- [ ] No same-company overconcentration (max 2 mentions per company)
- [ ] Time-window discipline (2024+ for established companies)
- [ ] Cross-source corroboration for all ◎ marks

## Related

- ADR: `decisions/0002-3d-research-framework.md`
- Methodology: `methodology/conference-planning-framework.md` (Phase 2)
- Next skill: `skills/phase-3-matrix-b/`
- Validation: `skills/validation/hardgate-evaluation/` (lighter version for IR sources)

## Failure patterns to watch

- **Tech-blog lens** (failure pattern #1): Matrix A built from tech-blog
  topics conflates "what's discussed in tech blogs" with "what executives are
  investing in"
- **Same-company concentration** (failure pattern #13)
- **Generic descriptions**: "Investing in AI" — without a specific source — is
  not signal
