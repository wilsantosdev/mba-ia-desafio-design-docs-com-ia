# PRD — Product Requirements Document: Sistema de Webhooks de Notificação de Pedidos

- **Produto:** Order Management System (OMS)
- **Responsável de Produto:** Marcos (Product Manager)
- **Stakeholders Técnicos:** Larissa (Tech Lead), Bruno (Eng. Pedidos), Diego (Eng. Plataforma), Sofia (Eng. Segurança)
- **Prazo Alvo:** Fim de novembro (estimativa de engenharia: 3 sprints, incluindo revisão de segurança)
- **Documentos Relacionados:** [RFC](./RFC.md) · [FDD](./FDD.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md)

---

## 1. Resumo e Contexto da Feature

O Order Management System (OMS) gerencia hoje o ciclo de vida completo de pedidos (`PENDING` → `PAID` → `PROCESSING` → `SHIPPED` → `DELIVERED` / `CANCELLED`), incluindo controle transacional de estoque e histórico de auditoria de status (`prisma/schema.prisma`, `src/modules/orders/order.status.ts`). Contudo, a plataforma não dispõe de nenhum mecanismo de notificação ativa para sistemas externos.

Esta feature introduz um **Sistema de Webhooks Outbound de Notificação de Pedidos**: sempre que o status de um pedido muda no OMS, a plataforma dispara automaticamente uma requisição HTTP POST autenticada para os endpoints HTTPS previamente cadastrados pelo cliente B2B correspondente, filtrando apenas os status de interesse e garantindo entrega resiliente sem depender de consultas manuais ou polling contínuo.

---

## 2. Problema e Motivação

Três clientes B2B relevantes — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — formalizaram a necessidade de receber atualizações em tempo real sobre mudanças de status dos seus pedidos (`[09:00] Marcos`).

Atualmente, para descobrir se um pedido avançou de status, esses clientes precisam consultar periodicamente o endpoint `GET /api/v1/orders` (polling). Esse modelo causa três problemas concretos:
1. **Experiência de integração lenta:** atualizações demoram conforme o intervalo de polling configurado por cada cliente ou exigem atualização manual.
2. **Custo operacional desnecessário:** chamadas repetitivas de consulta consomem recursos tanto na infraestrutura do cliente quanto na API do OMS mesmo quando não houve mudança de status.
3. **Risco direto de churn comercial:** a **Atlas Comercial** sinalizou explicitamente que pode migrar para um concorrente caso a capacidade de notificação em tempo real não seja entregue até o fim do trimestre (meta solicitada: fim de novembro) (`[09:00] Marcos`, `[09:45] Marcos`).

---

## 3. Público-Alvo e Cenários de Uso

### Perfis de Usuários e Personas
1. **Times de Integração dos Clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo):** consomem as notificações outbound em seus sistemas/ERPs, validam a autenticidade via HMAC-SHA256, deduplicam eventos via `X-Event-Id` e, quando precisam dos itens completos do pedido, consultam `GET /api/v1/orders/:id`.
2. **Usuários Operadores Autenticados na API (`OPERATOR` / `ADMIN` representando clientes):** cadastram, editam, removem e rotacionam credenciais de webhooks pela API autenticada via JWT, além de consultar o histórico das últimas entregas para troubleshooting (`[09:32] Marcos`, `[09:34] Marcos`, `[09:36]-[09:37] Marcos, Sofia`).
3. **Administradores da Plataforma OMS (`ADMIN`):** reprocessam manualmente eventos que falharam permanentemente e foram enviados para a Dead Letter Queue (DLQ), com rastreabilidade auditável (`[09:18] Diego`, `[09:35]-[09:36] Larissa, Sofia`).

