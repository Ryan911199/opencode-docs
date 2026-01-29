# ProjectHub - AI Agent Instructions

**Location:** `/home/ubuntu/ai/ProjectHub/`  
**Type:** Web Application  
**Port:** 3010  
**URL:** https://hub.firefetch.org  
**Status:** Production (Cleaned Jan 2026)

## Project Overview

ProjectHub is a unified backend management dashboard providing:
- Centralized project management with custom admin tabs
- Bug/feature tracking with external intake API
- AI prompt management with version history
- Service management (Docker/Systemd)
- Email service integration
- Notes and task tracking

## Quick Reference

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, TypeScript, Vite 6, Tailwind CSS 4 |
| State | TanStack Query (server), Zustand (UI) |
| Routing | React Router 7 |
| Backend | Express.js, TypeScript |
| Database | Appwrite (self-hosted) |
| Auth | Appwrite Auth |
| Deployment | Docker + Traefik |

### Commands

```bash
# Development
npm run dev              # Start dev server (frontend + backend)
npm run dev:client       # Frontend only
npm run dev:server       # Backend only

# Build & Deploy
npm run build            # Build for production
./scripts/deploy.sh      # Full deployment

# Database
npm run db:setup         # Create Appwrite collections
npm run db:seed          # Seed service registry
npm run db:seed:projects # Seed project data
npm run db:seed:keys     # Create API keys
```

## Architecture

### Directory Structure

```
src/
├── client/                     # React Frontend
│   ├── components/
│   │   ├── ui/                 # Base components (14 files)
│   │   │   ├── Button, Card, Modal, Input, Select
│   │   │   ├── Textarea, Checkbox, Badge, Tabs
│   │   │   ├── Toast, Tooltip, ConfirmModal, ConfirmDialog
│   │   │   └── index.ts
│   │   ├── layout/             # App shell (5 files)
│   │   │   ├── AppLayout, Sidebar, Header
│   │   │   ├── MobileSidebar, BottomNav
│   │   ├── mobile/             # Mobile components
│   │   │   └── FilterSheet
│   │   ├── shared/             # Shared components (6 files)
│   │   │   ├── LoadingSpinner, EmptyState, CommandPalette
│   │   │   ├── StatusBadge, PriorityBadge, ModalContainer
│   │   │   └── ServiceOperationDialog
│   │   └── ErrorBoundary.tsx   # Error boundary (consolidated Jan 2026)
│   │
│   ├── features/               # Feature modules (10 modules)
│   │   ├── admin-tabs/         # Custom admin tab system
│   │   │   ├── TabLoader, TabRegistry
│   │   │   └── tabs/dataprocessor-admin/
│   │   ├── ai/                 # AI prompt generation
│   │   │   ├── components/     # AIPromptModal, AIPromptButton
│   │   │   └── hooks/          # useGeneratePrompt
│   │   ├── bugs/               # Bug tracking
│   │   │   ├── components/     # BugList, BugCard, BugForm, BugFilters
│   │   │   └── hooks/          # useBugs
│   │   ├── email-service/      # Email integration
│   │   │   ├── components/     # UnifiedInbox, EmailViewer, ComposeModal, etc.
│   │   │   └── hooks/          # useEmailService
│   │   ├── features/           # Feature tracking
│   │   │   ├── components/     # FeatureList, FeatureCard, FeatureForm, FeatureFilters
│   │   │   └── hooks/          # useFeatures
│   │   ├── notes/              # Notes feature
│   │   │   ├── components/     # NoteList, NoteCard, NoteForm, NoteFilters
│   │   │   └── hooks/          # useNotes
│   │   ├── projects/           # Project management
│   │   │   ├── components/     # Tabs, modals, ProjectTodoList
│   │   │   └── hooks/          # useProjects
│   │   ├── prompts/            # AI prompts
│   │   │   ├── components/     # PromptList, PromptCard, PromptForm, PromptFilters
│   │   │   └── hooks/          # usePrompts
│   │   ├── services/           # Service registry
│   │   │   └── hooks/          # useServices
│   │   ├── tasks/              # Task management
│   │   │   └── hooks/          # useTasks
│   │   └── monitoring/         # System monitoring (migrated from Dashboard)
│   │       ├── components/     # MetricsChart, ContainerList, etc.
│   │       ├── hooks/          # useMetrics, useContainers, useServices
│   │       └── pages/          # MonitoringPage, DockerPage, etc.
│   │
│   ├── hooks/                  # Global hooks (5 files)
│   │   ├── useAuth, useToast, useMobile
│   │   ├── useSwipe, useKeyboardShortcuts
│   │
│   ├── lib/                    # Utilities (6 files)
│   │   ├── appwrite.ts         # Appwrite client & CRUD operations
│   │   ├── queryClient.ts      # TanStack Query config
│   │   ├── aiApi.ts            # AI API client
│   │   ├── projectIcons.ts     # Project icon mapping
│   │   ├── logger.ts           # Client-side logging
│   │   └── utils.ts            # Utility functions
│   │
│   ├── stores/                 # Zustand stores
│   │   └── uiStore.ts          # UI state (sidebar, modals, toasts)
│   │
│   └── pages/                  # Route pages (16 files)
│       ├── DashboardPage, ProjectsPage, ProjectPage
│       ├── BugsPage, FeaturesPage, PromptsPage
│       ├── ServicesPage, NotesPage, EmailServicePage
│       ├── LoginPage, NotFoundPage
│       ├── MonitoringPage, DockerPage, MetricsPage
│       ├── ServicesHealthPage, ProcessesPage
│
├── server/                     # Express Backend
│   ├── index.ts                # Server entry, route mounting
│   ├── routes/                 # API routes (7 files)
│   │   ├── health.ts           # GET /api/health
│   │   ├── intake.ts           # POST /api/intake/bugs, /api/intake/features
│   │   ├── intake-keys.ts      # CRUD /api/intake-keys
│   │   ├── services.ts         # GET/POST /api/services
│   │   ├── support.ts          # GET/POST /api/support
│   │   ├── email.ts            # Proxy to Email Service (port 3011)
│   │   └── dataprocessor.ts    # Proxy to DataProcessor
│   ├── services/               # Business logic (4 files)
│   │   ├── appwrite.ts         # Appwrite client
│   │   ├── serviceManager.ts   # Docker/Systemd management
│   │   ├── emailService.ts     # Email Service API client
│   │   └── deviceParser.ts     # User-agent parsing
│   ├── middleware/             # Middleware (2 files)
│   │   ├── auth.ts             # API key validation
│   │   └── errorHandler.ts     # Global error handler
│   ├── monitoring/             # Monitoring backend
│   │   ├── routes.ts           # Monitoring API routes
│   │   ├── collectors/         # Metric collectors
│   │   └── services/           # Monitoring business logic
│   └── utils/
│       └── logger.ts           # Winston logger
│
└── shared/                     # Shared code
    ├── types/                  # TypeScript types
    │   ├── index.ts            # All entity types
    │   ├── email.ts            # Email service types
    │   └── aiApi.ts            # AI API types
    └── constants/
        └── index.ts            # Collections, statuses, colors, query keys
```

