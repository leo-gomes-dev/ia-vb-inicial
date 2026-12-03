# API — Documentação de APIs

> **Objetivo:** Especificar como os sistemas e as camadas da aplicação trocam informações.

## 1. URL Base e Versão da API

- **Desenvolvimento:** `http://localhost:[PORTA]/api/v1`
- **Produção:** `https://[SEU-DOMINIO]/api/v1`
- **Versão atual:** `v1`

## 2. Autenticação Exigida

- **Tipo:** `[Bearer JWT / Cookie de sessão HttpOnly / API Key]`
- **Cabeçalho padrão:** `Authorization: Bearer <token>` *(se aplicável)*

## 3. Endpoints e Métodos HTTP

| Método | Rota | Autenticação | Finalidade |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Pública | Verificar status da API |
| `POST` | `/[recurso]` | `[Pública/Privada]` | `[Descrição]` |

## 4. Especificação dos Endpoints

### Exemplo: `POST /api/v1/[recurso]`

- **Descrição:** `[O que o endpoint faz]`
- **Parâmetros / Query:** `[Quando houver]`
- **Corpo da requisição (JSON):**
  ```json
  {
    "campo": "valor"
  }
  ```
- **Validações:** `[Campos obrigatórios, formatos, limites]`
- **Resposta de sucesso (`200` / `201`):**
  ```json
  {
    "status": "success",
    "data": {}
  }
  ```

## 5. Códigos HTTP e Formato Padrão de Erros

| Código HTTP | Significado | Quando ocorre |
| :--- | :--- | :--- |
| `200` | OK | Consulta/atualização bem-sucedida |
| `201` | Created | Recurso criado com sucesso |
| `400` | Bad Request | Erro de validação ou payload inválido |
| `401` | Unauthorized | Não autenticado |
| `403` | Forbidden | Sem permissão para o recurso |
| `404` | Not Found | Registro não encontrado |
| `500` | Internal Server Error | Erro inesperado no servidor |

Formato padrão de erro:

```json
{
  "status": "error",
  "message": "Descrição clara do erro",
  "details": []
}
```