### Cenários Principais de Uso
- **Onboarding de cliente B2B:** um representante autenticado cadastra a URL HTTPS da Atlas Comercial escolhendo ouvir `SHIPPED` e `DELIVERED`, recebe a secret gerada pela plataforma e configura o receptor da Atlas com validação HMAC-SHA256.
- **Notificação automática de mudança de status:** um operador atualiza um pedido da Atlas para `SHIPPED`; em menos de 10 segundos o endpoint da Atlas recebe o payload enxuto assinado e dispara seu fluxo logístico interno.
- **Recuperação de manutenção planejada:** o sistema da MaxDistribuição entra em manutenção por 2 horas; o OMS retenta automaticamente dentro da janela de ~15 horas e entrega os eventos assim que o endpoint volta ao ar, sem perda de dados.
- **Rotação segura de credencial:** após suspeita de exposição de secret em log do cliente, solicita-se rotação pela API; o cliente migra para a nova secret dentro das 24 horas de *grace period* sem perder notificações.
- **Diagnóstico e replay operacional:** após indisponibilidade prolongada (> 15h), o cliente verifica as falhas no histórico de entregas e aciona o suporte; um usuário `ADMIN` executa o replay manual a partir da DLQ.

---

## 4. Objetivos e Métricas de Sucesso

| ID | Objetivo de Negócio / Produto | Métrica | Meta Quantitativa | Origem |
| :--- | :--- | :--- | :--- | :--- |
| `PRD-OBJ-01` | Entregar percepção de "tempo real" aos clientes B2B | Latência entre commit da mudança de status e tentativa inicial de entrega HTTP | **< 10 segundos** (com polling de **2 segundos** no worker) | `[09:02] Marcos`, `[09:09]-[09:10] Diego, Marcos, Larissa` |
| `PRD-OBJ-02` | Retenção dos clientes B2B estratégicos (evitar churn da Atlas Comercial) | Conclusão da feature no prazo acordado | **Entrega em até 3 sprints** (prazo alvo: **fim de novembro**), incluindo **≥ 2 dias úteis** de revisão de segurança | `[09:00] Marcos`, `[09:45]-[09:47] Marcos, Larissa, Sofia` |
| `PRD-OBJ-03` | Absorver janelas de indisponibilidade e manutenção dos clientes sem perda | Janela total de retentativas automáticas antes da DLQ | **5 tentativas** com backoff exponencial cobrindo **~15 horas** (`1m/5m/30m/2h/12h`) e **0 eventos perdidos** após commit | `[09:06] Diego`, `[09:15]-[09:17] Diego, Larissa` |
| `PRD-OBJ-04` | Permitir rotação de credenciais sem downtime nos clientes | Janela de convivência entre secret antiga e nova | **24 horas** de *grace period* após rotação | `[09:21]-[09:22] Sofia` |
| `PRD-OBJ-05` | Reduzir dependência de polling em `GET /api/v1/orders` pelos 3 clientes piloto | Adoção de webhooks por Atlas Comercial, MaxDistribuição e Nova Cargo | **3/3 clientes piloto** integrados via webhook outbound em substituição ao polling periódico | `[09:00] Marcos` |

---

## 5. Escopo

### Incluso nesta Entrega
- Sistema de webhooks estritamente **outbound** (OMS → endpoint HTTPS do cliente) disparado nas mudanças de status de pedidos.
- Endpoints REST autenticados (JWT) para CRUD de webhooks (`POST`, `GET`, `PATCH`, `DELETE`), rotação de secret (com *grace period* de 24h) e consulta ao histórico das últimas entregas (até 100 por consulta).
- Filtragem de notificações por lista de `OrderStatus` configurada por endpoint.
- Persistência atômica de eventos na outbox do MySQL com snapshot enxuto do pedido (sem `items`).
- Worker separado em polling (2s), timeout de 10s, 5 retentativas com backoff exponencial (~15h) e tabela DLQ dedicada.
- Endpoint administrativo (`ADMIN`) para replay manual da DLQ com registro de auditoria.
- Segurança com HMAC-SHA256 (`X-Signature`), secret única por endpoint, TLS obrigatório, limite de 64KB e cabeçalhos `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id`.
- Documentação para clientes no portal de desenvolvedor (sob responsabilidade do PM) destacando integração via API e deduplicação por `X-Event-Id`.

