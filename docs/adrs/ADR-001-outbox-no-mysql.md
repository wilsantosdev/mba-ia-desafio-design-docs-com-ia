# ADR-001: Padrão Outbox Transacional no MySQL Existente

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Plataforma), Bruno (Eng. Pedidos), Marcos (PM), Sofia (Eng. Segurança)

## Contexto

O Order Management System (OMS) precisa notificar clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) quando o status de um pedido muda, com latência percebida abaixo de 10 segundos (`[09:00] Marcos`, `[09:02] Marcos`).

Atualmente, a transição de status em `src/modules/orders/order.service.ts` (`OrderService.changeStatus`) já executa uma transação SQL densa via `this.prisma.$transaction(async (tx) => ...)`, responsável por validar a máquina de estados, debitar ou repor `stockQuantity` em `products`, atualizar `orders` e registrar a auditoria em `order_status_history` (`[09:04] Bruno`). Além disso, a infraestrutura atual do repositório conta apenas com o banco MySQL 8.0 (`docker-compose.yml` e `prisma/schema.prisma`), e o time de engenharia é pequeno (`[09:07] Diego`).

Precisamos garantir consistência atômica entre a mudança de status do pedido e a emissão do evento de notificação: não pode ocorrer um cenário em que o status muda no banco mas o evento de webhook se perde, nem um evento ser disparado caso a transação sofra rollback (`[09:06] Diego`, `[09:40] Bruno`).

## Decisão

Adotar o **padrão Transactional Outbox** utilizando o **MySQL existente** como armazenamento de eventos pendentes:

1. Criar uma tabela `webhook_outbox` no schema Prisma (`prisma/schema.prisma`), com chave primária UUID (`@db.Char(36)`), seguindo o padrão das demais entidades do projeto (`[09:51] Larissa`).
2. Inserir os eventos na `webhook_outbox` **dentro da mesma transação Prisma (`tx`)** executada por `OrderService.changeStatus` (`[09:06] Diego`, `[09:40] Bruno`, `[09:41] Diego`). Se a inserção na outbox falhar, toda a transação de mudança de status sofre rollback; se o commit concluir, o evento está garantidamente persistido.
3. Indexar a tabela por status de processamento (ex.: pendente, processando, falhou, entregue) e por `created_at` para permitir leitura eficiente em lotes pequenos por um worker separado (`[09:08] Diego`).
4. Manter o arquivamento de linhas já entregues (ex.: após 30 dias) **fora do escopo desta fase**, a ser endereçado posteriormente conforme o volume crescer (`[09:08] Diego`).

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro de `OrderService.changeStatus`
- **Prós:** Simplicidade aparente no código inicial, sem tabela adicional nem processo worker.
- **Contras:** Qualquer endpoint lento ou indisponível de cliente travaria a transação pesada de mudança de status (que manipula pedidos, histórico e estoque) e geraria o dilema insolúvel de dar ou não rollback na mudança de status diante de falha externa (`[09:04] Bruno`, `[09:06] Diego`).
- **Motivo do descarte:** Incompatível com a disponibilidade e latência da operação crítica de pedidos.

### 2. Broker externo ou Redis Streams
- **Prós:** Consumo orientado a push/streams sem polling no banco relacional e maior desacoplamento em alto volume.
- **Contras:** Exigiria provisionar, monitorar e operar nova infraestrutura (ex.: Redis Cluster) para um time pequeno, além de reintroduzir o problema de *dual-write* entre MySQL e o broker (risco de inconsistência sem outbox/CDC). Considerado *overengineering* para o estágio atual (`[09:07] Larissa`, `[09:07] Diego`).
- **Motivo do descarte:** Custo operacional desproporcional frente à solução nativa no MySQL já em produção.

## Consequências

### Positivas
- **Atomicidade garantida:** mudança de status, movimentação de estoque, auditoria (`order_status_history`) e enfileiramento na `webhook_outbox` compartilham a mesma transação ACID no MySQL (`[09:06] Diego`, `[09:40] Bruno`).
- **Zero infraestrutura adicional:** reaproveita o MySQL 8.0 já configurado em `docker-compose.yml` e gerenciado via Prisma (`prisma/schema.prisma`), mantendo o custo operacional baixo (`[09:07] Diego`).
- **Isolamento de falhas externas:** indisponibilidade ou lentidão nos servidores dos clientes B2B não bloqueiam nem causam rollback nas transições de pedidos (`[09:04] Bruno`).

### Negativas e Trade-offs
- **Trade-off explícito (simplicidade operacional vs. carga no banco relacional):** o MySQL passa a absorver escritas adicionais por transição de status e leituras periódicas do worker; se o volume crescer muito, será necessário implementar rotina de arquivamento/expurgo pós-30 dias (`[09:08] Diego`).
- **Acoplamento transacional à inserção na outbox:** uma falha inesperada ao gravar na outbox (como payload acima do limite de 64KB) provocará rollback da mudança de status (`[09:40] Bruno`).
- **Consistência eventual na entrega externa:** a notificação deixa de ser imediata no instante do commit, dependendo do ciclo de polling do worker (detalhado em [ADR-002](./ADR-002-worker-separado-em-polling.md)).

## Referências
- Transcrição: `[09:03] Larissa`, `[09:04] Bruno`, `[09:06]-[09:08] Diego`, `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Diego`, `[09:51] Larissa`.
- Código base existente: `src/modules/orders/order.service.ts`, `prisma/schema.prisma`, `docker-compose.yml`.
- Decisões relacionadas: [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-006](./ADR-006-reuso-padroes-arquiteturais-do-projeto.md), [ADR-007](./ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md).
