# ADR-001 — Padrão Outbox no MySQL para publicação de eventos de webhook

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), confirmado por Larissa em `[09:08]`.

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram notificação em tempo real quando o status dos pedidos deles muda na plataforma (`[09:00] Marcos`). Hoje eles fazem polling no `GET /orders`, o que torna a integração deles lenta e cara.

A mudança de status de pedido acontece no método `changeStatus` de `src/modules/orders/order.service.ts`, dentro de uma transação Prisma que já é pesada: atualiza `orders`, insere em `order_status_history` e ajusta `stock_quantity` dos produtos (`[09:04] Bruno`). Qualquer mecanismo de notificação precisa garantir consistência com essa transação: não pode existir caso em que o status mudou e o evento não saiu, nem o contrário (`[09:40] Bruno`, `[09:41] Diego`).

O time é pequeno e não quer operar infraestrutura adicional (`[09:07] Diego`).

## Decisão

Adotar o **padrão Outbox sobre o MySQL já existente**: quando o status do pedido muda, dentro da **mesma transação SQL** que atualiza `orders` e `order_status_history`, inserir uma linha na tabela `webhook_outbox` com o evento. Um worker separado lê essa tabela e dispara as chamadas HTTP (`[09:06] Diego`).

- Se a transação principal commitou, o evento está registrado; se deu rollback, o evento some junto. Não há inconsistência possível (`[09:06] Diego`).
- A tabela terá índice no campo de status do evento (pendente, processando, falhou, entregue) e em `created_at`; o worker lê apenas os pendentes em batch pequeno (`[09:08] Diego`).
- Chaves primárias em UUID, seguindo o padrão do restante do projeto (`[09:51] Larissa`).

## Alternativas Consideradas

### 1. Disparo síncrono dentro do service de orders

Descartada (`[09:04] Bruno`, `[09:06] Diego`: "síncrono está fora de questão"). A transação de `changeStatus` já é pesada; acrescentar uma chamada HTTP no meio dela faria qualquer cliente lento travar mudanças de status de outros pedidos. Além disso, se o cliente estivesse fora do ar, não haveria resposta razoável — dar rollback na mudança de status por falha de notificação não é aceitável (`[09:04] Bruno`).

### 2. Redis Streams (ou fila dedicada)

Descartada (`[09:07] Larissa`, `[09:07] Diego`). Resolveria o desacoplamento, mas exigiria subir e operar mais infraestrutura. Para um time pequeno, Redis Cluster para esse caso de uso é overengineering. O outbox no MySQL existente resolve o problema com a infraestrutura que já está em produção.

## Consequências

**Positivas:**

- Garantia de atomicidade entre mudança de status e registro do evento, sem coordenação distribuída.
- Zero infraestrutura nova: usa o MySQL e o Prisma já existentes.
- O evento fica persistido, o que habilita retry, DLQ e auditoria de entregas.

**Negativas / trade-offs:**

- A entrega passa a ser assíncrona: latência mínima determinada pelo ciclo do worker (ver [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)). Aceito porque o requisito dos clientes é "abaixo de 10 segundos" (`[09:02] Marcos`).
- A tabela `webhook_outbox` cresce com o volume de eventos. Mitigado por índices e batches pequenos; o arquivamento de linhas entregues (após ~30 dias) foi deixado explicitamente fora do escopo desta feature (`[09:08] Diego`).
- Escrita adicional na transação de `changeStatus` — custo pequeno comparado ao trabalho que ela já faz.

## Referências

- Transcrição: `[09:03]`–`[09:08]`, `[09:40]`–`[09:41]`, `[09:51]`
- Código: `src/modules/orders/order.service.ts` (método `changeStatus`), `prisma/schema.prisma`
- Relacionados: [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)
