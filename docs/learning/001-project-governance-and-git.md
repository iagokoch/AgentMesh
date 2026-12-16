# 001 — Governança do projeto e Git

Objetivo: explicar como o trabalho local chega à `main` do AgentMesh, como verificar a autorização de uma operação e como a licença afeta a colaboração. Atividade proposta. A compreensão será registrada após participação efetiva de Iago.

## Git e GitHub

| Conceito | Explicação e exemplo no AgentMesh |
|---|---|
| Git e GitHub | Git registra o histórico do repositório. GitHub hospeda uma cópia e oferece PRs, issues e regras de acesso. O Git local pode consultar um commit mesmo sem acesso ao Project no GitHub. |
| Branch e commit | Uma branch é uma referência móvel a um commit. Um commit registra o estado preparado no índice e aponta para seus pais. A branch documental partiu de `6ff6edab`. Neste fluxo, só as alterações preparadas para o commit entram no histórico. |
| Fetch e pull | `git fetch` baixa objetos e atualiza referências de acompanhamento como `origin/main`, sem integrar mudanças à branch atual. `git pull` obtém dados e tenta integrá-los conforme a configuração ou opção escolhida. O AgentMesh compara o HEAD local com o commit remoto antes de criar uma branch. |
| Fast-forward | Se o commit atual é ancestral do destino, a referência pode avançar sem criar commit de merge. Uma cópia local da `main` sem commits próprios pode avançar assim após a publicação de um PR. |
| Pull request | Pedido de revisão e integração entre branches no GitHub. O [PR #1](https://github.com/iagokoch/AgentMesh/pull/1) reúne a justificativa e o histórico da atualização inicial do contexto. |
| Merge commit e squash merge | Um merge commit registra os pais das duas linhas integradas, como [6ff6edab](https://github.com/iagokoch/AgentMesh/commit/6ff6edabf7ffe2742ea79c8888eccfe2fca77aa6). Squash reúne o conteúdo da alteração em um commit na branch de destino. O padrão aprovado é squash manual. |
| Proteção de branch | Regras do GitHub limitam alterações na branch compartilhada. [Protect main](https://github.com/iagokoch/AgentMesh/rules/29706170) exige PR e bloqueia exclusão e force push. A aprovação do mantenedor continua exigida pela política do projeto. |

## Trabalho, acesso e licença

| Conceito | Explicação e exemplo no AgentMesh |
|---|---|
| Issues e milestones | Issues registram trabalho e critérios de aceite. Milestones agrupam entregas relacionadas. A [issue #6](https://github.com/iagokoch/AgentMesh/issues/6) pertence à [Discovery](https://github.com/iagokoch/AgentMesh/milestone/1). |
| GitHub Projects | O quadro acompanha o trabalho por campos como Status, Priority e Effort. No AgentMesh, o milestone pertence à issue e aparece no Project. O status In progress informa andamento. A aprovação do escopo segue a governança. |
| Autenticação e autorização | Autenticação identifica qual conta a CLI usa. Autorização determina o que essa conta pode fazer. Na publicação do backlog também foi necessário obter aprovação específica para que a CLI acessasse a sessão autenticada fora do sandbox. |
| Menor privilégio | Use apenas o acesso necessário à tarefa. Ler uma issue pública tem requisitos diferentes de alterar um item de um Project privado. A autorização para organizar o backlog cobre as operações daquele escopo. |
| Repositório público e open source | A visibilidade pública facilita a leitura. A licença estabelece as permissões de uso, modificação e redistribuição. A escolha da Apache 2.0 pelo AgentMesh foi registrada separadamente da publicação do LICENSE. |
| Apache License 2.0 | Permite copiar, modificar e redistribuir sob condições, com concessão limitada de patentes. A redistribuição exige preservar os avisos aplicáveis, fornecer a licença e indicar arquivos modificados. A licença trata ainda de garantias, responsabilidade e marcas. Veja [GOV-001](../PROJECT_CONTEXT.md#gov-001--apache-license-20) e o [texto oficial](https://www.apache.org/licenses/LICENSE-2.0.txt). |

## Exercícios seguros, sem IA

1. Rode `git status --short --branch` e `git log -1 --format="%h %p %s"`. Explique o que o HEAD representa e identifique os pais do commit mostrado.
2. Desenhe uma branch com dois commits e uma `main` que avançou em paralelo. Em papel, represente o resultado de merge commit e squash merge.
3. Abra o PR #1 e a issue #6 em modo de leitura. Identifique onde encontrar evidência de integração, critérios de aceite e milestone.
4. Compare o apêndice da licença oficial com o LICENSE local. Liste quais informações de titularidade ainda precisam de confirmação e quais avisos você procuraria antes de distribuir uma dependência.

## Perguntas de entrevista

1. Quando um fast-forward é possível e como você confirmaria isso antes de integrar?
2. O que cada estratégia de merge preserva no histórico e quando você escolheria cada uma?
3. Como você diagnosticaria uma CLI que lê uma issue pública, mas recebe HTTP 403 ao escrever?
4. Como você aplicaria menor privilégio a um workflow que testa PRs de forks?
5. Quais permissões a Apache 2.0 concede e o que você verificaria antes de redistribuir uma versão modificada?

Para estudar, consulte [Pro Git](https://git-scm.com/book/en/v2) e a [FAQ de licenciamento da Apache Software Foundation](https://www.apache.org/foundation/license-faq.html).
