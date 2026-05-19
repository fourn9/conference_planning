---
name: hardgate-evaluation
phase: validation
prerequisites: []
estimated_time: 5-10 minutes per candidate
---

# Skill: Hard-Gate Evaluation (G1-G7)

## Purpose

Apply seven mandatory checks (G1-G7) to a research candidate (a URL, source,
or person) before accepting them into Matrix B or speaker shortlists.

## When to call this skill

- Phase 3 Matrix B construction (per URL)
- Phase 5 Speaker research (per person)
- Any time a candidate result has weak evidence

## The seven gates

### G1: Identifiability
- Source: clear author with explicit name and current affiliation
- Candidate: name, current employer, role explicitly visible
- ❌ Anonymous posts, ❌ unattributed wiki articles, ❌ "an engineer at X"

### G2: Recency (2024+)
- Output must be dated **2024-01 or later** (adjust as your event date moves)
- For pre-PMF / very early companies, 2021+ acceptable (less coverage)
- ❌ Books / talks from 2022 or earlier (unless evergreen and re-cited)

### G3: First-hand experience
- Author/candidate has direct, current operational experience of the topic
- Their company actually built/runs/operates the thing they're describing
- ❌ "Survey of microservices patterns" (concept article, no first-hand)
- ❌ Interviews where the candidate is summarizing others, not doing

### G4: Verifiability
- URLs are live and the quote can be reproduced
- Names appear in the cited source
- Candidate's stated role exists at the company on official pages
- ❌ "as told by X to me in a private conversation" (uncited)

### G5: Strict category fit
- For Matrix B cells: must match the specific job (BE row != security row)
- For speaker themes: must match the specific theme, not just the parent
  area
- ❌ Adjacent jobs in the cell (a VPoE article in a TL cell is G5 fail)

### G6: Substance beyond title
- The candidate has output where they actually say what they think
- Not just a title / job description / company press release
- ❌ "Chief Architect at X" — without their own writing
- ❌ Speaker bio paragraphs (without the actual talk content)

### G7: Contextual match
- The content's full context matches the theme
- Not just a keyword that happens to appear
- ❌ Article mentions "microservices" once in passing, treated as
  microservices expertise

## Steps (for the agent)

### Step V.1: For each candidate

Read the source / candidate evidence. Check each gate G1-G7.

### Step V.2: Mark per gate

```
G1 ✅/❌  reason
G2 ✅/❌  reason
G3 ✅/❌  reason
G4 ✅/❌  reason
G5 ✅/❌  reason
G6 ✅/❌  reason
G7 ✅/❌  reason
```

### Step V.3: Decision

- All 7 ✅ → **adopt**
- Any ❌ → **reject** (with reason logged)

"No candidate found" is acceptable. **Never** soften gates to pad a list.

### Step V.4: Log

For accepted candidates: include the G1-G7 check status in the citation.
For rejected: log to a `rejected-candidates.md` with the failure reason.

This protects future re-research from re-evaluating the same rejected
candidate.

## When to relax gates (and how)

You may relax a gate ONLY with explicit documentation:

- **G2 relaxation** (acceptable older sources): document why this 2022
  source is still authoritative (e.g., the standard reference for a stable
  concept)
- **G3 relaxation** (concept articles as background): mark as "background
  knowledge", not as cell evidence. Place them in a separate
  "prerequisite knowledge" section (`methodology/conference-planning-framework.md`
  §4.6.4)

Never relax G1 (anonymous sources stay rejected).

## Failure modes if gates are skipped

- Matrix B cells fill with concept articles (no first-hand)
- Speaker shortlists fill with "name recognition" (not topic match)
- Re-research wastes time on candidates that have already been rejected
- Critical review (Phase 4 / 4.6) finds weak themes too late to fix

## Adjacent-job rules (G5 specifics)

For Matrix B:

| Adjacent role | Default placement |
|---|---|
| VPoE | EM row, or its own section |
| Architect | TL row (if and only if their job description overlaps) |
| Data engineer | Data row (added 2026-05 to Matrix B) |
| ML engineer | "prerequisite knowledge" section (not Matrix B rows) |
| Pre-PMF CTO with TL hands-on | TL row OK |
| Tech-enterprise / growth-stage CTO | Matrix A only (not Matrix B rows) |

Same author can pass G5 for one row but fail it for another. **Check G5 per
row**, not per author.

## Related

- ADR: `decisions/0003-matrix-b-research-hardgate-and-process.md`
- Methodology: `methodology/conference-planning-framework.md` (§4.6)
- Failure patterns: `failure-patterns.md` (#11-15)
