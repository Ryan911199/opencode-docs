# OpenCode Documentation Archive

This repository contains all OpenCode-specific documentation from the AI Homebase server.

## Contents

- **AGENTS.md** - OpenCode agent instructions and workspace rules
- **memories/** - Project registry, port registry, and user preferences
- **Individual project AGENTS.md files** - Project-specific AI context

## Structure

```
opencode-docs/
├── AGENTS.md                    # Main OpenCode workspace rules
├── memories/
│   ├── project-registry.json    # Active project inventory
│   ├── port-registry.md         # Infrastructure port reference
│   └── user-preferences.md      # User context for AI agents
└── [project-name]/
    ├── AGENTS.md               # Project-specific AI context
    └── CLAUDE.md               # Legacy Claude context (if exists)
```

## Usage

When setting up a new server:
1. Clone this repo to `/home/ubuntu/ai/opencode-docs`
2. Copy `AGENTS.md` to `/home/ubuntu/ai/AGENTS.md`
3. Copy `memories/` to `/home/ubuntu/ai/memories/`
4. Copy project-specific AGENTS.md files to their respective project directories

## Last Updated

January 2026
