# AGENTS.md — Instruções Operacionais para IA

> **Regra de ouro:** Documentação primeiro. Código depois.

Este arquivo orienta ferramentas e agentes de IA sobre como operar neste repositório. Para as regras técnicas obrigatórias, consulte [`RULES.md`](./RULES.md). Para o manual detalhado de trabalho da IA, consulte [`docs/ai/AGENTS.md`](./docs/ai/AGENTS.md).

## 1. Fluxo obrigatório antes de programar

Antes de criar, editar ou remover qualquer código:

1. Leia [`RULES.md`](./RULES.md) e os documentos relevantes na pasta `docs/`.
2. Analise a estrutura real do repositório e os arquivos relacionados à tarefa.
3. Identifique impactos no Front-end, Back-end, API, banco de dados e segurança.
4. Apresente um plano de implementação claro antes de executar mudanças relevantes, destrutivas ou arquiteturais.

Não comece a programar sem compreender os requisitos e as regras do projeto.

## 2. Mapa oficial da documentação

Consulte sempre os caminhos completos abaixo relativos à raiz do projeto:

- **Regras permanentes do projeto:** [`RULES.md`](./RULES.md)
- **Visão geral e ambiente:** [`README.md`](./README.md), [`SETUP.md`](./SETUP.md)
- **Produto e requisitos:** `docs/product/PRD.md`
- **Design e interface:** `docs/design/DESIGN.md`
- **Arquitetura e banco de dados:** `docs/architecture/ARCHITECTURE.md`, `docs/architecture/DATABASE.md`
- **APIs:** `docs/api/API.md`
- **IA e automação:** `docs/ai/AGENTS.md`, `docs/ai/RAG.md`, `docs/ai/MCP-CONNECTION.md`, `docs/ai/SKILLS.md`
- **Segurança e autenticação:** `docs/security/AUTH-SECURITY.md`
- **Desenvolvimento e depuração:** `docs/development/IMPLEMENTATION.md`, `docs/development/FEATURE-DEVELOPMENT.md`, `docs/development/DEBUGGING.md`
- **Qualidade e testes:** `docs/quality/TESTING-QA.md`
- **Integrações externas (quando houver):** `docs/integrations/INTEGRATIONS.md`

> **Importante:** Não presuma que um documento da pasta `docs/` está na raiz do projeto. Se algum documento não existir, estiver vazio ou inacessível, informe isso claramente — nunca invente conteúdo nem crie documentos duplicados automaticamente.

## 3. Ordem recomendada de leitura

1. **Contexto e regras:** `AGENTS.md`, `RULES.md`, `README.md`, `docs/product/PRD.md`, `docs/ai/AGENTS.md`
2. **Estrutura técnica:** `docs/design/DESIGN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/DATABASE.md`, `docs/api/API.md`
3. **Planejamento e ferramentas:** `docs/development/IMPLEMENTATION.md`, `docs/development/FEATURE-DEVELOPMENT.md`, `docs/ai/SKILLS.md`, `docs/ai/MCP-CONNECTION.md`
4. **Segurança, qualidade e integrações:** `docs/security/AUTH-SECURITY.md`, `docs/quality/TESTING-QA.md`, `docs/development/DEBUGGING.md`, `docs/ai/RAG.md`, `docs/integrations/INTEGRATIONS.md`

## 4. Primeira resposta esperada antes de implementar

Ao iniciar uma tarefa relevante, apresente:

- Estrutura de pastas identificada
- Documentos encontrados e lidos (nunca declare que leu sem ter acessado o conteúdo)
- Documentos ausentes ou inacessíveis
- Stack tecnológica identificada
- Arquivos de código relacionados à tarefa
- Requisitos e regras identificados
- Possíveis impactos (Front-end, Back-end, API, Banco) e riscos
- Plano de implementação sugerido

## 5. Fluxo obrigatório após implementar

1. Execute os testes, lint e build aplicáveis ao projeto (quando disponíveis e permitidos).
2. Verifique erros de compilação, execução, integração e possíveis regressões.
3. Confira se os critérios de aceitação foram atendidos.
4. Atualize os documentos da pasta `docs/` afetados pela mudança (e o `RULES.md`, caso alguma regra permanente tenha mudado).
5. Informe claramente: arquivos criados, arquivos modificados, resumo das alterações, resultados dos testes e eventuais pendências.

---

*Material baseado no método **IA NO CURSO — LEO GOMES DEVELOPER**.*
