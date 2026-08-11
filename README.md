# Da Reunião ao Documento: Design Docs Gerados por IA — Processo de Produção

> Este README documenta o processo de produção do pacote de design docs do desafio. O enunciado original está no [repositório base do desafio](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia); a transcrição da reunião que serviu de fonte está intacta em [`TRANSCRICAO.md`](TRANSCRICAO.md).

## Sobre o desafio

Uma empresa que opera um Order Management System em produção decidiu, em uma reunião técnica de ~55 minutos, construir um Sistema de Webhooks de Notificação de Pedidos — mas nada foi registrado além da transcrição da call. O desafio é transformar essa transcrição, junto com o código existente da aplicação, em um pacote completo de documentação técnica: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade, em nível acionável o suficiente para o time de engenharia começar a implementar.

A regra central do desafio é a rastreabilidade: nenhum requisito, decisão ou restrição pode ser inventado — tudo precisa ter origem identificável na transcrição ou no código. Isso inclui o cuidado inverso: identificar o que foi explicitamente descartado ou adiado na reunião (e-mail de falha, dashboard, rate limiting) e garantir que essas coisas apareçam como fora de escopo, não como requisito. A IA é a ferramenta principal de produção; o papel humano é de maestro — dirigir, revisar criticamente e corrigir.

## Ferramentas de IA utilizadas

- **Claude Code (CLI) com o modelo Claude Fable 5** — ferramenta principal de todo o processo, usada em quatro papéis distintos:
  - **Exploração do código**: leitura dirigida dos módulos, middlewares, schema Prisma e testes para mapear os pontos de integração reais (transação do `changeStatus`, máquina de estados, hierarquia de erros, `requireRole`, logger Pino).
  - **Análise da transcrição**: extração estruturada de decisões fechadas, alternativas descartadas, questões adiadas e requisitos, cada item com timestamp e falante.
  - **Geração dos documentos**: produção de cada documento em Markdown, com revisão de fronteira entre eles (altura de produto no PRD, arquitetura no RFC, implementação no FDD).
  - **Verificação automatizada**: scripts `grep` gerados na própria sessão para validar que todo caminho de arquivo citado existe no repositório e que todo par `[hh:mm] Nome` citado existe na transcrição.
- **ChatGPT (OpenAI, modelo `gpt-5.6-sol`)** — usado como **revisor externo independente**: recebeu o pacote pronto e produziu um parecer crítico (problemas por documento e lista priorizada de correções). Os apontamentos foram triados de volta no Claude Code — a maioria confirmada e corrigida, dois refutados com verificação mecânica (detalhes na iteração 5, abaixo). Ter um segundo modelo, sem o viés de quem escreveu, foi o que pegou o off-by-one do retry.

## Workflow adotado

O trabalho seguiu a ordem sugerida no enunciado, com uma fase de verificação automatizada acrescentada ao final:

1. **Contextualização** — leitura integral do enunciado, da transcrição e dos arquivos-chave do código (`order.service.ts`, `order.status.ts`, erros, middlewares, logger, `schema.prisma`, rotas, `package.json`). Nenhum documento foi gerado antes de o mapa completo existir.
2. **Extração das decisões** — varredura da transcrição separando: 6 decisões principais, decisões secundárias (snapshot do payload, filtragem na inserção, UUID), itens descartados/adiados e requisitos funcionais/não funcionais, sempre com timestamp e falante.
3. **ADRs primeiro** (`docs/adrs/`) — 8 ADRs em formato MADR, um por decisão, cada um com as alternativas realmente discutidas na reunião e os trade-offs que motivaram o descarte.
4. **RFC** (`docs/RFC.md`) — proposta técnica consolidada em cima dos ADRs, concentrando as alternativas descartadas e as questões deixadas em aberto, com links para os ADRs.
5. **FDD** (`docs/FDD.md`) — especificação de implementação: modelo de dados, fluxos, contratos com payloads de exemplo, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e a seção de integração com o sistema existente, arquivo por arquivo.
6. **PRD** (`docs/PRD.md`) — produzido por último entre os grandes documentos, como consolidação de alto nível: problema, público, métricas, escopo e riscos.
7. **Tracker** (`docs/TRACKER.md`) — varredura dos documentos prontos gerando as linhas de rastreabilidade (124 na versão final: 82% com fonte na transcrição, 18% no código).
8. **Verificação** — scripts de validação (caminhos de arquivo e timestamps) e conferência item a item da checklist de critérios de aceite.
9. **README do processo** — este documento, por último.
10. **Revisão externa cruzada** — o pacote pronto foi submetido ao ChatGPT (modelo `gpt-5.6-sol`) para um parecer independente; os apontamentos foram triados no Claude Code (confirmados → corrigidos; refutados → defendidos com evidência) e o resultado está documentado na iteração 5.

