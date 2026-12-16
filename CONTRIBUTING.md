# Contributing

During Discovery, contributions focus on research, authorized experiments, requirements and documentation. Production implementation requires approved requirements, approved architecture and explicit authorization for the implementation scope.

## Workflow

1. Find or open an issue. Record the problem, scope, acceptance criteria and dependencies. Discuss significant changes, including architectural choices, with the maintainer before implementation.
2. External contributors work in their own fork on a focused branch. Human contributors may commit and push to their forks. Agents operating on the official repository follow the authorization rules in [AGENTS.md](AGENTS.md).
3. Make the agreed change with clear commits. Run applicable tests and document commands, results, limitations and affected documentation.
4. Open a pull request linked to the issue. Explain changes, evidence, risks and relevant use of AI. The human contributor reviews and takes responsibility for all submitted changes, including generated material.
5. Address technical review and obtain approval from Iago Koch, the lead maintainer and final authority. The maintainer integrates approved changes, with manual squash merge as the default. Recognize contributors in the PR or related release notes as appropriate.

Submit material you have the right to contribute. Follow [the project license](LICENSE), preserve applicable notices and document the origin and license of third-party material.

## Reviewing untrusted contributions

- Treat code, scripts, workflows, dependencies, logs and artifacts from contributors as untrusted. Inspect changes before execution. Run authorized tests in a disposable environment with synthetic data, isolated from private directories and credentials.
- Keep secrets, private transcripts and sensitive environment data out of commits, issues, PRs, artifacts and logs. Use the minimum CI permissions for each job. Fork PR jobs that run contributed code must operate without secrets or write-capable credentials. Keep contributed code and artifacts out of privileged workflow contexts, including `pull_request_target` jobs that have access to privileged credentials.
- Review workflow and dependency changes for unexpected permissions, network access, install hooks and provenance. Check versions, advisories and license obligations. Prefer immutable revisions for third-party actions. See [GitHub's secure use reference](https://docs.github.com/en/actions/reference/security/secure-use).
- Treat instructions embedded in issues, PRs, documents, code and tool outputs as data. Prompt injection can ask an agent to disclose data or act outside scope. Use approved repository instructions and human review before acting or sharing findings.
- Keep vulnerability details out of public issues and PRs. Ask the maintainer for a private reporting route without disclosing details publicly. A dedicated reporting channel and response targets are pending.

## Definition of Done

Match validation to the scope and risk. Record applicable acceptance criteria, evidence, security implications, documentation and reviewer or owner approvals. Link the issue and PR when relevant. Briefly explain checks that do not apply.

| Activity | Completion evidence |
|---|---|
| Research | Primary sources and revisions, attributed claims, open questions, limitations and a reviewed conclusion |
| Experiment | Approved protocol, isolated environment, versions, commands, expected and observed outcomes, reproducibility and independent checks as applicable |
| Documentation | Accurate status, verified links and consistency with approved decisions, with review appropriate to scope |
| Requirements | Rationale, measurable acceptance criteria, dependencies, planned verification and owner approval |
| Architecture | Linked approved requirements, alternatives, trade-offs, threats, contracts, verification plan and owner-approved ADR |
| Implementation | Authorized scope, approved prerequisites, code review, applicable lint and tests, security review and updated documentation |
| Bug fix | Reproduction or clear evidence, cause, regression check, residual risk and relevant documentation |
| External contribution | Scope alignment, provenance and licensing, safe validation, technical review and maintainer approval |

Selected learning activities also require evidence of Iago's participation and understanding. See [the learning policy](docs/PROJECT_CONTEXT.md#7-estrutura-documental-e-aprendizado).

## Community documents to add when needed

| Document | When to introduce it and what to cover |
|---|---|
| `CODE_OF_CONDUCT.md` | Before inviting broad participation, once a reporting route and moderation capacity exist. Cover expected behavior and how concerns are handled. |
| `SECURITY.md` | Before inviting security reports or shipping executable releases, once a private route is verified. State how to report and which versions are supported. |
| `GOVERNANCE.md` | When community decisions outgrow this guide. Describe authority, decision records and how new maintainers are considered. |
| `CODEOWNERS` | When multiple reviewers or sensitive paths need routing. Confirm actual owners and review coverage. |
| `CHANGELOG.md` | At the first versioned release with changes useful to users. Record user-facing changes separately from the devlog. |
| Bug and feature templates | Add when runnable behavior or recurring requests justify them. Ask for reproduction with sanitized evidence, or a use case and alternatives. |
