# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em revisão |
| **Data** | Quinta-feira da reunião técnica (call de ~55 min, 09:00–09:53) |
| **Revisores** | Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. de Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) |

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B sobre mudanças de status de pedidos via **webhooks outbound**, usando o **padrão Outbox no MySQL existente**: o evento é gravado na tabela `webhook_outbox` dentro da mesma transação que muda o status do pedido, e um **worker em processo separado** (polling de 2s) entrega os eventos via HTTP POST assinado com **HMAC-SHA256** (secret por endpoint, rotacionável). Entrega **at-least-once** com deduplicação por `X-Event-Id`; falhas passam por **5 retries com backoff exponencial (1m/5m/30m/2h/12h)** e depois vão para uma **DLQ** com replay manual por admin. Nenhuma infraestrutura nova; reuso máximo dos padrões do projeto. Estimativa: **3 sprints**, incluindo revisão de segurança.

## Contexto e problema

Três clientes B2B — Atlas Comercial, MaxDistribuição e Nova Cargo — pediram formalmente para ser notificados em tempo real quando o status dos seus pedidos muda (`[09:00] Marcos`). Hoje eles fazem polling no `GET /orders`, o que torna a integração lenta e cara. A Atlas sinalizou risco de migração para concorrente se não houver entrega até o fim do trimestre; o prazo pedido é fim de novembro (`[09:00]`, `[09:45] Marcos`). Para os clientes, "tempo real" é qualquer latência abaixo de 10 segundos (`[09:02] Marcos`).

O OMS atual (Node.js + TypeScript + Express + Prisma/MySQL) não tem nenhum mecanismo de notificação externa, eventos ou filas. A mudança de status ocorre no método `changeStatus` de `src/modules/orders/order.service.ts`, numa transação que atualiza `orders`, insere em `order_status_history` e ajusta estoque — qualquer solução precisa ser atômica com essa transação e não pode atrasá-la (`[09:04] Bruno`, `[09:40] Bruno`).

O escopo é **outbound apenas**: nós enviamos para os clientes; eles não enviam para nós (`[09:02] Marcos/Sofia`).

## Proposta técnica

### Visão geral

```
changeStatus (transação MySQL)                      worker (processo separado)
┌──────────────────────────────┐                  ┌────────────────────────────┐
│ update orders                │                  │ polling 2s                 │
│ insert order_status_history  │    commit        │ lê pendentes (batch, FIFO) │──HTTP POST──▶ endpoint
│ update estoque               │ ───────────▶     │ assina HMAC-SHA256         │   do cliente (https)
│ insert webhook_outbox ◀─novo │                  │ marca entregue / agenda    │
└──────────────────────────────┘                  │ retry / move p/ DLQ        │
                                                  └────────────────────────────┘
```

1. **Publicação atômica (Outbox)** — Ao mudar o status, a transação de `changeStatus` também insere o evento na tabela `webhook_outbox`, com payload renderizado como **snapshot** do pedido naquele instante. Commit da transação garante o evento registrado; rollback descarta os dois juntos ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)). O filtro por status assinado é aplicado **na inserção**: se nenhum webhook do customer assina aquele status, a linha nem é criada ([ADR-008](adrs/ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md)).

2. **Entrega assíncrona (Worker)** — Um processo Node separado (`src/worker.ts`, `npm run worker`), com `PrismaClient` próprio apontando para o mesmo banco, faz polling a cada 2 segundos, lê os eventos pendentes mais antigos em batch pequeno e dispara os HTTP POSTs com timeout de 10s. Single-worker por ora: ordering por `order_id` apenas quando não há retry no meio (um evento em retentativa pode chegar após eventos posteriores do mesmo pedido), sem garantia global — limitação conhecida e documentada ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).

3. **Resiliência (Retry + DLQ)** — Falha ou timeout agenda retry com backoff exponencial: 1m, 5m, 30m, 2h, 12h (5 retentativas após a falha do envio inicial — 6 envios no total, ~15h de janela). Esgotadas, o evento vai para a tabela `webhook_dead_letter` (payload, motivo, timestamp), com replay manual via endpoint admin restrito a role ADMIN e auditado ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).

4. **Segurança (HMAC)** — Corpo do request assinado com HMAC-SHA256 e enviado em `X-Signature`. Secret única por endpoint, gerada por nós na criação, rotacionável via API com grace period de 24h. URLs só `https`; payload limitado a 64KB (excedeu, erra — não trunca). Headers: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)).

5. **Semântica de entrega** — **At-least-once**: duplicatas são possíveis e o cliente deduplica pelo `X-Event-Id` (UUID gerado na entrada da outbox). Padrão de mercado (Stripe, GitHub), documentado no portal de desenvolvedor ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).

6. **Integração e reuso** — Novo módulo `src/modules/webhooks/` seguindo a estrutura padrão (controller/service/repository/routes/schemas). Reuso de `AppError` + códigos `WEBHOOK_*`, Pino, error middleware, `validate`/Zod, `authenticate`/`requireRole`, UUIDs ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)). CRUD de configuração de webhooks (criar, editar, remover, listar), histórico de entregas por webhook e rotação de secret expostos na API autenticada; detalhamento de contratos no [FDD](FDD.md).

