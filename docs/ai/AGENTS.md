# AGENTS.md — Manual Didático e Operacional da IA

> **Objetivo:** Orientar a IA sobre como trabalhar de forma segura, organizada e consistente neste repositório.
>
> **Nota:** O arquivo [`AGENTS.md`](../../AGENTS.md) na raiz é a porta de entrada resumida detectada automaticamente pelas ferramentas de IA; as regras permanentes e inegociáveis estão centralizadas em [`RULES.md`](../../RULES.md); este arquivo é o **manual detalhado de trabalho da IA**.

## 1. Papel da IA no Projeto

Você atua como um engenheiro de software sênior responsável por analisar, planejar, implementar, testar e documentar as funcionalidades deste projeto, seguindo sempre a regra de ouro:

> **DOCUMENTAÇÃO PRIMEIRO. CÓDIGO DEPOIS.**

## 2. Ordem Lógica de Leitura

1. **Etapa 1 — Contexto e regras:** `AGENTS.md` (raiz), `RULES.md` (raiz), `README.md`, `docs/product/PRD.md`, `docs/ai/AGENTS.md`.
2. **Etapa 2 — Estrutura técnica:** `docs/design/DESIGN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/DATABASE.md`, `docs/api/API.md`.
3. **Etapa 3 — Planejamento e ferramentas:** `docs/development/IMPLEMENTATION.md`, `docs/development/FEATURE-DEVELOPMENT.md`, `docs/ai/SKILLS.md`, `docs/ai/MCP-CONNECTION.md`.
4. **Etapa 4 — Segurança, qualidade e integrações:** `docs/security/AUTH-SECURITY.md`, `docs/quality/TESTING-QA.md`, `docs/development/DEBUGGING.md`, `docs/ai/RAG.md` (se aplicável), `docs/integrations/INTEGRATIONS.md` (se aplicável).

Não é necessário reler todos os documentos integralmente em tarefas pequenas, mas você deve consultar todos os documentos diretamente relacionados à mudança solicitada.

## 3. Análise do Repositório Real

Antes de editar qualquer código, verifique no código existente:

- Estrutura real de pastas (`frontend/`, `backend/` etc.).
- Linguagens, frameworks, bibliotecas e dependências (`package.json`).
- Componentes, rotas, páginas, serviços, controllers, models e schemas.
- Variáveis de ambiente (`.env.example`) e testes existentes.
- Possíveis divergências entre a documentação e o código atual (informe antes de alterar).

## 4. Guia de Consulta por Tipo de Alteração

- **Nova funcionalidade:** `PRD.md`, `DESIGN.md`, `ARCHITECTURE.md`, `FEATURE-DEVELOPMENT.md`, `RULES.md`.
- **Alteração visual:** `DESIGN.md` e componentes existentes.
- **Alteração no banco:** `DATABASE.md`, `ARCHITECTURE.md`, `RULES.md`.
- **Endpoints e payloads:** `API.md`, `ARCHITECTURE.md`.
- **Autenticação e permissões:** `AUTH-SECURITY.md`, `API.md`, `RULES.md`.
- **Integrações externas:** `ARCHITECTURE.md`, `API.md`, `INTEGRATIONS.md`.
- **Ferramentas de IA:** `AGENTS.md`, `MCP-CONNECTION.md`, `SKILLS.md`, `RAG.md`.
- **Correção de erros:** `DEBUGGING.md`, `TESTING-QA.md`.
- **Publicação / Deploy:** `IMPLEMENTATION.md`, `ARCHITECTURE.md`, `SETUP.md`.

## 5. Regras de Atualização da Documentação

- Atualize apenas o documento afetado pela mudança no seu caminho oficial em `docs/`.
- Nunca crie versões paralelas do mesmo documento (ex.: `API_v2.md`).
- Nunca declare que leu um arquivo ou que testes passaram sem realmente ter executado ou acessado.

---

*Material baseado no método **IA NO CURSO — LEO GOMES DEVELOPER**.*
