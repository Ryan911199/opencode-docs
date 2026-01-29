# Email Service - AI Agent Instructions

**Location:** `/home/ubuntu/ai/emailServer/`  
**Type:** Backend Service  
**API Port:** 3011  
**SMTP Port:** 25 (2526 for dev)  
**SMTP Relay Port:** 587 (authenticated relay)  
**URL:** `mail.firefetch.org`  
**Status:** Production Ready

## Project Overview

Standalone multi-tenant email service providing SMTP receiving, SMTP relay (authenticated), DKIM-signed sending, REST API, and webhook delivery. Uses Appwrite for storage and integrates with ProjectHub for administration.

## Architecture Summary

```
                    ┌─────────────────────────────────────────────────────────┐
                    │                    Email Service                         │
                    │                                                          │
  Inbound Email ───►│  SMTP Server ──► Parser ──► Storage ──► Webhook Queue   │
                    │     :25           │           │              │           │
                    │                   ▼           │              ▼           │
                    │              Attachments ◄────┘         Dispatcher       │
                    │                   │                          │           │
                    │                   ▼                          ▼           │
                    │              Filesystem              External Services   │
                    │                                                          │
  SMTP Relay ──────►│  Relay Server ──► Auth ──► Sender                       │
  (Appwrite, etc)   │     :587                      │                          │
                    │                               ▼                          │
  API Requests ────►│  REST API ──► Auth ──► Routes                           │
                    │    :3011                  │                              │
                    │                           ▼                              │
                    │                      Sender ──► DKIM ──► Direct/Relay   │──► Outbound
                    │                                                          │
                    │                      Cleanup Job (every 6h)              │
                    │                           │                              │
                    │                           ▼                              │
                    │                    Expired Emails                        │
                    └─────────────────────────────────────────────────────────┘
                                               │
                                               ▼
                                          Appwrite DB
                                   (mailboxes, emails, api_keys,
                                    webhook_queue, audit_logs, attachments)
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | TypeScript |
| Runtime | Node.js 20+ |
| API Framework | Express.js |
| SMTP Server | smtp-server |
| Email Parsing | mailparser |
| Email Sending | nodemailer |
| Database | Appwrite (dedicated `email-service` project) |
| Attachments | Appwrite Storage (30MB limit) |
| Full-Text Search | Meilisearch (optional) |

## Directory Structure

```
src/
├── index.ts              # Main entry - orchestrates SMTP, API, webhooks, cleanup
├── config.ts             # Configuration loader (settings.json + env vars + logger)
├── cleanup.ts            # Scheduled cleanup job (expired emails, soft-deleted, orphaned attachments)
│
├── shared/               # Shared utilities
│   ├── index.ts          # Barrel exports
│   ├── validation.ts     # Email validation (isValidEmail)
│   └── appwrite-client.ts # Appwrite client factory
│
├── smtp/                 # SMTP Servers
│   ├── server.ts         # Inbound SMTP server (port 25), domain validation
│   ├── handler.ts        # Email processing pipeline for inbound
│   ├── relay-server.ts   # SMTP relay server (port 587), authenticated outbound
│   └── relay-auth.ts     # Relay authentication and configuration
│
├── sender/               # Outbound Email
│   ├── index.ts          # Send orchestrator (only export: sendEmail)
│   ├── dkim.ts           # DKIM signing (RSA-SHA256)
│   ├── direct.ts         # Direct MX delivery with retries
│   └── relay.ts          # Gmail SMTP relay fallback
│
├── parser/               # Email Parsing
│   ├── index.ts          # mailparser wrapper (parseEmail, createAttachmentMetadata)
│   └── attachments.ts    # Extraction, validation, sanitization
│
├── api/                  # REST API
│   ├── index.ts          # Express app factory (createApp, startApiServer)
│   ├── middleware/
│   │   ├── auth.ts       # API key authentication (authenticate, requirePermission)
│   │   ├── errorHandler.ts # ApiError class, global error handler
│   │   └── rateLimit.ts  # Per-API-key rate limiting
│   └── routes/
│       ├── health.ts     # GET /api/health
│       ├── send.ts       # POST /api/send
│       ├── inbox.ts      # GET/DELETE /api/inbox
│       ├── attachments.ts # GET /api/attachments/:id/:file
│       └── mailboxes.ts  # Full CRUD /api/mailboxes
│
├── storage/              # Data Layer
│   ├── appwrite.ts       # Appwrite CRUD (mailboxes, emails, apiKeys, webhookQueue)
│   └── attachments.ts    # Filesystem attachment storage
│
├── webhooks/             # Webhook Delivery
│   ├── dispatcher.ts     # HTTP dispatch with HMAC-SHA256 signing
│   └── processor.ts      # Queue processor with exponential backoff
│
├── scheduler/            # Scheduled Email Processing
│   ├── index.ts          # Barrel exports
│   └── processor.ts      # Background job for scheduled email delivery
│
├── search/               # Full-Text Search (Meilisearch)
│   ├── index.ts          # Barrel exports
│   ├── meilisearch.ts    # Meilisearch HTTP client (singleton)
│   └── indexer.ts        # Email indexing, reindex, sync
│
└── types/                # TypeScript Types
    ├── api.ts            # ApiKey, AuthenticatedRequest, HealthResponse
    ├── email.ts          # Attachment, ParsedEmail, Email, SendEmailRequest
    ├── mailbox.ts        # Mailbox, WebhookPayload, WebhookQueueItem
    └── index.ts          # Barrel exports
