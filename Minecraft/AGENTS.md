# Minecraft Server - Crafty Controller

**Location:** `/home/ubuntu/ai/Minecraft/`
**Purpose:** Minecraft server management using Crafty Controller
**Management URL:** https://crafty.firefetch.org
**Port:** 8444 (mapped to container 8443)

## Quick Reference

### Access
- **Web Panel:** https://crafty.firefetch.org
- **Default Username:** admin
- **Default Password:** See `docker/config/default-creds.txt`

### Active Servers

| Server | Address | Port | Modpack | MC Version |
|--------|---------|------|---------|------------|
| **Main Server** | `mc.firefetch.org` | 25566 | Light Fabric mods | 1.21.11 |
| **Aged Server** | `aged.firefetch.org` | 25565 | Aged 3.1.2 (Fabric) | 1.20.1 |

### Player Connection
- **Main Server (Java):** `mc.firefetch.org` (port auto-discovered via SRV record)
- **Aged Server (Java):** `aged.firefetch.org` (port 25565)
- **Bedrock Edition:** `minecraft.firefetch.org:19132` (if configured)

### Ports
| Port | Protocol | Purpose |
|------|----------|---------|
| 8444 | TCP | Crafty Web Panel (HTTPS, localhost only) |
| 8123 | TCP | Dynmap (optional map viewer) |
| 19132 | UDP | Bedrock Minecraft |
| 25565 | TCP | Default Java Minecraft |
| 25566-25570 | TCP | Additional MC server ports |

### Commands
```bash
# Start
cd /home/ubuntu/ai/Minecraft && docker compose up -d

# Stop
cd /home/ubuntu/ai/Minecraft && docker compose down

# View logs
docker logs crafty -f

# Restart
docker compose restart crafty

# Update
docker compose pull && docker compose up -d
```

## Directory Structure

```
Minecraft/
├── docker-compose.yml      # Container configuration
├── AGENTS.md               # This file
└── docker/
    ├── backups/            # Server backups
    ├── config/             # Crafty configuration
    │   ├── config.json     # Main config
    │   ├── default-creds.txt # Initial credentials
    │   └── db/             # SQLite database
    ├── import/             # Server import directory
    ├── logs/               # Crafty logs
    └── servers/            # Minecraft server files
```

## Configuration

### Crafty Config (`docker/config/config.json`)
- `base_url`: Set to `0.0.0.0:8443` to listen on all interfaces
- `https_port`: 8443 (internal container port)

### Traefik Config
Located at `/home/ubuntu/ai/infrastructure/traefik/dynamic/crafty.yml`
- Routes `crafty.firefetch.org` to `https://localhost:8444`
- Uses `insecureSkipVerify` for self-signed certificate

## Java Paths (inside container)

| MC Version | Java | Path |
|------------|------|------|
| Pre-1.16.5 | Java 8 | `/usr/lib/jvm/java-8-openjdk-amd64/bin/java` |
| 1.16.5 | Java 11 | `/usr/lib/jvm/java-11-openjdk-amd64/bin/java` |
| 1.17+ | Java 17 | `/usr/lib/jvm/java-17-openjdk-amd64/bin/java` |

## Firewall Notes

The Docker bridge network `br-743cf62f3172` has been added to UFW allow rules.
Minecraft game ports (25565-25570, 19132) are exposed to the internet for player connections.

## Troubleshooting

### Can't access web panel
1. Check container is running: `docker ps | grep crafty`
2. Check logs: `docker logs crafty`
3. Verify UFW allows Docker bridge: `sudo ufw status | grep 743cf62f3172`

### Players can't connect
1. Ensure server is started in Crafty panel
2. Check port is open: `sudo ss -tlnp | grep 25565`
3. Verify UFW isn't blocking: Game ports are exposed on all interfaces

## Created
- **Date:** 2026-01-20
- **By:** OpenCode
