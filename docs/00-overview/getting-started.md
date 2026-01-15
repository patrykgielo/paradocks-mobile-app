# Getting Started

> Jak rozpocząć pracę z projektem Paradocks Mobile App

## Prerequisites

### 1. Flutter SDK

```bash
# macOS (Homebrew)
brew install flutter

# lub pobierz z https://docs.flutter.dev/get-started/install
```

Zweryfikuj instalację:
```bash
flutter doctor
```

Wszystkie checkmarks powinny być zielone dla platform, na które będziesz buildować.

### 2. IDE

**Rekomendowane:** VS Code z rozszerzeniami:
- Flutter
- Dart
- Flutter Widget Snippets
- Error Lens

**Alternatywa:** Android Studio / IntelliJ IDEA z Flutter plugin

### 3. Emulatory/Symulatory

**Android:**
```bash
# Zainstaluj Android Studio → AVD Manager → Create Virtual Device
```

**iOS (tylko macOS):**
```bash
# Zainstaluj Xcode z App Store
xcode-select --install
open -a Simulator
```

## Rozpoczęcie projektu

### Opcja A: Nowy projekt od zera

```bash
# Podstawowy projekt
flutter create paradocks_app

# Z Very Good CLI (rekomendowane)
dart pub global activate very_good_cli
very_good create flutter_app paradocks_app
```

### Opcja B: Klonowanie istniejącego repo

```bash
git clone <repo-url>
cd paradocks-mobile-app

# Instalacja zależności
flutter pub get

# Generowanie kodu (jeśli używamy code generation)
flutter pub run build_runner build --delete-conflicting-outputs

# Uruchomienie
flutter run
```

## Struktura minimalnego projektu

```
paradocks_app/
├── lib/
│   └── main.dart              # Punkt wejścia
├── test/
│   └── widget_test.dart       # Przykładowy test
├── android/                   # Konfiguracja Android
├── ios/                       # Konfiguracja iOS
├── pubspec.yaml              # Zależności
├── analysis_options.yaml     # Reguły lintera
└── README.md
```

## Minimalny main.dart

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Paradocks',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Paradocks'),
      ),
      body: const Center(
        child: Text('Hello, Paradocks!'),
      ),
    );
  }
}
```

## Podstawowe komendy

| Komenda | Opis |
|---------|------|
| `flutter run` | Uruchom aplikację |
| `flutter run -d chrome` | Uruchom w przeglądarce |
| `flutter run --release` | Uruchom w trybie release |
| `flutter test` | Uruchom testy |
| `flutter build apk` | Zbuduj APK (Android) |
| `flutter build ios` | Zbuduj dla iOS |
| `flutter pub get` | Pobierz zależności |
| `flutter pub upgrade` | Zaktualizuj zależności |
| `flutter clean` | Wyczyść build cache |
| `flutter doctor` | Sprawdź konfigurację |

## Hot Reload vs Hot Restart

| Feature | Hot Reload (r) | Hot Restart (R) |
|---------|---------------|-----------------|
| Zachowuje state | ✅ Tak | ❌ Nie |
| Szybkość | Bardzo szybki | Szybki |
| Kiedy używać | Zmiany w UI | Zmiany w logice init |

## Następne kroki

1. → [Flutter Fundamentals](./flutter-fundamentals.md) - poznaj podstawy
2. → [Project Structure](./project-structure.md) - zrozum strukturę
3. → [Architecture](../01-architecture/README.md) - wybierz architekturę
