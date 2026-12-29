# FDD — Feature Design Document: Sistema de Webhooks de Notificação de Pedidos

- **Documentos Relacionados:** [PRD](./PRD.md) · [RFC](./RFC.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md)
- **Stack Alvo:** Node.js >= 20 (ESM), TypeScript 5.6, Express 4.21, Prisma 5.22, MySQL 8.0, Zod 3.23, Pino 9.5, Vitest 2.1 + Supertest 7.0 (`package.json`)
- **Base URL da API:** `/api/v1` (`src/app.ts`)

---

## 1. Contexto e Motivação Técnica

O Order Management System (OMS) opera hoje com cinco domínios REST (`auth`, `users`, `customers`, `products`, `orders`) sobre MySQL 8.0 via Prisma (`prisma/schema.prisma`), sem qualquer camada de eventos, filas ou notificações externas. As transições de status de pedidos ocorrem em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma transação SQL única que valida `canTransition`, ajusta estoque (`debitStock` / `replenishStock`), atualiza `orders` e grava auditoria em `order_status_history`.

Para atender à demanda de notificações em tempo real (`< 10s`) dos clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) sem bloquear a transação de pedidos e sem adicionar nova infraestrutura de mensageria, este FDD especifica em nível acionável a implementação do módulo `src/modules/webhooks/` e do processo worker separado `src/worker.ts`, seguindo integralmente as decisões registradas nos [ADRs 001 a 007](./adrs/README.md).

---

## 2. Objetivos Técnicos

1. **Atomicidade transacional:** garantir que toda transição de status em `OrderService.changeStatus` persista os eventos correspondentes na `webhook_outbox` na mesma transação MySQL (`Prisma.TransactionClient`), revertendo tudo em caso de erro ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
2. **Baixa latência operacional:** consumir eventos pendentes em um processo separado (`src/worker.ts`) via polling a cada **2 segundos**, mantendo a entrega bem abaixo do limite de **10 segundos** ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)).
3. **Resiliência controlada:** aplicar timeout HTTP de **10 segundos**, **5 tentativas com backoff exponencial** (`1m / 5m / 30m / 2h / 12h`, janela ~15h) e encaminhamento para tabela `webhook_dead_letter` com replay manual auditado por `ADMIN` ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)).
4. **Segurança ponta a ponta:** exigir HTTPS nas URLs, assinar payloads com **HMAC-SHA256** usando secret exclusiva por endpoint, suportar rotação com *grace period* de 24h, limitar payloads a **64KB** e impedir vazamento de secrets em logs ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)).
5. **Entrega *at-least-once* com rastreabilidade:** propagar `X-Event-Id` (UUID v4) imutável entre tentativas e replays ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) e preservar snapshot enxuto do pedido no momento da transição ([ADR-007](./adrs/ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md)).
6. **Aderência total à codebase:** reutilizar `AppError`, `errorMiddleware`, `validate` (Zod), `authenticate`/`requireRole`, `paginated`, Pino e UUIDs `@db.Char(36)` ([ADR-006](./adrs/ADR-006-reuso-padroes-arquiteturais-do-projeto.md)).

---

## 3. Escopo e Exclusões

### Incluso nesta Especificação
- CRUD completo de configuração de webhooks autenticados via JWT (`POST`, `GET`, `PATCH`, `DELETE` sob `/api/v1/webhooks`), com `customerId` informado na requisição e filtro de eventos por `OrderStatus`.
- Geração automática de secret criptográfica na criação e rotação via API com *grace period* de 24 horas.
- Histórico de entregas por webhook (`GET /api/v1/webhooks/:id/deliveries`, até 100 registros por consulta paginada).
- Publicação transacional na `webhook_outbox` via função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` com filtragem antecipada por status e snapshot JSON enxuto (`<= 64KB`).
- Processo worker isolado (`src/worker.ts` + script `npm run worker`) com polling de 2s, entrega HTTP assinada com HMAC-SHA256, retry exponencial e persistência em `webhook_dead_letter`.
- Endpoint administrativo `POST /api/v1/admin/webhooks/dead-letter/:id/replay` restrito a `ADMIN` com log de auditoria.

### Exclusões Explícitas (Fora de Escopo)
- Webhooks **inbound** (clientes enviando eventos para o OMS).
- Notificação por **e-mail** como fallback para falhas consecutivas (próxima fase).
- **Dashboard / painel visual** para gestão de webhooks (projeto separado do time de frontend).
- **Rate limiting** de saída por cliente (questão em aberto para observar em produção).
- **Arquivamento/expurgo** automático de linhas entregues da `webhook_outbox` após 30 dias.
- **Escalabilidade multi-worker** / garantia de ordering global (fase 1 opera como single-worker).
- Envio da lista de **`items`** do pedido no payload do webhook.

---

## 4. Modelagem de Dados e Fluxos Detalhados

### 4.1 Modelagem Proposta (`prisma/schema.prisma`)

Todos os modelos adotam chave primária UUID `@db.Char(36)` seguindo a convenção de `prisma/schema.prisma` (`[09:51] Larissa`):

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  DELIVERED
  FAILED
}

enum WebhookDeliveryStatus {
  SUCCESS
  FAILED
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // OrderStatus[] (ex: ["SHIPPED", "DELIVERED"])
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer    Customer            @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outboxItems WebhookOutbox[]
  deliveries  WebhookDelivery[]
  deadLetters WebhookDeadLetter[]

  @@index([customerId, active])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36) // usado como X-Event-Id
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @db.VarChar(64) // "order.status_changed"
  payload       Json                // snapshot renderizado na inserção (<= 64KB)
  status        WebhookOutboxStatus @default(PENDING)
  retryCount    Int                 @default(0) // 0 = envio inicial; 1..5 = retentativas agendadas
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.Text
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt
  deliveredAt   DateTime?

  webhook    Webhook           @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  deliveries WebhookDelivery[]

  @@index([status, nextAttemptAt, createdAt])
  @@index([orderId])
  @@index([webhookId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id                 String                @id @default(uuid()) @db.Char(36)
  webhookId          String                @db.Char(36)
  outboxId           String                @db.Char(36) // correlaciona com X-Event-Id
  attemptNumber      Int
  status             WebhookDeliveryStatus
  requestPayload     Json
  responseStatusCode Int?
  responseBody       String?               @db.Text
  errorCode          String?               @db.VarChar(64)
  errorMessage       String?               @db.Text
  durationMs         Int
  createdAt          DateTime              @default(now())

  webhook Webhook       @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  outbox  WebhookOutbox @relation(fields: [outboxId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@index([outboxId])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id           String    @id @default(uuid()) @db.Char(36)
  webhookId    String    @db.Char(36)
  outboxId     String    @unique @db.Char(36) // X-Event-Id original preservado no replay
  orderId      String    @db.Char(36)
  eventType    String    @db.VarChar(64)
  payload      Json
  failureReason String   @db.Text
  attemptsMade Int
  failedAt     DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, failedAt])
  @@map("webhook_dead_letter")
}
```

