# When to Use This Framework

A short guide to whether this framework fits your situation, and what to do
when parts of it don't.

## Use the full framework when

- ✅ New conference, first edition
- ✅ Major rebrand of an existing conference (>30% theme change)
- ✅ ≥500 expected attendees
- ✅ You have ~2-3 weeks for the planning phase
- ✅ Your domain has enough public material (tech blogs, talks, IR docs) to
  research from

## Use a subset when

| Your situation | What to keep | What to skip |
|---|---|---|
| Small internal event (<200) | Phase 1, Phase 4.6 (themes) | Matrix A (Phase 2), most of Matrix B |
| Annual update of an existing event | Phase 4.5 (validate against last year's audience), Phase 4.6 | Phase 1-3 if axes haven't changed |
| Strict budget, ~5 days planning total | Phase 1, simplified Matrix B, Phase 4 | Phase 4.5 (internal validation), Phase 4.6 sub-themes |
| Very specific domain (one company event) | Phase 1, Phase 3 (Job × Purpose) | Phase 2 (Matrix A) — not enough breadth |

## Skip the framework entirely when

- ❌ Recurring event with stable themes year-over-year (just iterate on speakers)
- ❌ Single-topic event where the theme is given (e.g., "ReactConf")
- ❌ Workshop-only events (no plenary sessions)
- ❌ <100 attendees with the audience pre-existing (e.g., user group meetup)

## What if I don't have past event data?

This is the default assumption. Set `is_first_time: true` in
`conference-planning.yml`.

Without past data, you cannot use:

- Past session count per theme
- Past attendee feedback
- Past sponsor session distribution

Instead, use these alternative inputs:

### Alternative A: Matrix B genre aggregation

Your own Matrix B (Phase 3) has 42+ "things to explore" entries across cells.
Aggregate these by genre. The distribution becomes your "what's hot" proxy.

**Skill**: `skills/analysis/matrix-b-genre-aggregation/`

### Alternative B: Adjacent conference analysis

Find 2-4 conferences in your domain or adjacent. Collect their session lists
(public, usually on conference websites). Categorize sessions by genre. The
distribution becomes your external proxy.

Example for a software architecture conference:
- QCon (San Francisco, London, NYC)
- GOTO (Copenhagen, Aarhus)
- O'Reilly Software Architecture
- domain-specific local conferences

**Skill**: `skills/analysis/adjacent-conference-analysis/`

### Alternative C: Pre-event hearing of target attendees

Extend Phase 4.5 to non-internal targets. Send 5-10 potential attendees a
structured survey:

- What 3 topics would you most want to hear about?
- What 3 topics are over-covered already?
- Which speakers (anywhere) would you cross the country to hear?

This gives you direct demand signal.

### Alternative D: Industry trend reports

- ThoughtWorks Technology Radar (yearly, 4 quadrants × 4 rings)
- Gartner Hype Cycle (your domain's chart)
- Stack Overflow Developer Survey
- State of [language/framework] reports

These give you the macro-trend axis.

## What if my domain is niche?

For domains with limited public material (e.g., a regional bank engineering
conference, an internal-only product team event), Matrix A becomes thin. The
framework still works, but:

- Lean more on Phase 3 (Matrix B) and Phase 4.5 (internal validation)
- Skip or simplify Matrix A
- The "axis definition" (Phase 1) may need significant adaptation — purpose
  axis (P1-P6) is engineering-flavored; rename it to match your domain

## What if my domain is non-technical?

The structural ideas (size × purpose × job decomposition, hard gates, theme
structuring) generalize. But the default axes and example skills assume a
technical audience. Adapt:

- Replace "Job" axis with role types appropriate to your industry
- Replace "Purpose" axis with strategic priorities relevant to your audience
- Most failure patterns still apply (AI bias may not, but
  "same-company concentration" and "expert-overload" definitely do)

If you adapt the framework for a non-technical conference, **please share a
case study via an Issue**. We'd love to broaden the examples.

## Mixing approaches

Most real planning uses 2-3 alternatives in combination:

- Matrix B genre aggregation (your own data) + Adjacent conference analysis
  (external view) is the most common combination for first-time events.
- For an annual update, past data + pre-event hearing of last year's attendees
  works well.

Don't feel obligated to use only one input source. The framework rewards
**triangulation**.
