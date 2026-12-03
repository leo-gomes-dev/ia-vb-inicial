# RULES.md — Regras Obrigatórias e Permanentes do Projeto

Este documento é a **fonte central de regras inegociáveis** do projeto. Todo código gerado ou editado — por humanos ou por ferramentas de IA — deve respeitar integralmente estas diretrizes.

> Para o fluxo operacional e a ordem de leitura da IA, consulte [`AGENTS.md`](./AGENTS.md) e [`docs/ai/AGENTS.md`](./docs/ai/AGENTS.md).

## 1. Escopo e Requisitos

- Siga fielmente os requisitos e critérios de aceitação definidos em `docs/product/PRD.md`.
- Não invente funcionalidades, telas, rotas ou endpoints não solicitados.
- Não apague, desative ou substitua funcionalidades existentes sem autorização explícita.
- Não modifique arquivos fora do escopo da tarefa sem justificativa técnica clara.

## 2. Arquitetura e Organização

- Respeite a stack tecnológica, a divisão de pastas e os padrões definidos em `docs/architecture/ARCHITECTURE.md`.
- Não altere decisões arquiteturais sem aprovação prévia.
- Siga os padrões de nomenclatura, tipagem e organização já adotados no repositório.
- Analise os arquivos antes de editá-los e reutilize componentes, hooks, serviços, helpers e validações existentes.
- Evite duplicação de código; priorize código limpo, modular e fácil de manter.
- Mantenha a interface fiel à identidade visual, paleta, tipografia e estados (carregamento, erro, vazio e sucesso) definidos em `docs/design/DESIGN.md`.

## 3. Banco de Dados e APIs

- Nunca altere tabelas, colunas, índices ou relacionamentos sem analisar o impacto e planejar a migração correspondente conforme `docs/architecture/DATABASE.md`.
- Mantenha contratos de requisição, resposta, códigos HTTP e tratamento de erros alinhados a `docs/api/API.md`.
- Toda entrada de dados recebida pela API deve ser validada e sanitizada no Back-end; nunca confie apenas na validação do cliente (Front-end).

## 4. Segurança e Privacidade

- Nunca armazene senhas em texto puro; utilize hash seguro conforme `docs/security/AUTH-SECURITY.md`.
- Nunca exponha senhas, tokens, chaves de API, segredos ou dados sensíveis no código-fonte, logs, commits ou Front-end.
- Nunca versione ou publique arquivos `.env`; mantenha apenas `.env.example` com variáveis de exemplo sem valores reais.
- Proteja rotas autenticadas e valide permissões de acesso (autorização) no servidor.
- Respeite princípios de privacidade, minimização e proteção de dados pessoais (LGPD).

## 5. Dependências e Manutenção

- Não instale novas bibliotecas ou pacotes sem justificar a necessidade técnica e verificar compatibilidade com a stack atual.
- Não sobrescreva alterações locais não relacionadas feitas pelo desenvolvedor.
- Trate erros e falhas de integração externa de forma explícita e segura (sem silenciar exceções).

## 6. Testes e Qualidade

- Crie ou atualize testes unitários, de integração ou end-to-end conforme a estratégia definida em `docs/quality/TESTING-QA.md`.
- Não considere uma tarefa concluída se os testes, lint ou build estiverem quebrando sem justificativa documentada.
- Valide possíveis regressões nos fluxos existentes após qualquer alteração.

## 7. Atualização da Documentação

- Sempre atualize os documentos afetados em `docs/` quando a implementação alterar requisitos, telas, arquitetura, banco de dados, endpoints, segurança ou procedimentos:
  - Banco de dados → `docs/architecture/DATABASE.md`
  - Endpoints e payloads → `docs/api/API.md`
  - Arquitetura e stack → `docs/architecture/ARCHITECTURE.md`
  - Identidade visual e componentes → `docs/design/DESIGN.md`
  - Segurança e permissões → `docs/security/AUTH-SECURITY.md` e `RULES.md`
  - Bugs recorrentes e soluções → `docs/development/DEBUGGING.md`
- **Não crie uma segunda versão do mesmo documento** (ex.: `API_v2.md` ou `PRD-novo.md`); atualize sempre o arquivo oficial no caminho correto.
- Não altere documentos sem relação com a implementação realizada.

---

*Material baseado no método **IA NO CURSO — LEO GOMES DEVELOPER**.*
