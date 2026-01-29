# Casino Project - AI Context

## Project Overview

Royal Casino is a Flutter-based casino application featuring Slot Machines (Classic and Deluxe), European Roulette, Blackjack, and Video Poker. Built with clean architecture principles, Provider state management, and Appwrite backend integration. The app includes comprehensive achievement and VIP loyalty systems, real-time wallet sync, offline support, and advanced analytics with multi-category leaderboards.

**Version:** 2.0.0  
**Last Updated:** January 2026

## Tech Stack

| Category | Technology |
|----------|------------|
| **Framework** | Flutter (Dart) SDK ^3.10.4 |
| **Backend** | Appwrite (https://backend.firefetch.org/v1) |
| **Architecture** | Clean Architecture / MVVM |
| **State Management** | Provider 6.1.2 |
| **Animations** | flutter_animate 4.5.2 |
| **Typography** | google_fonts 7.0.2 |
| **Local Storage** | shared_preferences 2.3.3 |
| **Connectivity** | connectivity_plus 6.1.0 |

## Directory Structure

```
lib/
├── main.dart                    # App entry point, MultiProvider setup
├── core/
│   ├── config/
│   │   └── app_config.dart      # Environment configuration
│   ├── constants/
│   │   ├── app_theme.dart       # Theme data, colors
│   │   ├── audio_assets.dart    # Audio file paths
│   │   └── sound_effects.dart   # Sound effect enums
│   └── utils/
│       ├── animations.dart      # Animation utilities
│       ├── audio_mixin.dart     # Audio convenience methods
│       └── responsive_helper.dart  # Responsive breakpoints, widgets
├── data/
│   ├── models/
│   │   ├── models.dart          # Barrel export
│   │   ├── achievement.dart     # Achievement definitions (29 achievements)
│   │   ├── game_session_model.dart
│   │   ├── leaderboard_model.dart  # Leaderboard data models
│   │   ├── statistics_model.dart
│   │   ├── transaction_model.dart
│   │   ├── user_model.dart
│   │   ├── vip_level.dart       # VIP tier definitions (6 tiers)
│   │   └── wallet_model.dart
│   ├── providers/
│   │   ├── providers.dart       # Barrel export
│   │   ├── achievement_provider.dart
│   │   ├── audio_provider.dart
│   │   ├── auth_provider.dart
│   │   ├── leaderboard_provider.dart
│   │   ├── stats_provider.dart
│   │   ├── vip_provider.dart
│   │   └── wallet_provider.dart
│   ├── services/
│   │   ├── services.dart        # Barrel export
│   │   ├── achievement_service.dart
│   │   ├── appwrite_service.dart  # Singleton client
│   │   ├── audio_service.dart
│   │   ├── auth_service.dart
│   │   ├── connectivity_service.dart
│   │   ├── game_session_service.dart
│   │   ├── leaderboard_service.dart
│   │   ├── statistics_service.dart
│   │   ├── vip_service.dart
│   │   └── wallet_service.dart
│   └── [Documentation Files]    # See Documentation section
├── domain/
│   └── entities/
│       ├── bet.dart
│       ├── blackjack.dart       # Blackjack game logic
│       ├── casino_game.dart     # Abstract game base class
│       ├── game_result.dart
│       ├── roulette.dart        # European Roulette logic
│       ├── slot_machine.dart    # Classic slots (3 reels)
│       ├── slot_machine_deluxe.dart  # Deluxe slots (5 reels)
│       ├── video_poker.dart     # Video Poker (Jacks or Better)
│       └── wallet.dart          # Legacy - kept for test compatibility
└── presentation/
    ├── design_system/
    │   ├── design_system.dart   # Barrel export
    │   ├── casino_animations.dart
    │   ├── casino_colors.dart
    │   ├── casino_spacing.dart
    │   └── casino_typography.dart
    ├── screens/
    │   ├── achievements_screen.dart
    │   ├── blackjack_screen.dart    # Blackjack game UI
    │   ├── game_lobby_screen.dart
    │   ├── leaderboard_screen.dart
    │   ├── login_screen.dart
    │   ├── profile_screen.dart
    │   ├── roulette_screen.dart
    │   ├── settings_screen.dart
    │   ├── slot_machine_deluxe_screen.dart
    │   ├── slot_machine_screen.dart
    │   ├── splash_screen.dart
    │   ├── video_poker_screen.dart
    │   └── vip_screen.dart
    ├── widgets/
    │   ├── widgets.dart         # Barrel export
    │   ├── achievement_popup.dart
    │   ├── action_button.dart
    │   ├── balance_display.dart
    │   ├── bet_control.dart
    │   ├── bottom_nav_bar.dart
    │   ├── casino_button.dart
    │   ├── casino_card.dart
    │   ├── chip_selector.dart
    │   ├── game_app_bar.dart
    │   ├── game_exit_dialog.dart
    │   ├── level_up_popup.dart
    │   ├── playing_card.dart
    │   ├── quick_bet_button.dart
    │   ├── session_stats.dart
    │   ├── stat_widget.dart
    │   ├── user_avatar.dart
    │   ├── vip_badge.dart
    │   └── vip_progress_bar.dart
    └── UI_DESIGN.md             # UI/UX design system docs

test/
├── unit/                        # Unit tests for game logic, providers, wallet
├── widget/                      # Widget tests
└── integration/                 # Integration tests

scripts/
├── appwrite_setup.sh            # Database setup (v2.0.0)
└── appwrite_setup_v2.sh         # Database setup (v2.1.0, CLI syntax)
```

## Appwrite Configuration

| Setting | Value |
|---------|-------|
| **Endpoint** | https://backend.firefetch.org/v1 |
| **Project ID** | `casino` |
| **Database ID** | `casino_db` |
| **Team ID** | 6935e09a0000d71c89ea |

### Database Schema (v2.0)

**10 Collections | 208 Attributes | 57 Indexes**

| Collection | Purpose | Attributes | Indexes |
|------------|---------|------------|---------|
| `wallets` | User balance & lifetime financial stats | 19 | 3 |
| `transactions` | Complete transaction audit log | 12 | 7 |
| `user_statistics` | Lifetime user statistics (62 fields) | 57 | 13 |
| `period_statistics` | Daily/weekly/monthly stats | 21 | 7 |
| `game_statistics` | Per-game statistics | 22 | 7 |
| `game_sessions` | Session tracking & state recovery | 25 | 6 |
| `achievements` | User achievement progress | 16 | 4 |
| `vip_progress` | VIP/loyalty tracking | 23 | 5 |
| `leaderboard_snapshots` | Pre-computed leaderboard data | 8 | 3 |
| `user_ranks` | Cached user rankings | 5 | 2 |

See `lib/data/APPWRITE_SCHEMA.md` for complete schema definitions.

## Features

### Authentication
- Email/password registration and login
- Guest mode (anonymous authentication)
- Guest-to-account conversion (preserves all data)
- Password reset via email
- Session persistence

### Games (5 Games)
- **Classic Slots:** 3 reels, 4 symbols, multiple paylines
- **Deluxe Slots:** 5 reels, 7 paylines, progressive jackpot, bonus features
- **European Roulette:** Single zero, 13 bet types, spin history
- **Blackjack:** 6-deck shoe, hit/stand/double/split/surrender/insurance
- **Video Poker:** Jacks or Better, 1-5 coin betting, hold/draw mechanics

### Wallet Management
- Real-time balance sync via Appwrite Realtime
- Transaction history with filtering
- Daily bonus system with streak multipliers
- Offline operation queuing
- Complete audit trail with balance verification

### Statistics & Tracking (187 Metrics)

#### Per-User Lifetime Statistics
- Core gameplay: games played, wins, losses, pushes
- Financial: wagered, won, lost, net profit, RTP
- Records: biggest win/loss, biggest bet
- Streaks: current/longest win/loss streaks with dates
- Time-based: total time played, sessions, active days

#### Per-Game Statistics
- Individual stats for each of 5 games
- Game-specific metrics (symbols, bet types, hand ranks)
- Jackpot tracking

#### Period Statistics
- Daily, weekly, monthly breakdowns
- Best day/week/month tracking
- Period leaderboards

### Leaderboard System (12 Categories)

| Category | Description | Sort Field |
|----------|-------------|------------|
| `total_winnings` | All-time biggest winners | totalWon DESC |
| `biggest_single_win` | Largest single win | biggestWinAmount DESC |
| `games_played` | Most active players | totalGamesPlayed DESC |
| `win_rate` | Highest win % (min 100 games) | winRate DESC |
| `current_streak` | Longest active streak | currentWinStreak DESC |
| `vip_level` | Highest VIP players | vipLevel DESC |
| `achievement_points` | Most achievements | achievementPoints DESC |
| `slots_champion` | Most slot wins | game_statistics.wins DESC |
| `roulette_master` | Most roulette wins | game_statistics.wins DESC |
| `blackjack_king` | Most blackjack wins | game_statistics.wins DESC |
| `poker_pro` | Most poker wins | game_statistics.wins DESC |
| `jackpot_hunter` | Most jackpots | jackpotsWon DESC |

**Time Periods:** All-Time, Monthly, Weekly, Daily

### Achievement System (29 Achievements)

| Category | Count | Examples |
|----------|-------|----------|
| Beginner | 3 | First Spin, Lucky Start, High Roller |
| Progress | 3 | Regular Player (100), Dedicated Gambler (500), Casino Veteran (1000) |
| Winning | 4 | First Win, Winning Streak (5), Hot Streak (10), Unstoppable (20) |
| Big Wins | 4 | Nice Win ($100), Big Winner ($500), Jackpot! ($1000), High Roller Win ($5000) |
| Game-Specific | 12 | Slot Master, Roulette Pro, Lucky 7s, Card Shark, Natural, Poker Face, Royal Treatment |
| Milestones | 3 | First $1,000, $10K Club, High Society ($100K) |

**Tiers:** Bronze (10pts), Silver (25pts), Gold (50pts), Diamond (100pts)

### VIP/Loyalty System (6 Tiers)

| Level | Name | XP Required | Win Bonus | Daily Multiplier | Special Benefits |
|-------|------|-------------|-----------|------------------|------------------|
| 0 | Bronze | 0 | 0% | 1x | Base rewards |
| 1 | Silver | 1,000 | 5% | 1x | - |
| 2 | Gold | 5,000 | 10% | 1.5x | Custom avatar frames |
| 3 | Platinum | 25,000 | 15% | 2x | Priority withdrawals |
| 4 | Diamond | 100,000 | 20% | 3x | Exclusive games |
| 5 | Royal | 500,000 | 25% | 5x | VIP support |

**XP Earning:**
- 1 XP per $1 wagered
- 10% of win amount as bonus XP
- 50 XP for daily login
- 10 XP per streak day
- Variable XP for achievements

### Behavioral Analytics
- Peak playing hours/days tracking
- Bet size trends and patterns
- Risk profile classification
- Churn risk scoring
- Engagement scoring
- Retention cohort tracking

### Sound System
- Categorized sound effects (UI, Game, Result, Special)
- Background music support
- Per-category volume controls
- Master mute toggle
- Haptic feedback integration

### UI/UX
- Dark theme with gold accents
- Animated transitions throughout
- Responsive design (mobile-first)
- Glassmorphism effects
- Comprehensive design system

## Providers (7 Providers)

| Provider | Purpose | Key State |
|----------|---------|-----------|
| `AuthProvider` | Authentication state | user, isAuthenticated, isGuest |
| `WalletProvider` | Balance management | wallet, balance, transactions |
| `StatsProvider` | Statistics tracking | statistics, leaderboard |
| `AchievementProvider` | Achievement tracking | unlockedAchievements, pendingPopups |
| `VipProvider` | VIP level management | vipLevel, currentXp, currentTier |
| `AudioProvider` | Sound settings | isMuted, musicVolume, sfxVolume |
| `LeaderboardProvider` | Leaderboard state | entries, userRanks, selectedCategory |

## Services (11 Services)

| Service | Purpose | Key Methods |
|---------|---------|-------------|
| `AppwriteService` | Singleton client | initialize(), databases, account |
| `AuthService` | Authentication | login(), register(), loginAsGuest(), convertGuestToAccount() |
| `WalletService` | Balance operations | getOrCreateWallet(), placeBet(), addWinnings() |
| `StatisticsService` | Stats tracking | recordGameResult(), getLeaderboard(), claimDailyBonus() |
| `GameSessionService` | Session management | startSession(), endSession(), saveGameState() |
| `AchievementService` | Achievement tracking | checkAchievements(), unlockAchievement() |
| `VipService` | VIP management | addXp(), checkLevelUp() |
| `LeaderboardService` | Leaderboard queries | getLeaderboard(), getUserRank(), getNearbyPlayers() |
| `ConnectivityService` | Offline support | queueOperation(), processQueue() |
| `AudioService` | Sound playback | play(), playMusic(), setVolume() |

## Current Status

### Completed (v2.0)
- Core game logic (5 games: Slots, Deluxe Slots, Roulette, Blackjack, Video Poker)
- Backend integration with Appwrite
- Authentication flow (email, guest, conversion)
- Wallet management with real-time sync
- Comprehensive statistics system (187 metrics)
- 10-collection database schema (208 attributes, 57 indexes)
- Multi-category leaderboard system (12 categories, 4 time periods)
- Period statistics (daily/weekly/monthly)
- Game-specific statistics with detailed tracking
- Pre-computed leaderboard snapshots
- User rank caching
- Achievement system (29 achievements)
- VIP rewards system (6 tiers)
- Sound effects system (stub implementation)
- Design system and UI components
- Offline operation queuing

### Build Status
- `flutter analyze`: PASSED (0 errors, minor warnings)
- `flutter build web --release`: PASSED

## Next Steps / Roadmap

1. **Audio Implementation**
   - Add actual audio files to `assets/audio/`
   - Enable audio player in AudioService

2. **Testing**
   - Unit tests for game logic
   - Integration tests for services
   - Widget tests for UI components

3. **Batch Processing**
   - Implement Appwrite Functions for leaderboard computation
   - Set up scheduled jobs for period rollovers
   - Add data retention cleanup jobs

4. **Enhancements**
   - Social features (friends, chat)
   - Push notifications
   - Exclusive VIP games

5. **Production Readiness**
   - Environment-based configuration
   - Remove self-signed certificate bypass
   - Add proper error logging

## Development Commands

```bash
# Install dependencies
flutter pub get

# Run development (Chrome)
flutter run -d chrome

# Run development (specific device)
flutter run -d <device_id>

# Build web release
flutter build web --release

# Analyze code
flutter analyze

# Run tests
flutter test

# Format code
dart format lib/

# Check outdated packages
flutter pub outdated
```

## Key Files Reference

| File | Purpose |
|------|---------|
| `lib/main.dart` | App entry, provider setup, routing |
| `lib/core/constants/app_theme.dart` | Theme configuration |
| `lib/data/services/appwrite_service.dart` | Backend client singleton |
| `lib/data/services/leaderboard_service.dart` | Leaderboard queries |
| `lib/data/models/leaderboard_model.dart` | Leaderboard data models |
| `lib/domain/entities/casino_game.dart` | Abstract game interface |
| `lib/presentation/design_system/casino_colors.dart` | Color palette |

## Documentation Files

| File | Description |
|------|-------------|
| `AGENTS.md` | This file - AI context |
| `README.md` | Project overview for developers |
| `lib/data/APPWRITE_SCHEMA.md` | Complete database schema (v2.0) |
| `lib/data/APPWRITE_PROJECT_INFO.md` | Appwrite project configuration |
| `lib/data/TRACKING_REQUIREMENTS.md` | 187 metrics specification |
| `lib/data/GAME_SPECIFIC_TRACKING.md` | Per-game statistics design |
| `lib/data/LEADERBOARD_DESIGN.md` | Leaderboard system architecture |
| `lib/data/AUTH_RECOMMENDATIONS.md` | Authentication best practices |
| `lib/data/TRANSACTION_SCHEMA.md` | Transaction & audit logging (v2.0) |
| `lib/data/SESSION_BEHAVIORAL_SCHEMA.md` | Session & behavioral analytics (v2.0) |
| `lib/data/API.md` | Service and provider API docs |
| `lib/data/IMPLEMENTATION_SUMMARY.md` | Implementation changelog |
| `lib/data/ARCHITECTURE.md` | System architecture overview |
| `lib/data/AUDIO_INTEGRATION.md` | Audio system documentation |
| `lib/presentation/UI_DESIGN.md` | UI/UX design system |
| `assets/audio/README.md` | Audio asset specifications |

## Known Technical Debt

1. **Duplicate LeaderboardCategory enum** - Exists in both `statistics_model.dart` and `leaderboard_model.dart`. Use `leaderboard_model.dart` as canonical source.
2. **Legacy wallet.dart** - Kept for test compatibility. New code should use `WalletProvider` + `WalletModel`.
3. **Audio stub implementation** - Audio files pending addition to `assets/audio/`.
