# Dashboard

## Commands
- Run Dev: `npm run dev`
- Build: `npm run build`
- Start: `npm run start`

## Tech Stack
- Next.js 14 (App Router)
- React, Tailwind CSS
- SQLite (Database)
- Docker Integration

## Architecture
- **API:** `src/app/api/` (Next.js API routes)
- **Database:** `src/lib/database/` (SQLite operations, split by domain)
- **Collectors:** `src/lib/collectors/` (Metrics collection modules)
- **UI:** `src/components/` (React components)

## Guidelines
- Use `src/lib/database/` modules for DB operations.
- Use `src/lib/collectors/` for metric collection logic.
- UI updates via WebSocket.
- Database persistence is periodic.
