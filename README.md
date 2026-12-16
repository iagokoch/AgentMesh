# AgentMesh

**Reliable coordination for heterogeneous AI coding agents.**

AgentMesh is a proposed local-first, provider-independent coordination platform for AI coding agents, initially targeting Claude Code and Codex through the Model Context Protocol (MCP).

## Status

**Discovery and planning.** No runnable implementation, supported-client guarantee, benchmark result, or release is available yet.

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

## License

Pending owner approval. No open-source license has been granted yet.
