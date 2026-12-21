# Direções do Product Owner

Data do registro: 2026-12-21. Responsável: Iago Koch.

**Origem:** direções de produto explicitadas por Iago em 2026-12-21, conforme [registro de origem](README.md). Os IDs abaixo identificam direções de produto, não ADRs. A escolha dessas direções e a revisão documental não aprovam requisitos técnicos, arquitetura ou implementação.

## Estados e limites

| Tipo de registro | Significado |
|---|---|
| Direção escolhida | Intenção de produto explicitada pelo PO; viabilidade e solução técnica pendentes |
| Proposta técnica | Alternativa sujeita à análise e aprovação própria |
| Hipótese | Afirmação ou capacidade que ainda precisa de evidência |
| Resultado observado | Constatação delimitada por fonte, revisão e condições verificadas |
| Decisão arquitetural | Exige aprovação específica do PO; nenhuma nova decisão desse tipo é tomada aqui |

## Registro das direções escolhidas

| ID | Direção | Limite da escolha |
|---|---|---|
| PROD-001 | Plataforma completa de desenvolvimento e coordenação multiagente para indivíduos, equipes e empresas | Não fixa arquitetura ou escopo de uma release |
| PROD-002 | Confiabilidade, qualidade, privacidade, segurança, liberdade, personalização, facilidade e extensibilidade como diferenciais | Valor competitivo ainda precisa de evidências |
| PROD-003 | Começar com CLI e servidor MCP para Claude Code e Codex, local-first, sem conta AgentMesh obrigatória | Compatibilidade e operações oficiais ainda não demonstradas |
| PROD-004 | Evoluir para uma experiência de configuração em que o usuário escolha integração por conta do provedor, API de IA, modelo local ou combinações, incluindo assinaturas existentes por interfaces oficiais quando suportadas | Assinatura, autenticação ou MCP não implicam acesso a todas as operações; preservar o início com Claude Code e Codex, sem conta AgentMesh obrigatória |
| PROD-005 | Permitir agentes, papéis, responsabilidades, autonomia, aprovações, notificações e pausas configuráveis | Sujeito às permissões e capacidades de aplicação efetiva dos controles |
| PROD-006 | Permitir agentes e workflows predefinidos, personalizados, criados do zero ou propostos por IA | Proposta por IA não concede permissões nem autoriza execução |
| PROD-007 | Priorizar etapas sequenciais, paralelismo com dependências, aprovações humanas e ciclos limitados de revisão/correção | Motor mais completo em horizonte posterior; limites e semântica ainda pendentes |
| PROD-008 | Configurar branches, worktrees, commits, pushes e PRs como manuais, sujeitos à aprovação ou automáticos quando suportados | Merge e conflitos sob controle humano na primeira versão; respeitar proteções externas |
| PROD-009 | Exigir evidências básicas de execução e conclusão desde a primeira versão | Não confundir declaração do agente, execução concluída e qualidade verificada |
| PROD-010 | Disponibilizar mecanismos de segurança amplamente configuráveis, incluindo a possibilidade de desativação pelo responsável; permissões por agente, projeto e workflow | Somente o responsável pode autorizar mudanças de permissões; agentes não se concedem permissões nem desativam proteções por iniciativa própria; desativação limita-se aos mecanismos do AgentMesh e respeita restrições externas de sistemas operacionais, provedores e repositórios |
| PROD-011 | Em horizonte posterior, ao atingir um limite de utilização, permitir ao usuário configurar fallback conforme sua preferência ou conforme a maior disponibilidade verificável entre modelos previamente autorizados; alternativamente, pausar a tarefa, preservar o estado e notificar o usuário para aguardar sua decisão | Disponibilidade, quotas e restauração de contexto precisam de validação por interfaces oficiais; não presumir acesso a informações indisponíveis |
| PROD-012 | Produto inicialmente open source sob Apache-2.0; avaliar funcionalidades pagas e SaaS no futuro | Licença já aprovada em GOV-001; monetização e conta própria não aprovadas |

## Evidências básicas e revisão

A primeira versão desejada deverá registrar o agente responsável, ações relevantes, artefatos produzidos e versões de código quando aplicável. O usuário poderá configurar testes, revisões independentes e verificações adicionais. O registro deverá distinguir a conclusão da execução da qualidade efetivamente verificada e explicitar verificações ausentes.

A revisão independente configurável básica faz parte dessa direção inicial. A evolução para uma capacidade de revisão independente mais completa e Quality Gates avançados permanece nas próximas versões. Isso esclarece os dois horizontes sem remover a exigência inicial de evidências.

## Recomendações de design ainda pendentes

Configurações seguras por padrão, perfis personalizáveis e avisos ao desativar proteções são recomendações a avaliar. Não constituem mecanismos implementados nem arquitetura aprovada. O grau de flexibilidade desejado exige investigar quais controles o AgentMesh poderá impor, quais dependem do cliente e quais serão apenas orientações.

## Histórico preservado

A decisão de licença e a governança anteriores permanecem em [PROJECT_CONTEXT — GOV-001](../PROJECT_CONTEXT.md#gov-001--apache-license-20). Java, Spring Boot, PostgreSQL e monólito modular continuam candidatos, conforme os [ADRs](../adr/README.md). Os requisitos existentes continuam candidatos. As prioridades estão em [documento próprio](priorities.md), e as dúvidas em [riscos e validação](risks-and-validation.md).
