# Priorização desejada

Atualizado em: 2026-12-21. Origem e autoridade: [direções do PO](decisions.md).

**Estado:** intenção de produto sujeita à validação técnica e revisão do PO. Os horizontes não são releases contratadas, datas, requisitos aprovados ou autorização de implementação. A amplitude do primeiro horizonte deverá ser confrontada com a pesquisa e os experimentos de Discovery.

## Primeira versão desejada

| Área | Capacidades desejadas |
|---|---|
| Entrada e integrações | Instalação e configuração pela CLI; servidor MCP; integração com Claude Code e Codex |
| Comunicação e contexto | Comunicação bidirecional; mensagens persistentes; entrega para sessões ociosas; memória compartilhada básica |
| Identidade e proteção | Identidade e configuração dos agentes; permissões básicas; isolamento entre projetos |
| Continuidade e coordenação | Recuperação após interrupções; autonomia configurável; workflows personalizados com os limites de PROD-007 |
| Git e evidências | Gerenciamento de Git e worktrees nos limites de PROD-008; evidências de execução e verificações configuráveis básicas de PROD-009 |

Merge e resolução de conflitos permanecem humanos nesse horizonte. Não se considera entrega ociosa validada apenas por armazenamento de mensagem, notificação ou suporte a MCP.

## Próximas versões

| Área | Evolução desejada |
|---|---|
| Qualidade | Revisão independente mais completa e Quality Gates avançados |
| Modelos e provedores | Fallback automático autorizado; APIs de IA; modelos locais |
| Coordenação | Seleção dinâmica de agentes; evolução do motor de workflows |
| Acompanhamento | Monitoramento de custos e limites quando verificáveis |

## Longo prazo

| Área | Possibilidades |
|---|---|
| Interfaces | Dashboard web; integrações com IDEs |
| Identidade | Conta AgentMesh opcional, a avaliar |
| Colaboração e operação | Colaboração entre computadores; hospedagem self-hosted para equipes |
| Negócio | Possível SaaS e funcionalidades pagas, sem decisão comercial definitiva |

## Como revisar a prioridade

A [issue #10](https://github.com/iagokoch/AgentMesh/issues/10) deverá confrontar a intenção com impacto, confiança das evidências, viabilidade, esforço, manutenção e segurança, preservando os objetivos de produto e aprendizado. A [issue #11](https://github.com/iagokoch/AgentMesh/issues/11) registra a decisão de saída de Discovery, sem aprovar automaticamente arquitetura ou implementação.

O [roadmap](../ROADMAP.md) conserva as dependências dessas validações. Nenhuma capacidade desta lista está implementada ou validada por este registro.
