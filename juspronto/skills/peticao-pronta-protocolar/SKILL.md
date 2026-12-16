---
name: peticao-pronta-protocolar
description: >-
  Executa o fluxo completo ponta a ponta para redigir uma petição pronta para revisão, exportação no timbrado do escritório (DOCX ou PDF) e protocolo: dossiê 360, leitura dos autos por página, cálculo determinístico de prazo e tempestividade, jurisprudência oficial verificada (STF, STJ, art. 927 CPC e TJDFT JurisDF), cálculo pelo Banco Central, checklist processual, checagem determinística e gravação da minuta. Use quando o advogado pedir "faça a petição pronta para protocolar", "redija a peça completa desse processo", "prepare a contestação/réplica/recurso completa com cálculos e jurisprudência".
---

# Petição pronta para protocolar

Use este fluxo padrão-ouro quando o advogado quiser ir da análise integral do caso até uma minuta completa, auditada, com citações verificadas nos autos, precedentes oficiais e memória de cálculo, pronta para aprovar e exportar no timbrado do escritório no app do JusPronto.

## Entradas

- Processo alvo (número CNJ, pasta ou nome do cliente) e qual peça redigir entre os 25 tipos conferidos pelo JusPronto: `CONTESTACAO_TRABALHISTA`, `CONTESTACAO_CIVEL`, `INICIAL_TRABALHISTA`, `INICIAL_CIVEL`, `MANIFESTACAO`, `MANIFESTACAO_LAUDO`, `REPLICA`, `CONTRARRAZOES`, `RECURSO_ORDINARIO`, `APELACAO`, `EMBARGOS_DECLARACAO`, `AGRAVO_PETICAO`, `RECURSO_REVISTA`, `IMPUGNACAO_CALCULOS`, `EMBARGOS_EXECUCAO`, `EMBARGOS_EXECUCAO_TRABALHISTA`, `RAZOES_FINAIS`, `ALIMENTOS`, `GUARDA`, `DIVORCIO`, `RESPOSTA_ACUSACAO`, `PROCURACAO`, `CONTRATO_HONORARIOS`, `NOTIFICACAO_EXTRAJUDICIAL` e `ACORDO`.
- Qual parte o escritório representa e eventuais diretrizes estratégicas ou pedidos prioritários do advogado. Se faltar processo, tipo de peça ou polo representado, pergunte antes de iniciar.

## Passos

1. Localize o processo com `buscar_processos` e confirme o `processoId`.
2. Chame `dossie_processo` para levantar de uma só vez a ficha completa, partes e advogados, prazos e sugestões, intimações recentes, cobertura de OCR das peças, alerta de autos desatualizados e `alertasDjeETempestividade`. Se a cobertura dos autos for incompleta ou houver movimentação mais nova que os autos, avise o advogado antes de redigir.
3. Chame `dados_para_peca` informando `processoId` e `tipoPeca` (e `parteRepresentada`, se necessário) para receber o checklist processual, campos obrigatórios com fonte, campos faltantes, peças essenciais e o estilo/modelos do escritório. Todo campo faltante vira pergunta objetiva ao advogado antes de preencher a peça.
4. Mapeie fatos e lacunas com `tabela_probatoria` (usando `cursorOrdem` em processos grandes) e leia as peças essenciais na íntegra com `listar_pecas` (`ordem` igual a "desc"), `buscar_autos` e `ler_paginas` (usando `documentoId` ou `pecaId`, `ignorarCopias` true e `cursorPaginaId` ou `inicio`), anotando o `evidenceId` exato de cada fato, data, documento e valor.
5. Quando a peça depender de prazo processual ou preliminar de tempestividade (defesa, réplica, recurso, contrarrazões ou manifestação com termo legal), chame `calcular_prazo_processual` para confirmar termo inicial, data fatal conservadora, risco de multa de 5% no DJE (CPC art. 246), feriados locais (CPC art. 1.003 §6º) e obter o texto verificado da seção I - DA TEMPESTIVIDADE.
6. Confira a vigência das normas e artigos centrais em `consultar_legislacao` (alertando imediatamente se surgir `alertaRevogacao`), pesquise precedentes reais e aplicáveis com `pesquisar_jurisprudencia` (informando `processoId` para consultar a API oficial ao vivo do STF, os 2.429 Temas Repetitivos do STJ, o corpus vinculante do art. 927 do CPC, o TJDFT JurisDF e o DataJud priorizando o tribunal da causa) e consulte o estilo e teses internas do escritório com `buscar_no_acervo`.
7. Sempre que a petição mencionar valores atualizados, liquidação, multa do CPC art. 523 §1º, honorários, verbas trabalhistas ou cálculo de prescrição, chame `calcular_valores_juridicos` e incorpore a Memória de Cálculo verificada.
8. Redija a petição completa em Markdown seguindo rigorosamente a ordem das seções do checklist:
   - Endereçamento e qualificação fiel ao cadastro e aos autos.
   - Seção I - DA TEMPESTIVIDADE gerada com base em `calcular_prazo_processual` e `alertasDjeETempestividade` (incluindo comprovação de feriado local do CPC art. 1.003 §6º quando aplicável).
   - Síntese fática, preliminares, mérito ponto a ponto, provas, cálculos e pedidos claros.
   - Cada afirmação fática acompanhada do respectivo `evidenceId`; nenhuma citação de jurisprudência de memória.
9. Chame `checar_peca` com todas as afirmações da peça (dividindo por seção se a peça for longa). Corrija ou remova qualquer afirmação sem suporte documental e confira novamente até zerar pendências bloqueantes.
10. Grave a minuta com `salvar_minuta`, enviando as afirmações e todos os `verificationId` retornados por `checar_peca`. Se o retorno apontar aviso de marcadores de tarja LGPD não reidratados, restaure os dados reais do processo antes de liberar a peça. Se precisar conferir a versão salva ou comparar revisões, use `abrir_minuta`. Caso a permissão de minutas não esteja ativa na conexão, entregue o texto integral no chat e oriente o advogado a habilitar a permissão de minutas no JusPronto.
11. Entregue ao advogado o link direto de revisão da minuta no JusPronto, informando que basta aprovar e exportar em DOCX ou PDF no timbrado do escritório para assinar e protocolar no tribunal.

## O que não fazer

- Não invente fato, data, valor, endereço, CPF/CNPJ, número de folha ou precedente jurisprudencial que não tenha vindo de ferramenta.
- Não faça conta monetária nem contagem de prazo de cabeça; use sempre `calcular_valores_juridicos` e `calcular_prazo_processual`.
- Não entregue minuta com afirmação reprovada em `checar_peca` nem apresente o rascunho como aprovado.
- Não protocole nada e não aprove a minuta no lugar do advogado; a revisão, aprovação, exportação no timbrado e assinatura são sempre humanas no app.

## Saída esperada

Link da minuta salva e conferida no JusPronto (ou texto completo quando sem permissão de gravação), resumo das verificações aprovadas (`checar_peca`, jurisprudência e cálculos), lista de campos pendentes ou documentos de tempestividade a anexar no protocolo e lembrete para aprovação e exportação em DOCX ou PDF no timbrado do escritório.
