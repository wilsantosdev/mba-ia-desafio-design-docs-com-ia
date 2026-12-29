# RFC-001: Sistema de Webhooks Outbound de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
| :--- | :--- |
| **Documento** | RFC-001 — Sistema de Webhooks de Notificação de Pedidos |
| **Autor** | Engenharia OMS (consolidado a partir da reunião técnica) |
| **Status** | Em Revisão (Decisões-base acordadas em reunião; aguardando validação final de design antes da implementação) |
| **Data** | 2026-12-29 |
| **Revisores** | **Larissa** (Tech Lead), **Marcos** (Product Manager), **Bruno** (Engenheiro Pleno — Pedidos), **Diego** (Engenheiro Sênior — Plataforma), **Sofia** (Engenheira de Segurança) |
| **Estimativa** | 3 sprints (incluindo mínimo de 2 dias úteis de revisão de segurança antes do deploy) |
| **Documentos Irmãos** | [PRD](./PRD.md) · [FDD](./FDD.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md) |

---

## 2. Resumo Executivo (TL;DR)

Propomos introduzir um mecanismo **outbound de webhooks** no Order Management System (OMS) para notificar clientes B2B em menos de 10 segundos sempre que o status de um pedido mudar, eliminando o polling recorrente em `GET /api/v1/orders`.

A arquitetura baseia-se em **Transactional Outbox no MySQL existente** (gravada atomicamente na mesma transação da mudança de status do pedido), consumida por um **processo Node.js worker separado** em polling a cada 2 segundos. As entregas seguem garantia **at-least-once** com chave de idempotência `X-Event-Id`, autenticação **HMAC-SHA256** com secret exclusiva por endpoint (e rotação sem downtime com *grace period* de 24h), timeout HTTP de 10s, **5 tentativas com backoff exponencial** (~15h de janela) e encaminhamento para uma tabela **Dead Letter Queue (DLQ)** dedicada com replay manual restrito a usuários `ADMIN`. O módulo reutiliza integralmente os padrões já consolidados na codebase (módulos Express/Zod, `AppError`, Pino, Prisma e JWT).

---

## 3. Contexto e Problema

