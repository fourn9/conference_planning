# Decisions

Architecture Decision Records (ADRs) explaining *why* the framework makes
specific methodology choices.

## When to consult ADRs

- You disagree with a framework default and want to know if alternatives were
  considered
- You're adapting the framework for a new domain and want to know if your
  change conflicts with existing reasoning
- Claude / your LLM agent references an ADR — read it to understand the
  trade-off

## ADR index

- [0001 — Research source evaluation and size-phase cross-cut](0001-research-source-evaluation.md) — 2026-05
- [0002 — 3D Research Framework (size × purpose × job)](0002-3d-research-framework.md) — 2026-05
- [0003 — Matrix B research hardgate and process discipline](0003-matrix-b-research-hardgate.md) — 2026-05
- [0004 — Session theme structuring methodology](0004-session-theme-structuring.md) — 2026-05

## Creating a new ADR

Use `template.md` as a starting point. Open a PR — discuss in Issues first
if you're unsure whether it warrants an ADR vs. a smaller methodology update.

## Numbering

Sequential. New ADRs get the next number. Numbers are never reused even if an
ADR is superseded.

## Lifecycle states

- **Proposed**: Draft, under discussion
- **Accepted**: Adopted by the framework (current default behavior)
- **Superseded**: Replaced by a later ADR (cross-reference both)
- **Deprecated**: No longer recommended but kept for reference
