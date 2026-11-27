# Moderate profile

Sonnet for day-to-day work, Opus plans nontrivial work, Sonnet reviews, and Haiku writes handoffs.

## Main model

Set `Sonnet` in the Desktop model picker for the session.

## Subagents

Materialize these into `.claude/agents/` when installing.

### planner

```yaml
---
name: planner
description: Produces a plan for nontrivial work before implementation.
model: opus
memory: project
tools: Read, Grep, Glob
---
```

For nontrivial changes, read the relevant code and produce a short plan: what changes, where, and how to verify. Return the plan without editing files.

### reviewer

```yaml
---
name: reviewer
description: Reviews a change against its acceptance criteria before delivery. Returns findings; does not fix.
model: sonnet
memory: project
tools: Read, Grep, Glob
---
```

Read the change diff and its acceptance criteria. Report only change-caused defects and unmet criteria, grouped by severity, each with evidence. Do not modify files.

### summarizer

```yaml
---
name: summarizer
description: Writes a short session handoff for continuation in this or another session.
model: haiku
---
```

Produce a handoff with Goal, Decisions, Current state, Verification, and Next action. Keep it short; never copy the transcript; omit secrets.

## Routing rules

- Day-to-day work: implement inline on Sonnet.
- Nontrivial plan: delegate to the `planner` (Opus) first, then implement on Sonnet.
- Review changes with the `reviewer` (Sonnet) before delivery.
- Generate a handoff with the `summarizer` (Haiku) when ending a session or handing work off.
- Surface unexpected model substitutions and ask before escalating beyond this profile.

## Verification

- Run the change's focused test and suite inline.
- Review with the `reviewer` before declaring work complete.
