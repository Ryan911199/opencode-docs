# Web Terminal - AI Agent Context

**Location:** `/home/ubuntu/ai/webTerminal/`
**Purpose:** Web-based terminal access to the server using xterm.js
**Port:** 3060
**URL:** https://term.firefetch.org

## Tech Stack

- **Backend:** Node.js + Express + WebSocket (ws) + node-pty
- **Frontend:** xterm.js + TypeScript + Vite
- **Deployment:** Docker + Traefik

## Project Structure

```
webTerminal/
├── src/
│   ├── server/
│   │   └── index.ts          # Express + WebSocket server with PTY
│   └── client/
│       └── main.ts           # xterm.js frontend
├── public/
│   └── terminal.svg          # Favicon
├── index.html                # Main HTML file
├── package.json
├── tsconfig.json
├── tsconfig.server.json
├── vite.config.ts
├── Dockerfile
├── docker-compose.yml
├── .env                      # Configuration (not in git)
└── .env.example              # Example configuration
```

## Key Features

1. **Password Authentication** - Simple password-based login
2. **Session Management** - HTTP-only cookies with configurable timeout
3. **WebSocket PTY** - Real-time terminal via node-pty
4. **Auto-reconnect** - Exponential backoff reconnection
5. **Responsive UI** - Works on mobile and desktop

## Configuration

Environment variables in `.env`:

| Variable | Default | Description |
|----------|---------|-------------|
| PORT | 3060 | Server port |
| HOST | 127.0.0.1 | Bind address |
| AUTH_PASSWORD | changeme | Login password |
| AUTH_SECRET | (random) | Session signing key |
| SESSION_TIMEOUT_HOURS | 24 | Session duration |
| SHELL | /bin/bash | Shell to spawn |

## Development

```bash
# Install dependencies
npm install

# Run development server (frontend + backend)
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Deployment

```bash
# Build and start with Docker
docker compose up -d --build

# View logs
docker logs -f web-terminal

# Restart
docker compose restart
```

## Security Considerations

1. **Password Protection** - Change AUTH_PASSWORD in production
2. **HTTPS Only** - Traefik handles SSL termination
3. **Session Cookies** - HTTP-only, secure, same-site strict
4. **Localhost Binding** - Server binds to 127.0.0.1, accessed via Traefik

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/health | GET | Health check |
| /api/login | POST | Authenticate with password |
| /api/logout | POST | End session |
| /api/auth/status | GET | Check if authenticated |
| /ws | WebSocket | Terminal connection |

## WebSocket Protocol

Messages are JSON with a `type` field:

**Client → Server:**
- `{ type: 'input', data: string }` - Terminal input
- `{ type: 'resize', cols: number, rows: number }` - Terminal resize

**Server → Client:**
- `{ type: 'output', data: string }` - Terminal output
- `{ type: 'exit', exitCode: number, signal: number }` - Process exited
- `{ type: 'error', message: string }` - Error message
