# ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Sofia (Eng. Segurança), Larissa (Tech Lead), Diego (Eng. Plataforma), Bruno (Eng. Pedidos), Marcos (PM)

## Contexto

O sistema de webhooks enviará eventos contendo dados sensíveis de pedidos (como `order_id`, `order_number`, `customer_id`, transição de status e `total_cents`) para URLs externas fora da infraestrutura do OMS (`[09:19] Sofia`, `[09:43] Diego`).

Os clientes precisam ter garantia criptográfica de **autenticidade** (a requisição veio de fato do OMS) e **integridade** (o payload não foi adulterado em trânsito) (`[09:19] Sofia`). Além disso, já houve incidente anterior de cliente vazando credencial em logs de aplicação, o que torna indispensável tanto o isolamento de segredos quanto um mecanismo seguro de rotação sem downtime (`[09:21]-[09:22] Sofia, Diego`).

## Decisão

Adotar **assinatura HMAC-SHA256 com secret única por endpoint de webhook e suporte a rotação com grace period de 24 horas**:

1. **Assinatura HMAC-SHA256 no header `X-Signature`:** o worker assina o corpo bruto do request JSON utilizando HMAC-SHA256 com a secret do endpoint e envia a assinatura no header `X-Signature` (`[09:20] Sofia`, `[09:22] Sofia`, `[09:44] Diego`).
2. **Headers auxiliares de segurança e identificação:** além de `X-Signature` e `X-Event-Id`, cada requisição inclui `X-Timestamp` (para detecção de *replay attacks* no cliente) e `X-Webhook-Id` (para clientes com múltiplos webhooks identificarem qual cadastro e secret aplicar) (`[09:44]-[09:45] Diego, Sofia`).
3. **Secret única por endpoint gerada pela plataforma:** cada registro de webhook possui sua própria secret exclusiva (armazenada junto à `url`, `customer_id` e flag `active`), gerada pelo OMS e retornada no momento da criação (`[09:21] Sofia, Bruno`, `[09:31] Marcos`).
4. **Rotação via API com grace period de 24 horas:** expor endpoint dedicado para o cliente solicitar nova secret; ao rotacionar, a secret anterior permanece válida em paralelo por 24 horas para permitir migração sem quebra nos sistemas do cliente, expirando automaticamente após esse prazo (`[09:21]-[09:22] Sofia`).
5. **Proteção contra vazamento em logs:** estender o `redactPaths` do logger Pino em `src/shared/logger/index.ts` (que atualmente mascara `authorization`, `cookie`, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken`) para redigir também campos de secret de webhooks (`*.secret`, `*.previousSecret`), além de exigir revisão de segurança obrigatória de pelo menos 2 dias úteis pela Sofia antes do deploy (`[09:22] Diego`, `[09:46] Sofia`).
6. **Validação complementar (não arquitetural):** exigir HTTPS (TLS obrigatório) nas URLs cadastradas via schema Zod (`[09:23] Sofia`).

## Alternativas Consideradas

### 1. Secret global única da plataforma compartilhada entre todos os clientes
- **Prós:** Gestão de chaves trivial (apenas uma variável de ambiente no OMS) e zero necessidade de armazenamento por endpoint.
- **Contras:** O vazamento de uma única chave (cenário já ocorrido em log de cliente) comprometeria simultaneamente a autenticidade de todos os clientes B2B da plataforma e forçaria rotação coordenada global (`[09:21] Sofia`, `[09:22] Diego`).
- **Motivo do descarte:** Raio de impacto inaceitável sob a perspectiva de segurança.

### 2. Rotação imediata da secret sem grace period
- **Prós:** Modelo de dados mais simples (apenas um campo de secret ativa).
- **Contras:** Qualquer rotação invalidaria instantaneamente entregas em voo (ou durante a janela de atualização da variável de ambiente no cliente), causando falhas em massa e retrabalho operacional (`[09:21] Sofia`).
- **Motivo do descarte:** Impossibilita rotação sem indisponibilidade (*zero-downtime rotation*).

## Consequências

### Positivas
- **Padrão consolidado de mercado:** HMAC-SHA256 é amplamente suportado por bibliotecas nativas de qualquer stack cliente (e pelo módulo nativo `node:crypto` no Node.js >= 20) (`[09:20] Sofia`).
- **Isolamento de comprometimento:** um vazamento em um cliente afeta exclusivamente aquele endpoint específico (`[09:21] Sofia`).
- **Rotação segura sem downtime:** janela de 24 horas dá margem confortável para o time do cliente atualizar suas credenciais com segurança (`[09:21]-[09:22] Sofia`).
- **Defesa em profundidade:** combinação de TLS obrigatório, HMAC-SHA256, `X-Timestamp` e `X-Webhook-Id` cobre integridade, autenticidade, confidencialidade em trânsito e proteção contra replay (`[09:23] Sofia`, `[09:44]-[09:45] Diego, Sofia`).

### Negativas e Trade-offs
- **Trade-off explícito (segurança/disponibilidade vs. complexidade de assinatura na transição):** durante o grace period de 24 horas, o modelo de dados precisa manter a secret atual, a secret anterior e a data de expiração, e o contrato de envio/verificação precisa especificar claramente como o consumidor valida assinaturas na janela de transição (detalhado no FDD).
- **Gate adicional no cronograma:** exige reserva obrigatória de pelo menos 2 dias úteis de revisão de segurança pela Sofia focada em geração de secret e implementação do HMAC antes do deploy em produção (`[09:46] Sofia`).

## Referências
- Transcrição: `[09:19]-[09:23] Sofia, Bruno, Diego`, `[09:31] Marcos`, `[09:44]-[09:46] Diego, Sofia`.
- Código base existente: `src/shared/logger/index.ts`, `src/middlewares/validate.middleware.ts`.
- Decisões relacionadas: [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-padroes-arquiteturais-do-projeto.md).