A interação com a IA foi organizada por prompts dirigidos por fase — nunca um "gere tudo" único. Cada documento recebeu um prompt com o papel do documento, sua altura e suas restrições específicas, e o resultado foi revisado contra a transcrição antes de seguir para o próximo.

## Prompts customizados

Prompt de extração dirigida (fase 2) — o ponto importante é pedir explicitamente as três categorias, incluindo o que **não** entra:

```text
Leia TRANSCRICAO.md na íntegra. Extraia três listas separadas, cada item com
timestamp e falante no formato [hh:mm] Nome:

1. DECISÕES FECHADAS — algo que o grupo decidiu explicitamente (procure por
   "decidido", "tá fechado", "anotado", resumos da Larissa). Para cada uma,
   registre também as alternativas que foram discutidas e POR QUE foram
   descartadas.
2. DESCARTADO OU ADIADO — tudo que foi explicitamente deixado fora do escopo,
   empurrado para "próxima fase" ou "observar depois". Esses itens NÃO podem
   virar requisito em nenhum documento.
3. REQUISITOS — funcionais e não funcionais, com o valor exato falado
   (números de retry, intervalos, limites, timeouts, headers, campos).

Não interprete além do que foi dito: se um valor não foi falado, marque como
"não definido na reunião" em vez de sugerir um.
```

Prompt de verificação anti-alucinação (fase 8) — a rastreabilidade é tratada como critério executável, não como intenção:

```text
Para cada documento em docs/, faça duas verificações mecânicas:

1. Extraia todo caminho de arquivo citado (src/..., prisma/..., tests/...,
   package.json) e confirme com ls/grep que ele existe no repositório.
   Exceção permitida: arquivos que a feature PROPÕE criar (ex.: src/worker.ts),
   que devem estar sempre descritos como novos, nunca como existentes.
2. Extraia todo par [hh:mm] Nome citado e confirme com grep que essa
   combinação exata de timestamp e falante existe em TRANSCRICAO.md.

Liste qualquer citação que falhar. Depois confira o TRACKER.md: as estatísticas
de cobertura declaradas batem com a contagem real de linhas da tabela?
```

Além desses, cada documento teve um prompt de geração próprio delimitando a altura ("o RFC propõe e abre para revisão em 2–4 páginas; NÃO desça ao detalhe de contrato/payload, que pertence ao FDD") e as seções obrigatórias do enunciado.

## Iterações e ajustes

O pacote passou por um ciclo de geração por documento, duas passadas de verificação e um ciclo de revisão externa cruzada. Os principais momentos de correção:

1. **Estatísticas do tracker erradas na primeira versão.** A primeira geração do `TRACKER.md` declarou "90 linhas, 79% transcrição" no rodapé — números estimados pela IA, não contados. A recontagem mecânica na passada de verificação encontrou 121 linhas, com 99 de fonte TRANSCRICAO (~82%) e 22 de fonte CODIGO (~18%). O rodapé foi corrigido com os números reais. Lição: a IA estima com confiança; totais e percentuais precisam ser contados, não gerados.

