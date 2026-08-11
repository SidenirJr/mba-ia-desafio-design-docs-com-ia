# ADR-002 — Worker em processo separado consumindo a outbox via polling

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), registrado por Larissa em `[09:10]` e `[09:11]`.

## Contexto

Com o padrão Outbox adotado ([ADR-001](ADR-001-outbox-no-mysql.md)), é preciso definir **quem** lê a tabela `webhook_outbox` e **como**. Os clientes consideram "tempo real" qualquer entrega abaixo de 10 segundos (`[09:02] Marcos`). O projeto hoje tem uma única entry-point HTTP em `src/server.ts`.

## Decisão

1. **Consumo por polling**: o worker roda em loop e, a cada **2 segundos**, busca os eventos pendentes mais antigos na outbox, processa em batch pequeno e marca como entregues (`[09:09] Diego`). A latência mínima de entrega no pior caso é de 2 segundos, aceita explicitamente (`[09:10] Larissa`).
2. **Processo separado da API**: o worker não roda dentro da mesma instância da API — se a API reiniciar, o worker não pode morrer junto (`[09:11] Diego`). Será uma entry-point nova no projeto, `src/worker.ts`, espelhando o padrão de `src/server.ts`, com script `npm run worker` (`[09:11] Larissa`).
3. **Mesma stack, mesmo banco**: o worker conecta no mesmo MySQL, com a mesma `DATABASE_URL`, mas com **instância própria de `PrismaClient`**, porque `PrismaClient` é por processo (`[09:30] Bruno`).
4. **Single-worker por enquanto**: com um único worker processando em ordem de `created_at`, o cliente recebe os eventos de um mesmo pedido em ordem. Ordering é garantido **apenas por `order_id` e enquanto houver um único worker** — não há garantia de ordering global. Isso fica documentado como limitação conhecida (`[09:12]`–`[09:13] Diego/Larissa`). Os clientes nunca pediram ordering global (`[09:14] Marcos`).

## Alternativas Consideradas

### 1. Trigger no banco para reatividade (proposta de Bruno em `[09:09]`)

Descartada (`[09:09] Diego`). MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres. Triggers executam SQL, mas não notificam processos externos — para avisar o worker seria preciso improvisar (escrever em arquivo, bater em endpoint), o que fica frágil. Polling de 2 segundos atende o requisito de "abaixo de 10 segundos" com folga.

### 2. Worker dentro do mesmo processo da API

Descartada (`[09:11] Diego`). Se a API reinicia (deploy, crash), o consumo da outbox para junto. Processos separados isolam os ciclos de vida.

## Consequências

**Positivas:**

- Simplicidade operacional: nenhum broker ou mecanismo de push; só um processo Node a mais lendo o banco.
- Isolamento de falhas: deploy ou crash da API não interrompe a entrega de webhooks (e vice-versa).
- Latência de 2s no pior caso, bem dentro do requisito de 10s.

**Negativas / trade-offs:**

- Polling gera consultas constantes ao banco mesmo sem eventos pendentes. Mitigado por batch pequeno e índices em status e `created_at` (`[09:08] Diego`).
- Mesmo com worker único, a ordem de **recebimento** por pedido só se mantém enquanto as entregas sucedem na primeira tentativa: um evento em retry ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)) pode ser entregue após um evento posterior do mesmo pedido. Refinamento não discutido na reunião, documentado como extensão da limitação de ordering de `[09:12]`–`[09:13]`.
- Escalar para múltiplos workers em paralelo quebra a garantia de ordering por pedido. Se um dia for necessário, as opções levantadas foram particionamento por `order_id` ou lock pessimista — "problema do futuro, não agora" (`[09:13] Diego`). Registrado como questão em aberto no RFC.
- Um processo a mais para monitorar e manter no ar.

## Referências

- Transcrição: `[09:08]`–`[09:14]`, `[09:30]`
- Código: `src/server.ts` (modelo para a nova entry-point), `src/config/database.ts` (fábrica de `PrismaClient`), `package.json` (scripts)
- Relacionados: [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)
