# FDD — Sistema de Webhooks de Notificação de Pedidos

> Especificação de implementação da feature proposta no [RFC](RFC.md). Decisões arquiteturais estão registradas nos [ADRs](adrs/); este documento detalha **como construir**.

## 1. Contexto e motivação técnica

O OMS (Node.js 20 + TypeScript + Express 4 + Prisma 5 / MySQL) não possui nenhum mecanismo de notificação externa. Clientes B2B fazem polling em `GET /orders` para detectar mudanças de status, o que é lento e caro para eles (`[09:00] Marcos`). A mudança de status acontece em `src/modules/orders/order.service.ts` (método `changeStatus`), dentro de uma transação Prisma que atualiza `orders`, insere em `order_status_history` e ajusta `stock_quantity` — validada pela máquina de estados de `src/modules/orders/order.status.ts`.

A feature adiciona um módulo de webhooks outbound que notifica endpoints HTTP dos clientes a cada transição de status assinada, com consistência transacional garantida pelo padrão Outbox ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).

## 2. Objetivos técnicos

1. Publicar evento de mudança de status **atomicamente** com a transação de `changeStatus` — impossível haver status alterado sem evento registrado, ou evento registrado com rollback de status (`[09:40] Bruno`, `[09:41] Diego`).
2. Entregar eventos com latência **< 10s** (requisito dos clientes, `[09:02] Marcos`); pior caso do ciclo de polling: 2s (`[09:10] Larissa`).
3. Sobreviver a indisponibilidade de clientes: retry com backoff (~15h de janela) e DLQ auditável ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
4. Garantir autenticidade e integridade do payload via HMAC-SHA256 ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)).
5. Zero infraestrutura nova; reuso integral dos padrões do projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

## 3. Escopo e exclusões

**No escopo:** modelagem de outbox/DLQ/entregas; worker de entrega (`src/worker.ts`); CRUD de configuração de webhooks; rotação de secret; histórico de entregas; replay de DLQ (admin); integração no `changeStatus`; assinatura HMAC; testes ponta a ponta (`[09:46] Larissa` — plano de 3 sprints).

**Fora de escopo** (decisões explícitas da reunião):

| Item | Origem |
| --- | --- |
| Notificação por e-mail quando webhook falha | Próxima fase (`[09:37] Larissa`) |
| Rate limiting de envio por cliente | Observar e decidir depois (`[09:39] Larissa`) |
| Dashboard visual para o cliente | Projeto separado do frontend (`[09:40] Larissa`) |
| Webhooks inbound (cliente → nós) | Só outbound (`[09:02] Marcos`) |
| Arquivamento de linhas entregues da outbox (~30 dias) | Fora do escopo da feature (`[09:08] Diego`) |
| Múltiplos workers / particionamento | Problema do futuro (`[09:13] Diego`) |

## 4. Modelo de dados (novas tabelas em `prisma/schema.prisma`)

Todas as chaves primárias em UUID `@db.Char(36)`, seguindo o padrão dos modelos existentes (`[09:51] Larissa`).

```prisma
enum WebhookOutboxStatus {
  PENDING     // pendente
  PROCESSING  // processando
  FAILED      // falhou (aguardando retry)
  DELIVERED   // entregue
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)      // somente https
  secret                  String    @db.VarChar(128)       // gerada pelo sistema
  previousSecret          String?   @db.VarChar(128)       // secret anterior durante rotação
  previousSecretExpiresAt DateTime?                        // fim do grace period de 24h
  subscribedStatuses      Json                             // lista de OrderStatus assinados
  active                  Boolean   @default(true)
  deletedAt               DateTime?                        // remoção lógica (ver DELETE na seção 6.1)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id])
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@index([active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id                String              @id @default(uuid()) @db.Char(36) // = event_id enviado em X-Event-Id
  webhookEndpointId String              @db.Char(36)
  orderId           String              @db.Char(36)
  eventType         String              @db.VarChar(64)     // "order.status_changed"
  payload           Json                                    // snapshot renderizado na inserção (ADR-007)
  status            WebhookOutboxStatus @default(PENDING)
  attempts          Int                 @default(0)      // envios já realizados (máx. 6, ver 5.3)
  nextAttemptAt     DateTime            @default(now())     // agenda do backoff
  lastError         String?             @db.VarChar(500)
  createdAt         DateTime            @default(now())
  updatedAt         DateTime            @updatedAt

  webhookEndpoint WebhookEndpoint @relation(fields: [webhookEndpointId], references: [id])

  @@index([status, nextAttemptAt])
  @@index([createdAt])
  @@map("webhook_outbox")
}

model WebhookDeadLetter {
  id                String   @id @default(uuid()) @db.Char(36)
  originalEventId   String   @db.Char(36)   // id da linha original da outbox
  webhookEndpointId String   @db.Char(36)
  payload           Json
  failureReason     String   @db.VarChar(500)
  failedAt          DateTime @default(now())

  @@index([webhookEndpointId])
  @@map("webhook_dead_letter")
}

model WebhookDelivery {
  id                String   @id @default(uuid()) @db.Char(36)
  webhookEndpointId String   @db.Char(36)
  eventId           String   @db.Char(36)
  success           Boolean
  requestPayload    Json
  responseStatus    Int?                       // null em timeout/erro de conexão
  responseBody      String?  @db.Text          // truncado para armazenamento
  durationMs        Int
  attemptNumber     Int
  createdAt         DateTime @default(now())

  webhookEndpoint WebhookEndpoint @relation(fields: [webhookEndpointId], references: [id])

  @@index([webhookEndpointId, createdAt])
  @@map("webhook_deliveries")
}
```

