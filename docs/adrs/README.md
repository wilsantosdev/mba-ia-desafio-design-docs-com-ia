# Architectural Decision Records (ADRs)

Este diretório registra as decisões arquiteturais fechadas para a feature **Sistema de Webhooks de Notificação de Pedidos** do Order Management System (OMS), no formato MADR e nomeadas conforme o padrão `ADR-NNN-titulo-em-kebab-case.md`.

## Índice de Decisões

| ADR | Título | Status | Resumo |
| :--- | :--- | :---: | :--- |
| [ADR-001](./ADR-001-outbox-no-mysql.md) | Padrão Outbox Transacional no MySQL Existente | Aceito | Gravação atômica na tabela `webhook_outbox` dentro da mesma transação de `OrderService.changeStatus`. |
| [ADR-002](./ADR-002-worker-separado-em-polling.md) | Worker em Processo Separado com Polling de 2 Segundos | Aceito | Processo Node.js independente (`src/worker.ts`) com `PrismaClient` próprio e loop de polling a cada 2s (single-worker). |
| [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md) | Política de Retry com Backoff Exponencial, Timeout de 10s e DLQ Separada | Aceito | 5 tentativas (`1m/5m/30m/2h/12h`), timeout HTTP de 10s, tabela `webhook_dead_letter` e replay manual restrito a `ADMIN`. |
| [ADR-004](./ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md) | Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h | Aceito | Assinatura `X-Signature` (HMAC-SHA256), secret exclusiva por endpoint, rotação sem downtime (24h), `X-Timestamp` e `X-Webhook-Id`. |
| [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantia de Entrega At-Least-Once com Idempotência via `X-Event-Id` | Aceito | Semântica *at-least-once* com UUID imutável em `X-Event-Id` para deduplicação no consumidor. |
| [ADR-006](./ADR-006-reuso-padroes-arquiteturais-do-projeto.md) | Reuso dos Padrões Arquiteturais Existentes e Acoplamento Mínimo no `OrderService` | Aceito | Módulo `src/modules/webhooks/`, `AppError` (`WEBHOOK_*`), Pino, Zod, UUIDs e função pura `publishWebhookEvent(tx, ...)`. |
| [ADR-007](./ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md) | Snapshot do Payload Enxuto na Inserção e Filtragem Antecipada por Status | Aceito | Filtragem por status assinados antes da inserção e persistência de snapshot JSON enxuto (sem `items`, ≤ 64KB). |

## Documentos Relacionados

- [RFC — Proposta Arquitetural](../RFC.md)
- [FDD — Feature Design Document](../FDD.md)
- [PRD — Product Requirements Document](../PRD.md)
- [TRACKER — Rastreabilidade](../TRACKER.md)
