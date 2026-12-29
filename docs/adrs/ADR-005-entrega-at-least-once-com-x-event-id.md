# ADR-005: Garantia de Entrega At-Least-Once com Idempotência via `X-Event-Id`

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Plataforma), Bruno (Eng. Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto

Em comunicações distribuídas sobre HTTP com retentativas automáticas ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)), falhas de rede após o cliente processar o payload (como perda da resposta HTTP 200 ou timeout na borda de 10 segundos) ou replays manuais da DLQ podem fazer com que o mesmo evento de mudança de status seja entregue mais de uma vez (`[09:24] Diego`).

Precisamos definir qual semântica de entrega o OMS promete aos clientes B2B e qual identificador garante que o consumidor consiga tratar duplicatas sem corromper seu estado interno (`[09:24]-[09:26]`).

## Decisão

Adotar garantia de entrega **at-least-once** combinada com um identificador único e imutável por evento no header **`X-Event-Id`** (e replicado como `event_id` no payload JSON):

1. **Geração na entrada da outbox:** cada evento inserido na `webhook_outbox` recebe um UUID v4 único (`event_id`), reaproveitando o pacote `uuid` já presente em `package.json` e utilizado em `src/middlewares/request-logger.middleware.ts` (`[09:25] Diego`).
2. **Estabilidade entre retentativas e replays:** o mesmo `X-Event-Id` é preservado em todas as retentativas automáticas e em eventuais replays manuais vindos da DLQ, permitindo que o consumidor identifique entregas repetidas do mesmo evento (`[09:25] Diego`, `[09:44] Diego`).
3. **Deduplicação sob responsabilidade do cliente:** o receptor deve implementar processamento idempotente indexado por `X-Event-Id`. Essa exigência será documentada em destaque no portal de desenvolvedor pelo PM (`[09:25] Diego`, `[09:26] Marcos`).

## Alternativas Consideradas

### 1. Garantia de entrega *exactly-once*
- **Prós:** Eliminaria a necessidade de o cliente implementar deduplicação do lado consumidor.
- **Contras:** Exige protocolos de coordenação distribuída dos dois lados (como *two-phase commit* ou handshake de confirmação com estado sincronizado entre OMS e cada ERP/sistema externo), elevando drasticamente a complexidade de implementação e acoplamento entre empresas distintas (`[09:25] Diego`).
- **Motivo do descarte:** Complexidade desproporcional e impraticável em integrações B2B heterogêneas; *at-least-once* com chave de idempotência é o padrão consolidado de mercado (ex.: Stripe, GitHub) (`[09:25] Diego`).

## Consequências

### Positivas
- **Confiabilidade sem perda silenciosa:** eventos confirmados na transação de pedido são garantidamente tentados até entrega confirmada (2xx) ou encaminhamento auditável à DLQ ([ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)).
- **Alinhamento ao padrão de mercado:** clientes habituados a integrações de webhook (como Stripe e GitHub) já conhecem o padrão de deduplicação por `event_id` (`[09:25] Diego`).
- **Rastreabilidade ponta a ponta:** o `X-Event-Id` atua simultaneamente como chave de idempotência no cliente e correlação de logs/entregas entre API, outbox, worker e DLQ.

### Negativas e Trade-offs
- **Trade-off explícito (simplicidade do emissor vs. responsabilidade do consumidor):** transfere para o integrador do cliente a obrigação de armazenar/verificar `X-Event-Id` para evitar efeitos colaterais duplicados (`[09:25] Sofia`, `[09:25] Diego`).
- **Dependência de boa documentação de onboarding:** clientes que ignorarem a instrução de idempotência podem processar um mesmo evento duas vezes; mitigado pelo destaque explícito no portal de desenvolvedor (`[09:26] Marcos`).

## Referências
- Transcrição: `[09:24]-[09:26] Diego, Bruno, Sofia, Marcos, Larissa`, `[09:44] Diego`.
- Código base existente: `package.json`, `src/middlewares/request-logger.middleware.ts`.
- Decisões relacionadas: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-004](./ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md).