### File Counts

| Directory | Files | Purpose |
|-----------|-------|---------|
| `src/client/` | ~93 | React frontend |
| `src/server/` | 15 | Express backend |
| `src/shared/` | 4 | Shared types/constants |
| `scripts/` | 8 | Database & deployment (8 archived) |
| **Total** | ~120 | Active source files |

## Database Collections

| Collection | Purpose | Key Fields |
|------------|---------|------------|
| `projects` | Project registry | name, status, techStack, isFavorite |
| `bugs` | Bug tracking | projectId, title, status, priority, source |
| `features` | Feature requests | projectId, title, status, priority, effort |
| `prompts` | AI prompts | projectId, title, content, versions |
| `services` | Service registry | name, type, status, port, healthUrl |
| `intake_keys` | External API keys | projectId, key, name, isActive |
| `tasks` | Project tasks | projectId, title, status, priority |
| `notes` | Project notes | projectId, title, content |
| `project_tabs` | Custom tab config | projectId, tabId, config |
| `activity_log` | Audit trail | entityType, entityId, action |

## API Endpoints

### External Intake (requires API key header)
```
POST /api/intake/bugs      # Submit bug from external app
POST /api/intake/features  # Submit feature from external app
```

### Service Management
```
GET  /api/services              # List all services
GET  /api/services/:id/health   # Check service health
POST /api/services/:id/restart  # Restart service
```

### Email Service (proxies to localhost:3011)
```
GET    /api/email/mailboxes     # List mailboxes
POST   /api/email/mailboxes     # Create mailbox
GET    /api/email/inbox         # List emails
POST   /api/email/send          # Send email
DELETE /api/email/inbox/:id     # Delete email
```

### DataProcessor Proxy
```
GET  /api/dataprocessor/*       # Proxy to DataProcessor API
POST /api/dataprocessor/*
```

### Health
```
GET /api/health                 # API health check
```

## Monitoring Feature

### Overview
System monitoring feature migrated from the Dashboard project. Provides real-time metrics collection, Docker container management, and service health tracking.

**Features:**
- Real-time system metrics (CPU, memory, disk, network)
- Docker container management (list, start, stop, restart)
- Service health tracking and notifications
- Process monitoring
- Database statistics and aggregation

### Monitoring API Routes

```
# System Metrics
GET  /api/monitoring/metrics              # Current system metrics

# Docker Container Management
GET  /api/monitoring/containers           # List all containers
POST /api/monitoring/containers/:id/start   # Start container (requires auth)
POST /api/monitoring/containers/:id/stop    # Stop container (requires auth)
POST /api/monitoring/containers/:id/restart # Restart container (requires auth)

# Service Health
GET  /api/monitoring/services             # Service health status
GET  /api/monitoring/notifications        # System notifications

# Process Monitoring
GET  /api/monitoring/processes            # Running process list

# Database Operations
GET  /api/monitoring/database/stats       # Database statistics
POST /api/monitoring/database/aggregate   # Trigger data aggregation (requires auth)
```

