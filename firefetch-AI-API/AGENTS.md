# firefetch-AI-API - AI Agent Instructions

**Location:** `/home/ubuntu/ai/firefetch-AI-API/`  
**Type:** API Service  
**Port:** 3012  
**URL:** https://api.firefetch.org/claudeagent  
**Status:** MVP - December 2025

## Project Overview

firefetch-AI-API is a standalone AI-powered API service that provides prompt generation and AI completion capabilities. It's designed to be consumed by multiple applications (ProjectHub, Walmart Dashboard, etc.) through a unified API.

## Quick Reference

### Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js 20 |
| Framework | Express.js 4 |
| Language | TypeScript 5 |
| AI | Claude Agent SDK (uses Claude Code CLI auth) |
| Database | Appwrite (self-hosted) |
| Deployment | Docker + Traefik |

### Commands

```bash
# Development
npm run dev          # Start dev server with hot reload

# Build
npm run build        # Compile TypeScript

# Production
npm start            # Run compiled code

# Database
npm run db:setup     # Create Appwrite collections

# API Keys
npx tsx scripts/generate-api-key.ts <appName>  # Generate API key for an app
```

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/claudeagent/generate` | POST | Generic AI completion |
| `/claudeagent/generate/models` | GET | List available models |
| `/claudeagent/prompts/bug` | POST | Generate bug fix prompt |
| `/claudeagent/prompts/feature` | POST | Generate feature implementation prompt |

## Architecture

### Directory Structure

```
firefetch-AI-API/
├── src/
│   ├── index.ts              # Express app entry point
│   ├── config/
│   │   └── index.ts          # Environment configuration
│   ├── routes/
│   │   ├── index.ts          # Route aggregator
│   │   ├── health.ts         # Health check endpoint
│   │   ├── generate.ts       # Generic AI generation
│   │   └── prompts.ts        # Bug/feature prompt generation
│   ├── services/
│   │   ├── aiService.ts      # Anthropic Claude SDK wrapper
│   │   └── appwrite.ts       # Database operations
│   ├── middleware/
│   │   ├── auth.ts           # API key validation
│   │   └── errorHandler.ts   # Error handling
│   ├── types/
│   │   └── index.ts          # TypeScript types
│   └── utils/
│       └── logger.ts         # Winston logger
├── scripts/
│   ├── setup-db.ts           # Database setup
│   └── generate-api-key.ts   # API key generation
├── Dockerfile
├── docker-compose.yml
└── package.json
```

## Database Collections

### api_keys
Stores API keys for consuming applications.

| Field | Type | Description |
|-------|------|-------------|
| appName | string | Name of the consuming app |
| keyHash | string | SHA-256 hash of the API key |
| keyPrefix | string | First 12 chars for identification |
| permissions | string[] | Allowed endpoints |
| rateLimit | integer | Requests per minute |
| dailyLimit | integer | Requests per day |
| usageCount | integer | Total requests made |
| isActive | boolean | Enable/disable key |
| lastUsed | datetime | Last usage timestamp |

### usage_logs
Tracks API usage for analytics and billing.

| Field | Type | Description |
|-------|------|-------------|
| apiKeyId | string | Reference to api_keys |
| appName | string | Denormalized app name |
| endpoint | string | Which endpoint was called |
| model | string | AI model used |
| inputTokens | integer | Tokens in request |
| outputTokens | integer | Tokens in response |
| totalTokens | integer | Total tokens |
| costUsd | float | Calculated cost |
| durationMs | integer | Request duration |
| success | boolean | Request succeeded |
| errorMessage | string | Error if failed |

## API Usage

### Authentication

All endpoints (except `/health`) require an API key:

```bash
Authorization: Bearer ffai_<key>
```

### Generate Bug Fix Prompt

```bash
POST /claudeagent/prompts/bug
Content-Type: application/json
Authorization: Bearer <api-key>

{
  "bug": {
    "title": "Login button not responding",
    "description": "Users report the login button doesn't work on mobile",
    "priority": "high",
    "status": "open",
    "labels": ["mobile", "auth"],
    "deviceInfo": {
      "os": "iOS",
      "browser": "Safari",
      "device": "mobile"
    }
  },
  "project": {
    "name": "MyApp",
    "techStack": ["React", "TypeScript", "Express"],
    "serverPath": "/home/ubuntu/ai/myapp"
  },
  "codeContext": [
    {
      "filePath": "src/components/LoginButton.tsx",
      "content": "// relevant code here",
      "language": "typescript"
    }
  ]
}
```

### Generate Feature Implementation Prompt

```bash
POST /claudeagent/prompts/feature
Content-Type: application/json
Authorization: Bearer <api-key>

{
  "feature": {
    "title": "Add dark mode toggle",
    "description": "Users should be able to switch between light and dark themes",
    "priority": "medium",
    "effort": "medium"
  },
  "project": {
    "name": "MyApp",
    "techStack": ["React", "TypeScript", "Tailwind"]
  }
}
```

### Generic AI Completion

```bash
POST /claudeagent/generate
Content-Type: application/json
Authorization: Bearer <api-key>

{
  "prompt": "Explain how React hooks work",
  "systemPrompt": "You are a helpful coding assistant",
  "model": "claude-sonnet-4-5-20250514",
  "maxTokens": 1024,
  "temperature": 0.7
}
```

## Environment Variables

```bash
# Server
PORT=3012
NODE_ENV=production

# Appwrite
APPWRITE_ENDPOINT=https://backend.firefetch.org/v1
APPWRITE_PROJECT_ID=firefetch_ai
APPWRITE_DATABASE_ID=firefetch_ai_db
APPWRITE_API_KEY=...

# AI (use short model names for Claude Agent SDK)
DEFAULT_MODEL=claude-sonnet-4-5
```

**Note:** This service uses the Claude Agent SDK which leverages the existing Claude Code CLI authentication. No separate Anthropic API key is required. If authentication expires, run `claude /login` on the host to refresh credentials.

## Deployment

### Docker

```bash
# Build and run
docker compose up -d --build

# View logs
docker logs -f firefetch-ai-api
```

### Manual

```bash
npm run build
NODE_ENV=production npm start
```

## Consuming Apps

| App | API Key Prefix | Permissions |
|-----|----------------|-------------|
| ProjectHub | ffai_ph_... | generate, prompts/bug, prompts/feature |
| Walmart Dashboard | ffai_wd_... | generate, prompts/bug, prompts/feature |

## Future Enhancements

- [ ] Chat interface with session persistence
- [ ] AI-powered bug/feature creation from natural language
- [ ] Server diagnostics and log analysis
- [ ] Rate limiting enforcement
- [ ] Usage dashboard
- [ ] Multiple AI model support (OpenAI, etc.)

## Related Projects

- **ProjectHub** (`/home/ubuntu/ai/ProjectHub/`) - Primary consumer
- **Appwrite** (`/home/ubuntu/ai/backend/`) - Database backend
