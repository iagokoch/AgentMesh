# D02 — matriz consolidada dos cinco concorrentes

Data: 2026-12-22. Estado: documento para revisão, sem execução/benchmark. A classificação descreve os **SHAs do baseline de 16/12/2026**, conferidos novamente em 22/12; não pretende descrever todos os HEADs atuais. Identidades, licenças, datas, origem B/N, URLs e linhas ficam exclusivamente no [registro de fontes](sources.md). Método e critérios de aceite estão no [README](README.md).

Cada linha delimita a capacidade avaliada, seu estado, tipo de evidência e limitações. D = documentação do mantenedor; S = estática seletiva; M = metadados. Nenhum supported é resultado experimental. Valores numéricos são versões/limites documentados, nunca medidas produzidas pelo estudo. Ausência em um recorte não demonstra inexistência no produto.

## Concord MCP

| Eixo | Estado | Evidência e fontes | Capacidade delimitada / limitação |
|---|---|---|---|
| Instalação | `supported` | D/S: [C02](sources.md#c02), [C03](sources.md#c03), [C04](sources.md#c04) | npm/standalone e alterações de setup descritos; não instalados. |
| Atualização | `supported` | D/S: [C06](sources.md#c06), [C12](sources.md#c12) | Procedimento e migrações encontrados; rollback operacional não demonstrado. |
| Desinstalação integral | `partial` | S: [C07](sources.md#c07) | Remoção de adaptadores; pacote, bancos e restauração integral não estabelecidos. |
| Clientes | `supported` | D: [C05](sources.md#c05), [C10](sources.md#c10), [C11](sources.md#c11) | Claude Code, Codex e outros harnesses declarados; capacidades variam por integração. |
| Transportes | `supported` | S/D: [C08](sources.md#c08), [C10](sources.md#c10) | MCP stdio; proxy WebSocket do adaptador Codex é caminho distinto. |
| Versões/protocolo | `partial` | S/D: [C02](sources.md#c02), [C09](sources.md#c09), [C10](sources.md#c10) | Servidor 0.29.1, Node >=22.12, SDK ^1.32.2; revisão MCP negociada unverified. Proxy Codex desde 0.125.0 segundo mantenedor. |
| Entrega à sessão ociosa | `partial` | D: [C10](sources.md#c10), [C11](sources.md#c11) | Turno via daemon/monitor; fallback pull e bloqueios por intervenção humana; sem efeito observado. |
| Persistência | `supported` | S/D: [C12](sources.md#c12), [C13](sources.md#c13) | Mensagens/estados SQLite; não significa persistir tarefa inteira ou efeito externo. |
| Recuperação | `partial` | S/D: [C14](sources.md#c14), [C15](sources.md#c15) | Requeue/expiração; retomada de contexto/tarefa e falhas reais não demonstradas. |
| Deduplicação/idempotência | `partial` | D: [C13](sources.md#c13), [C15](sources.md#c15) | Chave/IDs e at-least-once; efeitos externos não se tornam idempotentes. |
| Concorrência/ordenação | `partial` | S/D: [C12](sources.md#c12), [C16](sources.md#c16) | WAL/busy timeout e versões esperadas; ordenação/eficácia sob disputa não medidas. |
| Git/worktrees | `partial` | D: [C16](sources.md#c16) | Reconhece worktrees e compartilha banco/identidade; não isolamento ou ciclo Git completo. |
| Segurança/permissões | `partial` | S/D: [C04](sources.md#c04), [C17](sources.md#c17) | Roots opcionais e integração configurável; não sandbox universal de ferramentas/processos. |
| Privacidade/fluxos de dados | `partial` | D: [C19](sources.md#c19), [C20](sources.md#c20) | Telemetria padrão com opt-out e Cloud opcional; receptor/fluxos não auditados. |
| Verificação de conclusão | `partial` | S: [C18](sources.md#c18) | Coleta testes/premissas declarados; gate que execute/verifique testes not found no handler examinado. |
| Logs/consulta/correlação | `partial` | D: [C13](sources.md#c13), [C16](sources.md#c16), [C19](sources.md#c19) | Estados, timestamps, histórico e telemetria; consulta/retensão de todos os logs não estabelecida. |
| Métricas/traces | `partial` | D: [C19](sources.md#c19) | Categorias de duração/latência declaradas na telemetria; métricas/traces completos consultáveis não estabelecidos. |
| Retenção/exclusão | `partial` | S/D: [C14](sources.md#c14), [C19](sources.md#c19) | Expiração de mensagens; retenção de IP/país sem expiração segundo mantenedor; exclusão integral não estabelecida. |
| Windows nativo | `partial` | D: [C03](sources.md#c03) | Dependência nativa e ferramentas C++ descritas; nenhuma instalação Windows demonstrada. |
| WSL | `unverified` | D: [C03](sources.md#c03) | Standalone Linux não comprova combinação WSL/Windows/clientes. |
| Limites de recursos/quotas | `partial` | D/S: [C09](sources.md#c09), [C19](sources.md#c19), [C20](sources.md#c20) | Dependências locais, telemetria e Cloud conhecidos; quotas efetivas e capacidade disponível não recuperadas. |
| Custos/overhead medidos | `unverified` | D: [C19](sources.md#c19), [C20](sources.md#c20) | Sem medições comparáveis de tokens, custo, CPU, RAM, disco ou latência nesta pesquisa. |
| Cancelamento/limites de execução | `unverified` | D: [C10](sources.md#c10), [C14](sources.md#c14) | Expiração/estados não estabelecem cancelamento global de tarefa e efeitos. |

## Open Agent Bridge

| Eixo | Estado | Evidência e fontes | Capacidade delimitada / limitação |
|---|---|---|---|
| Instalação | `supported` | D: [O02](sources.md#o02) | Clone/build/instalação global documentados; não executados. |
| Atualização | `supported` | D: [O02](sources.md#o02) | Pull/rebuild/reinstalação documentados; sem rollback observado. |
| Desinstalação integral | `unverified` | D: [O02](sources.md#o02), [O13](sources.md#o13) | Remoção/restauração de programa, integrações e dados não estabelecida nos recortes consultados. |
| Clientes | `supported` | D: [O03](sources.md#o03) | Claude >=2.1.224, Codex >=0.162, OpenCode 2.x, pi/agy >=1.3 declarados. |
| Transportes | `supported` | D: [O04](sources.md#o04), [O08](sources.md#o08) | MCP stdio/HTTP-SSE; relay Codex e bridge específicos; não suporte universal. |
| Versões/protocolo | `partial` | S/D: [O05](sources.md#o05), [O15](sources.md#o15) | Pacote 0.1.0, Node >=22, SDK ^1.32.2; A2A 0.3.0 declarado com streaming stub. Revisão MCP negociada unverified. |
| Entrega à sessão ociosa | `partial` | D: [O08](sources.md#o08), [O09](sources.md#o09) | Daemon aguarda idle ou fallback inbox; Claude best effort e seleção de sessão limitada. |
| Persistência | `supported` | S: [O06](sources.md#o06) | SQLite/WAL guarda mensagens/ACKs; não todo trabalho em andamento. |
| Recuperação | `partial` | S/D: [O06](sources.md#o06), [O09](sources.md#o09) | Re-registro necessário, in-flight volátil; reabrir banco removido não recupera histórico. |
| Deduplicação/idempotência | `partial` | S: [O07](sources.md#o07) | messageId existente reutilizado; efeitos externos únicos não garantidos. |
| Concorrência/ordenação | `partial` | S/D: [O06](sources.md#o06), [O08](sources.md#o08), [O09](sources.md#o09) | WAL/busy timeout/FIFO em caminhos delimitados; sessão Codex mais recente por projeto. |
| Git/worktrees | `not found` | D: [O02](sources.md#o02), [O13](sources.md#o13), [O15](sources.md#o15) | Gestão completa/isolamento Git não estabelecidos no README e CLI consultados; não ausência global. |
| Segurança/permissões | `partial` | D: [O09](sources.md#o09), [O10](sources.md#o10); S: [O16](sources.md#o16) | Hub documenta token compartilhado, chave individual por máquina e associação persistente de sessões/conversas às máquinas; restringe acesso/alteração de conversas não participantes, uso de IDs e registros de outras máquinas. Isolamento por máquina não equivale a isolamento por usuário, sessão ou projeto; identidade-filtro e aviso contra injection não impõem essas fronteiras. Mecanismos do hub são evidência documental, sem validação experimental. |
| Privacidade/fluxos de dados | `partial` | D: [O10](sources.md#o10) | Armazenamento/rede têm limites documentados; privacidade e fluxos externos não auditados. |
| Verificação de conclusão | `not found` | D: [O15](sources.md#o15) | Skills de teste/revisão não estabelecem gate independente vinculado ao SHA no recorte. |
| Logs/consulta/correlação | `partial` | D: [O13](sources.md#o13), [O14](sources.md#o14) | registry.log, conversationId e ACKs; não auditoria operacional comprovada. |
| Métricas/traces | `not found` | D/S: [O12](sources.md#o12), [O13](sources.md#o13) | Métricas/traces padronizados não localizados nos recortes README/CLI/servidor examinados. |
| Retenção/exclusão | `partial` | S/D: [O11](sources.md#o11), [O12](sources.md#o12), [O13](sources.md#o13) | Geral 30 dias, resolvidas 60 min; limpeza configurada. Retenção de todos os logs/exclusão integral não estabelecida. |
| Windows nativo | `unverified` | S/D: [O05](sources.md#o05), [O08](sources.md#o08) | Build POSIX/rotas nativas não comprovam Windows; nenhuma execução. |
| WSL | `unverified` | D: [O09](sources.md#o09) | Limitação Ubuntu/tmux não constitui validação WSL. |
| Limites de recursos/quotas | `partial` | D/S: [O08](sources.md#o08), [O11](sources.md#o11), [O14](sources.md#o14) | Inbox padrão 25, espera idle até cinco minutos e retenção; quotas disponíveis não consultadas. |
| Custos/overhead medidos | `unverified` | D: [O08](sources.md#o08), [O14](sources.md#o14) | Sem custo, tokens, CPU/RAM/disco ou latência comparáveis medidos. |
| Cancelamento/limites de execução | `unverified` | D: [O08](sources.md#o08), [O09](sources.md#o09) | Espera/falha/in-flight não estabelecem cancelamento global com reconciliação de efeitos. |

## Cross-Agent MCP

| Eixo | Estado | Evidência e fontes | Capacidade delimitada / limitação |
|---|---|---|---|
| Instalação | `partial` | D: [X02](sources.md#x02) | Procedimento POSIX/registro global documentado; escopo macOS/Linux, não instalação observada. |
| Atualização | `partial` | D: [X04](sources.md#x04) | Reload/drain descritos; não ciclo completo de releases, upgrade e rollback. |
| Desinstalação integral | `unverified` | D: [X02](sources.md#x02), [X04](sources.md#x04) | Remoção/restauração integral não localizada no README consultado. |
| Clientes | `supported` | D: [X02](sources.md#x02), [X03](sources.md#x03) | Claude 2.x, Codex 0.146+, Grok 1.0.44, OpenCode 2.4.6 e Copilot VS Code 1.141/AHP 0.10 declarados. |
| Transportes | `supported` | D: [X03](sources.md#x03), [X04](sources.md#x04) | MCP stdio e rotas App Server, stream-json, ACP, AHP/serviço por cliente; fallbacks distintos. |
| Versões/protocolo | `partial` | D: [X04](sources.md#x04) | MCP 2026-07-28 no caminho server/discover; initialize em outros. Não revisão universal por combinação. |
| Entrega à sessão ociosa | `partial` | D: [X03](sources.md#x03), [X12](sources.md#x12) | Rotas/CLI/painel dependem de cliente vivo e retorno disponível; não demonstra acordar qualquer sessão. |
| Persistência | `partial` | S: [X05](sources.md#x05), [X06](sources.md#x06) | Registro resumido sem payload; fila/jobs em memória não são fila durável recuperável. |
| Recuperação | `partial` | S/D: [X05](sources.md#x05), [X12](sources.md#x12) | Consulta/resposta de transcript não reconstituem execução aceita após reinício. |
| Deduplicação/idempotência | `partial` | S: [X07](sources.md#x07) | Retries diferenciados e rota renovada; idempotência de efeitos não demonstrada. |
| Concorrência/ordenação | `partial` | S: [X08](sources.md#x08) | Locks/reivindicação presentes; ordenação global e eficácia sob disputa não testadas. |
| Git/worktrees | `not found` | D: [X02](sources.md#x02), [X03](sources.md#x03), [X10](sources.md#x10) | Gestão completa/isolamento por worktree não localizados no README fixado; não prova inexistência. |
| Segurança/permissões | `partial` | S/D: [X09](sources.md#x09), [X10](sources.md#x10) | Ambiente de filho e permissões privadas; conta local/cwd não isolam projetos do mesmo usuário. |
| Privacidade/fluxos de dados | `partial` | S/D: [X09](sources.md#x09), [X12](sources.md#x12) | Registro sem payload e ambiente limitado; transcripts/rotas e exclusão completa não auditados. |
| Verificação de conclusão | `not found` | D: [X12](sources.md#x12), [X13](sources.md#x13) | Resposta/estado/correlação não estabelecem gate objetivo de qualidade nos recortes consultados. |
| Logs/consulta/correlação | `supported` | D: [X11](sources.md#x11), [X13](sources.md#x13) | Logs/IDs de turno/requisição e tempo documentados; não observabilidade operacional validada. |
| Métricas/traces | `not found` | D: [X11](sources.md#x11), [X14](sources.md#x14) | Métricas/traces padronizados não estabelecidos nos recortes de logs/configuração. |
| Retenção/exclusão | `partial` | D: [X12](sources.md#x12), [X14](sources.md#x14) | Registro resumido com TTL padrão sete dias; logs/transcripts e remoção total não cobertos. |
| Windows nativo | `unverified` | D/S: [X02](sources.md#x02), [X08](sources.md#x08) | Requisitos macOS/Linux e fcntl indicam dependência POSIX; não falha Windows reproduzida. |
| WSL | `unverified` | D/S: [X02](sources.md#x02), [X08](sources.md#x08) | Linux/POSIX não comprova integração WSL e clientes Windows. |
| Limites de recursos/quotas | `partial` | D: [X14](sources.md#x14) | TTL 604800s, scan cap 2000 e debug; disponibilidade de quota/capacidade não medida. |
| Custos/overhead medidos | `unverified` | D: [X11](sources.md#x11), [X14](sources.md#x14) | Sem medições comparáveis de tokens, custos, recursos ou latência. |
| Cancelamento/limites de execução | `partial` | D/S: [X07](sources.md#x07), [X12](sources.md#x12) | Retries/timeout limitados; timeout pode não interromper peer de painel ou seus efeitos. |

## MCP Agents

| Eixo | Estado | Evidência e fontes | Capacidade delimitada / limitação |
|---|---|---|---|
| Instalação | `supported` | D: [A02](sources.md#a02), [A03](sources.md#a03) | Mise/npm/npx descritos; Node 26+, Codex 0.177.1+; não executados. |
| Atualização | `partial` | D: [A02](sources.md#a02), [A03](sources.md#a03) | Latest/política Mise e npm; reversão/migração operacional não demonstradas. |
| Desinstalação integral | `unverified` | D: [A02](sources.md#a02), [A03](sources.md#a03) | Remoção/restauração completa de programa/configuração/dados não estabelecida. |
| Clientes | `supported` | D: [A02](sources.md#a02), [A06](sources.md#a06) | Claude/Codex e provedores Gemini/Antigravity/browser declarados; estados não equivalentes. |
| Transportes | `supported` | D: [A04](sources.md#a04), [A06](sources.md#a06) | MCP stdio/HTTP e App Server no caminho Codex; sem inspeção de implementação. |
| Versões/protocolo | `partial` | D: [A02](sources.md#a02), [A04](sources.md#a04) | Cliente/runtime mínimos e eras legacy/modern; revisão concreta de protocolo por cliente unverified. |
| Entrega à sessão ociosa | `partial` | D: [A06](sources.md#a06), [A08](sources.md#a08) | Jobs/threads/goals não implicam despertar TUI arbitrária; dependência de conexão. |
| Persistência | `partial` | D: [A06](sources.md#a06), [A07](sources.md#a07), [A08](sources.md#a08) | Threads/goals têm durabilidade própria; jobs do wrapper dependem da conexão. |
| Recuperação | `partial` | D: [A07](sources.md#a07), [A08](sources.md#a08) | Goals duráveis delimitados; jobs/cancelamento podem deixar alterações anteriores. |
| Deduplicação/idempotência | `partial` | D: [A10](sources.md#a10) | Replay por quota sob condições; hooks/MCP podem repetir efeitos. Não idempotência universal. |
| Concorrência/ordenação | `partial` | D: [A08](sources.md#a08) | Ownership e limites de jobs declarados; eficácia/ordenação não verificadas. |
| Git/worktrees | `not found` | D: [A05](sources.md#a05), [A06](sources.md#a06) | Root/pool não estabelecem gerenciamento completo de Git no README consultado. |
| Segurança/permissões | `partial` | D: [A05](sources.md#a05), [A09](sources.md#a09) | Autenticação/root/reviewer read-only declarados; enforcement unverified por restrição de inspeção. |
| Privacidade/fluxos de dados | `unverified` | D: [A04](sources.md#a04), [A06](sources.md#a06), [A11](sources.md#a11) | Logs/provedores identificados; fluxos completos, telemetria e retenção/exclusão de dados não auditados. |
| Verificação de conclusão | `partial` | D: [A09](sources.md#a09) | Revisão por outro agente documentada; gate objetivo independente not found no README consultado. |
| Logs/consulta/correlação | `supported` | D: [A04](sources.md#a04), [A11](sources.md#a11) | Stderr, provedor/transporte/era e IDs thread/turn/item documentados; sem validação operacional. |
| Métricas/traces | `not found` | D: [A04](sources.md#a04), [A11](sources.md#a11) | Métricas/traces padronizados não estabelecidos nos recortes documentais. |
| Retenção/exclusão | `partial` | D: [A08](sources.md#a08), [A11](sources.md#a11) | 32 jobs retidos por uma hora/páginas; retenção integral de logs e exclusão de todos os dados não estabelecidas. |
| Windows nativo | `partial` | D: [A07](sources.md#a07) | Goals nativos duráveis têm restrição Windows explícita; não generalizar ao produto todo. |
| WSL | `unverified` | D: [A07](sources.md#a07) | Dependência POSIX não comprova operação WSL. |
| Limites de recursos/quotas | `partial` | D: [A05](sources.md#a05), [A08](sources.md#a08), [A09](sources.md#a09), [A10](sources.md#a10) | Oito jobs ativos/32 retidos, frame 10 MiB e deadline review duas horas; não quota real disponível. |
| Custos/overhead medidos | `unverified` | D: [A04](sources.md#a04), [A08](sources.md#a08) | Custos de processo/pool descritos; sem tokens/CPU/RAM/latência comparáveis medidos. |
| Cancelamento/limites de execução | `partial` | D: [A08](sources.md#a08), [A09](sources.md#a09) | Cancelamento best effort e deadline; mudanças anteriores podem sobreviver. |

## MCP Agent Mail Rust

A investigação está impedida pela restrição informada pelo PO. Somente identidade, revisão e categoria de licença foram conferidas por metadados. Todos os eixos abaixo ficam unverified por **investigação não realizada**, e não por evidência negativa. Não há ranking ou penalização. Fontes M01/M02 não confirmam funcionalidades.

| Eixo | Estado | Evidência e fontes | Limitação |
|---|---|---|---|
| Instalação | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Atualização | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Desinstalação integral | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Clientes | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Transportes | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Versões/protocolo | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Entrega à sessão ociosa | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Persistência | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Recuperação | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Deduplicação/idempotência | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Concorrência/ordenação | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Git/worktrees | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Segurança/permissões | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Privacidade/fluxos de dados | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Verificação de conclusão | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Logs/consulta/correlação | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Métricas/traces | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Retenção/exclusão | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Windows nativo | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| WSL | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Limites de recursos/quotas | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Custos/overhead medidos | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |
| Cancelamento/limites de execução | `unverified` | M: [M01](sources.md#m01), [M02](sources.md#m02) | Capacidade não investigada; materiais restritos não analisados. |

## Históricos, contradições e atualizações separadas

| Registro | Interpretação permitida |
|---|---|
| Concord README versus Messaging v2 | [C16](sources.md#c16), [C13](sources.md#c13), [C14](sources.md#c14): README descreve falha sem endpoint, enquanto documento/código têm fila offline. Preservar divergência no mesmo baseline, sem escolher uma garantia operacional não testada. |
| Concord duração extrema | [H01](sources.md#h01), [H02](sources.md#h02): relato e proposta de correção abertos em 22/12; não defeito reproduzido nesta investigação. |
| Concord posterior | [H03](sources.md#h03): PR integrado posterior à revisão fixada, relacionado a mensagens em resultados de ferramentas; separado, sem reclassificar baseline. |
| OAB seleção de thread/reconexão | [H04](sources.md#h04), [H05](sources.md#h05): PRs integrados antes do baseline relatado; não anunciar os relatos como falhas atuais nem presumir correção eficaz sem reprodução. |
| Cross-Agent socket | [H06](sources.md#h06), [H07](sources.md#h07): issue fechada e PR fechado sem merge; situação histórica não comprova equivalência do baseline. |
| MCP Agents writable_roots | [H08](sources.md#h08): relato aberto com versão afetada do wrapper não delimitada; não comprova defeito atual no SHA da matriz. |

O aceite sem gravação confirmada no Cross-Agent é **hipótese derivada de X05/X06**, não falha reproduzida. Instruções contra prompt injection e isolamento por identidade/root/worktree não substituem verificação de enforcement. Interfaces oficiais [P01](sources.md#p01), [P02](sources.md#p02) ajudam a separar transporte e processamento, sem provar suporte dos candidatos.

## Conclusões delimitadas

Persistência, estados, ACKs, retries, revisão por agentes e reconhecimento de worktrees já aparecem nas fontes permitidas. Esses itens isolados não comprovam diferenciação exclusiva do AgentMesh. As questões mais relevantes são o alcance de cada garantia, recuperação de trabalho/autoridade, efeitos duplicados, compatibilidade por cliente e evidência vinculada à versão exata.

A matriz não permite ranking global: escopos, licenças e níveis de inspeção diferem; não houve condições equivalentes de execução. Custos, overhead, segurança operacional, entrega ociosa e recuperação permanecem perguntas para validação futura. As [perguntas priorizadas](questions-for-d03.md) não aprovam protocolo ou experimentos, nem substituem as direções do PO.
