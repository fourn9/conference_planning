# Flow — Phase-by-Phase

The full conference planning flow. Claude Code follows this when guiding you.

## Phase 1: Axis Definition

**Goal**: Define the three axes that will structure all later research.

**Default axes** (adapt to your domain):

- **Size** (5 segments): non-tech enterprise / tech enterprise / growth-stage /
  startup / pre-PMF
- **Purpose** (6, P1-P6): new launch / scaling / integration / modernization /
  AI add-on / AI-native
- **Job** (7): BE/FS / tech lead / EM / SRE / infra / security / data

**Skill**: `skills/phase-1-axis-definition/`

**Time**: 30 min

**Output**: short markdown file with the three axes for your context.

---

## Phase 2: Matrix A — Size × Purpose

**Goal**: Map what companies of each size are actually investing in (purpose).

**Source**: IR documents, mid-term plans, executive interviews, hiring pages,
press releases. **NOT** tech blogs (those come in Phase 3).

**Skill**: `skills/phase-2-matrix-a/`

**Time**: Half a day (most delegated to claude.ai Deep Research)

**Output**: 5 × 6 matrix with activity-level marks (◎○△×) and reference URLs.

**Why first**: Anchors all later work in actual business strategy, not
technical hype.

---

## Phase 3: Matrix B — Job × Purpose

**Goal**: Map what engineers in each job care about (under each purpose).

**Source**: Tech blogs, conference talks, podcasts, books — first-hand engineer
output (not concept articles or trend summaries).

**Skill**: `skills/phase-3-matrix-b/`

**Time**: 3-5 hours (also delegated to claude.ai with hard-gate validation)

**Output**: 7 × 6 matrix. Each cell has 4 sections:
- Issues (What)
- Background (Where/When/How)
- Reasons (Why — hypotheses)
- Things to explore (= session theme seeds)

**Validation**: G1-G7 hard gates (`skills/validation/hardgate-evaluation/`).
Expect a 15-25% adoption rate from raw research.

---

## Phase 4: Core Theme Extraction

**Goal**: Pull out the cross-cutting themes that will become session topics.

Three sub-steps:

- **4-a Mechanical extraction**: themes that appear in multiple Matrix B cells
- **4-b Topic-origin heatmap**: assign ◎○△× per (size × job) for each topic
- **4-c Audience-shape clustering**: group topics by who'd attend, not by topic
  similarity

**Skill**: `skills/phase-4-core-themes/`

**Time**: 2-4 hours

**Output**: Ranked list of cross-cutting themes (e.g., T1-T16), with intended
audience clusters.

---

## Phase 4.5: Internal Validation

**Goal**: Test your Matrix B and core theme hypotheses against real engineers
in your target.

**Method**: Send 2-4 target-fit engineers a structured DM with:
- The purpose axis definition (for them to self-locate)
- Your hypotheses about their challenges (for confirm/deny)
- An invitation to add what's missing

**Skill**: `skills/phase-4-5-internal-validation/`

**Time**: 2-3 days (calendar time; <2 hours of your actual work)

**Output**: Matrix B v2 with adjustments. New angles added (the framework
itself was improved this way — see `decisions/0002`).

---

## Phase 4.6: Session Theme Structuring

**Goal**: Turn cross-cutting themes into a hierarchy (top → mid → sub themes)
that CFP applicants and speakers can locate themselves in.

**Sub-steps** (handled by the skill):

1. Input review + tagline candidate
2. Top-theme provisional setup (3-5)
3. **Accept granularity asymmetry** (top theme A might have 3 mids, top theme
   B might have 6 mids)
4. Mid-theme axis selection (time / layer / decision / contrast / phase / agent
   / hierarchy)
5. Sub-theme = "discussion points when executing", not labels
6. Critical review loop ×2 minimum
7. Missing-topic check (against past data OR adjacent conferences if no past
   data)
8. Horizontal layer (design philosophy) + tagline finalization

**Skill**: `skills/phase-4-6-session-theme-structuring/`

**Time**: 2-3 days

**Output**: top theme × mid theme × sub theme structure + tagline.

---

## Phase 5: Speaker Research

**Goal**: For each sub theme that needs a session, identify 1-3 candidate
speakers with G1-G7 verification.

This phase is intentionally lightly templated. Each event needs a custom
research prompt depending on the domain. Use Phase 3's claude.ai prompt as a
starting template, but research **people**, not URLs.

**Hard gates (people version)**:
- G1: Identifiable name, current employer, role
- G2: Recent (2024+) verifiable output
- G3: First-hand experience at relevant scale
- G4: URLs are real and the person actually said it
- G5: Strict theme match
- G6: Output beyond title — actual content
- G7: Contextual match, not just keyword

Plus, for sponsor-conflict avoidance:
- Sponsor likelihood check (do they post jobs on your sponsor judgement
  source?)
- Same-company concentration (max 1 candidate per company)
- Conflict of interest with your platform

**Skill**: Extend the framework yourself (Phase 5 is intentionally pluggable).

---

## Cross-phase: Decisions Log

Throughout all phases, Claude appends 1-3 line summaries to `decisions-log.md`
(auto-created in your working directory). Use this as your timeline of
"what we decided, when, why."

When a recurring decision pattern emerges, Claude will suggest promoting it
to an ADR in `decisions/` (you can copy `decisions/template.md`).

---

## Time totals

| Path | Calendar time | Actual work time |
|---|---|---|
| Full flow (Phase 1 → 4.6) | ~2 weeks | ~5-8 days |
| Speaker research (Phase 5) | weeks-months | days-weeks |
| Minimum viable (small event, skip A or B) | ~3-5 days | ~2-3 days |

---

## What's NOT in scope

- Venue selection, catering, registration platforms
- Sponsor outreach scripts and pricing tiers
- Day-of-event operations
- Post-event analysis

Those are well-covered elsewhere. This framework focuses on **theme + target +
speaker research**, the hardest decision layer.
