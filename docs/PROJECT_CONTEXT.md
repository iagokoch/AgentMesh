# AgentMesh — contexto compartilhado do projeto

Atualizado em: 2026-12-16 | Responsável: Iago Koch | Estado: descoberta e planejamento, sem implementação.

## 1. Objetivo

Criar uma plataforma local-first, extensível e independente de provedor para comunicação e coordenação confiável entre agentes de desenvolvimento de software, começando por Claude Code e Codex via MCP. A solução deve resolver necessidades reais de colaboração e servir como projeto de portfólio Java, com evidências reproduzíveis de qualidade. Evitar depender de APIs de modelos pagas adicionalmente no fluxo inicial, respeitando os clientes oficiais e seus limites de assinatura.

## 2. Decisões confirmadas pelo responsável

- Nome: AgentMesh.
- Planejamento em conjunto com ChatGPT e Codex, mantendo um registro compartilhado da evolução.
- Repositório público: [iagokoch/AgentMesh](https://github.com/iagokoch/AgentMesh). A documentação inicial foi publicada na `main` no commit [`203c0db`](https://github.com/iagokoch/AgentMesh/commit/203c0db21900facc4adebd0ea70f996b214a7da5). Iago confirmou a manutenção da visibilidade pública.
- Objetivo de diferenciação dos concorrentes e de atratividade profissional.

- Organização profissional, com documentação versionada no GitHub e contexto atualizado nas fontes do projeto ChatGPT.
- Divisão de responsabilidades aceita: Iago aprova decisões; ChatGPT pesquisa e planeja; Codex analisa, implementa e testa; Claude pode revisar.
- Autorização explícita para criar o repositório e publicar os arquivos iniciais de documentação; não equivale à autorização irrestrita para futuros commits ou merges.

- Proteção da `main` aprovada em 2026-12-16 por Iago: exigir pull request, com zero aprovações obrigatórias inicialmente, bloquear force push e exclusão e adiar checks obrigatórios de CI. Preservar o acesso administrativo do responsável e manter o merge automático desativado. A regra [Protect main](https://github.com/iagokoch/AgentMesh/rules/29706170) está ativa e se aplica exclusivamente à `main`.

## 3. Hipóteses e propostas a validar (não aprovadas ainda)

- Posicionamento: infraestrutura confiável para equipes de agentes, além de troca de mensagens.
- Plataforma local-first; primeira integração Claude Code e Codex; Windows como ambiente importante; extensibilidade para outros clientes e A2A posteriormente.
- Stack candidata: Java 21, Spring Boot, Spring AI ou MCP Java SDK, PostgreSQL, Flyway, Spring Security, Docker Compose, JUnit, Mockito, Testcontainers e GitHub Actions.
- Arquitetura candidata: monólito modular com adaptadores por cliente, persistência de mensagens, confirmação de recebimento, idempotência, retries, dead-letter e Transactional Outbox quando justificado. Redis e RabbitMQ somente mediante necessidade demonstrada.
- Diferenciais candidatos: recuperação de sessões/tarefas, isolamento com Git worktrees, reservas de arquivos, controle de loops, contexto incremental, validação independente de evidências, RBAC, auditoria e observabilidade. Dashboard Mission Control em etapa posterior.
- MCP não garante por si só que uma sessão ociosa acorde; validar capacidade de cada cliente com interfaces oficiais e adaptadores. Não prometer execução automática sem demonstração.
- Modelo de licenciamento, limites de autonomia, suporte a plataformas e versão de Java ainda a aprovar.

## 4. Pesquisa de concorrentes — ponto de partida

Referências mencionadas na conversa, a rever diretamente, testar e registrar versão/data antes de concluir a análise:

- Concord MCP: https://github.com/Get-Concord-AI/concord-mcp
- MCP Agent Mail: https://github.com/Dicklesworthstone/mcp_agent_mail_rust
- Cross-Agent MCP: https://github.com/whooperlove/cross-agent_mcp
- Open Agent Bridge: https://github.com/kevinArgueta96/open-agent-bridge
- MCP Agents: https://github.com/thomaswitt/mcp-agents
- Concorrentes adjacentes: MetaSwarm, Orka, Agent Control Center.

Hipóteses de problemas a investigar: entrega de mensagens a sessões ociosas, concorrência, conflitos de arquivos, recuperação após reinicialização, instalação invasiva, compatibilidade Windows, overhead de tokens, loops, falhas silenciosas, validação de conclusão e auditabilidade. Não afirmar que um concorrente ainda apresenta um problema sem verificar status, versão, correções e reproduzir quando possível. Não afirmar ineditismo sem evidências.

## 5. Próximo passo — Gap Analysis

1. Acesso ao repositório e publicação da documentação inicial confirmados em 2026-12-16.
2. Definir matriz de concorrentes (versão/commit, licença, instalação, clientes, transporte, mensagens, recuperação, segurança, Git, verificação, observabilidade, limitações e evidências).
3. Executar experimentos controlados em repositório descartável: Claude↔Codex, sessão ociosa, concorrência, duplicatas, interrupções, instalação e conflitos de arquivos. Registrar procedimentos, ambiente, resultados e fontes.
4. Priorizar dores por impacto, evidência, esforço e valor técnico; definir escopo e critérios de aceite com Iago.
5. Só após aprovação: arquitetura, ADRs, contratos MCP, modelo de dados, testes e implementação incremental.

Metas de benchmark anteriormente sugeridas (não validadas): 100 agentes simulados, 100 mil mensagens, nenhuma perda de mensagens já aceitas no cenário testado, latência local p95 abaixo de 200 ms, cobertura do núcleo acima de 90%. Revisar viabilidade, carga, hardware, semântica de entrega e critérios de medição antes de aprovar. Não confundir metas com resultados.

## 6. Colaboração e governança — proposta

- Iago: responsável por decisões, escopo e aprovação de operações críticas.
- ChatGPT: pesquisa, requisitos, discussão de trade-offs, documentação e revisão conceitual.
- Codex: inspeção do código, experimentos, implementação e testes quando autorizados.
- Antes de cada tarefa, ler o contexto, documentos e estado real do Git. Não iniciar implementação por conta própria enquanto a descoberta estiver aberta.
- Não inventar requisitos aprovados, resultados, métricas, fontes ou status de testes. Relatar falhas e limitações.
- Por padrão, não fazer commits, pushes, merges ou mudanças destrutivas sem autorização explícita para o AgentMesh; esta política é proposta para confirmação.
- Evitar segredos, tokens, informações pessoais e logs privados no repositório.
- Manter registro de decisões com estado (proposta / aprovada / rejeitada / substituída), evidências, data e responsável. Atualizar o contexto ao finalizar etapas relevantes.

### Governança do GitHub verificada em 2026-12-16

- [Labels](https://github.com/iagokoch/AgentMesh/labels): mantidas as labels padrão e adicionadas `research`, `experiment`, `decision`, `governance`, `security`, `technical-debt` e `performance`.
- Milestones sem data de vencimento: [Discovery](https://github.com/iagokoch/AgentMesh/milestone/1) exige matriz de concorrentes, experimentos documentados e priorização aprovada. [Requirements & Design](https://github.com/iagokoch/AgentMesh/milestone/2) exige escopo e critérios de aceite aprovados, modelo de ameaças, ADRs e contratos com verificação planejada.
- [Project AgentMesh](https://github.com/users/iagokoch/projects/1/views/1): privado e vinculado ao repositório. O quadro usa Backlog, Ready, In progress, In review e Done, com Priority (P0–P3), Effort (XS, S, M, L, XL) e o campo nativo Milestone.
- Fluxo aprovado: `main` como única branch permanente, branches curtas ligadas a issues quando aplicável e squash merge manual como padrão de trabalho. O GitHub mantém os métodos merge commit, squash e rebase disponíveis. Merge automático desativado e exclusão automática da branch de origem após merge ativada.
- [Segurança](https://github.com/iagokoch/AgentMesh/settings/security_analysis): Secret scanning, Push protection, Dependency graph e Dependabot alerts habilitados. Atualizações automáticas do Dependabot e análise CodeQL seguem desativadas.

## 7. Estrutura documental candidata

- `README.md`: apresentação, status real, instalação quando existir.
- `AGENTS.md`: instruções compartilhadas para agentes de código.
- `docs/PROJECT_CONTEXT.md`: contexto atualizado (este arquivo).
- `docs/research/`: gap analysis e experimentos.
- `docs/requirements/`: requisitos e critérios de aceite.
- `docs/adr/`: decisões arquiteturais.
- `docs/ROADMAP.md`: planejamento e estado das etapas.

## 8. Histórico

- 2026-12-16: discutida viabilidade de comunicação via MCP, soluções existentes e oportunidades de diferenciação. Nome AgentMesh adotado pelo usuário; projeto ChatGPT criado e conversa transferida. Repositório solicitado, mas ainda não criado pela integração. Nenhuma arquitetura ou implementação aprovada.

- 2026-12-16: Iago autorizou criação do repositório e arquivos iniciais e aceitou a divisão de responsabilidades. Estrutura inicial preparada localmente; publicação pendente por limitação de acesso. Próxima etapa: análise de concorrentes, não implementação.

- 2026-12-16: confirmados a criação do repositório público e o commit inicial na `main`. Iago aprovou a configuração de proteção da `main` e autorizou branch dedicada, commit, push e PR em rascunho para esta atualização do contexto. O merge depende de autorização específica.

- 2026-12-16: proteção da `main` ativada e verificada no GitHub. Labels, milestones, Project, configurações de merge e controles de segurança registrados neste contexto.
