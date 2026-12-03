# DEBUGGING — Depuração e Correção de Erros

> **Objetivo:** Padronizar a investigação e a correção de problemas sem gerar regressões.
>
> **Fluxo padrão:** `identificar → reproduzir → coletar logs → analisar causa → planejar correção → corrigir → testar → documentar`

## 1. Como Investigar um Erro

1. **Identificar:** descrever exatamente o comportamento esperado vs. o comportamento observado.
2. **Reproduzir:** anotar o passo a passo exato para repetir o erro de forma consistente.
3. **Coletar logs:** capturar mensagens do terminal, console do navegador, Network/HTTP status e logs de banco.
4. **Localizar origem:** mapear arquivos, rotas, funções ou queries envolvidos.

## 2. Como Pedir Análise à IA com Contexto

Ao solicitar ajuda da IA para corrigir um bug, informe:

- O que você tentou fazer e o que esperava que acontecesse.
- Os passos de reprodução.
- O log completo do erro no terminal/navegador.
- Peça que a IA identifique a causa raiz e apresente um plano antes de alterar o código.

## 3. Validação e Prevenção de Regressões

- [ ] Confirmar que o erro não ocorre mais no cenário reproduzido.
- [ ] Adicionar teste automatizado cobrindo o caso corrigido (sempre que aplicável).
- [ ] Verificar se os demais fluxos relacionados continuam funcionando.

## 4. Registro de Causa e Solução (Histórico)

| Data | Área (Front / Back / Banco / Integração) | Sintoma | Causa Raiz | Solução Aplicada |
| :--- | :--- | :--- | :--- | :--- |
| `DD/MM/AAAA` | `[Área]` | `[Descrição]` | `[Causa]` | `[Correção]` |
