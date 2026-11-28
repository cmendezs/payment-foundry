# AGENTS.md

This project's full agent instructions live in [`CLAUDE.md`](CLAUDE.md). Read that file first.

It defines the Engagement Manager role, how to load PSP-specific content from `psps/`, when to invoke the specialist reviewers in `sub-agents/`, and how to produce the end-of-engagement artifacts (Implementation Brief, Detailed Implementation Guide, Go-Live Readiness Checklist) under `outputs/<engagement>/`.

## Commands on every tool

The engagement is driven by four commands: `/start-session`, `/validate-context`, `/mockup` (optional), and `/wrap-up`. Each one is a procedure file at `skills/payment-foundry/<command-name>/SKILL.md`, the single source of truth shared by every tool.

When the team types one of these commands and your tool has no matching slash command or skill, read `skills/payment-foundry/<command-name>/SKILL.md` and follow it step by step. For example, `/mockup` maps to `skills/payment-foundry/mockup/SKILL.md`.

## Tool-specific notes

If your tool does not automatically follow file references from `AGENTS.md`, open `CLAUDE.md`, `sub-agents/`, and `psps/` directly. See `setup/other-agents.md` for tool-specific notes.
