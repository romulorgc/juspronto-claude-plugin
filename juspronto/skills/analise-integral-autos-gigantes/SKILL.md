---
name: analise-integral-autos-gigantes
description: >-
  Executa leitura integral de processos volumosos (de 500 a 3.000 paginas) por estrategia Map-Reduce deterministica: indexa pecas em ordem reversa, pagina a matriz probatoria por cursor, le blocos por documentoId com deduplicacao de copias, busca fatos especificos sem perder evidencias e verifica a legislacao federal vigente aplicavel. Use quando o advogado pedir "analise esse processo gigante", "leia autos com mais de 500 paginas", "faca raio-x completo sem pular nada", "mapeie todas as provas desse processo extenso" ou "processo volumoso com centenas de folhas".
---

# Análise integral de autos gigantes (Map-Reduce)

Use este fluxo para processos extensos (500 a 3.000 páginas ou dezenas de anexos e PDFs) sem estourar a janela de contexto, sem misturar paginação local de documentos distintos e sem deixar passar decisões recentes ou documentos repetidos.

## Entradas

- Processo alvo (número CNJ, número da pasta ou nome do cliente). Se faltar, pergunte antes de iniciar.
- Opcional: objetivo da análise (defesa, recurso, execução, auditoria probatória, cálculo ou relatório executivo para o cliente).

## Passos

1. Localize a pasta com `buscar_processos` e confirme o `processoId`.
2. Chame `dossie_processo` com `processoId` para levantar em uma única rodada cadastro, partes, prazos, intimações, cobertura total de páginas com OCR, alerta de autos desatualizados e eventual resumo já existente. Se houver páginas sem OCR ou movimentações posteriores aos autos importados, avise logo no início da resposta.
3. Fase MAP (índice integral sem carregar texto bruto):
   - Chame `listar_pecas` com `processoId`, `profundidade` 2 e `ordem` igual a "desc" para enxergar primeiro as decisões, acórdãos, laudos e petições mais recentes (use `tipo` quando precisar isolar apenas sentenças, decisões ou laudos).
   - Chame `tabela_probatoria` com `processoId` e percorra toda a matriz usando `cursorOrdem` até esgotar os blocos, registrando quais documentos são essenciais, quais estão sem texto/OCR e quais são cópias redundantes.
4. Fase REDUCE (leitura dirigida em blocos curtos e deduplicados):
   - Leia cada peça estratégica com `ler_paginas` passando `processoId`, `documentoId` (ou `pecaId`), `ignorarCopias` true e paginação contínua via `cursorPaginaId` (ou `inicio`), consolidando síntese por peça com os respectivos `evidenceId` antes de avançar para o bloco seguinte.
   - Para localizar fatos, datas, valores ou cláusulas espalhados em anexos longos, use `buscar_autos` com `processoId`, `query`, `limite` e `cursor` para paginar resultados sem truncamento silencioso; valide qualquer trecho sensível com `resolver_citacao`.
5. Quando a análise envolver enquadramento legal, prescrição, juros/correção ou norma possivelmente alterada ou revogada, chame `consultar_legislacao` (por `consulta` natural ou `tipo`, `numero`, `ano` e `artigo`) para confirmar vigência atual e checar `alertaRevogacao`.
6. Consolide o relatório final em blocos claros: linha do tempo processual (do mais recente ao mais antigo ou cronológica, conforme o pedido), mapa integral das peças lidas, matriz de provas com `evidenceId`, legislação vigente conferida, lacunas de OCR ou documentos faltantes e pontos de decisão para o advogado.
7. Se o advogado pedir para registrar o resumo consolidado na pasta do escritório, confirme antes de chamar `salvar_resumo`.

## O que não fazer

- Não tente ler centenas de páginas de uma só vez nem chame `ler_paginas` sem `documentoId` ou `pecaId` quando houver vários PDFs nos autos.
- Não ignore `ignorarCopias` em processos com petições ou anexos replicados entre instâncias, para não desperdiçar contexto lendo páginas idênticas.
- Não interrompa a paginação de `tabela_probatoria`, `ler_paginas` ou `buscar_autos` antes de esgotar o cursor quando houver blocos relevantes pendentes.
- Não afirme ausência de documento ou prova se houver páginas sem OCR, cobertura parcial ou andamentos posteriores aos autos importados.
- Não cite número de folha de memória nem aplique norma revogada sem conferir em `consultar_legislacao`.
- Não grave resumo com `salvar_resumo` sem solicitação ou confirmação expressa do advogado.

## Saída esperada

Relatório estruturado de leitura integral (Map-Reduce) contendo: cobertura dos autos e eventuais páginas sem OCR, índice consolidado das peças principais (destacando decisões recentes), síntese fática e probatória ancorada em `evidenceId`, normas federais verificadas com status de vigência e lista objetiva de lacunas e próximos passos para decisão do advogado.
