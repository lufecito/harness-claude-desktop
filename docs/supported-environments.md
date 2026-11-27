# Supported environments

## Prerequisites

- Claude Desktop with the Code tab.
- A supported operating system: macOS, Windows, or the Linux beta (Ubuntu 22.04+ or Debian 12+).
- A paid plan with access to the profile's models.

## Known limitations

- `/compact` and automatic compaction are not configurable to a separate model through supported settings. The harness leaves them unchanged and generates handoffs separately.
- Fable requires an eligible account and may bill usage credits.
- Per-chat counting: a new chat starts the fifth-run counter at zero.
- Local configuration and memory are not offline inference. The harness does not make model inference local.
- CachyOS is unverified: it is outside the Linux beta support range.
