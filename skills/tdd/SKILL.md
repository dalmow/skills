---
name: tdd
description: Desenvolvimento orientado a testes, em qualquer stack. Use ao implementar uma funcionalidade ou corrigir um bug escrevendo o teste primeiro, quando o usuário falar em TDD ou red-green-refactor, ou quando a tdd-loop pedir.
---

# TDD

Um ciclo por comportamento: **red → green → refactor**.

Antes de começar, leia o glossário de domínio e os ADRs da área, se existirem, e siga o
framework e o estilo de teste que o repositório já usa.

## 1. Escolha os seams

**Seam** é a interface pública onde o comportamento é observado sem olhar por dentro. Teste
nos seams, nunca nos detalhes internos.

Antes do primeiro teste, liste os seams e o que cada um cobre. Prefira os que já existem e
o menor número que comprove os critérios de aceite. Com o usuário presente, confirme a
lista. Em fluxo autônomo, derive da spec, registre a escolha e pergunte só se ficar ambíguo.

## 2. Ciclo

1. **Red:** escreva um teste, rode e veja falhar pelo motivo esperado.
2. **Green:** escreva o mínimo de código para passar.
3. **Refactor:** com tudo verde, remova duplicação e melhore nomes, só no que você tocou.
   Rode os testes de novo.

Um comportamento por vez. Não escreva todos os testes antes, nem antecipe o que a spec não
pede.

## 3. O que torna um teste bom

- Descreve comportamento, e sobrevive a um refactor.
- O valor esperado vem de fonte independente (spec, exemplo, literal), nunca recalculado
  como o código calcula.
- Mock só na fronteira do sistema (API externa, relógio, aleatoriedade, às vezes banco e
  disco), imitando o que a dependência real faz.

Exemplos e anti-padrões: [references/testes.md](references/testes.md).

## Bug

Reproduza com um teste que falha antes de corrigir. Se não conseguir reproduzir, pare e
reporte o que tentou.
