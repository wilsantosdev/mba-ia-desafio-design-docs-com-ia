# ADR-006: Reuso dos Padrões Arquiteturais Existentes e Acoplamento Mínimo no `OrderService`

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Larissa (Tech Lead), Bruno (Eng. Pedidos), Diego (Eng. Plataforma)

## Contexto

O repositório do OMS já apresenta uma arquitetura modular consistente em Node.js + TypeScript (ESM), organizada por domínio em `src/modules/` (`auth`, `users`, `customers`, `products`, `orders`), com camadas claras (`controller`, `service`, `repository`, `routes`, `schemas`), validação via Zod (`src/middlewares/validate.middleware.ts`), autenticação/autorização JWT (`src/middlewares/auth.middleware.ts`), tratamento centralizado de erros (`src/middlewares/error.middleware.ts` + `src/shared/errors/`), logging estruturado com Pino (`src/shared/logger/index.ts`), paginação padronizada (`src/shared/http/response.ts`) e chaves primárias UUID (`@db.Char(36)` em `prisma/schema.prisma`).

Ao introduzir o domínio de webhooks e integrá-lo ao fluxo transacional de `src/modules/orders/order.service.ts`, precisamos decidir se criaremos abstrações paralelas ou se seguiremos estritamente as convenções já consolidadas no projeto (`[09:27]-[09:30]`, `[09:40]-[09:41]`).

## Decisão

Maximizar o **reuso dos padrões existentes do projeto** em todas as camadas do novo módulo de webhooks:

1. **Anatomia modular idêntica:** criar `src/modules/webhooks/` seguindo a convenção de `src/modules/orders/` e `src/modules/customers/` (`webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, mais `webhook.processor.ts` / `webhook.worker.ts` e `webhook.publisher.ts`), plugado em `src/app.ts` (`buildControllers`) e `src/routes/index.ts` (`buildApiRouter`) (`[09:27]-[09:28] Bruno`, `[09:30] Larissa`).
2. **Hierarquia de erros e prefixo `WEBHOOK_`:** reutilizar `AppError` (`src/shared/errors/app-error.ts`) e subclasses de `src/shared/errors/http-errors.ts`, seguindo o modelo de `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`) e `InsufficientStockError` (`INSUFFICIENT_STOCK`), adotando o prefixo obrigatório `WEBHOOK_` para todos os códigos de erro do domínio (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, etc.), tratados automaticamente por `src/middlewares/error.middleware.ts` sem alterá-lo (`[09:28]-[09:29] Bruno, Larissa`).
3. **Middlewares, validação, paginação e logging reutilizados:** usar `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`), `validate()` com Zod (`src/middlewares/validate.middleware.ts`), `paginated()` (`src/shared/http/response.ts`) e `logger` Pino (`src/shared/logger/index.ts`) — sem introduzir bibliotecas paralelas de log ou erro (`[09:29]-[09:30] Bruno, Larissa`, `[09:36] Larissa`).
4. **Identificadores UUID em todas as novas tabelas:** usar `String @id @default(uuid()) @db.Char(36)` em `prisma/schema.prisma`, alinhado a todas as tabelas de domínio existentes (`[09:51] Diego, Larissa`).
5. **Integração por função pura no `OrderService`:** em vez de injetar `WebhookRepository` completo no `OrderService` (`src/modules/orders/order.service.ts`), expor uma função dedicada `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `Prisma.TransactionClient` (`tx`) da transação em andamento em `changeStatus` (`[09:40]-[09:41] Bruno, Diego`).

## Alternativas Consideradas

### 1. Injetar `WebhookRepository` (ou `WebhookService`) diretamente no construtor de `OrderService`
- **Prós:** Segue injeção de dependência via construtor como `OrderRepository`.
- **Contras:** Aumenta o acoplamento entre os módulos `orders` e `webhooks`, expõe operações de CRUD/DLQ desnecessárias ao domínio de pedidos e exige alterar toda a assinatura de construção e testes existentes de `OrderService` (`[09:41] Bruno`, `[09:41] Diego`).
- **Motivo do descarte:** A função pura recebendo `tx` mantém a fronteira mínima e focada exclusivamente na gravação transacional na outbox.

### 2. Usar IDs auto-incrementais (`Int @default(autoincrement())`) na tabela `webhook_outbox`
- **Prós:** Ordenação sequencial numérica simples e índice primário menor no MySQL InnoDB.
- **Contras:** Quebra a convenção uniforme do projeto em que todas as entidades de negócio usam UUID (`@db.Char(36)`) e dificultaria unificar o identificador externo do evento (`X-Event-Id`) (`[09:51] Diego`, `[09:51] Larissa`).
- **Motivo do descarte:** Consistência arquitetural do schema e alinhamento com o padrão UUID já adotado.

### 3. Introduzir stack dedicada para o worker (novo logger ou novo tratamento de erros)
- **Prós:** Independência total caso o worker migrasse futuramente para outra linguagem/serviço.
- **Contras:** Duplicação de dependências e formatos de log incompatíveis entre API e worker em um time pequeno (`[09:29] Bruno`, `[09:30] Larissa`).
- **Motivo do descarte:** Reuso imediato de Pino, Zod e Prisma reduz custo cognitivo e de manutenção.

## Consequências

### Positivas
- **Curva de aprendizado mínima:** qualquer desenvolvedor familiarizado com `orders` ou `customers` navega imediatamente no módulo `webhooks` (`[09:27] Bruno`).
- **Zero modificação em infraestrutura transversal:** `errorMiddleware`, `validate`, `authenticate` e `requireRole` atendem nativamente às rotas de webhook e admin replay (`[09:29] Bruno`, `[09:36] Larissa`).
- **Baixo acoplamento no `OrderService`:** `src/modules/orders/order.service.ts` depende apenas de uma única função de publicação que participa da transação existente (`[09:41] Bruno, Diego`).

### Negativas e Trade-offs
- **Trade-off explícito (coesão local vs. testabilidade por mock):** chamar diretamente uma função importada `publishWebhookEvent(tx, ...)` reduz boilerplate de DI, mas exige disciplina de isolamento (ex.: parâmetro opcional com valor default ou testes de integração com MySQL real seguindo `tests/orders.test.ts`) para manter testes unitários simples.
- **UUID como chave primária na outbox:** chaves `CHAR(36)` ocupam mais espaço em índices InnoDB do que `BIGINT`, tornando essencial o índice composto em `(status, created_at)` para manter a varredura do worker rápida ([ADR-001](./ADR-001-outbox-no-mysql.md)).

## Referências
- Transcrição: `[09:27]-[09:30] Bruno, Diego, Larissa`, `[09:36] Larissa`, `[09:40]-[09:41] Bruno, Diego`, `[09:51] Diego, Larissa`.
- Código base existente: `src/app.ts`, `src/routes/index.ts`, `src/modules/orders/order.service.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/http/response.ts`, `src/shared/logger/index.ts`, `prisma/schema.prisma`, `tests/orders.test.ts`.
- Decisões relacionadas: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-007](./ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md).
