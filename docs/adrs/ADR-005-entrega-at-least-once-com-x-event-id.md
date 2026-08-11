# ADR-005 — Garantia de entrega at-least-once com deduplicação via `X-Event-Id`

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), registrado por Larissa em `[09:26]`.

## Contexto

Com outbox + worker + retry ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), existe a possibilidade de o mesmo evento ser enviado mais de uma vez — por exemplo, se o worker envia, o cliente recebe, mas a confirmação de entrega falha antes de marcar o evento como entregue. É preciso definir qual semântica de entrega o sistema garante e como o cliente lida com duplicatas.

## Decisão

Garantir **at-least-once**: pode acontecer de o cliente receber o mesmo evento duas vezes, e ele tem que estar preparado (`[09:24] Diego`).

Para permitir deduplicação do lado do cliente:

- Cada evento carrega um **`event_id` UUID, gerado quando o evento entra na outbox**, único por evento, enviado no header **`X-Event-Id`** (`[09:25] Diego`).
- Se o cliente receber duas vezes, ele deduplica pelo `event_id` do lado dele (`[09:25] Diego`).
- O comportamento será documentado com destaque no portal de desenvolvedor para os clientes (`[09:26] Marcos`).

## Alternativas Consideradas

### 1. Garantia exactly-once

Descartada (`[09:25] Diego`). Exigiria coordenação dos dois lados (nós e cada cliente) e ficaria muito mais complexa. At-least-once com `event_id` "resolve 99% dos casos" e é o padrão de mercado — Stripe e GitHub fazem assim (`[09:25] Diego`).

## Consequências

**Positivas:**

- Semântica simples e robusta: em qualquer dúvida (timeout, falha pós-envio), o sistema reenvia — nenhum evento é perdido.
- Alinhada ao padrão de mercado (Stripe, GitHub), o que facilita a vida de clientes que já integram com webhooks de terceiros.
- O `event_id` na outbox também serve de chave de rastreabilidade em logs e no histórico de entregas.

**Negativas / trade-offs:**

- Joga responsabilidade para o cliente (`[09:25] Sofia`): quem consome precisa implementar deduplicação por `X-Event-Id`. Mitigado com documentação destacada no portal de desenvolvedor (`[09:26] Marcos`).
- Duplicatas ocasionais são esperadas e não são bug — isso precisa estar claro no contrato público para não gerar tickets de suporte.

## Referências

- Transcrição: `[09:24]`–`[09:26]`
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)
