# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Feature** | Webhooks outbound de notificação de mudança de status de pedidos |
| **Autor** | Marcos (PM), com decisões técnicas da reunião de quinta-feira 09:00 |
| **Status** | Aprovado em reunião técnica; aguardando execução (3 sprints) |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) |

## 1. Resumo e contexto da feature

O OMS passará a notificar clientes B2B, em tempo quase real, sempre que o status de um pedido deles mudar. O cliente cadastra um ou mais endpoints HTTPS e escolhe quais status quer ouvir; a plataforma envia um HTTP POST assinado a cada transição assinada, com política de retry e histórico de entregas consultável. A feature preenche um vácuo proposital da plataforma atual, que não tem nenhum mecanismo de notificação externa, eventos ou filas.

## 2. Problema e motivação

Três clientes B2B — **Atlas Comercial, MaxDistribuição e Nova Cargo** — fizeram pedido formal para ser notificados em tempo real quando o status dos seus pedidos muda (`[09:00] Marcos`). Hoje eles ficam batendo no `GET /orders` de tempos em tempos para ver se algo mudou, o que deixa a integração deles **lenta e cara** (`[09:00] Marcos`).

Há também um risco comercial concreto: a Atlas sinalizou que, sem essa entrega até o fim do trimestre, pode migrar para o concorrente (`[09:00] Marcos`). O prazo pedido pela Atlas é **fim de novembro** (`[09:45] Marcos`).

## 3. Público-alvo e cenários de uso

**Público-alvo:** clientes B2B integrados via API (inicialmente Atlas Comercial, MaxDistribuição e Nova Cargo), representados na plataforma por usuários autenticados via JWT (`[09:32] Marcos`). Perfil técnico: equipes de integração dos clientes, capazes de expor um endpoint HTTPS, validar HMAC e deduplicar eventos (`[09:20]`, `[09:25]`).

**Cenários de uso:**

1. **Receber notificação de mudança de status** — o pedido do cliente muda (ex.: `PROCESSING → SHIPPED`) e o sistema dele recebe um POST em segundos, sem polling (`[09:00]`–`[09:02]`).
2. **Ouvir só o que interessa** — o cliente configura o webhook para receber apenas os status relevantes: "só quero saber quando vira SHIPPED e DELIVERED" (`[09:33] Marcos`).
3. **Diagnosticar a integração** — o cliente consulta os últimos envios (sucesso/falha, payload, resposta, tempo de resposta) para depurar o lado dele (`[09:34] Marcos`).
4. **Recuperar-se de um vazamento de secret** — o cliente rotaciona a secret pela API e tem 24h para migrar seus sistemas antes de a antiga expirar (`[09:21] Sofia`).
5. **Operação recupera eventos perdidos** — após indisponibilidade prolongada de um cliente, um admin reprocessa manualmente os eventos que caíram na DLQ (`[09:18]`, `[09:36]`).

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| Notificar mudanças de status em "tempo real" na percepção do cliente | Latência entre a mudança de status e o recebimento do webhook | **< 10 segundos** (`[09:02] Marcos`); pior caso do mecanismo: ciclo de polling de 2s (`[09:10]`) |
| Cumprir o prazo comercial da Atlas | Data de disponibilização em produção | **Fim de novembro**, com plano de **3 sprints** incluindo revisão de segurança (`[09:45]`–`[09:47]`) |
| Reter os três clientes solicitantes | Confirmação de adoção da integração via webhook pelos 3 clientes | Atlas, MaxDistribuição e Nova Cargo integrados (motivação da feature, `[09:00]`) |
| Reduzir o polling dos clientes na API | Volume de chamadas `GET /orders` dos clientes integrados | Redução após a adoção (o polling atual é o problema relatado, `[09:00]`) |

## 5. Escopo

### Incluso