### Fora de Escopo (Explicitamente Descartado ou Adiado na Reunião)
1. **Webhooks inbound (cliente → OMS):** explicitamente excluído; clientes desejam apenas receber notificações (`[09:02]-[09:03] Marcos, Sofia`).
2. **Notificação por e-mail como fallback em falhas consecutivas:** adiado para uma próxima fase após medição de impacto (`[09:37]-[09:38] Marcos, Larissa`).
3. **Dashboard / painel visual para o cliente gerenciar webhooks:** fora de escopo; nesta fase a gestão é exclusivamente via endpoints de API, ficando o painel como projeto separado do time de frontend (`[09:39]-[09:40] Marcos, Larissa`).
4. **Rate limiting de saída por cliente:** adiado para observação em produção antes de eventual implementação (`[09:38]-[09:39] Diego, Larissa`).
5. **Arquivamento/expurgo automático de linhas entregues da outbox após 30 dias:** explicitamente declarado fora de escopo desta feature (`[09:08] Diego`).
6. **Envio da lista de itens (`items`) do pedido no payload:** excluído para manter payloads enxutos; detalhes continuam acessíveis via `GET /api/v1/orders/:id` (`[09:43] Diego`).
7. **Garantia de ordering global / execução com múltiplos workers paralelos:** adiado como evolução futura; fase 1 opera como single-worker com ordering implícita por `order_id` (`[09:12]-[09:13] Diego, Larissa, Marcos`).
8. **Endurecimento granular de RBAC no CRUD de webhooks:** adiado; nesta fase qualquer usuário autenticado pode gerenciar webhooks, restringindo `ADMIN` ao replay da DLQ (`[09:36]-[09:37] Marcos, Sofia`).

---

## 6. Requisitos Funcionais

