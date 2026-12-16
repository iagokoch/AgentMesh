# 16/12/2026 — Fundação do AgentMesh

## Objetivo

Iago Koch fundou o AgentMesh para investigar coordenação confiável entre agentes de desenvolvimento, começando por Claude Code e Codex. O trabalho também serve à formação técnica, ao portfólio Java Backend e à preparação gradual para contribuições externas.

## Problema e estratégia de investigação

Agentes que trabalham no mesmo repositório precisam coordenar alterações concorrentes, recuperar contexto após interrupções e verificar se uma tarefa foi concluída. Trocar mensagens resolve apenas parte do fluxo. Uma mensagem persistida pode, por exemplo, ainda não ter sido processada pelo destinatário.

A Discovery começou pela comparação de ferramentas existentes e pelo planejamento de testes em ambientes descartáveis. A pesquisa deve identificar quais problemas já têm solução e quais limitações podem ser reproduzidas antes de assumir o custo de uma implementação. A comunicação via MCP entre os clientes oficiais foi discutida como ponto de partida. Java 21, Spring Boot, PostgreSQL e um monólito modular ficaram como propostas. Para integração de PRs, merge commit, squash e rebase ficaram disponíveis no GitHub, com squash manual como padrão aprovado.

## O que foi realizado

1. O repositório público foi criado e recebeu a documentação inicial no [commit 203c0db](https://github.com/iagokoch/AgentMesh/commit/203c0db21900facc4adebd0ea70f996b214a7da5). O [PR #1](https://github.com/iagokoch/AgentMesh/pull/1) atualizou o contexto e foi integrado no [commit 6ff6edab](https://github.com/iagokoch/AgentMesh/commit/6ff6edabf7ffe2742ea79c8888eccfe2fca77aa6).
2. A [regra Protect main](https://github.com/iagokoch/AgentMesh/rules/29706170) passou a exigir PR e bloquear exclusões e force push. Labels, milestones e o Project organizaram o trabalho de Discovery.
3. O onboarding técnico da Task 0.0 inspecionou a documentação, o estado local e remoto e a disponibilidade de ferramentas. Iago informou parecer técnico favorável do ChatGPT.
4. A publicação do backlog falhou primeiro por falta de autorização na integração e de autenticação efetiva na CLI. Iago resolveu a autenticação da CLI. Uma autorização específica permitiu usar a sessão autenticada fora do sandbox para publicar e verificar as [dez issues da Discovery](../ROADMAP.md#discovery-backlog), no milestone e no Project.
5. Iago escolheu Apache License 2.0. A escolha foi registrada no planejamento da [issue #3](https://github.com/iagokoch/AgentMesh/issues/3). A publicação do texto na `main` ficou para a revisão documental.

## Proteção da main e acesso ao GitHub

Exigir PR cria um ponto de revisão e um registro da mudança antes da integração. Bloquear force push e exclusão reduz o risco de perder ou reescrever o histórico compartilhado. A configuração inicial exige zero aprovações automáticas. A aprovação do mantenedor continua sendo exigida pela política do projeto.

O bloqueio do backlog mostrou três verificações distintas: a sessão da CLI precisava autenticar a conta, o GitHub precisava autorizar a operação e o Codex precisava de autorização específica para acessar a sessão fora do sandbox. Uma leitura pública bem-sucedida, sozinha, não demonstrava acesso de escrita às issues ou ao Project privado.

## Escolha da licença

A motivação técnica registrada para revisão foi permitir uso, modificação e redistribuição, inclusive comercial, com concessão delimitada de patentes e regras de atribuição. Iago aprovou Apache 2.0. MIT e GPL foram apresentadas posteriormente como referências de comparação, conforme [GOV-001](../PROJECT_CONTEXT.md#gov-001--apache-license-20).

## Estado e próximos passos

O conteúdo versionado na `main` naquele ponto correspondia ao commit `6ff6edab`. O backlog e as regras estavam confirmados no GitHub. Este devlog, o material de estudo, o LICENSE e as correções de [governança](https://github.com/iagokoch/AgentMesh/issues/2) e [contribuição](https://github.com/iagokoch/AgentMesh/issues/4) foram preparados localmente na Task 0.1.2. Durante as correções da Task 0.1.3, a publicação ainda dependia de autorização e integração do PR.

A Discovery segue em andamento. Nesta etapa, o projeto ainda estava sem implementação, experimentos, benchmarks ou contribuições externas. Depois da revisão documental, a [matriz de concorrentes](https://github.com/iagokoch/AgentMesh/issues/5) e o [protocolo experimental](https://github.com/iagokoch/AgentMesh/issues/6) orientarão a preparação do ambiente.

As perguntas abertas incluem se uma sessão ociosa consegue receber e processar mensagens pelas interfaces oficiais, quais dados sobrevivem a uma interrupção e como verificar um efeito sem depender da declaração do agente executor. Confundir aceite com processamento ou extrapolar resultados entre versões e ambientes pode levar a conclusões erradas. Os experimentos devem fixar versões, registrar resultados negativos e aguardar aprovação do protocolo. A confirmação de Iago sobre os materiais originais foi registrada no GOV-001 durante a revisão documental.
