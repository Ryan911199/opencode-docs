# firefetch-AI-API

## Commands
- Run Dev: `npm run dev`
- Build: `npm run build`
- Start: `npm start`
- DB Setup: `npm run db:setup`
- Generate Key: `npx tsx scripts/generate-api-key.ts <appName>`

## Tech Stack
- Node.js 20, Express 4, TypeScript 5
- Claude Agent SDK
- Appwrite (Database)
- Docker

## Architecture
- **Entry:** `src/index.ts`
- **Routes:** `src/routes/` (health, generate, prompts)
- **Services:** `src/services/` (AI, Appwrite)
- **Middleware:** `src/middleware/` (Auth, Error)

## Guidelines
- Requires `ffai_` API key.
- Uses Claude Agent SDK (host auth).
- Database stores API keys and usage logs.
