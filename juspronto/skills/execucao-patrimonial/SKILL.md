---
name: execucao-patrimonial
description: >-
  Audita execuções e cumprimentos de sentença parados, monitora risco de prescrição intercorrente (CPC art. 921 e CLT art. 11-A), atualiza o crédito pelo Banco Central e prepara a próxima petição de busca patrimonial na escada de medidas (SISBAJUD Teimosinha, RENAJUD, INFOJUD, SNIPER e IDPJ). Use quando o advogado pedir "destrave essa execução", "audite execuções paradas", "qual a próxima medida patrimonial?", "verifique prescrição intercorrente" ou "peça SISBAJUD teimosinha / RENAJUD / IDPJ".
---

# Execução patrimonial e prevenção de prescrição intercorrente

Use este fluxo para tirar execuções da inércia, impedir a consumação de prescrição intercorrente e fundamentar o próximo pedido de constrição ou investigação patrimonial com base no histórico real dos autos.

## Entradas

- Processo em fase de execução ou cumprimento de sentença (número CNJ, pasta ou nome do cliente).
- Opcional: informações patrimoniais conhecidas sobre o devedor (sócios, grupo econômico, bens ou fraudes suspeitas) e valor de referência do crédito.

## Passos

1. Localize o processo com `buscar_processos` e chame `dossie_processo` para conferir situação atual, último andamento, partes executadas, prazos abertos e cobertura dos autos importados.
2. Chame `auditar_execucao_patrimonial` com o `processoId` para diagnosticar tempo de paralisação, risco de prescrição intercorrente (CPC art. 921 §§1º a 5º e CLT art. 11-A), medidas constritivas já tentadas nos autos e a próxima etapa recomendada na escada patrimonial.
3. Confira nos autos o histórico das tentativas anteriores com `buscar_autos` e `ler_paginas` (buscando resultados de bloqueios, certidões negativas de oficial de justiça, despachos de suspensão e decisões sobre penhora), guardando o `evidenceId` de cada tentativa infrutífera.
4. Chame `calcular_valores_juridicos` para atualizar o débito exequendo com índices oficiais do Banco Central, multa de 10% e honorários de 10% do CPC art. 523 §1º (ou critérios do título trabalhista/cível), gerando a Memória de Cálculo atualizada para instruir o pedido. Quando houver dúvida sobre regra legal aplicável à penhora, prescrição intercorrente ou juros da Lei 14.905/2024, confirme a norma vigente em `consultar_legislacao`.
5. Defina com o advogado o próximo degrau adequado da escada patrimonial, evitando requerimentos repetitivos sem fato novo:
   - Degrau 1: SISBAJUD com reiteração programada (Teimosinha) e pesquisa de ativos financeiros.
   - Degrau 2: RENAJUD (restrição de transferência, licenciamento e circulação de veículos).
   - Degrau 3: INFOJUD (declarações fiscais, bens e direitos) e pesquisa imobiliária (SREI/CNIB).
   - Degrau 4: SNIPER e investigação de vínculos societários, faturamento, recebíveis ou penhora no rosto dos autos.
   - Degrau 5: Incidente de desconsideração da personalidade jurídica (IDPJ, CPC arts. 133 a 137) ou reconhecimento de grupo econômico/sucessão, quando houver indícios concretos documentados nos autos.
6. Se o advogado pedir a petição de impulso ou de medida patrimonial, chame `dados_para_peca` com `tipoPeca` igual a `MANIFESTACAO`, redija o requerimento citando cada tentativa anterior pelo `evidenceId` e anexando a Memória de Cálculo, valide com `checar_peca` e salve a minuta com `salvar_minuta`.

## O que não fazer

- Não peça medida constritiva já deferida e pendente de cumprimento sem verificar os últimos andamentos e peças dos autos.
- Não afirme indício de fraude à execução, confusão patrimonial ou desvio de finalidade para IDPJ sem apontar o fato concreto e o `evidenceId` correspondente.
- Não atualize o valor da execução de cabeça; use sempre `calcular_valores_juridicos`.
- Não protocole a petição nem aprove a minuta no lugar do advogado.

## Saída esperada

Diagnóstico completo da execução com: alerta de risco de prescrição intercorrente (com datas dos autos), linha do tempo das medidas patrimoniais já tentadas (`evidenceId`), valor atualizado do crédito, recomendação da próxima medida na escada patrimonial e, quando solicitado, minuta conferida e salva para revisão do advogado.
