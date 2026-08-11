# ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), fechado por Sofia em `[09:22]`.

## Contexto

Os webhooks expõem eventos com dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir validar duas coisas: que a requisição veio realmente de nós, e que ninguém adulterou o payload no caminho (`[09:19] Sofia`). Já houve incidente real de cliente que vazou secret em log da aplicação dele (`[09:22] Diego`).

## Decisão

1. **Assinar o corpo do request com HMAC-SHA256**, enviando a assinatura no header `X-Signature`; o cliente verifica do lado dele com a secret compartilhada (`[09:20] Sofia`). HMAC-SHA256 é o padrão de mercado e todo cliente sério tem biblioteca para isso (`[09:20] Sofia`).
2. **Secret única por endpoint de webhook**, não uma secret global da plataforma — "senão se vaza uma, vaza tudo" (`[09:21] Sofia`). A tabela de configuração armazena url + secret + customer_id + estado ativo (`[09:21] Bruno/Sofia`).
3. **Secret rotacionável via API**: o cliente pode pedir uma nova secret por endpoint. Ao rotacionar, a secret antiga permanece válida por **24 horas em paralelo** (grace period), dando tempo de migrar os sistemas dele; depois disso a antiga morre (`[09:21] Sofia`).
4. A secret é **gerada pelo nosso sistema** e devolvida na criação do webhook (`[09:31] Marcos`) — o cliente não escolhe a própria secret.

Complementos de segurança decididos na mesma discussão (requisitos, não decisões arquiteturais separadas):

- **TLS obrigatório**: URL de webhook tem que ser `https`; cadastro com `http` é recusado com erro de validação no schema Zod (`[09:23] Sofia`).
- **Header `X-Timestamp`** com o timestamp do envio, permitindo ao cliente detectar replay attacks (`[09:44] Diego`).

## Alternativas Consideradas

### 1. Secret global da plataforma

Descartada (`[09:21] Sofia`). Uma única secret compartilhada por todos os clientes cria um ponto único de comprometimento: o vazamento de um cliente (cenário que já ocorreu, `[09:22] Diego`) exporia as entregas de todos.

### 2. Rotação sem grace period (troca imediata)

Implícita na discussão de `[09:21]`: trocar a secret instantaneamente quebraria a validação do lado do cliente até ele reconfigurar. O grace period de 24h com as duas secrets válidas em paralelo elimina a janela de quebra.

## Consequências

**Positivas:**

- Autenticidade e integridade do payload verificáveis pelo cliente com criptografia padrão de mercado.
- Raio de dano de um vazamento limitado a um único endpoint; recuperação sem downtime via rotação.
- Zero dependência nova: HMAC-SHA256 está no módulo `crypto` nativo do Node.

**Negativas / trade-offs:**

- Durante o grace period de 24h, duas secrets são válidas simultaneamente — janela em que uma secret comprometida ainda funciona. Aceito como troca pela migração sem quebra do lado do cliente.
- O worker precisa considerar a rotação ao assinar: durante o grace period, o envio carrega assinaturas das duas secrets (mecanismo especificado no FDD §5.6 como derivação, sujeito à revisão de segurança); o armazenamento acomoda a secret anterior com sua expiração.
- A revisão de segurança da Sofia sobre HMAC e geração de secret é etapa obrigatória antes do deploy, com pelo menos dois dias úteis reservados (`[09:46] Sofia`).

## Referências

- Transcrição: `[09:19]`–`[09:23]`, `[09:31]`, `[09:44]`, `[09:46]`
- Código: `src/middlewares/validate.middleware.ts` + padrão de schemas Zod dos módulos (ex.: `src/modules/orders/order.schemas.ts`) para a validação de URL `https`
- Relacionados: [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
