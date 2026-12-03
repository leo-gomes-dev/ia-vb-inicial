# RAG — Recuperação Aumentada por Geração

> **Objetivo:** Documentar a estratégia de busca vetorial, base de conhecimento e contexto fornecido à IA (quando o projeto utilizar RAG).

## 1. Uso de RAG no Projeto

- **O projeto utiliza RAG?** `[Sim / Não — se ainda não utiliza, manter este documento pronto para evolução futura]`
- **Objetivo da busca vetorial:** `[Ex.: consultar PDFs técnicos, base de conhecimento ou catálogo de produtos]`

## 2. Fontes de Dados e Ingestão de Documentos

- **Origens dos dados:** `[PDFs, Markdown, banco relacional, URLs]`
- **Pipeline de ingestão:** `[Extração, limpeza, normalização e frequência de atualização]`

## 3. Modelos de Embeddings e Banco Vetorial

- **Modelo de embeddings:** `[ex.: text-embedding-3-small / gemini-embedding]`
- **Banco vetorial:** `[ex.: pgvector (PostgreSQL), Pinecone, Qdrant, Chroma]`
- **Dimensão e métrica de similaridade:** `[ex.: 1536 / Cosine Similarity]`

## 4. Estratégias de Chunking, Metadados e Ranqueamento

- **Tamanho do chunk e overlap:** `[ex.: 500–800 tokens com overlap de 100 tokens]`
- **Metadados indexados:** `[ex.: source, category, created_at]`
- **Recuperação e reranking:** `[Top-K, filtros por metadados, hybrid search]`
- **Critérios de avaliação de relevância:** `[Como validar qualidade das respostas]`
