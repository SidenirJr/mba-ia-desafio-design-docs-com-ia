# ADR-006 — Reuso máximo dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), consolidado por Larissa em `[09:30]`: "reuso máximo do que já existe".

## Contexto

A codebase do OMS tem padrões claros e consolidados (`[09:27] Bruno`). Cada domínio é um módulo em `src/modules/` com controller, service, repository, routes e schemas — ver `src/modules/orders/`, `src/modules/customers/`, `src/modules/products/`. A infraestrutura transversal já cobre erros, logging, validação e autorização. Introduzir padrões novos para o módulo de webhooks criaria inconsistência sem benefício.

## Decisão

O módulo de webhooks segue **exatamente os padrões existentes**:

1. **Estrutura modular**: nova pasta `src/modules/webhooks/` com controller, service, repository, routes e schemas, igual aos demais domínios (`[09:27] Bruno`). A lógica de processamento do worker fica em arquivo do módulo (ex.: `webhook.processor.ts`), com a entry-point `src/worker.ts` separada (`[09:28] Bruno`).
2. **Erros**: reutilizar a hierarquia `AppError` (`src/shared/errors/app-error.ts`) e as classes específicas de `src/shared/errors/http-errors.ts` como modelo (a exemplo de `InsufficientStockError` e `InvalidStatusTransitionError`). Todos os códigos de erro do módulo usam **prefixo `WEBHOOK_`** — ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` (`[09:28] Bruno`, `[09:29] Larissa`).
3. **Logging**: Pino, já configurado em `src/shared/logger/index.ts` e usado no projeto inteiro — nada novo (`[09:29] Bruno`).
4. **Error handling**: o middleware centralizado `src/middlewares/error.middleware.ts` já trata `AppError`, `ZodError` e erros do Prisma; os erros do módulo de webhooks são capturados sem nenhuma mudança nele (`[09:29] Bruno`).
5. **Validação**: schemas Zod por módulo, aplicados com o `validate` de `src/middlewares/validate.middleware.ts` (`[09:30] Larissa`; validação de URL `https` em `[09:23] Sofia`).
6. **Autorização**: `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts` — o endpoint de replay da DLQ usa `requireRole('ADMIN')` como já ocorre em `src/modules/users/user.routes.ts` (`[09:36] Larissa`).
7. **Banco**: mesmo MySQL e mesmo Prisma; o worker abre **instância própria de `PrismaClient`** (é por processo), com a mesma `DATABASE_URL` (`[09:30] Bruno`), usando a fábrica `createPrismaClient` de `src/config/database.ts`.
8. **Identificadores**: UUID em todas as novas tabelas, seguindo o padrão do projeto — "tudo é uuid" (`[09:51] Larissa`).

## Alternativas Consideradas

### 1. Introduzir stack ou estrutura própria para o módulo (novo logger, nova organização de pastas, ids auto-incrementais)

Descartada ao longo da discussão (`[09:29] Bruno`: "não vamos botar nada novo"; `[09:51] Larissa`: auto-incremento rejeitado em favor de UUID). Padrões divergentes aumentariam custo cognitivo, duplicariam infraestrutura já testada em produção e quebrariam a consistência que hoje permite a qualquer pessoa do time transitar entre módulos.

## Consequências

**Positivas:**

- Curva de aprendizado zero para o time: webhooks se parece com qualquer outro módulo da casa.
- Erros, logs e validação ganham de graça o comportamento já testado (error middleware, redação de campos sensíveis no Pino, formato de resposta de erro).
- Menos código novo para revisar na janela de segurança da Sofia.

**Negativas / trade-offs:**

- O módulo herda as limitações da stack atual (ex.: polling em vez de mecanismos reativos, ver [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).
- Acopla o módulo às convenções atuais: uma eventual mudança de padrão do projeto arrasta o módulo de webhooks junto.

## Referências

- Transcrição: `[09:27]`–`[09:30]`, `[09:36]`, `[09:51]`
- Código: `src/modules/orders/` (modelo de estrutura), `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/shared/logger/index.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/modules/users/user.routes.ts`, `src/config/database.ts`
- Relacionados: [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)