Justificativas de origem: campos do endpoint (url + secret + customer_id + ativo) em `[09:21] Bruno/Sofia`; lista de status assinados em `[09:33] Marcos`; rotação com grace de 24h em `[09:21] Sofia`; status da outbox (pendente/processando/falhou/entregue) e índices em status/created_at em `[09:08] Diego`; `event_id` UUID gerado na entrada da outbox em `[09:25] Diego`; snapshot do payload em `[09:52] Larissa`; DLQ com payload + motivo + timestamp em `[09:18] Diego`; histórico com sucesso/falha, payload, response e tempo de resposta em `[09:34] Marcos`. O índice composto `(status, nextAttemptAt)` e os campos `attempts`/`nextAttemptAt`/`lastError` são derivação de implementação da política de retry de `[09:15]`–`[09:17]`; o `deletedAt` é derivação da semântica de remoção especificada na seção 6.1.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

Extensão do `changeStatus` em `src/modules/orders/order.service.ts` (`[09:40]`–`[09:41]`):

```
changeStatus(id, input, userId)
└─ prisma.$transaction(async (tx) => {
     1. carrega order + items; valida transição (canTransition)      // existente
     2. debita/repõe estoque conforme transição                      // existente
     3. update orders / insert order_status_history                  // existente
     4. publishWebhookEvent(tx, order, from, to)                     // NOVO
   })
```

`publishWebhookEvent(tx, order, fromStatus, toStatus)` — função pura que recebe o `TransactionClient` da transação atual, sem injeção de repository no `OrderService` (`[09:41] Bruno/Diego`):

1. Busca `webhook_endpoints` ativos do `order.customerId` cujo `subscribedStatuses` contenha `toStatus` ([ADR-008](adrs/ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md)). Nenhum assinante → **não insere nada** e retorna (`[09:34] Bruno`).
2. Renderiza o payload como snapshot do estado atual do pedido ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)) — formato na seção 6.3.
3. Se o JSON serializado exceder **64KB**, o evento **não é enviado** (erra, não trunca — `[09:23]`–`[09:24]`): a linha é gravada diretamente em `webhook_dead_letter` com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, e a mudança de status **não é bloqueada**. *(Derivação: a reunião definiu "erro caso ultrapasse" sem decidir o efeito sobre a transação; abortar uma operação central do OMS por causa do tamanho de uma notificação seria desproporcional — o registro na DLQ preserva a evidência para replay após correção. A validar com o time.)*
4. Insere uma linha em `webhook_outbox` **por endpoint assinante**, com `status = PENDING` e `nextAttemptAt = now()`.

Falha de escrita em qualquer passo → rollback de tudo, inclusive da mudança de status ("se a outbox falhar de inserir, rollback", `[09:40] Bruno`).

### 5.2 Processamento pelo worker

Entry-point `src/worker.ts` (espelha o bootstrap de `src/server.ts`), executada por `npm run worker`, com `PrismaClient` próprio criado via `createPrismaClient()` de `src/config/database.ts` (`[09:30] Bruno`). Loop principal (`webhook.processor.ts` no módulo):

