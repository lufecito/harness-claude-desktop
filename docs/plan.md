# Claude Desktop Harness — MVP plan

**Status:** The Markdown core, profiles, installer, skills, and milestone-3 docs are authored. Desktop feasibility (milestone 0) is not validated: no supported Desktop environment is available here.

Build a public GitHub project that lets a Claude Code agent install a cost-aware workflow from a local session in Claude Desktop's **Code** tab. The harness should preserve useful project context between sessions and spend more only when the task warrants it. It will not require a separately installed Claude CLI, a separate API key, or a harness backend. Local configuration and memory storage do not make model inference offline.

**Distribution:** The public harness source is Markdown only: policy, profiles, agent and skill recipes, and installation instructions. Generated tools and native configuration live in the target workspace, not in the public core. An optional MCP server or credential adapter may require an external runtime; neither ships with or blocks the core. Markdown makes the source portable, not the Desktop app or every optional integration.

## Profiles

| Profile | Main session and implementation | Planning | Review | Handoff summary |
| --- | --- | --- | --- | --- |
| Ultra-economical | Haiku for well-scoped work | Haiku | Sonnet when the change warrants audit | Haiku on demand |
| Moderate | Sonnet for day-to-day work | Opus for nontrivial plans | Sonnet | Haiku |
| Expensive | Opus orchestrates; Sonnet implements by default | Fable for complex plans | Sonnet reviews changes and context | Sonnet |

Start with the cheapest path that meets the task's acceptance criteria. Do not invoke every role on routine work. For the economical profile, trigger a Sonnet audit for changes that cross module boundaries, touch public contracts, or fail verification. Surface unexpected model substitutions and ask before escalating beyond the selected profile. If Fable is unavailable or needs unapproved usage credits, offer the moderate profile rather than silently changing the route.

## Design

- **Instructions:** `AGENTS.md` is the source of workflow policy. Use `CLAUDE.md` to import `@AGENTS.md` when needed for compatibility; preserve a project's existing instructions. Keep both short because they can enter every session's context.
- **Routing:** Use Claude Code subagents with explicit model aliases and bounded tasks. Start by confirming the main model in Desktop's picker. Verify requested versus actual model where Desktop exposes it; per-call overrides and account restrictions can affect routing. If configuration alone cannot enforce a useful budget policy, evaluate a Desktop-compatible plugin mod separately.
- **Context:** A handoff is a short record of the goal, decisions, current state, verification, and next action. Haiku or Sonnet can generate it without copying the entire transcript. Leave native `/compact` and automatic compaction unchanged: the published settings and hooks do not expose a supported way to assign a separate model to that operation.
- **Memory:** Verify that native auto memory is active rather than overriding an explicit opt-out. Use it for stable project facts and keep transient handoffs separate and local. Confirm recall across sessions and worktrees on the same machine. Keep secrets, transcripts, and runtime state out of the public repository.
- **Messaging:** Use Desktop's native messaging between Code sessions for direct handoffs. Limit harness-initiated messages to an explicitly identified session in the same project. Messages are not user authorization. Do not build a custom bus or assume the regular Chat tab participates.
- **Automation and credentials:** [AGENTS.md](../AGENTS.md) requires creating a callable tool on the fifth completed run of a workflow in the same chat. It also defines browser and application MCP triggers and secret handling. See [the automation and credentials plan](automation-policy.md) for boundaries and acceptance checks.

## Install flow

1. The user opens the target folder as a local Code session and gives Claude a short install request referencing a tagged release.
2. Claude checks the bundled Code version, target folder, and existing instructions and settings. It shows the expected file changes and asks for approval before writing.
3. After approval, Claude applies only project-scoped changes. The user opens a fresh local session and confirms the profile and selected main model. Validate that running the installer twice makes no extra changes and that uninstall restores the prior configuration.

Start with inspectable Markdown and generate only the project-local configuration Desktop actually needs. Preserve existing settings, and show any integration as a separate opt-in. Do not elevate permissions, change global settings, or ship a plugin manifest in the Markdown-only core.

## Milestones and release gates

| Milestone | Status | Done when |
| --- | --- | --- |
| 0. Desktop feasibility | Blocked (no supported Desktop environment) | On a supported reference environment, open two local Code sessions and record Desktop and bundled Code versions. Verify instructions load, Haiku can delegate an audit to Sonnet, one session can message the other, and durable memory survives a restart. Run a separate worktree check. |
| 1. Ultra-economical MVP | Authored, not validated | Claude installs the Markdown core into a clean project and a project with existing configuration. Reinstallation is idempotent. Uninstall preserves user files. A fresh session reads a handoff without loading the full transcript. The fifth valid run in one chat creates one callable tool; another chat's runs do not count, and creation does not activate the tool. |
| 2. Moderate and expensive | Authored, not validated | Verify real model selection and handoffs in both profiles. Test unavailable models and ensure the harness does not authorize paid usage. Keep the expensive profile experimental until Fable is tested on an eligible account. |
| 3. Benchmark and public release | Methodology authored; not run | Publish supported environments, prerequisites, known limitations, and reproducible usage results. Release without a percentage-savings claim if the data does not support one. |

Optional MCP and credential adapters are separate follow-up work. Enable them only after their platform and security checks pass; they are not a release gate for the core.

The milestones 1–3 deliverables are written but not yet exercised in a real Desktop session. A formal release tag that claims them done would be premature until milestone 0 runs on a supported environment.

**First benchmark:** Compare unmodified Desktop with the economical profile on the same small fix, test-writing task, and multi-file refactor. Keep starting context, permissions, and available tools comparable. Record actual models, retries, elapsed time, test results, and usage from `/usage` where exposed. Measure consumption per task that passes the same checks, not just token volume per turn. Report subscription quota and API cost separately; a subscription cost estimate is not a bill.

## Reference environment

Anthropic documents a Linux beta for Ubuntu 22.04+ and Debian 12+. This development machine runs CachyOS, which is outside that support range. Use a documented Desktop environment for release validation and list CachyOS as unverified unless tested separately. The standalone CLI does not count as a Desktop smoke test.

## Sources

- [Claude Code Desktop](https://code.claude.com/docs/en/desktop), [native messaging in Desktop](https://code.claude.com/docs/en/desktop#work-across-sessions), and [Linux beta requirements](https://code.claude.com/docs/en/desktop-linux#requirements)
- [Project instructions and memory](https://code.claude.com/docs/en/memory) and [subagents](https://code.claude.com/docs/en/sub-agents#choose-a-model)
- [Model configuration](https://code.claude.com/docs/en/model-config), [compaction hooks](https://code.claude.com/docs/en/hooks#precompact), and [plugin mods](https://code.claude.com/docs/en/plugins/mods/overview)
- [Usage and cost reporting](https://code.claude.com/docs/en/costs)
