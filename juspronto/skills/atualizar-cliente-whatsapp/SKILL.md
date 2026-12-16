---
name: atualizar-cliente-whatsapp
description: >-
  Prepara o texto de atualização para o cliente (pronto para WhatsApp ou e-mail) em linguagem clara e sem juridiquês, a partir das últimas movimentações do processo e conferindo sigilo e fila de mensagens antes de sugerir envio. Use quando o advogado pedir "escreva uma mensagem para o cliente sobre esse processo", "atualize o cliente no WhatsApp" ou "explique o andamento para o cliente". Nunca envia mensagem automaticamente.
---

# Atualizar cliente no WhatsApp

Use este fluxo para redigir uma comunicação humana, precisa e segura ao cliente, traduzindo o andamento jurídico sem vazar dado sensível nem expor prazo interno fatal.

## Entradas

- Processo ou cliente alvo (CNJ, pasta ou nome do cliente). Se faltar, pergunte antes de buscar.
- Opcional: canal pretendido (WhatsApp ou e-mail) e tom desejado pelo advogado.

## Passos

1. Localize o processo com `buscar_processos` (ou o cliente com `buscar_clientes` se não houver número de pasta) e guarde o `processoId`.
2. Chame `detalhe_processo` para confirmar se o processo corre em segredo de justiça, quem é o cliente vinculado na pasta e qual a situação atual. Se houver sigilo ou assunto sensível, redija de forma reservada, sem detalhar conteúdo protegido em texto aberto.
3. Chame `ultimas_movimentacoes` (ex.: `desdeDias` 30) e `listar_prazos` com `processoId` para entender o que mudou recentemente e se existe audiência ou providência em curso.
4. Consulte `fila_comunicacoes` com `acao` igual a listar para verificar se já existe mensagem automática preparada ou pendente de aprovação para esse processo ou cliente, evitando duplicidade.
5. Redija a proposta de mensagem em português claro, curto e acolhedor: explique o que aconteceu no processo, o que significa na prática e qual o próximo passo esperado do escritório ou do cliente, sem jargão técnico excessivo.
6. Entregue o rascunho no chat para revisão do advogado e oriente que qualquer envio ao cliente deve ser revisado e aprovado manualmente no JusPronto (ou pela ferramenta de envio externo apenas quando autorizada e após confirmação explícita).

## O que não fazer

- Nunca envie mensagem ou e-mail automaticamente ao cliente sem confirmação explícita após mostrar o texto completo e o destinatário.
- Nunca inclua data fatal interna de prazo processual ou estratégia sigilosa em mensagem reencaminhável ao cliente, salvo orientação expressa do advogado.
- Não exponha CPF, RG, endereço ou teor sigiloso no corpo sugerido para WhatsApp.
- Não prometa resultado de julgamento nem prazo de decisão do juízo.

## Saída esperada

Texto sugerido pronto para o advogado revisar e copiar (ou aprovar na fila do JusPronto), acompanhado da nota do último andamento usado como base e de eventuais alertas de sigilo ou mensagens já pendentes na fila.
