# Research

## Commands
- Start Server: `node server/server.js`
- Check Syntax: `node --check server/server.js`
- Service Status: `systemctl --user status research`

## Tech Stack
- Node.js (Server)
- HTML/CSS/JS (Vanilla Client)
- Express.js (API)

## Architecture
- **Server:** `server/server.js`
- **Routes:** `server/routes/`
- **Services:** `server/services/` (Jobs, Projects)
- **Client:** `server/index.html`, `server/app.js`

## Guidelines
- Service runs at `research.firefetch.org` (Port 8847).
- Credentials in `/home/ubuntu/ai/.credentials/credentials.txt`.
- Jobs stored in JSON file.
