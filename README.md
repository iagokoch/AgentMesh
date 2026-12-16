# AgentMesh

**Reliable coordination for heterogeneous AI coding agents.**

AgentMesh is a proposed local-first, provider-independent coordination platform for AI coding agents, initially targeting Claude Code and Codex through the Model Context Protocol (MCP).

## Status

**Discovery and planning.** No runnable implementation, supported-client guarantee, benchmark result, or release is available yet.

AgentMesh aims to solve practical engineering problems, develop a professional product, build a Java Backend portfolio, support hands-on learning and prepare for community contributions.

## Problem

Multi-agent development requires more than exchanging messages: agents must coordinate concurrent work, recover after interruptions, preserve context, and provide verifiable evidence of task completion.

## Proposed direction

- Durable messaging and task coordination.
- Explicit delivery semantics and recovery after interruptions.
- Git workspace isolation and conflict prevention.
- Independent verification, auditability, and human approval boundaries.
- Local-first operation using supported client interfaces, without requiring additional model API usage for the initial workflow where feasible.

These are candidate capabilities, not implemented features. Java and Spring Boot are the leading technology candidates; the final architecture depends on research and approved requirements.

## Documentation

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
