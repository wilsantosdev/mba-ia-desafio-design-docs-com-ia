# Da Reunião ao Documento — Design Docs Gerados por IA (Webhooks OMS)

## Sobre o Desafio

Este repositório entrega o pacote completo de documentação técnica e de produto para a feature **Sistema de Webhooks de Notificação de Pedidos** de um Order Management System (OMS) em Node.js, TypeScript, Express, Prisma e MySQL. O ponto de partida foi exclusivamente a gravação transcrita de uma reunião técnica de 55 minutos ([TRANSCRICAO.md](./TRANSCRICAO.md)) entre cinco participantes (Larissa, Marcos, Bruno, Diego e Sofia) somada ao código-fonte existente da aplicação.

O objetivo foi atuar como maestro no uso de IA para extrair decisões fechadas, separar requisitos reais de ideias descartadas ou adiadas, respeitar rigorosamente a altura e fronteira de cada documento (ADRs, RFC, FDD e PRD) e garantir rastreabilidade integral por meio de um Tracker anti-alucinação — mantendo a entrega **100% documental**, sem modificar nenhum arquivo de código (`src/`, `prisma/`, `tests/`) nem a transcrição original. *(Baseado no repositório original `devfullcycle/mba-ia-desafio-design-docs-com-ia`.)*

---

## Ferramentas de IA Utilizadas

- **Antigravity (agente de engenharia com Gemini):** ferramenta principal de leitura integral do codebase, análise estruturada de [TRANSCRICAO.md](./TRANSCRICAO.md), planejamento em modo `/plan`, redação dos Design Docs (ADRs, RFC, FDD, PRD e Tracker) e revisões críticas iterativas.
- **Obsidian + Obsidian MCP Connector:** utilizado para estruturar e acompanhar o plano do desafio em etapas (`POS IA/Design Docs com IA - Webhooks OMS/`), mantendo a matriz de evidências, biblioteca de prompts, log de decisões e checklist de critérios de aceite sincronizados fora do repositório.
- **Node.js CLI (auditoria documental read-only):** script de verificação automatizada executado ao final das iterações para validar literalmente 100% dos timestamps `[hh:mm] Nome` contra [TRANSCRICAO.md](./TRANSCRICAO.md), confirmar a existência física de todos os caminhos de código citados e checar integridade de links internos.

---

## Workflow Adotado

O trabalho foi planejado antes da execução (com aprovação explícita da arquitetura documental) e conduzido em **8 etapas sequenciais** na branch `feature/design-docs-webhooks` (derivada de `dev`, preservando `main` sem commits diretos):

1. **Exploração do Codebase e Extração de Evidências:** leitura completa de `TRANSCRICAO.md` e dos arquivos-chave do OMS (`prisma/schema.prisma`, `src/app.ts`, `src/routes/index.ts`, `src/server.ts`, `src/modules/orders/*`, `src/modules/users/user.routes.ts`, `src/middlewares/*`, `src/shared/*`, `src/config/*`, `tests/*`, `package.json` e `docker-compose.yml`), separando explicitamente o que entra, o que foi descartado e o que ficou em aberto.
2. **ADRs primeiro (`docs/adrs/ADR-001..007`):** formalização das 6 decisões arquiteturais centrais discutidas na call + 1 decisão explícita de encerramento (snapshot do payload na inserção e filtragem antecipada por status) no padrão MADR.
3. **RFC conciso (`docs/RFC.md`):** consolidação da proposta arquitetural em 2–4 páginas com os 5 participantes como revisores, alternativas descartadas com trade-offs, questões em aberto e links diretos para os 7 ADRs — sem duplicar o detalhamento do FDD.
4. **FDD detalhado (`docs/FDD.md`):** especificação acionável para desenvolvimento cobrindo modelagem Prisma, 4 fluxos com diagramas Mermaid, 7 endpoints HTTP sob `/api/v1` + contrato outbound, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e integração concreta com 10 caminhos reais do código base.
5. **PRD de produto (`docs/PRD.md`):** consolidação da visão de negócio (3 clientes B2B, metas quantitativas, escopo e 8 itens explicitamente fora de escopo, 12 requisitos funcionais, RNFs, riscos e estratégia de testes com Vitest/Supertest).
6. **Tracker de rastreabilidade (`docs/TRACKER.md`):** mapeamento de 86 itens entre os documentos e sua origem exata (`TRANSCRICAO` ou `CODIGO`).
7. **Revisões críticas e auditoria automatizada:** 4 ciclos de refinamento verificando fronteiras entre documentos, bugs lógicos na especificação (como contagem de retry), aderência ao código real e validação automatizada de timestamps/caminhos.
8. **README do processo e verificação final:** documentação da jornada, validação do `git diff` (zero alteração no código da aplicação) e fechamento do checklist de aceite.

