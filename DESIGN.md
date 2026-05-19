# DESIGN.md — Why this framework exists

> Read once if you want to understand the philosophy. Optional for daily use.

## The problem

Conference planning is high-stakes (months of work, significant budget) and
high-variance (a single bad theme cascades into bad speakers and bad attendance).
Most resources online are either:

- **Generic event planning** (venue, catering, registration) — useful but
  misses the hardest part: deciding *what the conference is about*
- **Post-mortems of single conferences** — interesting but not reusable
- **Speaker-side advice** ("how to land a talk") — wrong angle for organizers

This framework focuses on the **organizer-side hardest part**:

> **Given a target audience, how do you decide the themes that will fill seats
> *and* deliver lasting value, then find speakers to match?**

## Three core insights

### 1. The 3D research frame: Size × Purpose × Job

People often segment by *one* axis (company size, job role, or industry).
Single-axis segmentation produces vague personas. Three axes (size × purpose ×
job) is unwieldy as a single matrix but tractable when **split into two 2D
matrices**:

- **Matrix A** (size × purpose): What companies are trying to do, from IR /
  strategy sources
- **Matrix B** (job × purpose): What engineers care about, from technical
  sources

The two matrices are connected through the **purpose axis**, which is the
shared spine.

See `decisions/0002-3d-research-framework.md`.

### 2. Hard-gate everything, accept "no result"

Speaker and source research will produce false positives unless every candidate
is checked against explicit gates. **It is better to find zero qualified
candidates for a theme than to pad with weak ones.** "No candidate" is signal,
not failure — it means the theme needs refinement, or that no one is yet
talking about it publicly.

See `decisions/0003-matrix-b-research-hardgate-and-process.md`.

### 3. Theme granularity is asymmetric on purpose

A conference has three structural layers:

| Layer | Question | Right granularity |
|---|---|---|
| Strategy / philosophy | Why and what | Abstract, ~3 themes |
| Implementation / operations | How (by layer) | Specialist, ~5-6 themes |
| Organization / people | Who | Hierarchical, ~4 themes |

Forcing uniform granularity across these layers produces unnatural buckets.
The framework asks you to **accept asymmetry**.

See `decisions/0004-session-theme-structuring-methodology.md`.

## Why an "agent companion" instead of a book

A book on conference planning would be:

- Read once, partially absorbed, then forgotten
- Static (no follow-up when you're stuck on a specific phase)
- One-directional (no questions, no critical review)

An agent companion can:

- Be invoked on demand at any phase
- Hold your project state (which phase, what's done, what's open)
- Ask "is this really correct?" — and you can ask the same back
- Call the right skill at the right time without you remembering the file structure

This is why the repo centers on `CLAUDE.md` + `skills/` + `conference-planning.yml`
rather than `BOOK.md`.

## What this framework is NOT

- **A turnkey conference-in-a-box.** You still make every decision. The agent
  guides; you choose.
- **A speaker database.** This repo never lists actual people. Speaker research
  is a skill you execute on your own data.
- **A budget / logistics tool.** It focuses on theme and target work, not on
  venue, catering, registration, or sponsor contracts.
- **A finished product.** v0.1 is MVP. Many skills will improve through
  community feedback (Issues / PRs).

## Trade-offs we accepted

| Trade-off | Why |
|---|---|
| Opinionated defaults (5 sizes, 6 purposes, 7 jobs) | Removes early decision paralysis; you can adapt later |
| Markdown only, no code execution | Maximum portability; any LLM agent can use it |
| Single-language docs (English with Japanese terms in skills) | Reflects the framework's origin; PRs to localize welcome |
| Public repo without case studies | Protects sources; the framework is generic enough without them |

## Open questions (active work)

- How to capture community case studies without leaking confidential data?
- How should the framework scale for conferences <100 attendees? (Currently
  defaults assume 500+)
- Is there a useful integration with structured data formats (JSON Schema for
  templates)?

PRs welcome.
