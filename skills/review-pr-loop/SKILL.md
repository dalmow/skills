---
name: review-pr-loop
description: "Conduz rodadas de revisão e correção de uma PR aberta com $core:review-pr e relatório local. Corrige bloqueios da primeira revisão, valida, commita e faz push. Nas rodadas seguintes, espera o usuário escolher os achados ou confirmar que a PR está pronta para review."
---

# Revisão de PR em rodadas

Use quando o usuário pedir revisão e correção iterativas na mesma PR. O pedido autoriza corrigir os bloqueios confirmados da primeira revisão e enviar os respectivos commits à branch da PR. Nas rodadas seguintes, a escolha do usuário delimita as correções autorizadas.

## Identifique a PR

1. Resolva a PR aberta pela URL, pelo número com o repositório ou pelo contexto inequívoco do chat. Se houver mais de uma candidata, pergunte qual é a PR. Leve o ID da issue do Linear para a revisão quando disponível.
2. Registre a URL, a base, o SHA do head remoto, o repositório e a branch do head. Em PRs de forks, confirme que o destino do push pertence ao fork correto. Reutilize um checkout limpo no head da PR ou prepare uma worktree dedicada, preservando alterações e commits locais preexistentes.

## Gere o relatório local

1. Execute `$core:review-pr` para a PR e a issue identificadas. Forneça o checkout limpo no SHA do head quando a chamada aceitar esse contexto e preserve a worktree de correção entre rodadas. Se a invocação direta estiver indisponível ou exigir o fluxo completo até a publicação, carregue o `SKILL.md` da instalação do plugin `core` e execute as etapas de revisão diretamente, com os recursos exigidos pelo plugin. Se a skill ou um recurso obrigatório estiver indisponível, informe o bloqueio.
2. Siga a coleta, o despacho e a verificação de cobertura até obter `REVIEW_DONE` com cobertura completa. Aplique `COMMENT-FORMAT.md` para obter a severidade e preparar o relatório local. Encerre antes de `Awaiting you` e das perguntas de publicação, e execute a limpeza prevista para uma revisão encerrada sem publicar. Use os achados no Markdown local e no chat. As operações remotas deste loop se limitam a consultar a PR e seus refs e a enviar os commits de correção autorizados.
3. Confirme que o head remoto corresponde ao SHA revisado. Se mudou, obtenha um relatório do head atual antes de usar os achados. Em caso de falha ou cobertura incompleta, reporte o bloqueio e aguarde uma forma de obter a revisão completa.
4. Salve um Markdown por rodada fora da worktree, no diretório indicado pelo usuário ou em um diretório temporário dedicado à sessão. Registre PR, rodada, SHA revisado, conclusão e achados numerados com a severidade de origem, arquivo e linha quando houver, problema, impacto e sugestão. Preserve os relatórios entre rodadas e inclua o caminho ao mostrar o resumo no chat.

## Corrija e envie

1. Na primeira revisão válida, confirme os achados no código e corrija automaticamente os classificados como 🔴 **BLOQUEIO** pela `core:review-pr`. Nas revisões seguintes, corrija os achados selecionados pelo usuário, pela numeração ou pelo escopo autorizado. Registre falsos positivos com evidência. Quando uma correção exigir uma decisão de produto ou ampliar o escopo, inclua esse ponto na próxima decisão do usuário e prossiga com as correções autorizadas que forem independentes.
2. Revise o diff das correções, execute as verificações pertinentes do projeto e registre os resultados. Resolva falhas causadas pelas mudanças antes de avançar. Sem mudanças validadas, passe à decisão do usuário e apresente o motivo, incluindo qualquer bloqueio.
3. Confirme que o head remoto ainda é o revisado. Faça commit apenas das correções e use push normal para a branch exata do head. Confirme no GitHub que o novo SHA é o head da PR. Se o push falhar, verifique se o commit chegou antes de tentar de novo. Se o head tiver avançado, preserve as mudanças locais e obtenha uma revisão atualizada antes de continuar. Quando os achados mudarem, reconfirme a seleção para as rodadas após a primeira correção. Se a divergência impedir o avanço seguro, apresente o bloqueio com o estado local e remoto.
4. Após cada push confirmado, execute novamente a seção **Gere o relatório local** para revisar a PR inteira no novo SHA e então passe à decisão do usuário. Se a primeira revisão já permitir a decisão sem correções, use o relatório disponível.

## Aguarde a decisão do usuário

1. Informe o link da PR, o SHA revisado, o caminho do relatório, os commits enviados, a validação e os achados que permanecem ou surgiram. Identifique também correções bloqueadas que ainda exigem decisão.
2. Pergunte quais achados o usuário quer corrigir, se quer todos os pontos ou se considera a PR alinhada e pronta para review. Se o relatório estiver sem achados, peça a confirmação de encerramento. Aguarde a resposta antes de iniciar outra correção. Uma decisão ambígua mantém a rodada em aberto.
3. Com a seleção do usuário, retome **Corrija e envie**. Se ele adiar ou aceitar algum ponto, registre a decisão e mantenha o status desse achado nas próximas rodadas. Se solicitar pausa ou se uma dependência impedir o avanço, resuma o estado, incluindo eventual commit local ainda pendente de push.
4. Conclua no chat após o usuário confirmar explicitamente que a PR está alinhada e pronta para review e verificar que a decisão ainda corresponde ao head. Se o head tiver mudado, apresente um novo relatório antes de pedir a confirmação. No resumo final, inclua o link da PR, o SHA da última revisão, os relatórios e os achados remanescentes com o status de cada um.
