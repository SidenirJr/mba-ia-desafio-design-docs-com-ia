# ADR-008 — Filtro de eventos por status aplicado na inserção da outbox

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), em `[09:34]`.

## Contexto

Cada endpoint de webhook escolhe quais eventos quer receber: uma lista dos status de pedido que ele quer ouvir — ex.: "só quero saber quando vira SHIPPED e DELIVERED" (`[09:33] Marcos/Bruno`). A questão colocada por Diego (`[09:34]`): esse filtro é aplicado **na inserção do evento na outbox** ou **na hora de enviar**?

## Decisão

Filtrar **na inserção** (`[09:34] Bruno`, com concordância de Diego): ao publicar o evento dentro da transação de `changeStatus`, o sistema verifica quais webhooks ativos do customer assinam aquele status de destino. Se nenhum webhook do customer quer aquele status, **nem insere** a linha — economiza espaço na tabela (`[09:34] Bruno`). Quando há assinantes, insere-se o evento para cada webhook interessado.

## Alternativas Consideradas

### 1. Inserir todos os eventos e filtrar na hora do envio

Levantada por Diego em `[09:34]` e descartada na mesma discussão. Manteria na outbox linhas que nunca serão entregues, inflando a tabela cujo crescimento já é uma preocupação (`[09:07] Bruno`) e gastando ciclos do worker para descartar eventos que ninguém assina. A flexibilidade extra (mudar o filtro e receber eventos retroativos) não foi um requisito de nenhum cliente.

## Consequências

**Positivas:**

- Outbox menor: só entra linha que tem destinatário real, alinhado à preocupação de performance da tabela (`[09:07]`–`[09:08]`).
- Worker mais simples: tudo que está pendente na outbox deve ser enviado, sem lógica de filtragem no consumo.

**Negativas / trade-offs:**

- A decisão de filtragem fica congelada no momento da transição: se o cliente alterar a lista de status assinados depois, a mudança só vale para eventos futuros — não há reprocessamento retroativo de transições passadas.
- A consulta aos webhooks ativos do customer acontece dentro da transação de `changeStatus` (`src/modules/orders/order.service.ts`), adicionando uma leitura à transação. Custo pequeno frente às operações que ela já realiza (update de order, insert em history, updates de estoque).

## Referências

- Transcrição: `[09:33]`–`[09:34]`, `[09:07]`–`[09:08]`
- Código: `src/modules/orders/order.service.ts` (método `changeStatus`)
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)