- Cadastro, edição, remoção e listagem de webhooks por customer, com lista de status assinados (`[09:31]`–`[09:33]`).
- Geração de secret pelo sistema, devolvida na criação; rotação via API com grace period de 24h (`[09:31]`, `[09:21]`).
- Envio de evento `order.status_changed` assinado (HMAC-SHA256) a cada transição de status assinada, com headers de identificação e deduplicação (`[09:20]`, `[09:43]`–`[09:44]`).
- Retry com backoff exponencial (5 retentativas após a falha inicial) e DLQ com replay manual por admin (`[09:15]`–`[09:18]`).
- Histórico de entregas consultável por webhook (`[09:34]`).
- Documentação de integração no portal de desenvolvedor, incluindo a semântica at-least-once (`[09:26]`, `[09:40] Marcos`).

### Fora de escopo (descartado ou adiado na reunião)

| Item | Decisão |
| --- | --- |
| **Notificação por e-mail quando o webhook do cliente está falhando** | Adiado para a próxima fase, depois de medir o impacto (`[09:37] Larissa`; anotado como "futuro" por Marcos em `[09:38]`) |
| **Dashboard visual para o cliente acompanhar seus webhooks** | Descartado nesta fase; painel é projeto separado do time de frontend — só endpoints (`[09:40] Larissa`) |
| **Rate limiting de envio para o cliente** | Adiado: "observar e implementar se virar problema" (`[09:39] Diego/Larissa`) |
| **Webhooks inbound (cliente → plataforma)** | Fora de escopo: só saímos nós para eles (`[09:02] Marcos`) |
| **Arquivamento de eventos entregues (~30 dias)** | Fora do escopo desta feature (`[09:08] Diego`) |
| **Múltiplos workers em paralelo** | "Problema do futuro"; fase atual é single-worker (`[09:13] Diego`) |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RF-01 | Cadastrar webhook via `POST`, informando URL (https) e lista de status a ouvir; a secret é gerada pelo sistema e devolvida na criação; o customer é identificado explicitamente no body/path (o JWT é do usuário operador) | `[09:31]`–`[09:32]` |
| RF-02 | Editar configuração de webhook via `PATCH` | `[09:33] Bruno` |
| RF-03 | Remover webhook via `DELETE` | `[09:33] Bruno` |
| RF-04 | Listar os webhooks de um customer via `GET` | `[09:33] Bruno` |
| RF-05 | Filtrar eventos por webhook: cada endpoint escolhe a lista de status que quer receber; a filtragem ocorre na inserção da outbox | `[09:33]`–`[09:34]` |
| RF-06 | Notificar o endpoint do cliente via HTTP POST a cada mudança de status assinada, com payload JSON contendo `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents` (sem items) | `[09:43] Diego` |
| RF-07 | Assinar cada envio com HMAC-SHA256 e enviar os headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` | `[09:20]`, `[09:44]` |
| RF-08 | Consultar histórico de entregas de um webhook (últimos envios com sucesso/falha, payload, resposta e tempo de resposta) via `GET /webhooks/:id/deliveries` | `[09:34] Marcos` |
| RF-09 | Rotacionar a secret de um webhook via API, mantendo a anterior válida por 24h | `[09:21] Sofia` |
| RF-10 | Reprocessar manualmente eventos da DLQ via `POST /admin/webhooks/dead-letter/:id/replay`, restrito a role ADMIN, com log de auditoria de quem executou | `[09:18]`, `[09:35]`–`[09:36]` |
| RF-11 | Reenviar automaticamente eventos com falha seguindo a política de retry, e mover para a DLQ após esgotar as tentativas | `[09:15]`–`[09:18]` |
| RF-12 | Recusar cadastro de URL não-HTTPS com erro de validação | `[09:23] Sofia` |

**Permissões:** CRUD e consultas com qualquer role autenticada nesta fase (`[09:37] Sofia`); apenas o replay de DLQ exige ADMIN (`[09:36]`).

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RNF-01 | Latência de notificação abaixo de 10s; ciclo de polling do worker de 2s (latência mínima aceita: 2s no pior caso) | `[09:02]`, `[09:10]` |
| RNF-02 | O envio não pode bloquear nem atrasar a transação de mudança de status; entrega assíncrona via outbox + worker em processo separado | `[09:04]`, `[09:11]` |
| RNF-03 | Consistência: se a mudança de status commitou, o evento foi registrado; se deu rollback, o evento não existe | `[09:06]`, `[09:40]` |
| RNF-04 | Garantia de entrega at-least-once; duplicatas possíveis, dedupáveis por `X-Event-Id` | `[09:24]`–`[09:25]` |
| RNF-05 | Ordering por pedido (`order_id`) apenas com single-worker e sem retry no meio; sem garantia global — limitação documentada | `[09:12]`–`[09:14]` |
| RNF-06 | Segurança: HMAC-SHA256 sobre o corpo, secret única por endpoint, rotacionável com grace de 24h; TLS obrigatório | `[09:20]`–`[09:23]` |
| RNF-07 | Payload limitado a 64KB; ao exceder, erro (não trunca) | `[09:23]`–`[09:24]` |
| RNF-08 | Timeout de 10s por chamada de entrega; estouro conta como falha | `[09:42]` |
| RNF-09 | Payload enxuto, sem a lista de items do pedido (detalhes via `GET /orders/:id`) | `[09:43]` |
| RNF-10 | Reuso dos padrões existentes do projeto (módulos, erros `WEBHOOK_*`, Pino, middlewares, Zod, UUID) — sem infra nova | `[09:07]`, `[09:27]`–`[09:30]`, `[09:51]` |

## 8. Decisões e trade-offs principais

Registradas em detalhe nos [ADRs](adrs/); resumo:

| Decisão | Trade-off aceito |
| --- | --- |
| Outbox no MySQL, na transação do `changeStatus` ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)) | Entrega assíncrona (latência ≥ 2s) em troca de consistência sem infra nova; descartados o disparo síncrono e Redis Streams |
| Worker separado, polling de 2s ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) | Consultas constantes ao banco em troca de simplicidade; trigger de banco inviável no MySQL |
| Retry 5× com backoff 1m/5m/30m/2h/12h + DLQ em tabela separada ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)) | Evento pode levar ~15h até falha permanente; reprocessamento é manual |
| HMAC-SHA256, secret por endpoint, rotação com grace 24h ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)) | Janela de 24h com duas secrets válidas, em troca de rotação sem quebra |
| At-least-once com `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) | Dedup vira responsabilidade do cliente (padrão de mercado — Stripe, GitHub) |
| Snapshot do payload na inserção ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)) | Linha maior na outbox em troca de evento historicamente fiel |
| Filtro de eventos na inserção ([ADR-008](adrs/ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md)) | Mudança de filtro não é retroativa, em troca de outbox enxuta |