> **Nota sobre `Customer`:** adicionar `webhooks Webhook[]` no modelo `Customer` existente em `prisma/schema.prisma`.

---

### 4.2 Fluxo 1 — Criação do Evento na Outbox (Transação Atômica)

```mermaid
sequenceDiagram
    participant Client as API Client (JWT)
    participant OrderSvc as OrderService.changeStatus
    participant Pub as publishWebhookEvent(tx)
    participant MySQL as MySQL (Prisma $transaction)

    Client->>OrderSvc: PATCH /api/v1/orders/:id/status
    OrderSvc->>MySQL: BEGIN $transaction
    OrderSvc->>MySQL: Valida transição + ajusta estoque
    OrderSvc->>MySQL: UPDATE orders + INSERT order_status_history
    OrderSvc->>Pub: publishWebhookEvent(tx, order, from, to)
    Pub->>MySQL: SELECT webhooks WHERE customerId AND active = true
    Pub->>Pub: Filtra webhooks onde events inclui toStatus
    alt Nenhum webhook interessado
        Pub-->>OrderSvc: Retorna sem inserir (0 linhas na outbox)
    else >= 1 webhook interessado
        Pub->>Pub: Gera event_id (UUID v4) e monta snapshot JSON enxuto
        Pub->>Pub: Verifica Buffer.byteLength(json, 'utf8') <= 65536
        alt Payload > 64KB
            Pub-->>OrderSvc: Lança WebhookPayloadTooLargeError (rollback)
        else Payload <= 64KB
            Pub->>MySQL: INSERT webhook_outbox (status = PENDING)
        end
    end
    OrderSvc->>MySQL: COMMIT
    OrderSvc-->>Client: 200 OK (OrderWithRelations)
```

**Regras determinísticas:**
1. Executado **dentro** do callback `this.prisma.$transaction(async (tx) => ...)` de `OrderService.changeStatus`, após `tx.order.update` e `tx.orderStatusHistory.create`.
2. Se o cliente possuir múltiplos webhooks ativos inscritos no `toStatus`, gera **uma linha na `webhook_outbox` por webhook**, cada uma com seu próprio `event_id` (UUID v4) e `webhookId`.
3. O snapshot inclui exclusivamente `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents` (sem `items`).
4. Qualquer exceção (incluindo `WEBHOOK_PAYLOAD_TOO_LARGE` se exceder 65.536 bytes em UTF-8) aborta a transação inteira, garantindo que nenhuma mudança de status fique sem evento registrado.

---

### 4.3 Fluxo 2 — Processamento pelo Worker, Assinatura HMAC e Entrega HTTP

```mermaid
sequenceDiagram
    participant Loop as Worker Loop (2s)
    participant MySQL as MySQL (PrismaClient próprio)
    participant Signer as HMAC-SHA256 Signer
    participant Target as Endpoint HTTPS do Cliente

    loop A cada 2000ms (single-worker)
        Loop->>MySQL: SELECT webhook_outbox WHERE status='PENDING' AND nextAttemptAt <= NOW() ORDER BY createdAt ASC LIMIT batchSize
        loop Para cada item do lote
            Loop->>MySQL: UPDATE webhook_outbox SET status='PROCESSING'
            Loop->>Signer: Calcula X-Signature sobre rawBody JSON (verifica grace period 24h)
            Loop->>Target: POST url (Timeout 10s, Headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id)
            alt Resposta HTTP 2xx
                Loop->>MySQL: INSERT webhook_deliveries (SUCCESS) + UPDATE webhook_outbox SET status='DELIVERED', deliveredAt=NOW()
            else Timeout (>10s), Erro de Rede ou HTTP não-2xx
                Loop->>MySQL: INSERT webhook_deliveries (FAILED)
                Loop->>Loop: Avalia política de retry (Fluxo 3)
            end
        end
    end
```

