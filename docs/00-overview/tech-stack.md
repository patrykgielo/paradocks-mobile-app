# Tech Stack

> Wybrany stack technologiczny dla projektu Paradocks

## Podsumowanie stacka

| Kategoria | Wybór | Alternatywa |
|-----------|-------|-------------|
| **Framework** | Flutter 3.x | - |
| **Język** | Dart 3.x | - |
| **Architektura** | Clean Architecture + MVVM | BLoC pattern |
| **State Management** | Riverpod | BLoC, Provider |
| **Routing** | go_router | auto_route |
| **DI** | get_it + injectable | Riverpod |
| **Networking** | Dio + Retrofit | http |
| **Local DB** | Drift | Hive, Isar |
| **Auth** | Firebase Auth | Custom JWT |
| **Testing** | flutter_test + mocktail | mockito |
| **CI/CD** | GitHub Actions + Fastlane | Codemagic |
| **Linting** | very_good_analysis | flutter_lints |

## Core Dependencies

### pubspec.yaml

```yaml
name: paradocks_app
description: Paradocks Mobile Application
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter

  # === CORE ===
  flutter_riverpod: ^2.5.0           # State management
  riverpod_annotation: ^2.3.0        # Riverpod annotations

  # === NETWORKING ===
  dio: ^5.4.0                        # HTTP client
  retrofit: ^4.1.0                   # Type-safe API
  json_annotation: ^4.9.0            # JSON serialization

  # === ROUTING ===
  go_router: ^14.2.0                 # Navigation

  # === DEPENDENCY INJECTION ===
  get_it: ^7.7.0                     # Service locator
  injectable: ^2.4.1                 # DI annotations

  # === CODE GENERATION ===
  freezed_annotation: ^2.4.1         # Immutable models

  # === LOCAL STORAGE ===
  drift: ^2.18.0                     # SQLite wrapper
  sqlite3_flutter_libs: ^0.5.21      # SQLite binaries
  path_provider: ^2.1.3              # File paths
  flutter_secure_storage: ^9.2.0     # Secure storage
  shared_preferences: ^2.2.3         # Simple KV store

  # === FIREBASE ===
  firebase_core: ^3.0.0
  firebase_auth: ^5.0.0
  firebase_messaging: ^15.0.0
  firebase_crashlytics: ^4.0.0

  # === UI ===
  cached_network_image: ^3.3.1       # Image caching
  flutter_svg: ^2.0.10               # SVG support
  google_fonts: ^6.2.1               # Typography
  shimmer: ^3.0.0                    # Loading placeholders

  # === ANIMATIONS ===
  lottie: ^3.1.0                     # Lottie animations

  # === UTILS ===
  intl: ^0.19.0                      # Internationalization
  url_launcher: ^6.2.6               # Open URLs
  connectivity_plus: ^6.0.3          # Network status
  package_info_plus: ^8.0.0          # App info
  logger: ^2.3.0                     # Logging
  equatable: ^2.0.5                  # Value equality
  dartz: ^0.10.1                     # Functional programming

dev_dependencies:
  flutter_test:
    sdk: flutter

  # === CODE GENERATION ===
  build_runner: ^2.4.9
  freezed: ^2.5.2
  json_serializable: ^6.8.0
  retrofit_generator: ^8.1.0
  riverpod_generator: ^2.4.0
  injectable_generator: ^2.6.1
  drift_dev: ^2.18.0

  # === TESTING ===
  mocktail: ^1.0.3                   # Mocking
  bloc_test: ^9.1.7                  # BLoC testing

  # === LINTING ===
  very_good_analysis: ^6.0.0         # Lint rules

  # === BUILD TOOLS ===
  flutter_launcher_icons: ^0.13.1    # App icons
  flutter_native_splash: ^2.4.0      # Splash screen

flutter:
  uses-material-design: true
  generate: true                     # Enable l10n generation

  assets:
    - assets/images/
    - assets/icons/
    - assets/animations/
```

## Dlaczego te wybory?

### Riverpod zamiast Provider/BLoC

| Cecha | Riverpod | BLoC | Provider |
|-------|----------|------|----------|
| Compile-time safety | ✅ | ❌ | ❌ |
| Niezależność od BuildContext | ✅ | ❌ | ❌ |
| Boilerplate | Niski | Wysoki | Niski |
| Testability | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Learning curve | Średnia | Wysoka | Niska |
| Aktywny development | ✅ | ✅ | ⚠️ |

### go_router zamiast auto_route

| Cecha | go_router | auto_route |
|-------|-----------|------------|
| Official support | ✅ Google | ❌ Community |
| Deep linking | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Web support | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Type-safety | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Code generation | Opcjonalne | Wymagane |

### Drift zamiast Hive/Isar

| Cecha | Drift | Hive | Isar |
|-------|-------|------|------|
| SQL queries | ✅ | ❌ | ❌ |
| Relacje | ✅ | ❌ | ✅ |
| Migracje | ✅ | ❌ | ❌ |
| Aktywny development | ✅ | ⚠️ Porzucony | ⚠️ Porzucony |
| Performance | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

## Setup Commands

```bash
# 1. Utworzenie projektu
very_good create flutter_app paradocks_app

# 2. Instalacja zależności
flutter pub get

# 3. Generowanie kodu
flutter pub run build_runner build --delete-conflicting-outputs

# 4. Generowanie ikon aplikacji
flutter pub run flutter_launcher_icons

# 5. Generowanie splash screen
flutter pub run flutter_native_splash:create

# 6. Uruchomienie
flutter run
```

## Wersjonowanie

```yaml
# pubspec.yaml
version: 1.0.0+1
#        │   │
#        │   └── Build number (versionCode Android, CFBundleVersion iOS)
#        └────── Version name (versionName Android, CFBundleShortVersionString iOS)
```

### Semantic Versioning

```
MAJOR.MINOR.PATCH
  │     │     │
  │     │     └── Bug fixes (backwards compatible)
  │     └──────── New features (backwards compatible)
  └────────────── Breaking changes
```

## Następne kroki

1. → [Architecture](../01-architecture/README.md) - szczegóły architektury
2. → [State Management](../02-state-management/README.md) - konfiguracja Riverpod
