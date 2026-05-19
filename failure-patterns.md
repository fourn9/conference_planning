# Failure Patterns

Twenty patterns to avoid when using this framework. Numbered for cross-reference
from skills and ADRs.

---

## Research-phase failures

### #1 — Tech-blog lens for Matrix A

**Symptom**: Matrix A built from "what's discussed on tech blogs"

**Result**: Confuses business strategy with engineering trend; misjudges main
battlefields per size segment

**Fix**: Matrix A must start from IR / mid-term plans / executive interviews.
Tech blogs are corroborating evidence, not primary.

### #2 — Mixing What/Background/Why/Explore in Matrix B

**Symptom**: A single cell merges observation, context, hypothesis, and
exploration ideas

**Result**: No separation between fact and hypothesis; not testable

**Fix**: Use 4 numbered sections (Issue / Background / Reason / Explore) with
parallel numbering. See Phase 3 skill.

### #3 — "Things to explore" written as hearing questions

**Symptom**: "What did Company X do?" written into the explore section

**Result**: Cannot become session themes directly

**Fix**: Write explore entries as abstract topics, e.g., "patterns for
parallel runs during legacy modernization"

### #4 — Proper-noun-dependent explore entries

**Symptom**: "Company-X-style microservices migration"

**Result**: Other speakers can't address it; theme is locked to one company

**Fix**: Abstract first. Link to specific companies only in the speaker
research phase.

### #5 — Single-size-segment core themes

**Symptom**: A theme that only matters to one size segment promoted to "core"

**Result**: Most of your audience won't show up

**Fix**: Phase 4-c: confirm multiple size segments mark ◎ before promoting

### #6 — Broken numbering across the 4 sections

**Symptom**: Issue has 3 entries, Background has 4, Reason has 2

**Result**: Cannot trace which background backs which issue

**Fix**: Same count across all four. Mark "limited" if some genuinely have
no entry.

### #7 — Mechanical-only clustering

**Symptom**: Cluster by Active P-set overlap, accept "splits into 3 clean groups"

**Result**: Misses actual audience structure

**Fix**: Phase 4-b (heatmap) + 4-c (audience-shape clustering). Question
any "clean 3-way split".

### #8 — Role-similarity binding

**Symptom**: Group TL × EM as "leadership", SRE × infra as "operations"

**Result**: Doesn't match actual issue structure

**Fix**: Group by same-issue-different-angle, not by role taxonomic similarity.

### #9 — Skipping internal validation

**Symptom**: Matrix B finalized purely from public sources

**Result**: Hidden biases (web-app default, microservices default) survive
unchecked

**Fix**: Phase 4.5 with 2-4 internal engineers.

### #10 — Too-abstract internal-validation prompts

**Symptom**: Ask engineers "which of P1-P6 is your phase?" alone

**Result**: Engineers reply "too abstract to answer"

**Fix**: Send the P axis + your specific Matrix B hypotheses + "match or not?"
all in one prompt.

---

## Matrix B hard-gate failures (ADR-0003)

### #11 — Method-keyword search for Matrix B

**Symptom**: Search "ADR", "DDD", "ASDD" — adopt hit results

**Result**: Get concept articles, handbooks, attendee summaries — not
first-hand author work

**Fix**: G3 (first-hand) + G7 (context). Search by person/event, not by method.

### #12 — Adjacent-job leakage

**Symptom**: VPoE / architect / ML engineer / startup CTO articles slip into
BE/FS or TL cells

**Result**: Same author would be OK in TL but NG in BE/FS — inconsistency
appears across rows

**Fix**: G5 per row. Apply adjacent-job rules in `skills/validation/hardgate-evaluation/`.

### #13 — Company-level (not product-level) phase assessment

**Symptom**: "Company-X is growth-stage" applied to a whole company; ignores
business unit differences

**Result**: Misclassifies authors

**Fix**: G2 must include "product/business-unit-level phase identifiable".
Reassess per product.

### #14 — Industry-summary articles as first-hand

**Symptom**: "Industry REST API trends" treated as practitioner output

**Result**: Lacks "what they actually decided" — Phase 4 base weakens

**Fix**: G3 first-hand check. Industry summaries go to "background knowledge",
not Matrix B cells.

### #15 — Mixing criteria with assumptions

**Symptom**: Selection rule includes phase issues ("ADR is formalizing"),
organization conditions ("they have dedicated SRE"), architecture assumptions
("they're on a shared DB")

**Result**: claude.ai cannot judge from external evidence; misses non-matching
patterns

**Fix**: Criteria = 3 elements (service attributes / external signals /
architecture signals). Issue/org/assumption belong to the cell content, not
the selection rule.

---

## Session-theme structuring failures (ADR-0004)

### #16 — Forcing uniform granularity

**Symptom**: All top themes have exactly N mid themes

**Result**: Strategy (abstract) and Implementation (specialist) and
Organization (hierarchical) are forced into unnatural buckets

**Fix**: Accept asymmetry. Strategy ≈ 3, Implementation ≈ 5-6, Organization
≈ 4. See ADR-0004.

### #17 — "One theme = one session" thinking

**Symptom**: Calculate "should we add a 5th top theme to fit 5 sessions"

**Result**: Themes become quota labels, not sorting axes

**Fix**: Themes are CFP / speaker sorting axes. Session count is decided
separately.

### #18 — AI overrepresentation

**Symptom**: Every mid theme has an AI angle

**Result**: Non-AI core ideas (legacy modernization, organization,
foundational principles) get crowded out; target audience may turn off

**Fix**: AI as one topic among many. Phase 4.6 critical review explicitly
checks AI bias.

### #19 — Binary-trap framing

**Symptom**: Mid theme split as "Expand vs Consolidate", "Centralize vs
Decentralize"

**Result**: A third option (e.g., "stay independent") gets lost

**Fix**: Try 3-way or spectrum framings. "Expand / Connect / Separate" beats
"Expand vs Consolidate".

### #20 — Label-only sub themes

**Symptom**: Sub themes are taxonomy labels ("Microservices", "Data platform")

**Result**: CFP applicants/speakers can't see what's actually being debated

**Fix**: Write as discussion points: "Service boundary redrawing and
modular-monolith rollback", "Data platform genre normalization across multiple
products".
