---
name: preparar-audiencia
description: >-
  Prepara o dossiê completo de preparação para audiência (conciliação, instrução, una ou inicial): dados de data, local/link e vara, partes e advogados, resumo dos autos, pontos controvertidos, provas chave e perguntas estratégicas. Use quando o advogado pedir "prepare a audiência de amanhã", "briefing para audiência do processo X" ou "o que preciso saber antes dessa audiência?". Só leitura.
---

# Preparar audiência

Use este fluxo para entregar ao advogado um roteiro prático de audiência, reunindo logística, histórico do processo, fatos provados nos autos e pontos sensíveis para o ato.

## Entradas

- Processo alvo (CNJ, pasta ou cliente) ou data da audiência na agenda. Se faltar, pergunte ou consulte a agenda antes de escolher.
- Opcional: qual parte o escritório representa e objetivos de acordo.

## Passos

1. Se o advogado informou apenas a data ou pediu a próxima audiência, consulte `agenda` com `dias` adequado; se informou o caso, localize com `buscar_processos` e guarde o `processoId`.
2. Chame `dossie_processo` (ou `detalhe_processo` e `resumo_processo`) para confirmar data/hora, local ou link, vara, partes, advogados habilitados, prazos abertos, cobertura dos autos e alertas de atos posteriores.
3. Chame `preparar_audiencia_estrategica`, `tabela_probatoria` e `linha_do_tempo` (ou `montar_contexto` com `pergunta` focada nos fatos da audiência e `limiteTokens` suficiente) para mapear pontos controvertidos, ônus da prova, lacunas documentais, atos decisórios recentes e o estado atual da instrução.
4. Chame `listar_pecas` (`ordem` igual a "desc") para localizar petição inicial, contestação, impugnação, decisão saneadora e laudos. Use `buscar_autos` e `ler_paginas` com `documentoId` ou `pecaId` (e `ignorarCopias` true) para extrair os fatos controversos, valores e provas com o respectivo `evidenceId`. Havendo dúvida sobre rito, ônus probatório ou dispositivo legal aplicável à audiência, confirme em `consultar_legislacao`.
5. Monte o roteiro de audiência cobrindo: ficha do ato (horário, sala/link, partes), síntese do litígio, pontos fixados ou controvertidos, mapa de provas (documentos e eventuais lacunas), sugestões de quesitos ou perguntas para depoimentos e parâmetros objetivos para tentativa de acordo.

## O que não fazer

- Não invente local, link de videoconferência, valor de proposta de acordo ou depoimento que não conste nos autos ou na agenda.
- Não dê baixa em prazo, não altere compromisso e não envie orientação direta ao cliente nesta rotina.
- Não ignore alertas de autos desatualizados ou decisões posteriores à última peça importada.

## Saída esperada

Roteiro estruturado em uma página de leitura rápida para usar durante a audiência, com citações verificadas por `evidenceId`, alertas de lacunas nos autos e lista de pontos de decisão para o advogado.
