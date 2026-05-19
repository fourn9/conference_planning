# Conference Planning Framework — Methodology

> This file is the detailed background reference. For day-to-day execution,
> use `skills/` (each phase has its own `skill.md`).

## Position of this framework

A framework for planning **technical / engineering conferences**, focused on
the hardest decision layer: **theme, target audience, and speaker research**.

Logistics (venue, catering, sponsor contracts, registration) are out of scope.

## Full flow

```
[Phase 1] Axis Definition
   ↓
[Phase 2] Matrix A Creation (Size × Purpose) — claude.ai Deep Research
   ↓
[Phase 3] Matrix B Creation (Job × Purpose) — claude.ai with hard gates
   ↓
[Phase 4] Core Theme Extraction
   ├─ 4-a Mechanical extraction (Active P-set overlap)
   ├─ 4-b Topic-origin heatmap (◎○△× per size × job for each topic)
   └─ 4-c Audience-shape clustering
   ↓
[Phase 4.5] Internal Validation Hypothesis Loop (2-4 engineers DM)
   ↓
[Phase 4.6] Session Theme Structuring (Top → Mid → Sub) — ADR-0004
   ↓
[Phase 5] Speaker Candidate Research (extends to your own implementation)
   ↓
[Phase 6] Session Design / Hearing Design
```

Time estimates per phase:

- Phase 1: 30 minutes
- Phase 2: Half a day (mostly claude.ai delegation)
- Phase 3: 3-5 hours
- Phase 4: 2-4 hours
- Phase 4.5: 2-3 days (calendar; <2 hours actual work)
- Phase 4.6: 2-3 days
- Phase 5: Days to weeks
- Phase 6: 1-2 days

## Purpose axis (P1-P6) definition

| ID | Purpose | Definition | Typical company examples |
|---|---|---|---|
| **P1** | New product launch | 0→1, MVP, PMF exploration | Startups generally |
| **P2** | Scaling existing product | 1→N, scalability | Growth-stage |
| **P3** | Multi-product integration | M&A, internal consolidation, platforming | Multi-product mid-to-large |
| **P4** | Modernization | Legacy modernization, 7Rs (regardless of AI) | Non-tech enterprises rebuilding core systems |
| **P5** | AI add-on | Bolt-on AI features, existing arch preserved | "Add AI search to existing product" |
| **P6** | AI-native | Architecture rebuilt around AI, or born with AI | "AI-first reimagining of product" |

### P5 vs P6 boundary (the most commonly confused)

| Aspect | P5 AI add-on | P6 AI-native |
|---|---|---|
| Existing arch | Preserved (API addition, sidecar) | Rebuilt or from scratch |
| AI position | One feature among many | System core |
| Failure impact | Existing functions still work | System-wide impact |
| Design mindset | "How to connect AI?" | "Re-conceive everything around AI" |

## Activity level (◎○△×)

| Mark | Meaning | Inference basis |
|---|---|---|
| ◎ | Main battlefield | IR / mid-term plan explicit; exec investment commitment |
| ○ | Sub-battlefield | Some BUs / departments doing it; recent press as primary signal |
| △ | Limited | Early exploration or one-team experimentation |
| × | Not applicable | Rare due to business profile |

## Matrix A construction

See `skills/phase-2-matrix-a/skill.md` for the execution skill. Key
methodology points:

### Source priority

1. IR / earnings / mid-term plan (most authoritative)
2. Executive interviews (PRs, press releases — last 12 months)
3. Recruiting JDs (current direction signals)
4. Industry general press
5. Recent panel / conference exec appearances

**Tech blogs ONLY as corroborating evidence**, never primary for Matrix A.

### Time window

Established companies: 2024-01 onward.
Pre-PMF: 2021 onward (limited coverage).

### Output format

Standard 5 × 6 matrix with one cell containing:

- Mark (◎○△×)
- Rationale one-liner (one sentence pointing to the source signal)

Reference URLs collected per size segment (not per cell — easier audit).

## Matrix B construction

See `skills/phase-3-matrix-b/skill.md` for the execution skill. Key
methodology points:

### Cell structure (4 numbered sections, parallel numbering)

```
Issue (What — observed gap):
  1. ...
  2. ...
  3. ...

Background (Where / When / How — factual context):
  1. ... (context of issue 1)
  2. ... (context of issue 2)
  3. ... (context of issue 3)

Reason (Why — hypothesis):
  1. ... (why issue 1 occurs)
  2. ... (why issue 2 occurs)
  3. ... (why issue 3 occurs)

Things to explore (= session theme seeds):
  1. ... (abstract topic from issue 1)
  2. ... (abstract topic from issue 2)
  3. ... (abstract topic from issue 3)
```

### Hard gates (G1-G7) for source acceptance

See `skills/validation/hardgate-evaluation/` and ADR-0003.

### Adjacent-job rules

