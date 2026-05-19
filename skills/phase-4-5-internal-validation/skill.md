---
name: internal-validation
phase: 4.5
prerequisites: [phase-3-matrix-b, phase-4-core-themes]
estimated_time: 2-3 days (calendar)
---

# Skill: Phase 4.5 — Internal Validation

## Purpose

Test the Matrix B and core-theme hypotheses against real engineers in your
target audience. Catch hypotheses that are externally-derived but don't match
internal experience.

## When to call this skill

- Phase 3 and Phase 4 are `completed`
- `conference-planning.yml` shows `phase_4_5_internal_validation: pending`
- The user has access to 2-4 engineers who match the target audience

## Steps (for the agent)

### Step 4.5.1: Selector criteria

Help the user select 2-4 internal engineers (or external target-fit engineers
if internal isn't available):

- Match the target audience size segment and job category
- Diverse jobs (BE/FS, SRE, data, etc.) for breadth
- Willing to engage with a structured DM

### Step 4.5.2: First-round DM template

The agent generates a DM for the user to send. Template:

```
[Engineer name],

Hi — I'm working on a [conference name] for [target date]. The goal is
[one-line conference goal].

I'm in the planning phase and trying to validate hypotheses about what
engineers in [job role] actually care about. I'd love to hear your take.

About the conference:
[2-3 lines]

Hypotheses I'd love to test (built from public sources, so may be wrong):
[3-5 excerpted "things to explore" from Matrix B for their job × likely
purpose]

Three quick questions:

1. Among the purposes P1-P6 below, which is closest to your current product
phase? (Multiple OK; "none of these" is fine.)
[Insert P1-P6 from your axes.md]

2. What are the actual issues you're hitting and the background context?

3. Among the hypotheses above, which feel right and which feel off? Are
there other issues that would actually be at the top of your list?

No need to write a lot — even one paragraph helps a lot.

Thanks!
```

### Step 4.5.3: Receive responses

For each response:

1. Extract their stated purpose (P1-P6 self-locate)
2. Their stated issues + background
3. Confirm / contradict each hypothesis you sent
4. Any new "what they actually care about" that wasn't in your hypotheses

### Step 4.5.4: Pattern map

For each response, ask: does the engineer's mental model match a known
pattern (Data Mesh, Modular Monolith, Conway's Law, etc.)?

The engineer often won't say the pattern name. **Match by structure**, not by
name. If you see a structural match, send a second-round DM to confirm.

### Step 4.5.5: Second-round DM template (pattern confirmation)

```
[Engineer name],

Thank you for the detailed thoughts!

Reading your description, I noticed it overlaps structurally with [pattern name]:
- Your point about [X] maps to [pattern's principle 1]
- Your concern with [Y] maps to [pattern's principle 2]

I'd love to confirm: is [pattern name] in your team's discussion as a candidate
direction? Or is the team thinking in a different way (e.g., maintaining
centralization, or another architecture entirely)?

This helps me decide whether to feature [pattern] as a standalone track or
include it within [adjacent topic].

Thanks for the patience!
```

### Step 4.5.6: Integrate into Matrix B v2

For each respondent:

1. Confirm or adjust hypothesis 4-section per cell
2. Add missing angles they raised
3. Note them as "verified by internal engineer X (with consent)"

Update `templates/matrix-b.md` to v2.

### Step 4.5.7: Update state

```yaml
phases:
  phase_4_5_internal_validation:
    status: completed
    notes: "Validated against [count] engineers. Added [X] missing angles. [Y] hypotheses corrected."
```

Log to `decisions-log.md`.

## Templates used

- DM templates above
- `templates/matrix-b.md` (for v2 updates)

## Validation

- [ ] 2-4 respondents (not just 1)
- [ ] Job diversity (BE/FS, SRE, data, etc.)
- [ ] Each respondent had a chance to add new angles
- [ ] Pattern-matching done structurally, not by name
- [ ] Second-round confirmation sent where applicable

## Related

- Methodology: `methodology/conference-planning-framework.md` (Phase 4.5)
- Next skill: `skills/phase-4-6-session-theme-structuring/`

## Failure patterns to watch

- Validating with only 1 engineer (single-person bias)
- Asking too abstract a question (#10) — engineers struggle to respond to
  "P1-P6 alone"; the template above includes hypotheses for context
- Skipping the second-round DM when patterns emerge (loses precision)
