---
name: tdd-loop
description: Executa issues do Linear do início até a PR aberta, em loop autônomo de TDD, verificação e revisão com critérios de parada. Use quando o usuário pedir para implementar uma ou mais issues.
---

# tdd-loop

Loop: **contrato → implementar → verificar → revisar → corrigir**, até cumprir a condição
de saída ou bater um limite.

Usa as skills `tdd` e `revisar-codigo` deste plugin.

## Autonomia

- Antes de perguntar, tente responder pela issue, pelo código e pelas convenções. Pergunte
  quando a dúvida restar.
- Decisões tomadas sozinho seguem o padrão do repositório e vão para a descrição da PR.
- Correções da revisão e abertura da PR não pedem confirmação.

## Orquestração (agente principal)

Para cada issue:

1. Leia no Linear título, descrição, critérios de aceite, dependências e `gitBranchName`.
2. Crie uma worktree a partir da branch principal atualizada, com o `gitBranchName` ou
   `<ID>-<slug>`.
3. Dispare um sub-agente de implementação nessa worktree, com o conteúdo da issue e estas
   instruções.
4. Issues independentes rodam em paralelo. Se uma depende de outra, comece só depois que a
   dependência terminar, partindo da branch dela e usando essa branch como base da PR.
   Dependência que terminou bloqueada ou com red bloqueia as que vêm depois.
5. No fim, reporte por issue: link da PR, ciclos e pendências.

Se um sub-agente não puder disparar outro, o principal dispara os revisores e devolve o
relatório para um novo sub-agente de implementação.

## 1. Contrato

Antes de codar, mova a issue para **Em progresso** e crie `.loop/<ID>.md` na worktree. Crie
também `.loop/.gitignore` com `*`, para o estado nunca ser commitado.

```markdown
# <ID>: <título>
Base: <branch>
Checks: <comandos de teste, lint, typecheck e build>
Ciclo: 0

## Critérios de aceite
- [ ] C1: <critério> → prova: <teste ou verificação> (seam: <onde>)

## Achados
| ID | cor | status | ciclos tentados | resumo |

## Red + yellow abertos por revisão
```

- Descubra os checks no próprio repositório (README, manifestos, CI). Rode-os antes de
  mudar qualquer coisa e anote o que já falhava. Essas falhas não contam contra a issue,
  mas vão para a PR.
- Se um critério não for verificável, ou a issue não tiver critérios, pergunte. Sem
  resposta, escreva a interpretação no contrato e na PR.

Atualize o arquivo a cada passo. Se o trabalho for retomado, comece por ele.

## 2. Implementar

Siga a skill `tdd`, um critério por vez. Atualize a documentação afetada.

## 3. Verificar

Rode todos os checks. No máximo **3 tentativas** de correção por rodada.

Para ficar verde, **nunca** apague ou pule teste, afrouxe asserção, silencie lint ou tipo,
nem mude a configuração dos checks.

Passou (fora as falhas que já existiam): faça commit local (`feat(<ID>): ...`, ou `fix(<ID>): revisão #N`) e marque os
critérios comprovados. Não passou: vá para **Saída bloqueada**.

## 4. Revisar

Mova a issue para **Em revisão** (ela não volta mais para Em progresso).

Dispare um sub-agente **novo** com a skill `revisar-codigo`, passando só a base, a issue, o
contrato e os achados anteriores. Não passe a sua explicação do que fez. Registre os
achados e o total de red + yellow abertos.

## 5. Decidir

Nesta ordem:

1. Sem red nem yellow e todos os critérios comprovados → **PR**.
2. Um mesmo achado continua aberto depois de 2 correções → **PR** com pendências.
3. Já houve 5 ciclos → **PR** com pendências.
4. Já houve 3 ou mais ciclos e o total de red + yellow não caiu em relação à revisão
   anterior → **PR** com pendências.
5. Senão, novo ciclo: corrija todos os red e yellow com `tdd` (comportamento errado ganha
   primeiro um teste que falha), volte ao passo 3 e depois ao 4.

Um critério sem prova conta como red. Um ciclo é uma correção seguida de revisão; a revisão
inicial não conta. Green não abre ciclo.

Se um achado estiver errado, registre como `contestado` com a evidência e passe ao próximo
revisor. Se ele concordar, sai da conta.

## 6. PR

Push da branch e abra a PR:

- **Pronta para review** se o loop terminou limpo ou só com yellow.
- **Draft** se restou red ou critério sem prova.

Título `[<ID>] <título>`. Descrição: resumo, link da issue, critérios com as provas, como
testar, decisões, ciclos, pendências por cor e falhas que já existiam.

Se o mesmo tipo de problema apareceu mais de uma vez, inclua uma **sugestão de regra** para
as instruções do projeto (`CLAUDE.md` ou `AGENTS.md`). Só sugira, não edite.

Não altere o status da issue ao abrir a PR.

## Saída bloqueada

Se os checks não passam, ou falta acesso, ferramenta ou decisão que só o usuário pode dar:
não faça commit quebrado nem abra PR. Mantenha a worktree, anote o bloqueio no contrato e
reporte o que falhou, o que foi tentado e o que você precisa.