Três clientes B2B estratégicos — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações em tempo real (definido pelos clientes como latência **inferior a 10 segundos**) quando seus pedidos sofrem transições de status no OMS (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`). Atualmente, a aplicação não possui eventos, filas nem notificações externas: esses clientes executam polling constante em `GET /api/v1/orders`, resultando em integrações lentas e custosas. A Atlas Comercial sinalizou risco concreto de migração para um concorrente caso a solução não seja entregue até o fim do trimestre (meta: fim de novembro).

Do ponto de vista técnico, a transição de status em `src/modules/orders/order.service.ts` (`OrderService.changeStatus`) já concentra uma transação crítica que valida a máquina de estados, atualiza `orders`, grava `order_status_history` e ajusta `stock_quantity` em `products`. Qualquer acoplamento síncrono de chamadas HTTP externas nessa transação comprometeria a disponibilidade do núcleo do OMS. Além disso, o time de engenharia é enxuto e opera hoje exclusivamente com MySQL 8.0 via Prisma — adicionar novos componentes distribuídos de mensageria elevaria o custo operacional sem justificativa proporcional.

---

## 4. Proposta Técnica (Visão Arquitetural)

A solução mantém o escopo estritamente **outbound** (OMS → cliente) e divide-se em quatro blocos integrados à stack existente (Node.js >= 20, TypeScript, Express, Prisma, MySQL 8.0):

```mermaid
flowchart LR
    OP["Operador / API Client<br/>PATCH /api/v1/orders/:id/status"] --> API["OMS API Process<br/>(src/server.ts)"]
    subgraph TX["Transação SQL Única (MySQL 8.0)"]
        API --> ORD["orders + order_status_history<br/>+ products (estoque)"]
        API --> PUB["publishWebhookEvent(tx)<br/>Filtro por status + Snapshot ≤ 64KB"]
        PUB --> OUT["webhook_outbox"]
    end
    WK["Webhook Worker Process<br/>(src/worker.ts — polling 2s)"] -->|"Lê lote pendente"| OUT
    WK -->|"HTTPS POST + HMAC-SHA256<br/>X-Event-Id / X-Timestamp / X-Webhook-Id<br/>Timeout 10s"| EXT["Endpoint HTTPS do Cliente B2B"]
    WK -->|"Registra tentativas"| DEL["webhook_deliveries"]
    WK -->|"Após 5 falhas (~15h)"| DLQ["webhook_dead_letter"]
    ADM["Admin (Role ADMIN)<br/>POST /api/v1/admin/webhooks/dead-letter/:id/replay"] --> API
    API -. "Reenfileira + Log de Auditoria" .-> OUT
```

### Pilares da Arquitetura Proposta
1. **Persistência Atômica e Snapshot Antecipado:** Dentro da transação existente de `OrderService.changeStatus`, uma função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` verifica quais webhooks ativos do cliente assinam `toStatus` e grava na `webhook_outbox` o snapshot JSON enxuto (sem `items`, limitado a 64KB). Se a gravação na outbox falhar, a transação sofre rollback integral.
2. **Desacoplamento por Processo Worker em Polling:** Um novo entrypoint Node.js (`src/worker.ts`, executado via `npm run worker`) com instância própria de `PrismaClient` consulta eventos pendentes a cada 2 segundos em lote, mantendo latência de disparo bem abaixo do teto de 10 segundos. Nesta primeira fase, opera em topologia **single-worker**, garantindo ordenação implícita por `order_id` via `created_at`.
3. **Resiliência e Recuperação Operacional:** Envios com falha ou timeout (> 10s) seguem backoff exponencial em 5 tentativas (`1m`, `5m`, `30m`, `2h`, `12h`). Após a 5ª falha, o evento vai para a tabela `webhook_dead_letter`, podendo ser reprocessado manualmente por administradores (`ADMIN`) com registro de auditoria.
4. **Segurança e Gestão via API:** Endpoints autenticados via JWT permitem gerenciar cadastros de webhook (URL obrigatoriamente HTTPS), rotacionar secrets com *grace period* de 24 horas e consultar o histórico das entregas. Cada disparo é assinado com HMAC-SHA256 (`X-Signature`) usando secret exclusiva por endpoint e inclui `X-Event-Id` para deduplicação *at-least-once* no cliente.
5. **Reuso Máximo da Codebase:** Novo módulo em `src/modules/webhooks/` seguindo a anatomia existente (`controller`, `service`, `repository`, `routes`, `schemas`), reaproveitando `AppError` (códigos `WEBHOOK_*`), `errorMiddleware`, `validate` (Zod), `authenticate`/`requireRole`, Pino e UUIDs.

> Os contratos HTTP completos, modelagem Prisma, fluxos passo a passo, matriz de erros `WEBHOOK_*`, observabilidade e integração linha-a-linha com o código existente estão especificados no [FDD](./FDD.md).

---

## 5. Alternativas Consideradas

| Alternativa Avaliada | Trade-off e Motivo do Descarte | Decisão Adotada |
| :--- | :--- | :--- |
| **Chamada HTTP síncrona em `OrderService.changeStatus`** | Travaria a transação pesada de pedidos/estoque diante de clientes lentos e criaria inconsistência (dar ou não rollback no status se o cliente estiver fora do ar). | Outbox transacional assíncrona ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)). |
| **Redis Streams ou broker externo** | Exigiria subir, monitorar e operar nova infraestrutura (ex.: Redis Cluster) para um time pequeno, configurando *overengineering* além de reintroduzir risco de *dual-write*. | Outbox no MySQL existente ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)). |
| **Triggers do MySQL para disparo reativo** | O MySQL não possui `LISTEN/NOTIFY` nativo como PostgreSQL; acordar um processo externo a partir de triggers exigiria gambiarras frágeis, desnecessárias frente ao SLA de `< 10s`. | Worker separado com polling a cada 2s ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)). |
| **Worker embutido no mesmo processo da API HTTP** | Reinícios ou crashes da API derrubariam o worker e entregas em andamento, acoplando disponibilidade de I/O externo ao servidor HTTP. | Processo separado em `src/worker.ts` ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)). |
| **Retry indefinido ou apenas 3 tentativas** | Retry indefinido mantém eventos eternamente pendentes se um cliente desativar o endpoint; apenas 3 tentativas (~30 min) falhariam durante manutenções planejadas de 2h já observadas em clientes. | 5 tentativas (`1m/5m/30m/2h/12h`) + tabela `webhook_dead_letter` ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)). |
| **Garantia *exactly-once*** | Exige coordenação distribuída bilateral complexa entre OMS e ERPs externos dos clientes, desproporcional para integrações B2B heterogêneas. | *At-least-once* com `X-Event-Id` para dedup no cliente ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)). |
| **Secret global única da plataforma** | Um único vazamento de credencial em log de cliente comprometeria todos os clientes integrados simultaneamente. | Secret exclusiva por endpoint com rotação e grace period de 24h ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)). |
| **Renderização tardia do payload no worker** | Se o pedido mudasse novamente antes do envio ou retry, o payload refletiria o estado futuro em vez do estado no instante da transição. | Snapshot JSON enxuto gravado na inserção da outbox ([ADR-007](./adrs/ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md)). |

