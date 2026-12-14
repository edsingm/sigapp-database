# PostgreSQL no Dokploy

Runbook operacional deste repositório na VPS gerenciada pelo **Dokploy**.

**Dokploy é a única plataforma de deploy.** Coolify, AWS RDS/ECS e equivalentes
não são o caminho de produção atual.

Este repositório **não é um app**. É a receita do cluster PostgreSQL **16** +
`pgvector` usado pelo backend (schema `public` central + `tenant_{slug}`).

---

## Papel no SIGAPP

| Ambiente | Compose | Uso |
|---|---|---|
| Dev local | `docker-compose.yml` | Container `database` na rede `database_sigapp`, porta `5432` no host, volume `./data` |
| Staging / prod | `docker-compose.prod.yml` | Compose **separado** no Dokploy (um por ambiente). Porta só interna (`expose 5432`). Volume nomeado `postgres_data` |

A imagem é `pgvector/pgvector:0.8.6-pg16` (`.docker/Dockerfile`). A imagem
oficial `postgres:*-alpine` **não** inclui a extensão `vector` — não a use.

O backend **não** empacota o Postgres. Ele entra na rede Docker do projeto
Compose do banco para resolver o alias `database`:

- prod (referência atual): `sigapp-database-wlnxuu_default` em
  `backend/docker-compose.prod.yml`
- staging: `DATABASE_DOCKER_NETWORK` no app backend (anotar com
  `docker network ls`)

Se o projeto Compose do banco mudar de nome no Dokploy, atualize a rede
externa no backend **antes** do próximo deploy da API.

---

## Política de deploy

O banco **não** segue auto-deploy de `main`. Recriar o serviço sem o volume
correto apaga dados.

| | Staging | Produção |
|---|---|---|
| App Dokploy | Compose Postgres **isolado** | Compose Postgres **isolado** |
| Auto-deploy | **OFF** | **OFF** |
| Quando muda | alteração rara e **manual** neste repo (Dockerfile, healthcheck, env names) | idem |
| Dados | volume próprio, **nunca** o de prod | volume próprio, **nunca** o de staging |

Código da API e dos frontends sobe sem tocar neste Compose.

---

## Primeiro ambiente

1. Criar o app/stack de banco no Dokploy com `docker-compose.prod.yml`.
2. Definir `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` só no Dokploy.
3. Esperar o healthcheck (`pg_isready`).
4. Anotar o nome da rede (`docker network ls`) e o hostname do serviço
   (`database`).
5. Só então criar/ligar o backend a essa rede.

Bootstrap do schema SIGAPP **não** é deste repo: no container **backend**,
`/usr/local/bin/sigapp-bootstrap` (uma vez, banco vazio). Depois,
`sigapp-release`. Ver `backend/docs/deploy-dokploy.md`.

---

## Operação

```bash
ssh <user>@<host-da-vps>
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}' | grep -iE 'database|postgres'
```

Sanidade:

```bash
docker exec CONTAINER pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

Backup e restore ficam no Dokploy (volume + política de backup do painel).
**Não** teste restore em cima do volume de produção.

---

## Dev local

```bash
docker network create database_sigapp   # uma vez
docker compose up -d
```

`docker-compose.yml` publica `5432` e monta `./data`. Senha de dev no compose
é só local. **Nunca** aponte esse arquivo para a VPS.

O diretório `data/` (e backups locais como `data.pg18.bak/`) não vai para
produção.

---

## O que não fazer

| Ação | Motivo |
|---|---|
| Auto-deploy deste Compose em `main` | recreate pode perder o volume ou a rede que o backend usa |
| Subir `docker-compose.yml` (dev) na VPS | publica 5432 e usa volume `./data` |
| Trocar o nome do projeto Compose sem atualizar o backend | a API deixa de resolver `database` |
| Usar `postgres:alpine` sem pgvector | RAG/embeddings quebram |
| Rodar `sigapp-bootstrap` neste container | o comando vive na imagem do **backend** |
| Documentar RDS, Coolify ou K8s como o banco de produção | legado; este runbook prevalece |

---

## Referências

- `.docker/Dockerfile` — `pgvector/pgvector:0.8.6-pg16`
- `docker-compose.yml` (dev) / `docker-compose.prod.yml` (Dokploy)
- Backend: `docs/deploy-dokploy.md` e `docker-compose.prod.yml` (rede externa)
