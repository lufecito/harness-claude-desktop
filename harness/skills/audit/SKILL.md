---
name: audit
description: Audit a change for cross-module impact, public-contract breaks, or verification gaps. Returns findings; does not fix.
---

Read the change diff and the surrounding code it touches. Report findings grouped by severity (blocker / advisory), each with concrete evidence.

Report only change-caused defects and unmet acceptance criteria. Do not modify files and do not fix findings; return them to the orchestrator for a decision.
