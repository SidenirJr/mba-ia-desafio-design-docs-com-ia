# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) da feature de Sistema de Webhooks de Notificação de Pedidos, em formato MADR, nomeados como `ADR-NNN-titulo-em-kebab-case.md`. Todas as decisões têm origem na reunião técnica registrada em [`TRANSCRICAO.md`](../../TRANSCRICAO.md); a rastreabilidade completa está em [`docs/TRACKER.md`](../TRACKER.md).

| ADR | Decisão |
| --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL para publicação de eventos |
| [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado consumindo a outbox via polling (2s) |
| [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantia at-least-once com deduplicação via `X-Event-Id` |
| [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso máximo dos padrões existentes do projeto |
| [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md) | Payload renderizado como snapshot na inserção da outbox |
| [ADR-008](ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md) | Filtro de eventos por status aplicado na inserção da outbox |
