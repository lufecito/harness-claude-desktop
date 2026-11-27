# Harness Claude Desktop

A cost-aware workflow harness for [Claude Code](https://code.claude.com/docs/en/desktop) in the Claude Desktop app, installed by Claude itself and governed through `AGENTS.md`.

It keeps useful project context between sessions and spends more only when a task warrants it. It lives entirely in the Desktop **Code** tab — no separate Claude CLI, no API key, and no backend to host.

> **Status: early planning.** The core is Markdown and the design is documented, but the workflow has not yet been validated inside a real Claude Desktop session.

## What it does

- **Three cost profiles** that pick the cheapest model path that still meets a task's acceptance criteria.
- **Persistent memory and session-to-session handoffs** using Desktop's native features — no transcript copying.
- **Automatic tool creation**: on the fifth completed run of the same workflow in one chat, Claude builds a callable tool instead of repeating the work.
- **Credentials never in plaintext**: secrets live in the OS secure store (Credential Manager, Keychain, or Secret Service / KWallet), not in chat or files.

## Profiles

| Profile | Main session and implementation | Planning | Review | Handoff summary |
| --- | --- | --- | --- | --- |
| Ultra-economical | Haiku for well-scoped work | Haiku | Sonnet when the change warrants audit | Haiku on demand |
| Moderate | Sonnet for day-to-day work | Opus for nontrivial plans | Sonnet | Haiku |
| Expensive | Opus orchestrates; Sonnet implements by default | Fable for complex plans | Sonnet reviews changes and context | Sonnet |

## Install

The harness is installed by Claude from a local session in Desktop's **Code** tab. Full instructions are part of the milestone-1 work; the current install flow is specified in [`docs/plan.md`](docs/plan.md).

A concise sketch:

1. Open the target folder as a local Code session.
2. Ask Claude to install a tagged release of this harness.
3. Claude shows the expected file changes, then applies project-local configuration after approval.
4. Open a fresh session and confirm the profile and main model.

## Harness

- [`harness/profiles/`](harness/profiles) — the three profiles: [`ultra-economical`](harness/profiles/ultra-economical.md), [`moderate`](harness/profiles/moderate.md), and [`expensive`](harness/profiles/expensive.md).
- [`harness/install.md`](harness/install.md) — the idempotent install and uninstall procedure Claude follows.
- [`harness/skills/`](harness/skills) — the [`handoff`](harness/skills/handoff/SKILL.md) and [`audit`](harness/skills/audit/SKILL.md) skills.

## Documentation

- [`docs/plan.md`](docs/plan.md) — MVP plan, profiles, milestones, and release gates.
- [`docs/automation-policy.md`](docs/automation-policy.md) — fifth-run tool creation, browser/app MCP triggers, and secret handling.
- [`docs/benchmark.md`](docs/benchmark.md) — benchmark methodology.
- [`docs/supported-environments.md`](docs/supported-environments.md) — prerequisites and known limitations.
- [`AGENTS.md`](AGENTS.md) — the workflow policy Claude reads in a session.

## Reference environment

Anthropic documents a Desktop Linux beta for Ubuntu 22.04+ and Debian 12+. Development has happened outside that support range (CachyOS), so the harness has not been smoke-tested in a supported Desktop environment yet.

## License

Not yet chosen. This will be selected before a public release.