```
a cada 2 segundos (single-worker):
  1. SELECT eventos com status IN (PENDING, FAILED) AND nextAttemptAt <= now()
     ORDER BY createdAt ASC LIMIT <batch pequeno>          // FIFO: ordem de processamento (ver nota de ordering em 5.3)
  2. marca o batch como PROCESSING
  3. para cada evento:
     a. monta headers (X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id, Content-Type)
     b. POST na url do endpoint, timeout 10s
     c. registra linha em webhook_deliveries (sucesso ou falha, status HTTP,
        corpo da resposta, duração, número da tentativa)
     d. resposta 2xx  → status = DELIVERED
        falha/timeout → fluxo de retry (5.3)
```

Batch pequeno e leitura só de pendentes conforme `[09:08] Diego`; intervalo de 2s conforme `[09:09] Diego`; timeout de 10s conforme `[09:42] Diego`; single-worker com ordering por `order_id` conforme `[09:12]`–`[09:13]` ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).

### 5.3 Retry

Em falha (HTTP não-2xx, timeout de 10s, erro de conexão), com `attempts` contando os **envios já realizados** — o envio inicial conta como 1:

```
ao falhar o envio de número N (= attempts, já incrementado); lastError = <motivo>
  N <= 5 → status = FAILED; nextAttemptAt = now() + backoff[N - 1]
  N == 6 → move para DLQ (5.4)

backoff = [1min, 5min, 30min, 2h, 12h]
// falha do 1º envio → retentativa em 1min; falha do 2º → 5min; e assim por diante
```

São **5 retentativas após a falha do envio inicial** — seis envios no total. É a leitura que fecha a conta da reunião: os cinco intervalos de backoff somam ~14,6h, a "quase 15 horas entre primeira falha e última tentativa" de `[09:17] Diego` ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)). Cada envio (inclusive os que falham) gera linha em `webhook_deliveries`, com `attemptNumber = N`.

**Nota sobre ordering (derivação):** o FIFO do worker garante a ordem de *processamento*; a ordem de *recebimento* por `order_id` vale apenas enquanto as entregas sucedem na primeira tentativa — um evento agendado para retry pode ser entregue depois de um evento posterior do mesmo pedido. A limitação de ordering de `[09:12]`–`[09:13]` estende-se, portanto, ao caminho de retry; o cliente pode reordenar pelo campo `timestamp` do payload (`[09:43]`).

### 5.4 DLQ

Esgotada a 5ª retentativa (6º envio):

1. Insere em `webhook_dead_letter`: payload, motivo da última falha, timestamp (`[09:18] Diego`) e referências (evento original, endpoint).
2. Remove a linha da outbox (mantém a fila ativa limpa — racional da tabela separada, `[09:18] Diego`).

Além do esgotamento de retentativas, eventos com payload acima de 64KB entram na DLQ diretamente na publicação, sem passar pela outbox (seção 5.1, item 3).

### 5.5 Replay manual da DLQ

