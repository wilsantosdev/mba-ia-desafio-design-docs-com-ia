# ADR-007: Snapshot do Payload Enxuto na Inserção e Filtragem Antecipada por Status

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Plataforma), Bruno (Eng. Pedidos), Marcos (PM), Sofia (Eng. Segurança)

## Contexto

Quando um pedido muda de status em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), duas definições moldam diretamente o volume da tabela `webhook_outbox`, o tamanho dos requests HTTP e a fidelidade histórica das notificações:
1. Em que momento verificar se o cliente possui webhooks interessados naquele status (`OrderStatus` de `prisma/schema.prisma`) (`[09:33]-[09:34]`)?
2. O registro da outbox deve armazenar apenas o `order_id` para montar o JSON na hora do envio, ou já persistir o payload renderizado como snapshot — e quais campos devem compor esse payload (`[09:43]-[09:44]`, `[09:51]-[09:52]`)?

## Decisão

Adotar **filtragem antecipada por status na inserção da outbox** combinada com **persistência de snapshot JSON enxuto no momento da transação**:

1. **Filtragem na inserção:** dentro de `publishWebhookEvent(tx, order, fromStatus, toStatus)`, consultar apenas os webhooks ativos do `customerId` cujo filtro de eventos inclua `toStatus`. Caso nenhum webhook esteja inscrito naquele status, nenhuma linha é gravada na `webhook_outbox` (`[09:33] Marcos`, `[09:34] Bruno, Diego`).
2. **Snapshot renderizado na inserção:** montar e persistir o JSON completo do evento ainda na transação de mudança de status, congelando o estado exato do pedido naquele instante (`[09:51] Bruno`, `[09:52] Larissa, Diego, Bruno`).
3. **Payload enxuto sem `items`:** incluir apenas `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`. A lista de `items` não é enviada no webhook; clientes que precisarem de detalhes completos consultam `GET /api/v1/orders/:id` (`[09:43] Diego`, `[09:44] Bruno`).
4. **Validação rígida de 64KB:** antes de inserir/enviar, validar que o payload serializado não ultrapassa 64KB; caso exceda, lançar erro em vez de truncar silenciosamente (`[09:23]-[09:24] Sofia, Diego, Larissa`).

## Alternativas Consideradas

### 1. Guardar apenas `order_id` na outbox e renderizar o payload no momento do envio pelo worker
- **Prós:** Linhas menores na tabela `webhook_outbox`.
- **Contras:** Se o pedido sofrer outra transição (ou atualização) antes de o worker consumir o evento — cenário comum em retries de horas — o worker consultaria o estado mais recente do pedido e enviaria um payload inconsistente com o evento original (`[09:51] Bruno`, `[09:52] Larissa`).
- **Motivo do descarte:** Quebra a fidelidade histórica do evento notificado.

### 2. Inserir todo evento na outbox e filtrar os webhooks apenas no worker na hora do envio
- **Prós:** Lógica mínima dentro da transação de `changeStatus`.
- **Contras:** Gera linhas mortas na `webhook_outbox` para clientes sem webhook ou para status que ninguém assina, aumentando escrita em disco e trabalho de varredura do worker (`[09:34] Diego`, `[09:34] Bruno`).
- **Motivo do descarte:** Desperdício evitável de armazenamento e throughput da outbox.

### 3. Incluir a lista completa de `items` do pedido no payload do webhook
- **Prós:** Evitaria uma chamada subsequente do cliente ao `GET /api/v1/orders/:id`.
- **Contras:** Infla o tamanho dos payloads armazenados na outbox/DLQ e trafegados em rede, elevando risco de violar o limite de 64KB em pedidos grandes (`[09:23]-[09:24] Sofia, Diego`, `[09:43] Diego`).
- **Motivo do descarte:** Manter o contrato enxuto e previsível, delegando detalhes sob demanda à API REST existente.

## Consequências

### Positivas
- **Fidelidade temporal garantida:** mesmo em caso de retry horas depois ou replay manual da DLQ, o cliente recebe exatamente o retrato do pedido no instante da transição (`[09:52] Larissa, Diego`).
- **Outbox enxuta e performática:** evita gravar eventos sem destinatário interessado e mantém payloads leves muito abaixo do teto de 64KB (`[09:34] Bruno`, `[09:44] Bruno`).
- **Evidência completa na DLQ:** o snapshot já pronto simplifica a movimentação para `webhook_dead_letter` e o debug operacional ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)).

### Negativas e Trade-offs
- **Trade-off explícito (fidelidade e economia da outbox vs. consulta extra na transação):** a transação de `changeStatus` ganha uma consulta leve aos webhooks ativos do `customerId` (indexada por `customer_id` e `active`) e serializa o JSON antes do commit (`[09:34] Bruno`, `[09:52] Larissa`).
- **Chamada adicional do cliente para itens:** consumidores que precisarem dos produtos do pedido deverão realizar um `GET /api/v1/orders/:id` após receber a notificação (`[09:43] Diego`).

## Referências
- Transcrição: `[09:23]-[09:24] Sofia, Diego, Larissa`, `[09:33]-[09:34] Marcos, Diego, Bruno`, `[09:43]-[09:44] Marcos, Diego, Bruno`, `[09:51]-[09:52] Bruno, Larissa, Diego`.
- Código base existente: `src/modules/orders/order.service.ts`, `src/modules/orders/order.status.ts`, `prisma/schema.prisma`.
- Decisões relacionadas: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-006](./ADR-006-reuso-padroes-arquiteturais-do-projeto.md).
