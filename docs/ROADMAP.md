# Roadmap

Updated: 2026-12-23. Dates and release scope not yet committed.

| Phase | Status | Exit criteria |
|---|---|---|
| 0. Discovery | In progress | Competitor matrix, reproducible experiments, prioritized problems and owner approval |
| 1. Requirements & design | Not started | Approved scope, acceptance criteria, threat model, ADRs and interface contracts |
| 2. Communication core | Not started | Approved durable message and identity semantics implemented and tested |
| 3. Reliability & orchestration | Proposed | Recovery, idempotency, task lifecycle and concurrency validated |
| 4. Git & verification | Proposed | Isolation and completion evidence validated |
| 5. Security & observability | Proposed | Authorization, auditing and metrics validated; baseline security applies from the start |
| 6. Mission Control & expansion | Proposed | Dashboard, additional clients and A2A considered against requirements |

## Discovery backlog

Technical onboarding (Task 0.0) and publication of the [Discovery backlog](https://github.com/iagokoch/AgentMesh/milestone/1) (Task 0.1.1) are complete. Discovery remains in progress.

| Issue | Deliverable |
|---|---|
| [#2](https://github.com/iagokoch/AgentMesh/issues/2) | Align project governance documentation |
| [#3](https://github.com/iagokoch/AgentMesh/issues/3) | Formalize Apache 2.0 licensing |
| [#4](https://github.com/iagokoch/AgentMesh/issues/4) | Establish open source contribution guidelines |
| [#5](https://github.com/iagokoch/AgentMesh/issues/5) | Build competitor research matrix |
| [#6](https://github.com/iagokoch/AgentMesh/issues/6) | Define reproducible experiment protocol |
| [#7](https://github.com/iagokoch/AgentMesh/issues/7) | Prepare isolated research environment |
| [#8](https://github.com/iagokoch/AgentMesh/issues/8) | Validate cross-agent communication |
| [#9](https://github.com/iagokoch/AgentMesh/issues/9) | Validate idle-session message delivery |
| [#10](https://github.com/iagokoch/AgentMesh/issues/10) | Prioritize competitive opportunities |
| [#11](https://github.com/iagokoch/AgentMesh/issues/11) | Review and approve Discovery findings |

The issues track dependencies and approvals. Licensing and contribution guidance prepare the project for external participation. Internal disposable experiments require an approved protocol and explicit authorization. No benchmark targets are approved yet.

### Observed status and dependencies

The GitHub REST inspection on 2026-12-21 confirmed that [PR #12](https://github.com/iagokoch/AgentMesh/pull/12) was merged, #2–#4 are closed, and #5–#11 remain open. On 2026-12-22, [PR #13](https://github.com/iagokoch/AgentMesh/pull/13) was confirmed merged at `3bd44c4`, and #5 was confirmed open. The [historical D02 review](research/d02-review.md) remains unchanged. Iago authorized the separate documentary/static completion plan on 2026-12-22 and accepted the [documentary D02 delivery and its recorded licensing limits](research/d02/README.md) on 2026-12-23. The documents are being prepared for pull request review. Issue #5 remains open, and D03 remains the next step.

Preserve `#5 → #6 → #7 → #8 → #9`. Issue #10 depends on #5/#6/#8/#9. Issue #11 depends on #5/#6/#8/#9/#10. Issue #5 depends on #2, already closed. Protocol approval, environment preparation and experiment execution retain their separate authorization boundaries.

### Desired product horizons

The [product priorities](product/priorities.md) record the owner's desired first version, subsequent versions and long-term options. These horizons complement the phase table; they do not establish a release plan or bypass Discovery dependencies.

The desired first version includes CLI/MCP integrations, durable communication, basic shared memory, configurable autonomy/workflows, Git/worktrees and basic execution evidence. Advanced Quality Gates, model fallback, API/local-model integrations and a more complete workflow engine are later directions. Basic configurable independent checks remain part of the initial evidence direction. Full definitions and limits are maintained in the product documents rather than duplicated here.

Feasibility, scope and trade-offs must be reviewed through #10 and #11 before defining a committed delivery scope. Architecture, technical requirements and production implementation still require their own approvals. No phase exit criterion was satisfied merely by consolidating this product direction.

Documentation, evidence maintenance, selected learning activities and factual devlog updates continue throughout the roadmap.
