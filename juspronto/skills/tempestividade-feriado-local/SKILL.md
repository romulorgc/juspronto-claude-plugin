---
name: tempestividade-feriado-local
description: >-
  Audita tempestividade processual cruzando DJEN, Portal e Domicílio Judicial Eletrônico (DJE), aplica a data fatal mais cedo em duplicidade (STJ EAREsp 1.663.952), alerta sobre multa de 5% em citação eletrônica (CPC art. 246) e gera a seção DA TEMPESTIVIDADE com comprovação de feriado local do CPC art. 1.003 §6º. Use quando o advogado pedir "confira a tempestividade", "tem feriado local nesse prazo?", "redija DA TEMPESTIVIDADE", "citação no DJE dá multa?" ou "qual data vale entre DJEN e Portal?".
---

# Tempestividade, DJE e feriado local (CPC art. 1.003 §6º)

Use este fluxo para eliminar qualquer risco de intempestividade recursal ou perda de prazo por divergência entre DJEN, Portal do Tribunal e Domicílio Judicial Eletrônico (DJE), ou por falta de comprovação documental de feriado local no ato da interposição.

## Entradas

- Processo alvo (número CNJ, pasta ou nome do cliente) e o prazo, recurso ou intimação a conferir.
- Opcional: informações sobre feriado estadual, municipal, portaria de suspensão ou indisponibilidade do sistema eletrônico conhecida pelo escritório.

## Passos

1. Localize o processo com `buscar_processos` e chame `dossie_processo` para inspecionar prazos abertos, sugestões pendentes com trilha de contagem, intimações recentes e o bloco `alertasDjeETempestividade`.
2. Se precisar conferir a janela geral de prazos e publicações do escritório ou confirmar se existem comunicações adicionais, complemente com `listar_prazos`, `intimacoes` ou `briefing_do_dia`.
3. Verifique quatro pontos críticos sem pular nenhum:
   - Citação eletrônica no DJE (CPC arts. 231, IX, e 246; Res. CNJ 455/2022): confirmar em até 3 dias úteis para afastar risco de multa de até 5% do valor da causa (CPC art. 246 §1º-C); sem confirmação o prazo de defesa não inicia, e com confirmação inicia no 5º dia útil seguinte. Alerte para o cliente nunca abrir sem coordenação do advogado.
   - Intimação pessoal no DJE (Res. CNJ 455/2022, art. 20 §4º): ciência na consulta expressa ou ao final de 10 dias corridos; sinalize imediatamente se houve leitura prematura por cliente ou preposto antes da triagem jurídica.
   - Duplicidade DJEN vs Portal/DJE (Res. CNJ 455/2022 vs STJ EAREsp 1.663.952): havendo divergência entre canais, adote SEMPRE a data fatal mais cedo (regra conservadora para jamais perder prazo) e explique a diferença de dias ao advogado.
   - Feriado local e suspensão forense (CPC art. 1.003 §6º): separe feriados nacionais previstos em lei federal (notórios) de feriados locais, estaduais, municipais, Carnaval, Sexta-feira Santa, Corpus Christi, pontos facultativos, portarias de suspensão e indisponibilidades do sistema (CPC art. 224 §1º), que exigem prova documental no ato do protocolo.
4. Quando houver certidão de intimação ou publicação juntada nos autos, confira o trecho original com `buscar_autos` e `ler_paginas`, anotando o `evidenceId`.
5. Entregue a seção DA TEMPESTIVIDADE pronta para colar no recurso (aproveitando o texto gerado em `alertasDjeETempestividade` quando presente) acompanhada do checklist objetivo de documentos oficiais que devem ser anexados no protocolo (portaria assinada, publicação em Diário Oficial ou certidão cartorária, nunca mero print de notícia).
6. Se a seção entrar em uma minuta em elaboração, valide as datas e citações com `checar_peca` antes de gravar.

## O que não fazer

- Não conte prazo manualmente contrariando a data fatal mais conservadora sem destacar explicitamente o risco ao advogado.
- Não trate Carnaval, Sexta-feira Santa ou Corpus Christi como feriado nacional notório dispensado de prova perante o STJ.
- Não aceite, rejeite ou dê baixa em prazos nesta rotina sem confirmação explícita do advogado.
- Não protocole recurso nem substitua a conferência final do advogado sobre portarias locais da comarca.

## Saída esperada

Parecer rápido de tempestividade contendo: data fatal conservadora, alertas de DJE (multa de 5% do CPC art. 246 ou leitura prematura), conciliação DJEN vs Portal quando aplicável, seção DA TEMPESTIVIDADE pronta para colar na peça e checklist de comprovação documental do CPC art. 1.003 §6º.
