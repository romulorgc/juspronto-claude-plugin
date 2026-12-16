# JusPronto para o Claude

Este plugin liga o Claude ao JusPronto, o sistema do escritório de advocacia, e traz vinte e uma rotinas de advogado. O conector é o servidor MCP do JusPronto (`https://api.juspronto.com.br/api/mcp`): cada pessoa entra com a própria conta e o Claude só enxerga o que o escritório liberou na tela de conexão.

## Rotinas

| Rotina | O que faz | Permissão |
| --- | --- | --- |
| `briefing-manha` | Cockpit matinal com prazos vencidos, hoje, sugestões, audiências, intimações e parados. | Leitura |
| `prazos-da-semana` | Prazos, audiências e reuniões dos próximos dias, em ordem de urgência. | Leitura |
| `intimacoes-novas` | Publicações do Diário no período, por situação. | Leitura |
| `tempestividade-feriado-local` | Audita DJE, DJEN e Portal (STJ EAREsp 1.663.952), alerta multa do CPC art. 246 e redige DA TEMPESTIVIDADE com prova de feriado local (CPC art. 1.003 §6º). | Leitura |
| `calcular-prazo-tempestividade` | Calcula prazos processuais (CPC, CLT, JEC, Penal, Tributário, Lei 11.101, DJE e DJEN), alerta multa do CPC art. 246, checa feriados locais (CPC art. 1.003 §6º) e gera I - DA TEMPESTIVIDADE. | Leitura (e minutas se gravar na peça) |
| `revisar-pasta` | Cadastro, cobertura dos autos, prazos e movimentações de um processo. | Leitura |
| `ler-autos-completo` | Leitura integral e ordenada dos autos com cobertura OCR, índice, deduplicação de cópias e citações. | Leitura (e autos para salvar resumo) |
| `analise-integral-autos-gigantes` | Estratégia Map-Reduce determinística para autos extensos (500 a 3.000 páginas) com `listar_pecas`, `tabela_probatoria`, `ler_paginas` deduplicado e `consultar_legislacao`. | Leitura (e autos para salvar resumo) |
| `busca-semantica-autos` | Localiza fatos, cláusulas e precedentes internos com busca semântica neural e OCR automático em PDFs, imagens e planilhas, sempre com `evidenceId`. | Leitura |
| `auditar-provas-midia-planilhas` | Audita prints de WhatsApp, recibos escaneados, fotos e planilhas CSV/Excel nos autos, cruza com a matriz probatória e atualiza valores de forma determinística. | Leitura |
| `pesquisar-jurisprudencia` | Pesquisa precedentes na API oficial do STF, 2.429 Temas Repetitivos do STJ, corpus do art. 927 do CPC, TJDFT JurisDF, DataJud e acervo interno. | Leitura |
| `calculadora-juridica` | Cálculos determinísticos com índices oficiais do Banco Central, Lei 14.905/2024, CPC arts. 523 §1º e 85, verbas trabalhistas e prescrição. | Leitura |
| `preparar-audiencia` | Roteiro prático pré-audiência com fatos, provas, quesitos e acordo. | Leitura |
| `advogado-do-diabo` | Teste de estresse da própria tese pela ótica da parte contrária e do juiz, com furos probatórios e contramedidas. | Leitura |
| `tabela-probatoria` | Matriz probatória cruzando pedidos, peças, evidenceIds e lacunas críticas. | Leitura |
| `execucao-patrimonial` | Audita execuções paradas, previne prescrição intercorrente (CPC art. 921) e prepara a próxima busca patrimonial (SISBAJUD, RENAJUD, INFOJUD, SNIPER, IDPJ). | Leitura (e minutas para salvar petição) |
| `preparar-peca-com-os-autos` | Minuta de peça com cada afirmação ligada à página dos autos e conferida. | Leitura, autos e minutas |
| `peticao-pronta-protocolar` | Fluxo completo ponta a ponta até a petição auditada com autos, jurisprudência, cálculos e checagem, pronta para exportar em DOCX/PDF no timbrado. | Leitura, autos e minutas |
| `revisar-minuta` | Confere uma minuta contra os autos e grava a correção como versão nova. | Leitura, autos e minutas |
| `atualizar-cliente-whatsapp` | Redige atualização clara ao cliente sem expor dados sensíveis nem prazo interno. | Leitura |
| `revisar-contrato` | Audita contrato ou acordo nos autos cláusula a cláusula com citações de folha. | Leitura |

Nenhuma rotina protocola, envia mensagem ou aprova peça. A revisão final é sempre do advogado.

## Entrar

Na primeira vez que o Claude usar uma ferramenta do JusPronto, ele abre o login. A permissão de minutas vem desmarcada por padrão na tela de consentimento: sem ela, o Claude entrega o texto da peça no chat, mas não grava a minuta.

## Dados e privacidade

Este plugin envia apenas as consultas e comandos autorizados pelo usuário para o conector remoto oficial do JusPronto (`https://api.juspronto.com.br/api/mcp`) mediante autenticação OAuth 2.1 do próprio escritório. O plugin não armazena credenciais localmente e não transmite dados dos autos a serviços de terceiros não declarados. Consulte a Política de Privacidade em `https://juspronto.com.br/privacidade`, os Termos de Uso em `https://juspronto.com.br/termos` e o suporte em `https://juspronto.com.br/contato`.
