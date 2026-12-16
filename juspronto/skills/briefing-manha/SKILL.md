---
name: briefing-manha
description: >-
  Monta o briefing matinal completo do escritório em menos de 30 segundos: prazos vencidos e do dia, sugestões do Diário pendentes de decisão, audiências, reuniões, intimações recentes, minutas aguardando redação e processos parados. Use quando o advogado pedir "meu briefing da manhã", "o que preciso fazer hoje?", "resumo do dia no escritório" ou "panorama operacional". Só leitura por padrão; qualquer decisão em sugestão exige confirmação explícita.
---

# Briefing da manhã

Use este fluxo para entregar ao advogado uma visão única e priorizada de tudo o que exige ação hoje, sem perder prazo nem misturar sugestões com prazos confirmados.

## Entradas

- Janela opcional em dias (padrão 7 dias à frente).
- Opcional: foco em um advogado ou tribunal específico.

## Passos

1. Chame `briefing_do_dia` com `dias` igual à janela (padrão 7) e `incluirParados` ativo (ou false se o advogado quiser focar só na pauta imediata) para consolidar em uma única chamada prazos atrasados, prazos de hoje, prazos próximos, sugestões DJEN deduplicadas, audiências, reuniões, intimações recentes, minutas aguardando redação, processos parados há mais de 30 dias e frescor das fontes.
2. Se o retorno vier compactado por tamanho ou se o advogado pedir detalhamento de um conjunto grande de registros, complemente apenas no item necessário com `agenda`, `listar_prazos`, `intimacoes`, `carteira` ou `minutas_a_redigir`.
3. Organize o resumo em blocos objetivos: Urgências (atrasados e vencem hoje), Sugestões DJEN aguardando confirmação, Compromissos do dia, Intimações recentes, Minutas a redigir e Carteira parada.
4. Se o advogado pedir para decidir alguma sugestão listada, confirme item a item e a data fatal antes de usar `decidir_sugestao`.

## O que não fazer

- Não misture prazos sugeridos pelo sistema com prazos já confirmados na agenda.
- Não aceite, rejeite ou dê baixa em prazos por conta própria; se o advogado quiser decidir sugestões com `decidir_sugestao`, confirme item a item e a data fatal antes de gravar.
- Não calcule prazo nem altere datas por conta própria; informe exatamente as datas retornadas pelas ferramentas.
- Não invente compromissos, publicações ou processos que não constem no retorno das ferramentas.

## Saída esperada

Um cockpit matinal direto com totais no topo, lista priorizada por urgência (com número da pasta, CNJ, data fatal e identificação da pendência) e próximos passos sugeridos para decisão do advogado.
