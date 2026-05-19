# Overview

A conceptual orientation to the framework. Read this first if you're new.

## The fundamental question

> **What is your conference *for*, and who is it *for*?**

Every framework decision flows from this. The wrong answer cascades:
wrong themes → wrong speakers → wrong attendees → no return next year.

## The framework in one diagram

```
                   ┌──────────────────────────────┐
                   │  Phase 1: Axis Definition    │
                   │  (size / purpose / job)      │
                   └──────────────┬───────────────┘
                                  ↓
              ┌───────────────────┴───────────────────┐
              ↓                                       ↓
   ┌──────────────────────┐              ┌──────────────────────┐
   │  Phase 2: Matrix A   │              │  Phase 3: Matrix B   │
   │  (size × purpose)    │              │  (job × purpose)     │
   │  IR / strategy view  │              │  engineering view    │
   └──────────┬───────────┘              └──────────┬───────────┘
              └──────────────────┬──────────────────┘
                                 ↓
                  ┌──────────────────────────────┐
                  │  Phase 4: Core Themes        │
                  │  + heatmap + audience-shape  │
                  └──────────────┬───────────────┘
                                 ↓
                  ┌──────────────────────────────┐
                  │  Phase 4.5: Internal         │
                  │  Validation (target hearing) │
                  └──────────────┬───────────────┘
                                 ↓
                  ┌──────────────────────────────┐
                  │  Phase 4.6: Session Theme    │
                  │  Structuring (top→mid→sub)   │
                  │  + tagline                   │
                  └──────────────┬───────────────┘
                                 ↓
                  ┌──────────────────────────────┐
                  │  Phase 5: Speaker Research   │
                  │  (hard-gate evaluation)      │
                  └──────────────────────────────┘
```

## The three structural layers (output of Phase 4.6)

```
        ┌─────────────────────────────────────────────────┐
        │                                                 │
        │      Tagline (one-sentence summary)             │
        │                                                 │
        ├─────────────────────────────────────────────────┤
        │                                                 │
        │  Top theme A      Top theme B    Top theme C    │
        │  (Strategy)       (Implementation) (People)     │
        │                                                 │
        │   Mid-1            Mid-1           Mid-1        │
        │   Mid-2            Mid-2           Mid-2        │
        │     :                :               :          │
        │                                                 │
        │     Sub-themes underneath each Mid              │
        │                                                 │
        └─────────────────────────────────────────────────┘

        Cross-cutting horizontal layer:
        Design philosophy / core principles
```

Top themes are intentionally **non-uniform in granularity**:

- Strategy ≈ 3 mid themes (abstract)
- Implementation ≈ 5-6 mid themes (specialist by layer)
- People ≈ 4 mid themes (hierarchical)

See `decisions/0004-session-theme-structuring-methodology.md` for why.

## Why two matrices instead of one

Single matrices oversimplify. Software architecture conferences (for example)
have two distinct evidence sources:

| Matrix | Source | Question it answers |
|---|---|---|
| **A** (size × purpose) | IR docs, mid-term plans, executive interviews | What are companies of this size investing in? |
| **B** (job × purpose) | Tech blogs, conference talks, engineering podcasts | What do engineers in this job care about? |

The two views can disagree. **Where they disagree, you have a research signal.**
The framework treats this disagreement as evidence to investigate, not noise.

## Why hard gates matter

Without explicit gates, candidate research drifts toward:

- **Big names** (regardless of recent activity)
- **Same-company concentration** (you keep finding the same 3 companies)
- **Topic-keyword matches** (article mentions "microservices" → counted as MS expert)

Hard gates force you to confirm:

1. The person/source actually exists and is identifiable (G1)
2. They have **recent** output (G2 — 2024+ for 2026 events)
3. They have **first-hand** experience (G3-G5)
4. The content **textually matches** the theme (G6-G7)

Result: **fewer candidates, higher quality.** See
`decisions/0003-matrix-b-research-hardgate-and-process.md`.

## How to use this with Claude Code

When you start Claude Code in this directory, it reads `CLAUDE.md` and
becomes your companion. Tell it about your event in plain language:

> "I'm planning a SaaS engineering conference. ~1000 people, mostly backend
> engineers and tech leads at startups and mid-size companies. We haven't run
> this before. Where should I start?"

Claude will:

1. Help you fill in `conference-planning.yml`
2. Suggest the right axes for your domain
3. Call the appropriate skill
4. Validate outputs and warn on failure patterns
5. Keep state so you can come back tomorrow and pick up

## Next steps

- [`getting-started.md`](getting-started.md) — concrete 30-minute walkthrough
- [`flow.md`](flow.md) — detailed phase-by-phase flow
- [`glossary.md`](glossary.md) — terms (Matrix A/B, P1-P6, audience-shape, etc.)
- [`when-to-use.md`](when-to-use.md) — when to use this framework, when to skip