`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, restrito a `requireRole('ADMIN')` (`[09:36] Sofia/Larissa`):

1. Localiza a entrada na DLQ; inexistente → `WEBHOOK_DEAD_LETTER_NOT_FOUND` (404). Se o webhook do evento foi removido ou está inativo, recusa com `WEBHOOK_NOT_FOUND` *(derivação da semântica de remoção da seção 6.1)*.
2. Reinsere o evento na outbox com `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()`, mesmo payload e mesmo `event_id` original (o cliente deduplica por `X-Event-Id` se necessário, [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
3. Remove a entrada da DLQ.
4. Loga o replay com o usuário autenticado, para auditoria (`[09:36] Sofia`).

### 5.6 Rotação de secret

`POST /api/v1/webhooks/:id/rotate-secret` (`[09:21] Sofia`):

1. Gera nova secret (mesma geração criptográfica da criação).
2. `previousSecret = secret` atual; `previousSecretExpiresAt = now() + 24h`; `secret = nova`.
3. Retorna a nova secret na resposta (única vez em que ela é exibida, como na criação).
4. Durante o grace period, o worker envia **duas assinaturas** no header `X-Signature` (nova primeiro, antiga em seguida, separadas por vírgula), para que clientes em qualquer uma das secrets validem. Expirado o grace, `previousSecret` é descartada e volta a haver uma assinatura única. *(Detalhe de implementação derivado do requisito de validade paralela de 24h de `[09:21]`; sujeito à revisão de segurança da Sofia, `[09:46]`.)*

## 6. Contratos públicos

Base path: `/api/v1` (registrado em `src/app.ts`). Todos os endpoints de API exigem `Authorization: Bearer <JWT>` (middleware `authenticate`). CRUD e consultas aceitam qualquer role autenticada (`[09:37] Sofia`); replay exige role `ADMIN` (`[09:36]`). O `customerId` é informado explicitamente no body/query — o JWT é do usuário operador, não do cliente (`[09:32] Larissa`). Erros seguem o envelope do `error.middleware.ts`: `{ "error": { "code", "message", "details?" } }`.

### 6.1 CRUD de configuração

#### `POST /api/v1/webhooks` — cadastrar webhook

Request:

```json
{
  "customerId": "0b6f4a7e-58c2-4b7a-9d7e-1f2a3b4c5d6e",
  "url": "https://api.atlascomercial.com.br/oms/webhooks",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created` — a secret é gerada pelo sistema e **devolvida apenas nesta resposta** (`[09:31] Marcos`):

```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "customerId": "0b6f4a7e-58c2-4b7a-9d7e-1f2a3b4c5d6e",
  "url": "https://api.atlascomercial.com.br/oms/webhooks",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_9f8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d",
  "createdAt": "2026-08-10T12:00:00.000Z"
}
```

Status codes: `201` criado · `400` URL não-https (`WEBHOOK_INVALID_URL`) ou body inválido (`VALIDATION_ERROR`) · `401` sem token · `404` customer inexistente (`NOT_FOUND`).

**Nota de segurança (derivação):** além de exigir `https`, a validação de URL deve recusar destinos internos (loopback, IPs privados/link-local, endpoints de metadata de cloud) para mitigar SSRF — o worker faz requisições para URLs controladas pelo usuário. Controle não discutido na reunião; sinalizado para a revisão de segurança da Sofia (`[09:46]`).

#### `GET /api/v1/webhooks?customerId=<uuid>` — listar webhooks de um customer

Response `200 OK` (paginação padrão do projeto, `src/shared/http/response.ts`; a secret **nunca** aparece em listagens):

```json
{
  "data": [
    {
      "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "customerId": "0b6f4a7e-58c2-4b7a-9d7e-1f2a3b4c5d6e",
      "url": "https://api.atlascomercial.com.br/oms/webhooks",
      "subscribedStatuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-08-10T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Status codes: `200` · `400` query inválida · `401` sem token.

#### `PATCH /api/v1/webhooks/:id` — editar webhook

Request (campos opcionais; secret não é editável por aqui — rotação tem endpoint próprio):

```json
{
  "url": "https://api-nova.atlascomercial.com.br/oms/webhooks",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Response `200 OK` — webhook atualizado (a secret nunca aparece):

```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "customerId": "0b6f4a7e-58c2-4b7a-9d7e-1f2a3b4c5d6e",
  "url": "https://api-nova.atlascomercial.com.br/oms/webhooks",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "updatedAt": "2026-08-10T15:30:00.000Z"
}
```

Status codes: `200` · `400` (`WEBHOOK_INVALID_URL` / `VALIDATION_ERROR`) · `401` · `404` (`WEBHOOK_NOT_FOUND`).

#### `DELETE /api/v1/webhooks/:id` — remover webhook

Remoção **lógica** (soft delete): marca `deletedAt` e `active = false` e, na mesma transação, descarta os eventos ainda não entregues do endpoint na outbox (`PENDING`/`FAILED`/`PROCESSING`) — eles nunca serão enviados. O histórico (`webhook_deliveries`) e as entradas de DLQ são **preservados** para auditoria; por isso a exclusão não é física (as relações obrigatórias do modelo continuam válidas). Webhook removido some das listagens e responde `404` em qualquer operação subsequente.

*(Derivação: a reunião definiu apenas "DELETE pra remover" (`[09:33] Bruno`), sem semântica para eventos pendentes e histórico. A remoção lógica preserva o histórico de entregas exigido em `[09:34]` e evita conflito com as FKs de `webhook_deliveries`. A validar com o time.)*

Response `204 No Content`.

Status codes: `204` · `401` · `404` (`WEBHOOK_NOT_FOUND`).

### 6.2 Operação

#### `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas

"Últimos 100 webhooks enviados, sucesso/falha, payload, response, tempo de resposta" (`[09:34] Marcos`). Ordenado do mais recente para o mais antigo; paginação padrão com `pageSize` máximo 100.

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "eventId": "9b2f0c4d-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
      "success": false,
      "requestPayload": {
        "event_id": "9b2f0c4d-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
        "event_type": "order.status_changed",
        "timestamp": "2026-08-10T14:03:07.000Z",
        "order_id": "3f2b8a1c-9d4e-4f5a-b6c7-d8e9f0a1b2c3",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "0b6f4a7e-58c2-4b7a-9d7e-1f2a3b4c5d6e",
        "total_cents": 15990
      },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 412,
      "attemptNumber": 1,
      "createdAt": "2026-08-10T14:03:08.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 6, "totalPages": 1 }
}
```

Status codes: `200` · `400` · `401` · `404` (`WEBHOOK_NOT_FOUND`).

#### `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret

Sem body. Response `200 OK`:

```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "secret": "whsec_1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d",
  "previousSecretExpiresAt": "2026-08-11T12:00:00.000Z"
}
```

A secret anterior permanece válida até `previousSecretExpiresAt` (grace de 24h, `[09:21] Sofia`).

Status codes: `200` · `401` · `404` (`WEBHOOK_NOT_FOUND`).

#### `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — replay de DLQ (ADMIN)

Exige `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`). Sem body. Recoloca o evento na outbox como pendente (`[09:18] Diego`).

