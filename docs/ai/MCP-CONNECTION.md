# MCP CONNECTION — Conexões MCP

> **Objetivo:** Registrar como ferramentas compatíveis com MCP (*Model Context Protocol*) podem ser disponibilizadas à IA com segurança.

## 1. Uso de MCP no Projeto

- `[Descreva por que e como servidores MCP são utilizados no fluxo de desenvolvimento]`

## 2. Servidores MCP Utilizados

*Exemplos possíveis: GitHub, Figma, documentação técnica ou acesso controlado a dados. Conceda apenas as permissões necessárias.*

| Servidor MCP | Finalidade | Versão / Origem | Escopo de Permissão |
| :--- | :--- | :--- | :--- |
| `[ex.: GitHub]` | `[Issues, PRs e consulta de código]` | `[versão]` | `[Somente leitura / Escrita controlada]` |
| `[ex.: Figma]` | `[Leitura de tokens e componentes]` | `[versão]` | `[Somente leitura]` |

## 3. Ferramentas e Recursos Disponibilizados

- `[Listar as tools/resources expostos pelos servidores configurados]`

## 4. Configuração, Autenticação e Segurança

- **Onde configurar:** `[Arquivo de configuração local da IDE/CLI — nunca comitar tokens]`
- **Armazenamento de credenciais:** `[Variáveis de ambiente locais / cofre de segredos]`
- **Regra crítica:** nunca versionar chaves, tokens pessoais (PAT) ou arquivos de configuração com segredos.

## 5. Limitações, Riscos e Procedimento de Desconexão

- **Limitações conhecidas:** `[Rate limits, escopos restritos, ambiente local]`
- **Riscos e mitigação:** `[Princípio do menor privilégio, revisão antes de ações destrutivas]`
- **Como desconectar/revogar:** `[Passos para desativar o servidor MCP ou revogar o token]`