## 9. Dependências

- **Internas (código existente):** transação e máquina de estados de pedidos (`src/modules/orders/order.service.ts`, `src/modules/orders/order.status.ts`); autenticação JWT e `requireRole` (`src/middlewares/auth.middleware.ts`); infraestrutura de erros, logs e validação (`src/shared/errors/`, `src/shared/logger/`, `src/middlewares/`); MySQL + Prisma (`prisma/schema.prisma`).
- **Do time:** revisão de segurança da Sofia (HMAC e geração de secret) antes do deploy — mínimo 2 dias úteis reservados (`[09:46]`).
- **Dos clientes:** endpoint HTTPS exposto, validação HMAC e deduplicação por `X-Event-Id` implementadas do lado deles (`[09:25]`).
- **De produto:** documentação de integração no portal de desenvolvedor, feita pelo Marcos (`[09:26]`, `[09:40]`); confirmação do prazo com a Atlas (`[09:47]`).

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Cliente vaza a secret do webhook (já ocorreu com um cliente no passado, `[09:22] Diego`) | Média | Alto — terceiros poderiam forjar notificações aceitas pelo cliente | Secret única por endpoint (vazamento não afeta os demais); rotação self-service com grace de 24h; redação de secrets nos logs planejada como extensão do `redactPaths` existente em `src/shared/logger/index.ts` (`[09:21]`–`[09:22]`) |
| Perda do prazo de fim de novembro e churn da Atlas (`[09:00]`, `[09:45]`) | Média | Alto — perda de cliente para concorrente | Plano de 3 sprints fechado em reunião com estimativa por blocos (`[09:46] Larissa`); revisão de segurança já embutida no plano; escopo cortado agressivamente (e-mail, dashboard, rate limiting fora) |
| Cliente com indisponibilidade prolongada perde eventos definitivamente | Média — já houve manutenção de 2h de cliente (`[09:16] Diego`) | Médio — eventos vão para DLQ após ~15h | Janela de retry de ~15h cobre indisponibilidades reais; DLQ preserva payload para replay manual por admin (`[09:17]`–`[09:18]`) |
| Acúmulo de eventos na outbox degrada o worker (`[09:07] Bruno`) | Baixa | Médio — atraso nas notificações | Índices em status e `created_at`, leitura em batch pequeno (`[09:08]`); filtro na inserção reduz volume (`[09:34]`); arquivamento futuro previsto (`[09:08]`) |
| Duplicatas geram confusão/tickets nos clientes | Baixa | Baixo | Semântica at-least-once documentada com destaque no portal de desenvolvedor (`[09:26] Marcos`); dedup padronizada por `X-Event-Id` |

