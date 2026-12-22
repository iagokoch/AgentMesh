# D02 — revisão documental do relatório recuperado

Data da revisão: 2026-12-21. Responsável: Codex. Issue: [#5 — Build competitor research matrix](https://github.com/iagokoch/AgentMesh/issues/5).

**Resultado:** artefato recuperado e lido integralmente, fornecido por Iago em 2026-12-21. O relatório é uma investigação complementar datada de 16/12/2026, destinada à consolidação pelo ChatGPT; não é matriz final aprovada. Iago informou revisão técnica independente favorável à estrutura documental e ao plano separado de conclusão da D02; a execução desse plano não foi autorizada.

## Origem, histórico e preservação

| Registro | Alcance |
|---|---|
| Primeira recuperação, em 2026-12-21 | Fontes locais/oficiais e comentários da issue #5 não continham o relatório; a memória auxiliar não permitiu recuperar as conclusões |
| Recuperação posterior em 2026-12-21 | Iago forneceu texto com 35.173 bytes e 379 linhas; leitura integral das 16 seções e registros iniciais de delegação |
| Origem declarada | Investigação complementar de Codex em 16/12/2026, com quatro frentes; evidências documentais, estáticas e históricas, sem experimentos |
| Preservação | Original preservado sem alteração no material de revisão fornecido ao PO; integridade do pacote e do relatório conferida pelo ChatGPT conforme informado por Iago |
| Limite desta revisão | Avaliação do artefato fornecido; sem nova consulta aos concorrentes/provedores, revalidação de fontes, instalação ou execução |

SHA-256 do original: `AA6453B8B99039179B2BDECE239961F7F33A19419EAA7B0995AFE5D88658F813`. Identifica esta cópia; não autentica origem ou afirmações.

O histórico da busca não é conclusão negativa sobre a pesquisa. A recuperação não transforma conversas ou memória auxiliar em fonte oficial compartilhada. Metadados privados de continuidade são mantidos fora da documentação pública.

## Revisões e restrições preservadas

Os dados são metadados relatados na investigação de 16/12/2026. Sua presença foi conferida no arquivo; a correspondência com os repositórios não foi revalidada nesta etapa.

| Identidade canônica | Commit informado | Licença e alcance relatados |
|---|---|---|
| Get-Concord-AI/concord-mcp | `41a99c11d47d45ac08d83bb14386f745f3411c82` | MIT confirmada na investigação; inspeção estática seletiva; baseline de preparação da 0.29.1 |
| kevinArgueta96/open-agent-bridge | `a1385cc9fd9d2dc3c0ffc44eabac3373e9cfc235` | MIT confirmada na investigação; inspeção estática seletiva |
| whooperlove/cross-agent_mcp | `f7178a68f78bcc06e1d266bd364067c8604cd8f2` | MIT confirmada na investigação; inspeção estática seletiva |
| thomaswitt/mcp-agents | `352b080494a0fd7b3baf8978b06f8f0b864bb588` | README declara MIT, texto integral não localizado; documentação e registros públicos, sem inspeção de código |
| Dicklesworthstone/mcp_agent_mail_rust | `0238afc5edb9980519ef4e438d1b14a05dbe28e3` | Metadados Other/NOASSERTION; restrição informada pelo PO; apenas identidade/revisão por metadados, capacidades unverified |

Preservar o impedimento de Mail Rust: não obter nem analisar software ou materiais restritos para preencher lacunas; não pontuar negativamente capacidades não investigáveis. O relatório limita também MCP Agents e dois adjacentes por incerteza de licença. Esta revisão não resolve essas incertezas nem constitui parecer jurídico.

## Avaliação dos critérios de aceite da issue #5

| Critério | Avaliação documental | Pendência |
|---|---|---|
| Cinco identidades, fontes e versões rastreáveis | Parcial: cinco identidades, data e commits completos; SHAs com 40 caracteres hexadecimais | Restaurar URLs primárias e permalinks por afirmação; rótulos não substituem fontes |
| Estados supported, partial, not found e unverified com tipo de evidência | Coberto no relatório, com convenção explícita e matriz comparativa | Normalizar rastreabilidade por célula e conferir cobertura; supported não significa validado em execução |
| Comportamento atual separado de históricos e alegações | Coberto documentalmente: seção histórica, limites de reprodução e atualização posterior separados | Reconstituir fontes antes de confirmar afirmações; preservar baseline de 16/12/2026 |
| Incertezas, segurança/licenças e perguntas para D03 | Coberto como investigação complementar, com restrições e perguntas | Completar eixos incompletos; protocolo e aprovação continuam na #6 |
| Revisão técnica sem aprovação implícita de arquitetura/produto | Revisão técnica documental favorável informada por Iago; relatório declara ausência de aprovação de arquitetura e de experimentos | A matriz final e suas fontes ainda exigem consolidação e decisão do PO; nenhum critério marcado ou issue encerrada por esta revisão |

O artefato permite revisar organização, cobertura e limites. Não permite declarar a D02 concluída ou aprovada, especialmente pela falta de URLs na cópia recuperada.

## Evidências, alegações e limitações originais

O relatório apresenta persistência, ACKs, estados, recuperação, adaptadores e revisão por agentes como capacidades já documentadas em concorrentes, sem reivindicar diferenciação exclusiva. Distingue persistência de mensagens, retomada de trabalho, entrega ao runtime, processamento e efeito verificado.

A hipótese de falha de persistência do Cross-Agent deriva de inspeção estática seletiva e requer reprodução; não é falha operacional reproduzida nesta etapa. O relatório preserva contradição entre README e Messaging v2/código do Concord. Declarações de telemetria, isolamento e defesa por instruções não equivalem a auditoria integral ou controle efetivamente demonstrado.

| Eixo | Cobertura no artefato | Lacuna ou limite preservado |
|---|---|---|
| Fontes e revisões | Repositórios, SHAs, arquivos, linhas e referências nominais | Zero URLs HTTP/HTTPS no arquivo recuperado; falta registro de fontes navegável |
| Licenças | MIT relatada, declaração de README, texto ausente e investigação impedida distinguidos | Recuperar evidências permitidas sem ultrapassar restrições; disponibilidade pública não basta |
| Instalação e transportes | Observações seletivas de dependências, POSIX, Windows, App Server, Channels e push/pull | Falta cobertura uniforme de instalação/atualização/remoção, transportes e versões de cliente/servidor/protocolo por candidato; nenhum procedimento executado |
| Observabilidade | Estados, logs, correlação, auditoria e evidências nas análises e perguntas | Falta eixo comparativo dedicado de logs/métricas/traces, consulta e retenção por candidato; sem validação operacional |
| Consumo e qualidade | Custos, quotas, overhead e qualidade final não medidos | Sem benchmark, latência, tokens, facilidade de uso ou disponibilidade real medidos |
| Adjacentes | Cinco identidades/revisões, incluindo dois Orka e dois ACC distintos | ACC originalmente citado segue ambíguo; licenças incompletas; sem ranking global |

O Concord posterior `272de58a3b30f0e49ca06468c1079a0296ee0d29` é atualização separada e não substitui o baseline. Issues fechadas, PRs integrados e relatos históricos não demonstram defeitos atuais. Os estados históricos e as capacidades das interfaces oficiais são atribuídos ao relatório, sem confirmação atual nesta revisão. Documentação de provedores é mutável.

Não houve instalação, execução, benchmark, teste de falhas ou auditoria integral na investigação relatada. Desinstalação, retenção/exclusão, ACP/A2A e combinações de SO permanecem incompletos. Hipóteses de diferenciação e recomendações de recorte não são vantagens medidas ou decisões aprovadas. Nenhum aprendizado de Iago foi marcado como demonstrado.

## Plano separado e dependências

O plano separado de conclusão da matriz recebeu revisão técnica favorável, conforme informado por Iago, sem autorização de execução. Prevê preservar o original, restaurar fontes, mapear cobertura, completar lacunas documentais permitidas e submeter a matriz à revisão técnica e do PO. Nova pesquisa e eventual branch própria exigem autorização de escopo; a consolidação da visão do produto não inclui executar esse plano.

As perguntas originais para #6 incluem aceite versus persistência, push versus processamento, retries versus efeitos, revogação entre projetos/handoffs e invalidação de evidências após alteração do SHA. Preservar hipóteses, riscos e limites; não são protocolo aprovado. O recorte menor recomendado pelo investigador é proposta para avaliação, sem substituir a direção do PO.

Preservar `#5 → #6 → #7 → #8 → #9`. A #10 depende de #5/#6/#8/#9; a #11 depende destas mais #10. A #5 depende da #2, encerrada na consulta de 2026-12-21 registrada anteriormente. Nenhum estado no GitHub foi alterado ou novamente consultado nesta revisão do arquivo.

Artefato recuperado e revisão documental favorável não equivalem a matriz concluída, protocolo aprovado ou saída de Discovery. O avanço da pesquisa depende de autorização específica.