**Regras de assinatura e *grace period* de 24h:**
- O corpo enviado (`rawBody`) é a serialização UTF-8 determinística do `payload` salvo na outbox.
- Assinatura padrão: `hmac = crypto.createHmac('sha256', webhook.secret).update(rawBody).digest('hex')` enviada no header `X-Signature: sha256=<hmac>`.
- **Durante o *grace period* de 24h** (`previousSecret !== null && previousSecretExpiresAt > now`): para garantir compatibilidade com clientes ainda migrando da secret antiga para a nova (`[09:21]-[09:22] Sofia`), o worker emite ambas as assinaturas no header `X-Signature` separadas por vírgula (`sha256=<hmac_atual>,sha256=<hmac_anterior>`), permitindo ao consumidor validar com `crypto.timingSafeEqual` contra a secret configurada em seu ambiente. Após `previousSecretExpiresAt`, apenas a secret atual é utilizada (formato final a ser confirmado na revisão de segurança obrigatória da Sofia).
- Respostas com `statusCode` entre `200` e `299` são tratadas como sucesso; qualquer outro status (`3xx`, `4xx`, `5xx`), erro de DNS/TLS/conexão ou timeout acima de `10.000 ms` (`AbortSignal.timeout(10_000)`) é tratado como falha.

---

### 4.4 Fluxo 3 — Política de Retry, Backoff Exponencial e Movimentação para DLQ

```mermaid
stateDiagram-v2
    [*] --> PENDING : publishWebhookEvent(tx)
    PENDING --> PROCESSING : Worker seleciona lote (polling 2s)
    PROCESSING --> DELIVERED : HTTP 2xx em <= 10s
    PROCESSING --> PENDING : Falha & retryCount < 5\nIncrementa retryCount e agenda backoff
    PROCESSING --> FAILED_DLQ : Falha & retryCount == 5\nMove para webhook_dead_letter
    FAILED_DLQ --> PENDING : POST /api/v1/admin/webhooks/dead-letter/:id/replay\n(Role ADMIN + auditoria)
    DELIVERED --> [*]
```

| Falha Ocorrida | `retryCount` antes da falha | Ação | Intervalo até Próxima Tentativa (`nextAttemptAt`) | Tempo Acumulado desde 1ª Falha |
| :---: | :---: | :--- | :---: | :---: |
| 1ª falha (envio inicial) | `0` → `1` | Reagenda na outbox (`PENDING`) | **1 minuto** (`60s`) | 1 min |
| 2ª falha (1º retry) | `1` → `2` | Reagenda na outbox (`PENDING`) | **5 minutos** (`300s`) | 6 min |
| 3ª falha (2º retry) | `2` → `3` | Reagenda na outbox (`PENDING`) | **30 minutos** (`1.800s`) | 36 min |
| 4ª falha (3º retry) | `3` → `4` | Reagenda na outbox (`PENDING`) | **2 horas** (`7.200s`) | 2h 36min |
| 5ª falha (4º retry) | `4` → `5` | Reagenda na outbox (`PENDING`) | **12 horas** (`43.200s`) | 14h 36min (~15h) |
| 6ª falha (5º e último retry) | `5` | Marca `FAILED` na outbox e move para `webhook_dead_letter` | — (DLQ) | ~14h 36min (~15h) |

> **Consistência da janela de ~15h:** os 5 intervalos de backoff definidos em `[09:17] Diego` (`1m`, `5m`, `30m`, `2h`, `12h`) totalizam exatas 14h36m entre a primeira falha (disparo inicial, `retryCount = 0`) e a última tentativa (`retryCount = 5`). Esgotada a última tentativa, em uma transação Prisma o worker atualiza `webhook_outbox.status = 'FAILED'` e insere (ou faz upsert por `outboxId`) em `webhook_dead_letter` com `payload`, `failureReason`, `attemptsMade` (`6`) e `failedAt`.

---

### 4.5 Fluxo 4 — Replay Manual de DLQ por Administrador

1. Usuário autenticado com JWT e `role === 'ADMIN'` envia `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
2. Middleware `authenticate` + `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) valida identidade e permissão (`401` ou `403`).
3. Em transação Prisma:
   - Busca registro em `webhook_dead_letter` por `id`; se inexistente, lança `WebhookDlqNotFoundError` (`404`, `WEBHOOK_DLQ_NOT_FOUND`).
   - Verifica se o webhook associado ainda existe e está ativo; se já houver replay em andamento (`outbox.status` em `PENDING`/`PROCESSING`), lança `ConflictError` (`409`, `WEBHOOK_DLQ_ALREADY_REPLAYED`).
   - Reativa a linha correspondente na `webhook_outbox` (preservando o **`id` original como `X-Event-Id`** para manter idempotência), resetando `status = 'PENDING'`, `retryCount = 0`, `nextAttemptAt = new Date()`, `lastError = null`.
   - Atualiza `webhook_dead_letter.replayedAt = new Date()` e `replayedById = req.user.id`.
4. Registra evento estruturado no Pino com `action: 'webhook_dlq_replay'`, `adminUserId: req.user.id`, `adminEmail: req.user.email`, `deadLetterId`, `outboxId` e `webhookId` para trilha de auditoria (`[09:36] Sofia`).

---

## 5. Contratos Públicos

Todos os endpoints abaixo são montados sob `/api/v1` (`src/app.ts`), exigem header `Authorization: Bearer <jwt>` e retornam erros no envelope padrão de `src/middlewares/error.middleware.ts`:

```json
{
  "error": {
    "code": "WEBHOOK_...",
    "message": "Descrição legível do erro",
    "details": {}
  }
}
```

### 5.1 `POST /api/v1/webhooks` — Cadastrar Webhook

