# Appwrite Backend

**Location:** `/home/ubuntu/ai/backend/`
**Type:** Infrastructure - Backend-as-a-Service
**Port:** 8090
**URL:** https://backend.firefetch.org

## Overview

Centralized Appwrite backend service for all AI Homebase projects. Provides authentication, databases, storage, and functions.

## Quick Reference

```bash
# Start Appwrite
docker compose up -d

# View logs
docker logs appwrite -f

# Restart
docker compose restart

# Stop
docker compose down
```

## Services

| Service | Purpose |
|---------|---------|
| Appwrite | Core API and Console |
| MariaDB | Database |
| Redis | Caching and queues |
| Traefik | Reverse proxy |

## Ports

| Port | Service |
|------|---------|
| 8090 | HTTP Console & API |
| 8443 | HTTPS (if configured) |

## Configuration

- **Docker Compose:** `docker-compose.yml`
- **Environment:** `.env` (contains secrets - never commit)
- **SMTP Config:** `configure-smtp.sh`

## Projects Using This Backend

- Dashboard (dashboard.firefetch.org)
- Liability Tracker (holiday.firefetch.org)
- ProjectHub (hub.firefetch.org)
- Research (research.firefetch.org)

## Credentials

Appwrite credentials are stored in `/home/ubuntu/ai/.credentials/credentials.txt`:
- `APPWRITE_ENDPOINT`
- `APPWRITE_CONSOLE_EMAIL`
- `APPWRITE_CONSOLE_PASSWORD`

## Maintenance

```bash
# Backup databases
docker exec appwrite-mariadb mysqldump -u root -p appwrite > backup.sql

# Update Appwrite
docker compose pull
docker compose up -d
```

---

**Homebase:** `/home/ubuntu/ai/`
