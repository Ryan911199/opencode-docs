# AGENTS.md - CareApp (Breath Tracker)

> Guidelines for AI agents working in this Flutter/Dart codebase.

## Project Overview

**Breath Tracker** is a Flutter health tracking app with breathing exercises, medication tracking, and session history. Uses Riverpod for state management and **Appwrite** for cloud persistence (with local JSON fallback).

**Tech Stack:** Flutter 3.x, Dart 3.10+, Riverpod 3.x, Appwrite SDK, path_provider, Google Fonts, Lucide Icons

**Location:** `/home/ubuntu/ai/CareApp/`

---

## Server Infrastructure

This project runs on the **firefetch.org** server (158.69.200.84). Key infrastructure details:

### Available Services

| Service | Port | URL | Purpose |
|---------|------|-----|---------|
| Appwrite | 8090 | https://backend.firefetch.org | Backend-as-a-Service |
| Traefik | 80 | - | Reverse proxy for all services |
| Dozzle | 3100 | https://logs.firefetch.org | Docker log viewer |

### Credentials Access

Credentials are stored in `/home/ubuntu/ai/.credentials/credentials.txt`. **Never expose these in logs or commits.**

Key credentials for this project:
- `APPWRITE_ENDPOINT` - Backend API endpoint
- `APPWRITE_CONSOLE_EMAIL` / `APPWRITE_CONSOLE_PASSWORD` - Console login

---

## Appwrite Backend Integration

### Appwrite Console Access

| Setting | Value |
|---------|-------|
| **Console URL** | https://backend.firefetch.org/console |
| **API Endpoint** | https://backend.firefetch.org/v1 |
| **Email** | *(see credentials.txt)* |
| **Password** | *(see credentials.txt)* |

### Appwrite CLI (v12.0.1)

The Appwrite CLI is installed globally at `/usr/local/bin/appwrite`.

#### Initial Setup (One-time)

```bash
# Login to Appwrite (interactive - will prompt for email/password)
appwrite login

# Or set endpoint first
appwrite client --endpoint https://backend.firefetch.org/v1
appwrite login
```

#### Project Initialization

```bash
# Initialize a new Appwrite project in current directory
appwrite init project

# This creates appwrite.json with project configuration
```

#### Common CLI Commands

| Command | Purpose |
|---------|---------|
| `appwrite whoami` | Check current logged-in user |
| `appwrite projects list` | List all projects |
| `appwrite databases list` | List databases in current project |
| `appwrite health get` | Check Appwrite server health |

#### Database Management (CLI)

```bash
# Create a new database
appwrite databases create --databaseId "careapp_db" --name "CareApp Database"

# Create a collection
appwrite databases create-collection \
  --databaseId "careapp_db" \
  --collectionId "sessions" \
  --name "Breathing Sessions"

# Create attributes
appwrite databases create-string-attribute \
  --databaseId "careapp_db" \
  --collectionId "sessions" \
  --key "userId" \
  --size 255 \
  --required true

appwrite databases create-datetime-attribute \
  --databaseId "careapp_db" \
  --collectionId "sessions" \
  --key "timestamp" \
  --required true

appwrite databases create-integer-attribute \
  --databaseId "careapp_db" \
  --collectionId "sessions" \
  --key "duration" \
  --required true

# Create an index
appwrite databases create-index \
  --databaseId "careapp_db" \
  --collectionId "sessions" \
  --key "userId_idx" \
  --type "key" \
  --attributes '["userId"]'
```

#### Push/Pull Configuration

```bash
# Pull existing project configuration
appwrite pull all

# Push local configuration to Appwrite
appwrite push all

# Push specific resources
appwrite push collections
appwrite push functions
appwrite push buckets
```

### Flutter SDK Integration

#### 1. Install Appwrite SDK

```bash
flutter pub add appwrite
```

#### 2. Create Appwrite Service

Create `lib/services/appwrite_service.dart`:

```dart
import 'package:appwrite/appwrite.dart';

class AppwriteService {
  static final AppwriteService _instance = AppwriteService._internal();
  factory AppwriteService() => _instance;
  AppwriteService._internal();

  late final Client client;
  late final Databases databases;
  late final Account account;

  // Configuration - update after creating project
  static const String endpoint = 'https://backend.firefetch.org/v1';
  static const String projectId = 'YOUR_PROJECT_ID';  // UPDATE THIS
  static const String databaseId = 'careapp_db';       // UPDATE THIS

  void initialize() {
    client = Client()
      .setEndpoint(endpoint)
      .setProject(projectId);
    
    databases = Databases(client);
    account = Account(client);
  }

  // Health check
  Future<bool> checkHealth() async {
    try {
      final response = await client.call(HttpMethod.get, path: '/health');
      return response.statusCode == 200;
    } catch (e) {
      return false;
    }
  }
}
```

