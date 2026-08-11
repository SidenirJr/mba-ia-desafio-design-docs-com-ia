# Tracker de Rastreabilidade

Referência cruzada entre cada item registrado no pacote de documentação e sua origem — na transcrição da reunião (`TRANSCRICAO.md`, formato `[hh:mm] Nome`) ou no código-fonte da aplicação (caminho do arquivo). Itens marcados como *derivação* no resumo são especificações de implementação construídas sobre um requisito explícito da fonte indicada.

## PRD (`docs/PRD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Clientes fazem polling no GET /orders; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Contexto | Pedido formal de Atlas Comercial, MaxDistribuição e Nova Cargo; risco de churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | docs/PRD.md | Restrição | Escopo outbound apenas: só enviamos, clientes não enviam para nós | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo/Métrica | Latência de notificação < 10 segundos ("tempo real" para o cliente) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo/Métrica | Prazo: fim de novembro, plano de 3 sprints | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Reter os 3 clientes solicitantes / reduzir polling na API | TRANSCRICAO | [09:00] Marcos |
| PRD-ESC-01 | docs/PRD.md | Fora de escopo | E-mail de aviso de webhook falhando adiado para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-ESC-02 | docs/PRD.md | Fora de escopo | Dashboard visual descartado; painel é projeto do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-ESC-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-ESC-04 | docs/PRD.md | Fora de escopo | Arquivamento de linhas entregues (~30 dias) fora do escopo da feature | TRANSCRICAO | [09:08] Diego |
| PRD-ESC-05 | docs/PRD.md | Fora de escopo | Múltiplos workers em paralelo é "problema do futuro" | TRANSCRICAO | [09:13] Diego |
| PRD-RF-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook via POST; secret gerada pelo sistema e devolvida na criação; lista de status | TRANSCRICAO | [09:31] Marcos |
| PRD-RF-01b | docs/PRD.md | Requisito Funcional | customer_id explícito no body/path; JWT é do usuário operador | TRANSCRICAO | [09:32] Larissa |
| PRD-RF-02 | docs/PRD.md | Requisito Funcional | Editar webhook via PATCH | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-03 | docs/PRD.md | Requisito Funcional | Remover webhook via DELETE | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-04 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer via GET | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-05 | docs/PRD.md | Requisito Funcional | Filtro por lista de status assinados por endpoint | TRANSCRICAO | [09:33] Marcos |
| PRD-RF-06 | docs/PRD.md | Requisito Funcional | Payload JSON: event_id, event_type, timestamp, order_id, order_number, from/to_status, customer_id, total_cents; sem items | TRANSCRICAO | [09:43] Diego |
| PRD-RF-07 | docs/PRD.md | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Diego |
| PRD-RF-07b | docs/PRD.md | Requisito Funcional | Header X-Webhook-Id para cliente com vários cadastros | TRANSCRICAO | [09:44] Sofia |
| PRD-RF-08 | docs/PRD.md | Requisito Funcional | Histórico de entregas: últimos 100, sucesso/falha, payload, response, tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-RF-09 | docs/PRD.md | Requisito Funcional | Rotação de secret via API com grace period de 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-RF-10 | docs/PRD.md | Requisito Funcional | Replay de DLQ via endpoint admin, role ADMIN, com log de auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-RF-11 | docs/PRD.md | Requisito Funcional | Retry automático com backoff; DLQ após esgotar tentativas | TRANSCRICAO | [09:15] Diego |
| PRD-RF-12 | docs/PRD.md | Requisito Funcional | Recusar URL não-https com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-PERM-01 | docs/PRD.md | Requisito Funcional | CRUD de webhooks com qualquer role autenticada nesta fase | TRANSCRICAO | [09:37] Sofia |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Polling de 2s; latência mínima de 2s no pior caso, aceita | TRANSCRICAO | [09:10] Larissa |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Envio não pode bloquear a transação de mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | Consistência: commit registra evento, rollback descarta junto | TRANSCRICAO | [09:06] Diego |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | Garantia at-least-once; cliente deduplica | TRANSCRICAO | [09:24] Diego |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Ordering só por order_id e enquanto single-worker; limitação documentada | TRANSCRICAO | [09:13] Larissa |
| PRD-RNF-06 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256, secret por endpoint, rotação 24h, TLS obrigatório | TRANSCRICAO | [09:22] Sofia |
| PRD-RNF-07 | docs/PRD.md | Requisito Não Funcional | Limite de payload 64KB; excedeu, erro (não trunca) | TRANSCRICAO | [09:24] Larissa |
| PRD-RNF-08 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s por chamada de entrega | TRANSCRICAO | [09:42] Diego |
| PRD-RNF-09 | docs/PRD.md | Requisito Não Funcional | Payload enxuto sem items; detalhes via GET /orders/:id | TRANSCRICAO | [09:43] Diego |
| PRD-RNF-10 | docs/PRD.md | Requisito Não Funcional | Reuso máximo dos padrões existentes; sem infra nova | TRANSCRICAO | [09:30] Larissa |
| PRD-RISCO-01 | docs/PRD.md | Risco | Vazamento de secret por cliente (incidente já ocorrido) | TRANSCRICAO | [09:22] Diego |
| PRD-RISCO-02 | docs/PRD.md | Risco | Perda do prazo e churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-03 | docs/PRD.md | Risco | Indisponibilidade prolongada de cliente (caso real de 2h) | TRANSCRICAO | [09:16] Diego |
| PRD-RISCO-04 | docs/PRD.md | Risco | Acúmulo de eventos na outbox degradando o worker | TRANSCRICAO | [09:07] Bruno |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança da Sofia (HMAC/secret), mínimo 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal de desenvolvedor (at-least-once, integração) | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Transação e máquina de estados de pedidos como ponto de acoplamento | CODIGO | src/modules/orders/order.service.ts |
| PRD-TEST-01 | docs/PRD.md | Estratégia de teste | Testes ponta a ponta incluídos na estimativa de sprints | TRANSCRICAO | [09:46] Larissa |
| PRD-TEST-02 | docs/PRD.md | Estratégia de teste | Padrão de testes existente (vitest + supertest) como base | CODIGO | tests/orders.test.ts |

