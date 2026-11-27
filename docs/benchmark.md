# Benchmark methodology

Compare unmodified Desktop against each profile on the same three tasks, keeping starting context, permission mode, and available tools comparable.

## Tasks

1. A small contained fix.
2. A test-writing task.
3. A multi-file refactor.

## Measurements

Record per task: the actual models used, retries, elapsed time, test result, and usage from `/usage` where exposed.

## Rules

- Count a task only when it passes the same checks in both conditions. Measure consumption per task that passes the same checks, not token volume per turn.
- Report subscription quota and API cost separately. A subscription cost estimate is not a bill.
- Do not publish a percentage-savings claim unless the collected data supports one.

## Reproduction

Document the harness version, Desktop and bundled Code version, operating system, account or plan, the profile under test, and the exact prompts, so a result is reproducible.
