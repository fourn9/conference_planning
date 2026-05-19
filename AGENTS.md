# AGENTS.md — Prerequisites for Any LLM Agent

> Generic agent-facing instructions. If you are Claude Code, read `CLAUDE.md`
> first (it supersedes this file). This file is for non-Claude agents (Codex,
> Cursor, custom GPT-based agents, etc.).

## What this repository is

A framework that lets an LLM agent guide a human through conference planning.
The agent is the "companion"; the human makes final decisions.

## What an agent needs to do, at minimum

1. Read `README.md` to understand the project's purpose
2. Read `conference-planning.yml` to know the user's current phase
3. Read the relevant `skills/<phase>/skill.md` for what to do next
4. Use `templates/` to format outputs
5. Validate outputs against `failure-patterns.md` and `skills/validation/`

## Repository-level guarantees

- All skills are markdown. No code execution required.
- All templates are markdown with clear schemas.
- All ADRs (`decisions/`) explain *why* a choice was made.
- The user's data is **never** stored in this repo — only the framework lives here.

## Agent capability assumptions

This framework assumes the agent can:

- Read and write local files
- Hold multi-step plans across a session
- Defer to the user for irreversible decisions (e.g., speaker invitations)
- Read documentation on-demand (`methodology/`, `decisions/`)

This framework does **not** assume the agent can:

- Browse the web autonomously (some skills ask the agent to delegate research to
  the user via a copy-paste prompt to claude.ai Deep Research mode)
- Send email or DMs (output is always a draft for the user to review and send)

## Recommended agent workflow

```
User says: "I want to plan a conference."
↓
Agent reads conference-planning.yml
↓
Agent: "You're at Phase X. Next action: Y. I'll call skill Z. OK?"
↓
User: "Go."
↓
Agent reads skills/<phase>/skill.md
↓
Agent executes the steps, producing output in templates/<...> format
↓
Agent validates output (hard gates, failure patterns, critical review × 2)
↓
Agent updates conference-planning.yml and decisions-log.md
↓
Agent: "Phase X done. Next: Phase X+1. Should I continue?"
```

## Required: critical review behavior

When you (the agent) produce any structured artifact:

1. State the artifact
2. Ask yourself "is this really correct?"
3. Identify the strongest 1-2 weaknesses
4. Suggest improvements
5. Ask the user to confirm before claiming completion

This is non-negotiable. See `CLAUDE.md §2.2` for rationale.

## License and contribution

MIT-licensed. See `CONTRIBUTING.md` for how to add skills, improve methodology,
or share case studies.
