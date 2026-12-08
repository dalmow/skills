---
name: review-pr-loop
description: "Revisa uma PR aberta com $core:review-pr e gera relatórios locais. Corrige, valida e envia achados automaticamente conforme as cores e o limite de ciclos escolhidos. Depois, espera a decisão do usuário para continuar ou encerrar."
---

# Revisão de PR em rodadas

Use quando o usuário pedir revisão e correção iterativas na mesma PR. A configuração define quais achados podem ser corrigidos e enviados automaticamente. Na etapa manual, o usuário autoriza cada novo lote.

## Configure as rodadas automáticas

Aceite uma opção no final da chamada no formato `--<limite><cores>`, com pelo menos uma das partes. O limite vem primeiro e é um inteiro a partir de zero. As letras formam um conjunto, em qualquer ordem, e aceitam maiúsculas ou minúsculas. Use a classificação do relatório de `$core:review-pr`.

- `R` 🔴 vermelho (**BLOQUEIO**)
- `Y` 🟡 amarelo (**AVISO**)
- `G` 🟢 verde (**SUGESTÃO**)

Aplique o padrão a cada parte omitida. O limite é de **3 ciclos automáticos** e a cor é **`R`**. `--3ry` permite até três ciclos para vermelho e amarelo, `--5` permite até cinco ciclos para vermelho e `--yg` permite até três ciclos para amarelo e verde. `--0` começa pela revisão e segue para a decisão manual. Se a opção for inválida ou houver mais de uma, peça ao usuário para corrigir a entrada. Passe apenas a referência da PR e da issue para `$core:review-pr`.

## Identifique a PR

1. Resolva a PR aberta pela URL, pelo número com o repositório ou pelo contexto inequívoco do chat. Para `PR local do workspace`, procure a PR aberta da branch atual. Se o alvo estiver ausente ou ambíguo, pergunte qual é a PR. Leve o ID da issue do Linear para a revisão quando disponível.
2. Registre a URL, a base, o SHA do head remoto, o repositório e a branch do head. Em PRs de forks, confirme que o destino do push pertence ao fork correto. Reutilize um checkout limpo no head da PR ou prepare uma worktree dedicada, preservando alterações e commits locais preexistentes.

## Gere o relatório local

1. Execute `$core:review-pr` para a PR e a issue identificadas. Forneça o checkout limpo no SHA do head quando a chamada aceitar esse contexto e preserve a worktree de correção entre rodadas. Se a invocação direta estiver indisponível ou exigir o fluxo completo até a publicação, carregue o `SKILL.md` da instalação do plugin `core` e execute as etapas de revisão diretamente, com os recursos exigidos pelo plugin. Se a skill ou um recurso obrigatório estiver indisponível, informe o bloqueio.
2. Siga a coleta, o despacho e a verificação de cobertura até obter `REVIEW_DONE` com cobertura completa. Aplique `COMMENT-FORMAT.md` para obter a severidade e preparar o relatório local. Encerre antes de `Awaiting you` e das perguntas de publicação, e execute a limpeza prevista para uma revisão encerrada sem publicar. Use os achados no Markdown local e no chat. As operações remotas deste loop se limitam a consultar a PR e seus refs e a enviar os commits de correção autorizados.
3. Confirme que o head remoto corresponde ao SHA revisado. Se mudou, obtenha um relatório do head atual antes de usar os achados. Em caso de falha ou cobertura incompleta, reporte o bloqueio e aguarde uma forma de obter a revisão completa.
4. Salve um Markdown por rodada fora da worktree, no diretório indicado pelo usuário ou em um diretório temporário dedicado à sessão. Registre PR, rodada, SHA revisado, conclusão e achados numerados com a severidade de origem, arquivo e linha quando houver, problema, impacto e sugestão. Preserve os relatórios entre rodadas e inclua o caminho ao mostrar o resumo no chat.

## Escolha o lote automático

1. Comece com zero ciclos automáticos concluídos. Depois de cada relatório válido, compare o contador com o limite antes de selecionar qualquer correção. Se o limite foi atingido, passe a **Aguarde a decisão do usuário** com o relatório atual.
2. Se houver ciclos disponíveis, filtre os achados pelas cores configuradas. Preserve no relatório os achados fora do filtro e as decisões já registradas pelo usuário. Passe a **Corrija e envie** com um lote dos achados elegíveis. Se o relatório estiver limpo ou nenhuma correção elegível puder avançar, passe a **Aguarde a decisão do usuário**.

## Corrija e envie

1. Confirme os achados no código e aplique as correções do lote automático ou do lote autorizado pelo usuário. Exclua dos lotes por cor os achados já aceitos ou adiados, salvo se o usuário os reabrir explicitamente. Registre falsos positivos com evidência. Quando uma correção exigir uma decisão de produto ou ampliar o escopo, inclua esse ponto na próxima decisão do usuário e prossiga com as correções autorizadas que forem independentes.
2. Revise o diff das correções, execute as verificações pertinentes do projeto e registre os resultados. Resolva falhas causadas pelas mudanças antes de avançar. Sem mudanças validadas, passe à decisão do usuário e apresente o motivo, incluindo qualquer bloqueio.
3. Confirme que o head remoto ainda é o revisado. Faça commit apenas das correções e use push normal para a branch exata do head. Confirme no GitHub que o novo SHA é o head da PR. Se o push falhar, verifique se o commit chegou antes de tentar de novo. Se o head tiver avançado, preserve as mudanças locais e obtenha uma revisão atualizada antes de continuar. Reaplique o filtro por cores na etapa automática. Na etapa manual, reconfirme a seleção se os achados mudarem. Se a divergência impedir o avanço seguro, apresente o bloqueio com o estado local e remoto.
4. Conte um ciclo por lote automático com push confirmado. Após cada push confirmado, revise a PR inteira no novo SHA e salve o relatório. Se o lote foi automático, retome **Escolha o lote automático** com o contador atualizado. Se o lote foi manual, volte a **Aguarde a decisão do usuário**. Com `--3ry`, se as três primeiras revisões gerarem correções, o quarto relatório vai para decisão manual.

## Aguarde a decisão do usuário

1. Informe o link da PR, o SHA revisado, o caminho do relatório, os ciclos automáticos usados e o limite, as cores escolhidas, os commits enviados e a validação. Mostre os achados que permanecem ou surgiram e as correções bloqueadas que ainda exigem decisão.
2. Se houver correções executáveis nas cores configuradas, ofereça mais um lote nessas cores. Ofereça também a seleção de achados específicos ou a confirmação de que a PR está alinhada e pronta para review. Quando uma correção depender de uma decisão, pergunte pela decisão concreta. Se o relatório estiver limpo, peça a confirmação de encerramento. Aguarde uma autorização clara antes de iniciar outra correção.
3. Cada autorização manual vale para um único lote. Use as cores configuradas quando o usuário aceitar a proposta de mais um lote nessas cores. Use a numeração ou o escopo explícito quando ele escolher os achados. Retome **Corrija e envie** e mantenha a decisão manual após o próximo relatório. Registre os pontos aceitos ou adiados. Se o usuário solicitar pausa ou uma dependência impedir o avanço, resuma o estado, incluindo eventual commit local pendente de push.
4. Conclua no chat após o usuário confirmar explicitamente que a PR está alinhada e pronta para review e verificar que a decisão ainda corresponde ao head. Se o head tiver mudado, apresente um novo relatório antes de pedir a confirmação. No resumo final, inclua o link da PR, o SHA da última revisão, os relatórios e os achados remanescentes com o status de cada um.