| ID | Requisito Funcional | Origem |
| :--- | :--- | :--- |
| `PRD-FR-01` | **Cadastro de webhook:** o sistema deve permitir cadastrar um webhook via API autenticada (`POST`), informando `customerId`, URL HTTPS, lista de status (`OrderStatus`) de interesse e estado ativo, gerando e retornando uma secret exclusiva na criação. | `[09:21] Sofia, Bruno`, `[09:23] Sofia`, `[09:31]-[09:33] Marcos, Larissa` |
| `PRD-FR-02` | **Listagem de webhooks por cliente:** o sistema deve permitir listar os webhooks cadastrados de um `customerId` (`GET`), sem expor as secrets armazenadas. | `[09:33] Bruno`, `[09:21] Sofia` |
| `PRD-FR-03` | **Edição de webhook:** o sistema deve permitir editar URL, lista de eventos/status assinados e status ativo/inativo de um webhook (`PATCH`). | `[09:33] Bruno` |
| `PRD-FR-04` | **Remoção de webhook:** o sistema deve permitir remover um webhook cadastrado (`DELETE`). | `[09:33] Bruno` |
| `PRD-FR-05` | **Rotação de secret com *grace period* de 24h:** o sistema deve fornecer um endpoint para rotacionar a secret de um webhook, mantendo a secret anterior válida em paralelo por 24 horas antes de expirar. | `[09:21]-[09:22] Sofia` |
| `PRD-FR-06` | **Filtragem antecipada por status do pedido:** ao ocorrer mudança de status de um pedido, o sistema deve enfileirar evento apenas para webhooks ativos daquele cliente que incluam o novo status (`to_status`) em sua lista configurada. | `[09:33]-[09:34] Marcos, Bruno, Diego` |
| `PRD-FR-07` | **Disparo automático assíncrono com snapshot enxuto:** a mudança de status de pedido deve gerar atomicamente um evento com snapshot JSON enxuto (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`, sem `items`), enviado via HTTP POST por worker separado. | `[09:06] Diego`, `[09:40] Bruno`, `[09:43] Diego`, `[09:51]-[09:52] Bruno, Larissa, Diego` |
| `PRD-FR-08` | **Assinatura e headers de rastreabilidade na entrega:** cada requisição outbound deve incluir os headers `Content-Type: application/json`, `X-Event-Id` (UUID), `X-Signature` (HMAC-SHA256 sobre o payload), `X-Timestamp` e `X-Webhook-Id`. | `[09:20] Sofia`, `[09:25] Diego`, `[09:44]-[09:45] Diego, Sofia` |
| `PRD-FR-09` | **Retry automático com backoff exponencial:** em caso de timeout (> 10s), erro de rede ou resposta HTTP não-2xx, o sistema deve realizar até 5 retentativas com intervalos de `1m`, `5m`, `30m`, `2h` e `12h`. | `[09:15]-[09:17] Diego, Larissa`, `[09:42] Diego` |
| `PRD-FR-10` | **Encaminhamento para DLQ após esgotar retentativas:** eventos que falharem após todas as tentativas devem ser movidos para uma tabela dedicada de Dead Letter Queue preservando payload, motivo da falha e timestamp. | `[09:15] Diego`, `[09:18] Diego` |
| `PRD-FR-11` | **Consulta ao histórico de entregas:** o sistema deve fornecer endpoint `GET /api/v1/webhooks/:id/deliveries` para consultar as últimas entregas (até 100), exibindo sucesso/falha, payload, resposta e tempo de resposta. | `[09:34] Marcos` |
| `PRD-FR-12` | **Replay manual de DLQ restrito a `ADMIN` com auditoria:** o sistema deve fornecer endpoint `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, acessível apenas à role `ADMIN`, para recolocar o evento na outbox como pendente e registrar em log quem realizou o replay. | `[09:18]-[09:19] Diego, Larissa`, `[09:35]-[09:36] Diego, Larissa, Sofia` |

---

## 7. Requisitos Não Funcionais

- **Latência de entrega:** entrega percebida em **menos de 10 segundos** após a mudança de status (atendida por polling de 2 segundos) (`[09:02] Marcos`, `[09:09]-[09:10] Diego, Marcos`).
- **Atomicidade e consistência:** a gravação do evento na outbox deve ocorrer na mesma transação SQL da mudança de status; falha na outbox reverte a mudança de status (`[09:06] Diego`, `[09:40]-[09:41] Bruno, Diego`).
- **Segurança de transporte e integridade:** URLs obrigatoriamente em **HTTPS** (TLS); assinatura **HMAC-SHA256** com secret exclusiva por endpoint; proteção contra vazamento de secrets em logs (`[09:20]-[09:23] Sofia, Diego`).
- **Limite de payload:** tamanho máximo estrito de **64KB** por evento; excedendo esse teto, o sistema deve retornar erro em vez de truncar (`[09:23]-[09:24] Sofia, Diego, Larissa`).
- **Semântica de entrega e idempotência:** garantia **at-least-once** com identificador `X-Event-Id` imutável entre tentativas para deduplicação no cliente (`[09:24]-[09:26] Diego, Larissa`).
- **Timeout externo:** máximo de **10 segundos** por tentativa HTTP contra o endpoint do cliente (`[09:42] Sofia, Diego`).
- **Isolamento de processos:** worker rodando como processo independente da API HTTP para resistir a reinícios da API (`[09:11] Diego`).
- **Ordenação (limitação conhecida):** ordering implícita por `order_id` garantida enquanto operar em single-worker; sem garantia de ordering global (`[09:12]-[09:13] Diego, Larissa`).
- **Padronização de domínio:** reutilização de `AppError` (prefixo `WEBHOOK_`), Pino, Zod, Prisma UUID e middlewares existentes (`[09:27]-[09:30] Bruno, Larissa`).

---

## 8. Decisões e Trade-offs Principais

As decisões arquiteturais detalhadas estão documentadas no [RFC](./RFC.md) e nos [ADRs 001 a 007](./adrs/README.md). Do ponto de vista de produto e engenharia, os principais trade-offs acordados são:

1. **Outbox no MySQL vs. Broker Externo ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)):** priorizamos velocidade de entrega dentro das 3 sprints e zero infra adicional para o time pequeno, aceitando que a tabela outbox precisará de política de arquivamento em fase futura.
2. **Polling de 2s em Single-Worker vs. Reatividade/Multi-Worker ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)):** aceitamos piso de 2s de latência (confortável frente ao SLA de `< 10s`) e limite inicial a uma instância de worker em troca de simplicidade e ordenação implícita por pedido.
3. **At-Least-Once vs. Exactly-Once ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)):** seguimos padrão de mercado (Stripe/GitHub), transferindo a deduplicação por `X-Event-Id` para os clientes e mitigando com documentação destacada no portal de desenvolvedor.
4. **Payload Enxuto sem `items` ([ADR-007](./adrs/ADR-007-snapshot-payload-na-insercao-e-filtragem-antecipada.md)):** mantemos entregas leves e abaixo de 64KB, exigindo chamada subsequente a `GET /api/v1/orders/:id` caso o cliente precise dos itens.
5. **5 Tentativas (~15h) + Replay Manual vs. Retry Infinito ou Alerta por E-mail ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)):** cobrimos janelas reais de manutenção de clientes sem entupir a outbox, deixando alertas por e-mail para uma fase posterior.

