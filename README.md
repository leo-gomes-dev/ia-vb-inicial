# Projeto Base — IA NO CURSO (LEO GOMES DEVELOPER)

> **Regra de ouro:** Documentação primeiro. Código depois.
>
> *Repositório base para o primeiro projeto dos alunos utilizando o método **Vibe Coding** organizado com IA.*

## 1. Visão Geral

Preencha os dados iniciais do seu projeto antes de começar a programar:

- **Nome do projeto:** `[Nome do seu projeto]`
- **Problema que resolve:** `[Descreva o problema principal]`
- **Público-alvo:** `[Quem vai utilizar o sistema]`
- **Funcionalidade principal:** `[Resumo da funcionalidade central]`
- **Tecnologias escolhidas:** `[Ex.: Next.js, Node.js, TypeScript, PostgreSQL, Prisma]`
- **Responsável / equipe:** `[Seu nome ou equipe]`
- **Data e versão da documentação:** `[DD/MM/AAAA — v1.0]`

## 2. Como Começar com este Repositório (Método de Inicialização)

1. **Preparar o projeto:** preencha os documentos em `docs/` (começando por `docs/product/PRD.md`, `docs/design/DESIGN.md`, `docs/architecture/ARCHITECTURE.md` e `docs/architecture/DATABASE.md`).
2. **Instruções permanentes:** mantenha [`AGENTS.md`](./AGENTS.md) e [`RULES.md`](./RULES.md) na raiz (as ferramentas de IA detectam automaticamente).
3. **Abrir na ferramenta de IA:** abra esta pasta na sua IDE ou agente de IA.
4. **Enviar o primeiro prompt curto** para preparar o contexto (sem alterar código):

```text
Vamos iniciar o desenvolvimento deste projeto.

Antes de qualquer implementação, analise o repositório e siga as instruções do AGENTS.md na raiz.

Consulte também o RULES.md e a documentação organizada na pasta docs/.

Quero que você compreenda a arquitetura, os requisitos, a identidade visual e os padrões técnicos existentes.

Primeiro, faça um diagnóstico do projeto, informe quais documentos conseguiu ler e apresente um plano inicial de trabalho.

Não altere nenhum código nesta primeira etapa.
```

5. **Desenvolver com prompts objetivos:** após o diagnóstico inicial, peça funcionalidades e correções de forma direta, sem precisar colar todos os documentos novamente.
6. **Manter a documentação atualizada:** a cada mudança relevante, atualize os arquivos correspondentes em `docs/`.

## 3. Funcionalidades Principais

- `[Funcionalidade 1]`
- `[Funcionalidade 2]`
- `[Funcionalidade 3]`

> Detalhes completos, regras de negócio e critérios de aceitação em [`docs/product/PRD.md`](./docs/product/PRD.md).

## 4. Stack e Tecnologias

Atualize esta seção conforme a stack real definida em [`docs/architecture/ARCHITECTURE.md`](./docs/architecture/ARCHITECTURE.md):

- **Front-end:** `[A definir]`
- **Back-end:** `[A definir]`
- **Banco de dados:** `[A definir]`
- **Autenticação e segurança:** `[A definir]`
- **Testes:** `[A definir]`

## 5. Pré-requisitos, Instalação e Execução

Consulte o guia completo de ambiente em [`SETUP.md`](./SETUP.md).

Resumo inicial (ajuste conforme os scripts reais do [`package.json`](./package.json)):

```bash
# Copiar variáveis de ambiente de exemplo (nunca versione o .env)
cp .env.example .env

# Instalar dependências quando o projeto for inicializado
npm install

# Rodar em desenvolvimento
npm run dev
```

## 6. Estrutura do Repositório

```text
projeto-ia/
├── docs/
│   ├── product/
│   │   └── PRD.md
│   ├── design/
│   │   └── DESIGN.md
│   ├── architecture/
│   │   ├── ARCHITECTURE.md
│   │   └── DATABASE.md
│   ├── api/
│   │   └── API.md
│   ├── ai/
│   │   ├── AGENTS.md
│   │   ├── RAG.md
│   │   ├── MCP-CONNECTION.md
│   │   └── SKILLS.md
│   ├── security/
│   │   └── AUTH-SECURITY.md
│   ├── development/
│   │   ├── IMPLEMENTATION.md
│   │   ├── FEATURE-DEVELOPMENT.md
│   │   └── DEBUGGING.md
│   ├── quality/
│   │   └── TESTING-QA.md
│   └── integrations/                  # opcional: quando houver integrações externas
│       └── INTEGRATIONS.md
├── frontend/
├── backend/
├── AGENTS.md
├── RULES.md
├── README.md
├── SETUP.md
└── package.json
```

> **Observação:** `frontend/`, `backend/` e `package.json` são ilustrativos e devem ser adaptados à estrutura real escolhida para o projeto.

## 7. Demonstração e Contribuição

- **Capturas de tela / Demo:** `[Adicionar quando disponível]`
- **Fluxo de contribuição:** consulte [`docs/development/FEATURE-DEVELOPMENT.md`](./docs/development/FEATURE-DEVELOPMENT.md)
- **Licença:** `[MIT / Uso educacional]`
