# D02 — matriz documental de concorrentes

Data: 2026-12-22. Escopo: issue #5. Estado: entrega documental e limites de licenciamento aceitos por Iago em 2026-12-23. Publicação em preparação para revisão em PR.

## Documentos e alcance

| Documento | Responsabilidade |
|---|---|
| [Matriz](matrix.md) | Cinco candidatos canônicos, capacidades delimitadas, estados e limitações |
| [Fontes](sources.md) | Registro único de identidades, revisões, URLs, linhas, datas e tipos de evidência |
| [Perguntas para D03](questions-for-d03.md) | Questões priorizadas e hipóteses; sem protocolo de experimentos |
| [Revisão de 21/12](../d02-review.md) | Registro histórico preservado da recuperação e das lacunas do relatório |

A direção de produto aprovada em `docs/product/` orienta as perguntas, não os resultados. CLI/MCP, confiabilidade, autonomia, segurança, Git e evidências continuam direções a validar. Esta pesquisa não aprova requisitos definitivos, arquitetura ou implementação, nem demonstra superioridade competitiva.

## Método e proveniência

O baseline é a investigação complementar de 16/12/2026, recuperada em 21/12 e novamente conferida em 22/12: 35.173 bytes, 379 linhas e SHA-256 `AA6453B8B99039179B2BDECE239961F7F33A19419EAA7B0995AFE5D88658F813`. A igualdade identifica a cópia, sem autenticar suas afirmações. O original privado não integra os documentos versionados nem o pacote de revisão.

A cópia contém referências nominais, commits e intervalos, mas nenhuma URL. As URLs reconstruídas foram conferidas agora nos SHAs do baseline. Isso não comprova que esses endereços foram acessados em 16/12. O registro de fontes distingue **B** (referência/conclusão recuperada do baseline), **N** (complemento de lacuna em 22/12) e **B+N** (ambos). A data de consulta verificável desta consolidação é **2026-12-22**, inclusive quando o conteúdo é de um commit anterior. Nenhuma nova evidência é atribuída retroativamente à investigação original.

As células representam as revisões fixadas, e não o HEAD atual de cada produto. Registros históricos e a atualização posterior do Concord ficam separados. Documentação de provedores é mutável e não demonstra que um concorrente suporta a mesma interface ou versão.

| Estado | Interpretação |
|---|---|
| `supported` | Evidência positiva para a capacidade precisamente delimitada; não significa execução validada |
| `partial` | Mecanismo existe, mas sua cobertura é limitada, depende de cliente/adaptador ou não cobre toda a capacidade |
| `not found` | Não localizado no recorte de fontes explicitamente citado; não prova ausência no produto |
| `unverified` | Evidência insuficiente, comportamento operacional não observado ou investigação impedida |

Tipos: **D** documentação/alegação do mantenedor; **S** inspeção estática seletiva; **H** issue/PR histórico; **M** metadados de repositório; **P** documentação oficial de provedor. Não existe evidência experimental nesta entrega. Os IDs nas células apontam ao registro central, que contém os permalinks e o alcance de leitura.

Persistência, entrega ao runtime, exibição, processamento e efeito verificado são etapas diferentes. Deduplicação de mensagens não comprova idempotência de efeitos. Worktree, diretório e identidade não constituem sandbox. `supported` documental não será usado para declarar recuperação, segurança ou compatibilidade operacional demonstradas.

## Lacunas preenchidas

| Lacuna da revisão anterior | Resultado documental desta consolidação |
|---|---|
| URLs ausentes e referências não navegáveis | Fontes primárias e permalinks por SHA/arquivo/linha recuperados para os achados utilizados; referências históricas separadas |
| Instalação e ciclo de manutenção desiguais | Instalação, atualização e remoção têm linhas próprias; instruções parciais de remoção não viram desinstalação integral |
| Clientes, transportes e versões | Versões mínimas/declaradas e dependências registradas onde localizadas; SDK, produto e revisão negociada de protocolo distinguidos |
| Observabilidade sem comparação dedicada | Logs, estados/correlação, retenção, métricas e traces separados dos resultados operacionais não medidos |
| Plataformas e recursos | Windows nativo e WSL separados; limites configurados/documentados distinguidos de custos, quotas e overhead medidos |

## Pendências residuais e restrições

