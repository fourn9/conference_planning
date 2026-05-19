# Glossary

Terms you'll see in skills, decisions, and methodology.

## Core terms

**Matrix A**
The 2D matrix of *company size × purpose*. Sources are IR docs, mid-term
plans, executive interviews. Answers "what are companies of this size
investing in?"

**Matrix B**
The 2D matrix of *job × purpose*. Sources are tech blogs, conference talks,
podcasts. Answers "what do engineers in this job care about?"

**Purpose axis (P1-P6)**
Six default purposes a company is pursuing for any given product:

- P1: New product launch (0→1, MVP, PMF exploration)
- P2: Scaling an existing product (1→N, scalability)
- P3: Multi-service integration (M&A, internal consolidation, platforming)
- P4: Modernization (legacy modernization, the 7Rs)
- P5: AI add-on (adding AI to existing products, architecture preserved)
- P6: AI-native (rebuilding with AI as the core, or starting AI-first)

**Activity level (◎○△×)**
Marks used in Matrix A to indicate how active a size segment is in each purpose:
- ◎ Main battlefield (explicit investment, executive commitment)
- ○ Sub-battlefield (in-progress at some BUs or in recent press)
- △ Limited (early exploration)
- × Not applicable (rare given business profile)

## Structural concepts

**Audience-shape clustering**
Phase 4-c. Group topics not by topic similarity but by *who would show up*
(which size × job combination has the same temperature for that topic).

**Cross-cutting theme**
A topic that appears across multiple cells in Matrix B (multiple jobs × multiple
purposes). These become candidate session themes.

**Top / Mid / Sub theme**
The three-level theme hierarchy produced in Phase 4.6.
- Top: 3-5 high-level themes (strategy, implementation, people, other)
- Mid: 2-6 themes per top (granularity varies on purpose — see DESIGN.md)
- Sub: 3-5 "discussion points" per mid

**Tagline**
A one-sentence summary of the conference, finalized in Phase 4.6. Anchors
all subsequent communication.

## Validation concepts

**Hard gates (G1-G7)**
The seven gates every research candidate must pass before adoption. See
`skills/validation/hardgate-evaluation/skill.md`.

**Critical review loop**
"Is this really correct?" applied at least twice to every structured artifact.
Catches AI bias, uniform-granularity errors, same-company concentration.

**Adjacent conference analysis**
A "no past data" alternative input: collect session lists from 2-4 conferences
in your domain or adjacent, categorize by genre, use as a distribution proxy.

**Matrix B genre aggregation**
Another "no past data" alternative: aggregate the "things to explore" entries
across all Matrix B cells, grouped by genre.

## Process concepts

**ADR (Architecture Decision Record)**
A markdown file documenting *why* a methodology choice was made. Located in
`decisions/`.

**Decisions log**
A timeline of small decisions and discoveries. Located in `decisions-log.md`
(auto-created in your working directory). Promotes to ADR when patterns
emerge.

**Phase Z**
A reusability checklist for adapting this framework to a *new* conference.
See `methodology/conference-planning-framework.md`.

## Sponsor / speaker concepts

**Sponsor likelihood check**
A pre-acceptance filter for special-talk speaker candidates: does the
candidate's company post jobs on your sponsor judgement source? If yes,
they're better as a sponsor session, not a special talk.

**Same-company concentration**
Failure pattern #13. When candidate research keeps returning the same 2-3
companies, you've found a bias, not the truth.

**Pre-existing platform conflict**
A filter against accepting speakers from companies that directly compete with
the conference host's primary business.

## Specialized roles (defaults in Phase 3)

- **BE / FS**: Backend engineer / Full-stack engineer
- **TL**: Tech lead
- **EM**: Engineering manager
- **VPoE**: VP of Engineering
- **SRE**: Site reliability engineer
- **Infra**: Infrastructure engineer
- **Security**: Security engineer
- **Data**: Data engineer / data platform engineer
- **CTO**: Chief Technology Officer (typically excluded from Matrix B, kept
  for Matrix A and persona work — see `decisions/0002`)

## Terms you might encounter from the source domain

The framework was distilled from a software architecture conference project,
so you'll occasionally see references to:

- Modular monolith vs. microservices
- Adaptive function / fitness function
- Inverse Conway maneuver
- Team Topologies
- Domain-Driven Design (DDD)
- Data Mesh

These are illustrative. The framework itself is domain-agnostic.