| Adjacent role | Default placement |
|---|---|
| VPoE | EM row, or own section |
| Architect | TL row (overlapping job desc only) |
| Data eng / Data platform eng | Data row |
| ML engineer | Prerequisite knowledge section (not Matrix B rows) |
| Pre-PMF CTO with TL hands-on | TL row OK |
| Tech-enterprise / growth-stage CTO | Matrix A only |

## Phase 4: Core theme extraction

### 4-a: Mechanical extraction

Find cross-cutting topics (appearing in 2+ Matrix B cells across different
jobs × purposes).

### 4-b: Topic-origin heatmap

For each topic, mark per-size × per-job temperature (◎○△×).

Build one heatmap per topic. Topics typically settle to 10-16 cross-cutting
themes.

### 4-c: Audience-shape clustering

Group topics by **audience shape** (same hot zones), not by topic similarity.

Common clusters (your domain will produce its own):

| Cluster axis | Linking sizes | Example topics |
|---|---|---|
| Legacy / regulation | Non-tech ↔ Tech enterprise | Phased modernization, vendor responsibility, on-prem return |
| Common-platform / governance | Tech enterprise ↔ Growth-stage | Shared DB exit, autonomy vs control, cross-cutting ADR |
| First-specialization | Growth-stage ↔ Startup | Specialist SRE/Sec hire, SSO/OIDC phased, SLO rollout |
| Pre-PMF + part-time | Startup ↔ Pre-PMF | Pre-PMF minimum, Make-Buy, small-team SRE |
| AI common (horizontal) | All sizes | AI inference SLO, AI inference infra, AI agent new threats |

### Cross-cutting theme ranking

| Reach | Condition | Slot type |
|---|---|---|
| Widest | 6 jobs × 5 sizes | Keynote |
| Wide | 4-5 jobs × 4-5 sizes | Main track |
| Narrow / hot | 2-3 jobs × 1-2 sizes | Sub-track / pickup |

## Phase 4.5: Internal validation

Matrix B is built from public sources, so internal hypotheses need testing
against real practitioners.

### Implementation procedure

1. Select 2-4 engineers in your target audience (job diversity preserved)
2. Send DM with: purpose axis definition + your Matrix B hypotheses +
   "matches your experience or not?" questions
3. Interpret responses: their self-located purpose / actual issues /
   confirmations / additions
4. Pattern map: if their description matches a known pattern (Data Mesh,
   Modular Monolith, Conway's Law, etc.) → send second-round DM to confirm
5. Update Matrix B to v2

### DM template (first round) — see `skills/phase-4-5-internal-validation/skill.md` for the full template

## Phase 4.6: Session theme structuring

See `skills/phase-4-6-session-theme-structuring/skill.md` for the execution
skill. Methodology highlights:

### Sub-steps

1. Input review + focus setting (tagline candidate)
2. Provisional top themes (3-5)
3. **Accept granularity asymmetry** (Strategy ≈ 3, Implementation ≈ 5-6,
   Organization ≈ 4)
4. Mid-theme axis selection (try multiple)
5. Sub themes = discussion points, not labels
6. Critical review loop ×2 minimum
7. Missing-topics check (past data / adjacent conferences / Matrix B aggregation)
8. Horizontal layer + tagline finalization

### Axis options for mid themes

| Axis | Example | Fits |
|---|---|---|
| Time | Future / Present / Past+Future | Strategy themes |
| Layer | App / Data / Ops / Infra / Security | Implementation themes |
| Decision | Expand / Connect / Separate | Multi-product strategy |
| Contrast | Autonomy vs. Control / Sync vs. Async | Philosophy themes |
| Phase | Launch / Scale / Mature | Business-stage themes |
| Agent | Human / Deterministic / AI | Responsibility themes |
| Hierarchy | Macro / Mid / Micro / Individual | Organization themes |

## Phase Z: Reusability checklist (when adapting for a new conference)

- [ ] Confirm: New conference or major rebrand (not annual update)
- [ ] Adapt 5 size segments to domain
- [ ] Adapt P1-P6 (purpose axis) to domain
- [ ] Adapt high-priority 7 jobs to domain
- [ ] Customize claude.ai prompts (Matrix A, Matrix B)
- [ ] Inherit ADR-0001/0002/0003/0004 disciplines (source evaluation,
  framework, hardgates, theme structuring)
- [ ] Adjust adjacent-job rules per domain
- [ ] Apply prerequisite knowledge section as needed
- [ ] Pre-read failure patterns #1-20
- [ ] Apply Phase 4.6 (session theme structuring as a first-class step)
- [ ] Document new failure patterns (open Issue or PR)

## Failure patterns

See `failure-patterns.md` for the full catalog.

## Related

- ADRs in `decisions/` explain *why* methodology choices are made
- Skills in `skills/` provide step-by-step execution procedures
- Templates in `templates/` are output schemas
- This file is the bridge between the two