### O que a proposta NÃO cobre (fora de escopo desta fase)

- Notificação por e-mail quando um webhook está falhando — próxima fase (`[09:37] Larissa`).
- Dashboard visual para o cliente — projeto separado do time de frontend (`[09:40] Larissa`).
- Rate limiting de envio — observar e decidir depois (`[09:39]`).
- Webhooks inbound (cliente → nós) (`[09:02]`).
- Arquivamento de linhas entregues da outbox (~30 dias) (`[09:08]`).

## Alternativas consideradas

| Alternativa | Trade-off que motivou o descarte |
| --- | --- |
| **Disparo síncrono no service de orders** | A transação de `changeStatus` já é pesada; um HTTP call no meio dela faria cliente lento travar mudanças de status de outros pedidos, e cliente fora do ar não pode causar rollback de status (`[09:04] Bruno`, `[09:06] Diego`). |
| **Redis Streams / fila dedicada** | Resolveria o desacoplamento, mas exige subir e operar infra nova. Para um time pequeno é overengineering; outbox no MySQL existente resolve (`[09:07] Larissa/Diego`). |
| **Trigger de banco para consumo reativo** | MySQL não tem NOTIFY/LISTEN; trigger só executa SQL e não notifica processo externo — seria preciso improvisar. Polling de 2s atende o requisito de <10s com folga (`[09:09] Diego`). |
| **Exactly-once** | Exigiria coordenação dos dois lados e muito mais complexidade; at-least-once + `X-Event-Id` é o padrão de mercado e resolve 99% dos casos (`[09:25] Diego`). |
| **Retry indefinido** ou **apenas 3 tentativas** | Indefinido deixa evento pendurado para sempre se o cliente sumiu; 3 tentativas (~30 min) mataria eventos de clientes com manutenção de 2h, caso que já ocorreu (`[09:15]`–`[09:16] Diego`). |

## Questões em aberto

1. **Rate limiting de saída** — se um cliente tem 50 pedidos mudando de status em um minuto, hoje ele recebe 50 chamadas. Decisão adiada: "observar e implementar se virar problema" (`[09:38]`–`[09:39] Diego/Larissa`).
2. **Escala para múltiplos workers** — quebra a garantia de ordering por pedido. Opções levantadas: particionar por `order_id` ou lock pessimista. "Problema do futuro, não agora" (`[09:13] Diego`).
3. **Notificação proativa de falha ao cliente (e-mail)** — adiada para próxima fase, após medir impacto (`[09:37]`–`[09:38]`).
4. **Retenção/arquivamento da outbox** — linhas entregues arquivadas "depois de 30 dias ou assim", fora do escopo desta feature; política exata a definir (`[09:08] Diego`).
5. **Endurecimento de roles do CRUD** — por enquanto qualquer role autenticada gerencia webhooks; "mais pra frente a gente pode endurecer" (`[09:37] Sofia`).
6. **Validação anti-SSRF das URLs cadastradas** — o worker faz POST em URLs fornecidas pelo usuário; além do `https` obrigatório (`[09:23]`), o [FDD](FDD.md) propõe recusar destinos internos (IPs privados, loopback, metadata de cloud) como controle derivado, não discutido na reunião — a confirmar na revisão de segurança da Sofia (`[09:46]`).

## Impacto e riscos

**Impacto no sistema existente** — Uma única alteração no **fluxo de negócio** existente: o `changeStatus` de `src/modules/orders/order.service.ts` passa a chamar uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro da transação atual (`[09:41] Bruno/Diego`). Os demais toques em arquivos existentes são aditivos e de fiação — novos modelos no schema, registro de rotas, exports de erros, redação no logger, script no `package.json` (detalhados no [FDD](FDD.md)). O núcleo da feature é adição: módulo novo, tabelas novas, entry-point nova. Nenhuma mudança de infraestrutura.

**Riscos principais** (detalhados no [PRD](PRD.md)):

- **Falha na inserção da outbox faz rollback da mudança de status** — comportamento desejado para consistência, mas acopla a operação de negócio à nova tabela; a inserção precisa ser simples e coberta por testes.
- **Vazamento de secret por cliente** — já ocorreu no passado (`[09:22] Diego`); mitigado por secret por endpoint + rotação com grace period.
- **Crescimento da outbox degradando o worker** — mitigado por índices (status, `created_at`), batch pequeno e filtro na inserção.
- **Prazo (fim de novembro)** — risco comercial com a Atlas; estimativa de 3 sprints já inclui a revisão de segurança da Sofia (mínimo 2 dias úteis, `[09:46]`).

## Decisões relacionadas

- [ADR-001 — Padrão Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado com polling](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004 — HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once com X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007 — Snapshot do payload na inserção](adrs/ADR-007-snapshot-do-payload-na-insercao.md)
- [ADR-008 — Filtragem de eventos na inserção da outbox](adrs/ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md)
