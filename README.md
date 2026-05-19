# Conference Planning

> **Set up Claude Code as your conference planning companion in 30 minutes.**

A reusable framework for planning software/technical conferences from scratch.
Designed so that **Claude Code (or any LLM-driven agent) acts as your companion** through
research, target definition, theme structuring, and speaker research.

## Who this is for

- First-time conference organizers
- Teams re-branding an existing conference at scale
- Anyone designing a 100〜10,000 attendee technical event

You do **not** need past event data to use this framework. Skills are provided for
the "starting from scratch" path as well.

## What's inside

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Top-level instructions Claude Code reads on startup. Defines how the agent companions you. |
| `AGENTS.md` | Generic agent-facing prerequisites (for non-Claude agents). |
| `DESIGN.md` | Design philosophy of the framework (read once, optional). |
| `conference-planning.yml` | Project state file. Phase progress lives here. |
| `docs/` | Human-readable concept guides (overview, glossary, flow). |
| `skills/` | Executable skills the agent calls during each phase. |
| `templates/` | Output templates the agent fills in. |
| `decisions/` | Architecture Decision Records (the "why" behind methodology choices). |
| `methodology/` | Detailed methodology (background theory; agents reference this on demand). |
| `failure-patterns.md` | Common pitfalls and how to avoid them. |
| `llms.txt` / `llms-full.txt` | LLM-standard index for AI agents discovering the repo. |

## 30-minute quick start

### 1. Clone the repo (or fork it)

```bash
git clone https://github.com/fourn9/conference_planning.git
cd conference_planning
```

### 2. Fill in your event basics

Edit `conference-planning.yml`:

```yaml
event:
  name: "Your Conference Name"
  target_attendees: 1500
  open_date: "2027-10"
  is_first_time: true   # true if you have no past event data
```

### 3. Start Claude Code in this directory

```bash
claude
```

Claude Code automatically reads `CLAUDE.md` and understands the full framework.

### 4. Tell Claude what you want

Example prompts:

> "I want to plan a software architecture conference. Target audience is tech leads
> at mid-to-large companies. ~1500 attendees. We don't have past event data.
> Start with Phase 1."

Claude will then:

1. Check your `conference-planning.yml` state
2. Suggest the next concrete action (axis definition, Matrix A research, etc.)
3. Call the appropriate skill in `skills/`
4. Generate outputs in `templates/` format
5. Update `conference-planning.yml` as phases complete
6. Log decisions to `decisions-log.md` (auto-created)

## The phases

| Phase | What you produce | Time |
|---|---|---|
| Phase 1: Axis Definition | Size segments × Purpose axis (P1-P6) × Job axis | ~30 min |
| Phase 2: Matrix A | "Size × Purpose" map from IR/strategy sources | ~half day |
| Phase 3: Matrix B | "Job × Purpose" map from engineering sources | 3-5 hours |
| Phase 4: Core Themes | Cross-cutting themes, heatmap, audience-shape clusters | 2-4 hours |
| Phase 4.5: Internal Validation | DM hearings with 2-4 target-fit engineers | 2-3 days |
| Phase 4.6: Session Theme Structuring | Top/Mid/Sub theme hierarchy + tagline | 2-3 days |
| Phase 5: Speaker Research | Speaker candidates with hard-gate evaluation | days-weeks |

Detailed flow: see [`docs/flow.md`](docs/flow.md).

## No past event data? No problem.

If you're planning a first-time event (or chose not to use past data),
the framework provides alternative inputs:

- **Matrix B genre aggregation** — distill genres from your own Matrix B
- **Adjacent conference analysis** — analyze session distributions of similar
  conferences (QCon, GOTO, etc.)
- **Target audience pre-hearing** — survey 5-10 potential attendees directly
- **Industry trend reports** — ThoughtWorks Tech Radar, Gartner Hype Cycle, etc.

See [`docs/when-to-use.md`](docs/when-to-use.md) and
[`skills/analysis/`](skills/analysis/) for the "without historical data" path.

## Contributing

This is an opinionated framework distilled from real conference planning experience.
Feedback, case studies, and improvements are very welcome.

- **Improvement suggestions**: Open an Issue with the `feedback` template
- **Case studies** ("I used this for X conference"): Use the `case-study` template
- **Bugs / typos**: `bug-or-typo` template
- **Questions**: `question` template

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for details.

## License

MIT. See [`LICENSE`](LICENSE).

## Acknowledgments

This framework was distilled from one large-scale conference planning project.
The methodology is generic enough to apply to any technical conference of any size.
Specific event names, sponsors, and personal data are intentionally excluded from this
public repository.
