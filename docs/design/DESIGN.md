# DESIGN — Identidade Visual e Interface

> **Objetivo:** Definir como o produto será apresentado visualmente e como o usuário interage com ele.
>
> **Regra:** A IA deve seguir o padrão visual definido neste documento e não inventar uma identidade diferente sem autorização.

## 1. Identidade Visual, Logotipo e Referências

- **Tom visual:** `[ex.: limpo, moderno, minimalista, corporativo]`
- **Logotipo / Marca:** `[Caminho do arquivo ou diretriz de uso]`
- **Link do Figma / Referências:** `[URL do Figma ou imagens de referência]`

## 2. Paleta de Cores (Códigos HEX)

| Token / Uso | Cor | HEX | Observação |
| :--- | :--- | :--- | :--- |
| Primária | `[Nome]` | `#000000` | Botões principais e destaques |
| Secundária | `[Nome]` | `#000000` | Ações secundárias e apoios |
| Fundo principal | `[Nome]` | `#FFFFFF` | Fundo das páginas |
| Texto principal | `[Nome]` | `#111827` | Títulos e corpo |
| Sucesso / Erro / Alerta | — | `#16A34A` / `#DC2626` / `#D97706` | Feedbacks visuais |

## 3. Tipografia e Hierarquia de Textos

- **Fonte principal (títulos e corpo):** `[ex.: Inter / Plus Jakarta Sans]`
- **Fonte monoespaçada (se aplicável):** `[ex.: JetBrains Mono]`
- **Hierarquia:**
  - `H1`: `[tamanho / peso]`
  - `H2`: `[tamanho / peso]`
  - `Body`: `[tamanho / peso]`
  - `Caption`: `[tamanho / peso]`

## 4. Layout das Páginas e Estrutura do Menu

- **Estrutura global:** `[Header, Sidebar, Área de conteúdo, Footer]`
- **Navegação principal:** `[Listar links e rotas principais]`

## 5. Componentes Reutilizáveis

- **Botões:** `[Primário, secundário, fantasma, desabilitado]`
- **Formulários:** `[Inputs, labels, mensagens de erro, validação visual]`
- **Cards e Tabelas:** `[Espaçamento, borda, sombra, alinhamento]`
- **Modais e Navegação:** `[Comportamento padrão]`

## 6. Responsividade

- **Mobile (`< 768px`):** `[Comportamento do layout e menu]`
- **Tablet (`768px – 1024px`):** `[Ajustes de grid e colunas]`
- **Desktop (`> 1024px`):** `[Largura máxima, colunas e espaçamentos]`

## 7. Estados de Interface

Toda tela e fluxo assíncrono deve contemplar:

- **Carregamento (Loading):** `[Skeleton / Spinner]`
- **Erro (Error):** `[Mensagem clara e ação de tentar novamente]`
- **Vazio (Empty State):** `[Orientação amigável + CTA quando aplicável]`
- **Sucesso (Success):** `[Toast, banner ou redirecionamento]`
