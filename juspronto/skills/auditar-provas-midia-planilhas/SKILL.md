---
name: auditar-provas-midia-planilhas
description: >-
  Audita provas não tradicionais juntadas aos autos (prints de WhatsApp, comprovantes escaneados, fotos de recibos e planilhas CSV ou Excel), cruza cada afirmação com a matriz probatória, atualiza valores monetários de forma determinística e aponta lacunas antes do protocolo. Use quando o advogado pedir "audite os prints e planilhas dos autos", "confira os recibos e extratos escaneados", "cruze as planilhas com os pedidos" ou "verifique furos probatórios nas mídias anexas".
---

# Auditar provas de mídia, imagens e planilhas

Use este fluxo para revisar rigorosamente prints de WhatsApp, fotos de recibos e contratos, comprovantes digitalizados e planilhas CSV ou Excel ingeridas nos autos do processo, cruzando números e narrativas com a matriz probatória e conferindo valores antes de peticionar ou impugnar cálculos.

## Entradas

- Processo alvo (número CNJ, pasta ou nome do cliente). Se faltar, pergunte antes de iniciar.
- Opcional: pedidos específicos, período de cobrança, verbas ou documentos impugnados que o advogado quer auditar em prioridade.

## Passos

1. Localize o processo com `buscar_processos` e confirme o `processoId`.
2. Chame `dossie_processo` e `listar_pecas` para mapear todos os anexos do processo, identificando prints de mensagens, fotografias de recibos, comprovantes bancários, cartões de ponto, arquivos CSV, planilhas Excel e a cobertura de OCR de cada item.
3. Chame `tabela_probatoria` passando `processoId` (e `temas`, quando o advogado focar em pedidos específicos) para cruzar os pedidos e fatos controvertidos com as peças já indexadas, destacando desde logo quais afirmações têm lastro documental e onde há lacunas críticas.
4. Inspecione os anexos de mídia e planilhas relevantes com `buscar_autos`, `ler_paginas` (sempre informando `pecaId`, paginando com `inicio` quando houver múltiplas abas ou páginas) e `resolver_citacao`, registrando o `evidenceId` exato de cada valor, data, remetente, comprovante ou lançamento tabular.
5. Audite a integridade probatória de cada categoria de anexo:
   - Prints de WhatsApp e mensagens: confira se aparecem data, hora, identificação das partes/número, continuidade da conversa sem cortes suspeitos e eventual necessidade de ata notarial ou cadeia de custódia.
   - Fotos de recibos, notas fiscais e comprovantes escaneados: verifique legibilidade do OCR, emitente, data de pagamento, valor exato, assinatura e correspondência com o período cobrado.
   - Planilhas CSV e Excel (evolução de débito, cartão de ponto, folha de pagamento, extratos): cheque consistência entre parcelas e totais, datas-base, duplicidades de lançamentos, descontos omitidos e divergências frente às peças processuais.
6. Sempre que precisar conferir somas corrigidas, atualização monetária, juros, multa e honorários do art. 523 §1º do CPC, Lei 14.905/2024 ou verbas trabalhistas a partir dos valores encontrados nas planilhas e recibos, chame `calcular_valores_juridicos` e gere a Memória de Cálculo determinística.
7. Se os achados forem levados para impugnação, réplica, manifestação ou contestação, valide todas as afirmações fáticas e valores com `checar_peca` antes de gravar qualquer minuta.

## O que não fazer

- Nunca some, atualize valores monetários ou confira juros de planilhas de cabeça; use sempre `calcular_valores_juridicos`.
- Não dê como comprovado um fato baseado em print cortado, recibo ilegível ou página sem camada de texto/OCR; aponte expressamente a fragilidade probatória.
- Não ignore divergências entre o valor declarado na petição e os números reais extraídos da planilha ou do comprovante bancário.
- Não altere cadastro, não grave minuta e não protocole petição nesta rotina sem solicitação e conferência explícita do advogado.

## Saída esperada

Relatório estruturado de auditoria probatória contendo: inventário das mídias e planilhas analisadas (com cobertura de OCR), matriz cruzada de fatos e valores com `evidenceId`, discrepâncias numéricas e Memória de Cálculo determinística quando aplicável, lista de vulnerabilidades probatórias (cadeia de custódia, recortes, páginas ilegíveis) e providências recomendadas antes do protocolo.
