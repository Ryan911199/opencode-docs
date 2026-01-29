# ProjectHub

## Commands
- Run Dev (Full): `npm run dev`
- Run Client: `npm run dev:client`
- Run Server: `npm run dev:server`
- Build: `npm run build`
- Deploy: `./scripts/deploy.sh`
- DB Setup: `npm run db:setup`

## Tech Stack
- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS 4, TanStack Query, Zustand, React Router 7
- **Backend:** Express.js, TypeScript
- **Database:** Appwrite (self-hosted)
- **Deployment:** Docker + Traefik

## Architecture
- **Client:** `src/client/` (Features in `src/client/features/`)
- **Server:** `src/server/` (Routes in `src/server/routes/`)
- **Shared:** `src/shared/` (Types and constants)
- **State:** TanStack Query for server state, Zustand for UI state.

## Guidelines
- Never mix server data in Zustand stores.
- Use `execFile` for command execution.
- Validate inputs with regex.
- Feature module pattern: `components/`, `hooks/`, `index.ts`.
