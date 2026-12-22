# Competitor research

## Goal

Determine which problems are reproducible today, which have already been solved, and which AgentMesh could address measurably. Prioritize evidence over feature counts.

## Candidates

See the canonical repositories in the [project context](../PROJECT_CONTEXT.md#4-pesquisa-de-concorrentes--ponto-de-partida). Record the exact repository and implementation for names shared by multiple projects.

## D02 recovery and review status

The [D02 review](d02-review.md), dated 2026-12-21, records recovery and full reading of the complementary report supplied by Iago after the initial search. It assesses sources, revisions, licensing, installation/transports and observability while preserving the original limits. The recovered text contains no source URLs; traceability and matrix consolidation remain incomplete. The report is not experimental evidence or an approved final matrix. Iago reported a favorable technical review of the separate completion plan, without authorizing its execution; issue #5 remains open.

The [product directions](../product/README.md) provide questions and desired outcomes for research. They do not establish competitor gaps, measured results, approved requirements or authorization to run experiments.

## Evidence matrix

For each competitor, prefer primary sources and record source URL, retrieval date, pinned release or commit, environment, license and evidence type. Distinguish maintainer claims, source inspection, historical reports and measured behavior. Use `supported`, `partial`, `not found`, or `unverified` and explain the evidence behind each label. Missing evidence leaves a capability unverified unless the search and its limits justify `not found`.

Evaluate installation and uninstall, Windows support, official Claude/Codex integration, idle-session delivery, persistence, duplicate handling, concurrency, Git isolation, task verification, security, token overhead and observability.

## Experiment protocol

The detailed protocol is pending review and approval in [#6](https://github.com/iagokoch/AgentMesh/issues/6). Keep the matrix, proposed procedure, execution records and reviewed findings distinct.

For authorized experiments, use isolated disposable repositories and synthetic fixtures. Pin client, server and protocol revisions. Record commands, test inputs, baseline, repetitions, observation windows and expected and actual results. Compare equivalent conditions and report Windows and WSL separately.

Distinguish acceptance, persistence, delivery, display, processing and verified effects. Use an independent reviewer or check to confirm artifacts and outcomes. Preserve sanitized evidence, negative and inconclusive results, limitations and any missing instrumentation. Report tokens only where official measurements are available.

No experiments have been performed or validated yet.