- **Autenticação / Role:** `authenticate` (`ADMIN` ou `OPERATOR`).
- **Semântica:** Cria configuração de webhook para um `customerId` existente, gera secret criptográfica de 32 bytes hexadecimais (`crypto.randomBytes(32).toString('hex')`) e **retorna a `secret` em texto claro apenas nesta resposta**. Valida que `url` usa protocolo `https:` e `events` contém ao menos 1 `OrderStatus` válido.

**Request:**
```http
POST /api/v1/webhooks HTTP/1.1
Authorization: Bearer <jwt>
Content-Type: application/json
```
```json
{
  "customerId": "7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f",
  "url": "https://api.atlascomercial.com.br/hooks/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response (`201 Created`):**
```json
{
  "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "customerId": "7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f",
  "url": "https://api.atlascomercial.com.br/hooks/oms",
  "secret": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-12-29T12:00:00.000Z",
  "updatedAt": "2026-12-29T12:00:00.000Z"
}
```

- **Status Codes:** `201 Created`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS`), `401 Unauthorized`, `404 Not Found` (`Customer not found`).

---

### 5.2 `GET /api/v1/webhooks` — Listar Webhooks de um Cliente

- **Autenticação / Role:** `authenticate` (`ADMIN` ou `OPERATOR`).
- **Semântica:** Retorna lista paginada no formato `paginated()` (`src/shared/http/response.ts`) com filtro `customerId` (UUID opcional, seguindo o mesmo padrão de `listOrdersQuerySchema` em `src/modules/orders/order.schemas.ts`) e filtro opcional `active`. **Nunca expõe `secret` nem `previousSecret`.**

**Request:**
```http
GET /api/v1/webhooks?customerId=7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f&page=1&pageSize=20 HTTP/1.1
Authorization: Bearer <jwt>
```

**Response (`200 OK`):**
```json
{
  "data": [
    {
      "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "customerId": "7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f",
      "url": "https://api.atlascomercial.com.br/hooks/oms",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "secretRotationActive": false,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-12-29T12:00:00.000Z",
      "updatedAt": "2026-12-29T12:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

- **Status Codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`.

---

### 5.3 `PATCH /api/v1/webhooks/:id` — Atualizar Webhook

- **Autenticação / Role:** `authenticate` (`ADMIN` ou `OPERATOR`).
- **Semântica:** Atualiza parcialmente `url` (validando `https:`), `events` (lista não vazia de `OrderStatus`) e/ou `active`. Não permite alterar `secret` diretamente (usar rotação).

