# Infrastructure

## Commands
- Start Traefik: `./scripts/start.sh`
- Stop Traefik: `./scripts/stop.sh`
- Restart Traefik: `./scripts/restart.sh`
- Status: `./scripts/status.sh`
- Logs: `./scripts/logs.sh`

## Tech Stack
- Traefik (Reverse Proxy)
- Cloudflare Tunnel
- Docker Compose

## Architecture
- **Config:** `traefik/traefik.yml`
- **Dynamic Routing:** `traefik/dynamic/*.yml`
- **Registry:** `services.json` (Source of truth for active services)

## Guidelines
- Add new services to `services.json` and create a dynamic config in `traefik/dynamic/`.
- Credentials in `/home/ubuntu/ai/.credentials/credentials.txt`.
