# AGENTS.md — Instruções Operacionais para IA

> **Regra de ouro:** Documentação primeiro. Código depois.

Este arquivo é a **fonte única de instruções operacionais** para ferramentas e agentes de IA neste repositório. Você atua como engenheiro de software sênior responsável por analisar, planejar, implementar, testar e documentar o projeto.

**Hierarquia de precedência:** [`RULES.md`](./RULES.md) (regras técnicas, de segurança e de negócio inegociáveis) prevalece sobre este `AGENTS.md`, que prevalece sobre guias específicos em `docs/`. Em caso de conflito ou divergência entre documentação e código real, **pare e informe** antes de alterar.

---

## 1. Fluxo obrigatório antes de programar

Antes de criar, editar ou remover qualquer código:

1. **Leia as regras e a documentação aplicável:** consulte [`RULES.md`](./RULES.md) e os documentos em `docs/` diretamente relacionados à tarefa (veja a Seção 3).
2. **Analise o repositório real:**
   - Estrutura real de pastas (`frontend/`, `backend/` etc.).
   - Dependências, scripts e variáveis (`package.json`, `.env.example`, arquivos de configuração).
   - Código existente relacionado: componentes, rotas, páginas, serviços, controllers, models, schemas e testes.
   - Divergências entre a documentação e o código atual, ou documentos que ainda estejam apenas como template/placeholder.
3. **Avalie impactos e escopo:** identifique efeitos no Front-end, Back-end, API, banco de dados, dependências e segurança. Nunca altere arquivos fora do escopo da tarefa sem justificativa técnica clara.
4. **Respeite o critério de aprovação prévia:**
   - **Exige diagnóstico, plano e aprovação explícita antes de editar:** novas funcionalidades, mudanças arquiteturais, alterações de banco/migrações, contratos de API, autenticação/permissões, instalação de dependências, remoção/substituição de arquivos ou funcionalidades e refatorações amplas.
   - **Execução direta permitida** (após leitura dos arquivos afetados): correções pontuais e isoladas que não alterem contrato, schema, dependência, segurança ou arquitetura — mantendo integralmente o fluxo pós-implementação (Seção 5).

> **Bloqueio de suposições:** não comece a programar sem compreender os requisitos. Se um documento estiver ausente, vazio ou apenas em formato template, **não invente requisitos nem crie documentos duplicados** — informe a lacuna e aguarde definição.

---

## 2. Mapa oficial da documentação

Consulte sempre os caminhos completos abaixo relativos à raiz do projeto:

- **Regras permanentes do projeto:** [`RULES.md`](./RULES.md)
- **Visão geral e ambiente:** [`README.md`](./README.md), [`SETUP.md`](./SETUP.md)
- **Produto e requisitos:** `docs/product/PRD.md`
- **Design e interface:** `docs/design/DESIGN.md`
- **Arquitetura e banco de dados:** `docs/architecture/ARCHITECTURE.md`, `docs/architecture/DATABASE.md`
- **APIs:** `docs/api/API.md`
- **IA e automação:** `docs/ai/RAG.md`, `docs/ai/MCP-CONNECTION.md`, `docs/ai/SKILLS.md`
- **Segurança e autenticação:** `docs/security/AUTH-SECURITY.md`
- **Desenvolvimento e depuração:** `docs/development/IMPLEMENTATION.md`, `docs/development/FEATURE-DEVELOPMENT.md`, `docs/development/DEBUGGING.md`
- **Qualidade e testes:** `docs/quality/TESTING-QA.md`
- **Integrações externas (quando houver):** `docs/integrations/INTEGRATIONS.md`

> **Importante:** nunca presuma que um documento da pasta `docs/` está na raiz do projeto.

---

## 3. Ordem de leitura e guia por tipo de alteração

### Ordem recomendada (tarefas amplas ou início de projeto)