Response `202 Accepted`:

```json
{
  "eventId": "9b2f0c4d-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
  "status": "PENDING",
  "replayedBy": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"
}
```

Status codes: `202` · `401` sem token · `403` role insuficiente (`FORBIDDEN`) · `404` entrada de DLQ inexistente (`WEBHOOK_DEAD_LETTER_NOT_FOUND`).

### 6.3 Contrato outbound — o webhook entregue ao cliente

`POST <url cadastrada>` (somente `https`, `[09:23] Sofia`).

Headers (`[09:44] Diego/Sofia`):

| Header | Conteúdo |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento (gerado na entrada da outbox) — chave de deduplicação ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| `X-Signature` | HMAC-SHA256 (hex) do corpo do request, com a secret do endpoint; durante rotação, duas assinaturas separadas por vírgula (seção 5.6) |
| `X-Timestamp` | Timestamp do envio (ISO 8601) — permite ao cliente detectar replay attack |
| `X-Webhook-Id` | id do endpoint webhook — distingue múltiplos cadastros do mesmo cliente |

Body (formato de `[09:43] Diego` — enxuto, **sem items**; detalhes via `GET /orders/:id`):

```json
{
  "event_id": "9b2f0c4d-1a2b-4c3d-8e9f-0a1b2c3d4e5f",
  "event_type": "order.status_changed",
  "timestamp": "2026-08-10T14:03:05.000Z",
  "order_id": "3f2b8a1c-9d4e-4f5a-b6c7-d8e9f0a1b2c3",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "0b6f4a7e-58c2-4b7a-9d7e-1f2a3b4c5d6e",
  "total_cents": 15990
}
```

Semântica de resposta esperada do cliente: qualquer `2xx` conta como entregue; qualquer outra resposta, timeout (10s) ou falha de conexão conta como tentativa falha e entra no fluxo de retry. Entrega **at-least-once**: o cliente deve deduplicar por `X-Event-Id` (`[09:24]`–`[09:25]`).

## 7. Matriz de erros (`WEBHOOK_*`)

Códigos seguem o padrão do projeto (`errorCode` de `AppError`, prefixo decidido em `[09:28]`–`[09:29]`). Os três primeiros foram citados nominalmente na reunião; os demais derivam de requisitos explícitos, seguindo o mesmo padrão.

| Código | HTTP | Classe (nova, estendendo as de `src/shared/errors/`) | Quando ocorre |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `WebhookNotFoundError` (← `NotFoundError`) | `:id` de webhook inexistente em GET/PATCH/DELETE/deliveries/rotate |
| `WEBHOOK_INVALID_URL` | 400 | `WebhookInvalidUrlError` (← `BadRequestError`) | URL não-`https` ou malformada no cadastro/edição (`[09:23] Sofia`) |
| `WEBHOOK_SECRET_REQUIRED` | 500 | `WebhookSecretRequiredError` (← `AppError`) | Estado inconsistente: endpoint sem secret ativa no momento de assinar o envio |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | — (interno) | registrado como `failureReason` na DLQ | Payload do evento excede 64KB na publicação — o evento não é enviado e vai direto para a DLQ, sem bloquear a mudança de status (erra, não trunca — `[09:23]`–`[09:24]`; derivação da seção 5.1) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `WebhookDeadLetterNotFoundError` (← `NotFoundError`) | `:id` inexistente no replay de DLQ |