**Request:**
```http
PATCH /api/v1/webhooks/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d HTTP/1.1
Authorization: Bearer <jwt>
Content-Type: application/json
```
```json
{
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response (`200 OK`):**
```json
{
  "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "customerId": "7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f",
  "url": "https://api.atlascomercial.com.br/hooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secretRotationActive": false,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-12-29T12:00:00.000Z",
  "updatedAt": "2026-12-29T12:15:00.000Z"
}
```

- **Status Codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.4 `DELETE /api/v1/webhooks/:id` — Remover Webhook

- **Autenticação / Role:** `authenticate` (`ADMIN` ou `OPERATOR`).
- **Semântica:** Remove a configuração de webhook pelo `id`.

**Request:**
```http
DELETE /api/v1/webhooks/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d HTTP/1.1
Authorization: Bearer <jwt>
```

**Response (`204 No Content`):** corpo vazio.

- **Status Codes:** `204 No Content`, `400 Bad Request` (`VALIDATION_ERROR` — UUID inválido), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.5 `POST /api/v1/webhooks/:id/rotate-secret` — Rotacionar Secret (Grace Period 24h)

- **Autenticação / Role:** `authenticate` (`ADMIN` ou `OPERATOR`).
- **Semântica:** Gera nova secret criptográfica, move a secret vigente para `previousSecret` e define `previousSecretExpiresAt = now + 24h`. Retorna a nova `secret` uma única vez.

**Request:**
```http
POST /api/v1/webhooks/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d/rotate-secret HTTP/1.1
Authorization: Bearer <jwt>
```

**Response (`200 OK`):**
```json
{
  "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "secret": "4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
  "previousSecretExpiresAt": "2026-12-30T12:30:00.000Z",
  "rotatedAt": "2026-12-29T12:30:00.000Z"
}
```

- **Status Codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.6 `GET /api/v1/webhooks/:id/deliveries` — Histórico de Entregas do Webhook

- **Autenticação / Role:** `authenticate` (`ADMIN` ou `OPERATOR`).
- **Semântica:** Lista as entregas mais recentes do webhook (ordenação `createdAt DESC`, `pageSize` máximo `100`, padrão `20`) contendo status (`SUCCESS` / `FAILED`), payload enviado, status/corpo de resposta e tempo de resposta em milissegundos (`[09:34] Marcos`).

**Request:**
```http
GET /api/v1/webhooks/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d/deliveries?page=1&pageSize=100 HTTP/1.1
Authorization: Bearer <jwt>
```

**Response (`200 OK`):**
```json
{
  "data": [
    {
      "id": "c9e8d7f6-1111-4222-8333-444455556666",
      "webhookId": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "eventId": "550e8400-e29b-41d4-a716-446655440000",
      "attemptNumber": 1,
      "status": "SUCCESS",
      "requestPayload": {
        "event_id": "550e8400-e29b-41d4-a716-446655440000",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-29T12:40:00.123Z",
        "order_id": "9a8b7c6d-1234-4567-89ab-cdef01234567",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f",
        "total_cents": 15900
      },
      "responseStatusCode": 200,
      "responseBody": "{\"received\":true}",
      "errorCode": null,
      "durationMs": 184,
      "createdAt": "2026-12-29T12:40:02.015Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 100,
    "total": 1,
    "totalPages": 1
  }
}
```

- **Status Codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Replay Manual de DLQ

- **Autenticação / Role:** `authenticate` + **`requireRole('ADMIN')`** (`[09:35]-[09:36]`).
- **Semântica:** Recoloca o evento da tabela `webhook_dead_letter` na `webhook_outbox` com `status = PENDING` preservando o `event_id` original e registrando log de auditoria com o ID do administrador.

**Request:**
```http
POST /api/v1/admin/webhooks/dead-letter/d4e5f6a7-9876-4321-8765-abcdef123456/replay HTTP/1.1
Authorization: Bearer <admin-jwt>
```

**Response (`202 Accepted`):**
```json
{
  "deadLetterId": "d4e5f6a7-9876-4321-8765-abcdef123456",
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "webhookId": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "status": "PENDING",
  "replayedById": "11112222-3333-4444-5555-666677778888",
  "replayedAt": "2026-12-29T18:05:00.000Z"
}
```

- **Status Codes:** `202 Accepted`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `403 Forbidden` (`FORBIDDEN`), `404 Not Found` (`WEBHOOK_DLQ_NOT_FOUND`), `409 Conflict` (`WEBHOOK_DLQ_ALREADY_REPLAYED`).

---

### 5.8 Contrato Outbound (Requisição HTTP Enviada pelo Worker ao Cliente)

**Headers obrigatórios (`[09:44]-[09:45]`):**
- `Content-Type: application/json`
- `X-Event-Id: <UUID v4 da outbox>` (chave de deduplicação *at-least-once*)
- `X-Signature: sha256=<hex_hmac_sha256>` (durante grace period de 24h: `sha256=<hex_atual>,sha256=<hex_anterior>`)
- `X-Timestamp: <ISO 8601 UTC do envio>` (suporte a detecção de *replay attack*)
- `X-Webhook-Id: <UUID v4 do webhook cadastrado>` (identificação do cadastro no cliente)

**Payload JSON enxuto (`<= 64KB`, sem `items` — `[09:43]`):**
> **Atenção de serialização:** os modelos Prisma e a API REST interna do OMS usam `camelCase` (`orderNumber`, `customerId`, `totalCents`), mas o contrato outbound do webhook adota explicitamente `snake_case` conforme definido em `[09:43] Diego`. O `webhook.publisher.ts` deve realizar esse mapeamento explícito em vez de serializar o objeto Prisma diretamente.
```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-29T12:40:00.123Z",
  "order_id": "9a8b7c6d-1234-4567-89ab-cdef01234567",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7f3c8e20-6a14-4d2b-9f90-1a2b3c4d5e6f",
  "total_cents": 15900
}
```

---

## 6. Matriz de Erros Previstos (`WEBHOOK_*`)

Todos os erros de domínio estendem `AppError` (`src/shared/errors/app-error.ts`) e seguem o prefixo obrigatório `WEBHOOK_` (`[09:28]-[09:29] Bruno, Larissa`), sendo serializados automaticamente por `src/middlewares/error.middleware.ts`:

| Código de Erro | HTTP Status | Classe / Origem | Cenário de Ocorrência | Ação / Retry |
| :--- | :---: | :--- | :--- | :--- |
| `WEBHOOK_NOT_FOUND` | `404` | `WebhookNotFoundError` (`AppError`) | `id` de webhook não existe em `PATCH`, `DELETE`, `rotate-secret` ou `GET /deliveries`. | Sem retry; erro de cliente. |
| `WEBHOOK_INVALID_URL` | `400` | `WebhookInvalidUrlError` (`AppError` / Zod) | URL cadastrada/editada não utiliza `https://` ou é malformada (`[09:23] Sofia`). | Sem retry; corrigir URL para HTTPS. |
| `WEBHOOK_SECRET_REQUIRED` | `400` / `500` | `WebhookSecretRequiredError` (`AppError`) | Tentativa de assinar ou persistir webhook sem secret válida configurada (`[09:28] Bruno`). | Abortar envio/cadastro e alertar. |
| `WEBHOOK_INVALID_EVENTS` | `400` | `WebhookInvalidEventsError` (`AppError` / Zod) | Lista `events` vazia ou contendo valor fora do enum `OrderStatus` (`[09:33] Marcos`). | Sem retry; enviar enum válido. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `422` | `WebhookPayloadTooLargeError` (`AppError`) | Payload JSON serializado excede `65.536` bytes (`64KB`) (`[09:23]-[09:24] Sofia, Diego, Larissa`). | Erro explícito (não truncar); rollback na transação de outbox. |
| `WEBHOOK_DLQ_NOT_FOUND` | `404` | `WebhookDlqNotFoundError` (`AppError`) | `id` informado em `POST /api/v1/admin/webhooks/dead-letter/:id/replay` não existe. | Sem retry. |
| `WEBHOOK_DLQ_ALREADY_REPLAYED` | `409` | `WebhookDlqAlreadyReplayedError` (`AppError`) | Tentativa de replay para evento que já se encontra `PENDING`/`PROCESSING` na outbox. | Evitar duplicação concorrente. |
| `WEBHOOK_DELIVERY_TIMEOUT` | N/A (interno) | Worker (`AbortSignal.timeout`) | Endpoint do cliente não respondeu em até `10.000 ms` (`[09:42] Diego`). | Registra em `webhook_deliveries` e aplica retry/backoff. |
| `WEBHOOK_DELIVERY_FAILED` | N/A (interno) | Worker (HTTP non-2xx / rede) | Endpoint retornou status fora de `2xx` ou erro de conexão/TLS (`[09:15] Diego`). | Registra em `webhook_deliveries` e aplica retry/backoff até DLQ. |