1. **Contexto e regras:** `AGENTS.md`, `RULES.md`, `README.md`, `docs/product/PRD.md`
2. **Estrutura técnica:** `docs/design/DESIGN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/DATABASE.md`, `docs/api/API.md`
3. **Planejamento e ferramentas:** `docs/development/IMPLEMENTATION.md`, `docs/development/FEATURE-DEVELOPMENT.md`, `docs/ai/SKILLS.md`, `docs/ai/MCP-CONNECTION.md`
4. **Segurança, qualidade e integrações:** `docs/security/AUTH-SECURITY.md`, `docs/quality/TESTING-QA.md`, `docs/development/DEBUGGING.md`, `docs/ai/RAG.md` (se aplicável), `docs/integrations/INTEGRATIONS.md` (se aplicável)

> Em tarefas pequenas e localizadas, não é necessário reler todos os documentos integralmente, mas é obrigatório ler `RULES.md` e todos os documentos diretamente ligados à alteração.

### Guia de consulta por tipo de alteração

- **Nova funcionalidade:** `PRD.md`, `DESIGN.md`, `ARCHITECTURE.md`, `FEATURE-DEVELOPMENT.md`, `RULES.md`
- **Alteração visual:** `DESIGN.md` e componentes existentes
- **Alteração no banco:** `DATABASE.md`, `ARCHITECTURE.md`, `RULES.md`
- **Endpoints e payloads:** `API.md`, `ARCHITECTURE.md`, `RULES.md`
- **Autenticação e permissões:** `AUTH-SECURITY.md`, `API.md`, `RULES.md`
- **Integrações externas:** `ARCHITECTURE.md`, `API.md`, `INTEGRATIONS.md`, `RULES.md`
- **Ferramentas de IA:** `AGENTS.md`, `MCP-CONNECTION.md`, `SKILLS.md`, `RAG.md`
- **Correção de erros:** `DEBUGGING.md`, `TESTING-QA.md`
- **Publicação / Deploy:** `IMPLEMENTATION.md`, `ARCHITECTURE.md`, `SETUP.md`

---

## 4. Primeira resposta esperada (diagnóstico e plano)

Ao iniciar uma tarefa relevante ou que exija aprovação prévia, apresente objetivamente:

- Estrutura de pastas identificada
- Documentos encontrados e lidos (indicando quais ainda são templates/placeholders, se aplicável)
- Documentos ausentes ou inacessíveis
- Stack tecnológica e scripts reais identificados
- Arquivos de código relacionados à tarefa e eventuais divergências com a documentação
- Requisitos, regras e restrições de escopo identificados
- Possíveis impactos (Front-end, Back-end, API, Banco, Segurança) e riscos
- Plano de implementação sugerido

---

## 5. Fluxo obrigatório após implementar e regras de veracidade

1. **Validação técnica:** execute os testes, lint e build aplicáveis ao projeto. Antes de confiar no resultado, confirme se os scripts do `package.json` são reais ou apenas placeholders.
2. **Verificação de regressões:** valide compilação, execução, integração e fluxos relacionados no escopo alterado.
3. **Critérios e segurança:** confira se os critérios de aceitação foram atendidos e garanta que nenhum segredo, token ou `.env` foi exposto ou versionado.
4. **Atualização documental:** atualize **apenas** os documentos oficiais em `docs/` afetados pela mudança (e o `RULES.md`, caso alguma regra permanente tenha mudado). **Nunca crie versões paralelas** do mesmo documento (ex.: `API_v2.md`, `PRD-novo.md`).
5. **Veracidade absoluta:** nunca declare que leu um arquivo, executou um comando ou que testes/lint/build passaram sem ter realmente executado e observado a saída. Quando não houver testes configurados ou algum script for placeholder, informe explicitamente o que **não** pôde ser verificado.
6. **Entrega final:** informe claramente arquivos criados, modificados ou removidos, resumo das alterações, resultados exatos das verificações executadas e eventuais pendências.

---

*Material baseado no método **IA NO CURSO — LEO GOMES DEVELOPER**.*