### Monitoring Frontend Routes

| Route | Purpose |
|-------|---------|
| `/monitoring` | Overview dashboard |
| `/monitoring/docker` | Docker container management |
| `/monitoring/services` | Service health status |
| `/monitoring/metrics` | Historical metrics charts |
| `/monitoring/processes` | Process list |

### Monitoring Key Files

```
src/
├── server/monitoring/          # Backend monitoring code
│   ├── routes.ts               # API route handlers
│   ├── collectors/             # Metric collectors
│   └── services/               # Business logic
│
├── client/features/monitoring/ # Frontend monitoring feature
│   ├── components/             # UI components
│   ├── hooks/                  # Data fetching hooks
│   └── pages/                  # Route pages

data/monitoring/monitoring.db   # SQLite database (development)
/app/data/monitoring/monitoring.db  # SQLite database (production/Docker)
```

### Monitoring Environment Variables

| Variable | Purpose |
|----------|---------|
| `MONITORING_DB_PATH` | Custom path for monitoring SQLite database |
| `SERVICE_CONTROL_KEY` | Required for container control routes (start/stop/restart) |

## Code Patterns

### State Management
- **TanStack Query**: All Appwrite data (server state)
- **Zustand**: UI state only (sidebar, modals, toasts)
- **Never mix**: Don't put server data in Zustand stores

### Feature Module Pattern
```
features/bugs/
├── components/
│   ├── BugList.tsx
│   ├── BugCard.tsx
│   ├── BugForm.tsx
│   └── BugFilters.tsx
├── hooks/
│   └── useBugs.ts      # TanStack Query hooks
└── index.ts            # Public exports
```

### Security Patterns
- **Command Execution**: Use `execFile` (not `exec`) to prevent injection
- **Input Validation**: Validate with regex before use
- **CORS**: Restrict origins in production
- **Body Size**: Limited to 1MB

### Toast Pattern
```typescript
const toastId = `toast-${Date.now()}-${Math.random().toString(36).slice(2, 9)}`
addToast({ id: toastId, type, title, message })
setTimeout(() => removeToast(toastId), duration)
```

## Environment Variables

```bash
# Appwrite
APPWRITE_ENDPOINT=https://backend.firefetch.org/v1
APPWRITE_PROJECT_ID=projecthub
APPWRITE_DATABASE_ID=projecthub_db
APPWRITE_API_KEY=<api-key>

# Frontend (Vite)
VITE_APPWRITE_ENDPOINT=https://backend.firefetch.org/v1
VITE_APPWRITE_PROJECT_ID=projecthub
VITE_APPWRITE_DATABASE_ID=projecthub_db

# Server
PORT=3010
NODE_ENV=production

# Email Service
EMAIL_SERVICE_URL=http://localhost:3011
EMAIL_SERVICE_API_KEY=<api-key>
```

## Adding New Features

### Frontend Feature
1. Create module in `src/client/features/<name>/`
2. Add `components/`, `hooks/`, `index.ts`
3. Create TanStack Query hooks for data
4. Export from `index.ts`
5. Add route in `router.tsx`
6. Update command palette if needed

### Backend Endpoint
1. Create route in `src/server/routes/<name>.ts`
2. Mount in `src/server/index.ts`
3. Add middleware (auth, validation) as needed
4. Update shared types if needed

## Related Services

| Service | Port | URL |
|---------|------|-----|
| ProjectHub | 3010 | hub.firefetch.org |
| Email Service | 3011 | mail.firefetch.org |
| DataProcessor | 3006 | dataprocessor.firefetch.org |
| Appwrite | 8090 | backend.firefetch.org |

## Recent Cleanup (Jan 2026)

### Components Removed
- Consolidated duplicate ErrorBoundary components (shared → components/ErrorBoundary.tsx)
- Removed ServiceStatusBadge.tsx (unused component from shared/)
- Removed BrandedLoading.tsx (unused component from email-service/)

### Code Cleanup
- Removed unused usePrefetchEmails hook
- Removed formatTimeAgo duplicate (now uses formatRelativeTime from lib/utils)
- Cleaned redirect-only routes from router.tsx (services, email-service, support)
- Removed unused Navigate import

### Navigation Cleanup
- Removed /services standalone page references (services accessed per-project only)
- Removed Services from navigation.ts SECONDARY_MOBILE_NAV_ITEMS
- Removed Services from CommandPalette navigation items
- Removed Services stat card and quick action from DashboardPage
- Removed unused useServices/useCheckServicesHealth imports from DashboardPage

### Types & Constants Removed
- Removed unused types: SavedView, SupportEmail, EmailAttachment interfaces
- Removed unused constants: COLLECTIONS.SAVED_VIEWS, COLLECTIONS.SUPPORT_EMAILS

### Scripts Archived
- Moved 8 migration scripts to scripts/archive/ (one-time setup scripts)

## Known Issues

See `TODO.md` for remaining items:
- Custom Admin Tabs partially implemented
- No test coverage
- Bundle size ~1MB (needs code splitting)
