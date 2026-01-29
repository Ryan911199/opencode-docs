# Walmart Projects Directory

**Location:** `/home/ubuntu/ai/walmart/`
**Purpose:** Contains all work-related projects for Walmart store operations.

## Overview

This directory consolidates all Walmart/work projects for better organization and easier management. All services in this directory can be shut down together when not needed.

## Projects

| Project | Port | URL | Status | Description |
|---------|------|-----|--------|-------------|
| **DataProcessor** | 3006 | dataprocessor.firefetch.org | Active | Email-based report processing |
| **liabilityTracker** | 3004 | holiday.firefetch.org | Active | Holiday merchandise liability tracking |
| **walmart-dashboard** | 3005/3008 | wal.firefetch.org | On Ice | Public dashboard for work apps |
| **refreshTracker** | 3007 | refresh.firefetch.org | On Ice | Yearly refresh task tracking |
| **trailerApp** | 3009 | trailers.firefetch.org | On Ice | Trailer yard management |
| **candy-redirect** | 3456 | candy.firefetch.org | Active | Redirects to liabilityTracker |

## Service Management

### Start All Walmart Services
```bash
# Start DataProcessor (systemd)
systemctl --user start dataprocessor.service

# Start Docker services (from /home/ubuntu/ai/apps/)
docker compose up -d liability-tracker candy-redirect
```

### Stop All Walmart Services
```bash
# Stop DataProcessor
systemctl --user stop dataprocessor.service

# Stop Docker services
docker stop liability-tracker candy-redirect
```

### Check Status
```bash
systemctl --user status dataprocessor.service
docker ps --filter "name=liability-tracker" --filter "name=candy-redirect"
```

## Notes

- Projects marked "On Ice" are paused and should not be started
- DataProcessor runs via systemd, others via Docker
- All projects use Appwrite backend at backend.firefetch.org
- Traefik handles routing for all services

## Migration History

- **2026-01-12:** Projects moved from `/home/ubuntu/ai/` to `/home/ubuntu/ai/walmart/` for better organization
