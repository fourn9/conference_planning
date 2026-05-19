# ADR-0004: Session theme structuring methodology (Core → Top/Mid/Sub themes)

- **Status**: Accepted
- **Date**: 2026-05
- **Tags**: methodology, session-theme
- **Extends**: [ADR-0002](0002-3d-research-framework.md), [ADR-0003](0003-matrix-b-research-hardgate.md)

## Context

After Phase 4 (core theme extraction with heatmap + audience-shape
clustering), an implicit gap remained: how do core themes become a structure
that CFP applicants and speakers can locate themselves in?

In actual conference planning workflows, this gap was filled by repeated
iteration:

- Multiple axis choices were attempted (time / layer / decision / contrast /
  phase / agent / hierarchy)
- Critical review loops surfaced biases (AI overrepresentation, uniform
  granularity, binary traps)
- Granularity asymmetry across top themes was repeatedly debated

Without making this explicit, every conference reusing the framework would
re-discover these patterns the hard way.

## Decision

Adopt **Phase 4.6** between Phase 4 (core theme extraction) and Phase 5
(speaker research) with 8 sub-steps:

### Phase 4.6 sub-steps

1. **Input review + focus setting** (incl. tagline candidate)
2. **Provisional top themes (3-5)** — typically Why/What, How, Who, Other
3. **Accept granularity asymmetry** — Strategy ≈ 3 mids, Implementation ≈
   5-6 mids, Organization ≈ 4 mids
4. **Mid-theme axis selection** — try multiple (time / layer / decision /
   contrast / phase / agent / hierarchy)
5. **Sub themes = discussion points**, not labels
6. **Critical review loop ×2 minimum** — granularity / MECE / proper-noun /
   currency / target alignment / binary-trap / discussion-vs-label / AI bias
7. **Missing-topics check** — vs past data OR adjacent conferences OR Matrix
   B aggregation
8. **Horizontal layer + tagline finalization**

### Key opinionated choices

- **Granularity asymmetry is intentional**: Different top themes have
  different natural mid-counts. Forcing uniformity produces unnatural buckets.
- **Sub themes are discussion points**: "Service boundary redrawing and
  modular-monolith rollback" — not "Microservices".
- **Critical review ×2**: First pass catches surface issues; second pass
  catches biases that survived the first.
- **No past data is OK**: Matrix B aggregation (Skill: `analysis/matrix-b-genre-aggregation/`)
  and adjacent conference analysis (`analysis/adjacent-conference-analysis/`)
  serve as substitutes.

## Consequences

### Positive
- Implicit "structure the themes" step becomes explicit and reusable
- Critical review loop forces 2-pass review (catches second-pass bias)
- Granularity asymmetry accepted upfront, removing repeated "but these counts
  don't match" arguments
- "No past data" path documented (first-time events fully supported)

### Negative / Trade-offs
- Phase 4.6 adds 2-3 days to the timeline
- Axis selection has no single right answer (try multiple)
- "Asymmetric granularity" requires explicit team buy-in

### Risks
- Critical review can become procedural (running through a checklist without
  truly questioning); the agent should ask "is this really correct?" rather
  than mechanically applying the checklist
- "Discussion points" requires team writing discipline (drift toward labels
  is the default)

## Alternatives Considered

### Alt A: Core themes go directly to speaker research

Rejected — no structure, leaves CFP and speaker outreach ambiguous.

### Alt B: Top → Mid → Sub at uniform granularity

Rejected — forces unnatural buckets across top themes of different nature
(strategy vs implementation vs organization).

### Alt C: Single-axis structure (e.g., everything organized by purpose)

Rejected — purpose alone doesn't capture organization themes, design
philosophy, etc.

### Alt D: Theme structuring after speaker research

Rejected — flips the order; speakers should match themes, not the other way
around.

## References

- Extends ADR-0002, ADR-0003
- Skill: `skills/phase-4-6-session-theme-structuring/` (operationalizes
  Phase 4.6)
- Skills: `skills/analysis/matrix-b-genre-aggregation/`,
  `skills/analysis/adjacent-conference-analysis/` (no-past-data substitutes)
- Failure patterns: #16-20 in `failure-patterns.md`