```

## Commands

```bash
# Development
npm run dev              # Start with hot reload (tsx watch)
npm run build            # Compile TypeScript to dist/
npm run start            # Start production from dist/

# Database
npm run db:setup         # Create Appwrite database + collections
npm run db:create-key    # Generate new API key

# Utilities
npm run cleanup          # Manual cleanup run (supports --dry-run)
                         # - Removes expired emails
                         # - Permanently deletes soft-deleted emails after 30 days
                         # - Cleans up orphaned attachments in Appwrite Storage
npm run search:reindex   # Reindex all emails in Meilisearch
                         # Options: --clear, --mailbox <addr>, --dry-run, --batch-size <n>
```

## API Endpoints

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/api/health` | GET | No | Service status, queue depth |
| `/api/send` | POST | Yes | Send email (DKIM signed) |
| `/api/inbox` | GET | Yes | List emails (offset or cursor pagination) |
| `/api/inbox/:id` | GET | Yes | Get single email |
| `/api/inbox/:id` | DELETE | Yes | Delete email + attachments |
| `/api/inbox/bulk/delete` | POST | Admin | Bulk delete emails (10x rate limit) |
| `/api/inbox/bulk/update` | POST | Yes | Bulk update emails (isRead, tags, archivedAt) |
| `/api/attachments/:id/:file` | GET | Yes | Download attachment |
| `/api/mailboxes` | GET | Yes | List all mailboxes |
| `/api/mailboxes/:id` | GET | Yes | Get single mailbox |
| `/api/mailboxes` | POST | Admin | Create mailbox |
| `/api/mailboxes/:id` | PUT | Admin | Update mailbox |
| `/api/mailboxes/:id` | DELETE | Admin | Delete mailbox + emails |
| `/api/mailboxes/:id/stats` | GET | Yes | Mailbox statistics |
| `/api/mailboxes/:id/purge` | POST | Admin | Delete all emails in mailbox |
| `/api/inbox/:id` | PATCH | Yes | Update email (tags, read status, archive) |
| `/api/inbox/:id/restore` | POST | Yes | Restore soft-deleted email |
| `/api/inbox/:id/permanent` | DELETE | Admin | Hard delete email (permanent) |
| `/api/inbox/search` | GET | Yes | Search emails (full-text) |
| `/api/inbox/stats` | GET | Yes | Email statistics |
| `/api/inbox/thread/:threadId` | GET | Yes | Get email thread |
| `/api/inbox/:id/forward` | POST | Yes | Forward email |
| `/api/inbox/:id/reply` | POST | Yes | Reply to email |
| `/api/inbox/:id/move` | POST | Yes | Move email to folder |
| `/api/inbox/:id/label` | POST | Yes | Add/remove labels from email |
| `/api/labels` | GET | Yes | List labels for a mailbox |
| `/api/labels/:id` | GET | Yes | Get single label |
| `/api/labels` | POST | Admin | Create user label |
| `/api/labels/:id` | PUT | Admin | Update label |
| `/api/labels/:id` | DELETE | Admin | Delete user label |
| `/api/templates` | GET | Yes | List all templates |
| `/api/templates/:id` | GET | Yes | Get template by ID or name |
| `/api/templates` | POST | Admin | Create template |
| `/api/templates/:id` | PUT | Admin | Update template |
| `/api/templates/:id` | DELETE | Admin | Delete template |
| `/api/send/template` | POST | Yes | Send email using template |
| `/api/scheduled` | GET | Yes | List scheduled emails |
| `/api/scheduled/:id` | GET | Yes | Get scheduled email details |
| `/api/scheduled/:id` | DELETE | Yes | Cancel pending scheduled email |

