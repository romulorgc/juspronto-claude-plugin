---
name: revisar-minuta
description: >-
  Revisa uma minuta pendente de um processo no JusPronto: confere cada afirmação de fato contra os autos, corrige ou remove o que não tem suporte e grava a correção como versão nova, sem apagar a anterior. Use quando o advogado pedir "revisa a minuta", "confere as citações da peça" ou "tem algo sem suporte nesse rascunho?". Não amplia a peça, não aprova e não protocola.
---

# Revisar uma minuta

Use este fluxo para conferir uma minuta que já existe no JusPronto contra os autos. Revisão corrige o que está escrito; não acrescenta fato, valor nem precedente novo.

## Entradas

- Qual processo (número CNJ, número da pasta ou nome do cliente). Se faltar, pergunte antes de buscar.
- Opcional: um ponto específico em que o advogado quer atenção.

## Passos

1. Ache o processo com `buscar_processos` e guarde o `processoId`. Se vier mais de um, confirme qual é.
2. Chame `listar_minutas` com o `processoId` e escolha a minuta PENDENTE. Se houver mais de uma, mostre as opções e peça a escolha.
3. Chame `abrir_minuta` com o `minutaId` escolhido (use `pagina` se o texto for longo, e `compararComId` se precisar comparar com versão anterior) para ler o texto integral, as citações e as pendências já registradas.
4. Percorra o texto da minuta retornado por `abrir_minuta` e extraia TODAS as afirmações de fato e as citações.
5. Chame `checar_peca` com a lista completa das afirmações (`processoId`, `tipoPeca` e as `claims`). Para todo `evidenceId` que precise de conferência visual, use `resolver_citacao` e leia o trecho; para ver a página inteira, `ler_paginas` com `documentoId` ou `pecaId`. Se a minuta citar dispositivos legais que precisem de checagem de vigência, confira em `consultar_legislacao` para sinalizar qualquer `alertaRevogacao`.
6. Reescreva ou remova cada afirmação marcada como sem suporte. Mantida a afirmação, ela continua ligada ao `evidenceId` da folha.
7. Grave a correção com `atualizar_minuta` (informe o `minutaId` e o `conteudo` corrigido, com os `verificationIds` ou `verificationId` da conferência). Isso cria uma versão nova: a anterior fica preservada. Se a seção for específica, `preparar_secao_minuta` e `salvar_secao_minuta` trabalham uma seção por vez.
8. Se `atualizar_minuta` não estiver disponível nesta conexão, entregue o texto corrigido no chat e explique que gravar exige a permissão de minutas na tela de conexão do JusPronto.

## O que não fazer

- Não regenere a minuta do zero. Iteração é versão nova.
- Não adicione fato, valor ou precedente novo. Se um ponto pede conteúdo novo, sugira ao advogado refazer o preparo da peça.
- Não aprove a minuta. Ela só vira peça depois que o advogado aprovar no JusPronto.

## Saída esperada

O resumo do que mudou (o que foi corrigido, o que foi removido e por quê, o que ficou para o advogado decidir), o número da versão nova e o lembrete de que a aprovação é humana, no app.
