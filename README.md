# AgentMesh

**Reliable coordination for heterogeneous AI coding agents.**

AgentMesh aims to become a complete local-first development and coordination platform for AI coding agents, serving individual developers, teams and enterprises. The chosen product direction starts with a CLI and MCP server for Claude Code and Codex, without requiring an AgentMesh account initially.

## Status

**Discovery and planning.** No runnable implementation, supported-client guarantee, benchmark result, or release is available yet.

AgentMesh aims to solve practical engineering problems, develop a professional product, build a Java Backend portfolio, support hands-on learning and prepare for community contributions.

## Problem

Multi-agent development requires more than exchanging messages: agents must coordinate concurrent work, recover after interruptions, preserve context, and provide verifiable evidence of task completion.

## Product direction

- Reliability, software quality, privacy and security, with customization, ease of use and extensibility.
- Durable communication, basic shared memory and recovery after interruptions.
- Configurable agents, autonomy, permissions and workflows, within supported integration boundaries.
- Configurable Git and worktree operations; human-controlled merge and conflict resolution in the desired first version.
- Execution evidence and configurable checks from the start, with more advanced Quality Gates later.

These are owner-chosen product directions, not implemented features or approved technical requirements. The desired initial scope remains subject to validation. Existing subscriptions, authentication and MCP support do not establish that every desired operation is available through official interfaces. Future options include AI APIs, local models and combinations, subject to separate investigation.

See the [product documentation (Portuguese)](docs/product/README.md) for direction records, desired priorities and validation questions. Java and Spring Boot remain technology candidates; architecture and implementation require separate approval. Paid features and a possible SaaS may be evaluated later; no hosted offering is available or committed.

## Documentation

- [Product vision and directions (Portuguese)](docs/product/README.md)
- [Project context (Portuguese)](docs/PROJECT_CONTEXT.md)
- [Roadmap](docs/ROADMAP.md)
- [Competitor research](docs/research/README.md)
- [Requirements](docs/requirements/README.md)
- [Architecture decisions](docs/adr/README.md)
- [Agent collaboration rules](AGENTS.md)
- [Contributing](CONTRIBUTING.md)
- [Project foundation devlog](docs/devlog/2026-12-16-project-foundation.md)
- [Learning: project governance and Git](docs/learning/001-project-governance-and-git.md)

## Contributions

See [the contribution guide](CONTRIBUTING.md) for Discovery scope, forks, review and evidence expectations.

## License

AgentMesh is licensed under the Apache License, Version 2.0 (Apache-2.0). See the [LICENSE](LICENSE) file for details.

Copyright 2026 Iago Koch.

See the [governance decision](docs/PROJECT_CONTEXT.md#gov-001--apache-license-20) for scope and attribution.
