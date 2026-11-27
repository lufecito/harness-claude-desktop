# Turn repeated work into safe automation

**Status:** Planning only. No tool, MCP server, or credential adapter has been implemented or enabled.

## Create a tool on the fifth run in one chat

Count independent, completed runs of the same manual workflow within one Claude Desktop Code chat. Match runs by intent, steps, and input/output **shape**, not by the values or exact wording. Retries, subtasks, and duplicate reports do not count. A new chat starts at zero even in the same project; a handoff or message from another chat does not import its count. Resuming the same chat should keep its count, subject to validating a chat-local checkpoint in Desktop.

Keep only a normalized workflow label, anonymous run identifiers, count, and tool-creation status. If a checkpoint is needed, scope it to that chat and keep it outside tracked files and shared project memory. Do not store conversations, URLs, browser activity, or user data. If persistence is disabled, do not silently create a ledger.

On the **fifth** qualifying run, create the smallest callable implementation for that workflow in the target workspace, with explicit inputs and outputs and a local verification case. A proposal or a `SKILL.md` that only describes the workflow does not satisfy this rule. The generated implementation can use existing capabilities and may be non-Markdown; it is not part of the public Markdown-only core.

Create the tool once for that workflow and chat. Verification can use synthetic inputs without connecting accounts or taking external actions. If permissions or a missing dependency block creation or verification, report the blocked step without claiming success. Creating the artifact does not approve installation, activation, account access, or external writes.

## Choose the smallest integration

| Signal | Default | When an MCP is warranted |
| --- | --- | --- |
| Repeated work in a browser | Use Desktop's Browser pane and a clean profile | On the fifth run of the same workflow in one chat, use DevTools MCP as a dependency only for an identified gap, such as inspecting a performance trace. Prefer a trusted existing integration over writing another server. |
| A task needs an authenticated app or API | Use the provider's official connector and let the user authorize it directly, preferably via OAuth | Propose a local MCP only when there is no suitable connector or it lacks the necessary operation. This is a capability gap, so it does not need to wait for five occurrences. |

For DevTools, verify the user's browser and operating system are supported. Chrome DevTools MCP officially supports Google Chrome and Chrome for Testing; do not assume support for other browsers. Start with a dedicated test profile, approved origins, and the smallest tool set. Do not attach to personal sessions or expose cookies, storage, or raw request headers. Disable optional telemetry where supported. For an application MCP, start with scoped, read-only operations and require separate approval for external writes. Enforce restrictions at the integration or host boundary; if a candidate cannot enforce the needed limits, leave it disabled.

## Keep credentials outside Claude's context

Prefer OAuth or native provider sign-in. If an API key is required, the user enters it directly in an OS-backed store or a local secure prompt owned by an approved credential adapter, never inside Claude. Reuse a native store instead of designing a new vault:

| Platform | Candidate store |
| --- | --- |
| Windows | Credential Manager |
| macOS | Keychain |
| Linux | An available Secret Service provider or KWallet |

Configuration contains only an opaque credential reference. The approved integration resolves it internally and uses it only for its configured service. It must not expose a secret-reading tool or pass the value through tool results, command-line arguments, logs, or transcripts. If the store is missing or locked, ask the user to set it up or unlock it; do not fall back to `.env`, JSON, Markdown, or chat.

If the user shares a secret anyway, do not quote, copy, or use it. Recommend revocation or rotation. Markdown instructs the agent how to respond; it cannot prevent someone from sending a secret to Desktop or remove it from an existing transcript.

## Acceptance checks

- Three runs in chat A and two in chat B do not trigger creation. Two more runs in chat A create one callable tool there; retries and the sixth run do not create copies. Nothing is installed or enabled without approval.
- Browser workflows covered by native tools add no MCP. An uncovered workflow uses a supported, isolated browser integration only for a specific capability and origin scope.
- Test credential handling with a synthetic secret: the adapter can authenticate, but the secret is absent from configuration, chat, tool results, logs, and the ledger. Missing or locked stores prevent authenticated execution.
- A fresh install of the Markdown-only core still works with no Node runtime, DevTools MCP, or vault adapter installed by the harness.

## References

- [Desktop: Browser pane](https://code.claude.com/docs/en/desktop#browse-external-sites), [Desktop: connectors](https://code.claude.com/docs/en/desktop#connect-external-tools), and [Claude Code: MCP authentication](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers)
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [Windows credential APIs](https://learn.microsoft.com/en-us/windows/win32/api/wincred/), [Apple Keychain Services](https://developer.apple.com/documentation/security/keychain-services), [Secret Service](https://specifications.freedesktop.org/secret-service/latest/), and [KWallet](https://docs.kde.org/stable_kf6/en/kwalletmanager/kwalletmanager/introduction.html)
