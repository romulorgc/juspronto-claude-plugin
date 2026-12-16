---
name: revisar-pasta
description: >-
  Faz a revisão de uma pasta (processo) do escritório: confere o cadastro, se os autos estão completos, os prazos abertos e as últimas movimentações, e aponta o que está faltando ou inconsistente. Use quando o advogado pedir "revisa essa pasta", "como está esse processo?", "o que falta nesse caso?" ou antes de uma audiência ou reunião com o cliente. Só leitura: aponta, não corrige.
---

# Revisar uma pasta

Use este fluxo para o advogado ter, numa resposta, o estado real de um processo e a lista do que precisa da atenção dele.

## Entradas

- Qual processo: número CNJ, número da pasta ou nome do cliente. Se faltar, pergunte antes de buscar. Não escolha um processo por conta própria.

## Passos

1. Ache o processo com `buscar_processos` e guarde o `processoId`. Se vier mais de um resultado, mostre as opções e peça a escolha.
2. Chame `dossie_processo` para obter cadastro, partes, polo, cliente, advogado responsável, matéria, situação, cobertura dos autos, prazos, intimações e resumo em cache (se precisar aprofundar algum bloco, complemente com `detalhe_processo`, `processo_status` e `resumo_processo`). Se a cobertura for parcial ou `atualizado` for falso, diga isso logo no começo da resposta, porque limita tudo o que vem depois.
3. Chame `listar_prazos` com o `processoId` para conferir prazos abertos, atrasados e próximos. Se houver intimação recente com dúvida sobre termo inicial ou data fatal, use `calcular_prazo_processual` para conferir de forma determinística.
4. Chame `ultimas_movimentacoes` com o `processoId` (por exemplo, `desdeDias` 30), `linha_do_tempo` para visão cronológica completa e `tabela_probatoria` para enxergar rapidamente documentos essenciais e lacunas de prova.
5. Se o advogado pedir para localizar um documento ou fato, use `listar_pecas` (`ordem` igual a "desc") e `buscar_autos`; para citar, `ler_paginas` com `documentoId` ou `pecaId`.

## O que não fazer

- Não corrija cadastro, não dê baixa em prazo e não grave resumo. A rotina só aponta. Qualquer alteração é um novo pedido, confirmado pelo advogado.
- Não afirme nada que os autos não mostrem. Se a cobertura é parcial, ausência de um fato nos autos disponíveis não prova que ele não exista.
- Não conte prazo de cabeça. Use o que `listar_prazos` e `calcular_prazo_processual` devolveram.
- Ao citar um trecho dos autos, cite a página e a peça lidas. Não invente número de folha.

## Saída esperada

Um relatório curto com: cobertura dos autos, cadastro (o que está ok e o que falta), prazos (atrasados, próximos), últimas movimentações e uma lista final "para o advogado decidir". A revisão final é do advogado.
