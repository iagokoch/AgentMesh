# Riscos, limitações e hipóteses

Atualizado em: 2026-12-21. **Estado:** perguntas de Discovery e recomendações de investigação; sem experimentos nesta etapa. Relaciona as [direções](decisions.md) às evidências ainda necessárias.

## Integração, identidade e continuidade

| ID | Risco ou hipótese | Evidência necessária e encaminhamento |
|---|---|---|
| VAL-001 | Assinaturas existentes podem não permitir iniciar turnos, coordenar sessões ou usar modelos da forma desejada | Identificar operação, interface oficial, autenticação, plano e restrições por cliente; fontes na D02 e protocolo na #6 |
| VAL-002 | MCP não implica processamento em sessão ociosa | Separar aceitação, persistência, entrega, exibição, processamento e efeito; #8 e #9 após autorizações próprias |
| VAL-003 | Recuperar mensagens não garante recuperar contexto suficiente para continuar uma tarefa | Definir estado preservável, identidade de sessão e perdas observáveis; fontes na #5, procedimentos na #6 |
| VAL-004 | Quotas, custos, disponibilidade e preferência de modelo podem não ser consultáveis oficialmente | Investigar informações expostas e distinguir indisponibilidade de limite atingido; não estimar como medição nem prometer fallback |
| VAL-005 | Contexto pode se perder ou mudar ao alternar modelos | Avaliar restauração, compatibilidade de ferramentas e autorização prévia; capacidade posterior, não experimento autorizado |

## Segurança e autonomia

| ID | Risco ou hipótese | Pergunta de validação |
|---|---|---|
| VAL-006 | Um agente pode executar ações fora do controle do servidor MCP | Quais permissões são impostas pelo AgentMesh, pelo host, pelo SO ou apenas por instrução? |
| VAL-007 | Flexibilidade amplia acesso indevido, execução indesejada, exfiltração e efeitos de prompt injection | Como limitar autoridade por agente/projeto/workflow e impedir autoelevação? Como uma proposta de workflow recebe autorização? |
| VAL-008 | Memória e mensagens podem atravessar projetos ou expor dados a provedores | Como delimitar armazenamento, acesso, retenção e envio? Local-first não implica ausência de tráfego externo |
| VAL-009 | Desativar proteções pode gerar expectativa falsa de segurança | Avaliar padrões seguros, perfis e avisos; registrar controles desativados e limites efetivos sem prometer enforcement universal |
| VAL-010 | Políticas podem conflitar ou mudar durante um workflow | Definir precedência, revogação, aprovação válida e reação a bloqueios externos na etapa de requisitos |

## Git, workflows e evidências

| ID | Risco ou hipótese | Pergunta de validação |
|---|---|---|
| VAL-011 | Worktrees reduzem sobreposição, mas não demonstram ausência de conflitos | Como tratar arquivos compartilhados, dependências, estado externo e branches? Merge/conflitos humanos inicialmente |
| VAL-012 | Paralelismo e revisões podem provocar loops, retrabalho ou efeitos duplicados | Como limitar ciclos, declarar dependências e definir pausa/interrupção? Semântica ainda candidata |
| VAL-013 | A declaração de conclusão pode divergir dos artefatos ou da versão verificada | Como associar agente, ação, artefato, revisão de código e resultado, preservando verificações ausentes? |
| VAL-014 | Evidências produzidas pelo próprio agente podem ser incompletas ou enganosas | Que testes e revisão independente o usuário configura e qual é a fronteira de confiança do verificador? |
| VAL-015 | O primeiro horizonte é amplo para um produto em Discovery | Qual recorte atende às dores demonstradas e à capacidade de manutenção? Decisão posterior nas #10 e #11 |

## Limites desta consolidação

Não foram demonstradas compatibilidade oficial, segurança, viabilidade comercial, desempenho, integração por assinatura, entrega ociosa ou recuperação. Nenhum benchmark proposto passou a resultado medido. A [revisão D02](../research/d02-review.md) registra a recuperação do relatório anterior, seus limites originais e as lacunas de rastreabilidade da cópia fornecida. A investigação documental/estática não comprova comportamento operacional ou ausência de capacidades nos concorrentes.

No ciclo documental, Iago poderá revisar sem IA um cenário de permissão e explicar quais ações exigem aprovação e como distinguir execução concluída de qualidade verificada. É uma atividade sugerida; compreensão ainda não demonstrada nem registrada como tal.
