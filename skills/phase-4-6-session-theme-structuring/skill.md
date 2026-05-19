---
name: session-theme-structuring
phase: 4.6
prerequisites: [phase-4-core-themes, phase-4-5-internal-validation]
estimated_time: 2-3 days
---

# Skill: Phase 4.6 — Session Theme Structuring

## Purpose

Turn cross-cutting themes (Phase 4) into a hierarchical structure (top → mid
→ sub themes) that CFP applicants and speakers can locate themselves in.

## When to call this skill

- Phases 4 and 4.5 are `completed`
- `conference-planning.yml` shows
  `phase_4_6_session_theme_structuring: pending`

## Steps (for the agent)

### Step 4.6.1: Input review & focus setting

Collect:

- Core themes (Phase 4)
- Audience-shape clusters (Phase 4-c)
- Target attendee growth axis (whose count you want to grow)
- Past session distribution (if available)
- Internal validation insights (Phase 4.5)

If no past data:
- Use `skills/analysis/matrix-b-genre-aggregation/`
- Optionally `skills/analysis/adjacent-conference-analysis/`

Then ask: **"What's the conference about, in one sentence?"** This is the
tagline candidate.

### Step 4.6.2: Provisional top-themes (3-5)

Default split is Why/What, How, Who, Other:

- **Strategy & design philosophy** (Why/What)
- **Implementation & operations** (How)
- **Organization & people** (Who)
- **Other / supplements** (timeless principles, international trends, etc.)

3 + Other is the most stable. 5+ creates confusion at CFP application time.

### Step 4.6.3: Accept granularity asymmetry

Don't force equal counts across top themes:

- Strategy ≈ 3 mid themes (abstract is fine)
- Implementation ≈ 5-6 mid themes (specialist domains)
- Organization ≈ 4 mid themes (hierarchy: macro → micro → individual)
- Other ≈ 1-2 mid themes

**Critical**: This asymmetry is the framework's strongest opinion. Resist
the urge to "tidy up" the counts.

### Step 4.6.4: Mid-theme axis selection (try multiple)

For each top theme, pick an axis style:

| Axis | Examples | Fits |
|---|---|---|
| Time | Future / Present / Past+Future | Strategy |
| Layer | App / Data / Ops / Infra / Security | Implementation |
| Decision | Expand / Connect / Separate | Multi-product strategy |
| Contrast | Autonomy vs. Control / Sync vs. Async | Philosophy themes |
| Phase | Launch / Scale / Mature | Business-stage themes |
| Agent | Human / Deterministic / AI | Responsibility themes |
| Hierarchy | Macro / Mid / Micro / Individual | Organization themes |

**Try 3-5 candidate axes per top theme**, then pick the one matching the
target audience's mental model.

### Step 4.6.5: Sub-themes = "discussion points"

Sub themes should be **what's actually debated when executing**, not labels:

| ✅ OK | ❌ NG |
|---|---|
| Service boundaries and modular-monolith rollback | "Microservices" (label only) |
| Data migration from a shared DB, no downtime | "Legacy migration" (too vague) |
| SLO/SLI setup and organizational rollout | "SRE" (label) |
| "Change in flight" — modernization without downtime | "Modernization" (label) |

Each mid theme: 4-5 sub themes.

### Step 4.6.6: Critical review loop (×2 minimum)

For the whole structure, ask:

| Check | Question |
|---|---|
| Granularity | Are top/mid/sub gaps appropriate per axis? |
| MECE-ness | Overlaps? Gaps? |
| Proper nouns | Any "[Company]-style X" leaking in? |
| Currency | Does it reflect the target event date's reality? |
| Target alignment | Are these the actual debates of your target jobs? |
| Binary trap | Forcing things into 2 when 3 or spectrum is more honest? |
| Discussion vs. labels | Sub themes are debates, not categories? |
| AI bias | Forcing AI into every theme where it doesn't belong? |

Minimum 2 passes. Bias often appears only on the second look.

### Step 4.6.7: Missing-topics check

Cross-reference against:

- Past session distribution (if `use_historical_data: true`)
- Adjacent conference distribution (Skill: `skills/analysis/adjacent-conference-analysis/`)
- Matrix B genre distribution (Skill: `skills/analysis/matrix-b-genre-aggregation/`)
- Heatmap top themes (do all keynote-candidate themes appear somewhere?)
- Target audience growth axis (jobs you want to grow — are their interests
  covered?)

Add or rearrange if anything material is missing.

### Step 4.6.8: Horizontal layer + tagline

- **Horizontal layer**: cross-cutting design philosophy (modular monolith vs
  microservices choice, autonomy vs control, etc.). Sits beside top themes,
  not inside them.
- **Tagline**: one-sentence summary of the whole structure. Should
  encapsulate the conference's why.

### Step 4.6.9: Output

Have the user save to their working directory:

```
[your-working-dir]/session-theme-structure.md
```

Format per `templates/session-theme-structure.md`.

### Step 4.6.10: Update state

```yaml
phases:
  phase_4_6_session_theme_structuring:
    status: completed
    notes: "Tagline: [tagline]. [X] top themes, [Y] mid themes, [Z] sub themes."
```

Log to `decisions-log.md` with the final tagline.

## Templates used

- `templates/session-theme-structure.md`

## Validation

- [ ] Granularity is intentionally asymmetric across top themes
- [ ] Sub themes are discussion points, not labels
- [ ] Critical review loop applied ≥2 times
- [ ] Missing topics check completed (past data, adjacent conferences, or
  Matrix B aggregation, depending on what's available)
- [ ] Horizontal layer documented separately from top themes
- [ ] Tagline is one sentence and captures the whole

## Related

- ADR: `decisions/0004-session-theme-structuring-methodology.md`
- ADR: `decisions/0002-3d-research-framework.md`
- Methodology: `methodology/conference-planning-framework.md` (Phase 4.6)
- Next phase: Speaker research (Phase 5, lightly templated)

## Failure patterns to watch

- **Forcing uniform granularity** (#16): the most common failure here
- **One theme = one session count thinking** (#17): themes are sorting axes,
  not session quotas
- **AI overrepresentation** (#18): if 70%+ of subs invoke AI, you've drifted
- **Binary-trap framing** (#19): "X vs Y" sometimes hides a third option
- **Label-only sub themes** (#20): "Data platform" is not a sub theme; "Data
  platform genre normalization across multiple products" is
