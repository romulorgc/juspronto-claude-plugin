---
name: tabela-probatoria
description: >-
  Constrói uma matriz probatória estruturada cruzando pedidos, teses e fatos controvertidos com as peças importadas nos autos, cada evidenceId verificável e as lacunas documentais ou de OCR. Use quando o advogado pedir "monte a tabela probatória", "quais provas temos para cada pedido?", "onde estão as lacunas dos autos?" ou antes de contestar, replicar, recorrer ou fazer memoriais. Só leitura.
---

# Tabela probatoria

Use este fluxo para transformar os autos em uma tabela comparativa auditável (estilo matriz probatória), apontando o que está comprovado por documento e o que está sem suporte ou ilegível.

## Entradas

- Processo alvo (CNJ, pasta ou nome do cliente). Se faltar, pergunte antes de começar.
- Opcional: lista de temas, pedidos ou teses específicas a auditar.

## Passos

1. Localize o processo com `buscar_processos` e confirme o `processoId`.
2. Chame `tabela_probatoria` passando `processoId` (e opcionalmente `temas` ou `limitePecas`) para obter em uma única chamada a cobertura OCR dos autos, cada peça indexada cruzada com seus `evidenceId`s reais, o resumo factual, o status de provas, prazos abertos, decisões recentes e a lista de lacunas críticas (ausência de autos, procuração, contestação, laudo, páginas sem OCR e atos posteriores aos autos).
3. Se precisar do checklist estrutural de um tipo específico (`CONTESTACAO_TRABALHISTA`, `REPLICA`, `MANIFESTACAO` ou `RAZOES_FINAIS`), complemente com `dados_para_peca`.
4. Para conferir na íntegra as passagens apontadas pela matriz ou validar citações exatas antes de concluir, leia os trechos com `ler_paginas` ou `resolver_citacao` (e `buscar_autos` para buscas complementares).
5. Apresente a matriz em tabela Markdown com colunas claras: Tese ou Pedido, Peça / Documento, Trecho / Fato Provado, Citação (`evidenceId`) e Status ou Lacuna.

## O que não fazer

- Não preencha nenhuma célula da matriz sem ter lido o trecho correspondente via ferramenta.
- Não marque um fato como comprovado se a página estiver sem OCR ou fora da peça indicada.
- Não omita lacunas críticas ou movimentações mais recentes que os autos importados.
- Não grave minuta nem altere o cadastro durante a montagem da matriz.

## Saída esperada

Tabela probatória estruturada em Markdown, seguida de um quadro curto de lacunas críticas prioritárias e recomendações práticas de complementação documental para o advogado.
