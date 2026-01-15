# 09 - Packages & Tools

> Rekomendowane pakiety i narzędzia

## Zawartość

1. [Essential Packages](./essential-packages.md) - Must-have dependencies
2. [Code Generation](./code-generation.md) - build_runner, freezed
3. [Dev Tools](./dev-tools.md) - Narzędzia developerskie
4. [Linting](./linting.md) - Analiza statyczna

## Complete pubspec.yaml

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

  # ═══════════════════════════════════════════════════════════
  # CORE
  # ═══════════════════════════════════════════════════════════
  flutter_riverpod: ^2.5.0           # State management
  riverpod_annotation: ^2.3.0        # Riverpod annotations

  # ═══════════════════════════════════════════════════════════
  # NETWORKING
  # ═══════════════════════════════════════════════════════════
  dio: ^5.4.0                        # HTTP client
  retrofit: ^4.1.0                   # Type-safe API
  json_annotation: ^4.9.0            # JSON serialization
  connectivity_plus: ^6.0.3          # Network status

  # ═══════════════════════════════════════════════════════════
  # NAVIGATION
  # ═══════════════════════════════════════════════════════════
  go_router: ^14.2.0                 # Routing

  # ═══════════════════════════════════════════════════════════
  # DEPENDENCY INJECTION
  # ═══════════════════════════════════════════════════════════
  get_it: ^7.7.0                     # Service locator
  injectable: ^2.4.1                 # DI annotations

  # ═══════════════════════════════════════════════════════════
  # DATA / CODE GENERATION
  # ═══════════════════════════════════════════════════════════
  freezed_annotation: ^2.4.1         # Immutable models
  equatable: ^2.0.5                  # Value equality
  dartz: ^0.10.1                     # Functional programming (Either)

  # ═══════════════════════════════════════════════════════════
  # LOCAL STORAGE
  # ═══════════════════════════════════════════════════════════
  drift: ^2.18.0                     # SQLite wrapper
  sqlite3_flutter_libs: ^0.5.21      # SQLite binaries
  path_provider: ^2.1.3              # File paths
  flutter_secure_storage: ^9.2.0     # Secure storage
  shared_preferences: ^2.2.3         # Simple KV store

  # ═══════════════════════════════════════════════════════════
  # FIREBASE
  # ═══════════════════════════════════════════════════════════
  firebase_core: ^3.0.0
  firebase_auth: ^5.0.0
  firebase_messaging: ^15.0.0
  firebase_crashlytics: ^4.0.0
  firebase_analytics: ^11.0.0

  # ═══════════════════════════════════════════════════════════
  # UI / DESIGN
  # ═══════════════════════════════════════════════════════════
  cached_network_image: ^3.3.1       # Image caching
  flutter_svg: ^2.0.10               # SVG support
  google_fonts: ^6.2.1               # Typography
  shimmer: ^3.0.0                    # Loading placeholders
  flutter_spinkit: ^5.2.1            # Loading indicators

  # ═══════════════════════════════════════════════════════════
  # ANIMATIONS
  # ═══════════════════════════════════════════════════════════
  lottie: ^3.1.0                     # Lottie animations
  flutter_animate: ^4.5.0            # Declarative animations

  # ═══════════════════════════════════════════════════════════
  # FORMS & VALIDATION
  # ═══════════════════════════════════════════════════════════
  reactive_forms: ^17.0.1            # Form management
  # lub flutter_form_builder: ^9.2.1

  # ═══════════════════════════════════════════════════════════
  # UTILS
  # ═══════════════════════════════════════════════════════════
  intl: ^0.19.0                      # Internationalization
  url_launcher: ^6.2.6               # Open URLs
  package_info_plus: ^8.0.0          # App info
  device_info_plus: ^10.1.0          # Device info
  logger: ^2.3.0                     # Logging
  uuid: ^4.4.0                       # UUID generation
  collection: ^1.18.0                # Collection utilities
  timeago: ^3.6.1                    # Relative time

  # ═══════════════════════════════════════════════════════════
  # PERMISSIONS & PLATFORM
  # ═══════════════════════════════════════════════════════════
  permission_handler: ^11.3.1        # Permissions
  local_auth: ^2.2.0                 # Biometrics