Erros transversais continuam com os códigos já existentes do projeto (reuso, [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)): `VALIDATION_ERROR` (Zod), `UNAUTHORIZED`, `FORBIDDEN` (replay sem role ADMIN), `NOT_FOUND` (customer inexistente). Todos capturados pelo `error.middleware.ts` sem alteração (`[09:29] Bruno`).

Motivos de falha de entrega registrados em `webhook_deliveries.responseStatus`/`lastError` (não são erros de API): HTTP não-2xx, timeout de 10s, falha de conexão/DNS.

## 8. Estratégias de resiliência

| Mecanismo | Especificação | Origem |
| --- | --- | --- |
| **Timeout de entrega** | 10s por chamada HTTP; estourou → falha, marca para retry | `[09:42] Diego` |
| **Retry** | 5 tentativas, backoff exponencial 1m / 5m / 30m / 2h / 12h (~15h de janela) | `[09:17] Diego/Larissa` |
| **Fallback final (DLQ)** | Após a 5ª falha, evento vai para `webhook_dead_letter` com payload, motivo e timestamp; replay manual por admin | `[09:15]`, `[09:18] Diego` |
| **Consistência transacional** | Evento inserido na mesma transação da mudança de status; falha → rollback de tudo | `[09:40]`–`[09:41]` |
| **Isolamento de processos** | Worker separado da API: restart de um não afeta o outro | `[09:11] Diego` |
| **Recuperação de crash do worker** | Eventos ficam `PROCESSING` na outbox (estado persistido); na retomada, linhas `PROCESSING` antigas são recolocadas como pendentes — possíveis duplicatas cobertas pela semântica at-least-once | Derivado de `[09:08]` (estados da outbox) + [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| **Proteção do destino** | TLS obrigatório; payload ≤ 64KB | `[09:23]`–`[09:24]` |

Sem rate limiting de saída nesta fase — registrado como questão em aberto no [RFC](RFC.md) (`[09:39]`).

## 9. Observabilidade

Sem stack nova de observabilidade ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)): tudo se apoia no Pino existente e nas tabelas do módulo.

**Logs** (Pino, `src/shared/logger/index.ts`, JSON estruturado):

- Worker: um log por tentativa de entrega com `event_id`, `webhook_id`, `order_id`, `attempt`, `status_http`, `duration_ms`, resultado (`delivered` / `retry_scheduled` / `dead_lettered`). O logger de worker usa `base.service` próprio (ex.: `webhook-worker`) para separar dos logs da API.
- API: requests já logados pelo `request-logger.middleware.ts` com `requestId` e `userId`.
- Auditoria: replay de DLQ loga o `userId` do admin que executou (`[09:36] Sofia`).
- Redação: a lista `redactPaths` do logger ganha os caminhos de secret de webhook (`*.secret`, `*.previousSecret`) — secrets jamais aparecem em log (motivado pelo incidente citado em `[09:22] Diego`).

**Métricas** (derivadas das tabelas do módulo, consultáveis sem infra nova):

- Profundidade da fila: contagem de `webhook_outbox` por status (backlog pendente, taxa de falha).
- Tamanho da DLQ: contagem de `webhook_dead_letter` (alerta natural de cliente com problema).
- Latência de entrega: `durationMs` em `webhook_deliveries` (`[09:34]` já exige tempo de resposta por entrega); latência fim-a-fim = `deliveries.createdAt - outbox.createdAt`, comparável ao alvo de < 10s.
- Taxa de sucesso: razão `success = true/false` em `webhook_deliveries` por endpoint.

**Tracing / correlação:** o `event_id` (`X-Event-Id`) é o identificador de correlação fim-a-fim — presente na outbox, em cada linha de `webhook_deliveries`, em todos os logs do worker e no header recebido pelo cliente. No lado da API, o `X-Request-Id` existente (`request-logger.middleware.ts`) correlaciona a chamada de `changeStatus` que originou o evento. Tracing distribuído (OpenTelemetry etc.) não entra nesta fase — nada novo na stack.

