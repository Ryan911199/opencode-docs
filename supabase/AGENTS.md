# Supabase Self-Hosted

**Location:** `/home/ubuntu/ai/supabase/`
**URL:** https://supa.firefetch.org
**Port:** 8100 (Kong API Gateway)

## Overview

Self-hosted Supabase instance providing PostgreSQL database, authentication, storage, realtime subscriptions, and edge functions. Alternative to Appwrite with better AI/ML ecosystem integration.

## Quick Reference

### Access
- **Dashboard:** https://supa.firefetch.org
- **Username:** supabase
- **Password:** See `.env` file (`DASHBOARD_PASSWORD`)

### API Keys (from `.env`)
- **Anon Key:** Public client-side key (limited permissions)
- **Service Role Key:** Server-side key (full access - NEVER expose in client)

### Connection Strings
```bash
# Direct PostgreSQL (internal)
postgresql://postgres:${POSTGRES_PASSWORD}@localhost:5432/postgres

# Pooled connection (recommended for apps)
postgresql://postgres:${POSTGRES_PASSWORD}@localhost:6543/postgres
```

## Services

| Service | Container | Port | Purpose |
|---------|-----------|------|---------|
| Kong | supabase-kong | 8100 | API Gateway |
| Studio | supabase-studio | 3000 (internal) | Dashboard UI |
| Auth | supabase-auth | 9999 (internal) | GoTrue authentication |
| REST | supabase-rest | 3000 (internal) | PostgREST API |
| Realtime | realtime-dev.supabase-realtime | 4000 (internal) | WebSocket subscriptions |
| Storage | supabase-storage | 5000 (internal) | File storage |
| Functions | supabase-edge-functions | 9000 (internal) | Edge functions (Deno) |
| Database | supabase-db | 5432 (internal) | PostgreSQL 15 |
| Pooler | supabase-pooler | 5432, 6543 | Connection pooling |
| Analytics | supabase-analytics | 4000 (internal) | Logflare analytics |
| Meta | supabase-meta | 8080 (internal) | Database management |
| ImgProxy | supabase-imgproxy | 5001 (internal) | Image transformation |
| Vector | supabase-vector | 9001 (internal) | Log pipeline |

## Directory Structure

```
supabase/
├── docker-compose.yml    # Main compose file
├── .env                  # Configuration and secrets
├── AGENTS.md            # This file
└── volumes/
    ├── api/             # Kong configuration
    │   └── kong.yml
    ├── db/              # Database init scripts and data
    │   ├── data/        # PostgreSQL data (persistent)
    │   ├── *.sql        # Init scripts
    │   └── init/
    ├── functions/       # Edge functions
    │   ├── main/        # Main service
    │   └── hello/       # Example function
    ├── logs/            # Vector log config
    ├── pooler/          # Supavisor config
    ├── snippets/        # Studio snippets
    └── storage/         # File storage
```

## Common Commands

```bash
# Start all services
cd /home/ubuntu/ai/supabase
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f [service_name]

# Restart specific service
docker compose restart [service_name] --no-deps

# Check health
docker ps --filter "name=supabase" --format "table {{.Names}}\t{{.Status}}"

# Reset everything (WARNING: destroys data)
docker compose down -v --remove-orphans
```

## API Endpoints

All endpoints are accessed through Kong at `https://supa.firefetch.org`:

| Endpoint | Description |
|----------|-------------|
| `/auth/v1/*` | Authentication (GoTrue) |
| `/rest/v1/*` | REST API (PostgREST) |
| `/graphql/v1` | GraphQL API |
| `/realtime/v1/*` | WebSocket subscriptions |
| `/storage/v1/*` | File storage |
| `/functions/v1/*` | Edge functions |
| `/pg/*` | Database management (admin only) |

## PostgreSQL Extensions

Pre-installed extensions in `supabase/postgres` image:

- **pgvector** - Vector embeddings for AI/ML
- **pg_graphql** - GraphQL API
- **pgsodium** - Encryption
- **pg_net** - HTTP requests from PostgreSQL
- **uuid-ossp** - UUID generation
- **pgcrypto** - Cryptographic functions
- **pgjwt** - JWT handling

### Enable pgvector
```sql
CREATE EXTENSION vector WITH SCHEMA extensions;
```

## Integration with AI Tools

Supabase has native support for:
- LangChain (vectorstore)
- LlamaIndex
- Vercel AI SDK
- OpenAI Assistants

### Example: Vector Search
```sql
-- Create a table with vector column
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding vector(1536)
);

-- Create index for fast similarity search
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);

-- Query similar documents
SELECT * FROM documents
ORDER BY embedding <=> '[your_embedding_vector]'
LIMIT 5;
```

## Credentials Location

All secrets are stored in `/home/ubuntu/ai/supabase/.env`:
- `POSTGRES_PASSWORD` - Database password
- `JWT_SECRET` - JWT signing secret
- `ANON_KEY` - Public API key
- `SERVICE_ROLE_KEY` - Admin API key
- `DASHBOARD_PASSWORD` - Studio login password

## Backup

Database data is persisted in `volumes/db/data/`. To backup:

```bash
# Backup database
docker exec supabase-db pg_dump -U postgres postgres > backup.sql

# Restore database
cat backup.sql | docker exec -i supabase-db psql -U postgres postgres
```

## Troubleshooting

### Services not starting
```bash
# Check logs
docker compose logs -f

# Verify health
docker ps --filter "name=supabase"
```

### Database connection issues
```bash
# Test connection
docker exec supabase-db psql -U postgres -c "SELECT 1"
```

### Reset to clean state
```bash
docker compose down -v --remove-orphans
rm -rf volumes/db/data/*
docker compose up -d
```
