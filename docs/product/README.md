# Visão do produto

Atualizado em: 2026-12-21. Responsável pelas direções: Iago Koch, Product Owner.

**Estado:** direção de produto escolhida, em Discovery. Este conjunto registra intenções de produto; não aprova requisitos técnicos, arquitetura, implementação ou datas de entrega.

## Visão e público-alvo

O AgentMesh deverá evoluir para uma plataforma completa de desenvolvimento e coordenação multiagente, destinada a desenvolvedores individuais, equipes e empresas. A experiência deverá permitir escolher agentes, responsabilidades e formas de trabalho conforme o contexto do usuário.

| Público | Necessidade a investigar |
|---|---|
| Desenvolvedor individual | Coordenar agentes com configuração simples, controle e recuperação do trabalho |
| Equipes | Compartilhar contexto e evidências, dividir responsabilidades e controlar concorrência |
| Empresas | Avaliar privacidade, permissões, integração e operação sob restrições organizacionais |

Essas necessidades orientam a descoberta; ainda não representam demanda de mercado comprovada, personas validadas ou garantias comerciais.

## Diferenciais pretendidos

| Direção | Valor pretendido |
|---|---|
| Confiabilidade | Preservar trabalho e tornar falhas e recuperação compreensíveis |
| Qualidade de software | Sustentar conclusões com evidências e verificações configuráveis |
| Privacidade e segurança | Respeitar limites de acesso e permitir controle pelo responsável |
| Liberdade e personalização | Adaptar agentes, modelos, permissões e workflows |
| Facilidade de utilização | Simplificar instalação, configuração e acompanhamento |
| Integração e extensibilidade | Evoluir por interfaces oficiais para diferentes clientes e provedores |

São objetivos de diferenciação, sem alegação de exclusividade ou superioridade comprovada sobre concorrentes.

## Experiência e sustentabilidade

A entrada desejada é uma CLI com servidor MCP, inicialmente integrada ao Claude Code e ao Codex, com arquitetura local-first e sem necessidade de conta AgentMesh. As capacidades efetivas dessas integrações ainda precisam ser validadas.

Na experiência futura de configuração, o usuário poderá escolher integração por conta do provedor, API de IA, modelo local ou combinações dessas opções. O uso de contas e assinaturas existentes dependerá das interfaces oficialmente suportadas e de suas limitações; essa direção não amplia o escopo inicial das integrações.

O produto começa open source sob a licença Apache-2.0 já aprovada e publicada. Funcionalidades pagas e uma possível versão SaaS poderão ser avaliadas futuramente; não há modelo comercial ou serviço hospedado aprovado.

## Organização e rastreabilidade

| Documento | Responsabilidade |
|---|---|
| [Direções do Product Owner](decisions.md) | Escolhas e limites funcionais, com estado e origem |
| [Prioridades](priorities.md) | Escopo desejado por horizonte, sem compromisso de entrega |
| [Riscos e validação](risks-and-validation.md) | Hipóteses, limitações e perguntas abertas |
| [Contexto do projeto](../PROJECT_CONTEXT.md) e [roadmap](../ROADMAP.md) | Governança, fase atual e dependências |
| [Pesquisa](../research/README.md), [requisitos](../requirements/README.md) e [ADRs](../adr/README.md) | Evidências e propostas técnicas, com aprovações próprias |

A origem destas direções é a solicitação de Iago em 2026-12-21. Sua revisão técnica documental independente foi informada por Iago; não há URL pública desse registro. Aprovações de requisitos, arquitetura, implementação e publicação são específicas e separadas. O GitHub permanece a fonte oficial compartilhada.
