# AgentMesh — contexto compartilhado do projeto

Atualizado em: 2026-12-23 | Responsável: Iago Koch | Estado: Discovery, sem implementação.

## 1. Objetivo

Evoluir para uma plataforma completa local-first de desenvolvimento e coordenação multiagente, destinada a desenvolvedores individuais, equipes e empresas, começando por CLI e servidor MCP para Claude Code e Codex. O projeto busca resolver problemas reais de engenharia, desenvolver um produto profissional, construir um portfólio Java Backend, ampliar a autonomia técnica de Iago e preparar contribuições externas de forma gradual. O fluxo inicial deve buscar evitar APIs de modelos pagas adicionalmente e respeitar os clientes oficiais e seus limites de assinatura. Isso não demonstra que assinaturas ou MCP permitem todas as operações desejadas.

A [documentação de produto](product/README.md) concentra visão, público, diferenciais, direções do PO, prioridades e riscos. O registro de 2026-12-21 deriva das direções explicitadas por Iago; não constitui aprovação de requisitos técnicos ou arquitetura. O GitHub continua como fonte oficial compartilhada.

## 2. Decisões confirmadas pelo responsável

- Nome: AgentMesh.
- Planejamento em conjunto com ChatGPT e Codex, mantendo um registro compartilhado da evolução.
- Repositório público: [iagokoch/AgentMesh](https://github.com/iagokoch/AgentMesh). A documentação inicial foi publicada na `main` no commit [`203c0db`](https://github.com/iagokoch/AgentMesh/commit/203c0db21900facc4adebd0ea70f996b214a7da5). Iago confirmou a manutenção da visibilidade pública.
- Objetivo de diferenciação dos concorrentes e de atratividade profissional.

- GitHub é a única fonte oficial de contexto compartilhado. Conversas e cópias locais são referências de trabalho. Registrar decisões e evidências relevantes no repositório ou nas issues, sem manter um segundo contexto oficial no ChatGPT.
- Documentação, aprendizado técnico e preparação para entrevistas são atividades contínuas. A estratégia Building in Public ocorre em conversa separada e usa o devlog como fonte factual.
- Apache License 2.0 escolhida por Iago. Ver [GOV-001](#gov-001--apache-license-20) para escopo e estado da publicação.
- Divisão de responsabilidades aceita: Iago aprova decisões; ChatGPT pesquisa e planeja; Codex analisa, implementa e testa; Claude pode revisar.
- Autorização explícita para criar o repositório e publicar os arquivos iniciais de documentação; não equivale à autorização irrestrita para futuros commits ou merges.

- Proteção da `main` aprovada em 2026-12-16 por Iago: exigir pull request, com zero aprovações obrigatórias inicialmente, bloquear force push e exclusão e adiar checks obrigatórios de CI. Preservar o acesso administrativo do responsável e manter o merge automático desativado. A regra [Protect main](https://github.com/iagokoch/AgentMesh/rules/29706170) está ativa e se aplica exclusivamente à `main`.

## 3. Hipóteses e propostas a validar (não aprovadas ainda)

- As [direções de produto escolhidas](product/decisions.md) incluem CLI/MCP, local-first, ausência de conta obrigatória inicial, autonomia e workflows configuráveis, permissões sem autoelevação, Git configurável e evidências básicas de conclusão. Não constituem aprovação de arquitetura ou requisitos técnicos.
- Confiabilidade, qualidade, privacidade, segurança, liberdade, personalização, facilidade e extensibilidade são diferenciais pretendidos, não superioridade competitiva demonstrada. O [escopo inicial desejado](product/priorities.md) continua sujeito à validação.
- Windows como ambiente importante; extensibilidade para outros clientes e A2A posteriormente permanecem propostas técnicas a avaliar.
- Stack candidata: Java 21, Spring Boot, Spring AI ou MCP Java SDK, PostgreSQL, Flyway, Spring Security, Docker Compose, JUnit, Mockito, Testcontainers e GitHub Actions.
- Arquitetura candidata: monólito modular com adaptadores por cliente, persistência de mensagens, confirmação de recebimento, idempotência, retries, dead-letter e Transactional Outbox quando justificado. Redis e RabbitMQ somente mediante necessidade demonstrada.
- Diferenciais candidatos: recuperação de sessões/tarefas, isolamento com Git worktrees, reservas de arquivos, controle de loops, contexto incremental, validação independente de evidências, RBAC, auditoria e observabilidade. Dashboard Mission Control em etapa posterior.
- MCP não garante por si só que uma sessão ociosa acorde; validar capacidade de cada cliente com interfaces oficiais e adaptadores. Não prometer execução automática sem demonstração.
- Semântica e aplicação efetiva dos limites de autonomia, suporte a plataformas e versão de Java ainda a aprovar. Configurações seguras por padrão, perfis e avisos ao desativar proteções são recomendações de design a avaliar.

## 4. Pesquisa de concorrentes — ponto de partida

Referências mencionadas na conversa, a rever diretamente, testar e registrar versão/data antes de concluir a análise:

- Concord MCP: https://github.com/Get-Concord-AI/concord-mcp
- MCP Agent Mail: https://github.com/Dicklesworthstone/mcp_agent_mail_rust
- Cross-Agent MCP: https://github.com/whooperlove/cross-agent_mcp
- Open Agent Bridge: https://github.com/kevinArgueta96/open-agent-bridge
- MCP Agents: https://github.com/thomaswitt/mcp-agents
- Concorrentes adjacentes: MetaSwarm, Orka, Agent Control Center.

Hipóteses de problemas a investigar: entrega de mensagens a sessões ociosas, concorrência, conflitos de arquivos, recuperação após reinicialização, instalação invasiva, compatibilidade Windows, overhead de tokens, loops, falhas silenciosas, validação de conclusão e auditabilidade. Não afirmar que um concorrente ainda apresenta um problema sem verificar status, versão, correções e reproduzir quando possível. Não afirmar ineditismo sem evidências.

Em 2026-12-21, Iago forneceu a cópia integral da investigação complementar de 16/12/2026; sua [revisão documental](research/d02-review.md) permanece como registro histórico. Em 2026-12-22, após a integração do PR #13 em `3bd44c4`, Iago autorizou o plano separado de conclusão documental/estática da D02. A [consolidação](research/d02/README.md) reúne a matriz, o registro de fontes, as limitações e as perguntas para D03. Em 2026-12-23, Iago aceitou a entrega documental e os limites de licenciamento registrados. A publicação será submetida à revisão em PR. A issue #5 segue aberta, e a D03 permanece como próxima etapa.

## 5. Próximo passo — Gap Analysis

1. Acesso ao repositório e publicação da documentação inicial confirmados em 2026-12-16.
2. Definir matriz de concorrentes (versão/commit, licença, instalação, clientes, transporte, mensagens, recuperação, segurança, Git, verificação, observabilidade, limitações e evidências).
3. Executar experimentos controlados em repositório descartável: Claude↔Codex, sessão ociosa, concorrência, duplicatas, interrupções, instalação e conflitos de arquivos. Registrar procedimentos, ambiente, resultados e fontes.
4. Priorizar dores por impacto, evidência, esforço e valor técnico; definir escopo e critérios de aceite com Iago.
5. Só após aprovação: arquitetura, ADRs, contratos MCP, modelo de dados, testes e implementação incremental.

Metas de benchmark anteriormente sugeridas (não validadas): 100 agentes simulados, 100 mil mensagens, nenhuma perda de mensagens já aceitas no cenário testado, latência local p95 abaixo de 200 ms, cobertura do núcleo acima de 90%. Revisar viabilidade, carga, hardware, semântica de entrega e critérios de medição antes de aprovar. Não confundir metas com resultados.

## 6. Colaboração e governança vigente

A política de autorização está vigente. Commits, pushes, merges, releases e operações destrutivas exigem autorização explícita para a operação. A publicação inicial da documentação teve autorização específica. Os papéis, as obrigações de evidência e as restrições dos agentes estão em [AGENTS.md](../AGENTS.md). Iago tem a autoridade final. O [guia de contribuição](../CONTRIBUTING.md) define o fluxo para participantes externos.

Registre decisões com estado, evidências, data e responsável. Revise requisitos, arquitetura e escopo antes de autorizar produção.

### Governança do GitHub verificada em 2026-12-16

- [Labels](https://github.com/iagokoch/AgentMesh/labels): mantidas as labels padrão e adicionadas `research`, `experiment`, `decision`, `governance`, `security`, `technical-debt` e `performance`.
- Milestones sem data de vencimento: [Discovery](https://github.com/iagokoch/AgentMesh/milestone/1) exige matriz de concorrentes, experimentos documentados e priorização aprovada. [Requirements & Design](https://github.com/iagokoch/AgentMesh/milestone/2) exige escopo e critérios de aceite aprovados, modelo de ameaças, ADRs e contratos com verificação planejada.
- [Project AgentMesh](https://github.com/users/iagokoch/projects/1/views/1): privado e vinculado ao repositório. O quadro usa Backlog, Ready, In progress, In review e Done, com Priority (P0–P3), Effort (XS, S, M, L, XL) e o campo nativo Milestone.
- Fluxo aprovado: `main` como única branch permanente, branches curtas ligadas a issues quando aplicável e squash merge manual como padrão de trabalho. O GitHub mantém os métodos merge commit, squash e rebase disponíveis. Merge automático desativado e exclusão automática da branch de origem após merge ativada.
- [Segurança](https://github.com/iagokoch/AgentMesh/settings/security_analysis): Secret scanning, Push protection, Dependency graph e Dependabot alerts habilitados. Atualizações automáticas do Dependabot e análise CodeQL seguem desativadas.

### GOV-001 — Apache License 2.0

**Decisão aprovada.** Iago escolheu Apache License 2.0 (`Apache-2.0`) na Task 0.1. A [issue #3](https://github.com/iagokoch/AgentMesh/issues/3) acompanha a formalização.

**Histórico da preparação.** Na Task 0.1.2, o [LICENSE](../LICENSE) foi preparado localmente para revisão. Na Task 0.1.3, o README recebeu a redação definitiva para a versão a integrar. Ao fim dessa revisão local, a publicação na `main` ainda dependia de autorização e integração do PR.

**Estado observado em 2026-12-21.** A publicação foi integrada pelo [PR #12](https://github.com/iagokoch/AgentMesh/pull/12) em 2026-12-16, no commit `46b2853f1287ed90057a7a8b368ddd871ec408be`, e a issue #3 está encerrada. A pendência descrita acima é histórica.

**Justificativa técnica para revisão.** Licença permissiva para uso e redistribuição, inclusive comercial, com concessão delimitada de patentes e regras de atribuição. MIT (permissiva e mais curta) e GPL (copyleft) são referências de comparação apresentadas para revisão. O processo anterior à escolha não documenta uma deliberação entre elas.

**Evidência de integridade.** O [texto oficial da Apache Software Foundation](https://www.apache.org/licenses/LICENSE-2.0.txt) foi consultado em 16/12/2026. Na Task 0.1.2, o SHA-256 do arquivo local coincidiu com o de uma segunda obtenção via HTTPS. A Task 0.1.3 conferiu o arquivo local contra o valor esperado `CFC7749B96F63BD31C3C42B5C471BF756814053E847C10F3EB003417BC523D30`. O apêndice permanece integral, com os campos de exemplo preservados.

**Titularidade e avisos.** Na Task 0.1.3, Iago confirmou que, até onde sabe, detém os direitos ou as autorizações necessários para licenciar os materiais originais sob Apache-2.0. Nenhum material de terceiro com exigência de atribuição específica havia sido identificado. O aviso `Copyright 2026 Iago Koch` consta no [README](../README.md) e se refere aos materiais originais. Direitos e avisos de terceiros continuam preservados.

**Dependências e atribuição.** Ao incorporar ou distribuir dependências, exemplos ou outros materiais, registre origem, versão, licença e obrigações de distribuição. Verifique a compatibilidade no contexto de uso e preserve os avisos exigidos. Avalie `NOTICE` quando houver atribuições aplicáveis. Consulte a [FAQ da ASF](https://www.apache.org/foundation/license-faq.html#Apply-My-Software).

## 7. Estrutura documental e aprendizado

- `README.md`: apresentação, status real, instalação quando existir.
- `AGENTS.md`: instruções compartilhadas para agentes de código.
- `docs/PROJECT_CONTEXT.md`: contexto atualizado (este arquivo).
- `docs/product/`: direções de produto, prioridades desejadas e riscos; sem aprovação técnica implícita.
- `docs/research/`: gap analysis e experimentos.
- `docs/requirements/`: requisitos e critérios de aceite.
- `docs/adr/`: decisões arquiteturais.
- `docs/ROADMAP.md`: planejamento e estado das etapas.

Crie diretórios conforme houver conteúdo: `docs/architecture/` para visões e contratos, `docs/engineering/` para manutenção e funcionamento interno, `docs/learning/` para estudo, `docs/devlog/` para marcos factuais e `docs/benchmarks/` para métodos e resultados efetivamente medidos.

Quando houver código, documente contratos públicos relevantes, invariantes, decisões não triviais, condições de concorrência, limites transacionais e estratégias de testes. Mantenha a explicação necessária à manutenção próxima ao código e explicações didáticas extensas em aprendizado. Iago fará atividades selecionadas de implementação e revisão sem IA e demonstrará sua compreensão com exercícios, explicações e perguntas de entrevista.

## 8. Histórico

- 2026-12-16: discutida viabilidade de comunicação via MCP, soluções existentes e oportunidades de diferenciação. Nome AgentMesh adotado pelo usuário; projeto ChatGPT criado e conversa transferida. Repositório solicitado, mas ainda não criado pela integração. Nenhuma arquitetura ou implementação aprovada.

- 2026-12-16: Iago autorizou criação do repositório e arquivos iniciais e aceitou a divisão de responsabilidades. Estrutura inicial preparada localmente; publicação pendente por limitação de acesso. Próxima etapa: análise de concorrentes, não implementação.

- 2026-12-16: confirmados a criação do repositório público e o commit inicial na `main`. Iago aprovou a configuração de proteção da `main` e autorizou branch dedicada, commit, push e PR em rascunho para esta atualização do contexto. O merge depende de autorização específica.

- 2026-12-16: proteção da `main` ativada e verificada no GitHub. Labels, milestones, Project, configurações de merge e controles de segurança registrados neste contexto.

- 2026-12-16: onboarding técnico concluído na Task 0.0 e revisado favoravelmente pelo ChatGPT, conforme informado por Iago. A publicação do backlog foi retomada na Task 0.1.1 após resolver o acesso da CLI. As dez issues foram verificadas no milestone Discovery e no Project. Ver [devlog da fundação](devlog/2026-12-16-project-foundation.md) e [roadmap](ROADMAP.md).

- 2026-12-21: consulta à API REST confirmou main em `46b2853`, PR #12 integrado, issues #2–#4 encerradas e #5–#11 abertas. Iago escolheu as direções registradas em `docs/product/` e autorizou sua preparação documental. Posteriormente informou revisão técnica independente favorável à estrutura documental e autorizou ajustes locais. Discovery permanece aberta; nenhuma arquitetura, requisito definitivo, implementação ou execução do plano D02 foi aprovada nesta etapa.
