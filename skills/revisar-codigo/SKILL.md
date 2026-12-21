---
name: revisar-codigo
description: Revisa as mudanças de uma branch contra a base em dois eixos, spec e código (padrões, testes, segurança, SOLID/DRY), e classifica cada achado como red, yellow ou green. Use para revisar uma branch ou trabalho em andamento, ou quando a tdd-loop pedir.
---

# Revisão de código

Só leia e reporte. **Não altere o código.**

## Entradas

- **Base:** branch ou commit de comparação. Se não vier, pergunte.
- **Spec:** issue, critérios de aceite ou arquivo. Se não houver, avise que o eixo Spec não
  foi avaliado.
- **Achados anteriores** (opcional): lista com ID, cor e status.

Confirme que a base existe e que o diff não está vazio:
`git diff --merge-base <base>`, mais os arquivos de
`git ls-files --others --exclude-standard`.

## Dois eixos

Rode um sub-agente por eixo, com contexto limpo, para um não contaminar o outro. Se não for
possível, faça os dois em sequência.

**Spec**
- Requisito faltando, parcial ou implementado errado.
- Comportamento que ninguém pediu.
- Critério de aceite sem teste ou outra prova.

**Código**
- Padrões documentados no repositório, que vencem qualquer heurística abaixo.
- Bugs e casos de borda.
- Segurança: entrada não validada, injeção, autorização ausente, segredo ou dado sensível
  exposto.
- Testes: acoplados à implementação, tautológicos, pulados ou enfraquecidos.
- Design (SOLID, DRY): duplicação, nome que não diz o que é, mudança espalhada por vários
  arquivos, abstração para necessidade que não existe.
- Documentação que o diff deixou desatualizada.

Ignore o que lint e formatter já cobrem.

## Cores

- 🔴 **red:** critério de aceite não atendido, bug, falha de segurança, perda de dados ou
  teste burlado.
- 🟡 **yellow:** risco concreto que deve sair antes do merge (padrão documentado violado,
  caso de borda sem teste, duplicação relevante, documentação errada).
- 🟢 **green:** sugestão, preferência ou smell sem impacto claro.

Na dúvida entre yellow e green: sem dizer o que pode dar errado, é green.

## Saída

Separe por eixo. Para cada achado: ID (`R1`, `R2`...), cor, `arquivo:linha`, problema,
impacto e sugestão. Termine com o total por cor.

Com achados anteriores, primeiro diga de cada um se foi **resolvido** ou segue **aberto**,
mantendo o ID. Depois procure problemas novos no diff completo, com IDs novos.