## 10. Dependências e compatibilidade

- **Runtime**: Node.js >= 20 (engines do `package.json`); HMAC-SHA256 e geração de secret via módulo `crypto` nativo — nenhuma dependência nova de produção.
- **Banco**: MySQL existente via Prisma 5.22; novas tabelas por migration aditiva (`prisma migrate dev`). Nenhuma alteração em tabelas existentes — só a criação das quatro tabelas novas.
- **Aplicação**: Express 4, Zod 3, Pino 9 — todos já no projeto. Novo script `worker` no `package.json` (`npm run worker`, `[09:11] Larissa`), rodando `src/worker.ts` com a mesma `DATABASE_URL` (`[09:30] Bruno`).
- **Compatibilidade**: endpoints novos sob `/api/v1/webhooks` e `/api/v1/admin/webhooks`; nenhum contrato existente muda. A única alteração no **fluxo de negócio** existente é a chamada a `publishWebhookEvent` dentro do `changeStatus` — comportamento externo do `PATCH /orders/:id/status` permanece idêntico (a inserção na outbox só adiciona uma escrita à transação); os demais toques em arquivos existentes (schema, rotas, exports, logger, `package.json`) são aditivos e de fiação, sem mudança de comportamento.
- **Clientes**: precisam implementar validação HMAC e deduplicação por `X-Event-Id`; Marcos documenta no portal de desenvolvedor (`[09:26]`, `[09:40] Marcos`).

## 11. Critérios de aceite técnicos

1. Transição de status com webhook assinante insere evento na outbox **na mesma transação**; rollback da transação (ex.: `InsufficientStockError`) não deixa evento órfão.
2. Transição cujo status não é assinado por nenhum webhook do customer **não insere** linha na outbox (`[09:34]`).
3. Evento pendente é entregue pelo worker em até 2s + tempo de HTTP (dentro do alvo de < 10s), com todos os headers da seção 6.3 e assinatura HMAC-SHA256 verificável.
4. Falha de entrega agenda retentativas exatamente em 1m/5m/30m/2h/12h após a falha do envio inicial (6 envios no total); a falha da 5ª retentativa move o evento para `webhook_dead_letter` e remove da outbox.
5. Cada tentativa (sucesso ou falha) gera linha em `webhook_deliveries` com status HTTP, duração e payload.
6. Replay de DLQ só funciona com JWT de role `ADMIN` (403 caso contrário), reinsere o evento como pendente e loga o autor.
7. Rotação de secret mantém a anterior válida por 24h; envios no grace period carregam as duas assinaturas.
8. Cadastro com URL `http` é recusado com `WEBHOOK_INVALID_URL`; payload > 64KB na publicação vai direto para a DLQ com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, sem bloquear a mudança de status.
9. Testes ponta a ponta cobrindo integração `changeStatus` → outbox → worker → entrega (padrão de `tests/orders.test.ts` com supertest/vitest), incluídos na estimativa (`[09:46] Larissa`).
10. Revisão de segurança da Sofia (HMAC e geração de secret) concluída antes do deploy, com pelo menos 2 dias úteis reservados (`[09:46] Sofia`).
11. Remoção de webhook preserva `webhook_deliveries` e DLQ, descarta os eventos pendentes do endpoint e faz o webhook responder 404 nas operações subsequentes (seção 6.1).

## 12. Integração com o sistema existente

Seção obrigatória do desafio: como o módulo novo se conecta a cada ponto real da codebase.

