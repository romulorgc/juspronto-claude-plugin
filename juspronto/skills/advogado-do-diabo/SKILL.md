---
name: advogado-do-diabo
description: >-
  Submete a tese do próprio escritório a um teste de estresse rigoroso sob a ótica do advogado adversário e do juiz da causa, expondo furos probatórios, preliminares, riscos de prescrição, jurisprudência contrária e contramedidas antes do protocolo ou da audiência. Use quando o advogado pedir "faça papel de advogado do diabo", "ataque minha tese", "onde minha peça está fraca?", "como a parte contrária vai rebater isso?" ou antes de audiência e sustentação oral. Só leitura.
---

# Advogado do diabo

Use este fluxo para testar a solidez de uma tese, minuta ou estratégia de audiência antes de apresentá-la em juízo. O objetivo é descobrir cada fragilidade internamente para que o advogado neutralize os ataques antes da parte contrária.

## Entradas

- Processo alvo (número CNJ, pasta ou nome do cliente) e a tese, pedido ou rascunho que o advogado quer colocar à prova.
- Qual polo o escritório representa (autor, réu, recorrente, recorrido, exequente ou executado). Se não estiver claro no cadastro, confirme antes de analisar.

## Passos

1. Localize o processo com `buscar_processos` e chame `dossie_processo` para levantar partes, advogados, prazos, intimações, cobertura de OCR dos autos e alertas de autos desatualizados.
2. Chame `preparar_audiencia_estrategica` e `tabela_probatoria` com o `processoId` para mapear pontos controvertidos, ônus da prova, lacunas documentais, páginas sem OCR e contradições entre narrativa e prova juntada.
3. Leia as peças centrais da parte contrária e do próprio cliente com `buscar_autos` e `ler_paginas`, registrando o `evidenceId` de cada trecho sensível, confissão, data crítica ou documento faltante.
4. Chame `pesquisar_jurisprudencia` com o `processoId` buscando expressamente entendimentos CONTRÁRIOS à tese do escritório (súmulas, temas repetitivos, precedentes vinculantes e decisões do tribunal da causa que possam derrubar o pedido). Chame também `consultar_legislacao` para conferir a redação vigente dos dispositivos invocados e detectar eventual `alertaRevogacao`, e consulte `buscar_no_acervo` para ver como o escritório já enfrentou objeção semelhante.
5. Redija o parecer crítico em quatro blocos objetivos:
   - Ataque da parte contrária: as 5 objeções mais fortes (preliminares, prescrição/decadência, impugnação específica, ilegitimidade, cerceamento, excesso ou falta de prova).
   - Visão crítica do juiz: dúvidas prováveis do magistrado, distribuição do ônus da prova e pontos que tendem a gerar improcedência ou redução do pedido.
   - Mapa de furos probatórios: cada afirmação vulnerável ligada ao `evidenceId` ou à lacuna constatada.
   - Contramedidas práticas: ajustes de redação, documentos a juntar, pedidos subsidiários, quesitos ou distinções jurisprudenciais (distinguishing) para blindá-la.

## O que não fazer

- Não seja condescendente nem valide uma tese fraca só para agradar o advogado; aponte o risco real com base nos autos.
- Não invente precedente desfavorável, súmula ou fato que não tenha saído do retorno das ferramentas.
- Não ignore páginas sem OCR nem movimentações posteriores aos autos importados, pois uma prova decisiva pode estar ali.
- Não altere minutas, prazos ou cadastros durante o diagnóstico.

## Saída esperada

Relatório franco de teste de estresse com: mapa de vulnerabilidades por gravidade, os principais contra-argumentos do adversário e do juízo, precedentes contrários reais encontrados, lacunas probatórias com `evidenceId` e plano objetivo de blindagem para decisão do advogado.
