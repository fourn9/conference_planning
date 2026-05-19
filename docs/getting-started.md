# Getting Started

A 30-minute walkthrough to go from cloning the repo to Phase 1 done.

## Prerequisites

- Claude Code installed (or any LLM agent that reads `CLAUDE.md` and follows
  markdown skills)
- A vague idea of your event (target audience, rough size, domain)
- 30 minutes

## Step 1: Clone and explore (5 min)

```bash
git clone https://github.com/fourn9/conference_planning.git
cd conference_planning
ls
```

You should see:

```
CLAUDE.md  AGENTS.md  DESIGN.md  README.md  LICENSE  CONTRIBUTING.md
conference-planning.yml
docs/  skills/  templates/  decisions/  methodology/  .github/
llms.txt  llms-full.txt  failure-patterns.md
```

## Step 2: Fill in `conference-planning.yml` (5 min)

Open `conference-planning.yml` and replace the placeholders:

```yaml
event:
  name: "MyTech Conference 2027"      # Your event name
  target_attendees: 1500              # Roughly how many attendees
  open_date: "2027-10"                # YYYY-MM
  is_first_time: true                 # true if no past edition
```

Leave the `phases:` section as-is (all pending). Claude will update it.

For `adaptation:`, leave defaults unless you know you'll skip a phase:

```yaml
adaptation:
  use_matrix_a: true
  use_matrix_b: true
  use_internal_validation: true
  use_historical_data: false   # Important if you have no past data!
```

## Step 3: Start Claude Code (1 min)

```bash
claude
```

Claude reads `CLAUDE.md` automatically and becomes your companion.

## Step 4: Tell Claude about your event (3 min)

Example opening message:

> "I want to plan a SaaS engineering conference. Target: backend and full-stack
> engineers and tech leads at mid-size companies (50-500 engineers).
> ~1500 attendees. We haven't run this before. Let's start at Phase 1."

Claude will:

1. Read `conference-planning.yml`
2. Confirm your goals and adapt the defaults if needed
3. Suggest Phase 1: Axis Definition

## Step 5: Walk through Phase 1 with Claude (15 min)

Claude will open `skills/phase-1-axis-definition/skill.md` and guide you
through:

- **Size axis**: confirm or adapt the 5 default segments
- **Purpose axis**: confirm or adapt the 6 default purposes (P1-P6)
- **Job axis**: confirm or adapt the 7 default jobs

The output is a short markdown file you save to your own working directory
(NOT into this repo — your event data stays yours).

Example output snippet:

```markdown
# MyTech Conference 2027 — Axis Definition

## Size segments (5)
- Enterprise SaaS (1000+ employees)
- Growth-stage SaaS (200-1000)
- Series B-C (50-200)
- Seed-Series A (10-50)
- Pre-PMF (<10)

## Purpose axis (P1-P6, adapted)
- P1: New product launch
- P2: Scaling an existing product
- P3: Multi-product integration
- P4: Legacy modernization
- P5: Adding AI features
- P6: AI-native rebuild

## Job axis (7)
- BE / Full-stack engineer
- Tech lead
- EM
- SRE
- Infra
- Security
- Data
```

## Step 6: Claude updates state (1 min)

Claude will update `conference-planning.yml`:

```yaml
phases:
  phase_1_axis_definition:
    status: completed
    notes: "5 size segments, 6 purposes, 7 jobs confirmed. Customizations: ..."
```

And append to `decisions-log.md` (auto-created):

```markdown
## 2027-04-01
- Phase 1 done. Size axis adapted for SaaS context (5 segments).
  Purpose axis kept default. Job axis kept default.
```

## You're now ready for Phase 2

Claude will offer: "Phase 1 done. Should we move on to Phase 2 (Matrix A)?"

Phase 2 is ~half a day of work (mostly delegated to a deep research model like
claude.ai). Claude will generate the research prompt for you.

## Common next questions

### "What if I disagree with Claude's suggestion?"
Push back. Claude is opinionated but not dogmatic. Reference the relevant
ADR in `decisions/` to see the alternatives that were considered.

### "What if I'm stuck and don't know what's right?"
Ask Claude: "What are the trade-offs here?" Claude will surface the
decisions/ ADR and the documented alternatives.

### "Where does the output of my work live?"
Outside this repo. The repo provides skills and templates. Your event data
(matrices, theme lists, speaker shortlists) belongs in your own working
directory or private repo.

### "Can I skip phases?"
Yes, for small events (<200 attendees) or low-stakes internal conferences.
See [`when-to-use.md`](when-to-use.md).

### "Can I use this for non-engineering conferences?"
The default axes are engineering-flavored, but the structure (size × purpose
× job, hard-gates, theme structuring) generalizes. Adapt the axes in Phase 1.

## Next reads

- [`flow.md`](flow.md) — the full phase-by-phase flow
- [`glossary.md`](glossary.md) — terms you'll see in skills
- [`../failure-patterns.md`](../failure-patterns.md) — pitfalls to avoid
