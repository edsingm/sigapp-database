# pgvector é obrigatório para embeddings/RAG (índice HNSW em ai_document_embeddings).
# A imagem oficial postgres:*-alpine NÃO inclui a extensão "vector".
# Alinhado ao Postgres gerenciado no Dokploy (pgvector 0.8.6 / PostgreSQL 16).
FROM pgvector/pgvector:0.8.6-pg16

COPY init/ /docker-entrypoint-initdb.d/
