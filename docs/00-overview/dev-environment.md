# Development Environment

> Konfiguracja środowiska developerskiego

## IDE Setup

### VS Code (Rekomendowane)

#### Rozszerzenia

**Obowiązkowe:**
- [Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) - oficjalne rozszerzenie
- [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) - wsparcie języka

**Rekomendowane:**
- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) - błędy inline
- [Flutter Widget Snippets](https://marketplace.visualstudio.com/items?itemName=alexisvt.flutter-snippets) - snippety
- [Pubspec Assist](https://marketplace.visualstudio.com/items?itemName=jeroen-meijer.pubspec-assist) - zarządzanie dependencies
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - Git integration
- [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight) - TODO markers

#### settings.json

```json
{
  // Dart/Flutter
  "dart.flutterSdkPath": "/path/to/flutter",
  "dart.lineLength": 80,
  "dart.previewFlutterUiGuides": true,
  "dart.previewFlutterUiGuidesCustomTracking": true,
  "dart.showTodos": true,

  // Editor
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll": "explicit",
    "source.organizeImports": "explicit"
  },

  // Files
  "files.exclude": {
    "**/*.g.dart": true,
    "**/*.freezed.dart": true,
    "**/*.gr.dart": true
  },

  // Search
  "search.exclude": {
    "**/*.g.dart": true,
    "**/*.freezed.dart": true,
    "**/build": true,
    "**/.dart_tool": true
  }
}
```

#### launch.json

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Development",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_development.dart",
      "args": ["--flavor", "development"]
    },
    {
      "name": "Staging",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_staging.dart",
      "args": ["--flavor", "staging"]
    },
    {
      "name": "Production",
      "request": "launch",
      "type": "dart",
      "program": "lib/main_production.dart",
      "args": ["--flavor", "production"]
    },
    {
      "name": "Profile Mode",
      "request": "launch",
      "type": "dart",
      "flutterMode": "profile"
    }
  ]
}
```

### Android Studio / IntelliJ

1. Zainstaluj plugin Flutter (Settings → Plugins)
2. Zainstaluj plugin Dart
3. Skonfiguruj SDK path (Settings → Languages & Frameworks → Flutter)

## Flutter SDK

### Instalacja (macOS)

```bash
# Homebrew (rekomendowane)
brew install flutter

# lub ręcznie
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:$HOME/flutter/bin"
```

### Instalacja (Linux)

```bash
sudo snap install flutter --classic

# lub ręcznie
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:$HOME/flutter/bin"
```

### Instalacja (Windows)

1. Pobierz z https://docs.flutter.dev/get-started/install/windows
2. Rozpakuj do `C:\src\flutter`
3. Dodaj do PATH: `C:\src\flutter\bin`

### Weryfikacja

```bash
flutter doctor -v
```

Wymagane zielone checkmarki dla:
- Flutter (Channel stable)
- Android toolchain
- Xcode (tylko macOS)
- Chrome (dla web)
- VS Code / Android Studio

## Konfiguracja platform

### Android

1. Zainstaluj Android Studio
2. Otwórz SDK Manager
3. Zainstaluj:
   - Android SDK Platform
   - Android SDK Command-line Tools
   - Android SDK Build-Tools
   - Android Emulator

```bash
# Akceptacja licencji
flutter doctor --android-licenses
```

### iOS (tylko macOS)

```bash
# Xcode
xcode-select --install

# CocoaPods
sudo gem install cocoapods

# lub z Homebrew
brew install cocoapods
```

### Web

```bash
# Włączenie web support
flutter config --enable-web

# Uruchomienie
flutter run -d chrome
```

## Emulatory i urządzenia

### Android Emulator

```bash
# Lista dostępnych AVD
flutter emulators

# Uruchomienie
flutter emulators --launch <emulator_id>

# Utworzenie nowego AVD
# Android Studio → AVD Manager → Create Virtual Device
```

### iOS Simulator

```bash
# Otwórz symulator
open -a Simulator

# Lista dostępnych symulatorów
xcrun simctl list devices

# Uruchomienie konkretnego
xcrun simctl boot "iPhone 15 Pro"
```

### Fizyczne urządzenia

**Android:**
1. Włącz Developer Options (Settings → About → Tap Build Number 7x)
2. Włącz USB Debugging
3. Podłącz przez USB
4. Potwierdź na urządzeniu

**iOS:**
1. Podłącz przez USB
2. Trust computer na urządzeniu
3. W Xcode: Window → Devices and Simulators → Add device

## FVM (Flutter Version Management)

Zarządzanie wieloma wersjami Flutter w projektach.

```bash
# Instalacja
dart pub global activate fvm

# Instalacja wersji Flutter
fvm install 3.19.0

# Użycie w projekcie
fvm use 3.19.0

# Globalna wersja
fvm global 3.19.0
```

### .fvm/fvm_config.json
```json
{
  "flutterSdkVersion": "3.19.0",
  "flavors": {}
}
```

### VS Code z FVM

```json
// settings.json
{
  "dart.flutterSdkPath": ".fvm/flutter_sdk"
}
```

## Zmienne środowiskowe

### .env files

```bash
# .env.development
API_BASE_URL=https://dev-api.paradocks.com
API_KEY=dev_key_123

# .env.staging
API_BASE_URL=https://staging-api.paradocks.com
API_KEY=staging_key_456

# .env.production
API_BASE_URL=https://api.paradocks.com
API_KEY=prod_key_789
```

### Użycie z flutter_dotenv

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

void main() async {
  await dotenv.load(fileName: '.env.${const String.fromEnvironment('FLAVOR')}');
  runApp(MyApp());
}

// Dostęp
final apiUrl = dotenv.env['API_BASE_URL'];
```

### Kompilacja z zmiennymi

```bash
# Compile-time variables
flutter run --dart-define=FLAVOR=development
flutter run --dart-define=API_KEY=secret123
```

```dart
// Dostęp w kodzie
const flavor = String.fromEnvironment('FLAVOR');
const apiKey = String.fromEnvironment('API_KEY');
```

## Git Hooks

### pre-commit

```bash
#!/bin/sh
# .git/hooks/pre-commit

echo "Running Flutter analyze..."
flutter analyze
if [ $? -ne 0 ]; then
  echo "Flutter analyze failed. Please fix the issues before committing."
  exit 1
fi

echo "Running Flutter format check..."
dart format --set-exit-if-changed lib/
if [ $? -ne 0 ]; then
  echo "Code is not formatted. Run 'dart format lib/' to fix."
  exit 1
fi

echo "Running tests..."
flutter test
if [ $? -ne 0 ]; then
  echo "Tests failed. Please fix before committing."
  exit 1
fi

echo "All checks passed!"
```

### Używanie lefthook lub husky

```yaml
# lefthook.yml
pre-commit:
  parallel: true
  commands:
    analyze:
      run: flutter analyze
    format:
      run: dart format --set-exit-if-changed lib/
    test:
      run: flutter test
```

## Polecane aliasy (shell)

```bash
# ~/.zshrc lub ~/.bashrc
alias fl="flutter"
alias flr="flutter run"
alias flb="flutter build"
alias flt="flutter test"
alias flc="flutter clean"
alias flg="flutter pub get"
alias flbr="flutter pub run build_runner build --delete-conflicting-outputs"
alias flbw="flutter pub run build_runner watch --delete-conflicting-outputs"
alias fldoc="flutter doctor -v"
```

## Następne kroki

1. → [Project Structure](./project-structure.md) - struktura projektu
2. → [Tech Stack](./tech-stack.md) - wybrany stack
