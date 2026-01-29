# Flutter CUI - Claude Code Guide

## Project Overview

Flutter CUI is a cross-platform UI for Claude Code that allows users to:
- Control Claude Code remotely from mobile, desktop, or web
- Monitor agent sessions in real-time
- Provide input and tool approvals when needed
- Manage multiple sessions across devices

**Key Problem Solved**: Claude Code does not run on mobile devices. This app connects to a computer running Claude Code via a bridge server, enabling remote control.

## Architecture

```
Flutter App (iOS/Android/macOS/Windows/Linux/Web)
         │
         │ WebSocket + HTTPS
         ▼
Bridge Server (Node.js/TypeScript/Fastify)
         │
         │ SDK Integration
         ▼
Claude Code SDK (@anthropic-ai/claude-code)
```

### Components

1. **Flutter App** (`app/`): Cross-platform client with real-time streaming UI
2. **Bridge Server** (`server/`): Node.js server that wraps Claude Code SDK
3. **Shared Protocol** (`shared/`): TypeScript definitions shared between components

## Directory Structure

```
flutter_cui/
├── app/                          # Flutter application
│   ├── lib/
│   │   ├── main.dart            # Entry point
│   │   ├── app.dart             # Root widget with MaterialApp.router
│   │   ├── core/
│   │   │   ├── connection/      # WebSocket client, connection state
│   │   │   ├── routing/         # go_router configuration
│   │   │   └── theme/           # Light/dark themes with Material 3
│   │   └── features/
│   │       ├── auth/            # Server connection page
│   │       ├── sessions/        # Session list and management
│   │       ├── chat/            # Chat/terminal interface
│   │       ├── files/           # Remote file browser (planned)
│   │       └── settings/        # App settings
│   ├── pubspec.yaml
│   └── analysis_options.yaml    # Strict linting rules
│
├── server/                       # Bridge server
│   ├── src/
│   │   ├── index.ts             # Entry point, Fastify setup
│   │   ├── routes/              # HTTP endpoints
│   │   ├── services/
│   │   │   ├── claude-code.ts   # Claude Code SDK integration
│   │   │   ├── session-store.ts # Session state management
│   │   │   └── file-system.ts   # Sandboxed file access
│   │   ├── websocket/
│   │   │   └── handler.ts       # WebSocket message handling
│   │   └── utils/
│   │       └── logger.ts        # Pino logger configuration
│   ├── package.json
│   └── tsconfig.json
│
└── shared/
    └── protocol/
        └── messages.ts          # Message type definitions
```

## Key Patterns and Technologies

### Flutter App

- **State Management**: Riverpod (flutter_riverpod)
  - Use `StateProvider` for simple values
  - Use `StateNotifierProvider` for complex state with methods
  - Use `.family` modifier for parameterized providers

- **Routing**: go_router with redirect guards based on connection state

- **WebSocket**: web_socket_channel with automatic reconnection

- **Code Generation**: freezed + json_serializable for models
  - Run `flutter pub run build_runner build` after model changes
  - Generated files: `*.g.dart`, `*.freezed.dart`

### Server

- **Framework**: Fastify with WebSocket plugin
- **Validation**: Zod schemas for message validation
- **Events**: EventEmitter for session/streaming updates
- **Logging**: Pino with pino-pretty for development

## Development Commands

### Flutter App

```bash
cd app

# Install dependencies
flutter pub get

# Generate code (after model changes)
flutter pub run build_runner build

# Watch for changes during development
flutter pub run build_runner watch

# Run app
flutter run                    # Default device
flutter run -d chrome          # Web
flutter run -d macos           # macOS
flutter run -d linux           # Linux

# Run tests
flutter test

# Check for issues
flutter analyze
```

### Server

```bash
cd server

# Install dependencies
npm install

# Development (with hot reload)
npm run dev

# Build for production
npm run build

# Run production build
npm start

# Type check
npm run typecheck

# Lint
npm run lint
```

## Code Style Guidelines

### Dart/Flutter

- Use single quotes for strings: `'text'`
- Prefer `const` constructors where possible
- Use `final` for local variables
- Follow feature-first organization: `features/<name>/{data,domain,presentation}/`
- Keep widgets small and focused
- Use descriptive provider names with `Provider` suffix
- Document public APIs with `///` comments

### TypeScript

- Use strict mode (`strict: true` in tsconfig)
- Validate all external input with Zod
- Use type-safe event emitters
- Prefer async/await over raw promises
- Use descriptive error messages

## Protocol Overview

### Client to Server Messages

| Type | Description |
|------|-------------|
| `auth` | Authenticate with token |
| `ping` | Keep-alive heartbeat |
| `session.list` | Get all sessions |
| `session.create` | Start new session with prompt |
| `session.messages` | Get message history |
| `session.input` | Send user input |
| `session.approve` | Approve/deny tool use |
| `session.abort` | Cancel running session |
| `files.list` | List directory contents |
| `files.read` | Read file content |

### Server to Client Messages

| Type | Description |
|------|-------------|
| `auth.success` | Authentication successful |
| `auth.failed` | Authentication failed |
| `session.list` | Session list response |
| `session.created` | New session created |
| `session.updated` | Session state changed |
| `session.output` | Complete message received |
| `session.stream_start` | Streaming message started |
| `session.stream_delta` | Streaming content chunk |
| `session.stream_end` | Streaming complete |
| `session.approval_required` | Tool needs approval |
| `session.input_required` | User input needed |

## Testing

### Flutter App

```bash
cd app
flutter test                          # All tests
flutter test test/unit/               # Unit tests only
flutter test test/widget/             # Widget tests only
flutter test --coverage               # With coverage report
```

### Server

```bash
cd server
npm test                              # All tests
npm run test:coverage                 # With coverage
```

## Important Notes

1. **SDK Integration**: The Claude Code SDK integration in `server/src/services/claude-code.ts` is a placeholder. Complete integration depends on the SDK's API.

2. **Authentication**: Token-based auth is required. The server generates a token on startup displayed in the console.

3. **TLS**: For remote access, use a tunnel service (Cloudflare Tunnel, Tailscale) or configure TLS.

4. **File Access**: The file browser only allows access to directories associated with active sessions.

## Common Tasks

### Adding a New Feature

1. Create feature folder: `app/lib/features/<name>/`
2. Add data models in `data/models/`
3. Add providers in `data/providers/`
4. Add pages in `presentation/pages/`
5. Add widgets in `presentation/widgets/`
6. Register route in `core/routing/app_router.dart`

### Adding a New Message Type

1. Add TypeScript interface in `shared/protocol/messages.ts`
2. Add Zod schema in `server/src/websocket/handler.ts`
3. Add handler case in `handleMessage()`
4. Add Dart model if needed in app
5. Add handler in appropriate provider

### Debugging WebSocket

- Enable `debugLogDiagnostics: true` in router config
- Check Fastify logs for incoming messages
- Use browser dev tools for WebSocket inspection
- Add logging to `ConnectionManager._onMessage()`

## Dependencies

### Flutter Key Packages

- `flutter_riverpod` - State management
- `go_router` - Declarative routing
- `web_socket_channel` - WebSocket client
- `dio` - HTTP client
- `freezed` - Immutable models with unions
- `flutter_markdown` - Markdown rendering

### Server Key Packages

- `fastify` - Web framework
- `@fastify/websocket` - WebSocket support
- `@anthropic-ai/claude-code` - Claude Code SDK
- `zod` - Schema validation
- `nanoid` - ID generation
- `pino` - Structured logging