### Bulk Delete Endpoint

The `/api/inbox/bulk/delete` endpoint supports two modes:

**By IDs (max 100):**
```json
POST /api/inbox/bulk/delete
{ "ids": ["email-id-1", "email-id-2", ...] }
```

**By Filter (max 500):**
```json
POST /api/inbox/bulk/delete
{
  "filter": {
    "mailbox": "reports@firefetch.org",
    "olderThan": "2024-01-01"
  }
}
```

Bulk endpoints have 10x the normal rate limit. Note: Bulk delete uses **soft delete** - emails are marked as deleted and permanently removed after 30 days.

### Bulk Update Endpoint

The `/api/inbox/bulk/update` endpoint updates multiple emails at once:

```json
POST /api/inbox/bulk/update
{
  "ids": ["email-id-1", "email-id-2", ...],
  "updates": {
    "isRead": true,
    "tags": ["important", "reviewed"],
    "archivedAt": "2026-01-14T00:00:00Z"
  }
}
```

**Allowed update fields:**
- `isRead` (boolean) - Mark as read/unread
- `tags` (string[]) - Replace tags array
- `archivedAt` (ISO date string | null) - Archive/unarchive

**Response:**
```json
{
  "success": true,
  "updated": 5,
  "failed": 0,
  "errors": []
}
```

Maximum 100 emails per request. Requires `read` or `admin` permission.

### Cursor-Based Pagination

The `GET /api/inbox` endpoint supports both offset-based and cursor-based pagination. Cursor-based pagination is more efficient for large datasets and provides stable results when data changes.

**Offset-based (default):**
```
GET /api/inbox?limit=50&offset=100
```

**Cursor-based:**
```
GET /api/inbox?limit=50&cursor=<base64-encoded-cursor>
```

**First request (no cursor):**
```json
GET /api/inbox?limit=50

Response:
{
  "emails": [...],
  "total": 1000,
  "limit": 50,
  "offset": 0,
  "sort": "receivedAt",
  "order": "desc"
}
```

**Subsequent requests with cursor:**
```json
GET /api/inbox?limit=50&cursor=eyJpZCI6Imxhc3QtaWQiLCJyZWNlaXZlZEF0IjoiMjAyNi0wMS0xM1QxMjowMDowMFoifQ==

Response:
{
  "emails": [...],
  "nextCursor": "eyJpZCI6Im5leHQtaWQiLCJyZWNlaXZlZEF0IjoiMjAyNi0wMS0xM1QxMTowMDowMFoifQ==",
  "hasMore": true,
  "limit": 50
}
```

**Notes:**
- `cursor` and `offset` are mutually exclusive - using both returns a 400 error
- Cursor is a base64-encoded JSON object containing `id` and `receivedAt`
- When `hasMore` is false, `nextCursor` will be null
- Cursor pagination always sorts by `receivedAt` descending

