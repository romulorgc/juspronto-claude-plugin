---
name: prazos-da-semana
description: >-
  Lista o que vence e o que acontece nos próximos dias no escritório (prazos em aberto, atrasados, audiências e reuniões), em ordem de urgência. Use quando o advogado perguntar "o que vence esta semana?", "o que tenho hoje?", "tem prazo atrasado?" ou pedir a agenda da semana. Só leitura: não dá baixa em prazo, não cria nem muda nada.
---

# Prazos da semana

Use este fluxo para dar ao advogado o quadro da semana em uma resposta curta e ordenada.

## Entradas

- A janela em dias. Sem indicação, use 7. "Hoje" é 1; "este mês" é 30.
- Opcional: um processo específico (número CNJ, número da pasta ou nome do cliente).

## Passos

1. Chame `agenda` com `dias` igual à janela. Ela devolve, numa chamada, os prazos em aberto (inclusive os atrasados), as audiências e as reuniões dos próximos dias. Os prazos SUGERIDOS ainda não confirmados vêm em campo separado (`prazosSugeridos`).
2. Se o advogado pediu um processo específico, ache-o com `buscar_processos` (guarde o `processoId`; se vier mais de um, mostre as opções e peça a escolha) e chame `listar_prazos` com esse `processoId`. Para outra janela ou para ver os já cumpridos, `listar_prazos` aceita `dias` e `incluirCumpridos`.
3. Se a lista for longa e o advogado quiser o panorama por situação, advogado ou tribunal, chame `carteira`.
4. Monte a resposta nesta ordem: atrasados, vencem hoje, vencem nesta janela (do mais próximo ao mais distante), audiências e reuniões, e por último os prazos sugeridos.

## O que não fazer

- Não conte prazo nem calcule data. Use só o que as ferramentas devolveram (`dataFatal`, `diasRestantes`, atrasado). Se um prazo parecer errado, diga que o advogado deve conferir no processo.
- Os prazos sugeridos NÃO são prazos confirmados. Mostre-os separados e diga que dependem de confirmação do advogado.
- Não dê baixa em prazo, não crie compromisso e não mude cadastro nesta rotina. Se o advogado pedir a baixa, trate como um novo pedido e confirme com ele o prazo e a data antes de agir.
- Não invente processo, cliente ou audiência que a agenda não mostrou.

## Saída esperada

Uma lista curta por bloco (atrasados, hoje, próximos dias, audiências e reuniões, sugeridos), cada item com data, processo e cliente. No fim, uma linha: quantos itens, quantos atrasados. A conferência final é do advogado.