> **Erros globais reutilizados sem modificação:** `UNAUTHORIZED` (`401`), `FORBIDDEN` (`403` via `requireRole('ADMIN')`), `VALIDATION_ERROR` (`400` via `validate`), `NOT_FOUND` (`404` quando `customerId` não existe) e `INTERNAL_SERVER_ERROR` (`500`).

---

## 7. Estratégias de Resiliência

1. **Isolamento de falhas na origem:** escrita na `webhook_outbox` dentro da transação MySQL garante consistência sem depender da disponibilidade da rede externa ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
2. **Timeout rígido de 10 segundos:** chamadas `fetch()` no worker usam `AbortSignal.timeout(env.WEBHOOK_HTTP_TIMEOUT_MS)` (default `10000` ms) para impedir bloqueio do loop de polling por endpoints lentos.
3. **Backoff exponencial determinístico:** `RETRY_DELAYS_MS = [60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]` (5 intervalos cobrindo ~15 horas), absorvendo manutenções planejadas de clientes sem manter itens pendentes indefinidamente.
4. **Fallback para DLQ + recuperação manual:** exauridas as tentativas, o evento é preservado integralmente na `webhook_dead_letter` (payload, motivo, timestamp) para diagnóstico e replay manual por `ADMIN`.
5. **Proteção contra tamanho anômalo:** rejeição explícita (`WEBHOOK_PAYLOAD_TOO_LARGE`) acima de `64KB` em vez de truncar JSON.
6. **Idempotência na ponta receptora:** `X-Event-Id` imutável em todas as retentativas e replays permite deduplicação segura sob semântica *at-least-once*.
7. **Graceful shutdown do worker:** ao receber `SIGINT` ou `SIGTERM`, `src/worker.ts` interrompe o agendamento do próximo ciclo de polling, aguarda o término do item em andamento (com teto de timeout), executa `await prisma.$disconnect()` e encerra com código `0` (espelhando `src/server.ts`).
8. **Recuperação de itens presos em `PROCESSING`:** no startup do worker (topologia single-worker), reverter eventuais linhas deixadas em `PROCESSING` por crash abrupto para `PENDING`, garantindo que nenhum evento fique órfão.

---

## 8. Observabilidade

### 8.1 Métricas
O módulo e o worker devem instrumentar (em logs estruturados e/ou contadores exportáveis para o stack de monitoramento da plataforma):
- `webhook_outbox_pending_count` (gauge): quantidade atual de eventos com `status = PENDING` na `webhook_outbox` (alerta de acúmulo/atraso).
- `webhook_outbox_oldest_pending_age_seconds` (gauge): idade do evento pendente mais antigo (alerta se aproximar do SLA de `10s`).
- `webhook_deliveries_total` (counter, labels: `status=success|failed`, `error_code`, `http_status_class`): taxa de entregas bem-sucedidas vs. falhas.
- `webhook_delivery_duration_ms` (histogram): latência HTTP dos endpoints de clientes (p50, p95, p99 vs. timeout de 10s).
- `webhook_retries_total` (counter, label: `attempt_number`): distribuição de retentativas por faixa de backoff.
- `webhook_dlq_size` (gauge) e `webhook_dlq_replays_total` (counter): volume de falhas permanentes e frequência de intervenções manuais.

### 8.2 Logs Estruturados (Pino)
Reutiliza `logger` de `src/shared/logger/index.ts` (sem adicionar biblioteca nova — `[09:29] Bruno`):
- **Redaction obrigatória:** adicionar `'*.secret'`, `'*.previousSecret'`, `'req.headers["x-signature"]'` ao array `redactPaths` em `src/shared/logger/index.ts` para impedir vazamento acidental de secrets em logs (mitigando o incidente histórico mencionado em `[09:22] Diego`).
- **Eventos de log padronizados:**
  - `webhook_event_enqueued` (`info`): `eventId`, `webhookId`, `orderId`, `customerId`, `fromStatus`, `toStatus`.
  - `webhook_delivery_succeeded` (`info`): `eventId`, `webhookId`, `attemptNumber`, `statusCode`, `durationMs`.
  - `webhook_delivery_failed` (`warn`): `eventId`, `webhookId`, `attemptNumber`, `errorCode`, `statusCode`, `durationMs`, `nextAttemptAt`.
  - `webhook_moved_to_dlq` (`error`): `eventId`, `webhookId`, `orderId`, `attemptsMade`, `failureReason`.
  - `webhook_dlq_replay` (`info` — **auditoria obrigatória** `[09:36] Sofia`): `deadLetterId`, `eventId`, `webhookId`, `adminUserId`, `adminEmail`.
  - `worker_started` / `worker_shutdown_initiated` (`info`): ciclo de vida do processo `src/worker.ts`.

