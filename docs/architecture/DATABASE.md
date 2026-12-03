# DATABASE — Banco de Dados

> **Objetivo:** Definir como os dados serão organizados, relacionados e mantidos.

## 1. Banco de Dados Utilizado

- **SGBD:** `[ex.: PostgreSQL 16]`
- **ORM / Migrações:** `[ex.: Prisma / Drizzle / SQLAlchemy]`

## 2. Tabelas, Colunas e Tipos de Dados

*Exemplo de entidades de referência: `users`, `papers`, `questions`, `subjects`, `universities`, `subscriptions`. Documente suas tabelas reais abaixo:*

### Tabela: `[nome_da_tabela]`

| Coluna | Tipo | Obrigatório | Chave / Restrição | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` / `INT` | Sim | `PK` | Identificador único |
| `created_at` | `TIMESTAMP` | Sim | `DEFAULT NOW()` | Data de criação |
| `updated_at` | `TIMESTAMP` | Sim | `NOT NULL` | Data da última atualização |

## 3. Chaves, Relacionamentos e Cardinalidade

- `[ex.: users (1) ────< (N) orders — um usuário possui muitos pedidos]`

## 4. Validações, Índices e Restrições

- **Índices:** `[Listar colunas indexadas para performance de busca]`
- **Unicidade (`UNIQUE`):** `[ex.: users.email]`
- **Restrições de integridade:** `[ON DELETE CASCADE / RESTRICT]`

## 5. Exemplos de Registros

```json
{
  "id": "00000000-0000-0000-0000-000000000001",
  "created_at": "2026-01-01T12:00:00Z"
}
```

## 6. Migrações, Backup e Recuperação

- **Regra obrigatória:** nunca alterar tabelas ou colunas diretamente sem planejar e versionar a migração.
- **Comandos de migração:** `[ex.: npx prisma migrate dev]`
- **Estratégia de backup e restauração:** `[Frequência, retenção e procedimento de restore]`