## Features

### Email Threading
Emails are automatically threaded using standard email headers:
- `threadId` - Unique thread identifier (derived from Message-ID or generated)
- `inReplyTo` - Message-ID of the email being replied to
- `references` - Chain of Message-IDs in the conversation

Use `GET /api/inbox/thread/:threadId` to retrieve all emails in a thread.

### Soft Delete & Archive
Emails support soft deletion and archiving:
- `deletedAt` - Timestamp when email was soft-deleted (null if active)
- `archivedAt` - Timestamp when email was archived (null if active)
- Soft-deleted emails are automatically **permanently removed after 30 days**
- Use `POST /api/inbox/:id/restore` to restore soft-deleted emails
- Use `DELETE /api/inbox/:id/permanent` for immediate permanent deletion (admin only)

### Tags & Read Status
- `tags` - Array of string tags for organization
- `isRead` - Boolean read/unread status
- Update via `PATCH /api/inbox/:id`

### Audit Logging
All significant actions are logged to the `audit_logs` collection:
- Email creation, updates, deletion
- Mailbox changes
- API key usage
- Authentication events

### Email Templates
Templates allow reusable email content with variable substitution:
- Variables use `{{variableName}}` syntax (e.g., `{{name}}`, `{{orderNumber}}`)
- Variables are auto-extracted from subject and body content
- Templates can have HTML and/or plain text bodies
- Create templates via `POST /api/templates` (admin only)
- Send with templates via `POST /api/send/template`

**Example template creation:**
```json
POST /api/templates
{
  "name": "welcome",
  "subject": "Welcome to {{company}}, {{name}}!",
  "bodyHtml": "<h1>Hello {{name}}</h1><p>Welcome to {{company}}!</p>",
  "bodyText": "Hello {{name}}, Welcome to {{company}}!",
  "description": "Welcome email for new users"
}
```

**Example sending with template:**
```json
POST /api/send/template
{
  "templateId": "welcome",
  "to": ["user@example.com"],
  "variables": {
    "name": "John",
    "company": "Acme Inc"
  }
}
```

### Scheduled Emails
Schedule emails for future delivery by adding `scheduledAt` to the send request:
- `scheduledAt` - ISO 8601 timestamp (must be 1 minute to 30 days in the future)
- Returns 202 Accepted with `scheduledId` instead of sending immediately
- Background processor checks every minute for due emails
- Uses optimistic locking to prevent duplicate sends in multi-instance deployments

**Example scheduling an email:**
```json
POST /api/send
{
  "from": "reports@firefetch.org",
  "to": ["user@example.com"],
  "subject": "Weekly Report",
  "bodyText": "Here is your weekly report...",
  "scheduledAt": "2026-01-15T09:00:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "scheduled": true,
  "scheduledId": "abc123",
  "scheduledAt": "2026-01-15T09:00:00.000Z"
}
```

**Managing scheduled emails:**
- `GET /api/scheduled` - List all scheduled emails (filter by `?status=pending|sent|failed|cancelled`)
- `GET /api/scheduled/:id` - Get details including full email data
- `DELETE /api/scheduled/:id` - Cancel a pending scheduled email

### Full-Text Search (Meilisearch)
Optional full-text search powered by Meilisearch:
- Searches across subject, body, from, to, and cc fields
- Supports filtering by mailbox, read status, attachments, tags, direction, date range
- Falls back to basic in-memory search when Meilisearch is unavailable
- Emails are automatically indexed on creation and removed on deletion

**Search endpoint:** `GET /api/inbox/search`

**Query parameters:**
- `q` or `query` - Search query (required for Meilisearch)
- `mailbox` - Filter by mailbox address
- `from`, `to` - Filter by sender/recipient
- `direction` - Filter by 'inbound' or 'outbound'
- `isRead` - Filter by read status ('true' or 'false')
- `hasAttachments` - Filter by attachment presence
- `tags` - Filter by tags (can be array)
- `dateFrom`, `dateTo` - Filter by date range (ISO 8601)
- `sort` - Sort field (receivedAt, subject, from)
- `order` - Sort order (asc, desc)
- `limit`, `offset` - Pagination