O Product Owner aprovou manter o MCP Agent Mail Rust com pesquisa limitada a metadados públicos de identidade, revisão e categoria de licença. O texto fornecido pelo PO é uma licença MIT modificada com cláusula restritiva referente à OpenAI e à Anthropic. A correspondência desse texto com o commit do baseline segue sem confirmação. Os 23 eixos funcionais permanecem como `unverified`, sem penalização competitiva. O escopo exclui acesso ou análise de código, README e materiais restritos, instalação, execução e contato com o mantenedor neste momento. Ver [M01](sources.md#m01) e [M02](sources.md#m02).

O MCP Agents permanece limitado a README e registros públicos, incluindo metadados. O README da revisão fixada declara MIT. O texto integral da licença não foi localizado, e a [issue de esclarecimento](https://github.com/thomaswitt/mcp-agents/issues/13) seguia aberta e sem comentários em 23/12/2026. O PO aprovou consolidar a D02 com esse recorte. Inspeção de código, instalação e testes ficam fora do escopo. Uma eventual ampliação depende de esclarecer quais termos se aplicam à revisão pesquisada e de autorização para ampliar o escopo. Ver [A12](sources.md#a12). Os outros três concorrentes têm texto integral da licença MIT localizado nas revisões fixadas. A pesquisa sobre eles foi documental e estática.

Não foram medidos tokens, CPU, memória, latência, custos, quotas disponíveis, qualidade final, facilidade de uso, recuperação sob falha ou entrega ociosa. Não foram instalados/executados concorrentes, usados serviços pagos adicionais ou realizados experimentos. Uma versão mínima declarada não demonstra suporte a todas as versões posteriores. Não foi determinada a revisão MCP efetivamente negociada por combinação cliente/servidor.

Os adjacentes e suas ambiguidades de identidade/licença permanecem no histórico original, sem nova investigação ou inclusão nos cinco canônicos. ACP/A2A só são mencionados quando diretamente documentados nas fontes permitidas; não se presume interoperabilidade. Remoção completa, retenção/exclusão de todos os dados e enforcement entre projetos continuam parcialmente documentados ou não verificados.

## Avaliação individual dos critérios de aceite

| Critério da issue #5 | Avaliação nesta entrega | Limites da evidência e do aceite |
|---|---|---|
| Cinco identidades com fontes e versões rastreáveis | Cinco repositórios e SHAs completos no registro | O PO aceitou os limites registrados: Mail Rust restrito a metadados e MCP Agents restrito ao README e a registros públicos, com texto integral da licença não localizado |
| Células com os quatro estados e tipo de evidência | Coberto na matriz, com fonte e limite por linha; ausência de evidência não vira ausência de capacidade | Estados descrevem evidência delimitada, sem validação em execução |
| Comportamento atual separado de históricos e alegações não testadas | Coberto para os SHAs fixados; histórico em seção própria; atualização posterior separada | Não é levantamento funcional de todos os HEADs em 22/12; nenhum defeito operacional atual foi reproduzido |
| Incertezas, segurança/licenças e perguntas comparáveis | Coberto na matriz, nas limitações e nas perguntas priorizadas | Protocolo, ambiente e execução continuam sujeitos às issues e autorizações próprias |
| Revisão técnica sem aprovação implícita de funcionalidades/arquitetura | Verificações documentais e revisão consolidada registradas. Aceite documental confirmado pelo PO | Escopo do aceite restrito à entrega D02 e às limitações registradas. A publicação segue para revisão em PR, com a issue #5 aberta |

## Verificações e fronteira de aprovação

A preparação confirmou `main` local em `3bd44c4e0b4dc9a3557983e20cdfd0c5a31fbbf3`, PR #13 integrado e issue #5 aberta. O trabalho usa a branch `research/d02-competitor-matrix`. Foram conferidos o hash do baseline e as fontes utilizadas nas revisões indicadas; nenhuma conclusão herda data de verificação sem registro.

A revisão consolidada por subagente somente leitura não encontrou achados objetivos bloqueantes. A checagem documental passou para sete arquivos UTF-8, 335 links/âncoras locais, 76 IDs únicos de fontes, 115 células (23 eixos por candidato), cinco critérios de aceite e 12 perguntas priorizadas. Os 61 permalinks com linhas tiveram sintaxe de SHA/intervalo conferida; o conteúdo citado foi lido nas frentes de recuperação, sem repetir consultas em massa. `git diff --check` passou, e o histórico permaneceu inalterado. As contagens de estados não constituem pontuação competitiva.

O pacote externo inclui os sete documentos, diff completo e resumo das verificações efetivamente executadas, incluindo integridade e reaplicação do diff sobre a base. Este repositório não define lint, build ou suíte de testes de aplicação; não se instala ferramenta ou concorrente para substituir essas verificações.

O próximo passo é revisar a publicação da D02 em PR. A issue #5 segue aberta e a sequência `#5 → #6 → #7 → #8 → #9` continua vigente. Protocolo, ambiente, experimentos e saída de Discovery exigem aprovações próprias.
