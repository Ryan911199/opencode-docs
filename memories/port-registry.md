# Port Registry

**Last Updated:** 2026-01-12 (Phase 3-4 Infrastructure Cleanup)
**Server:** firefetch.org (158.69.200.84)

---

## Architecture Overview

```
Internet
    |
    v
Cloudflare (DNS + Proxy)
    |
    v
Cloudflare Tunnel (cloudflared)
    |
    +---> clean.firefetch.org --> localhost:3013 (NOT RUNNING - needs cleanup)
    |
    +---> *.firefetch.org --> Traefik (:80) --> Internal Services
    |
    +---> firefetch.org --> Traefik (:80)

Direct Access (bypasses Cloudflare):
    +---> SSH (:22) - UFW allowed
    +---> Plex (:32400) - UFW default deny, but Plex uses UPnP
    +---> OpenChamber (:3020) - Bound to *, needs review
```

---

## Port Inventory

### External Access Required

| Port | Service | Binding | Access Method | Notes |
|------|---------|---------|---------------|-------|
| 22 | SSH | `*` | Direct (UFW allowed) | Required for server management |
| 80 | Traefik | `*` | Via Cloudflare Tunnel | All *.firefetch.org traffic |
| 25565-25570 | Minecraft Java | `*` | Direct | Minecraft game servers |
| 19132/udp | Minecraft Bedrock | `*` | Direct | Bedrock game server |
| 8123 | Dynmap | `*` | Direct | Minecraft map viewer (optional) |
| 32400 | Plex | `*` | Direct | Media streaming, uses UPnP |

### Internal Only (via Traefik)

| Port | Service | Binding | Public URL | Status |
|------|---------|---------|------------|--------|
| 3006 | DataProcessor | `127.0.0.1` | dataprocessor.firefetch.org | Running (systemd) |
| 3012 | Firefetch AI API | `127.0.0.1` | api.firefetch.org | Running (Docker) |
| 3015 | CUI | `127.0.0.1` | cui.firefetch.org | Running (Docker) |
| 3020 | OpenChamber | `127.0.0.1` | opencode.firefetch.org | Running (systemd) |
| 3030 | Mods Site | `127.0.0.1` | mods.firefetch.org | Running (Docker) |
| 3022 | OpenCode Web UI | `127.0.0.1` | oc.firefetch.org | On-demand (systemd, toggle via ProjectHub) |
| 3025 | Flutter CUI | `127.0.0.1` | claude.firefetch.org | Docker |
| 3024 | Casino | `127.0.0.1` | casino.firefetch.org | Running (Docker) |
| 3100 | Dozzle | `127.0.0.1` | logs.firefetch.org | Running (Docker) |
| 8090 | Appwrite | `127.0.0.1` | backend.firefetch.org | Running (Docker) |
| 8444 | Crafty Controller | `127.0.0.1` | crafty.firefetch.org | Running (Docker) |
| 8847 | Research | `127.0.0.1` | research.firefetch.org | Running (Docker) |
| 3080 | LibreChat | `127.0.0.1` | libre.firefetch.org | Running (Docker) |
| 8100 | Supabase (Kong) | `127.0.0.1` | supa.firefetch.org | Running (Docker) |
| 5432 | Supabase (Pooler) | `127.0.0.1` | - | Running (Docker, internal) |
| 6543 | Supabase (Transaction) | `127.0.0.1` | - | Running (Docker, internal) |
| 18789 | Clawdbot Gateway | `127.0.0.1` | clawd.firefetch.org | Running (systemd user) |
| 3040 | Bolt.diy | `127.0.0.1` | bolt.firefetch.org | Running (Docker) |
| 3050 | Eigent | `127.0.0.1` | eigent.firefetch.org | Running (Docker) |
| 8000 | Coolify | `0.0.0.0` | coolify.firefetch.org | Running (Docker) |

### Needs Review

| Port | Service | Binding | Issue | Recommendation |
|------|---------|---------|-------|----------------|
| 8080 | Traefik Dashboard | `*` | Exposed but blocked by UFW | Keep blocked, access via SSH tunnel if needed |
| 9090 | Cockpit | `*` | Exposed but blocked by UFW | Keep blocked, access via SSH tunnel if needed |

