---
name: calcular-prazo-tempestividade
description: >-
  Calcula prazos processuais de forma determinística (CPC, CLT, JEC, Penal, Tributário, Lei 11.101, DJE e DJEN), verifica risco de multa de 5% do art. 246 do CPC, checa feriados locais do art. 1.003 §6º do CPC e gera a seção I - DA TEMPESTIVIDADE pronta para petições e recursos. Use quando o advogado pedir "calcule esse prazo", "qual a data fatal?", "simule a contagem no DJE ou DJEN", "gere a seção de tempestividade" ou "verifique feriado local e recesso".
---

# Calcular prazo e tempestividade

Use este fluxo sempre que precisar apurar termo inicial, data fatal, trilha dia a dia ou redigir a preliminar I - DA TEMPESTIVIDADE em petições, defesas ou recursos sem fazer contagem manual de cabeça.

## Entradas

- Processo alvo (número CNJ, pasta ou nome do cliente) ou dados explícitos da intimação/citação: data de disponibilização ou leitura, canal de comunicação (DJEN, DJE citação, DJE intimação ou Portal), rito aplicável (CPC, CLT, JEC, Penal, Tributário ou Lei 11.101/2005), quantidade de dias e comarca/UF.
- Opcional: feriado estadual, municipal, portaria local de suspensão de expediente ou indisponibilidade do sistema eletrônico conhecida pelo escritório.

## Passos

1. Se houver processo cadastrado no JusPronto, localize-o com `buscar_processos` e chame `dossie_processo` para confirmar tribunal, rito, prazos abertos, sugestões pendentes, intimações recentes e `alertasDjeETempestividade`. Se precisar checar publicações ou prazos adicionais do período, complemente com `listar_prazos` e `intimacoes`.
2. Quando a data de disponibilização, ciência ou certidão estiver nos autos, localize a peça com `buscar_autos` e leia o trecho integral com `ler_paginas`, registrando o `evidenceId` exato da certidão ou publicação.
3. Chame `calcular_prazo_processual` informando os parâmetros reais do ato (processo quando houver, data do evento, canal DJE ou DJEN, regime CPC, CLT, JEC, Penal, Tributário ou Lei 11.101, número de dias e UF/comarca) para obter a contagem determinística completa: termo inicial, data fatal, trilha dia a dia, feriados nacionais, recesso do art. 220 do CPC e alertas legais.
4. Audite obrigatoriamente os pontos críticos retornados pela ferramenta:
   - Citação eletrônica no DJE (CPC arts. 231, IX, e 246; Res. CNJ 455/2022): verifique o prazo de 3 dias úteis para confirmação e o risco de multa de até 5% do valor da causa (CPC art. 246 §1º-C), lembrando que o prazo defensivo inicia no 5º dia útil seguinte à confirmação.
   - Intimação eletrônica no DJE (Res. CNJ 455/2022): confira se houve consulta expressa ou decurso de 10 dias corridos.
   - Divergência entre DJEN e Portal/DJE (STJ EAREsp 1.663.952): existindo duas datas possíveis, adote sempre a data fatal mais cedo como regra conservadora e destaque a diferença ao advogado.
   - Feriado local e suspensão forense (CPC art. 1.003 §6º): diferencie feriados nacionais notórios de feriados estaduais, municipais, Carnaval, Sexta-feira Santa, Corpus Christi, pontos facultativos e portarias locais, que exigem documento oficial idôneo no ato da interposição.
5. Incorpore o texto verificado da seção I - DA TEMPESTIVIDADE na petição ou recurso, listando de forma objetiva os documentos comprobatórios de feriado local ou indisponibilidade que o advogado deve anexar no protocolo.
6. Se a seção integrar uma minuta em preparo, valide todas as datas e fatos com `checar_peca` antes de gravar com `salvar_minuta`.

## O que não fazer

- Nunca conte dias úteis, dias corridos, recesso forense ou termo inicial de cabeça; use sempre `calcular_prazo_processual`.
- Não dispense comprovação documental de feriado local, Carnaval, Sexta-feira Santa ou Corpus Christi (CPC art. 1.003 §6º).
- Não escolha uma data fatal mais tardia quando houver conflito entre DJEN e Portal/DJE sem alertar expressamente o risco de intempestividade.
- Não crie, edite, aceite ou dê baixa em prazos no cadastro nesta rotina sem confirmação explícita do advogado, e nunca protocole recurso.

## Saída esperada

Demonstrativo determinístico de prazo contendo: termo inicial, data fatal conservadora, trilha dia a dia, alertas de multa de 5% do art. 246 do CPC e de feriado local (CPC art. 1.003 §6º), seção I - DA TEMPESTIVIDADE pronta para inserção na peça (com `evidenceId` da certidão quando lida nos autos) e checklist de anexos obrigatórios para o protocolo.
