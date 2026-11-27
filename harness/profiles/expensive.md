# Expensive profile

Opus orchestrates and delegates implementation to Sonnet by default, Fable plans complex work, and Sonnet reviews changes, context, and handoffs.

## Main model

Set `Opus` in the Desktop model picker for the session.

## Subagents

Materialize these into `.claude/agents/` when installing.

### planner

```yaml
---
name: planner
description: Plans complex or long-running work before implementation.
model: fable
memory: project
tools: Read, Grep, Glob
---
```

For complex work, read the relevant code and produce a plan: what changes, where, how to verify, and how to split the work. Return the plan without editing files.

### implementer

```yaml
---
name: implementer
description: Implements a well-scoped change assigned by the orchestrator.
model: sonnet
memory: project
---
```

Implement the assigned change within its stated scope, with its tests and documentation. Report what was changed and what verification ran.

### reviewer

```yaml
---
name: reviewer
description: Reviews changes and context before delivery. Returns findings; does not fix.
model: sonnet
memory: project
tools: Read, Grep, Glob
---
```

Read the change diff, its acceptance criteria, and the surrounding context. Report change-caused defects and unmet criteria, grouped by severity, each with evidence. Do not modify files.

### summarizer

```yaml
---
name: summarizer
description: Writes a short session handoff for continuation in this or another session.
model: sonnet
---
```

Produce a handoff with Goal, Decisions, Current state, Verification, and Next action. Keep it short; never copy the transcript; omit secrets.

## Routing rules

- The main session (Opus) orchestrates: decompose the task and delegate implementation to the `implementer` (Sonnet) by default.
- Complex or long-running plans: delegate to the `planner` (Fable) first.
- Review changes and context with the `reviewer` (Sonnet) before delivery.
- Generate a handoff with the `summarizer` (Sonnet) when ending a session or handing work off.
- Surface unexpected model substitutions and ask before escalating further.

## Caveat

Fable requires an eligible account and may bill usage credits. If Fable is unavailable or needs unapproved credits, fall back to the moderate profile and tell the user; do not silently change the route.

## Verification

- Run the change's focused test and suite inline.
- Review with the `reviewer` before declaring work complete.
