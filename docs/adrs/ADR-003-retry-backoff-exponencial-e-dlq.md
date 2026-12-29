# ADR-003: Política de Retry com Backoff Exponencial, Timeout de 10s e DLQ Separada

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Plataforma), Bruno (Eng. Pedidos), Marcos (PM), Sofia (Eng. Segurança)

## Contexto

Os endpoints HTTP que recebem os webhooks pertencem à infraestrutura dos clientes B2B, fora do controle do OMS. Clientes podem ficar temporariamente indisponíveis (inclusive por janelas de manutenção planejada de até 2 horas já observadas historicamente) ou responder de forma excessivamente lenta (`[09:14] Larissa`, `[09:16] Diego`, `[09:42] Sofia`).

É necessário definir uma política previsível de timeout, retentativas automáticas, tratamento de falhas permanentes (Dead Letter Queue) e mecanismo seguro de reprocessamento manual.

## Decisão

Estabelecer uma política fixa de **timeout + 5 tentativas com backoff exponencial + DLQ em tabela separada + replay manual restrito a `ADMIN`**:

1. **Timeout HTTP de 10 segundos:** cada tentativa de envio do worker aguarda no máximo 10 segundos pela resposta do endpoint do cliente; excedido esse limite, a tentativa é considerada falha e agendada para retry (`[09:42] Sofia`, `[09:42] Diego`).
2. **5 tentativas com backoff exponencial:** após uma falha, o worker reenvia seguindo a progressão `1 min → 5 min → 30 min → 2 horas → 12 horas`, cobrindo uma janela total de aproximadamente 15 horas entre a primeira falha e a última tentativa (`[09:15]-[09:17] Diego`, `[09:17] Larissa`).
3. **Tabela DLQ separada (`webhook_dead_letter`):** esgotadas as 5 tentativas sem sucesso, o evento é considerado falha permanente e movido para uma tabela dedicada `webhook_dead_letter`, preservando payload, motivo da falha e timestamp como evidência de diagnóstico e base para reprocessamento (`[09:15] Diego`, `[09:18] Diego`).
4. **Replay manual autenticado como `ADMIN`:** expor endpoint administrativo (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, montado sob o prefixo `/api/v1` de `src/app.ts`) que recoloca o evento na `webhook_outbox` como pendente. A rota reutiliza `authenticate` e `requireRole('ADMIN')` de `src/middlewares/auth.middleware.ts` (mesmo padrão de `src/modules/users/user.routes.ts`) e registra em log quem executou o replay para auditoria (`[09:18]-[09:19] Diego, Larissa`, `[09:35]-[09:36] Diego, Larissa, Sofia`).

## Alternativas Consideradas

### 1. Política agressiva com apenas 3 tentativas
- **Prós:** Libera a outbox mais rapidamente em caso de endpoint quebrado.
- **Contras:** Esgotaria todas as tentativas em cerca de 30 minutos, falhando durante janelas reais de manutenção planejada de 2 horas já praticadas por clientes (`[09:16] Bruno`, `[09:16] Diego`).
- **Motivo do descarte:** Janela curta demais para indisponibilidades legítimas dos clientes.

### 2. Retry indefinido com backoff
- **Prós:** Nunca descarta um evento automaticamente.
- **Contras:** Acumula eventos eternamente pendentes quando um cliente desativa seu endpoint ou sai do ar em definitivo, degradando a outbox (`[09:15] Diego`).
- **Motivo do descarte:** Falta de teto claro para encerrar ciclos de falha permanente.

### 3. Marcar falhas permanentes apenas com status `failed` na própria `webhook_outbox`
- **Prós:** Uma tabela a menos no schema Prisma.
- **Contras:** Polui a tabela operacional de envio ativo, exige filtros adicionais nas consultas do worker e mistura fila ativa com acervo forense/manual de falhas (`[09:17] Larissa`, `[09:18] Diego`).
- **Motivo do descarte:** Separação operacional mais limpa e melhor suporte a debug e replay com a tabela `webhook_dead_letter`.

## Consequências

### Positivas
- **Resiliência realista:** janela de ~15 horas absorve manutenções planejadas e incidentes prolongados dos clientes sem intervenção manual (`[09:16]-[09:17] Diego, Marcos`).
- **Proteção do worker:** timeout rígido de 10 segundos impede que um cliente travado monopolize o ciclo do worker indefinidamente (`[09:42] Diego`).
- **Outbox enxuta e auditável:** falhas permanentes saem do caminho quente da outbox para `webhook_dead_letter`, com trilha de auditoria e controle de acesso `ADMIN` no reprocessamento (`[09:18] Diego`, `[09:36] Sofia`).

### Negativas e Trade-offs
- **Trade-off explícito (resiliência vs. intervenção operacional):** após ~15 horas de indisponibilidade do cliente, a recuperação exige ação manual de um administrador via endpoint de replay — aceitável pois uma queda dessa duração indica incidente grave no cliente (`[09:17] Marcos`).
- **Ausência de alerta proativo por e-mail nesta fase:** falhas recorrentes não disparam e-mail automático ao cliente (explicitamente adiado para fase futura em `[09:37]-[09:38] Larissa`), exigindo monitoramento ativo da DLQ pela equipe de plataforma e consulta do histórico de entregas pelo cliente.

## Referências
- Transcrição: `[09:14]-[09:19] Larissa, Diego, Bruno, Marcos`, `[09:35]-[09:36] Diego, Larissa, Sofia`, `[09:37]-[09:38] Marcos, Larissa`, `[09:42] Sofia, Diego`.
- Código base existente: `src/middlewares/auth.middleware.ts`, `src/modules/users/user.routes.ts`, `src/app.ts`.
- Decisões relacionadas: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md).
