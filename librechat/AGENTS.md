# LibreChat - AI Homebase

**Location:** `/home/ubuntu/ai/librechat/`
**URL:** https://libre.firefetch.org
**Port:** 3080 (bound to 127.0.0.1)
**Status:** Running

## Overview

LibreChat is an enhanced ChatGPT clone that supports multiple AI providers. Users can bring their own API keys for OpenAI, Anthropic, Google, and other providers.

## Architecture

```
Internet
    |
    v
Cloudflare (DNS + Proxy)
    |
    v
Cloudflare Tunnel
    |
    v
Traefik (:80)
    |
    v
LibreChat (:3080)
    |
    +---> MongoDB (librechat-mongodb)
    +---> Meilisearch (librechat-meilisearch)
```

## Services

| Container | Image | Purpose |
|-----------|-------|---------|
| librechat | librechat/librechat:latest | Main application |
| librechat-mongodb | mongo:8.0.17 | Database |
| librechat-meilisearch | getmeili/meilisearch:v1.12.3 | Search engine |

## Configuration Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Container orchestration |
| `.env` | Environment variables (secrets) |
| `images/` | User-uploaded images |
| `uploads/` | File uploads |
| `logs/` | Application logs |
| `data-node/` | MongoDB data |
| `meili_data/` | Meilisearch data |

## Traefik Configuration

Located at: `/home/ubuntu/ai/infrastructure/traefik/dynamic/librechat.yml`

## Common Commands

```bash
# Start services
cd /home/ubuntu/ai/librechat && docker compose up -d

# Stop services
cd /home/ubuntu/ai/librechat && docker compose down

# View logs
docker logs librechat -f

# Restart
cd /home/ubuntu/ai/librechat && docker compose restart

# Update to latest version
cd /home/ubuntu/ai/librechat && docker compose pull && docker compose up -d
```

## Features Enabled

- User registration (open)
- Email login
- Shared links
- Search (via Meilisearch)
- User-provided API keys for:
  - OpenAI
  - Anthropic
  - Google

## Security Notes

- Service bound to localhost only (127.0.0.1:3080)
- Accessible only via Cloudflare Tunnel -> Traefik
- UFW rules allow traffic on Docker bridge network
- No external direct access to port 3080

## Troubleshooting

### Service not responding
1. Check container status: `docker ps --filter "name=librechat"`
2. Check logs: `docker logs librechat --tail 50`
3. Verify UFW allows Docker bridge: `sudo ufw status | grep br-`

### Database issues
1. Check MongoDB: `docker logs librechat-mongodb`
2. Verify data directory permissions: `ls -la data-node/`

## Changelog

| Date | Change |
|------|--------|
| 2026-01-26 | Initial deployment |
