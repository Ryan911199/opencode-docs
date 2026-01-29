# CUI - Web UI Agent Platform

**Location:** `/home/ubuntu/ai/cui/`
**Role:** Web-based interface for Claude Code agent capabilities.

## Quick Reference

### Service Management
```bash
# Start service
docker compose -f /home/ubuntu/ai/apps/docker-compose.yml up -d cui

# Logs
docker logs -f cui

# Restart
docker compose -f /home/ubuntu/ai/apps/docker-compose.yml restart cui
```

### Key Directories
- **Source:** `/home/ubuntu/ai/cui/src/`
- **Web:** `/home/ubuntu/ai/cui/src/web/`
- **Server:** `/home/ubuntu/ai/cui/src/server.ts`
- **Config:** `/home/ubuntu/.cui/` (Host) -> `/home/node/.cui` (Container)

## Architecture

- **Frontend:** React + Vite + Tailwind CSS
- **Backend:** Node.js + Express + Claude CLI wrapper
- **Agent:** Spawns `claude` CLI process and communicates via JSONL over stdio
- **Persistence:** Uses host filesystem for project access

## Configuration

- **Port:** 3015 (Internal), exposed via Traefik as `cui.firefetch.org`
- **Auth:** Token-based (default) or skipped via `--skip-auth-token`
- **Environment:**
  - `ANTHROPIC_API_KEY`: Required for Claude CLI (unless using router)
  - `HOST`: 0.0.0.0
  - `PORT`: 3015

## Deployment

- **Method:** Docker (Unified Compose)
- **Image:** Built from local source
- **Volumes:**
  - `/home/ubuntu/ai`: Access to all AI projects
  - `/home/ubuntu/.cui`: Config persistence
  - `/home/ubuntu/.anthropic`: Credentials persistence

## Notes

- The container runs as `node` user (UID 1000) to match host `ubuntu` user permissions.
- Access to host filesystem is granted to allow the agent to modify files.