dev_dependencies:
  flutter_test:
    sdk: flutter

  # ═══════════════════════════════════════════════════════════
  # CODE GENERATION
  # ═══════════════════════════════════════════════════════════
  build_runner: ^2.4.9
  freezed: ^2.5.2
  json_serializable: ^6.8.0
  retrofit_generator: ^8.1.0
  riverpod_generator: ^2.4.0
  injectable_generator: ^2.6.1
  drift_dev: ^2.18.0

  # ═══════════════════════════════════════════════════════════
  # TESTING
  # ═══════════════════════════════════════════════════════════
  mocktail: ^1.0.3                   # Mocking
  bloc_test: ^9.1.7                  # BLoC testing
  fake_async: ^1.3.1                 # Async testing

  # ═══════════════════════════════════════════════════════════
  # LINTING & QUALITY
  # ═══════════════════════════════════════════════════════════
  very_good_analysis: ^6.0.0         # Lint rules
  custom_lint: ^0.6.4                # Custom lints
  riverpod_lint: ^2.3.10             # Riverpod lints

  # ═══════════════════════════════════════════════════════════
  # BUILD TOOLS
  # ═══════════════════════════════════════════════════════════
  flutter_launcher_icons: ^0.13.1    # App icons
  flutter_native_splash: ^2.4.0      # Splash screen

flutter:
  uses-material-design: true
  generate: true                     # l10n generation

  assets:
    - assets/images/
    - assets/icons/
    - assets/animations/
    - assets/fonts/
```

## Pakiety według kategorii

### State Management

| Pakiet | Użycie | Rekomendacja |
|--------|--------|--------------|
| flutter_riverpod | Primary state | ✅ Wybrany |
| flutter_bloc | Alternative | Dla dużych zespołów |
| provider | Simple state | Legacy |
| get | All-in-one | Quick prototypes |

### Networking

| Pakiet | Użycie |
|--------|--------|
| dio | HTTP client |
| retrofit | Type-safe API |
| graphql_flutter | GraphQL |
| web_socket_channel | WebSocket |

### Local Storage

| Pakiet | Użycie | Kiedy |
|--------|--------|-------|
| drift | SQLite | Main database |
| shared_preferences | KV simple | Settings |
| flutter_secure_storage | Secure KV | Tokens |
| hive | Fast KV | Cache (legacy) |

### UI Components

| Pakiet | Użycie |
|--------|--------|
| cached_network_image | Image loading + cache |
| flutter_svg | SVG rendering |
| shimmer | Loading skeletons |
| lottie | Animations |
| flutter_animate | Declarative animations |

### Forms

| Pakiet | Użycie |
|--------|--------|
| reactive_forms | Reactive form management |
| flutter_form_builder | Form widgets |
| form_validator | Validation rules |

## Code Generation Commands

```bash
# Generuj wszystko
flutter pub run build_runner build --delete-conflicting-outputs

# Watch mode (auto-regenerate)
flutter pub run build_runner watch --delete-conflicting-outputs

# Tylko freeze/json
flutter pub run build_runner build --build-filter="**.freezed.dart"
flutter pub run build_runner build --build-filter="**.g.dart"
```

## Linting Setup

### analysis_options.yaml

```yaml
include: package:very_good_analysis/analysis_options.yaml

analyzer:
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"
    - "**/*.gr.dart"
    - "lib/generated/**"
  errors:
    invalid_annotation_target: ignore

linter:
  rules:
    # Customizations
    public_member_api_docs: false
    lines_longer_than_80_chars: false

# Custom lint rules
custom_lint:
  rules:
    - riverpod_lint
```

## Dev Tools

### Flutter DevTools

```bash
# Uruchom DevTools
flutter pub global activate devtools
devtools
```

### Przydatne komendy

```bash
# Analiza projektu
flutter analyze

# Formatowanie
dart format lib/

# Sprawdzenie outdated packages
flutter pub outdated

# Upgrade packages
flutter pub upgrade --major-versions

# Clean build
flutter clean && flutter pub get

# Sprawdzenie rozmiaru aplikacji
flutter build apk --analyze-size
```

## Następne kroki

1. → [Essential Packages](./essential-packages.md) - szczegóły pakietów
2. → [Code Generation](./code-generation.md) - build_runner workflow
3. → [Dev Tools](./dev-tools.md) - narzędzia
