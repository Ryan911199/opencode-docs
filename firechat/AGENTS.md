# FireChat - AI Agent Instructions

**Location:** `/home/ubuntu/ai/firechat/`
**Type:** Flutter Web Messaging Application
**Backend:** Appwrite (https://backend.firefetch.org/v1)
**Domain:** chat.firefetch.org
**Status:** Deployed

## Project Overview

FireChat is a real-time messaging application built with Flutter for web, designed to scale to mobile and desktop platforms. It features public channels, direct messages, group chats, and a comprehensive notification system with offline support.

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Flutter | 3.38+ | UI Framework |
| Dart | 3.10+ | Programming Language |
| Appwrite | 12.0.0 | Backend (Auth, Database, Storage, Realtime) |
| Flutter Bloc | 8.1.3 | State Management |
| go_router | 13.0.0 | Navigation |
| get_it + injectable | 7.6.4 / 2.3.2 | Dependency Injection |
| freezed | 2.4.5 | Immutable Models |
| Hive | 2.2.3 | Local Caching |
| dartz | 0.10.1 | Functional Error Handling |

## Architecture

This project follows **Clean Architecture** with a modular feature-based structure:

```
lib/
├── core/                    # Shared infrastructure
│   ├── bloc/               # Global BLoC observer
│   ├── cache/              # Caching system (Hive-based)
│   ├── config/             # App configuration, DI setup
│   ├── errors/             # Failures, exceptions, error handling
│   ├── extensions/         # Dart extensions
│   ├── network/            # Appwrite client, connectivity
│   ├── router/             # Navigation routes, guards
│   ├── services/           # Push notifications, handlers
│   ├── theme/              # Colors, typography, theme data
│   └── utils/              # Debouncer, throttler, helpers
├── features/               # Feature modules (self-contained)
│   ├── auth/              # Authentication
│   ├── channels/          # Public/private channels
│   ├── direct_messages/   # 1-on-1 messaging
│   ├── group_chats/       # Group conversations
│   ├── home/              # App shell, navigation
│   ├── messages/          # Shared message components
│   ├── notifications/     # Notification system
│   ├── settings/          # User preferences
│   └── user_directory/    # User search, profiles
└── shared/                 # Shared widgets
    └── widgets/           # Reusable UI components
```

### Layer Responsibilities

| Layer | Location | Purpose |
|-------|----------|---------|
| Presentation | `presentation/` | UI, Bloc/Cubit, Pages, Widgets |
| Domain | `domain/` | Entities, Use Cases, Repository Interfaces |
| Data | `data/` | Models, Datasources, Repository Implementations |

## Feature Modules

### auth
Authentication with email/password, anonymous access support.

| Layer | Files |
|-------|-------|
| Data | `auth_remote_datasource.dart`, `auth_local_datasource.dart`, `user_model.dart`, `auth_repository_impl.dart` |
| Domain | `user.dart`, `auth_repository.dart`, `login.dart`, `register.dart`, `logout.dart`, `get_current_user.dart` |
| Presentation | `auth_bloc.dart`, `login_page.dart`, `register_page.dart`, `splash_page.dart`, `auth_form.dart` |

### channels
Public and private channel messaging.

| Layer | Files |
|-------|-------|
| Data | `channel_remote_datasource.dart`, `channel_model.dart`, `channel_member_model.dart`, `channel_repository_impl.dart` |
| Domain | `channel.dart`, `channel_member.dart`, `channel_repository.dart`, `get_channels.dart`, `get_channel.dart`, `create_channel.dart`, `join_channel.dart`, `leave_channel.dart` |
| Presentation | `channel_list_bloc.dart`, `channel_detail_bloc.dart`, `channel_list_page.dart`, `channel_detail_page.dart`, `channel_tile.dart`, `channel_header.dart`, `create_channel_dialog.dart` |

### direct_messages
One-on-one private messaging.

| Layer | Files |
|-------|-------|
| Data | `dm_remote_datasource.dart`, `conversation_model.dart`, `dm_repository_impl.dart` |
| Domain | `conversation.dart`, `dm_repository.dart`, `get_conversations.dart`, `get_conversation.dart`, `create_conversation.dart`, `get_or_create_dm.dart` |
| Presentation | `dm_list_bloc.dart`, `dm_detail_bloc.dart`, `dm_list_page.dart`, `dm_detail_page.dart`, `conversation_tile.dart`, `new_dm_dialog.dart` |

### group_chats
Group conversation management.

| Layer | Files |
|-------|-------|
| Data | `group_remote_datasource.dart`, `group_model.dart`, `group_repository_impl.dart` |
| Domain | `group.dart`, `group_repository.dart`, `get_groups.dart`, `get_group.dart`, `create_group.dart`, `add_member.dart`, `remove_member.dart`, `update_group.dart`, `leave_group.dart`, `get_group_members.dart` |
| Presentation | `group_list_bloc.dart`, `group_detail_bloc.dart`, `group_list_page.dart`, `group_detail_page.dart`, `group_settings_page.dart`, `group_tile.dart`, `create_group_dialog.dart`, `member_list.dart` |

### messages
Shared message components used across channels, DMs, and groups.

| Layer | Files |
|-------|-------|
| Data | `message_remote_datasource.dart`, `message_local_datasource.dart`, `message_model.dart`, `read_receipt_model.dart`, `message_repository_impl.dart` |
| Domain | `message.dart`, `read_receipt.dart`, `typing_indicator.dart`, `message_repository.dart`, `get_messages.dart`, `send_message.dart`, `edit_message.dart`, `delete_message.dart`, `react_to_message.dart`, `mark_as_read.dart`, `set_typing.dart` |
| Presentation | `message_bloc.dart`, `typing_bloc.dart`, `message_list.dart`, `message_bubble.dart`, `text_message.dart`, `image_message.dart`, `system_message.dart`, `message_input.dart`, `message_reactions.dart`, `typing_indicator.dart`, `read_receipt_indicator.dart` |

### notifications
In-app and push notification system.

| Layer | Files |
|-------|-------|
| Data | `notification_remote_datasource.dart`, `notification_local_datasource.dart`, `notification_settings_remote_datasource.dart`, `notification_settings_local_datasource.dart`, `notification_model.dart`, `notification_settings_model.dart`, `notification_repository_impl.dart`, `notification_settings_repository_impl.dart` |
| Domain | `app_notification.dart`, `notification_settings.dart`, `notification_repository.dart`, `notification_settings_repository.dart`, `get_notifications.dart`, `get_unread_count.dart`, `mark_notification_read.dart`, `mark_all_read.dart`, `delete_notification.dart`, `clear_all_notifications.dart`, `get_notification_settings.dart`, `update_notification_settings.dart`, `mute_channel.dart`, `unmute_channel.dart`, `mute_conversation.dart`, `unmute_conversation.dart` |
| Presentation | `notification_bloc.dart`, `notification_settings_bloc.dart`, `notification_center_page.dart`, `notification_settings_page.dart`, `notification_tile.dart`, `notification_badge.dart`, `notification_icon.dart`, `notification_toggle.dart`, `notification_permission_prompt.dart`, `mute_duration_picker.dart` |

### user_directory
User search and profile management.

| Layer | Files |
|-------|-------|
| Data | `user_remote_datasource.dart`, `user_profile_model.dart`, `user_repository_impl.dart` |
| Domain | `user_profile.dart`, `user_repository.dart`, `search_users.dart`, `get_user_profile.dart`, `update_presence.dart`, `get_suggested_users.dart` |
| Presentation | `user_search_bloc.dart`, `presence_bloc.dart`, `user_directory_page.dart`, `user_profile_page.dart`, `user_tile.dart`, `user_search_bar.dart`, `presence_indicator.dart`, `user_avatar.dart` |

### settings
Application and user settings.

| Layer | Files |
|-------|-------|
| Data | `settings_local_datasource.dart`, `app_settings_model.dart`, `settings_repository_impl.dart` |
| Domain | `app_settings.dart`, `settings_repository.dart`, `get_settings.dart`, `update_settings.dart` |
| Presentation | `settings_bloc.dart`, `settings_page.dart`, `profile_edit_page.dart`, `theme_selection_page.dart`, `settings_tile.dart`, `theme_preview_card.dart` |

### admin
Superadmin panel for system management.

| Layer | Files |
|-------|-------|
| Data | `admin_remote_datasource.dart`, `admin_channel_model.dart`, `moderated_message_model.dart`, `system_settings_model.dart`, `audit_log_model.dart`, `announcement_model.dart` |
| Domain | `system_stats.dart`, `admin_channel.dart`, `moderated_message.dart`, `system_settings.dart`, `audit_log.dart`, `announcement.dart` |
| Presentation | `admin_panel_page.dart` (7 tabs), `admin_dashboard_page.dart`, `account_management_page.dart`, `channel_management_page.dart`, `message_moderation_page.dart`, `announcement_page.dart`, `audit_log_page.dart`, `system_settings_page.dart` |

**Admin Panel Tabs:**
1. **Dashboard** - System statistics, user counts, activity feed
2. **Users** - User management, role changes, search, delete
3. **Channels** - Channel management, member management, delete
4. **Messages** - Message moderation, bulk delete, export
5. **Announcements** - System-wide announcements (create, edit, toggle, delete)
6. **Audit Log** - Admin action history with filtering
7. **Settings** - System configuration

## Core Infrastructure

### Configuration
- `app_config.dart` - Appwrite endpoints, collection IDs, app settings
- `injection.dart` - get_it/injectable DI setup
- `injection.config.dart` - Generated DI configuration

### Caching
- `cache_manager.dart` - Hive-based cache management
- `cache_config.dart` - Cache TTL and size settings
- `cache_keys.dart` - Cache key constants
- `offline_queue.dart` - Offline action queue
- `memory_cache.dart` - In-memory LRU cache

### Error Handling
- `failures.dart` - Failure types (ServerFailure, AuthFailure, etc.)
- `exceptions.dart` - Exception classes
- `app_exception.dart` - Base exception class
- `error_handler.dart` - Global error handling
- `error_boundary.dart` - Widget error boundary
- `error_messages.dart` - User-friendly error messages

### Network
- `appwrite_client.dart` - Appwrite SDK singleton
- `connectivity_service.dart` - Network connectivity monitoring

### Services
- `push_notification_service.dart` - Browser push notifications
- `notification_handler.dart` - Notification routing
- `notification_permission_handler.dart` - Permission management

### Theme
- `theme.dart` - Theme system barrel export
- `app_typography.dart` - Text styles and font definitions
- `models/` - Theme data models (AppThemeData, ThemeColorPalette, MessageColors, etc.)
- `themes/` - Built-in theme definitions (8 themes: classic_dark, classic_light, midnight_blue, ocean, forest, sunset, cyberpunk, cotton)
- `registry/` - ThemeRegistry singleton and validation
- `builder/` - ThemeBuilder for converting AppThemeData to Flutter ThemeData
- `provider/` - ThemeCubit state management
- `extensions/` - FireChatThemeExtension and context extensions

### Utilities
- `debouncer.dart` - Input debouncing
- `throttler.dart` - Action throttling
- `retry_helper.dart` - Retry logic with backoff
- `result.dart` - Result type wrapper
- `image_compressor.dart` - Image optimization
- `scroll_controller_helper.dart` - Scroll utilities

## Appwrite Configuration

**Credentials Location:** `/home/ubuntu/ai/.credentials/credentials.txt`

```
Endpoint: https://backend.firefetch.org/v1
Project ID: firechat
Database ID: firechat
Storage Bucket: firechat-media
```

### Collections

| Collection | Purpose |
|------------|---------|
| `users` | User profiles and presence |
| `channels` | Public/private channels |
| `channel_members` | Channel membership |
| `conversations` | DM and group conversations |
| `messages` | All messages (text, image, system) |
| `read_receipts` | Message read tracking |
| `typing_indicators` | Real-time typing status |
| `notifications` | User notifications |
| `notification_settings` | Per-user/channel settings |
| `system_settings` | App-wide configuration |
| `audit_logs` | Admin action audit trail |
| `announcements` | System-wide announcements |

## Development Commands

```bash
# Install dependencies
flutter pub get

# Run development server
flutter run -d chrome

# Run with hot reload
flutter run -d chrome --hot

# Build for production
flutter build web --release

# Run tests
flutter test

# Run tests with coverage
flutter test --coverage

# Generate code (freezed, injectable, json_serializable)
dart run build_runner build --delete-conflicting-outputs

# Watch for changes and regenerate
dart run build_runner watch --delete-conflicting-outputs

# Analyze code
flutter analyze

# Format code
dart format lib/
```

## Deployment

```bash
# Build production web
flutter build web --release

# Build Docker image
docker build -t firechat .

# Run container
docker run -d -p 80:80 --name firechat firechat

# Or with docker-compose
docker compose up -d --build
```

**Production URL:** https://chat.firefetch.org

## File Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Feature folders | snake_case | `direct_messages/` |
| Dart files | snake_case | `message_bloc.dart` |
| Classes | PascalCase | `MessageBloc` |
| Bloc Events | PascalCase | `SendMessage` |
| Bloc States | PascalCase | `MessageLoaded` |
| Entities | PascalCase | `Message` |
| Models | PascalCase + Model | `MessageModel` |
| Use Cases | PascalCase | `SendMessage` |

## State Management Pattern

Using **Flutter Bloc** with freezed for immutable events/states:

```dart
// Events (freezed)
@freezed
class MessageEvent with _$MessageEvent {
  const factory MessageEvent.loadMessages({required String channelId}) = LoadMessages;
  const factory MessageEvent.sendMessage({required String content}) = SendMessage;
}

// States (freezed)
@freezed
class MessageState with _$MessageState {
  const factory MessageState.initial() = MessageInitial;
  const factory MessageState.loading() = MessageLoading;
  const factory MessageState.loaded({required List<Message> messages}) = MessageLoaded;
  const factory MessageState.error({required String message}) = MessageError;
}

// Bloc
class MessageBloc extends Bloc<MessageEvent, MessageState> {
  MessageBloc(this._getMessages, this._sendMessage) : super(const MessageState.initial()) {
    on<LoadMessages>(_onLoadMessages);
    on<SendMessage>(_onSendMessage);
  }
}
```

## Error Handling Pattern

Using `dartz` Either for functional error handling:

```dart
// Repository returns Either<Failure, Success>
Future<Either<Failure, List<Message>>> getMessages();

// Bloc handles result
final result = await _getMessages(params);
result.fold(
  (failure) => emit(MessageState.error(message: failure.message)),
  (messages) => emit(MessageState.loaded(messages: messages)),
);
```

## Key Features

### Message Types
- Text messages with @mentions
- Image messages (10MB limit)
- System messages (join/leave events)

### Real-time Features
- Live message updates via Appwrite Realtime
- Typing indicators (5s auto-expire)
- Read receipts
- Online/offline presence (30s heartbeat)

### Notification System
- In-app notification center
- Browser push notifications
- Per-channel/conversation muting
- Do Not Disturb mode

### Offline Support
- Message caching with Hive
- Offline action queue
- Automatic sync on reconnect

## Important Notes

1. **Admin-only channel creation** - Only users with admin role can create channels
2. **Open registration** - Anyone can sign up
3. **Anonymous access** - Users can view public channels without logging in
4. **File size limit** - 10MB for image uploads
5. **Dark theme** - Primary theme is dark mode

## Related Documentation

- API Documentation: `docs/API.md`
- Architecture Guide: `docs/ARCHITECTURE.md`
