# Research

AI-powered research platform running at research.firefetch.org

## Directory Structure

```
research/
├── server/                 # Node.js server
│   ├── server.js          # Entry point, HTTP setup
│   ├── config.js          # Configuration and constants
│   ├── index.html         # HTML structure (~130 lines)
│   ├── styles.css         # Extracted CSS (~700 lines)
│   ├── app.js             # Client-side JavaScript (~290 lines)
│   ├── routes/
│   │   └── api.js         # API route handlers
│   ├── services/
│   │   ├── jobs.js        # Job queue logic
│   │   └── projects.js    # Project listing
│   └── utils/
│       └── helpers.js     # Utility functions
└── projects/              # Research project outputs
```

## Key Files

| File | Purpose |
|------|---------|
| `server/server.js` | Entry point, HTTP setup, static file serving |
| `server/config.js` | Configuration constants, MIME types, CORS settings |
| `server/routes/api.js` | API endpoint handlers (/api/projects, /api/jobs, etc.) |
| `server/services/jobs.js` | Job queue management, research execution |
| `server/services/projects.js` | Project listing and metadata |
| `server/utils/helpers.js` | Shared utilities (parseBody, createSlug, jsonResponse) |
| `server/index.html` | Frontend HTML structure |
| `server/styles.css` | Frontend CSS styles |
| `server/app.js` | Frontend JavaScript application |

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects` | List all research projects |
| GET | `/api/stats` | Get statistics (project counts, job status) |
| GET | `/api/jobs` | List all jobs in queue |
| POST | `/api/research` | Start new research job |
| GET | `/api/jobs/:id` | Get specific job status |
| DELETE | `/api/jobs/:id` | Cancel/remove a job |

## Common Tasks

### Add API endpoint
Edit `server/routes/api.js` - add a new route handler in the `handleApiRoutes` function.

### Modify UI
- HTML structure: Edit `server/index.html`
- Styles: Edit `server/styles.css`
- Behavior: Edit `server/app.js`

### Change job logic
Edit `server/services/jobs.js` - modify `executeResearch()` or `processQueue()`.

### Add configuration
Edit `server/config.js` - add new constants.

### Add utility function
Edit `server/utils/helpers.js` - add new exported function.

## Service Management

```bash
# Check server syntax
node --check server/server.js

# Start server (development)
node server/server.js

# Service status
systemctl --user status research
```

## Configuration

Environment variables (or defaults in config.js):
- `PORT` - Server port (default: 8847)
- `RESEARCH_DIR` - Projects directory (default: /home/ubuntu/ai/research/projects)
- `JOBS_FILE` - Jobs persistence file (default: /home/ubuntu/ai/research/.research-jobs.json)

## Credentials

Service credentials are stored in `/home/ubuntu/ai/.credentials/credentials.txt`. Read this file when you need to configure external services or manage infrastructure.