---

## 9. Dependências

1. **Revisão de segurança obrigatória (Sofia):** reserva de pelo menos **2 dias úteis** no encerramento da 3ª sprint para auditoria da implementação de HMAC-SHA256, geração de secrets e *grace period* antes do deploy (`[09:46]-[09:47] Sofia, Larissa`).
2. **Documentação no portal de desenvolvedor (Marcos):** publicação do guia de integração via API (sem dashboard visual nesta fase), destacando obrigatoriedade de validação HMAC e deduplicação idempotente por `X-Event-Id` (`[09:26] Marcos`, `[09:40] Marcos`).
3. **Infraestrutura de deploy do processo worker:** disponibilização do novo processo Node (`npm run worker` / `src/worker.ts`) conectado ao mesmo MySQL (`DATABASE_URL`) em paralelo ao processo da API (`[09:11] Diego, Larissa`, `[09:29]-[09:30] Diego, Bruno`).
4. **Alinhamento de onboarding com os 3 clientes piloto:** validação de prazos e recebimento de URLs HTTPS de homologação junto à Atlas Comercial, MaxDistribuição e Nova Cargo (`[09:47] Marcos`, `[09:49] Marcos`).

---

## 10. Riscos e Mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| :--- | :--- | :---: | :---: | :--- |
| `PRD-RISK-01` | **Churn da Atlas Comercial por atraso além do fim de novembro** | Média | Crítico | Divisão clara nas 3 sprints (outbox/DLQ → worker/retry → CRUD/integração/segurança), corte rigoroso de itens fora de escopo (dashboard, e-mail, rate limit) e alinhamento antecipado do prazo pelo PM (`[09:00]`, `[09:45]-[09:47]`). |
| `PRD-RISK-02` | **Vazamento de secret de webhook (no OMS ou no cliente)** | Média | Crítico | Secret única por endpoint (isola raio de impacto), rotação via API com *grace period* de 24h, redação no logger Pino (`src/shared/logger/index.ts`) e revisão obrigatória de 2 dias úteis pela Sofia (`[09:21]-[09:22]`, `[09:46]`). |
| `PRD-RISK-03` | **Processamento duplicado no ERP do cliente sob entrega *at-least-once*** | Média | Alto | Envio de `X-Event-Id` imutável em todas as tentativas/replays e destaque explícito no guia de integração do portal de desenvolvedor exigindo deduplicação (`[09:24]-[09:26]`). |
| `PRD-RISK-04` | **Endpoint do cliente ficar offline > 15h sem perceber (ausência de alerta por e-mail)** | Média | Médio | Disponibilização do histórico de entregas (`GET /api/v1/webhooks/:id/deliveries`), monitoramento interno da tabela `webhook_dead_letter` e replay manual via `ADMIN` (`[09:18]`, `[09:34]`, `[09:37]-[09:38]`). |
| `PRD-RISK-05` | **Sobrecarga de tráfego em endpoint do cliente durante picos (50+ pedidos/min)** | Baixa | Médio | Observar métricas de latência e taxa de falha em produção após o lançamento para decidir pela introdução de rate limiting de saída (`[09:38]-[09:39]`). |
| `PRD-RISK-06` | **Degradação da transação de mudança de status de pedidos** | Baixa | Alto | Isolamento de chamadas HTTP fora da transação via outbox, filtragem antecipada por status, payload enxuto e índices apropriados no MySQL (`[09:04]`, `[09:08]`, `[09:34]`). |

---

