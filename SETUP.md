# SETUP.md — Configuração do Ambiente de Desenvolvimento

Este guia orienta como preparar o ambiente local para executar e testar o projeto com segurança.

> Para visão geral do projeto, consulte [`README.md`](./README.md). Para regras técnicas e de segurança, consulte [`RULES.md`](./RULES.md).

## 1. Sistemas Operacionais Suportados

- Windows 10 / 11
- macOS
- Linux

## 2. Pré-requisitos e Versões Recomendadas

Atualize com as versões reais definidas em `docs/architecture/ARCHITECTURE.md`:

- **Git:** instalado e configurado
- **Editor / IDE:** VS Code, Antigravity, Cursor ou equivalente
- **Runtime:** `[ex.: Node.js v20 LTS ou superior]`
- **Gerenciador de pacotes:** `[ex.: npm / pnpm / yarn]`
- **Banco de dados:** `[ex.: PostgreSQL 16 / SQLite / Docker]`

Verificação rápida no terminal:

```bash
git --version
node --version
npm --version
```

## 3. Instalação das Dependências

1. Clone o repositório do GitHub e acesse a pasta do projeto:
   ```bash
   git clone <URL-DO-SEU-REPOSITORIO>
   cd projeto-ia
   ```
2. Instale as dependências (confira o gerenciador e os scripts reais no `package.json`):
   ```bash
   npm install
   ```

## 4. Variáveis de Ambiente (`.env`)

1. Crie um arquivo `.env` local a partir do `.env.example`:
   ```bash
   cp .env.example .env
   ```
   *(No Windows PowerShell: `Copy-Item .env.example .env`)*
2. Preencha as variáveis necessárias no `.env`:

| Variável | Finalidade | Obrigatória | Observação |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | Conexão com o banco de dados | Sim | Não usar credenciais de produção localmente |
| `AUTH_SECRET` | Chave secreta de autenticação | Sim | Gerar chave forte aleatória |
| `PORT` | Porta da aplicação | Não | Definir conforme o projeto |

> **Regra crítica de segurança:** nunca publique o arquivo `.env`, nunca exponha chaves no Front-end e mantenha apenas o `.env.example` versionado sem valores secretos.

## 5. Configuração do Banco de Dados

Documente aqui os comandos reais de criação e migração do banco conforme `docs/architecture/DATABASE.md`:

```bash
# Exemplo: substituir pelos comandos reais da ORM/banco do projeto
# npx prisma migrate dev
# npx prisma generate
```

## 6. Comandos de Desenvolvimento, Build e Testes

Confirme os comandos reais no `package.json` antes de executar:

```bash
# Ambiente de desenvolvimento
npm run dev

# Lint / verificação de código
npm run lint

# Testes automatizados (ver docs/quality/TESTING-QA.md)
npm test

# Build de produção
npm run build
```

## 7. Erros Frequentes e Soluções

- **Erro de conexão com o banco:** confirme se o serviço do banco está rodando e se `DATABASE_URL` no `.env` está correta.
- **Variável de ambiente ausente:** compare seu `.env` com o `.env.example` e reinicie o servidor.
- **Porta em uso (`EADDRINUSE`):** encerre o processo que ocupa a porta ou ajuste `PORT` no `.env`.
- **Erro de dependências:** confira a versão do runtime e execute novamente a instalação limpa dos pacotes.

---

*Material baseado no método **IA NO CURSO — LEO GOMES DEVELOPER**.*
