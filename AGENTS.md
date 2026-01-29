# AI Homebase - OpenCode Rules

**Location:** `/home/ubuntu/ai/`
**Role:** Main entry point and orchestrator for all AI projects and workflows.

## Quick Reference

### Service Management
```bash
# Quick status
/home/ubuntu/ai/scripts/quick-status.sh

# Docker containers
docker ps

# Restart service
docker restart <container>
systemctl --user restart <service>
```

### Active Services

| Service | Port | URL |
|---------|------|-----|
| Research | 8847 | research.firefetch.org |
| Dashboard | 3002 | dashboard.firefetch.org |
| Liability Tracker | 3004 | holiday.firefetch.org |
| ProjectHub | 3010 | hub.firefetch.org |
| DataProcessor | 3006 | dataprocessor.firefetch.org |
| Email Server | 3011 | mail.firefetch.org |
| Appwrite | 8090 | backend.firefetch.org |

### Key Directories
- **Scripts:** `/home/ubuntu/ai/scripts/`
- **Credentials:** `/home/ubuntu/ai/.credentials/` (chmod 600)
- **Infrastructure:** `/home/ubuntu/ai/infrastructure/`
- **Memories:** `/home/ubuntu/ai/memories/` (lean: 3 files only)
- **Project Registry:** `/home/ubuntu/ai/memories/project-registry.json`

### Memories Directory (Post-Cleanup January 2026)
```
memories/
├── project-registry.json   # Active project inventory (authoritative)
├── port-registry.md        # Infrastructure port reference
└── user-preferences.md     # User context for AI agents
```

### Credentials Access

Credentials for services are stored in `/home/ubuntu/ai/.credentials/credentials.txt`. This file contains:

| Service | Variables |
|---------|-----------|
| Appwrite | `APPWRITE_ENDPOINT`, `APPWRITE_CONSOLE_EMAIL`, `APPWRITE_CONSOLE_PASSWORD` |
| Cloudflare | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ZONE_ID` |
| Server | `SERVER_IP`, `SERVER_USER`, `SERVER_PASSWORD` |
| Uptime Kuma | `UPTIME_KUMA_URL`, `UPTIME_KUMA_USERNAME`, `UPTIME_KUMA_TOKEN` |
| Beszel | `BESZEL_HUB_URL`, `BESZEL_AGENT_KEY`, `BESZEL_TOKEN` |

**Usage:** Read `/home/ubuntu/ai/.credentials/credentials.txt` when you need to configure services, create databases, or manage infrastructure. Never expose these values in logs or output.

### Project Discovery
New agents should read `/home/ubuntu/ai/memories/project-registry.json` for a complete list of all projects, their paths, ports, URLs, and refactoring status. Each project also has its own `AGENTS.md` file with detailed structure.

## Note on AGENTS.md vs CLAUDE.md

This workspace uses **OpenCode** with `AGENTS.md` files for AI context. When working in this workspace, use `AGENTS.md` for AI instructions.

## Project Structure (Post-Refactor December 2025)

Each project has its own `AGENTS.md` with detailed structure. Key changes:

| Project | Key Refactored Modules |
|---------|----------------------|
| DataProcessor | v2.0.0 - Email handling via webhooks, direct Python processing (no Docker) |
| emailServer | NEW - Standalone email service with SMTP, DKIM, webhooks |
| dashboard | `src/lib/database/` (9 modules), `src/lib/collectors/` (6 modules) |
| research | `server/routes/`, `server/services/`, extracted CSS/JS |
| ProjectHub | Replaces DevCommand - unified backend management |
| openchamber | NEW - Web interface for OpenCode (replaces claude-web) |
| infrastructure | Minor updates, comments added |

**Removed Projects:**
- `sandbox` - Docker isolation removed; processing now runs directly in DataProcessor

## Custom Commands

| Command | Action |
|---------|--------|
| `/new-project` | Start new project build (full pipeline) |
| `/project-update` | Add features/changes to existing projects (adaptive pipeline) |
| `/build-project` | Continue existing project (pipeline) |
| `/project-status` | Check project build status (pipeline) |
| `/status` | Quick status check |
| `/health` | Full health check |
| `/docker` | Docker container status |
| `/cleanup` | Clean temp files |
| `/end-session` | Comprehensive cleanup (workspace, sandbox, docker, logs) |

## User Preferences

**User:** Ryland
- Communication: Helpful and educational
- Themes: Dark themes preferred
- Style: Concise, actionable output
- Automation: Proactive but explain decisions

## Working Guidelines

1. **Use existing scripts** - Check `/home/ubuntu/ai/scripts/` first
2. **Never expose credentials** - Read from `.credentials/credentials.txt`
3. **Proactive maintenance** - Suggest optimizations
4. **Preserve context** - Use subagents for complex tasks
5. **Format output** - Use tables and structured reports

## Auto-Update Policy

Auto-update without asking:
- New project created → Update registry
- Pattern occurs 3+ times → Create memory
- Structure changes → Update docs

Notify after: "Updated: [what changed]"
