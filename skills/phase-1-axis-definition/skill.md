---
name: axis-definition
phase: 1
prerequisites: []
estimated_time: 30 minutes
---

# Skill: Phase 1 — Axis Definition

## Purpose

Define the three research axes (size, purpose, job) that will structure all
later phases.

## When to call this skill

- At the very start of a new conference planning project
- When the user says "I want to plan a conference" without prior structure
- When `conference-planning.yml` shows `phase_1_axis_definition: pending`

## Steps (for the agent)

### Step 1.1: Confirm event basics

Read `conference-planning.yml` and confirm:
- Event name
- Target attendee count
- Open date
- Whether past event data is available (`is_first_time`)

If any field is empty, ask the user to fill it.

### Step 1.2: Size axis (5 default segments)

Present defaults:

| ID | Segment | Definition |
|---|---|---|
| S1 | Non-tech enterprise | Established companies, technology not core to product |
| S2 | Tech enterprise / IT vendor | Established tech firms |
| S3 | Growth-stage / unicorn | Series C+, 200-1000 engineers |
| S4 | Startup | Pre-Series B, 10-100 engineers |
| S5 | Pre-PMF / very early | Pre-revenue, <10 engineers |

Ask: "These are the defaults. Should we adapt them for your domain?"

Common adaptations:
- SaaS-focused → split S1 by SaaS vs enterprise vendor
- Domestic vs global → may need a market dimension
- Regulated (banking, healthcare) → may need a regulation tier

### Step 1.3: Purpose axis (P1-P6 default)

Present defaults:

- **P1**: New product launch (0→1, MVP, PMF exploration)
- **P2**: Scaling existing product (1→N)
- **P3**: Multi-product / multi-service integration (M&A, platforming)
- **P4**: Modernization (legacy modernization, 7Rs — regardless of AI)
- **P5**: AI add-on (existing arch + AI features bolted on)
- **P6**: AI-native (architecture rebuilt around or born with AI)

Critical: **P5 vs P6 boundary** is the most-mistaken. P5 preserves existing
architecture; P6 rebuilds. Confirm with the user.

For non-engineering conferences:
- Replace with strategic priorities relevant to the audience
- e.g., for a product management conference: discovery / launch / growth /
  pivot / sunset / new category

### Step 1.4: Job axis (7 default)

Present defaults:

- **J1**: BE / Full-stack engineer
- **J2**: Tech lead
- **J3**: EM (Engineering Manager)
- **J4**: SRE
- **J5**: Infrastructure
- **J6**: Security
- **J7**: Data

Common adaptations:
- Frontend-focused conference → add frontend specialist as J0
- DevRel-focused → add DevRel as J0
- Add Data Scientist if Data axis is split
- For non-engineering conferences: replace with role types in your industry

### Step 1.5: Document the choices

Have the user create a file in their working directory:

```
[your-working-dir]/axes.md
```

Use the relevant subset of `templates/matrix-a.md` (the "Axes" section).

### Step 1.6: Update state

Update `conference-planning.yml`:

```yaml
phases:
  phase_1_axis_definition:
    status: completed
    notes: "Default axes + [adaptations made]"
```

Append to `decisions-log.md` (create if missing):

```markdown
## YYYY-MM-DD
- Phase 1 done. Size axis adapted for [domain]. Purpose axis [kept default / adapted to ...]. Job axis [kept default / adapted to ...].
```

### Step 1.7: Suggest next step

Say: "Phase 1 done. Phase 2 (Matrix A) is next. It's ~half a day, mostly
delegated to claude.ai Deep Research. Should we proceed?"

## Templates used

- `templates/matrix-a.md` (axes section)

## Validation

- [ ] All three axes have explicit definitions, not just labels
- [ ] P5 vs P6 distinction is clear to the user
- [ ] If `is_first_time: true`, the user understands they'll use alternative
  inputs in later phases

## Related

- ADR: `decisions/0002-3d-research-framework.md`
- Methodology: `methodology/conference-planning-framework.md` (Phase 1 section)
- Glossary: `docs/glossary.md`
- Next skill: `skills/phase-2-matrix-a/`

## Failure patterns to watch

- Forcing default axes onto a domain where they don't fit (the user agrees
  silently then struggles in Phase 2)
- Skipping P5 vs P6 explanation (causes Matrix A misclassifications later)
- Not documenting adaptations in `decisions-log.md` (loses the "why")