## 11. Critérios de Aceitação

1. Um usuário autenticado consegue cadastrar (`POST`), listar (`GET`), atualizar (`PATCH`) e remover (`DELETE`) webhooks para um `customerId`, com rejeição de URLs não-HTTPS e retorno da secret apenas na criação.
2. Ao rotacionar a secret de um webhook, o sistema retorna a nova secret e mantém a anterior válida em paralelo por exatamente 24 horas.
3. Ao mudar o status de um pedido para um status assinado por um webhook ativo do cliente, o endpoint HTTPS recebe o payload enxuto (sem `items`) em menos de 10 segundos contendo `X-Event-Id`, `X-Signature` (HMAC-SHA256 válido), `X-Timestamp` e `X-Webhook-Id`.
4. Se o status não estiver na lista de eventos do webhook (ou o cliente não tiver webhook ativo), nenhuma notificação é enfileirada nem enviada.
5. Em caso de indisponibilidade ou timeout (> 10s) do endpoint do cliente, a mudança de status no OMS conclui normalmente e o worker executa as 5 retentativas com backoff (`1m`, `5m`, `30m`, `2h`, `12h`), movendo o evento para a DLQ após exaurir as tentativas.
6. O cliente/operador consegue consultar as últimas 100 entregas de um webhook via `GET /api/v1/webhooks/:id/deliveries` com status, payload, resposta e tempo de resposta.
7. Somente usuários com role `ADMIN` conseguem acionar o replay de um evento na DLQ (`OPERATOR` recebe `403 Forbidden`), com registro de auditoria do administrador responsável.
8. Revisão de segurança pela Sofia aprovada e documentação do portal de desenvolvedor publicada antes da ativação nos 3 clientes piloto.

---

## 12. Estratégia de Testes e Validação

Alinhada à suíte de testes já existente no projeto (**Vitest + Supertest** contra MySQL real em `tests/setup.ts`, `tests/auth.test.ts` e `tests/orders.test.ts`):

1. **Testes Unitários (Vitest):**
   - Geração e verificação HMAC-SHA256 (incluindo janela de *grace period* de 24h e expiração após 24h).
   - Cálculo determinístico dos intervalos de backoff (`1m`, `5m`, `30m`, `2h`, `12h`) e transição para DLQ na 5ª falha.
   - Validações Zod: rejeição de URL `http://`, validação de enum `OrderStatus`, validação do limite de payload de 64KB (`WEBHOOK_PAYLOAD_TOO_LARGE`).
2. **Testes de Integração da API (Vitest + Supertest + MySQL real):**
   - CRUD completo de `/api/v1/webhooks`, garantindo que `secret` só aparece no `POST` e no `rotate-secret`, nunca no `GET`.
   - Atomicidade transacional em `PATCH /api/v1/orders/:id/status`: verificar gravação simultânea em `orders`, `order_status_history` e `webhook_outbox`, bem como rollback completo em falha simulada na outbox.
   - Filtragem antecipada por status (0 linhas na outbox quando o status não está assinado).
   - Controle de acesso RBAC no replay da DLQ (`403` para `OPERATOR`, `202` para `ADMIN`) e emissão de log de auditoria.
3. **Testes Ponta a Ponta do Worker (Servidor HTTP Mock Local):**
   - Cenário feliz: mudança de status → polling do worker → recebimento em `< 10s` com assinatura HMAC válida e registro em `webhook_deliveries`.
   - Cenários de falha: resposta `500` e timeout `> 10s` disparando retries preservando o mesmo `X-Event-Id`, movimentação para `webhook_dead_letter` e recuperação bem-sucedida após replay manual.
4. **Validação de Segurança (Gate Obrigatório):**
   - Revisão de código e testes de segurança conduzidos por **Sofia** (mínimo 2 dias úteis) validando entropia da geração de secret, comparação em tempo constante do HMAC, redação de logs no Pino e validação TLS (`[09:46] Sofia`).
5. **Homologação Piloto com Clientes B2B:**
   - Onboarding assistido com **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** validando recepção em ambiente de homologação, verificação de `X-Signature` e deduplicação por `X-Event-Id` antes do go-live.