---

## 6. Questões em Aberto

Os pontos abaixo foram explicitamente levantados na reunião e mantidos em aberto ou adiados para decisão posterior após observação em produção:

1. **Rate limiting de saída por cliente:** Se um cliente sofrer picos de 50+ transições de status em um minuto, devemos limitar a taxa de disparos simultâneos para não sobrecarregar o endpoint dele? **Status:** *Observar em produção e decidir depois* (`[09:38]-[09:39] Diego, Larissa`).
2. **Escalabilidade horizontal do worker e ordering multi-instância:** A fase inicial operará como single-worker (ordering implícita por `order_id`). Quando o volume exigir múltiplas réplicas concorrentes, adotaremos particionamento por `order_id` ou lock pessimista no MySQL? **Status:** *Adiado como evolução futura* (`[09:12]-[09:13] Diego, Bruno, Larissa`).
3. **Política exata de arquivamento e retenção da `webhook_outbox`:** Foi citado arquivar linhas entregues após ~30 dias, mas o mecanismo (job agendado, partição ou expurgo) e o prazo definitivo ficaram fora do escopo desta entrega. **Status:** *Fora de escopo da fase 1; definir antes do crescimento prolongado da tabela* (`[09:08] Diego`).
4. **Endurecimento de permissões (RBAC) para gestão de webhooks:** Nesta fase, qualquer usuário autenticado (`ADMIN` ou `OPERATOR`) pode criar/editar/remover webhooks, restringindo `ADMIN` apenas ao replay da DLQ. Quando e sob qual critério restringiremos o CRUD por role ou vínculo explícito ao cliente? **Status:** *Postergado para endurecimento futuro* (`[09:36]-[09:37] Marcos, Sofia`).

---

## 7. Impacto e Riscos

- **Impacto na transação crítica de pedidos:** `OrderService.changeStatus` ganha uma leitura de webhooks ativos do cliente e inserção na `webhook_outbox`. Mitigado via índices adequados (`customer_id`, `active`) e payload enxuto sem `items`.
- **Risco de vazamento de secrets em logs:** Histórico de vazamento em cliente reforça a necessidade de redação no logger Pino (`src/shared/logger/index.ts`), retorno da secret apenas na criação/rotação e revisão obrigatória da Sofia (mínimo de 2 dias úteis antes do deploy).
- **Risco de processamento duplicado no cliente:** Como a entrega é *at-least-once*, clientes que não implementarem deduplicação por `X-Event-Id` podem duplicar efeitos colaterais. Mitigado por documentação destacada no portal de desenvolvedor sob responsabilidade do PM (Marcos).
- **Risco de acúmulo silencioso na DLQ:** Sem fallback por e-mail nesta fase (explicitamente adiado), clientes offline por mais de 15 horas dependerão de monitoramento interno da DLQ e da consulta ao histórico de entregas via API.
- **Impacto operacional e de prazo:** Adição de um segundo processo Node (`src/worker.ts`) no deploy e cronograma estimado em **3 sprints** para atender a janela de fim de novembro solicitada pela Atlas Comercial.

---

## 8. Decisões Relacionadas

Todas as decisões arquiteturais fechadas nesta proposta estão formalizadas nos seguintes ADRs:

- [ADR-001: Padrão Outbox Transacional no MySQL Existente](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial, Timeout de 10s e DLQ Separada](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)
- [ADR-005: Garantia de Entrega At-Least-Once com Idempotência via `X-Event-Id`](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos Padrões Arquiteturais Existentes e Acoplamento Mínimo no `OrderService`](./adrs/ADR-006-reuso-padroes-arquiteturais-do-projeto.md)
- [ADR-007: Snapshot do Payload Enxuto na Inserção e Filtragem Antecipada por Status](./adrs/ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md)