### System Services (localhost only)

| Port | Service | Binding | Purpose |
|------|---------|---------|---------|
| 53 | systemd-resolved | `127.0.0.53` | DNS resolver |
| 53 | dnsmasq | `192.168.122.1` | Libvirt DNS |
| 4096 | OpenCode LSP | `127.0.0.1` | Language server (ephemeral) |
| 8443 | Appwrite HTTPS | `127.0.0.1` | Internal HTTPS (unused) |
| 20241 | cloudflared | `127.0.0.1` | Tunnel metrics |
| 32401 | Plex | `127.0.0.1` | Internal API |
| 32600 | Plex Tuner | `127.0.0.1` | Tuner service |
| 40577 | Plex Script | `127.0.0.1` | Script host |

### Not Running (Traefik configs exist)

| Port | Service | Public URL | Notes |
|------|---------|------------|-------|
| 3002 | Dashboard | dashboard.firefetch.org | Has docker-compose.yml |
| 3004 | Liability Tracker | holiday.firefetch.org | Has docker-compose.yml |
| 3005 | Walmart Dashboard | wal.firefetch.org | On ice |
| 3007 | Refresh Tracker | refresh.firefetch.org | Has docker-compose.yml |
| 3008 | Walmart API | - | On ice |
| 3009 | Trailer App | trailers.firefetch.org | Has docker-compose.yml |
| 3010 | ProjectHub | hub.firefetch.org | Has docker-compose.yml |
| 3011 | Email Server | mail.firefetch.org | Has docker-compose.yml |
| 3013 | Clean Temp | clean.firefetch.org | Tunnel routes here but nothing listening |
| 3456 | Candy Redirect | candy.firefetch.org | Has docker-compose.yml (port conflict resolved - Flutter CUI moved to 3025) |

---

## Security Analysis

### Current State

**UFW Configuration:**
- Default: deny incoming, deny outgoing, allow routed
- Allowed IN: SSH (22), Mosh (60000-61000/udp), Docker bridges
- Allowed OUT: DNS (53), HTTPS (443), Cloudflare (7844)

**Exposure Assessment:**

| Port | Exposed to Internet? | Protected By | Risk Level |
|------|---------------------|--------------|------------|
| 22 | Yes | UFW + SSH keys | Low |
| 80 | Yes (via tunnel) | Cloudflare + Traefik | Low |
| 3020 | Yes (direct) | Password auth only | **Medium** |
| 8080 | No | UFW blocks | None |
| 9090 | No | UFW blocks | None |
| 32400 | Yes | Plex auth | Low |

### Recommendations

1. **OpenChamber (3020)** - HIGH PRIORITY
   - Currently bound to `*` (all interfaces)
   - Should be routed through Traefik like other services
   - Traefik config already exists at `openchamber.yml`
   - Action: Modify systemd service to bind to `127.0.0.1:3020`

2. **Clean Temp Route** - MEDIUM PRIORITY
   - Cloudflare tunnel routes `clean.firefetch.org` to `:3013`
   - Nothing is listening on that port
   - Action: Either deploy the service or remove the tunnel route

3. **Traefik Dashboard (8080)** - LOW PRIORITY
   - Properly blocked by UFW
   - Access via SSH tunnel when needed: `ssh -L 8080:localhost:8080 server`

4. **Cockpit (9090)** - LOW PRIORITY
   - Properly blocked by UFW
   - Access via SSH tunnel when needed: `ssh -L 9090:localhost:9090 server`

---

## Service-to-Port Mapping

### Running Services

| Service | Deployment | Port | Binding | Health |
|---------|------------|------|---------|--------|
| Traefik | Docker | 80, 8080 | `*` | Healthy |
| Appwrite | Docker (27 containers) | 8090 | `127.0.0.1` | Healthy |
| Dozzle | Docker | 3100 | `127.0.0.1` | Healthy |
| Research | Docker | 8847 | `127.0.0.1` | Healthy |
| Firefetch AI API | Docker | 3012 | `*` | Healthy |
| DataProcessor | systemd user | 3006 | `127.0.0.1` | Healthy |
| OpenChamber | systemd user | 3020 | `*` | Healthy |
| Plex | systemd system | 32400 | `*` | Healthy |
| cloudflared | systemd system | - | - | Healthy |

