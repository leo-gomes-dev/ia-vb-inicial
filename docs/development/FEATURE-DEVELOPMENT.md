# FEATURE DEVELOPMENT — Desenvolvimento de Funcionalidades

> **Objetivo:** Padronizar o processo de planejamento, criação, revisão e entrega de cada nova funcionalidade.
>
> **Fluxo padrão:** `planejar → analisar impacto → implementar → testar → documentar → revisar → integrar`

## 1. Antes de Programar (Planejamento e Impacto)

1. Definir o objetivo da funcionalidade e seus critérios de aceitação (`docs/product/PRD.md`).
2. Consultar os documentos relacionados:
   - Visual e estados: `docs/design/DESIGN.md`
   - Arquitetura: `docs/architecture/ARCHITECTURE.md`
   - Banco de dados: `docs/architecture/DATABASE.md`
   - API: `docs/api/API.md`
   - Segurança: `docs/security/AUTH-SECURITY.md`
   - Regras permanentes: `RULES.md`
3. Analisar os arquivos de código existentes e mapear impactos (Front-end, Back-end, API, banco de dados).
4. Criar uma branch seguindo o padrão do projeto (ex.: `feat/nome-da-funcionalidade`).

## 2. Durante a Implementação

- Reutilizar componentes, serviços e validações existentes.
- Implementar interface (incluindo estados de carregamento, erro, vazio e sucesso), lógica de negócio e endpoints necessários.
- Validar dados de entrada e permissões de acesso no servidor.

## 3. Testes, Documentação e Revisão

- [ ] Criar ou atualizar testes automatizados conforme `docs/quality/TESTING-QA.md`.
- [ ] Executar testes, lint e build verificando possíveis regressões.
- [ ] Atualizar os documentos em `docs/` afetados pela funcionalidade.
- [ ] Revisar o código e integrar (Pull Request / merge) após aprovação.