#### 3. Create Project in Console

1. Open https://backend.firefetch.org/console
2. Click "Create Project"
3. Name: "CareApp" or "Breath Tracker"
4. Copy the **Project ID** and update `appwrite_service.dart`

#### 4. Create Database & Collections

**Option A: Via Console (Recommended for initial setup)**
1. Go to Databases → Create Database
2. Create collections with attributes as needed

**Option B: Via CLI (Scriptable)**
```bash
# See "Database Management (CLI)" section above
```

#### 5. Set Permissions

For each collection, set permissions in Console:
- **Any** (for public read/write) - development only
- **Users** (for authenticated users)
- **Team** (for team-based access)

### Example: Syncing Breathing Sessions

```dart
// In your provider or service
Future<void> syncSession(BreathSession session) async {
  final appwrite = AppwriteService();
  
  await appwrite.databases.createDocument(
    databaseId: AppwriteService.databaseId,
    collectionId: 'sessions',
    documentId: ID.unique(),
    data: session.toJson(),
  );
}

Future<List<BreathSession>> loadSessions(String userId) async {
  final appwrite = AppwriteService();
  
  final response = await appwrite.databases.listDocuments(
    databaseId: AppwriteService.databaseId,
    collectionId: 'sessions',
    queries: [
      Query.equal('userId', userId),
      Query.orderDesc('timestamp'),
      Query.limit(100),
    ],
  );
  
  return response.documents
    .map((doc) => BreathSession.fromJson(doc.data))
    .toList();
}
```

### CareApp Appwrite Configuration (ACTIVE)

This project is now integrated with Appwrite. Here are the actual configuration values:

| Setting | Value |
|---------|-------|
| **Project ID** | `careapp` |
| **Database ID** | `careapp_db` |
| **Sessions Collection** | `sessions` |
| **Medications Collection** | `medications` |

#### Sessions Collection Schema

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `sessionId` | integer | Yes | Unique session identifier |
| `timestamp` | string | Yes | Session date/time (format: "M/d/yyyy, h:mm:ss a") |
| `avgInterval` | string | Yes | Average breath interval (seconds) |
| `minInterval` | string | Yes | Shortest breath interval (seconds) |
| `maxInterval` | string | Yes | Longest breath interval (seconds) |
| `bpm` | string | Yes | Breaths per minute |
| `breathCount` | integer | Yes | Total number of breaths |
| `duration` | string | Yes | Session duration (format: "Xm XXs") |
| `intervals` | string | Yes | JSON array of interval data |
| `spo2` | string | Yes | Blood oxygen saturation |
| `bbp` | string | Yes | Blood pressure reading |
| `temperature` | string | No | Body temperature (default: "--") |
| `heartRate` | string | No | Heart rate (default: "--") |

#### Medications Collection Schema

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Medication name |
| `dosage` | string | Yes | Dosage information |
| `frequency` | integer | Yes | Frequency in milliseconds |
| `lastTaken` | string | No | ISO datetime of last dose |
| `logs` | string | No | JSON array of dose timestamps |

#### Key Files

- **Appwrite Service:** `lib/features/shared/services/appwrite_service.dart`
- **History Provider:** `lib/features/history/history_provider.dart` (uses Appwrite)
- **Medication Provider:** `lib/features/medication/medication_provider.dart` (uses Appwrite)
- **Local Fallback:** `lib/features/shared/services/persistence_service.dart`

#### Data Flow

1. **Primary:** Data is saved to Appwrite cloud database
2. **Fallback:** If Appwrite fails, data is saved locally to JSON files
3. **Migration:** On first load, local data is automatically migrated to Appwrite

### Other Appwrite Projects (Reference)

| Project | Project ID | Database ID | Notes |
|---------|------------|-------------|-------|
| CareApp | `careapp` | `careapp_db` | **This project** - 2 collections |
| Casino | `casino` | `casino_db` | 10 collections, 208 attributes |
| ProjectHub | `projecthub` | - | Backend management |
| Dashboard | `firefetch-dashboard` | `dashboard` | Server monitoring |

See `/home/ubuntu/ai/casino/AGENTS.md` for a comprehensive Appwrite integration example.

---

## Build & Run Commands

