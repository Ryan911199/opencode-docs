# Infrastructure

Central infrastructure for managing all *.firefetch.org domains using Traefik reverse proxy and Cloudflare Tunnel.

## Directory Structure
- `traefik/` - Traefik reverse proxy configuration
- `traefik/dynamic/` - Dynamic routing configs per service
- `cloudflared/` - Cloudflare Tunnel configuration
- `scripts/` - Infrastructure management scripts
- `docs/` - Additional documentation

## Key Files

| File | Purpose |
|------|---------|
| traefik/traefik.yml | Main Traefik static config |
| traefik/dynamic/*.yml | Per-service routing rules |
| traefik/docker-compose.yml | Traefik container definition |
| cloudflared/config.yml | Cloudflare Tunnel config |
| services.json | Service registry |

## Common Tasks

### Add new service routing
1. Create file in `traefik/dynamic/` (copy from `_template.yml`)
2. Add entry to `services.json`
3. Run `./scripts/restart.sh`

### Modify service registry
Edit `services.json` - ensure `stats.totalServices` matches array length

### Update Traefik config
Edit `traefik/traefik.yml` then restart: `./scripts/restart.sh`

### Management scripts
- `./scripts/start.sh` - Start Traefik
- `./scripts/stop.sh` - Stop Traefik
- `./scripts/restart.sh` - Restart Traefik
- `./scripts/status.sh` - Check status
- `./scripts/logs.sh` - View logs

## Architecture

```
Internet → Cloudflare (SSL) → Tunnel → Traefik (localhost:80) → Local Services
```

## Active Services

See `services.json` for the full registry. Current domains:
- research.firefetch.org → :8847
- backend.firefetch.org → :8090
- dashboard.firefetch.org → :3002
- hub.firefetch.org → :3010
- chamber.firefetch.org → :3020 (OpenChamber)
- holiday.firefetch.org → :3004 (Liability Tracker)
- candy.firefetch.org → :3456 (redirects to holiday)
- dataprocessor.firefetch.org → :3006
- logs.firefetch.org → :3100 (Dozzle)
- stagingdashboard.firefetch.org → :3102
- stagingdataprocessor.firefetch.org → :3106
- stagingresearch.firefetch.org → :8947

## Credentials

Service credentials are stored in `/home/ubuntu/ai/.credentials/credentials.txt`. This includes Cloudflare API tokens, server access, and other infrastructure credentials. Read this file when you need to configure DNS, tunnels, or manage infrastructure.
