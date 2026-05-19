# ADR-0001: Research source evaluation and size-phase cross-cut

- **Status**: Accepted
- **Date**: 2026-05
- **Tags**: research, methodology
- **Extended by**: [ADR-0002](0002-3d-research-framework.md)

## Context

Early conference research drew from a mix of:

- Personal tech blogs
- Company tech blogs
- Conference talks
- Concept / handbook articles
- Survey / list articles

Without explicit source-quality evaluation, all were weighted equally. Result:
concept articles and "10 best microservices articles" lists got the same
weight as first-hand engineer accounts. Personas built on this mix were
average-ed and didn't reflect real practitioner experience.

Additionally, when segmenting by company size alone, "what each size cares
about" was inferred from the cross-cut of unevaluated sources — circular.

## Decision

Introduce two practices:

### 1. Source-quality evaluation

Each source URL is tagged with:

- **Author's role** (explicit / inferred / unknown)
- **First-hand degree** (first-hand / second-hand / third-hand)
- **Time window** (current standard: 2024-01 to today; startups extend to
  2021)

### 2. Size × Phase cross-cut

Companies × purpose (P1-P6) becomes a 2D cross-cut. Each cell uses sources
filtered through the source-quality evaluation above.

This breaks the circularity: business strategy (IR/strategy) feeds size
classification, then engineering content (filtered) feeds the phase-level
detail.

## Consequences

### Positive
- Source quality becomes auditable
- Persona work has a concrete evidence base
- Circular reasoning between "size" and "topics" broken

### Negative / Trade-offs
- Higher upfront cost per URL (must check author role, date, hand-degree)
- Source pool shrinks (~50-70% rejection initially)

### Risks
- "First-hand" is a judgment call; teams must align on edge cases
- Startups have fewer 2024+ sources — extended time window per ADR

## Alternatives Considered

### Alt A: No source evaluation, weight everything equally

Rejected — produced averaged personas that no one recognized.

### Alt B: Source evaluation but no cross-cut (size only)

Rejected — still left "what each size cares about" inferred from a
self-validating sample.

## References

- Extended by ADR-0002 (3D framework introduces purpose axis as a first-class
  cross-cut)
- Skill: `skills/validation/hardgate-evaluation/` (operationalizes the source
  evaluation)
