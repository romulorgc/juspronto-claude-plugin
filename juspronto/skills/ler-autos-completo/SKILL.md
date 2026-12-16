---
name: ler-autos-completo
description: >-
  Faz a leitura integral ou dirigida dos autos de um processo no JusPronto, verificando cobertura OCR, índice de peças, páginas sem texto e atos posteriores aos autos, com cada conclusão ancorada em evidenceId. Use quando o advogado pedir "leia os autos inteiros", "faça um raio-x dos autos", "resuma todas as peças do processo" ou "confira o que tem no PDF". Só grava resumo se o advogado pedir explicitamente.
---

# Ler autos completo

Use este fluxo para percorrer os autos importados com rigor documental, sem pular peças, sem ignorar páginas sem OCR e sem misturar numeração de documentos diferentes.

## Entradas

- Processo alvo (número CNJ, número da pasta ou nome do cliente). Se faltar, pergunte antes de iniciar.
- Opcional: foco específico (ex.: execução, cálculos, perícia, recursos).

## Passos

1. Localize a pasta com `buscar_processos` e guarde o `processoId`. Se houver mais de um processo, confirme com o advogado.
2. Chame `dossie_processo` com `processoId` (e `aplicarTarja` true se o advogado pedir anonimização LGPD) para obter em uma única chamada ficha completa, partes, advogados, prazos, andamentos, intimações, cobertura de páginas OCR, índice de peças e resumo em cache com alerta de atos posteriores aos autos. Se a cobertura indicar páginas sem texto ou atos posteriores, avise imediatamente no início da resposta.
3. Percorra as peças principais do índice usando `ler_paginas` com `processoId`, `documentoId` ou `pecaId`, `ignorarCopias` true e paginação via `cursorPaginaId` ou `inicio`. Para localizar fatos pontuais ou páginas fora de peça, use `buscar_autos` (com `limite` e `cursor`) e `resolver_citacao`.
4. Se houver muitas peças ou necessidade de ver primeiro decisões recentes ou filtrar por categoria, use `listar_pecas` com `profundidade` 2, `ordem` igual a "desc" e, quando útil, `tipo`. Para autos gigantes acima de 500 páginas, combine este fluxo com a estratégia Map-Reduce de `tabela_probatoria` (`cursorOrdem`) e leitura em blocos deduplicados.
5. Se o advogado pedir para registrar o resumo consolidado para o escritório e o processo não impedir gravação, confirme antes de usar `salvar_resumo`.

## O que não fazer

- Não chame `ler_paginas` sem `documentoId` ou `pecaId` quando houver múltiplos documentos no processo, para não misturar paginações locais.
- Não afirme inexistência de prova ou documento se `dossie_processo` indicar páginas sem texto/OCR, ausência de autos ou andamentos posteriores aos autos.
- Não cite número de folha de memória: use apenas o `evidenceId` e a citação retornada por `ler_paginas` ou `resolver_citacao`.
- Não grave resumo com `salvar_resumo` sem pedido ou confirmação do advogado.

## Saída esperada

Panorama completo dos autos em ordem cronológica e processual (inicial, defesa, decisões, laudos e recursos), cobertura e lacunas de OCR, atos posteriores pendentes e lista de citações verificadas por `evidenceId`.
