# ADR-003 — Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), registrado por Larissa em `[09:17]` e complementado em `[09:18]`–`[09:19]`.

## Contexto

Endpoints de clientes ficam fora do ar — já houve caso real de cliente com indisponibilidade de duas horas em manutenção planejada (`[09:16] Diego`). É preciso definir o que acontece quando a entrega de um webhook falha: quantas vezes tentar de novo, com que espaçamento, e o que fazer com eventos que esgotam as tentativas.

## Decisão

1. **Backoff exponencial com 5 tentativas**, na progressão **1m / 5m / 30m / 2h / 12h** — quase 15 horas entre a primeira falha e a última tentativa (`[09:17] Diego`, confirmado por Larissa em `[09:17]`). As cinco tentativas são **retentativas após a falha do envio inicial** (seis envios no total): é a leitura que fecha a conta da reunião — os cinco intervalos somam ~14,6h, as "quase 15 horas" citadas.
2. Após esgotar as 5 retentativas, o evento é considerado **falha permanente** e movido para a **DLQ (dead letter queue)** (`[09:15] Diego`).
3. A DLQ é uma **tabela separada** (`webhook_dead_letter`), guardando payload, motivo da falha e timestamp — mantém a leitura da outbox principal limpa e serve de evidência para debug e reprocessamento (`[09:18] Diego`).
4. Reprocessamento é **manual, via endpoint admin**: `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente (`[09:18] Diego`). O endpoint exige **role ADMIN** e registra em log quem executou o replay, para auditoria (`[09:36] Sofia/Larissa`), reaproveitando o `requireRole` existente em `src/middlewares/auth.middleware.ts`.

Falha, para fins de retry, inclui timeout: chamadas que não respondem em 10 segundos são tratadas como falha e marcadas para retry (`[09:42] Diego`).

## Alternativas Consideradas

### 1. Três tentativas, mais agressivo (proposta de Bruno em `[09:16]`)

Descartada (`[09:16] Diego`). Três tentativas cobririam só ~30 minutos; um cliente com indisponibilidade de duas horas (caso que já aconteceu) perderia eventos definitivamente por uma janela curta demais.

### 2. Retry indefinido com backoff

Descartada (`[09:15] Diego`). Eventos ficariam pendurados para sempre se o cliente simplesmente sumiu. Cinco tentativas cobrem uma janela de 12–24 horas, suficiente — "se um cliente cair por 15 horas, ele já está com problema sério dele" (`[09:17] Marcos`).

### 3. Marcar como `failed` na própria outbox, sem tabela separada

Descartada (`[09:17] Larissa` levantou; `[09:18] Diego` respondeu). Sujaria a leitura da outbox principal e misturaria fila ativa com registro histórico de falhas permanentes. Tabela separada dá evidência limpa para debug e reprocessamento.

## Consequências

**Positivas:**

- Tolerância a indisponibilidades reais de clientes (janela de ~15h cobre manutenções longas).
- Nenhum evento é perdido silenciosamente: falha permanente vira linha na DLQ, auditável e reprocessável.
- Outbox principal permanece enxuta, contendo apenas a fila ativa.

**Negativas / trade-offs:**

- Evento de um cliente com problema prolongado pode levar ~15h até ser declarado falha permanente — aceito pelo negócio (`[09:17] Marcos`).
- Reprocessamento manual exige intervenção humana com role ADMIN; não há reenvio automático a partir da DLQ. Notificação proativa ao cliente (e-mail) ficou explicitamente para uma próxima fase (`[09:37] Larissa`).
- Mais uma tabela para manter e monitorar.

## Referências

- Transcrição: `[09:14]`–`[09:19]`, `[09:35]`–`[09:36]`, `[09:42]`
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`)
- Relacionados: [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)
