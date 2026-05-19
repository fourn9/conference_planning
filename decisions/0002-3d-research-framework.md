# ADR-0002: 3D Research Framework (Size × Purpose × Job)

- **Status**: Accepted
- **Date**: 2026-05
- **Tags**: research, methodology, persona, core-theme
- **Extends**: [ADR-0001](0001-research-source-evaluation.md)
- **Extended by**: [ADR-0003](0003-matrix-b-research-hardgate.md), [ADR-0004](0004-session-theme-structuring.md)

## Context

Building on ADR-0001 (source evaluation + size × phase cross-cut), the
framework still showed three structural problems:

1. **Same job, different purpose → different interests**: A backend engineer
   in a "new launch" phase cares about different things than a backend engineer
   in a "modernization" phase. Mixing these averaged out the persona.

2. **Circular reasoning between size and architecture topics**: Architecture
   topics from tech blogs were being used to classify companies — but tech
   blog content depends on what the company is actually investing in. Loop.

3. **Issue / Background / Reason / Things-to-explore conflated**: A single
   field "challenges in this cell" mixed observation (what), context (where/
   when), interpretation (why), and exploration ideas (what to explore). No
   testability.

4. **"Things to explore" interpretation drift**: Some used it as hearing
   questions for engineers; others used it as session theme seeds for
   organizers. Different downstream uses.

## Decision

Adopt a **3-axis decomposition into two 2D matrices**:

### Axes

- **Size** (5 segments): non-tech enterprise / tech enterprise / growth-stage /
  startup / pre-PMF
- **Purpose** (6 levels, P1-P6): new launch / scaling / multi-product
  integration / modernization / AI add-on / AI-native rebuild
- **Job** (7 high-priority): BE/FS / TL / EM / SRE / infra / security / data

### Two 2D matrices

- **Matrix A**: Size × Purpose (business-strategy layer, sourced from IR /
  strategy / executives)
- **Matrix B**: Job × Purpose (technical-implementation layer, sourced from
  tech blogs / talks / engineering podcasts)

Both share the **Purpose axis** as their spine.

### Matrix B cell structure (mandatory)

Each cell has 4 numbered sections:

1. **Issue (What)**: observed gap
2. **Background (Where / When / How)**: factual context
3. **Reason (Why)**: hypothesized cause
4. **Things to explore (= session theme seeds)**: abstract topics for
   speakers

Same numbering across sections (issue 1 ↔ background 1 ↔ reason 1 ↔ explore 1).

### "Things to explore" = session theme seeds

Not hearing questions. Abstract topics suitable for speaker research and CFP
applicants.

## Consequences

### Positive
- Persona depth: same-job-different-purpose interests are now distinguishable
- Source layer separation prevents circular reasoning
- Testability through fact / hypothesis separation
- Session theme seeds traceable to specific cells
- Reusable across conference domains

### Negative / Trade-offs
- 42 Matrix B cells × 4 sections = significant authoring cost
- Background / reason fields require fact-collection and hypothesis-forming
- Matrix A IR research is slower than tech-blog scanning

### Risks
- P5 vs P6 boundary is the most-mistaken (AI add-on vs AI-native)
- "Active scope" annotation per cell can become subjective without
  cross-checking against Matrix A
- Startup time-window extensions risk getting applied elsewhere

## Alternatives Considered

### Alt A: 3D matrix (5×6×7=210 cells)

Rejected — too high cognitive load. Two 2D matrices keep mental tractability.

### Alt B: Size × Job only (ADR-0001 extension)

Rejected — misses the "same job, different purpose" insight that motivated
this ADR.

### Alt C: Size × Purpose only (job added later as a persona overlay)

Rejected — job-specific concerns under each purpose lose granularity if
attached only at persona time.

### Alt D: Driver axis as primary (instead of purpose)

[Business growth] / [regulation] / [tech debt] / [AI integration] as the
primary axis. Rejected — drivers and purposes overlap, and drivers are
better captured in the Reason field.

## References

- Extends ADR-0001
- Extended by ADR-0003 (Matrix B selection discipline)
- Extended by ADR-0004 (theme structuring downstream)
- Skills: `skills/phase-1-axis-definition/`, `skills/phase-2-matrix-a/`,
  `skills/phase-3-matrix-b/`
- Methodology: `methodology/conference-planning-framework.md`
