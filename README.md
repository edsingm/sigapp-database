# SIGAPP — database

Receita Docker do PostgreSQL **16** + **pgvector 0.8.6** usado pelo backend
SIGAPP (banco central + um schema `tenant_{slug}` por cliente).

Não há migrations neste repositório. Schema e dados da aplicação vivem no
backend (`database/migrations/` e `database/migrations/tenant/`).

## Dev local

```bash
docker network create database_sigapp   # uma vez, compartilhada com o backend
docker compose up -d
```

- Compose: `docker-compose.yml`
- Host: `localhost:5432` (alias Docker `database`)
- Volume: `./data` → cluster local (não é produção)

## Produção / staging

Somente **Dokploy**. Auto-deploy **OFF**. Runbook:

[docs/deploy-dokploy.md](docs/deploy-dokploy.md)

Compose de servidor: `docker-compose.prod.yml` (porta só interna, volume
nomeado). Um stack por ambiente, isolado.

Coolify, RDS e Kubernetes não são o caminho de deploy.