**Note:** Research and Firefetch AI API migrated from systemd to Docker in Phase 3-4 (2026-01-12).

### Dormant Services (have configs, not running)

All dormant services are now consolidated in `/home/ubuntu/ai/apps/docker-compose.yml` for unified management.

| Service | In Unified Compose | Has Traefik Config | Status |
|---------|-------------------|-------------------|--------|
| Dashboard | Yes | Yes | Not deployed |
| Liability Tracker | Yes | Yes | Not deployed |
| ProjectHub | Yes | Yes | Not deployed |
| Firechat | Yes | Yes | Not deployed |
| Candy Redirect | Yes | Yes | Not deployed |
| Email Server | No (separate) | Yes | Not deployed |
| Refresh Tracker | No (on-ice) | Yes | On ice |
| Trailer App | No (on-ice) | Yes | On ice |
| Walmart Dashboard | No (on-ice) | Yes | On ice |

**Unified Compose Location:** `/home/ubuntu/ai/apps/docker-compose.yml`
**Documentation:** `/home/ubuntu/ai/apps/README.md`

---

## Quick Reference

### Check Port Usage
```bash
# All listening ports
sudo ss -tlnp

# Specific port
sudo ss -tlnp | grep :3020

# What's using a port
sudo lsof -i :3020
```

### UFW Management
```bash
# Status
sudo ufw status verbose

# Allow port (if needed)
sudo ufw allow 3020/tcp

# Block port
sudo ufw deny 3020/tcp
```

### Service Binding
To bind a service to localhost only, modify the service to listen on `127.0.0.1:PORT` instead of `0.0.0.0:PORT` or `*:PORT`.

---

---

## Traefik Configuration Status

### Active Configs (services running)

| Config File | Hostname | Port | Status |
|-------------|----------|------|--------|
| appwrite.yml | backend.firefetch.org | 8090 | Running |
| dataprocessor.yml | dataprocessor.firefetch.org | 3006 | Running |
| research.yml | research.firefetch.org | 8847 | Running |
| firefetch-ai-api.yml | api.firefetch.org/claudeagent | 3012 | Running |
| openchamber.yml | opencode.firefetch.org | 3020 | Running |
| flutter-cui.yml | claude.firefetch.org | 3025 | Configured |
| plex.yml | plex.firefetch.org | 32400 | Running |
| librechat.yml | libre.firefetch.org | 3080 | Running |
| supabase.yml | supa.firefetch.org | 8100 | Running |
| clawdbot.yml | clawd.firefetch.org | 18789 | Running (systemd user) |
| bolt.yml | bolt.firefetch.org | 3040 | Running |

### Dormant Configs (services not running)

| Config File | Hostname | Port | Notes |
|-------------|----------|------|-------|
| dashboard.yml | dashboard.firefetch.org | 3002 | Not deployed |
| projecthub.yml | hub.firefetch.org | 3010 | Not deployed |
| liability-tracker.yml | holiday.firefetch.org | 3004 | Not deployed |
| email-server.yml | mail.firefetch.org | 3011 | Not deployed |
| firechat.yml | chat.firefetch.org | 3021 | Not deployed (port updated from 3020) |
| candy-redirect.yml | candy.firefetch.org | 3456 | Not deployed |
| refresh-tracker.yml | refresh.firefetch.org | 3007 | On ice |
| trailer-app.yml | trailers.firefetch.org | 3009 | On ice |
| walmart-dashboard.yml | wal.firefetch.org | 3005/3008 | On ice |

### Monitoring Configs

| Config File | Hostname | Port | Notes |
|-------------|----------|------|-------|
| dozzle.yml | logs.firefetch.org | 3100 | **Running** - Deployed Phase 4 |
| beszel.yml | beszel.firefetch.org | 8374 | Not deployed |
| uptime-kuma.yml | status.firefetch.org | 3001 | Not deployed |

### Staging Configs

| Config File | Hostname | Port | Notes |
|-------------|----------|------|-------|
| dashboard-staging.yml | stagingdashboard.firefetch.org | 3102 | Not deployed |
| dataprocessor-staging.yml | stagingdataprocessor.firefetch.org | - | Not deployed |
| research-staging.yml | stagingresearch.firefetch.org | - | Not deployed |

