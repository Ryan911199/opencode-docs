# FireChat

## Commands
- Run Dev: `flutter run -d chrome`
- Build Web: `flutter build web --release`
- Gen Code: `dart run build_runner build --delete-conflicting-outputs`
- Deploy: `docker compose up -d --build`

## Tech Stack
- **Frontend:** Flutter Web (Dart)
- **State:** Flutter Bloc, Freezed, GetIt/Injectable
- **Backend:** Appwrite (Auth, DB, Realtime)
- **Cache:** Hive

## Architecture
- **Clean Architecture:** `presentation/`, `domain/`, `data/` within feature folders.
- **Features:** `lib/features/` (auth, channels, messages, etc.)
- **Core:** `lib/core/` (network, router, theme)

## Guidelines
- Use BLoC pattern with Freezed events/states.
- Functional error handling with Dartz (Either).
- Dark theme default.
