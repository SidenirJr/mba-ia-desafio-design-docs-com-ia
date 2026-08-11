# ADR-007 — Payload do evento renderizado como snapshot na inserção da outbox

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), fechado em `[09:52]` ("snapshot. Decidido").

## Contexto

Dúvida final levantada por Bruno (`[09:51]`): o evento na outbox guarda o **payload já renderizado**, ou guarda só o `order_id` e renderiza na hora do envio? A diferença aparece quando o pedido muda entre a inserção do evento e o envio efetivo (que pode acontecer horas depois, dada a política de retry do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)).

## Decisão

O payload é **renderizado no momento da inserção** na outbox — um snapshot do estado do pedido no instante da mudança de status (`[09:52] Larissa`). Se o pedido mudar depois, o evento ainda reflete o estado de quando aquele status mudou; renderizar tardiamente criaria "caso esquisito" (`[09:52] Larissa`). Diego e Bruno concordaram (`[09:52]`).

O snapshot usa o formato de payload definido em `[09:43]`: JSON com `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos da order como `total_cents` — **sem items**, para não inflar; cliente que quiser detalhes consulta `GET /orders/:id` (`[09:43] Diego`).

## Alternativas Consideradas

### 1. Guardar só `order_id` e renderizar o payload na hora do envio

Descartada (`[09:51]`–`[09:52]`). Entre a inserção e o envio (potencialmente ~15h depois, no limite do retry), o pedido pode ter avançado para outro status. O payload renderizado tardiamente descreveria um evento que não corresponde mais à transição que o originou — por exemplo, um evento de `PAID` enviado quando o pedido já está `SHIPPED` carregaria dados inconsistentes com o `to_status` anunciado.

## Consequências

**Positivas:**

- O evento é imutável e historicamente fiel: descreve o pedido como ele estava na transição, independente de quando for entregue ou reentregue.
- Reenvio (retry, replay da DLQ) é trivial: o payload está pronto na linha da outbox, sem depender de novo acesso às tabelas de pedido.
- O payload persistido é exatamente o que foi assinado e enviado — simplifica auditoria e o histórico de entregas.

**Negativas / trade-offs:**

- A linha da outbox fica maior (JSON completo em vez de uma referência). Mitigado pelo payload enxuto sem items (`[09:43] Diego`) e pelo limite de 64KB por evento (`[09:24] Larissa`).
- Dados do snapshot podem divergir do estado atual do pedido no momento da entrega — comportamento desejado, mas que precisa estar documentado para o cliente.

## Referências

- Transcrição: `[09:43]`, `[09:51]`–`[09:52]`
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)
