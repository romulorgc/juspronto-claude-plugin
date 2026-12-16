---
name: preparar-peca-com-os-autos
description: >-
  Prepara a minuta de uma peça processual ou extrajudicial (entre os 25 tipos conferidos pelo JusPronto, nas áreas cível, trabalhista, família, penal e contratual) a partir dos autos no JusPronto, com cada afirmação de fato ligada à página dos autos, legislação vigente, jurisprudência oficial, prazos e cálculos conferidos antes de gravar. Use quando o advogado pedir "prepare a contestação", "monte a réplica", "minuta de recurso", "redija a apelação" ou "rascunho da manifestação". Grava só uma minuta pendente para o advogado revisar e aprovar no app; nunca protocola.
---

# Preparar uma peça com os autos

Use este fluxo quando o advogado quer um primeiro rascunho de peça apoiado no que os autos dizem. A peça é minuta: quem revisa, aprova e protocola é o advogado.

## Entradas

- Qual processo (número CNJ, número da pasta ou nome do cliente) e qual peça. Os 25 tipos que o JusPronto confere: `CONTESTACAO_TRABALHISTA`, `CONTESTACAO_CIVEL`, `INICIAL_TRABALHISTA`, `INICIAL_CIVEL`, `MANIFESTACAO`, `MANIFESTACAO_LAUDO`, `REPLICA`, `CONTRARRAZOES`, `RECURSO_ORDINARIO`, `APELACAO`, `EMBARGOS_DECLARACAO`, `AGRAVO_PETICAO`, `RECURSO_REVISTA`, `IMPUGNACAO_CALCULOS`, `EMBARGOS_EXECUCAO`, `EMBARGOS_EXECUCAO_TRABALHISTA`, `RAZOES_FINAIS`, `ALIMENTOS`, `GUARDA`, `DIVORCIO`, `RESPOSTA_ACUSACAO`, `PROCURACAO`, `CONTRATO_HONORARIOS`, `NOTIFICACAO_EXTRAJUDICIAL` e `ACORDO`.
- Qual parte o escritório representa, se não estiver clara no cadastro.
- Opcional: os pontos que o advogado já quer priorizar.
- Se faltar o processo ou a peça, pergunte antes de começar. Não escolha por conta própria.

## Passos

1. Ache o processo com `buscar_processos` e guarde o `processoId`. Se vier mais de um resultado, confirme qual é.
2. Chame `dossie_processo` (ou `processo_status`, `detalhe_processo` e `resumo_processo`) para levantar ficha completa, partes, prazos, cobertura dos autos e alertas de atos posteriores. Se a cobertura dos autos for parcial, avise o advogado antes de redigir, porque a peça só pode se apoiar no que foi lido.
3. Chame `dados_para_peca` com o `tipoPeca` adequado à área do processo (e `parteRepresentada`, se precisar). Ele devolve as partes com a fonte de cada dado, os campos faltantes, as peças essenciais a ler, o checklist do tipo e as preferências e peças-modelo do escritório. Os campos faltantes viram PERGUNTA ao advogado, nunca preenchimento de memória. Use as peças-modelo como referência de estilo e tese, nunca como fonte de fatos.
4. Mapeie provas e lacunas com `tabela_probatoria` e leia as peças essenciais com `listar_pecas` (`ordem` igual a "desc" para priorizar os atos recentes), `buscar_autos` (sempre com o `processoId`) e `ler_paginas` (passe `documentoId` ou `pecaId` e `ignorarCopias` true, paginando com `cursorPaginaId` ou `inicio`). Anote o `evidenceId` de cada página de onde sai uma afirmação.
5. Quando a peça depender de prazo ou preliminar de tempestividade, chame `calcular_prazo_processual`. Para conferir a vigência de dispositivos legais citados (e evitar norma revogada), chame `consultar_legislacao`. Para precedentes oficiais, chame `pesquisar_jurisprudencia` e, para teses internas do escritório, `buscar_no_acervo`. Havendo valores atualizados, liquidação ou verbas, chame `calcular_valores_juridicos`.
6. Redija em markdown, seguindo as seções do checklist. Cada afirmação de fato fica na mesma linha do seu `evidenceId`. Nunca conte prazo nem calcule valor de cabeça: use os resultados de `calcular_prazo_processual` e `calcular_valores_juridicos`. Cite lei conferida em `consultar_legislacao` e jurisprudência completa retornada por `pesquisar_jurisprudencia`, `buscar_no_acervo` ou pelos autos.
7. Chame `checar_peca` com todas as afirmações da peça (uma chamada por seção, se for longa). Reescreva ou remova toda afirmação sem suporte e confira de novo. Não entregue peça com afirmação sem suporte.
8. Grave com `salvar_minuta`, repassando as afirmações e todos os `verificationIds` (ou `verificationId`) devolvidos pelo `checar_peca`. Se a ferramenta não estiver disponível nesta conexão, entregue o texto no chat e explique que gravar minuta exige a permissão de minutas na tela de conexão do JusPronto.
9. Devolva o link de revisão e a lista do que ficou faltando (campos pendentes, pontos para o advogado decidir).

## O que não fazer

- Não afirme fato, valor, nome, data ou folha que você não tenha visto no retorno de uma ferramenta.
- Fato determinante faltando (prova essencial, valor da causa, parte incerta, prazo em risco): pare e pergunte ao advogado antes de redigir o trecho.
- Não prometa resultado e não proponha estratégia no lugar do advogado.
- Não protocole nada e não aprove a minuta: a aprovação é humana, no app.

## Saída esperada

A minuta (ou o link da minuta salva), o que foi conferido, as pendências que dependem do advogado e o lembrete de que a revisão final é dele.