---

## Prompts Customizados

Abaixo estão três prompts específicos estruturados e utilizados durante a produção para impedir respostas genéricas e evitar alucinações:

### 1. Extração Estruturada e Filtragem (Inclusões vs. Exclusões)
```text
Leia integralmente TRANSCRICAO.md e os arquivos de arquitetura do OMS (prisma/schema.prisma,
src/modules/orders/order.service.ts, src/app.ts, src/middlewares/*, src/shared/*).

Produza uma Matriz de Evidências estritamente rastreável separada em 4 blocos:
1. Contexto de negócio, clientes nominais, prazos e metas quantitativas.
2. Decisões técnicas FECHADAS (com timestamp exato no formato [hh:mm] Nome).
3. Ideias EXPLICITAMENTE DESCARTADAS ou FORA DE ESCOPO (com motivo do descarte e timestamp).
4. Questões EM ABERTO / ADIADAS para decisão futura.

Regras rígidas:
- Não invente requisitos, SLA ou restrições que não estejam em TRANSCRICAO.md ou no código.
- Diferencie claramente arquivos que JÁ EXISTEM no repositório de arquivos novos propostos.
```

### 2. Geração de ADRs MADR Aderentes ao Codebase
```text
Com base na Matriz de Evidências aprovada, produza os ADRs em docs/adrs/ no padrão
ADR-NNN-titulo-em-kebab-case.md usando formato MADR:
Status, Contexto, Decisão, Alternativas Consideradas (pelo menos 1 alternativa real
discutida na reunião com prós/contras e motivo do descarte), Consequências (positivas,
negativas e trade-off explícito) e Referências (timestamps e arquivos reais).

Restrições:
- Escreva em nível de decisão arquitetural, sem colar código de implementação do FDD.
- Referencie apenas caminhos de arquivo reais verificados no repositório (ex.:
  src/modules/orders/order.service.ts, src/shared/logger/index.ts, prisma/schema.prisma).
- Destaque explicitamente limitações conhecidas (ex.: single-worker e ordering por order_id).
```

### 3. Revisão Crítica de Fronteira e Auditoria Anti-Alucinação
```text
Faça uma revisão crítica cruzada entre docs/RFC.md, docs/FDD.md, docs/PRD.md e
docs/adrs/ADR-001..007 aplicando 4 checagens obrigatórias:
1. Fronteira: o RFC deve ter 2–4 páginas e NÃO pode repetir payloads JSON, schema Prisma
   ou tabela completa de erros WEBHOOK_* (que pertencem ao FDD).
2. Contradições de implementação: valide se a máquina de estados de retry no FDD fecha
   matematicamente com os 5 intervalos 1m/5m/30m/2h/12h (~14h36m entre 1ª falha e última
   tentativa) e se o payload outbound respeita snake_case vs camelCase do Prisma.
3. Aderência ao código: confira prefixo /api/v1 (src/app.ts), redactPaths do Pino
   (src/shared/logger/index.ts) e helper paginated() (src/shared/http/response.ts).
4. Rastreabilidade: mapeie os itens em docs/TRACKER.md com formato exato [hh:mm] Nome
   ou caminho real existente; qualquer item sem origem verificável deve ser corrigido ou removido.
```

---

## Iterações e Ajustes

O pacote passou por **4 ciclos concretos de revisão e correção** até atingir consistência integral:

1. **Iteração 1 — Corte de escopo e contenção de fronteira (RFC vs. FDD):** na consolidação inicial, havia risco de itens apenas citados na reunião (como alerta por e-mail, rate limiting de saída e arquivamento pós-30 dias da outbox) serem tratados como requisitos, e de detalhes de payload/schema vazarem para o RFC. O ajuste moveu todas as exclusões explicitamente para "Fora de Escopo" no PRD e "Questões em Aberto" no RFC, mantendo o `docs/RFC.md` conciso (~3 páginas) e focado em arquitetura e trade-offs.
2. **Iteração 2 — Alinhamento milimétrico com o código real do OMS:** ao confrontar a transcrição com o código-fonte, três detalhes críticos foram ajustados no `docs/FDD.md` e nos ADRs:
   - Na call, as rotas foram citadas de forma abreviada (`/webhooks/:id/deliveries`, `/admin/webhooks/dead-letter/:id/replay`), mas `src/app.ts` monta toda a API sob `/api/v1` — todos os 7 contratos foram alinhados a `/api/v1/...`.
   - A leitura de `src/shared/logger/index.ts` revelou que `redactPaths` mascara `authorization`, `cookie`, `*.password` e `*.token`, mas **não** mascara `*.secret` nem `*.previousSecret`; adicionamos essa extensão obrigatória à seção de observabilidade e integração, conectando-a ao incidente de vazamento citado em `[09:22] Diego`.
   - Explicitamos o mapeamento de serialização `camelCase` (Prisma/API interna) → `snake_case` (payload outbound `order_id`, `order_number`, `total_cents` de `[09:43] Diego`) e alinhamos o filtro `customerId` em `GET /api/v1/webhooks` ao padrão de `src/modules/orders/order.schemas.ts`.
3. **Iteração 3 — Correção de bug lógico *off-by-one* na política de retry do FDD:** na primeira versão da seção 4.4 de `docs/FDD.md`, o diagrama de estados usava `attemptCount == 5` para mover à DLQ enquanto a tabela contava a 1ª falha como `attemptCount = 1`, o que encerraria o ciclo após o backoff de 2h sem executar o intervalo de 12h. Corrigimos o campo para `retryCount` (`0` = envio inicial; `1..5` = os 5 backoffs `1m`, `5m`, `30m`, `2h`, `12h`), fechando exatamente em **14h 36min (~15h)** entre a primeira falha e a última tentativa (`[09:17] Diego`).
4. **Iteração 4 — Auditoria automatizada do Tracker e correção estatística:** ao executar o script de auditoria sobre `docs/TRACKER.md`, validamos que 100% dos 64 timestamps `[hh:mm] Nome` existem literalmente em `TRANSCRICAO.md`, 100% dos 22 caminhos `CODIGO` existem no repositório e 0 links estão quebrados; porém o script detectou que o resumo estatístico escrito manualmente no rodapé do Tracker indicava `68/18` em vez do valor real `64/22` (`74,4% TRANSCRICAO` / `25,6% CODIGO`), imediatamente corrigido.

---

## Como Navegar a Entrega

### Estrutura de Arquivos Entregues

```text
.
├── README.md                                                    (documentação do processo)
├── TRANSCRICAO.md                                               (original, inalterado)
└── docs/
    ├── PRD.md                                                   (visão de produto, escopo, RFs/RNFs, riscos)
    ├── RFC.md                                                   (proposta arquitetural concisa, alternativas, questões abertas)
    ├── FDD.md                                                   (especificação de implementação, contratos HTTP, integração)
    ├── TRACKER.md                                               (rastreabilidade cruzada com 86 itens verificados)
    └── adrs/
        ├── README.md                                            (índice dos ADRs)
        ├── ADR-001-outbox-no-mysql.md
        ├── ADR-002-worker-separado-em-polling.md
        ├── ADR-003-retry-backoff-exponencial-e-dlq.md
        ├── ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md
        ├── ADR-005-entrega-at-least-once-com-x-event-id.md
        ├── ADR-006-reuso-padroes-arquiteturais-do-projeto.md
        └── ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md
```

### Ordem Sugerida de Leitura

1. **[PRD (`docs/PRD.md`)](./docs/PRD.md)** — entenda o problema de negócio dos clientes B2B, metas quantitativas, escopo/exclusões e requisitos.
2. **[RFC (`docs/RFC.md`)](./docs/RFC.md)** — veja a visão arquitetural consolidada, as alternativas descartadas na reunião e as questões deixadas em aberto.
3. **[ADRs (`docs/adrs/README.md`)](./docs/adrs/README.md)** — aprofunde o racional isolado e os trade-offs de cada uma das 7 decisões fechadas.
4. **[FDD (`docs/FDD.md`)](./docs/FDD.md)** — especificação detalhada pronta para o time de engenharia iniciar a codificação e integrar ao OMS existente.
5. **[Tracker (`docs/TRACKER.md`)](./docs/TRACKER.md)** — audite a origem exata (`TRANSCRICAO` ou `CODIGO`) de cada item registrado no pacote.