| Arquivo existente | Integração |
| --- | --- |
| `src/modules/orders/order.service.ts` | **Única alteração no fluxo de negócio existente.** O método `changeStatus` passa a chamar `publishWebhookEvent(tx, order, from, to)` dentro do `prisma.$transaction` já aberto, após o insert em `orderStatusHistory` e antes do commit. A função recebe o `TxClient` (`Prisma.TransactionClient`, alias já usado no arquivo) — sem injetar repository novo no `OrderService` (`[09:41]`). |
| `src/modules/orders/order.status.ts` | Fonte da verdade das transições. O schema de cadastro valida `subscribedStatuses` contra o enum `OrderStatus` (mesmo `z.nativeEnum(OrderStatus)` usado em `src/modules/orders/order.schemas.ts`); os `from_status`/`to_status` do payload são os mesmos valores da máquina de estados. |
| `prisma/schema.prisma` | Recebe os quatro modelos novos da seção 4 e o enum `WebhookOutboxStatus`, via migration aditiva. `WebhookEndpoint` referencia o modelo `Customer` existente. |
| `src/shared/errors/app-error.ts` + `src/shared/errors/http-errors.ts` | As classes `WEBHOOK_*` da seção 7 estendem a hierarquia existente (`NotFoundError`, `BadRequestError`, `UnprocessableEntityError`), exatamente como `InsufficientStockError` e `InvalidStatusTransitionError` fazem hoje. Exportadas em `src/shared/errors/index.ts`. |
| `src/middlewares/error.middleware.ts` | **Zero mudança.** Já trata `AppError` (logo todas as `WEBHOOK_*`), `ZodError` e erros conhecidos do Prisma (`[09:29] Bruno`). |
| `src/middlewares/auth.middleware.ts` | `authenticate` protege todas as rotas do módulo; `requireRole('ADMIN')` protege o replay de DLQ, no mesmo padrão de `src/modules/users/user.routes.ts` (`[09:36]`). |
| `src/middlewares/validate.middleware.ts` | `validate({ body, params, query })` aplicado nas rotas do módulo com os schemas Zod de `webhook.schemas.ts` (inclui a recusa de URL não-https, `[09:23]`). |
| `src/routes/index.ts` + `src/app.ts` | `buildWebhookRouter` registrado no `buildApiRouter` (`/webhooks` e `/admin/webhooks`); controller/service/repository instanciados em `buildControllers`, seguindo o wiring por injeção manual existente. |
| `src/server.ts` | Modelo para a nova entry-point `src/worker.ts`: mesmo bootstrap (env → prisma → logger → shutdown com SIGINT/SIGTERM chamando `prisma.$disconnect()`), sem o Express. |
| `src/config/database.ts` + `src/config/env.ts` | O worker cria seu `PrismaClient` com `createPrismaClient()` (instância por processo, `[09:30] Bruno`) e valida env com o mesmo schema Zod de `env.ts`. |
| `src/shared/logger/index.ts` | `createLogger()` reutilizado no worker; `redactPaths` estendido para cobrir secrets de webhook. |
| `src/shared/http/response.ts` | `paginated()` reutilizado nas listagens de webhooks e de deliveries. |
| `package.json` | Novo script `"worker": "tsx watch --env-file=.env src/worker.ts"` (dev) e equivalente de produção sobre `dist/worker.js`, ao lado dos scripts existentes (`[09:11]`). |

Estrutura de arquivos do módulo novo (padrão de `[09:27]`–`[09:28]`):

```
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts        // CRUD, rotação, replay, publishWebhookEvent(tx, ...)
├── webhook.repository.ts
├── webhook.routes.ts
├── webhook.schemas.ts        // Zod: URL https, subscribedStatuses ⊂ OrderStatus
├── webhook.signature.ts      // HMAC-SHA256 (crypto nativo)
└── webhook.processor.ts      // loop do worker: polling, envio, retry, DLQ
src/worker.ts                 // entry-point do processo do worker
```

## 13. Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Bug em `publishWebhookEvent` derruba mudanças de status (está na transação crítica do negócio) | Função mínima e pura (`[09:41]`); testes de rollback no critério de aceite 1; filtro na inserção reduz trabalho na transação |
| Crescimento da outbox degrada o polling | Índices `(status, nextAttemptAt)` e `createdAt` (`[09:08]`); batch pequeno; filtro na inserção ([ADR-008](adrs/ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md)); arquivamento futuro já previsto (`[09:08]`) |
| Worker morto sem ninguém perceber (processo único) | Log estruturado por ciclo; backlog `PENDING` crescente na outbox é o indicador de alerta (seção 9); processo separado permite restart independente (`[09:11]`) |
| Secret comprometida | Secret por endpoint, rotação com grace de 24h ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)); secrets redigidas nos logs; revisão de segurança dedicada (`[09:46]`) |
| Duplicatas confundem clientes | Semântica at-least-once documentada com destaque no portal (`[09:26] Marcos`); `X-Event-Id` para dedup ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Perda de ordering se escalar workers | Single-worker nesta fase; limitação documentada (`[09:13]`); evolução registrada como questão em aberto no [RFC](RFC.md) |
