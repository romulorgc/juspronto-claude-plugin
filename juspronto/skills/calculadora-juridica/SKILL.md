---
name: calculadora-juridica
description: >-
  Executa cálculos judiciais determinísticos com índices oficiais do Banco Central (IPCA, INPC, IGPM, SELIC, Taxa Legal da Lei 14.905/2024), multa e honorários do art. 523 §1º e art. 85 do CPC, verbas trabalhistas/FGTS e prescrição, entregando memória de cálculo auditável pronta para petição. Use quando o advogado pedir "atualize esse valor", "calcule o cumprimento de sentença", "faça a memória de cálculo", "confira a liquidação" ou precisar de qualquer conta jurídica com precisão sem conta de cabeça.
---

# Calculadora jurídica determinística

Use este fluxo sempre que uma petição, acordo, impugnação aos cálculos ou cumprimento de sentença envolver atualização monetária, juros, multas, honorários, verbas trabalhistas ou conferência de prescrição. Jamais faça conta de cabeça em texto jurídico.

## Entradas

- Processo alvo (número CNJ, pasta ou nome do cliente), ou parâmetros explícitos fornecidos pelo advogado (valor principal, data de início, data de corte, índice de correção, juros e eventuais multas ou honorários).
- Critérios definidos no título executivo, sentença, acórdão ou contrato. Se faltar data-base, índice ou termo inicial dos juros, pergunte antes de calcular.

## Passos

1. Se houver processo no JusPronto, localize-o com `buscar_processos` e chame `dossie_processo` para confirmar valor da causa, tribunal, matéria, peças disponíveis e decisões recentes.
2. Quando o cálculo depender de sentença, acórdão, acordo ou planilha impugnada nos autos, localize a peça com `buscar_autos` e leia o dispositivo integral com `ler_paginas`, anotando o `evidenceId` exato de cada valor, data-base, índice e termo inicial de juros.
3. Chame `calcular_valores_juridicos` informando o tipo de cálculo e os parâmetros exatos extraídos dos autos ou informados pelo advogado (índices oficiais do Banco Central, regime da Lei 14.905/2024 com IPCA e Taxa Legal, multa de 10% e honorários de 10% do CPC art. 523 §1º, honorários sucumbenciais do CPC art. 85, verbas trabalhistas/FGTS ou verificação prescricional).
4. Confira se a ferramenta retornou avisos sobre série oficial do Banco Central, data de corte, pro rata ou premissas aplicadas. Se algum parâmetro estiver ausente ou ambíguo no dispositivo judicial, apresente o cenário exato e peça definição ao advogado.
5. Estruture a Memória de Cálculo pronta para colar na petição: quadro-resumo do total atualizado, tabela discriminada por verba/período, fórmula e índices aplicados, base legal e vínculo de cada parâmetro com o respectivo `evidenceId`.
6. Se o cálculo integrar uma peça em redação, valide as afirmações fáticas e valores com `checar_peca` antes de gravar a minuta com `salvar_minuta`.

## O que não fazer

- Nunca calcule correção monetária, juros compostos, Taxa Legal, SELIC, FGTS ou multa de 10% de cabeça ou por estimativa.
- Não invente taxa, índice do Banco Central, data de trânsito em julgado, data de citação ou valor principal que não conste nos autos ou na orientação do advogado.
- Não substitua o critério fixado na coisa julgada por outro índice sem apontar expressamente a divergência ao advogado.
- Não aprove minuta, não lance cobrança financeira e não protocole petição nesta rotina.

## Saída esperada

Memória de Cálculo completa e auditável em Markdown pronta para inserção na petição, contendo tabela discriminada, parâmetros utilizados, origem dos índices oficiais, referência ao `evidenceId` do dispositivo judicial e eventuais ressalvas para conferência final do advogado.
