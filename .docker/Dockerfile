# pgvector é obrigatório para embeddings/RAG (índice HNSW em ai_document_embeddings).
# A imagem oficial postgres:*-alpine NÃO inclui a extensão "vector".
FROM pgvector/pgvector:pg18

COPY init/ /docker-entrypoint-initdb.d/
