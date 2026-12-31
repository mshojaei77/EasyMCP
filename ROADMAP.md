# MCP Workbench roadmap

Milestones are proposed, not released. Prioritize a verified vertical slice and measurable correctness before expanding scope.

## Milestone 1 — Safe baseline and protocol compatibility

- [ ] Reproduce SDK and provider behavior.
- [ ] Review bundled server configurations.
- [ ] Add local fake servers and tests.
- [ ] Validate configuration and environment.
- [ ] Implement deterministic discovery without model calls.

## Milestone 2 — Tool workbench

- [ ] Add tool listing, schema inspection, direct invocation, validation, timeouts, cancellation and session cleanup.
- [ ] Support tested Streamable HTTP.
- [ ] Retain stdio and compatible legacy SSE.

## Milestone 3 — Governed AI interaction

- [ ] Separate model provider adapter and tool policy.
- [ ] Introduce explicit trust and approval gates, bounded tool loops, redacted event trace and typed errors.

## Milestone 4 — Developer tooling

- [ ] Add replay using mock tool results, protocol compatibility matrix, CLI export and optional local workspace UI.
- [ ] Test interoperability and publish a small stable release.

## Release gate

Document the exact environment and commands, run regression and negative-path checks, publish actual measurements, review dependency/data rights, and keep known limitations explicit. See [evaluation](docs/EVALUATION.md).
