# AUTH & SECURITY — Autenticação e Segurança

> **Objetivo:** Proteger contas, sessões, dados e recursos do sistema.
>
> **Regra crítica:** Nunca guarde senhas em texto puro, publique `.env`, exponha chaves no Front-end ou confie apenas na validação do cliente.

## 1. Cadastro, Login e Recuperação de Senha

- **Cadastro:** `[Campos exigidos, verificação de e-mail, política de senha forte]`
- **Login:** `[Identificador, bloqueio/rate limit contra força bruta]`
- **Recuperação de senha:** `[Fluxo com token temporário e expiração]`

## 2. Autenticação, Autorização e Sessões

- **Mecanismo de autenticação:** `[Sessão com cookie HttpOnly / JWT com refresh token]`
- **Tempo de expiração:** `[Access token / sessão]`
- **Autorização (RBAC / Permissões):** `[Papéis de usuário e regras de acesso por rota/recurso]`

## 3. Armazenamento Seguro de Senhas

- **Algoritmo de hash:** `[ex.: Argon2id ou bcrypt com custo adequado]`
- **Regra:** senhas nunca são registradas em logs ou retornadas em respostas de API.

## 4. Proteção de Rotas e Validação de Entradas

- Toda rota privada valida autenticação e autorização no Back-end.
- Toda entrada do usuário é validada e sanitizada no servidor (ex.: schema validation com Zod/Joi/Pydantic).

## 5. Proteção contra Ataques Comuns

- **XSS e Injeção (SQL/NoSQL):** uso de queries parametrizadas/ORM e escape adequado.
- **CSRF e CORS:** configuração restritiva de origens permitidas e proteção de cookies.
- **Rate Limiting e Headers de Segurança:** `[ex.: Helmet, limites por IP/usuário]`

## 6. HTTPS, Segredos e Privacidade (LGPD)

- Tráfego em produção exclusivamente via **HTTPS**.
- Segredos mantidos apenas em variáveis de ambiente (`.env` fora do Git).
- **LGPD:** coleta mínima de dados, consentimento claro, possibilidade de exclusão/exportação e proteção contra vazamento de PII.
