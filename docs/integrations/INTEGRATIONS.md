# INTEGRATIONS — Integrações Externas

> **Objetivo:** Documentar serviços de terceiros consumidos pela aplicação (documento opcional — preencha quando o projeto utilizar integrações externas).
>
> *Exemplos comuns: OpenAI (IA), Stripe (pagamentos), Google (serviços), WhatsApp (comunicação) e Resend (e-mails).*

## 1. Serviços Integrados

| Serviço | Finalidade | Documentação Oficial | Método de Autenticação |
| :--- | :--- | :--- | :--- |
| `[ex.: Resend]` | `[Envio de e-mails transacionais]` | `[URL da doc]` | `[API Key via Header]` |

## 2. Detalhamento por Serviço

### `[Nome do Serviço]`
- **Endpoints utilizados:** `[Listar endpoints/SDKs]`
- **Variáveis de ambiente necessárias:** `[ex.: RESEND_API_KEY — apenas no servidor]`
- **Limites de uso, custos e quotas:** `[Rate limit, plano atual, alertas de consumo]`
- **Tratamento de falhas e timeouts:** `[Timeout máximo, retries com backoff, mensagens amigáveis ao usuário]`
- **Plano de contingência e monitoramento:** `[O que acontece se o serviço ficar indisponível e como monitorar erros]`

> **Regra de segurança:** chaves de API de serviços pagos ou sensíveis nunca devem ser expostas no código do Front-end.
