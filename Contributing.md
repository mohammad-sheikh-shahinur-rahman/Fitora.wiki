# Contributing

Contributions of all sizes are welcome — bug fixes, translations, documentation, and features that keep Fitora offline.

## Before You Start

- **Bugs and small fixes:** open a pull request directly.
- **Bigger changes:** open an issue first so the direction can be agreed before implementation.
- **Translations:** edit the `.arb` file for your language and open a pull request; see [TRANSLATING.md](https://github.com/mohammad-sheikh-shahinur-rahman/Fitora/blob/main/TRANSLATING.md).

## Two Rules That Never Bend

1. **No accounts, no logins, no remote user data.** Ever.
2. **No network required for core features.** Anything that works in airplane mode is fair game; features that depend on a remote server do not belong in the app.

## Getting Set Up

```bash
flutter pub get
flutter gen-l10n
flutter analyze
flutter test
flutter run
```

Server tests:

```bash
cd server
dart pub get
dart test
```

Requires Flutter 3.41+ (Dart 3.11+). Android is the primary target; Wear OS, web, and the self-hosted server live in `wear/`, `lib/wear/`, and `server/`.

## House Style

- **No comments in code.** Names and structure carry the meaning; rationale belongs in commit messages and PR descriptions.
- **All user-facing text goes through `t.<key>` and an ARB entry** — never a literal in a widget. A test enforces this.
- Add new user-facing strings to `lib/l10n/app_en.arb` and `lib/l10n/app_bn.arb` at minimum, then run `flutter gen-l10n`.
- Keep `flutter analyze` clean and `flutter test` passing before opening a pull request.

## Where Things Live

```text
lib/
├── app/          MaterialApp, shell, bottom nav
├── catalog/      exercise database and body-map SVG paths
├── l10n/         ARB translations + generated strings
├── models/       plain data classes
├── screens/      one file per screen
├── services/     storage, backup/import, alarms, widgets, AI coach
├── state/        FitState split by area
├── theme/        colors and text styles
└── widgets/      shared UI pieces
```

`FitState` lives in `lib/state/fit_state.dart` and its `part` files; `fit` is its global instance.

See [[Architecture]] for a deeper tour and [CONTRIBUTING.md](https://github.com/mohammad-sheikh-shahinur-rahman/Fitora/blob/main/CONTRIBUTING.md) for the full guide.
