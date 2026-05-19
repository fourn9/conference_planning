---
name: matrix-b-creation
phase: 3
prerequisites: [phase-1-axis-definition, phase-2-matrix-a]
estimated_time: 3-5 hours
---

# Skill: Phase 3 — Matrix B Creation (Job × Purpose)

## Purpose

Build the 2D matrix of *job × purpose* — 42 cells (7 jobs × 6 purposes), each
containing a four-section structure (issue / background / reason /
things-to-explore) sourced from first-hand engineering output.

## When to call this skill

- Phases 1 and 2 are `completed`
- `conference-planning.yml` shows `phase_3_matrix_b: pending`

## Steps (for the agent)

### Step 3.1: Per-job claude.ai research prompts

Generate one prompt per job (7 jobs total). The agent uses this template:

```
# [Conference name] — Matrix B research for job: [Job name]

## Goal
For [Job name], identify the most-cited current issues, contexts, and
"things to explore" across P1-P6 purposes, using first-hand engineer output.

## Source priority (highest to lowest)
1. First-hand author (personal blog, conference deck where they were the
   author, podcast where they're the guest)
2. Company tech blog with explicit author attribution
3. Books / talks
4. Industry reports (last resort, marked as such)

## Hard gates (G1-G7) for source acceptance
G1: Author's job is explicitly identifiable (matches [Job name])
G2: Output dated 2024-01 or later
G3: Content reflects first-hand experience (not concept articles)
G4: URL is verifiable and quote can be reproduced
G5: Strictly applicable to [Job name] (adjacent jobs not acceptable for this cell)
G6: Content beyond title (substance, not branding)
G7: Contextual match with the purpose category (not just keyword)

## Output structure per cell (P1 to P6)
Issues (What — observed gaps):
1. ...
2. ...
3. ...

Background (Where / When / How — factual context):
1. (background of issue 1)
2. ...
3. ...

Reasons (Why — hypotheses):
1. ...
2. ...
3. ...

Things to explore (= session theme seeds):
1. ...
2. ...
3. ...

Active scope: which size segments mostly apply (from Matrix A)

Reference URLs (G1-G7 passing only):
- [Title] | YYYY-MM-DD | URL | author / cited quote

## Critical rules
- "No candidate found" is acceptable. Do not pad with weak sources.
- One article = potentially multiple "things to explore" entries (M:N).
- Cite the article's quote, not just the title.
- Companies named are examples, not closed list.
```

Generate one prompt per job. The user pastes each into claude.ai Deep
Research mode.

### Step 3.2: Receive and integrate per-job output

For each job (7 jobs):

1. Save raw output to the user's working directory
2. Apply hard-gate filtering (`skills/validation/hardgate-evaluation/`)
3. Format into `templates/matrix-b.md` cell structure (per cell, 4 sections)
4. Cross-check active-scope against Matrix A

Adoption rate from raw research is typically 15-25%. This is normal.

### Step 3.3: Genre distribution check (early warning)

Aggregate "things to explore" across all 42 cells. Tally by genre (AI /
modernization / multi-product / data / observability / security / org).

If AI > 60% of all entries: warn the user. Phase 4 will need to actively
diversify.

### Step 3.4: Update state

```yaml
phases:
  phase_3_matrix_b:
    status: completed
    notes: "7 jobs × 6 purposes = 42 cells. Adoption rate Z%. AI overrepresentation [Y/N]."
```

Log to `decisions-log.md`.

### Step 3.5: Flag for internal validation

Identify 3-5 cells where hypotheses feel weakest. These become priority
targets for Phase 4.5 internal hearing.

## Templates used

- `templates/matrix-b.md`

## Validation

- [ ] All 42 cells attempted ("no candidate" acceptable)
- [ ] Hard gates G1-G7 applied to every URL
- [ ] No adjacent-job leakage (security article in BE/FS row, etc.)
- [ ] Same-company concentration < 30%
- [ ] Genre distribution check (no extreme AI-bias)
- [ ] Numbering consistency (issue n ↔ background n ↔ reason n ↔ explore n)

## Related

- ADR: `decisions/0003-matrix-b-research-hardgate-and-process.md`
- ADR: `decisions/0002-3d-research-framework.md`
- Methodology: `methodology/conference-planning-framework.md` (Phase 3)
- Validation: `skills/validation/hardgate-evaluation/`
- Next skill: `skills/phase-4-core-themes/`

## Failure patterns to watch

- Method-name keyword searches return concept articles (#11)
- Job-category boundary breaks (adjacent jobs leak in) (#12)
- Company-level (vs product-level) purpose judgment (#13)
- Industry-trend articles miscounted as first-hand (#14)
- Mixed criteria conflating activity, organization, and architectural assumptions (#15)
