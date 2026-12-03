# ARCHITECTURE — Arquitetura do Sistema

> **Objetivo:** Documentar a organização técnica e a comunicação entre as partes do sistema.

## 1. Linguagens, Frameworks e Bibliotecas

*Exemplo de stack de referência: Next.js, Node.js, TypeScript, PostgreSQL, Prisma e Vercel. Ajuste abaixo à stack real do projeto:*

- **Linguagem principal:** `[ex.: TypeScript]`
- **Front-end:** `[Framework, roteamento, estilização, gerenciamento de estado]`
- **Back-end:** `[Runtime, framework HTTP, ORM/Query Builder, validação]`
- **Banco de dados:** `[SGBD utilizado]`
- **Testes:** `[Frameworks de teste]`

## 2. Estrutura de Pastas e Responsabilidades

```text
projeto-ia/
├── frontend/        # Interface, páginas, componentes e consumo de API
├── backend/         # Rotas/controllers, regras de negócio, serviços e acesso a dados
└── docs/            # Documentação oficial do projeto
```

*(Adapte esta estrutura para refletir exatamente as pastas reais do código.)*

## 3. Arquitetura do Front-end e Back-end

- **Front-end:** `[Organização de páginas, componentes, hooks, serviços de API]`
- **Back-end:** `[Camadas: rotas/controllers → serviços/regras de negócio → repositórios/models]`

## 4. Comunicação entre Front-end e Back-end

- **Protocolo:** `[REST JSON / GraphQL / RPC]`
- **Autenticação das chamadas:** `[Cookies HttpOnly / Bearer JWT]`
- **Contratos:** documentados em [`../api/API.md`](../api/API.md)

## 5. Serviços Externos e Integrações

- `[Listar serviços externos ou referenciar docs/integrations/INTEGRATIONS.md]`

## 6. Ambientes, Hospedagem e Estratégia de Deploy

- **Desenvolvimento:** `[Configuração local em SETUP.md]`
- **Homologação / Preview:** `[Quando aplicável]`
- **Produção:** `[Provedor de hospedagem do Front-end, Back-end e Banco]`

## 7. Padrões Técnicos e Decisões Arquiteturais

- `[Convenções de nomenclatura, tratamento centralizado de erros, validação de entrada, etc.]`