| Command | Purpose |
|---------|---------|
| `flutter pub get` | Install dependencies |
| `flutter analyze` | Run static analysis/linting |
| `flutter run` | Run on connected device/emulator |
| `flutter run -d chrome` | Run on web (Chrome) |
| `flutter run -d macos` | Run on macOS desktop |
| `flutter build apk` | Build Android APK |
| `flutter build ios` | Build iOS app |
| `flutter build web` | Build for web deployment |

## Testing Commands

| Command | Purpose |
|---------|---------|
| `flutter test` | Run all tests |
| `flutter test test/widget_test.dart` | Run single test file |
| `flutter test --name "test description"` | Run test by name pattern |
| `flutter test --plain-name "exact name"` | Run test by exact name |
| `flutter test test/unit/ -r expanded` | Run directory with verbose output |

**Note:** Test directory structure should mirror `lib/` (e.g., `test/features/breathing/`).

## Project Structure

```
lib/
├── main.dart                    # App entry point, ProviderScope wrapper
├── features/                    # Feature-based modules
│   ├── breathing/               # Breathing tracker feature
│   │   ├── breathing_provider.dart
│   │   └── breathing_view.dart
│   ├── history/                 # Session history feature
│   ├── home/                    # Navigation/home screen
│   ├── medication/              # Medication tracking
│   │   └── models/              # Feature-specific models
│   └── shared/                  # Cross-feature code
│       ├── models/              # Shared data models
│       └── services/            # Business logic services
├── theme/
│   └── app_theme.dart           # Colors, typography, ThemeData
└── utils/                       # Utility functions
```

## Code Style Guidelines

### File Naming
- Use `snake_case.dart` for all files
- Views: `*_view.dart` or `*_screen.dart`
- Providers: `*_provider.dart`
- Models: singular noun (e.g., `medication.dart`, `session.dart`)

### Import Organization
Order imports as follows, with blank lines between groups:
```dart
import 'dart:async';
import 'dart:convert';

import 'package:breath_tracker/features/shared/models/session.dart';
import 'package:breath_tracker/theme/app_theme.dart';

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
```

1. `dart:` core libraries (alphabetical)
2. `package:breath_tracker/` local imports (alphabetical)
3. External packages (alphabetical)

**Always use package imports**, not relative imports.

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Classes | PascalCase | `BreathingView`, `MedicationNotifier` |
| Files | snake_case | `breathing_view.dart` |
| Variables/Methods | camelCase | `elapsedTime`, `loadSessions()` |
| Private members | _camelCase | `_timer`, `_startTimeRef` |
| Constants | camelCase | `slate50`, `purple600` |
| Providers | camelCaseProvider | `breathingProvider`, `historyProvider` |
| Enums | PascalCase/camelCase | `enum AppTab { breathing, medication }` |

### Widget Patterns

Use `ConsumerWidget` for stateless, `ConsumerStatefulWidget` for stateful:
```dart
class BreathingView extends ConsumerWidget {
  const BreathingView({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(breathingProvider);
    return Container();
  }
}
```

Private helper widgets use underscore prefix:
```dart
class _BreathButton extends StatelessWidget { ... }
```

### State Management (Riverpod)

**Synchronous state** - use `Notifier`:
```dart
class BreathingNotifier extends Notifier<BreathingState> {
  @override
  BreathingState build() => const BreathingState();
  
  void start() { state = state.copyWith(isActive: true); }
}

final breathingProvider = NotifierProvider<BreathingNotifier, BreathingState>(
  BreathingNotifier.new,
);
```

**Async state** - use `AsyncNotifier`:
```dart
class HistoryNotifier extends AsyncNotifier<List<BreathSession>> {
  @override
  Future<List<BreathSession>> build() async {
    return _persistence.loadSessions();
  }
}

final historyProvider = AsyncNotifierProvider<HistoryNotifier, List<BreathSession>>(
  HistoryNotifier.new,
);
```

### Model Pattern

Immutable classes with `copyWith`, JSON serialization:
```dart
class BreathSession {
  final int id;
  final String timestamp;

  BreathSession({required this.id, required this.timestamp});

  factory BreathSession.fromJson(Map<String, dynamic> json) => BreathSession(
    id: json['id'] as int,
    timestamp: json['timestamp'] as String,
  );

  Map<String, dynamic> toJson() => {'id': id, 'timestamp': timestamp};

  BreathSession copyWith({int? id, String? timestamp}) => BreathSession(
    id: id ?? this.id,
    timestamp: timestamp ?? this.timestamp,
  );
}
```

### Error Handling

- Use try-catch for I/O operations (file, network)
- Return fallback data on errors, don't crash
- Use `print()` for debug logging (will be stripped in release)

