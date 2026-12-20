[← Venkatesan’s projects](https://github.com/Venkat-3010#selected-projects)

# Claimgate

**What if an AI coding agent reports success after skipping a test?**

I built Claimgate to give reviewers a way to check that claim. It runs the project’s configured checks, records what ran against a particular Git commit and returns a result that a CI job can enforce.

**Tech stack** · TypeScript, Node.js, Vitest, Zod, GitHub Actions, Model Context Protocol (MCP)

![Claimgate reports PASS on the clean API and FAIL on checkout, where Vitest exited successfully despite a skipped test](../assets/claimgate.png)

*Selected terminal output from two local runs on commit `d0ead1b`. Both examples passed the TypeScript check.*

## The test that never ran

The [checkout example](https://github.com/Venkat-3010/claimgate/blob/main/examples/agent-cheat-checkout/tests/checkout.test.ts) has a test for a half-price promotion. It also checks what happens when a customer enters an unknown code. Someone can add `it.skip` to that test and still get a successful exit from Vitest.

That’s the difference I wanted the reviewer to see. Vitest tells you how the tests it ran performed. The reviewer also needs to know which tests stopped running.

## How I check the claim

1. **Inventory the suite.** The Vitest adapter collects the matching test files and looks for explicit skip markers. When a previous report exists, it can compare the inventories and flag new skips or missing files.
2. **Check configuration.** A separate adapter compares required environment variable names against the runtime configuration. It reports missing names without printing their values.
3. **Record the evidence.** The runner collects the commit, individual findings and timings in a report. The CLI and GitHub Action can use the same policy. The MCP server exposes verification and status to coding tools.

## What happened in the two runs

| Example | Vitest | Claimgate |
| --- | --- | --- |
| Clean API | Passed | Passed all three checks |
| Checkout | Exited with code 0 | Failed on the skipped promotion test and two missing configuration keys |

The difficult part is deciding what a successful check can tell you. Source scanning catches recognizable skip patterns. It can miss a custom helper that silently disables tests. I keep the findings specific so the reviewer can inspect the file and make that decision.

[Source](https://github.com/Venkat-3010/claimgate) · [Vitest adapter](https://github.com/Venkat-3010/claimgate/blob/main/packages/adapters/vitest/src/index.ts) · [CI run](https://github.com/Venkat-3010/claimgate/actions/runs/29780334785)

[Next project · Quick Park](quick-park.md)
