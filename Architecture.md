# Architecture

Fitora is an offline-first fitness platform made of four cooperating pieces:

1. **Flutter app** (`lib/`) for Android, Wear OS surfaces, home widgets, and web builds.
2. **Native Android bridges** (`android/`) that expose platform capabilities through MethodChannels.
3. **Wear OS companion** (`wear/`) and synchronization helpers (`packages/sync/`).
4. **Self-hosted Dart server** (`server/`) for optional multi-device/browser access.

All training data stays on-device by default. The app has no cloud account, analytics, or ad SDK.

## High-Level Flow

```mermaid
flowchart TB
    subgraph UI["Flutter UI Layer (lib/)"]
        Screens["Screens and Widgets"]
        L10n["Localization (ARB + Catalogs)"]
    end

    subgraph State["Application State (lib/state/)"]
        FitState["FitState singleton (fit)"]
        Stores["LocalStore (SharedPreferences)"]
    end

    subgraph Services["Services Layer (lib/services/)"]
        ImportExport["Import / Export"]
        Reminders["Reminders, Widgets, NFC"]
        AiService["AiCoachService"]
        ServerLink["Optional self-hosted sync"]
    end

    subgraph Platform["Native Platform"]
        Android["Android (Kotlin)"]
        Llama["llama.cpp / NDK GGUF inference"]
        Wear["Wear OS Companion"]
    end

    Server["Self-Hosted Dart Server (server/)"]

    Screens --> FitState
    L10n --> Screens
    FitState --> Stores
    Screens --> Services
    Services --> FitState
    AiService -->|MethodChannel fitora/ai_coach| Android
    Android --> Llama
    ServerLink -.->|optional| Server
    Wear <-->|sync| Android
```

## App Layers

| Directory | Responsibility |
| --- | --- |
| `lib/app/` | `MaterialApp` setup, shell, bottom navigation, desktop/web layout |
| `lib/models/` | Plain data models: workouts, routines, nutrition, measures, recovery, reports |
| `lib/state/` | `FitState` split by feature (`workout_state`, `stats_state`, `nutrition_state`, …) |
| `lib/screens/` | Feature screens; `screens/nutrition/` contains nutrition sub-screens |
| `lib/widgets/` | Shared UI kit, charts, body map, timers, sheets, media pickers |
| `lib/services/` | Storage, backup/import, PDF/CSV reports, alarms, voice, widgets, NFC, server transport, AI coach |
| `lib/catalog/` | Exercise database, body-map SVG paths, programs, awards, merged IDs |
| `lib/l10n/` | ARB files, generated `AppLocalizations`, translated exercise catalogs |
| `lib/wear/` | Wear OS UI and sync bridge |
| `packages/sync/` | Shared synchronization logic used by app and server |
| `server/` | Self-hosted Dart server (state store, media store, phone sync, web pages) |
| `wear/` | Wear OS packaging and install/sync scripts |
| `selfhost/` | Docker Compose, Proxmox, NAS, Unraid installers and templates |

## Data and Storage

- **Primary store:** `SharedPreferences` serialized under the `gymmane_v1` key (kept for backward compatibility after the Fitora rebrand).
- **Media:** progress photos, exercise media, and cutout stickers are stored in app-private directories; ZIP backups include them.
- **Backups:** versioned ZIP archives can be exported/imported locally.
- **Core features require no network permission.** Model downloads and optional self-hosted sync use explicit user actions.

## Local AI Pipeline

1. The user asks a question in `AiCoachScreen`.
2. `AiCoachService` builds a system prompt with `AiContextBuilder` (workout history, streak, body stats, exercise catalog).
3. The prompt and model identifier go to Android via the `fitora/ai_coach` MethodChannel.
4. `AiCoachEngine` runs inference on the local GGUF file using `llama.cpp` on a background executor.
5. Tokens stream back to Flutter through `onToken` callbacks.
6. Generation can be cancelled at any time; without a downloaded model, a built-in offline responder provides basic guidance.

See [[AI Models]] for model URLs, filenames, storage, and recommendation logic.

## Import and Export

- **Import:** Fitora/GymMane ZIP backups, Hevy, Strong, StrongLifts, Liftosaur, FitNotes, JEFIT, Garmin, Lyfta, openGym, and generic CSV formats.
- **Export:** CSV summaries, PDF reports, share cards, routines/plans, and full ZIP backups with media.

Import parsers normalize dates, units (kg/lb), and exercise names against the built-in catalog and aliases. Timezone edge cases (such as JEFIT epoch timestamps crossing local midnight) are handled explicitly.

## Localization

- UI strings live in `lib/l10n/app_*.arb` and are compiled with `flutter gen-l10n`.
- 22 locales are generated; Bangla has complete translations.
- Exercise names and steps are translated through catalog maps (`catalog_bn.dart`, `catalog_es.dart`, …) with English fallback.
- All user-facing text must go through `t.<key>`; a test enforces this.

## Build and Release Flow

```mermaid
flowchart LR
    PR["Pull request / push to main"] --> CI["GitHub Actions: analyze, app tests, server tests, split APKs"]
    Tag["Tag v*"] --> Release["Release workflow: tests, APKs, SHA256SUMS.txt, GitHub Release"]
    Release --> GH["GitHub Release"]
    Main["Push touching landing/**"] --> Pages["Deploy landing page to GitHub Pages"]
```

- Flutter version pinned in CI: `3.41.9`.
- Release artifacts are split per ABI (`arm64-v8a`, `armeabi-v7a`, `x86_64`) and accompanied by `SHA256SUMS.txt`.
- Optional release signing uses repository secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`, `KEY_ALIAS`); without them, local release builds fall back to the debug keystore.
- Full repository version: [docs/ARCHITECTURE.md](https://github.com/mohammad-sheikh-shahinur-rahman/Fitora/blob/main/docs/ARCHITECTURE.md).
