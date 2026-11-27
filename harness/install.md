# Install and uninstall

Claude applies the harness to a target project. This file is the procedure Claude follows; it is not executed as code and it does not install anything on its own.

## Preflight

1. Confirm this is a local session in the Desktop Code tab.
2. Record the bundled Code version with `/status`.
3. Check the target folder for an existing `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `.claude/settings.json`, `.claude/agents/`, and `.claude/skills/`.
4. Confirm which profile to install (default: ultra-economical) if the user has not already chosen one.
5. Show the exact file changes planned and ask for approval before writing.

## Apply (after approval)

1. Back up any file the install will change into a timestamped folder outside tracked files, such as `.claude/harness-backup/<timestamp>/`.
2. Write the project's `AGENTS.md` from the chosen profile. Preserve user content: if an `AGENTS.md` already exists and is user-authored, append a clearly-delimited harness section instead of replacing it, or import it from a `CLAUDE.md` with `@AGENTS.md` when that is the compatibility path.
3. Materialize the profile's subagent definitions into `.claude/agents/`.
4. Copy the harness skills into `.claude/skills/`.
5. Do not touch `~/.claude/settings.json`, managed settings, or `claude_desktop_config.json`.

## Idempotency

Running install again produces no net changes. Detect the installed profile marker and report "already installed" rather than duplicating content. Re-install only re-applies a missing or changed file.

## Uninstall

1. Remove the harness section or files the install created.
2. Restore from the backup. Delete only files the install created; preserve user files.
3. Leave the project otherwise unchanged.

## Validation

1. A fresh session loads the profile.
2. The model picker shows the main model.
3. Re-running install reports no changes.
4. Uninstall restores the prior configuration.
