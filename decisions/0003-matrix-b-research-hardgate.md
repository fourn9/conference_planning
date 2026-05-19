# ADR-0003: Matrix B research hardgate and process discipline

- **Status**: Accepted
- **Date**: 2026-05
- **Tags**: research, methodology, validation
- **Extends**: [ADR-0001](0001-research-source-evaluation.md), [ADR-0002](0002-3d-research-framework.md)

## Context

In Matrix B initial implementations, candidate adoption from raw research
was approximately 15-20%. Failure modes broke into four patterns:

1. **Method-name keyword searches** caught concept articles, handbooks, and
   attendee summaries — not first-hand author work
2. **Adjacent-job leakage** crossed VPoE / architect / data / ML / startup
   CTO into BE/FS or TL rows
3. **Company-level (not product-level) phase judgement** misclassified
   business-unit-specific work
4. **Industry-trend / other-company-summary articles** got counted as
   first-hand decisions

Without explicit gates, these failure modes would recur every time the
framework was reused.

## Decision

Apply seven **hard gates** (G1-G7) to every Matrix B candidate URL/source:

| Gate | Check |
|---|---|
| G1 | Author's job is identifiable (matches the cell's job category) |
| G2 | Output dated 2024-01 or later (startups: 2021+) |
| G3 | Content reflects **first-hand** experience at the author's own product |
| G4 | URL is verifiable, author exists, quote can be reproduced |
| G5 | **Strict** job category fit (adjacent jobs not acceptable for this cell) |
| G6 | Content substance beyond title (real engineering claims) |
| G7 | Contextual match with the purpose (not just keyword) |

Plus six **process disciplines**:

- (a) Search → Body-read → 3-point memo → Adopt/reject. Never adopt by snippet.
- (b) Matrix A is **selection criteria material**, not a closed list. Cite
  Matrix A's reasoning but search beyond its companies.
- (c) One article = potentially multiple "things to explore" entries (M:N).
  Cite per-entry.
- (d) **"No candidate found" is acceptable**. Empty cells become Matrix A
  hypothesis re-check candidates.
- (e) **Rigorous existence check**: Each URL is accessed; access date is
  recorded.
- (f) **Selection criteria = 3 elements**: service attributes / press / arch
  signals. Do NOT include: organization conditions / arch presumptions /
  cell-content / executive proclamations.

Plus **adjacent-job rules**:

| Adjacent role | Default placement |
|---|---|
| VPoE | EM row, or own section |
| Architect | TL row (only if job description overlaps) |
| Data engineer / data platform engineer | Data row |
| ML engineer | Prerequisite knowledge section (not Matrix B rows) |
| Pre-PMF CTO with TL hands-on | TL row OK |
| Tech-enterprise / growth-stage CTO | Matrix A only (not Matrix B rows) |

Plus a **prerequisite knowledge section** (parallel to Matrix B rows): out-of-
category articles (ML, platform engineering, etc.) organized by purpose, NOT
in the 7-job rows.

## Consequences

### Positive
- Adoption rate of raw research dramatically improves (15-20% → much higher
  after gate enforcement)
- Persona work has higher-fidelity sources
- Across-row inconsistencies (same author OK in TL, NG in BE/FS) caught
  systematically
- "No candidate" tracking surfaces Matrix A weak cells for re-research

### Negative / Trade-offs
- Per-URL evaluation cost increases
- Rejected candidates pile up — `rejected-candidates.md` tracking needed
- Edge cases ("VPoE article that reads like TL content") require explicit
  rule referencing

### Risks
- Strict G2 (2024+) may reject still-current 2023 standards (relaxation
  process is documented; rare in practice)
- G5 strictness can feel punitive when an article is clearly relevant but
  job category is one row off

## Alternatives Considered

### Alt A: Less strict gates, accept 20-30% gate-bypass rate

Rejected — defeats the purpose; circular reasoning reasserts.

### Alt B: Single-gate process (just "is this first-hand?")

Rejected — first-hand alone doesn't catch keyword-match, adjacent-job,
company-level confusions.

### Alt C: Gate-based filtering after free-search

Same as Alt A — the gating happens too late and most adopted candidates are
already weak.

## References

- Extends ADR-0001, ADR-0002
- Skill: `skills/validation/hardgate-evaluation/` (operationalizes G1-G7)
- Skill: `skills/phase-3-matrix-b/` (calls hardgate during cell construction)
- Failure patterns: #11-15 in `failure-patterns.md`
