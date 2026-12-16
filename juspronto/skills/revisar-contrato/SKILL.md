---
name: revisar-contrato
description: >-
  Realiza revisão jurídica estruturada de contrato ou acordo juntado aos autos (ou vinculado a um processo no JusPronto), analisando partes, objeto, prazos, multas, rescisão, foro, cláusulas de risco e conformidade LGPD com citação por evidenceId. Use quando o advogado pedir "revise o contrato desse processo", "aponte riscos e cláusulas abusivas no acordo" ou "confira a minuta contratual dos autos". Só leitura e diagnóstico.
---

# Revisar contrato

Use este fluxo para auditar cláusula a cláusula um instrumento contratual ou termo de acordo localizado nos autos do processo, entregando um parecer objetivo de riscos e sugestões de ajuste.

## Entradas

- Processo onde o contrato ou acordo está juntado (CNJ, pasta ou nome do cliente). Se o documento ainda não estiver nos autos do JusPronto, oriente o envio na aba Documentos antes de iniciar.
- Opcional: papel do cliente (contratante, contratado, credor, devedor) e pontos de maior preocupação.

## Passos

1. Ache o processo com `buscar_processos` e confirme o `processoId`.
2. Chame `detalhe_processo` e `processo_status` para verificar a parte representada, eventual segredo de justiça e a cobertura de leitura/OCR dos autos.
3. Chame `listar_pecas` e `buscar_autos` (com termos como contrato, acordo, aditivo, cláusula, multa ou rescisão) para localizar o instrumento e obter o `pecaId` correspondente.
4. Leia o contrato na íntegra com `ler_paginas` usando o `pecaId` (paginando com `inicio` até o fim do documento) e registre o `evidenceId` de cada cláusula relevante.
5. Se útil para comparar cláusulas padrão do escritório, consulte `buscar_no_acervo` para ver posições já adotadas em casos semelhantes.
6. Analise sistematicamente os blocos críticos: qualificação e poderes de assinatura, objeto e escopo, preço e reajuste, vigência e rescisão, multas e limitação de responsabilidade, garantias, confidencialidade e LGPD, eleição de foro/arbitragem e coerência com pedidos ou acordos no processo.
7. Apresente os achados classificados por criticidade (risco alto, atenção e conforme), sempre com a citação de página (`evidenceId`) e sugestão objetiva de redação alternativa para o advogado decidir.

## O que não fazer

- Não faça parecer sobre cláusula que você não leu integralmente via `ler_paginas` ou `resolver_citacao`.
- Não conclua que uma assinatura ou anexo não existe se houver páginas sem camada de texto/OCR em `processo_status`.
- Não aprove acordo, não altere cadastro do processo e não envie documento ao cliente nesta rotina.

## Saída esperada

Quadro executivo de revisão contratual com: identificação do documento lido, resumo dos riscos por gravidade, tabela de cláusulas críticas com `evidenceId` e redação sugerida para negociação ou ajuste pelo advogado.
