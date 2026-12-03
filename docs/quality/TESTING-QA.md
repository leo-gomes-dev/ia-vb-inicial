# TESTING & QA — Testes e Qualidade

> **Objetivo:** Definir como verificar se o sistema atende aos requisitos e não quebrou recursos existentes.

## 1. Estratégia e Ferramentas de Teste

- **Testes unitários:** `[ex.: Vitest / Jest — validar regras de negócio e utilitários]`
- **Testes de integração:** `[ex.: Supertest / testes de API e banco de teste]`
- **Testes end-to-end (E2E):** `[ex.: Playwright / Cypress — fluxos críticos de ponta a ponta]`
- **Lint e checagem de tipos:** `[ex.: ESLint, TypeScript tsc --noEmit]`

## 2. Comandos Reais para Executar Testes

*(Atualize com os scripts reais definidos no `package.json`)*

```bash
# Testes unitários / integração
npm test

# Verificação de lint / tipos
npm run lint

# Testes E2E (quando configurados)
# npx playwright test
```

## 3. Cobertura de Qualidade Esperada

- **Interface e responsividade:** validar em mobile, tablet e desktop, além de estados de carregamento, erro, vazio e sucesso.
- **Autenticação, autorização e segurança:** garantir bloqueio de acessos não autenticados (`401`) e sem permissão (`403`), além de validação de payloads inválidos (`400`).

## 4. Checklist de Aprovação e Release

- [ ] Fluxos principais do `PRD.md` validados
- [ ] Validações de entrada (Front-end e Back-end) funcionando
- [ ] Endpoints e contratos da `API.md` conferidos
- [ ] Migrações e persistência no banco verificadas
- [ ] Permissões e proteção de rotas testadas
- [ ] Responsividade e tratamento de erros verificados
- [ ] Testes automatizados e build passando sem erros
- [ ] Deploy e variáveis de ambiente de produção validados