### 8.3 Tracing e Correlação Ponta a Ponta
- A API já gera/propaga `X-Request-Id` (`req.id`) em `src/middlewares/request-logger.middleware.ts`.
- O fluxo de correlação liga: **`requestId` (chamada `PATCH /orders/:id/status`) → `orderId` → `eventId` (`webhook_outbox.id` / header `X-Event-Id`) → `webhookId` (`X-Webhook-Id`) → `deliveryId` (`webhook_deliveries.id`)**.
- Em cada log do worker, `eventId`, `webhookId` e `orderId` são incluídos como campos estruturados de contexto (via `logger.child({ component: 'webhook-worker', eventId, webhookId })`), permitindo reconstruir a linha do tempo completa desde a transição do pedido até a entrega HTTP final ou entrada na DLQ.

---

## 9. Integração com o Sistema Existente

Esta seção detalha exatamente como o novo módulo `src/modules/webhooks/` e o entrypoint `src/worker.ts` se integram aos arquivos reais já existentes no repositório (sem alterar o contrato externo dos endpoints atuais):

| Caminho Real no Repositório | Papel Atual | Integração Planejada |
| :--- | :--- | :--- |
| `src/modules/orders/order.service.ts` | Executa `changeStatus(id, input, userId)` dentro de `this.prisma.$transaction(async (tx) => ...)` atualizando `order`, `orderStatusHistory` e `product.stockQuantity`. | Chamar `await publishWebhookEvent(tx, updatedOrder, from, to)` dentro do mesmo bloco `$transaction`, imediatamente após `tx.order.update` e `tx.orderStatusHistory.create`. Mantém o construtor de `OrderService` inalterado (função pura recebendo `tx` — `[09:41] Bruno, Diego`). |
| `src/modules/orders/order.status.ts` | Define transições válidas do enum `OrderStatus` (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`). | Sem alteração de regra; os mesmos valores de `OrderStatus` alimentam a validação Zod do array `events` nos webhooks e os campos `from_status` / `to_status` do payload. |
| `prisma/schema.prisma` | Schema MySQL com `User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory` (todos com `@id @default(uuid()) @db.Char(36)`). | Adicionar enums `WebhookOutboxStatus` e `WebhookDeliveryStatus`, modelos `Webhook`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter` e relação `webhooks Webhook[]` em `Customer`, acompanhados de nova migration Prisma. |
| `src/app.ts` | Instancia dependências em `buildControllers(prisma)` e registra `/api/v1` + `errorMiddleware` em `buildApp(deps)`. | Instanciar `WebhookRepository`, `WebhookService` e `WebhookController` em `buildControllers(prisma)` e incluí-los no objeto `Controllers` retornado. |
| `src/routes/index.ts` | Define `Controllers` e monta routers por módulo em `buildApiRouter(controllers)` (`/auth`, `/users`, `/customers`, `/products`, `/orders`). | Adicionar `webhooks: WebhookController` ao tipo `Controllers` e registrar `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e `router.use('/admin/webhooks', buildAdminWebhookRouter(controllers.webhooks))`. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Define classe base `AppError(message, statusCode, errorCode, details?)` e subclasses de domínio (`InvalidStatusTransitionError`, `InsufficientStockError`). | Criar classes específicas do domínio de webhooks estendendo `AppError` (ou `NotFoundError`/`BadRequestError`/`ConflictError`/`UnprocessableEntityError`) com códigos `WEBHOOK_*`, reexportando-as em `src/shared/errors/index.ts`. |
| `src/middlewares/error.middleware.ts` | Captura `AppError`, `ZodError` e erros Prisma (`P2002`, `P2025`), formatando `{ error: { code, message, details? } }`. | **Nenhuma modificação necessária** (`[09:29] Bruno`): todos os erros `WEBHOOK_*` herdam de `AppError` e são tratados automaticamente. |
| `src/middlewares/auth.middleware.ts` e `src/middlewares/validate.middleware.ts` | Fornecem `authenticate`, `requireRole(...roles)` e `validate({ body, query, params })`. | Reutilizar `authenticate` em todas as rotas de `/api/v1/webhooks`, combinar `authenticate` + `requireRole('ADMIN')` na rota de replay da DLQ (mesmo padrão de `src/modules/users/user.routes.ts`), e usar `validate(...)` com schemas Zod de `webhook.schemas.ts`. |
| `src/config/database.ts`, `src/config/env.ts` e `src/server.ts` | Exportam `createPrismaClient()`, validam env com Zod e fazem bootstrap + shutdown gracioso da API. | Reutilizar `createPrismaClient()` no novo entrypoint `src/worker.ts` (instância isolada de `PrismaClient` no processo do worker); estender `envSchema` em `src/config/env.ts` com `WEBHOOK_POLL_INTERVAL_MS` (default `2000`), `WEBHOOK_HTTP_TIMEOUT_MS` (default `10000`), `WEBHOOK_BATCH_SIZE` (default `20`) e `WEBHOOK_MAX_PAYLOAD_BYTES` (default `65536`); espelhar o padrão de `SIGINT`/`SIGTERM` de `src/server.ts` em `src/worker.ts`. |
| `src/shared/logger/index.ts`, `src/shared/http/response.ts` e `package.json` | Configuram Pino com `redactPaths`, paginação `paginated()` e scripts npm. | Estender `redactPaths` em `src/shared/logger/index.ts` com `*.secret` e `*.previousSecret`; reutilizar `paginated()` nas listagens de webhooks e deliveries; adicionar script `"worker": "tsx --env-file=.env src/worker.ts"` (e build/start correspondente) em `package.json`. |

### Estrutura de Arquivos Proposta na Implementação
- `src/worker.ts` *(novo entrypoint)*
- `src/modules/webhooks/webhook.schemas.ts` *(novo)*
- `src/modules/webhooks/webhook.repository.ts` *(novo)*
- `src/modules/webhooks/webhook.service.ts` *(novo)*
- `src/modules/webhooks/webhook.controller.ts` *(novo)*
- `src/modules/webhooks/webhook.routes.ts` *(novo)*
- `src/modules/webhooks/webhook.publisher.ts` *(novo — função `publishWebhookEvent`)*
- `src/modules/webhooks/webhook.signer.ts` *(novo — HMAC-SHA256 + grace period)*
- `src/modules/webhooks/webhook.processor.ts` *(novo — loop de polling, retry e DLQ)*

---

## 10. Dependências e Compatibilidade

- **Runtime e pacotes existentes (`package.json`):** não exige nenhuma nova dependência npm externa. Utiliza `node:crypto` (HMAC-SHA256, `randomBytes`, `timingSafeEqual`), `fetch` + `AbortSignal.timeout` nativos do Node.js >= 20, `uuid` (já instalado), `zod`, `pino` e `@prisma/client`.
- **Banco de dados (`docker-compose.yml`):** compatível com MySQL 8.0 (`utf8mb4_unicode_ci`) via migration aditiva (apenas novas tabelas e índices; nenhuma alteração destrutiva nas tabelas existentes).
- **Retrocompatibilidade da API:** os endpoints atuais (`/api/v1/auth`, `/users`, `/customers`, `/products`, `/orders`) mantêm contratos de request/response 100% preservados. Clientes sem webhooks cadastrados não sofrem impacto funcional.
- **Testes existentes (`tests/setup.ts`):** ao implementar, `beforeEach` em `tests/setup.ts` deverá limpar as novas tabelas (`webhookDelivery`, `webhookDeadLetter`, `webhookOutbox`, `webhook`) antes de `customer` devido às foreign keys.

---

## 11. Critérios de Aceite Técnicos

1. Mudança de status em `OrderService.changeStatus` grava na `webhook_outbox` dentro da mesma transação; falha simulada na outbox executa rollback de `orders`, `order_status_history` e `products.stockQuantity`.
2. Nenhum registro é criado na `webhook_outbox` quando o cliente não tem webhook ativo ou nenhum webhook assina o `toStatus`.
3. Payload acima de 64KB lança `WEBHOOK_PAYLOAD_TOO_LARGE` sem truncamento.
4. Cadastro/edição com URL `http://` retorna `400` (`WEBHOOK_INVALID_URL` / validação Zod).
5. `POST /api/v1/webhooks` e `POST /api/v1/webhooks/:id/rotate-secret` retornam a `secret` apenas na resposta da operação; `GET /api/v1/webhooks` jamais retorna secrets; logs Pino mascaram `*.secret` e `*.previousSecret`.
6. Worker em processo separado (`src/worker.ts`) entrega eventos pendentes em `< 10s` (polling de 2s) com headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`, verificáveis via HMAC-SHA256.
7. Durante os 24h após rotação, a secret anterior continua válida em paralelo; após 24h, deixa de ser aceita/emitida.
8. Timeout > 10s ou resposta HTTP não-2xx dispara a sequência de 5 retentativas (`1m`, `5m`, `30m`, `2h`, `12h`) mantendo o mesmo `X-Event-Id`, gravando cada tentativa em `webhook_deliveries`, e move para `webhook_dead_letter` após esgotar as tentativas.
9. `POST /api/v1/admin/webhooks/dead-letter/:id/replay` retorna `403` para `OPERATOR`, `202` para `ADMIN`, reenfileira na outbox com `X-Event-Id` preservado e gera log estruturado de auditoria com `adminUserId`.
10. Revisão de segurança pela Sofia concluída (mínimo 2 dias úteis) cobrindo geração de secret, HMAC e *grace period*.

---

## 12. Riscos Técnicos e Mitigação

| Risco Técnico | Probabilidade | Impacto | Mitigação |
| :--- | :---: | :---: | :--- |
| **Aumento de latência ou contenção na transação de `changeStatus`** | Baixa | Alto | Índice composto `(customer_id, active)` em `webhooks`, payload enxuto sem `items` e inserção apenas quando há webhook inscrito no status. |
| **Crescimento contínuo da tabela `webhook_outbox` sem arquivamento nesta fase** | Média | Médio | Índice `(status, next_attempt_at, created_at)` mantém leituras do worker restritas aos `PENDING`; monitorar tamanho da tabela e planejar rotina de arquivamento pós-30 dias para a fase seguinte. |
| **Vazamento de secret em logs ou respostas de listagem** | Média | Crítico | Estender `redactPaths` do Pino (`*.secret`, `*.previousSecret`), omitir secrets via `select` explícito no `WebhookRepository` e gate obrigatório de 2 dias úteis de revisão pela Sofia. |
| **Perda de ordenação ao escalar para múltiplos workers no futuro** | Baixa (fase 1) | Médio | Documentar explicitamente a restrição single-worker no deploy desta fase e prever evolução com particionamento por `order_id` ou lock pessimista quando necessário. |
| **Sobrecarga no endpoint de cliente em picos de transição (50+ pedidos/min)** | Média | Médio | Timeout de 10s e processamento sequencial em lote pequeno no single-worker atuam como freio natural inicial; monitorar métricas de falha/latência para decidir sobre rate limiting por cliente (questão em aberto no [RFC](./RFC.md)). |
| **Crash do worker deixando linha em `PROCESSING`** | Baixa | Médio | Rotina de recuperação no startup do worker (single-worker) revertendo registros `PROCESSING` órfãos para `PENDING` + `graceful shutdown` em `SIGINT`/`SIGTERM`. |