```dart
Future<List<BreathSession>> loadSessions() async {
  try {
    final file = await _getFile(_sessionFile);
    if (!await file.exists()) return _getDefaultSessions();
    final contents = await file.readAsString();
    return jsonDecode(contents).map((j) => BreathSession.fromJson(j)).toList();
  } catch (e) {
    print('Error loading sessions: $e');
    return _getDefaultSessions();
  }
}
```

### Theme & Colors

Colors defined in `lib/theme/app_theme.dart` using Tailwind-style naming:
```dart
class AppColors {
  static const Color slate50 = Color(0xFFF8FAFC);
  static const Color slate100 = Color(0xFFF1F5F9);
  static const Color purple600 = Color(0xFF9333EA);
}
```

### UI Styling Conventions

- Border radius: `BorderRadius.circular(16)` or `24` for cards
- Padding: 16px or 24px consistently
- Shadows: `BoxShadow` with low alpha (0.05)
- Borders: `Border.all(color: AppColors.slate100)`

## Linting

Uses `flutter_lints` package. Run `flutter analyze` before committing.

Key rules enforced:
- Prefer `const` constructors
- Avoid `print` in production (use sparingly for debug)
- Prefer single quotes for strings
- Use trailing commas for better formatting

## Adding New Features

1. Create feature directory: `lib/features/new_feature/`
2. Add provider: `new_feature_provider.dart`
3. Add view: `new_feature_view.dart`
4. Add models if needed: `models/new_model.dart`
5. Register in navigation (home_screen.dart)
6. Add persistence methods to `PersistenceService` if needed

---

## Deployment Options

### Option 1: Web Deployment (Docker + Traefik)

1. **Build for web:**
   ```bash
   flutter build web --release
   ```

2. **Create Dockerfile:**
   ```dockerfile
   FROM nginx:alpine
   COPY build/web /usr/share/nginx/html
   EXPOSE 80
   ```

3. **Create docker-compose.yml:**
   ```yaml
   version: '3.8'
   services:
     careapp:
       build: .
       restart: unless-stopped
       labels:
         - "traefik.enable=true"
         - "traefik.http.routers.careapp.rule=Host(`careapp.firefetch.org`)"
         - "traefik.http.routers.careapp.entrypoints=websecure"
         - "traefik.http.routers.careapp.tls.certresolver=letsencrypt"
       networks:
         - traefik-net
   
   networks:
     traefik-net:
       external: true
   ```

4. **Create Traefik config** at `/home/ubuntu/ai/infrastructure/traefik/config/careapp.yml`:
   ```yaml
   http:
     routers:
       careapp:
         rule: "Host(`careapp.firefetch.org`)"
         service: careapp
         entryPoints:
           - websecure
         tls:
           certResolver: letsencrypt
     services:
       careapp:
         loadBalancer:
           servers:
             - url: "http://localhost:PORT"
   ```

5. **Add DNS record** in Cloudflare (CNAME to tunnel)

6. **Deploy:**
   ```bash
   docker compose up -d --build
   ```

### Option 2: Mobile Deployment

```bash
# Android APK
flutter build apk --release

# Android App Bundle (for Play Store)
flutter build appbundle --release

# iOS (requires macOS)
flutter build ios --release
```

### Port Assignment

When deploying, check `/home/ubuntu/ai/memories/port-registry.md` for available ports. Current available range: 3014-3019, 3026+

---

## Project Registry

To add this project to the server's project registry:

```bash
# Edit /home/ubuntu/ai/memories/project-registry.json
# Add entry for CareApp with path, port, URL, and status
```

---

## Useful Scripts

Server-wide scripts available at `/home/ubuntu/ai/scripts/`:

| Script | Purpose |
|--------|---------|
| `quick-status.sh` | Quick server status check |
| `check-services-health.sh` | Health check all services |
| `check-disk-space.sh` | Disk usage report |

---

## Troubleshooting

### Appwrite Connection Issues

```bash
# Check Appwrite health
curl https://backend.firefetch.org/v1/health

# Check if Appwrite containers are running
docker ps | grep appwrite

# View Appwrite logs
docker logs appwrite -f --tail 100
```

### Flutter Build Issues

```bash
# Clean and rebuild
flutter clean && flutter pub get

# Check for outdated packages
flutter pub outdated

# Upgrade packages
flutter pub upgrade
```

### Common Appwrite Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `401 Unauthorized` | Invalid/expired session | Re-authenticate or check API key |
| `404 Not Found` | Wrong project/database/collection ID | Verify IDs in console |
| `403 Forbidden` | Permission denied | Check collection permissions |
| `Network Error` | Can't reach endpoint | Check endpoint URL, server status |
