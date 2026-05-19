---
name: matrix-b-genre-aggregation
phase: analysis
prerequisites: [phase-3-matrix-b]
estimated_time: 1-2 hours
---

# Skill: Matrix B Genre Aggregation

## Purpose

Substitute for "past session distribution" when no past event data exists.
Aggregates "things to explore" across all Matrix B cells by genre to produce
a distribution proxy.

## When to call this skill

- Approaching Phase 4.6 without past event data
- `conference-planning.yml` has `use_historical_data: false` or
  `is_first_time: true`
- Need a distribution check for theme balance

## Steps (for the agent)

### Step A.1: Define genres for this domain

Default genres (adapt):

- AI-related (any topic where AI is the primary lens)
- Architecture renewal (modernization, legacy)
- Multi-product / multi-service
- Data platform
- Reliability / observability
- Security
- Infrastructure / platform
- Organization / process

### Step A.2: Tag each "things to explore" entry

For each of the 42 Matrix B cells, for each numbered entry in "things to
explore", tag with one or more genres.

(Entries can have multiple genre tags. Example: "Data API for Agent with
authn" → AI + Data + Security.)

### Step A.3: Aggregate

Count entries per genre. Compute percentages.

Output:

```
Genre distribution (Matrix B aggregation):

| Genre | Entries | % |
|---|---|---|
| AI-related | X | Y% |
| Architecture renewal | X | Y% |
| Multi-product | X | Y% |
| Data platform | X | Y% |
| ... | ... | ... |
```

### Step A.4: Compare to expected reality

A balanced distribution (heuristic, depends on domain):

- AI: 20-40% (higher means AI-focused conference; lower means broader)
- Architecture/modernization: 15-25%
- Multi-product: 10-20%
- Data: 5-15%
- Reliability: 5-10%
- Security: 5-10%
- Infrastructure: 5-15%
- Organization: 10-15%

If any genre is >50%, that's a strong signal of bias (re-research that area
or actively scout the underrepresented genres).

### Step A.5: Feed into Phase 4.6 missing-topics check

Phase 4.6 (Step 4.6.7) will use this distribution as the "expected reality"
for the theme structure being built. The theme structure should roughly
mirror this distribution.

## Templates used

- (none — output is inline analysis)

## Validation

- [ ] Tagging is M:N (one entry can have multiple genres)
- [ ] Total entries match Matrix B's actual "things to explore" count
- [ ] At least one comparison to expected distribution noted

## Related

- Used by: `skills/phase-4-6-session-theme-structuring/` (Step 4.6.7)
- Substitutes: past-session-distribution
- See also: `skills/analysis/adjacent-conference-analysis/`

## Failure patterns to watch

- Single-genre tagging when entries genuinely span multiple genres (loses
  signal)
- Comparing to "what the team wants" instead of objective external proxy
