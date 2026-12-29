# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Plataforma), Bruno (Eng. Pedidos), Marcos (PM)

## Contexto

Com os eventos persistidos na tabela `webhook_outbox` no MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), é necessário definir como esses eventos serão consumidos e entregues aos endpoints dos clientes B2B respeitando o SLA acordado de latência abaixo de 10 segundos (`[09:02] Marcos`).

Atualmente, a aplicação possui apenas um entrypoint HTTP em `src/server.ts`, que inicializa o servidor Express e compartilha a instância singleton de `PrismaClient` exportada por `src/config/database.ts`. Precisamos decidir tanto o mecanismo de detecção de novos eventos no MySQL quanto a topologia de processo do consumidor e o modelo de ordenação de entrega (`[09:08]-[09:13]`).

## Decisão

Executar o consumidor de webhooks como um **processo Node.js separado** em modo **polling periódico de 2 segundos**:

1. **Processo isolado:** criar um entrypoint dedicado (proposto como `src/worker.ts`) com script próprio (`npm run worker` em `package.json`), espelhando o padrão de inicialização e *graceful shutdown* de `src/server.ts`, e concentrando a lógica de processamento dentro do módulo de webhooks (proposto como `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`) (`[09:11] Diego`, `[09:11] Larissa`, `[09:28] Bruno`).
2. **Conexão própria ao banco:** o worker utiliza a mesma `DATABASE_URL` e o mesmo schema Prisma, porém instancia seu próprio `PrismaClient` via `createPrismaClient()` (`src/config/database.ts`), já que roda em processo Node distinto (`[09:11] Bruno`, `[09:29] Diego`, `[09:30] Bruno`).
3. **Polling a cada 2 segundos:** o loop consulta periodicamente os eventos pendentes mais antigos em lotes pequenos, processa as entregas HTTP e atualiza o estado de cada registro (`[09:08] Diego`, `[09:09] Diego`, `[09:10] Larissa`).
4. **Topologia single-worker nesta fase:** apenas uma instância do worker ficará ativa inicialmente, garantindo ordenação implícita por `order_id` pela ordem de `created_at` na outbox; escalabilidade horizontal e ordenação global ficam documentadas como limitação conhecida para evolução futura (`[09:12] Diego`, `[09:13] Larissa`).

## Alternativas Consideradas

### 1. Executar o worker dentro do mesmo processo da API HTTP (`src/server.ts`)
- **Prós:** Menor número de processos para gerenciar no deploy inicial e compartilhamento direto do mesmo `PrismaClient`.
- **Contras:** Qualquer reinício, crash ou deploy da API interrompe imediatamente o processamento de webhooks, além de misturar carga de I/O externo (chamadas HTTP com timeout de 10s) com o event loop que serve requisições síncronas da API (`[09:11] Diego`).
- **Motivo do descarte:** Acoplamento de ciclo de vida e disponibilidade entre a API transacional e o disparador assíncrono.

### 2. Triggers do MySQL para disparo reativo
- **Prós:** Reatividade imediata à inserção de linha sem intervalo fixo de polling.
- **Contras:** O MySQL não possui mecanismo nativo de pub/sub como `LISTEN/NOTIFY` do PostgreSQL; triggers executam apenas SQL interno e exigiriam gambiarras frágeis (como escrita em arquivo ou UDF/chamada externa) para acordar um processo Node (`[09:09] Bruno`, `[09:09] Diego`).
- **Motivo do descarte:** Solução não idiomática, frágil e desnecessária diante da folga do requisito de `< 10s`.

## Consequências

### Positivas
- **Atendimento confortável ao SLA:** o pior caso de espera de polling é de 2 segundos, bem abaixo do limite de 10 segundos definido pelos clientes (`[09:02] Marcos`, `[09:09] Diego`, `[09:10] Marcos`).
- **Isolamento operacional:** reinícios da API HTTP não derrubam o processamento de entregas em andamento (`[09:11] Diego`).
- **Simplicidade de ordenação inicial:** com um único worker lendo por `created_at`, transições rápidas do mesmo pedido (ex.: `PAID` → `PROCESSING` → `SHIPPED`) são processadas na sequência correta sem complexidade de locks distribuídos (`[09:12] Diego`).

### Negativas e Trade-offs
- **Trade-off explícito (simplicidade vs. latência zero e throughput horizontal):** aceitamos latência mínima adicional de até 2 segundos em troca de evitar infraestrutura de mensageria ou hacks no MySQL (`[09:10] Larissa`).
- **Limitação de escala (single-worker):** não há garantia de ordering global nem suporte imediato a múltiplas réplicas concorrentes do worker; escalar no futuro exigirá particionamento por `order_id` ou lock pessimista (`SELECT ... FOR UPDATE SKIP LOCKED`) (`[09:12]-[09:13] Diego`, `[09:13] Larissa`).
- **Gestão de dois processos:** exige orquestrar e monitorar o processo `worker` separadamente do processo `server` e dimensionar o pool de conexões do MySQL para ambos (`[09:11] Diego`, `[09:29]-[09:30] Diego, Bruno`).

## Referências
- Transcrição: `[09:02] Marcos`, `[09:08]-[09:13] Larissa, Diego, Bruno, Marcos`, `[09:28] Bruno`, `[09:29]-[09:30] Diego, Bruno`.
- Código base existente: `src/server.ts`, `src/config/database.ts`, `package.json`.
- Decisões relacionadas: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-006](./ADR-006-reuso-padroes-arquiteturais-do-projeto.md).
