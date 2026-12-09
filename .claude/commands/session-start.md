---
description: Onboard to the codebase at the start of a session — restore context, summarize current state, propose next step.
argument-hint: "[optional focus area]"
allowed-tools: Bash(git log:*), Bash(git status:*), Bash(git diff:*), Read, Glob, Grep
---

Restore working context and orient before any coding.

## Current state

- Recent commits: !`git log --oneline -10`
- Working tree: !`git status --short`

## Human curated decision log

`CLAUDE.md` normally imports `AI_CONTEXT.md`, so it's usually in your context already. Don't attach it again.

## Your task

1. Confirm the decision log is loaded: find the most recent session block in the imported `AI_CONTEXT.md` (current state, decisions, open questions, next steps) and name its date in your report. If it isn't in your context, find the level 2 headings (`^## `) with Grep (line numbers on), pick the one with the latest date, and read from that line with Read and a line limit. Say that you had to. Native auto memory has already surfaced learned patterns. Don't derive them again.
2. If a focus area was given ($ARGUMENTS), skim the relevant files and ADRs under `docs/adr/`.
3. Report back, briefly:
   - **Decision log**: the date of its newest block, or that you had to read it
   - **Last completed**, **In progress**, **Next planned**
   - Any blockers or open questions from the log
   - The single next action you'd take. Ask the user to confirm or redirect.

Keep it tight. Do not start editing until the user confirms direction.

For the full onboarding procedure and rationale, see @templates/AI_SESSION_START.md.