## 11. Critérios de aceitação

1. Cliente cadastra webhook com URL HTTPS e lista de status, e recebe a secret na resposta de criação; URL `http` é recusada (`[09:31]`, `[09:23]`).
2. Mudança de status assinada gera notificação recebida pelo endpoint do cliente em menos de 10 segundos em condições normais (`[09:02]`).
3. Notificação carrega payload e headers especificados, com assinatura HMAC-SHA256 verificável pelo cliente (`[09:43]`–`[09:44]`).
4. Status não assinado pelo webhook não gera notificação nem registro na outbox (`[09:34]`).
5. Com endpoint do cliente fora do ar, o sistema retenta 5 vezes (1m/5m/30m/2h/12h) e então move o evento para a DLQ (`[09:17]`).
6. Admin consegue reprocessar evento da DLQ; usuário sem role ADMIN recebe 403; o replay fica logado com o autor (`[09:36]`).
7. Cliente consulta o histórico de entregas com sucesso/falha, payload, resposta e tempo de resposta (`[09:34]`).
8. Rotação de secret retorna nova secret e mantém a anterior aceita por 24h (`[09:21]`).
9. Rollback na transação de mudança de status não deixa evento na outbox; commit nunca perde evento (`[09:40]`–`[09:41]`).
10. Revisão de segurança da Sofia concluída antes do deploy (`[09:46]`).

## 12. Estratégia de testes e validação

- **Testes ponta a ponta** da integração `changeStatus` → outbox → worker → entrega, incluídos na estimativa de sprints (`[09:46] Larissa`: "integração no order.service e testes ponta a ponta"), seguindo o padrão existente de `tests/orders.test.ts` (vitest + supertest).
- **Testes transacionais:** commit insere evento; rollback (ex.: estoque insuficiente) não insere; filtro na inserção respeitado.
- **Testes do worker:** processamento FIFO, marcação de entregue, agendamento de retry nos intervalos definidos, movimentação para DLQ na 5ª falha, replay.
- **Testes de segurança:** assinatura HMAC verificável, rejeição de URL http, secrets ausentes de logs e de listagens; **revisão manual de segurança** da Sofia sobre HMAC e geração de secret, com 2 dias úteis reservados antes do deploy (`[09:46]`).
- **Validação com clientes:** Marcos comunica os clientes e documenta a integração (incluindo at-least-once e dedup) no portal de desenvolvedor (`[09:26]`, `[09:47]`); a adoção pelos três clientes valida a feature (seção 4).