2. **Tendência de inflar a matriz de erros.** A reunião nomeou apenas três códigos (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` — `[09:28] Bruno`) e o rascunho inicial da matriz do FDD caminhava para uma dúzia de códigos plausíveis porém sem origem. A matriz final ficou com os 3 códigos citados nominalmente mais 2 derivados de requisitos explícitos (limite de 64KB e replay de DLQ), com a derivação sinalizada no próprio FDD e no tracker — e os erros transversais (401, 403, validação) reaproveitando os códigos já existentes do projeto, como decidido em `[09:30]`.

3. **Detalhe de assinatura durante a rotação de secret.** A transcrição define que a secret antiga fica válida por 24h em paralelo (`[09:21] Sofia`), mas não diz como o envio é assinado nesse período. Em vez de apresentar uma solução como se tivesse sido decidida na reunião, o FDD especifica o envio de assinatura dupla no header `X-Signature` e marca explicitamente o mecanismo como derivação sujeita à revisão de segurança da Sofia — mantendo a fronteira entre o que foi decidido e o que é proposta de implementação.

4. **`src/worker.ts` no verificador de caminhos.** O script de validação acusou `src/worker.ts` como inexistente. Análise: correto — é o único arquivo citado que a feature ainda vai criar (proposto na própria reunião, `[09:11] Larissa`). Os documentos foram revisados para garantir que arquivos propostos aparecem sempre como "novos", distintos dos 22 caminhos de código existente citados, todos verificados.

5. **Ciclo de revisão externa cruzada.** Com o pacote concluído, submeti a entrega a uma revisão independente feita pelo ChatGPT (modelo `gpt-5.6-sol`). A triagem dos apontamentos confirmou a maioria e refutou dois com verificação mecânica — a contagem do tracker acusada como incorreta foi recontada por script e estava certa. Os confirmados geraram correções reais: **off-by-one no algoritmo de retry do FDD** (o pseudocódigo pulava o intervalo de 1min e executava só 4 retentativas; a conta da reunião — 5 intervalos somando ~15h — fecha com 5 retentativas e 6 envios); o **payload > 64KB deixou de abortar a mudança de status** (vai direto à DLQ, marcado como derivação a validar); **semântica de DELETE definida** (remoção lógica preservando histórico, marcada como derivação); **ADR-004 alinhado ao FDD** na assinatura durante rotação de secret; **caveat de ordering com retry** documentado; **nota anti-SSRF** adicionada e sinalizada para a revisão de segurança; e as frases de "única alteração em código existente" corrigidas para "única alteração no fluxo de negócio" (o FDD lista outros toques aditivos em arquivos existentes). O tracker ganhou 3 linhas de derivação (total: 124). Lição dupla: revisão cruzada entre modelos acha bugs de especificação que a autorrevisão não pegou — e também exige triagem, porque parte dos apontamentos estava simplesmente errada.

## Como navegar a entrega

```
.
├── README.md                → este documento (processo de produção)
├── TRANSCRICAO.md           → fonte primária (não alterada)
└── docs/
    ├── PRD.md               → por que e o quê (produto, escopo, requisitos, riscos)
    ├── RFC.md               → proposta técnica, alternativas e questões em aberto
    ├── FDD.md               → como construir: fluxos, contratos, erros, integração
    ├── TRACKER.md           → rastreabilidade de cada item à transcrição/código
    └── adrs/
        ├── ADR-001-outbox-no-mysql.md
        ├── ADR-002-worker-em-processo-separado-com-polling.md
        ├── ADR-003-retry-com-backoff-exponencial-e-dlq.md
        ├── ADR-004-hmac-sha256-com-secret-por-endpoint.md
        ├── ADR-005-entrega-at-least-once-com-x-event-id.md
        ├── ADR-006-reuso-dos-padroes-existentes-do-projeto.md
        ├── ADR-007-snapshot-do-payload-na-insercao.md
        └── ADR-008-filtragem-de-eventos-na-insercao-da-outbox.md
```

**Ordem de leitura sugerida** (do "porquê" ao "como"):

1. [`docs/PRD.md`](docs/PRD.md) — o problema, quem pediu e o que entra/não entra;
2. [`docs/RFC.md`](docs/RFC.md) — a proposta em nível de arquitetura, com as alternativas descartadas e o que ficou em aberto;
3. [`docs/adrs/`](docs/adrs/) — cada decisão isolada, com contexto e trade-offs (ordem numérica);
4. [`docs/FDD.md`](docs/FDD.md) — a especificação acionável para implementar;
5. [`docs/TRACKER.md`](docs/TRACKER.md) — a prova de origem de cada item, para auditar qualquer afirmação dos documentos acima.
