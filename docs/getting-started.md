# Getting started

> **This page describes the target experience for Phase 0.1.** The code is not
> yet functional. Watch the repo for the 0.1 release.

## Prerequisites

- Docker 24+ and Docker Compose v2
- 4 GB free RAM (for core services)
- A domain name and reverse proxy if exposing to the internet (recommended)

## Install

```bash
git clone https://github.com/fortunatus-collab/siftdental-community.git
cd siftdental-community
cp .env.example .env
```

Generate secrets and edit `.env`:

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -base64 32)" >> .env
echo "JWT_SECRET=$(openssl rand -base64 64)" >> .env
```

Bring it up:

```bash
docker compose up -d
docker compose exec backend python -m app.cli init-db
```

`init-db` will:

1. Run all Alembic migrations
2. Create your practice record (interactively)
3. Create the first admin user and print a one-time password
4. Print the URL to open

Visit `http://localhost:3000`, log in with the admin user, and change the
password immediately.

## Putting it behind TLS

Examples in [../examples/](../examples/):

- Caddy — easiest, automatic Let's Encrypt
- Traefik — if you already use it elsewhere

## Importing CDT codes

We don't ship CDT descriptors (ADA-licensed). Fill in
`seed/cdt_codes_template.csv` with the codes and descriptions you have a
license for, then:

```bash
docker compose exec backend python -m app.cli import-cdt /seed/cdt_codes.csv
```

## Backing up

Phase 0.4 ships a `siftdental backup` CLI. Until then:

```bash
docker compose exec postgres pg_dump -U siftdental siftdental > backup.sql
docker compose exec backend tar -czf - /data/files > files.tar.gz
```

Store both files together. Restore is `psql < backup.sql` + `tar -xzf
files.tar.gz`.

## Optional: enable AI features (Phase 2.0)

When Phase 2.0 ships:

```bash
# Edit .env: AI_ENABLED=true
docker compose --profile ai up -d
docker compose exec ollama ollama pull llama3.1:8b   # ~5 GB download
```

AI features will appear in the UI. They're always labeled and require human
review before saving.