**Response includes:**
- `hits` - Search results (Meilisearch) or `emails` (basic)
- `processingTimeMs` - Search time
- `estimatedTotalHits` - Total matches
- `facets` - Facet distribution
- `engine` - 'meilisearch' or 'basic'

**Reindex command:**
```bash
npm run search:reindex              # Reindex all emails
npm run search:reindex --clear      # Clear index first
npm run search:reindex --mailbox reports@firefetch.org  # Specific mailbox
npm run search:reindex --dry-run    # Preview without indexing
```

## Appwrite Database

**Project:** `email-service` (dedicated Appwrite project)  
**Database:** `email_service`

| Collection | Purpose |
|------------|---------|
| `mailboxes` | Email address configurations |
| `emails` | Inbound/outbound email records |
| `api_keys` | Service authentication |
| `webhook_queue` | Pending webhook deliveries |
| `audit_logs` | Action audit trail |
| `attachments` | Attachment metadata (files in Appwrite Storage, 30MB limit) |
| `templates` | Email templates with variable substitution |
| `scheduled_emails` | Scheduled emails pending future delivery |

## Email Flow

### Inbound (SMTP Port 25)
1. `smtp/server.ts` receives connection, validates recipient domain (@firefetch.org)
2. `smtp/handler.ts` finds matching mailbox (or catch-all)
3. `parser/index.ts` parses raw email with mailparser
4. `storage/attachments.ts` saves attachments to filesystem
5. `storage/appwrite.ts` stores email record
6. `webhooks/processor.ts` queues webhook if enabled

### Outbound (API)
1. `api/routes/send.ts` validates request + permissions
2. `sender/index.ts` orchestrates sending
3. `sender/dkim.ts` signs message
4. `sender/direct.ts` attempts MX delivery (retries: 2)
5. `sender/relay.ts` falls back to Gmail if direct fails
6. `storage/appwrite.ts` stores sent email record

### SMTP Relay (Port 587 - for services like Appwrite)
1. `smtp/relay-server.ts` receives connection, requires SMTP AUTH
2. `smtp/relay-auth.ts` validates credentials against env vars
3. Authenticated clients can send to ANY domain (not just firefetch.org)
4. `sender/index.ts` handles delivery with DKIM signing
5. Emails are NOT stored in database (skipStorage: true)

## Configuration

### Environment Variables
```bash
# Appwrite (dedicated email-service project)
APPWRITE_ENDPOINT=https://backend.firefetch.org/v1
APPWRITE_PROJECT_ID=email-service
APPWRITE_API_KEY=<key>
APPWRITE_DATABASE_ID=email_service

# Gmail Relay (fallback for direct delivery failures)
RELAY_EMAIL=reports@firefetch.org
RELAY_PASSWORD=<app-password>

# SMTP Relay Server (for services like Appwrite to send through us)
SMTP_RELAY_ENABLED=true
SMTP_RELAY_PORT=587
SMTP_RELAY_USERNAME=relay
SMTP_RELAY_PASSWORD=<secure-password>

# Meilisearch (optional full-text search)
MEILISEARCH_ENABLED=true
MEILISEARCH_URL=http://localhost:7700
MEILISEARCH_API_KEY=<master-key>
MEILISEARCH_INDEX=emails

# General
NODE_ENV=production
LOG_LEVEL=info
API_PORT=3011
SMTP_PORT=25
```

### config/settings.json
Controls DKIM, relay settings, storage paths, webhook retry policy, cleanup intervals.

## Webhook Integration

Consuming services receive POST requests with HMAC-SHA256 signatures:

