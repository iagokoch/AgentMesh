# D02 — registro de fontes

Conferência da matriz em **2026-12-22**. O registro A12 inclui a consulta de licenciamento de **2026-12-23**. Este é o registro central de referências da [matriz](matrix.md) e das [perguntas](questions-for-d03.md). As URLs por SHA fixam conteúdo. Os números de linhas se referem ao arquivo bruto daquela revisão. Links de issues, PRs, metadados e páginas de provedores são mutáveis.

## Identidades e revisões

| Candidato canônico | Revisão do baseline | Licença e alcance |
|---|---|---|
| [Get-Concord-AI/concord-mcp](https://github.com/Get-Concord-AI/concord-mcp) | `41a99c11d47d45ac08d83bb14386f745f3411c82` | MIT integral localizada: C01. Inspeção documental/estática seletiva. |
| [kevinArgueta96/open-agent-bridge](https://github.com/kevinArgueta96/open-agent-bridge) | `a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235` | MIT integral localizada: O01. Inspeção documental/estática seletiva. |
| [whooperlove/cross-agent_mcp](https://github.com/whooperlove/cross-agent_mcp) | `f7178a68f78bcc06e1d266bd364067c8604cd8f2` | MIT integral localizada: X01. Inspeção documental/estática seletiva. |
| [thomaswitt/mcp-agents](https://github.com/thomaswitt/mcp-agents) | `352b080494a0fd7b3baf8978b06f8f0b864bb588` | MIT declarada no README. Texto integral não localizado. Recorte aprovado de README e registros públicos. Ver A01 e A12. |
| [Dicklesworthstone/mcp_agent_mail_rust](https://github.com/Dicklesworthstone/mcp_agent_mail_rust) | `0238afc5edb9980519ef4e438d1b14a05dbe28e3` | Metadados públicos indicam Other/NOASSERTION. O PO forneceu texto MIT modificado com cláusula referente à OpenAI e à Anthropic. Correspondência com o SHA segue sem confirmação. Ver M01 e M02. |

## Como ler o registro

**B** = referência ou achado herdado do relatório original de 16/12. **N** = complemento das lacunas. **B+N** = recuperação e complemento. As conferências ocorreram em **22/12/2026**, salvo data indicada na entrada. A cópia original não contém URLs que confirmem os acessos de 16/12. Tipos de evidência: D (documentação do mantenedor), S (inspeção estática seletiva), H (histórico), M (metadados) e P (provedor oficial). Nenhuma medição experimental foi realizada.

Cada entrada registra um recorte efetivamente lido, com paráfrase e limite. `not found` usa somente o recorte indicado na célula; `unverified` não exige buscar material restrito. Não foram consultados arquivos de credenciais. Páginas de provedor complementam limites, sem reclassificar automaticamente candidatos.

### B01

D/B — [Revisão histórica da recuperação](https://github.com/iagokoch/AgentMesh/blob/3bd44c4e0b4dc9a3557983e20cdfd0c5a31fbbf3/docs/research/d02-review.md). Identifica original de 35.173 bytes/379 linhas e hash preservado. Original lido integralmente e hash reconferido agora; não publicado nem incluído no ZIP. É baseline histórico, não fonte primária suficiente para confirmar capacidades dos concorrentes.

### G01

M/N — [Issue #5 e seus critérios](https://github.com/iagokoch/AgentMesh/issues/5); [PR #13](https://github.com/iagokoch/AgentMesh/pull/13). Consulta GitHub confirmou issue aberta e PR integrado no commit `3bd44c4e0b4dc9a3557983e20cdfd0c5a31fbbf3`; não foram alterados. Documentação de produto nessa base orienta a pesquisa, sem aprovar arquitetura.

## Concord MCP

### C01

D/B — [LICENSE, L1–21](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/LICENSE#L1-L21). Texto MIT integral localizado; não constitui parecer jurídico.

### C02

S/N — [package.json, L1–29](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/package.json#L1-L29). Pacote 0.29.1; Node >=22.12. Requisito declarado, não instalação observada.

### C03

D/N — [README.md, L62–142](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L62-L142). npm global; standalone macOS/Linux; dependências nativas e ferramentas C++ descritas para Windows.

### C04

D/N — [README.md, L146–200](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L146-L200). Setup cria workspace e altera integração MCP, instruções e hooks; opções de escopo. Reversibilidade não testada.

### C05

D/N — [README.md, L228–263](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L228-L263). Lista integrações Claude Code, Codex e outros harnesses; clientes MCP e CLI. Suporte depende de adaptador/estado.

### C06

D/N — [README.md, L434–445](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L434-L445). Atualização por npm ou instalador; verificações diárias desativáveis. Rollback não demonstrado.

### C07

S/N — [src/cli/commands/adapters.ts, L239–247](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/src/cli/commands/adapters.ts#L239-L247). Comando de remoção de adaptadores; não estabelece remoção integral de programa, dados e configurações.

### C08

S/N — [src/index.ts, L110–118](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/src/index.ts#L110-L118). Ponto de entrada conecta MCP stdio; não descreve todos os transportes dos adaptadores.

### C09

S/N — [package.json, L59–70](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/package.json#L59-L70). MCP SDK ^1.32.2, SQLite nativo e ws; dependência não comprova revisão de protocolo negociada.

### C10

D/B+N — [docs/codex.md, L46–79](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/docs/codex.md#L46-L79). Daemon/App Server, proxy WebSocket; turn/steer ativo, turn/start ocioso, fallback pull e gate de versão. Mantenedor indica proxy desde Codex 0.125.0; não demonstra qualquer TUI controlável.

### C11

D/N — [docs/claude-code.md, L58–86](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/docs/claude-code.md#L58-L86). Monitor/hook e asyncRewake; intervenção humana pode impedir leitura mesmo com entrega. Não prova efeito.

### C12

S/B — [src/db/connection.ts, L22–107](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/src/db/connection.ts#L22-L107). WAL, busy timeout, retries e migrações transacionais; não prova resistência a crash, corrupção ou energia.

### C13

D/B — [docs/messaging-v2.md, L43–80](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/docs/messaging-v2.md#L43-L80). Estados/timestamps, recibo após commit, chave de idempotência e fila offline. Declaração documental.

### C14

S/B — [src/db/repositories/agent-messages.ts, L390–438](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/src/db/repositories/agent-messages.ts#L390-L438). Requeue, sweep e expiração de mensagens; recuperar tarefa/contexto/efeito não demonstrado.

### C15

D/B — [docs/messaging-v2.md, L159–179](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/docs/messaging-v2.md#L159-L179). At-least-once e duplicatas após requeue; IDs ajudam reconciliação, sem idempotência universal de efeitos.

### C16

D/B — [README.md, L300–339](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L300-L339). Ownership, versões esperadas e histórico; worktrees compartilham banco/identidade. L304–305 descrevem falha sem endpoint: divergência com fila offline de C13 preservada.

### C17

S/B — [src/workspaces/manager.ts, L143–149](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/src/workspaces/manager.ts#L143-L149). Allowlist opcional de roots; não constitui sandbox de processos/ferramentas.

### C18

S/B — [src/tools/review-ready.ts, L17–61](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/src/tools/review-ready.ts#L17-L61). Armazena testes declarados, premissas/proveniência e evento; o handler não executa os testes informados.

### C19

D/B+N — [README.md, L471–487](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L471-L487). Telemetria habilitada por padrão, opt-out e categorias de eventos; retenção de IP/país sem expiração automática no receptor segundo mantenedor. Receptor não auditado.

### C20

D/N — [README.md, L204–224](https://github.com/Get-Concord-AI/concord-mcp/blob/41a99c11d47d45ac08d83bb14386f745f3411c82/README.md#L204-L224). Cloud opcional muda armazenamento/roteamento por máquina e limita comandos locais; preços/quotas não recuperados.

## Open Agent Bridge

### O01

D/B — [LICENSE, L1–21](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/LICENSE#L1-L21). Texto MIT integral localizado.

### O02

D/N — [README.md, L258–310](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L258-L310). Node >=22, pnpm >=9 e Git; clone/build/instalação global e atualização por pull/rebuild/reinstalação. Nada executado.

### O03

D/N — [README.md, L99–117](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L99-L117). Claude >=2.1.224, Codex >=0.162, OpenCode 2.x, pi >=1.3, agy >=1.3; fallbacks. Compatibilidade alegada.

### O04

D/N — [README.md, L1287–1290](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L1287-L1290). MCP stdio e HTTP/SSE declarados; revisão negociada não estabelecida.

### O05

S/N — [package.json, L1–38](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/package.json#L1-L38). Pacote 0.1.0, Node >=22, SDK MCP ^1.32.2 e utilitários POSIX no build; não equivale à revisão MCP.

### O06

S/B — [src/registry/channel-store.ts, L38–113](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/src/registry/channel-store.ts#L38-L113). SQLite/WAL, busy timeout e mensagens/ACKs; reabertura reconhece perda do histórico após banco removido.

### O07

S/B — [src/registry/channel-store.ts, L126–181](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/src/registry/channel-store.ts#L126-L181). Reutiliza messageId existente; evita novo registro/broadcast, sem garantir efeitos externos únicos.

### O08

D/B+N — [README.md, L1015–1041](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L1015-L1041). Daemon Codex espera idle até cinco minutos, inicia turno ou usa inbox; bridge próprio tem fila FIFO e thread própria. Não demonstra qualquer TUI acessível.

### O09

D/B — [README.md, L1438–1453](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L1438-L1453). Cadastro/in-flight voláteis; Claude best effort, seleção da sessão Codex mais recente por projeto, limitações tmux/Ubuntu e namespace da API global.

### O10

D/B+N — [docs/network-hub.md, L92–125](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/docs/network-hub.md#L92-L125). Documentação do hub para máquinas confiáveis: autenticação por token compartilhado e chave individual por máquina; associação de sessões à máquina registrante e de conversas às máquinas participantes, persistida no banco após encerramento de sessão ou reinício do hub. Outra máquina, mesmo com o token, não pode ler/receber eventos ou alterar conversas de que não participa, assumir o ID de outra sessão ou alterar seu registro. O isolamento é por máquina, não por usuário, sessão ou projeto; identidade continua sendo filtro. Armazenamento claro e ausência de rate limiting permanecem limitações documentadas. Evidência documental, sem auditoria ou validação experimental.

### O11

S/N — [src/registry/server.ts, L23–31](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/src/registry/server.ts#L23-L31). Constantes de retenção: geral 30 dias, resolvidas 60 minutos, sweep de resolvidas cinco minutos; ACK sweep um minuto. Não é retenção de todos os logs.

### O12

S/N — [src/registry/server.ts, L853–875](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/src/registry/server.ts#L853-L875). Agendamento das limpezas e logs; não demonstra eficácia sob operação.

### O13

D/N — [docs/cli-reference.md, L680–701](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/docs/cli-reference.md#L680-L701). registry.log recebe stdout/stderr do daemon; rotação/retenção integral de logs não estabelecida.

### O14

D/N — [README.md, L185–190](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L185-L190). conversationId, ACK persistente e inbox com padrão de 25/previews; não mede overhead.

### O15

D/N — [README.md, L1400–1423](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/README.md#L1400-L1423). A2A 0.3.0 declarado, streaming ainda stub e ask --stream não implementado; skills de teste/revisão não comprovam gates independentes.

### O16

S/B — [src/client/injection-prompt.ts, L138–147](https://github.com/kevinArgueta96/open-agent-bridge/blob/a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235/src/client/injection-prompt.ts#L138-L147). Delimitação/aviso de mensagem ao modelo; instrução não comprova enforcement independente.

## Cross-Agent MCP

### X01

D/B — [LICENSE, L1–21](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/LICENSE#L1-L21). Texto MIT integral localizado.

### X02

D/N — [README.md, L213–241](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L213-L241). macOS/Linux, Python 3.10+, Claude 2.x, Codex 0.146+, Grok 1.0.44, OpenCode 2.4.6 e Copilot VS Code 1.141/AHP 0.10; instalação POSIX/registro global. Verificação macOS é alegação do mantenedor.

### X03

D/B — [README.md, L96–110](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L96-L110). Rotas App Server, stream-json Claude, ACP Grok, AHP Copilot e serviço OpenCode; fallback CLI não é universal.

### X04

D/N — [README.md, L928–981](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L928-L981). Reload/drain de workers e handshakes initialize ou server/discover MCP 2026-07-28 no caminho descrito; reload não refaz assinatura de ferramentas no Codex.

### X05

S/B — [src/cross_agent_mcp/outbox.py, L123–174](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/src/cross_agent_mcp/outbox.py#L123-L174). Registro JSON resumido por arquivo temporário/replace, sem payload/retomada; exceção de escrita é registrada.

### X06

S/B — [src/cross_agent_mcp/outbox.py, L588–640](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/src/cross_agent_mcp/outbox.py#L588-L640). Filas/jobs em memória; submit chama persist antes de retornar ID. Com X05, motiva hipótese de aceite sem gravação confirmada; não reproduzida.

### X07

S/B — [src/cross_agent_mcp/outbox.py, L809–834](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/src/cross_agent_mcp/outbox.py#L809-L834). Retries diferenciados e resolução de rota; não garante idempotência de efeitos.

### X08

S/B — [src/cross_agent_mcp/registry.py, L196–249](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/src/cross_agent_mcp/registry.py#L196-L249). Guarda com fcntl.flock/permissões; concorrência efetiva não medida e dependência POSIX.

### X09

S/B — [src/cross_agent_mcp/config.py, L567–577](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/src/cross_agent_mcp/config.py#L567-L577). Ambiente de filho por nomes permitidos; não comprova isolamento entre projetos.

### X10

D/B+N — [README.md, L1174–1191](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L1174-L1191). Sandbox de Codex para sessões novas; resume mantém configuração anterior. Permissões privadas de arquivos/diretórios; não constituem sandbox entre projetos.

### X11

D/N — [README.md, L1268–1285](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L1268-L1285). Logs bridge/shims/front e estados/IDs; métricas e traces padronizados não estabelecidos.

### X12

D/B+N — [README.md, L1390–1441](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L1390-L1441). Registro resumido, TTL padrão de sete dias e resposta recuperável do transcript; timeout/retry não necessariamente interrompem peer de painel.

### X13

D/N — [README.md, L1461–1473](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L1461-L1473). Correlação por requisição/tempo; obter resposta não comprova qualidade de conclusão.

### X14

D/N — [README.md, L1139–1169](https://github.com/whooperlove/cross-agent_mcp/blob/f7178a68f78bcc06e1d266bd364067c8604cd8f2/README.md#L1139-L1169). TTL 604800s, scan cap 2000 e DEBUG configurável; limites documentados, não consumo medido.

## MCP Agents

### A01

D/B — [README.md, L1478–1480](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L1478-L1480). Declaração MIT; texto integral não localizado, sem ampliar para inspeção de código.

### A02

D/N — [README.md, L55–86](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L55-L86). Node 26+, Codex 0.177.1+, Claude autenticado; Mise/latest e política por projeto. Sem instalação.

### A03

D/N — [README.md, L440–464](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L440-L464). Instalação npm global/npx; remoção/restauração integral não estabelecida.

### A04

D/N — [README.md, L151–184](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L151-L184). Stdio ou daemon HTTP; processo por conexão versus pool; logs stderr de versão/provedor/transporte/era legacy-modern. Eras não fixam revisão negociada.

### A05

D/B+N — [README.md, L187–232](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L187-L232). HTTP loopback/autenticação e root canônico; limite de frame 10 MiB, reaping e retenção de jobs. Enforcement não inspecionado.

### A06

D/B — [README.md, L419–433](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L419-L433). Codex App Server, Claude, Gemini/Antigravity e browser proxy; estados distintos por provedor.

### A07

D/B — [README.md, L782–789](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L782-L789). Goals duráveis dependem de arquivos compartilhados POSIX, layout não version-gated e limitação explícita no Windows; não generalizar a todo produto.

### A08

D/B+N — [README.md, L1158–1198](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L1158-L1198). Oito jobs ativos/32 retidos por uma hora; jobs dependem da conexão; cancelamento best effort, alterações podem persistir.

### A09

D/B+N — [README.md, L1202–1255](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L1202-L1255). Revisão por agente separado, reviewer leaf read-only declarada; deadline duas horas, paginação 32768 codepoints e 10 MiB; não comprova gate objetivo.

### A10

D/N — [README.md, L1270–1276](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L1270-L1276). Replay por quota exige metadados de uso zero/ausência de atividade; efeitos de hooks/MCP podem repetir.

### A11

D/N — [README.md, L1465–1476](https://github.com/thomaswitt/mcp-agents/blob/352b080494a0fd7b3baf8978b06f8f0b864bb588/README.md#L1465-L1476). IDs thread/turn/item, páginas retidas e ciclo de vida stdio/pool HTTP por root.

### A12

M/B+N — [Árvore recursiva da revisão fixada](https://api.github.com/repos/thomaswitt/mcp-agents/git/trees/352b080494a0fd7b3baf8978b06f8f0b864bb588?recursive=1). A resposta não truncada não listou LICENSE, COPYING ou NOTICE. Em 23/12/2026, a [issue de esclarecimento de licença](https://github.com/thomaswitt/mcp-agents/issues/13) estava aberta e sem comentários. A consulta registra o estado do pedido sobre os termos aplicáveis à revisão e o escopo de inspeção e testes. O PO aprovou manter a pesquisa limitada a README e registros públicos.

## MCP Agent Mail Rust — somente metadados

### M01

M/B — [Metadados do repositório](https://api.github.com/repos/Dicklesworthstone/mcp_agent_mail_rust). Identidade canônica e categoria Other/NOASSERTION conferidas; categoria não substitui texto de licença nem autorização. Capacidades não avaliadas; não acessar README/software/materiais restritos para preencher a matriz.

### M02

M/B — [Metadados Git do commit](https://api.github.com/repos/Dicklesworthstone/mcp_agent_mail_rust/git/commits/0238afc5edb9980519ef4e438d1b14a05dbe28e3). SHA e data do objeto conferidos. Não sustenta nenhuma afirmação funcional; sem análise de árvore, arquivos ou patches desse concorrente.

## Interfaces oficiais — documentação mutável

### P01

P/B+N — [Codex App Server](https://learn.chatgpt.com/docs/app-server), entrada anterior [developers.openai.com](https://developers.openai.com/codex/app-server/) redireciona para esta página. Conferidos Protocol/Message schema/Rate limits: comunicação bidirecional, stdio e outros transportes com maturidade própria; schema depende da versão instalada; consulta account/rateLimits/read depende do serviço/autenticação. Não se executou CLI nem consulta de conta. Não comprova quota disponível, reserva futura, compatibilidade de adaptador ou controle de qualquer TUI. Context7 /openai/codex foi usado como apoio de localização, sem substituir a fonte primária.

### P02

P/B+N — [Claude Code Channels reference](https://code.claude.com/docs/en/channels-reference), seções Overview/Notification format. Research preview, conexão local stdio e controles de opt-in/organização. A notificação não tem ACK; escrita no transporte não confirma processamento e eventos podem ser descartados quando o canal/política não permite entrega. Não houve canal ou sessão executados. Esta extensão não demonstra suporte dos concorrentes ou garantia MCP universal.

## Históricos e atualização posterior — fora das células do baseline

Estados abaixo foram conferidos em 22/12/2026 por metadados GitHub. Conteúdo reportado é histórico/alegação; fechamento ou merge não comprova eficácia da correção, e issue aberta não demonstra defeito no SHA fixado.

### H01

H/B — [bug: a very large lease_seconds or expires_seconds fails transfer_work with "Invalid time value"](https://github.com/Get-Concord-AI/concord-mcp/issues/534). Concord: relato de Invalid time value com duração extrema; aberta. Sem reprodução.

### H02

H/B — [fix: cap transfer_work lease and expiry durations at one year](https://github.com/Get-Concord-AI/concord-mcp/pull/535). Concord: proposta de limitar lease/expiry a um ano; aberta e não integrada.

### H03

H/B — [feat: carry waiting messages on Concord tool results](https://github.com/Get-Concord-AI/concord-mcp/pull/533). Concord: mensagens pendentes em resultados de ferramentas; integrado em 16/12 às 18:31:59Z. O relatório associa atualização separada ao SHA 272de58a3b30f0e49ca06468c1079a0296ee0d29; esse SHA posterior não substitui baseline nem foi usado para classificar células.

### H04

H/B — [Fix/codex live thread selection](https://github.com/kevinArgueta96/open-agent-bridge/pull/11). OAB: seleção de thread Codex; integrado em 16/12 às 02:34:17Z, antes do baseline relatado. Eficácia não reproduzida.

### H05

H/B — [fix(channel): reconnect a session left without a registry socket](https://github.com/kevinArgueta96/open-agent-bridge/pull/12). OAB: reconexão de sessão sem socket de registry; integrado em 16/12 às 02:55:19Z. Eficácia não reproduzida.

### H06

H/B — [Panel socket can become unreachable while shim stays alive, causing competing Codex CLI resumes](https://github.com/whooperlove/cross-agent_mcp/issues/28). Cross-Agent: socket inacessível/shim vivo; issue fechada em 07/12. Sem equivalência operacional comprovada no baseline.

### H07

H/B — [fix: keep panel sockets local and recover failed listeners](https://github.com/whooperlove/cross-agent_mcp/pull/29). Cross-Agent: proposta de sockets locais/recuperação; PR fechado em 07/12, não integrado (`merged: false`), conferido novamente nesta consulta.

### H08

H/B — [Codex commissions drop sandbox_workspace_write.writable_roots from the source config](https://github.com/thomaswitt/mcp-agents/issues/11). MCP Agents: writable_roots omitidos segundo relato; aberta. Versão afetada do wrapper não delimitada, permanência no baseline não comprovada.

## Referências não ampliadas

Changelog de Concord e PRs antigos de MCP Agents, adjacentes e páginas legais/de assinatura aparecem no original, mas não foram necessários para classificar as células aqui. Não foram reconstruídos como fontes verificadas sem conferência. Suas afirmações não são promovidas a conclusões novas. Custos, quotas efetivamente disponíveis, suporte WSL e versão negociada em execução permanecem pendências em vez de buscas indefinidas.