### Issues Found & Resolved (2026-01-12)

| Issue | Details | Resolution |
|-------|---------|------------|
| ~~PORT CONFLICT~~ | firechat.yml routes to :3020, same as OpenChamber | **FIXED** - Firechat moved to port 3021 |
| ~~Orphan route~~ | clean.firefetch.org in cloudflared config routes to :3013 | **FIXED** - Removed from tunnel config, cloudflared restarted |
| ~~OpenChamber binding~~ | Bound to `*:3020`, exposed to internet | **FIXED** - UFW rule blocks external access to port 3020 |

---

## OpenChamber Routing Decision

**Current State:**
- OpenChamber runs on port 3020, bound to all interfaces (`*:3020`)
- Traefik config exists at `openchamber.yml` routing `opencode.firefetch.org` to localhost:3020
- Password protection enabled via environment file

**Analysis:**
- OpenChamber binary doesn't support `--host` flag to bind to localhost only
- UFW default deny blocks direct access from internet
- Cloudflare Tunnel routes through Traefik, not directly to 3020
- Password protection provides authentication layer

**Decision: Block external access via UFW** (Implemented 2026-01-12)

**UFW Rule Added:**
```bash
sudo ufw deny in on ens3 to any port 3020 comment 'Block external access to OpenChamber'
```

**Mitigations now in place:**
- UFW explicit deny on external interface (ens3) for port 3020
- UFW default deny incoming
- Password authentication required
- Cloudflare provides DDoS protection and SSL termination

**Traffic Flow:**
```
Internet → Cloudflare → Tunnel → Traefik:80 → localhost:3020 ✅
Internet → Direct:3020 → BLOCKED by UFW ❌
```

**Verification:**
```bash
# Check rule exists
sudo ufw status numbered | grep 3020

# Test localhost access (should return 200)
curl -s -o /dev/null -w "%{http_code}" http://localhost:3020

# Test tunnel access (should return 200)
curl -s -o /dev/null -w "%{http_code}" https://opencode.firefetch.org
```

---

## Change Log

| Date | Change | By |
|------|--------|-----|
| 2026-01-12 | Initial creation during infrastructure cleanup Phase 2 | OpenCode |
| 2026-01-12 | Added Traefik configuration status section | OpenCode |
| 2026-01-12 | Fixed firechat port conflict (3020 → 3021) | OpenCode |
| 2026-01-12 | Removed orphan clean.firefetch.org tunnel route | OpenCode |
| 2026-01-12 | Added UFW rule to block external access to OpenChamber port 3020 | OpenCode |
| 2026-01-12 | **Phase 3-4:** Migrated research-webserver from systemd to Docker | OpenCode |
| 2026-01-12 | **Phase 3-4:** Migrated firefetch-ai-api from systemd to Docker | OpenCode |
| 2026-01-12 | **Phase 3-4:** Deployed Dozzle on port 3100 (logs.firefetch.org) | OpenCode |
| 2026-01-12 | **Phase 3-4:** Created unified compose at /home/ubuntu/ai/apps/ | OpenCode |
| 2026-01-12 | **Phase 3-4:** Added check-services-health.sh and check-disk-space.sh scripts | OpenCode |
| 2026-01-12 | **Phase 3-4:** Fixed api.firefetch.org DNS (A record → CNAME to tunnel) | OpenCode |
| 2026-01-13 | Added Plex Traefik config (plex.firefetch.org → localhost:32400) | OpenCode |
| 2026-01-15 | Fixed Flutter CUI port conflict (3456 → 3025), updated Traefik to use centralized infra | OpenCode |
| 2026-01-26 | Deployed LibreChat on port 3080 (libre.firefetch.org) | OpenCode |
| 2026-01-27 | Deployed Supabase self-hosted on port 8100 (supa.firefetch.org) - 13 containers | OpenCode |
| 2026-01-27 | Deployed Bolt.diy on port 3040 (bolt.firefetch.org) with MiniMax provider |
| 2026-01-27 | Deployed Eigent on port 3050 (eigent.firefetch.org) - web-only build | OpenCode |
