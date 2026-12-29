# Tracker de Rastreabilidade — Sistema de Webhooks de Notificação de Pedidos

Este tracker mapeia os requisitos, decisões arquiteturais, alternativas descartadas, questões em aberto, contratos, regras de resiliência, riscos e pontos de integração registrados nos documentos do pacote (`docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/ADR-001..007`) até sua origem exata na transcrição (`TRANSCRICAO.md`) ou no código-fonte existente do repositório.

> **Finalidade:** garantir rastreabilidade integral e eliminar alucinações — nenhum requisito, decisão ou restrição consta nos documentos sem origem verificável abaixo.

## Tabela de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PRD-CTX-01 | docs/PRD.md | Contexto de Negócio | Demanda formal de 3 clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) para sair do polling em `GET /orders` e evitar churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo / Métrica | Latência percebida de tempo real definida pelos clientes como abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo / Prazo | Prazo alvo solicitado pela Atlas Comercial para fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo / Estimativa | Estimativa de engenharia de 3 sprints contemplando outbox/DLQ, worker/retry, CRUD/deliveries, integração/E2E e segurança | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-04 | docs/PRD.md | Dependência / Segurança | Reserva obrigatória de pelo menos 2 dias úteis para revisão de segurança (HMAC e geração de secret) antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-OOS-01 | docs/PRD.md | Fora de Escopo | Webhooks inbound (cliente enviando para o OMS) excluídos; escopo estritamente outbound | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-02 | docs/PRD.md | Fora de Escopo | Arquivamento de linhas entregues da outbox (ex.: após 30 dias) deixado fora do escopo desta feature | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-03 | docs/PRD.md | Fora de Escopo | Notificação por e-mail como fallback em falhas consecutivas adiada para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de Escopo | Dashboard visual para clientes gerenciarem webhooks fora de escopo (projeto separado de frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-05 | docs/PRD.md | Fora de Escopo | Envio da lista de `items` do pedido excluído do payload para evitar inflar eventos | TRANSCRICAO | [09:43] Diego |
| PRD-OOS-06 | docs/PRD.md | Fora de Escopo | Garantia de ordering global / múltiplos workers adiada; single-worker nesta fase | TRANSCRICAO | [09:13] Larissa |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook via endpoint POST com URL, lista de status e secret gerada e devolvida pela plataforma | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Autenticação via JWT do sistema com `customer_id` informado no body/path (não extraído do JWT) | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Operações CRUD adicionais: PATCH para editar, DELETE para remover e GET para listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Rotação de secret por endpoint via API com grace period de 24 horas mantendo secret antiga válida em paralelo | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtro configurável de lista de status por webhook (ex.: SHIPPED e DELIVERED) | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtragem de eventos aplicada no momento da inserção na outbox para economizar linhas | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Consulta ao histórico das últimas 100 entregas via `GET /webhooks/:id/deliveries` (status, payload, resposta, tempo) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Replay manual de evento na DLQ via `POST /admin/webhooks/dead-letter/:id/replay` recolocando na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Restrição do endpoint de replay da DLQ exclusivamente à role `ADMIN` com log de auditoria de quem acionou | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | CRUD de configuração acessível a qualquer role autenticada nesta fase | TRANSCRICAO | [09:37] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | TLS/HTTPS obrigatório nas URLs de webhook validadas via schema Zod (recusar HTTP) | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Limite máximo de 64KB para payload de webhook, retornando erro sem truncar caso exceda | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 segundos para chamadas HTTP outbound do worker | TRANSCRICAO | [09:42] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência / Documentação | Documentação no portal de desenvolvedor explicando integração via API e deduplicação por `X-Event-Id` | TRANSCRICAO | [09:26] Marcos |
| PRD-RISK-01 | docs/PRD.md | Risco | Risco histórico de vazamento de secret em log de aplicação de cliente reforçando necessidade de rotação e proteção | TRANSCRICAO | [09:22] Diego |
| PRD-TEST-01 | docs/PRD.md | Estratégia de Testes | Alinhamento dos testes de integração à suíte Vitest + Supertest contra MySQL real existente no repositório | CODIGO | tests/orders.test.ts |
| PRD-TEST-02 | docs/PRD.md | Estratégia de Testes | Limpeza das novas tabelas de webhook no hook `beforeEach` da suíte de testes | CODIGO | tests/setup.ts |
| RFC-META-01 | docs/RFC.md | Metadados | Participantes da reunião (Larissa, Marcos, Bruno, Diego, Sofia) definidos como revisores do RFC | TRANSCRICAO | [09:00] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo HTTP síncrono em `changeStatus` descartado por travar transação de estoque/pedidos e inviabilizar rollback | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams / broker externo descartado como overengineering para time pequeno (exigiria nova infra) | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Triggers do MySQL descartadas por ausência de `LISTEN/NOTIFY` nativo para notificar processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Worker no mesmo processo da API descartado pois reinício da API interromperia o worker | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Retry indefinido descartado (eventos pendurados eternamente) e 3 tentativas descartadas (curto para manutenções de 2h) | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa Descartada | Garantia `exactly-once` descartada por exigir coordenação bilateral complexa | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa Descartada | Secret global única descartada porque um vazamento comprometeria todos os clientes | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-08 | docs/RFC.md | Alternativa Descartada | Renderização tardia do payload no worker descartada para evitar envio de estado futuro após novas transições | TRANSCRICAO | [09:52] Larissa |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída por cliente (ex.: 50 pedidos/min) mantido em aberto para observar em produção e decidir depois | TRANSCRICAO | [09:39] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em Aberto | Escalabilidade horizontal multi-worker (particionamento por `order_id` ou lock pessimista) adiada como evolução futura | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em Aberto | Política exata de arquivamento pós-30 dias da outbox fora do escopo da fase 1 | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-04 | docs/RFC.md | Questão em Aberto | Endurecimento futuro de RBAC para operações CRUD de configuração de webhooks | TRANSCRICAO | [09:37] Sofia |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão Arquitetural | Adoção do padrão Transactional Outbox no MySQL existente dentro da mesma transação de mudança de status | TRANSCRICAO | [09:06] Diego |
| ADR-001-IDX | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão Arquitetural | Índices na `webhook_outbox` por status e `created_at` para leitura eficiente em lotes pequenos | TRANSCRICAO | [09:08] Diego |
| ADR-001-CODE | docs/adrs/ADR-001-outbox-no-mysql.md | Referência de Código | Infraestrutura única existente composta por MySQL 8.0 via Docker Compose | CODIGO | docker-compose.yml |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão Arquitetural | Worker em processo separado em loop de polling a cada 2 segundos atendendo SLA `< 10s` | TRANSCRICAO | [09:10] Larissa |
| ADR-002-ENTRY | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão Arquitetural | Entrypoint dedicado `src/worker.ts` com script `npm run worker` espelhando `src/server.ts` | TRANSCRICAO | [09:11] Larissa |
| ADR-002-PRISMA | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão Arquitetural | Instância separada de `PrismaClient` no processo do worker conectada à mesma `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno |
| ADR-002-ORD | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição / Limitação | Topologia single-worker garantindo ordenação implícita apenas por `order_id` via `created_at` | TRANSCRICAO | [09:12] Diego |
| ADR-002-CODE | docs/adrs/ADR-002-worker-separado-em-polling.md | Referência de Código | Padrão de bootstrap HTTP e graceful shutdown (`SIGINT`/`SIGTERM`) utilizado como molde para o worker | CODIGO | src/server.ts |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão Arquitetural | Política de 5 tentativas com backoff exponencial `1m / 5m / 30m / 2h / 12h` (~15h) | TRANSCRICAO | [09:17] Diego |
| ADR-003-DLQ | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão Arquitetural | Tabela separada `webhook_dead_letter` armazenando payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-CODE | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Referência de Código | Padrão de proteção de rotas com `authenticate` e `requireRole('ADMIN')` | CODIGO | src/modules/users/user.routes.ts |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Decisão Arquitetural | Assinatura HMAC-SHA256 sobre payload no header `X-Signature`, secret por endpoint e rotação com grace period de 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-HDR | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Decisão Arquitetural | Inclusão do header `X-Webhook-Id` para clientes com múltiplos cadastros identificarem o endpoint | TRANSCRICAO | [09:44] Sofia |
| ADR-004-CODE | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Referência de Código | Configuração atual de `redactPaths` no Pino que precisa ser estendida para mascarar secrets de webhook | CODIGO | src/shared/logger/index.ts |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão Arquitetural | Garantia de entrega *at-least-once* com header `X-Event-Id` (UUID gerado na entrada da outbox) para dedup no cliente | TRANSCRICAO | [09:25] Diego |
| ADR-005-CODE | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Referência de Código | Uso consolidado da biblioteca `uuid` (`uuidv4`) na geração de identificadores de requisição | CODIGO | src/middlewares/request-logger.middleware.ts |
| ADR-006 | docs/adrs/ADR-006-reuso-padroes-arquiteturais-do-projeto.md | Decisão Arquitetural | Reuso integral de `AppError`, Pino, `errorMiddleware`, Zod, padrão de módulos (`src/modules/webhooks`) e prefixo `WEBHOOK_` | TRANSCRICAO | [09:30] Larissa |
| ADR-006-MOD | docs/adrs/ADR-006-reuso-padroes-arquiteturais-do-projeto.md | Decisão Arquitetural | Estrutura de módulo `controller`, `service`, `repository`, `routes`, `schemas` + arquivo de processamento do worker | TRANSCRICAO | [09:27] Bruno |
| ADR-006-UUID | docs/adrs/ADR-006-reuso-padroes-arquiteturais-do-projeto.md | Decisão Arquitetural | Uso de UUID como chave primária da outbox seguindo o padrão uniforme de todas as entidades do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-006-PUB | docs/adrs/ADR-006-reuso-padroes-arquiteturais-do-projeto.md | Decisão Arquitetural | Função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o `tx` em vez de injetar repository no `OrderService` | TRANSCRICAO | [09:41] Bruno |
| ADR-007 | docs/adrs/ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md | Decisão Arquitetural | Snapshot do payload JSON renderizado no momento da inserção na outbox para preservar estado histórico do pedido | TRANSCRICAO | [09:52] Diego |
| ADR-007-PAY | docs/adrs/ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md | Decisão Arquitetural | Payload enxuto com `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents` | TRANSCRICAO | [09:43] Diego |
| FDD-DATA-01 | docs/FDD.md | Modelagem de Dados | Campos da entidade de configuração de webhook: `url`, `secret`, `customer_id`, `active` (+ rotação e eventos) | TRANSCRICAO | [09:21] Bruno |
| FDD-DATA-02 | docs/FDD.md | Modelagem de Dados | Convenção Prisma de chaves primárias `@id @default(uuid()) @db.Char(36)` e enum `OrderStatus` | CODIGO | prisma/schema.prisma |
| FDD-FLOW-01 | docs/FDD.md | Fluxo Transacional | Inserção na `webhook_outbox` dentro da transação de `OrderService.changeStatus` com rollback em caso de falha | TRANSCRICAO | [09:40] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Fluxo do Worker | Lógica de processamento isolada dentro do módulo (`webhook.processor.ts` / `webhook.worker.ts`) executada por `src/worker.ts` | TRANSCRICAO | [09:28] Bruno |
| FDD-API-01 | docs/FDD.md | Contrato HTTP | Prefixo de montagem `/api/v1` para todas as rotas REST da aplicação Express | CODIGO | src/app.ts |
| FDD-API-02 | docs/FDD.md | Contrato HTTP | Registro centralizado de routers e controllers de domínio em `buildApiRouter` | CODIGO | src/routes/index.ts |
| FDD-API-03 | docs/FDD.md | Contrato HTTP | Envelope padrão de paginação `{ data, pagination }` via helper `paginated()` | CODIGO | src/shared/http/response.ts |
| FDD-API-04 | docs/FDD.md | Contrato HTTP | Filtro `customerId` opcional em listagens paginadas seguindo padrão de `listOrdersQuerySchema` | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-API-05 | docs/FDD.md | Contrato Outbound | Headers outbound: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` | TRANSCRICAO | [09:44] Diego |
| FDD-ERR-01 | docs/FDD.md | Matriz de Erros | Códigos de erro de domínio com prefixo `WEBHOOK_` (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, etc.) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Matriz de Erros | Classe base `AppError(message, statusCode, errorCode, details?)` usada pelo domínio | CODIGO | src/shared/errors/app-error.ts |
| FDD-ERR-03 | docs/FDD.md | Matriz de Erros | Padrão de subclasses de domínio como `InvalidStatusTransitionError` e `InsufficientStockError` | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERR-04 | docs/FDD.md | Matriz de Erros | Serialização automática de `AppError`, `ZodError` e erros Prisma pelo `errorMiddleware` sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração com Código | Ponto de integração exato em `OrderService.changeStatus` dentro de `this.prisma.$transaction(async (tx) => ...)` | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração com Código | Máquina de estados `OrderStatus` em `order.status.ts` determinando transições que disparam webhooks | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração com Código | Reuso dos middlewares `authenticate` e `requireRole` (role `ADMIN` / `OPERATOR`) | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-04 | docs/FDD.md | Integração com Código | Reuso do middleware `validate({ body, query, params })` com schemas Zod | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração com Código | Reuso da factory `createPrismaClient()` para instância isolada do Prisma no worker | CODIGO | src/config/database.ts |
| FDD-INT-06 | docs/FDD.md | Integração com Código | Extensão do `envSchema` (Zod) para configurações do worker (polling, timeout, limite de payload) | CODIGO | src/config/env.ts |
| FDD-INT-07 | docs/FDD.md | Integração com Código | Dependências e scripts npm existentes (Node >= 20, ESM, `tsx`, `vitest`, `zod`, `pino`, `uuid`) | CODIGO | package.json |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Reuso do logger Pino existente na API e no worker sem adicionar nova biblioteca | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log de auditoria obrigatório registrando qual `ADMIN` executou o replay da DLQ | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Reuso do `requireRole` existente para autorizar ações administrativas de replay | TRANSCRICAO | [09:36] Larissa |

## Resumo Estatístico de Rastreabilidade

- **Total de itens rastreados:** 86 linhas
- **Origem `TRANSCRICAO`:** 64 linhas (**74,4%** — meta mínima: 70%)
- **Origem `CODIGO`:** 22 linhas (**25,6%** — meta mínima: 5 linhas)
- **Documentos cobertos:** `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/adrs/ADR-001` a `ADR-007` (cobertura > 90% dos itens identificáveis)