## RFC (`docs/RFC.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-PROP-01 | docs/RFC.md | Decisão | Padrão outbox: evento inserido na mesma transação SQL da mudança de status | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker separado com polling de 2s lendo pendentes mais antigos | TRANSCRICAO | [09:09] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Retry backoff 1m/5m/30m/2h/12h e DLQ | TRANSCRICAO | [09:17] Diego |
| RFC-PROP-04 | docs/RFC.md | Decisão | HMAC-SHA256, secret por endpoint, rotação com grace 24h | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-05 | docs/RFC.md | Decisão | At-least-once com dedup por X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-06 | docs/RFC.md | Decisão | Novo módulo src/modules/webhooks seguindo estrutura padrão | TRANSCRICAO | [09:27] Bruno |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono no service de orders — travaria mudanças de status; rollback inviável | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams — infra nova, overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger de banco — MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Exactly-once — complexidade de coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Retry indefinido ou apenas 3 tentativas | TRANSCRICAO | [09:15] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e implementar se virar problema | TRANSCRICAO | [09:39] Diego |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Escala para múltiplos workers (particionar por order_id ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | E-mail de falha ao cliente na próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Política exata de retenção/arquivamento da outbox | TRANSCRICAO | [09:08] Diego |
| RFC-QA-05 | docs/RFC.md | Questão em aberto | Endurecimento futuro das roles do CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-IMP-01 | docs/RFC.md | Impacto | Única alteração no fluxo de negócio existente: changeStatus chama publishWebhookEvent(tx, ...); demais toques são aditivos | TRANSCRICAO | [09:41] Bruno |
| RFC-IMP-02 | docs/RFC.md | Impacto | Ponto exato da alteração: transação do changeStatus | CODIGO | src/modules/orders/order.service.ts |

## ADRs (`docs/adrs/`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, atômico com a transação de status ("Tá decidido então: outbox em MySQL") | TRANSCRICAO | [09:08] Larissa |
| ADR-001b | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Transação de changeStatus que o outbox precisa integrar (orders + history + estoque) | CODIGO | src/modules/orders/order.service.ts |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker como processo separado; polling 2s; entry src/worker.ts + npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h, DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com grace 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id (UUID gerado na entrada da outbox) | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo: AppError, Pino, error middleware, módulos, Zod, códigos de erro | TRANSCRICAO | [09:30] Larissa |
| ADR-006b | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Referência de código | Hierarquia de erros reutilizada como modelo (InsufficientStockError etc.) | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006c | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Referência de código | Padrão requireRole('ADMIN') já aplicado em rota existente | CODIGO | src/modules/users/user.routes.ts |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Payload renderizado como snapshot na inserção da outbox | TRANSCRICAO | [09:52] Larissa |
| ADR-008 | docs/adrs/ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md | Decisão | Filtro por status aplicado na inserção; sem assinante, nem insere | TRANSCRICAO | [09:34] Bruno |

## FDD (`docs/FDD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-FLX-01 | docs/FDD.md | Fluxo | publishWebhookEvent(tx, order, fromStatus, toStatus) — função que recebe o tx da transação atual | TRANSCRICAO | [09:41] Bruno |
| FDD-FLX-02 | docs/FDD.md | Fluxo | Falha na inserção da outbox → rollback da mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-FLX-03 | docs/FDD.md | Fluxo | Worker lê pendentes mais antigos em batch pequeno; índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-FLX-04 | docs/FDD.md | Fluxo | Replay recoloca evento da DLQ na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-05 | docs/FDD.md | Fluxo (derivação) | Duas assinaturas em X-Signature durante grace period — derivado da validade paralela de 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-FLX-06 | docs/FDD.md | Fluxo (derivação) | Semântica de DELETE: remoção lógica preservando histórico, com descarte dos eventos pendentes — derivada de "DELETE pra remover" | TRANSCRICAO | [09:33] Bruno |
| FDD-FLX-07 | docs/FDD.md | Restrição (derivação) | Ordering por order_id vale só sem retry no meio — refinamento da limitação de ordering single-worker | TRANSCRICAO | [09:12] Diego |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | webhook_endpoints: url + secret + customer_id + estado ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | Outbox com status pendente/processando/falhou/entregue e índices | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | webhook_dead_letter: payload, motivo da falha, timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | webhook_deliveries: sucesso/falha, payload, response, tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-05 | docs/FDD.md | Modelo de dados | UUID como chave em todas as tabelas novas ("tudo é uuid") | TRANSCRICAO | [09:51] Larissa |
| FDD-DADOS-06 | docs/FDD.md | Modelo de dados | Convenções dos modelos (uuid Char(36), @@map, índices) seguem o schema existente | CODIGO | prisma/schema.prisma |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks: url, lista de status; secret gerada e devolvida só na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | PATCH, DELETE e GET de webhooks por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries (últimos 100 envios) | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | Endpoint de rotação de secret pela API | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | Payload outbound: event_id, event_type "order.status_changed", ISO 8601, campos básicos, sem items | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | Headers outbound: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id, Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Envelope de erro { error: { code, message, details } } e paginação { data, pagination } reutilizados | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Formato de order_number nos exemplos (ORD-000042) segue o gerador existente | CODIGO | src/modules/orders/order.service.ts |
| FDD-ERR-01 | docs/FDD.md | Matriz de erros | Códigos citados nominalmente: WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Matriz de erros | Prefixo WEBHOOK_ para tudo do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-03 | docs/FDD.md | Matriz de erros (derivação) | WEBHOOK_PAYLOAD_TOO_LARGE — payload > 64KB vai direto à DLQ sem bloquear a mudança de status (derivação do "erro caso ultrapasse") | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-04 | docs/FDD.md | Matriz de erros | Novas classes estendem NotFoundError/BadRequestError/UnprocessableEntityError existentes | CODIGO | src/shared/errors/http-errors.ts |
| FDD-SEC-01 | docs/FDD.md | Segurança (derivação) | Validação anti-SSRF de URLs (recusar destinos internos) — derivada da validação de URL https e sinalizada para a revisão de segurança | TRANSCRICAO | [09:23] Sofia |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10s por chamada; estourou → falha e retry | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Progressão de backoff 1m/5m/30m/2h/12h (~15h de janela) | TRANSCRICAO | [09:17] Diego |
| FDD-RES-03 | docs/FDD.md | Resiliência | Teto de 5 tentativas antes da DLQ | TRANSCRICAO | [09:16] Larissa |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Pino como logger único do projeto, nada novo | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log de auditoria de quem executou replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Redação de campos sensíveis (redactPaths) estendida para secrets de webhook | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Correlação por X-Request-Id no lado da API (padrão existente) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-05 | docs/FDD.md | Observabilidade (derivação) | Latência fim-a-fim e taxa de sucesso derivadas de webhook_deliveries (durationMs exigido pelo histórico) | TRANSCRICAO | [09:34] Marcos |
| FDD-DEP-01 | docs/FDD.md | Dependência | Worker com PrismaClient próprio (instância por processo), mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| FDD-DEP-02 | docs/FDD.md | Dependência | Entry-point src/worker.ts e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus estendido com publishWebhookEvent dentro do $transaction existente | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Máquina de estados como fonte dos status assináveis (z.nativeEnum(OrderStatus)) | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | requireRole('ADMIN') protege o replay; authenticate protege o módulo | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Error middleware central captura as novas classes sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | validate({ body, params, query }) com schemas Zod do módulo | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Router do módulo registrado no buildApiRouter; wiring em buildControllers | CODIGO | src/routes/index.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Bootstrap de src/server.ts como modelo do worker (env, prisma, shutdown) | CODIGO | src/server.ts |
| FDD-INT-08 | docs/FDD.md | Integração | createPrismaClient() reutilizado para a instância do worker | CODIGO | src/config/database.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Novo script "worker" ao lado dos scripts existentes | CODIGO | package.json |
| FDD-INT-10 | docs/FDD.md | Integração | paginated() reutilizado nas listagens do módulo | CODIGO | src/shared/http/response.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Estrutura do módulo (controller/service/repository/routes/schemas) em src/modules/webhooks | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-12 | docs/FDD.md | Integração | Processador do worker como arquivo do módulo (webhook.processor.ts) | TRANSCRICAO | [09:28] Bruno |
| FDD-TEST-01 | docs/FDD.md | Critério de aceite | Testes ponta a ponta na estimativa; revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |

## Estatísticas de cobertura

- **Total de linhas:** 124
- **Fonte TRANSCRICAO:** 102 (~82%) — todas com timestamp e falante no formato `[hh:mm] Nome`
- **Fonte CODIGO:** 22 (~18%) — todas com caminho de arquivo existente no repositório
- Itens do tipo *derivação* (6) especificam implementação a partir de requisito explícito da fonte citada, conforme sinalizado no próprio documento de origem.