```json
{
  "event": "email.received",
  "timestamp": "2025-12-27T12:00:00Z",
  "mailbox": { "id": "...", "address": "reports@firefetch.org" },
  "email": { "id": "...", "from": "...", "subject": "...", "attachments": [...] }
}
```

**Signature Verification:**
```typescript
const expected = crypto.createHmac('sha256', secret)
  .update(timestamp + '.' + JSON.stringify(body))
  .digest('hex');
```

**Retry Policy:** 1min, 5min, 15min, 1hr (max 5 attempts)

## Related Projects

| Project | Path | Integration |
|---------|------|-------------|
| DataProcessor | `/home/ubuntu/ai/DataProcessor/` | Receives webhooks, sends via API |
| ProjectHub | `/home/ubuntu/ai/ProjectHub/` | Email admin UI (planned) |
| Appwrite | `/home/ubuntu/ai/backend/` | Database backend |

## Security

- API key authentication (SHA-256 hashed storage)
- DKIM signing for all outbound emails
- HMAC-SHA256 webhook signatures
- Filename sanitization for attachments
- Per-API-key rate limiting
- Input validation on all routes

## Deployment

```bash
# Docker
docker compose up -d --build

# Systemd
sudo systemctl enable email-service
sudo systemctl start email-service
```

Health check: `GET http://localhost:3011/api/health`

## DNS Requirements (CRITICAL)

The `mail.firefetch.org` DNS record **MUST** be proxied through Cloudflare (orange cloud enabled). 

**Why:** The email server runs behind a Cloudflare tunnel. Direct IP access bypasses SSL termination and causes "service unavailable" errors.

**Check DNS status:**
```bash
./scripts/check-dns.sh
```

**Fix DNS issues:**
```bash
./scripts/check-dns.sh --fix
```

**Manual fix via Cloudflare API:**
```bash
# List records
curl -X GET "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records?name=mail.firefetch.org" \
  -H "Authorization: Bearer $API_TOKEN"

# Enable proxy
curl -X PATCH "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $API_TOKEN" \
  -d '{"proxied": true}'
```

## Credentials

- Service credentials: `/home/ubuntu/ai/.credentials/credentials.txt`
- DKIM keys: `config/dkim/` (private.key, public.key)

## Common Tasks

### Create API Key
```bash
npm run db:create-key
# Follow prompts for name, permissions, mailbox restrictions
```

### Send Test Email
```bash
curl -X POST http://localhost:3011/api/send \
  -H "Authorization: Bearer <key>" \
  -H "Content-Type: application/json" \
  -d '{"from":"reports@firefetch.org","to":["test@example.com"],"subject":"Test","bodyText":"Hello"}'
```

### Check Service Health
```bash
curl http://localhost:3011/api/health
```

### Configure Appwrite to Use SMTP Relay

In Appwrite console or `docker-compose.yml`:

```yaml
# Appwrite SMTP Configuration
_APP_SMTP_HOST=mail.firefetch.org
_APP_SMTP_PORT=587
_APP_SMTP_SECURE=tls
_APP_SMTP_USERNAME=relay
_APP_SMTP_PASSWORD=<your-relay-password>
```

Or via Appwrite Console:
1. Go to Settings > SMTP
2. Set Host: `mail.firefetch.org`
3. Set Port: `587`
4. Set Security: `TLS`
5. Set Username: `relay`
6. Set Password: `<your-relay-password>`

### Test SMTP Relay

```bash
# Using swaks (Swiss Army Knife for SMTP)
swaks --to test@example.com \
      --from noreply@firefetch.org \
      --server mail.firefetch.org:587 \
      --auth LOGIN \
      --auth-user relay \
      --auth-password <password> \
      --tls-optional \
      --body "Test relay email"

# Using telnet (manual)
telnet mail.firefetch.org 587
EHLO test
AUTH LOGIN
# (base64 encoded username)
# (base64 encoded password)
MAIL FROM:<noreply@firefetch.org>
RCPT TO:<test@example.com>
DATA
Subject: Test
Test message
.
QUIT
```

---

*Last updated: January 2026*
