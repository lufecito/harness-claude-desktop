# Ultra-economical profile

Lowest cost with balanced efficiency. Haiku does well-scoped work inline, Sonnet audits only the changes that warrant it, and Haiku writes handoffs.

## Main model

Set `Haiku` in the Desktop model picker for the session.

## Subagents

Materialize these into `.claude/agents/` when installing.

### reviewer

```yaml
---
name: reviewer
description: Audits a change for cross-module impact, public-contract breaks, or verification gaps. Returns findings; does not fix.
model: sonnet
memory: project
tools: Read, Grep, Glob
---
```

Read the change diff and the surrounding code it touches. Report only change-caused defects and unmet acceptance criteria, grouped by severity, each with evidence. Do not modify files.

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

- Well-scoped, contained work: implement inline on Haiku.
- Delegate to the `reviewer` (Sonnet) only when a change crosses module boundaries, touches a public contract, or fails its own verification. Do not audit routine single-file fixes.
- Generate a handoff with the `summarizer` when ending a session or handing work to another session.
- Surface unexpected model substitutions and ask before escalating beyond this profile.

## Verification

- Run the change's focused test and suite inline.
- The Sonnet audit is additional outside view, never a replacement for those checks.
