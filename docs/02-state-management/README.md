# 02 - State Management

> Zarządzanie stanem aplikacji Flutter

## Zawartość

1. [Comparison](./comparison.md) - Porównanie rozwiązań
2. [Riverpod](./riverpod.md) - Szczegółowy przewodnik Riverpod
3. [Riverpod Generators](./riverpod-generators.md) - Code generation
4. [Provider Patterns](./provider-patterns.md) - Wzorce providerów
5. [State Patterns](./state-patterns.md) - Wzorce stanów

## TL;DR - Wybór dla Paradocks

```
Riverpod 2.x z riverpod_generator
```

### Dlaczego Riverpod?

| Cecha | Riverpod | BLoC | Provider |
|-------|----------|------|----------|
| Compile-time safety | ✅ | ❌ | ❌ |
| Bez BuildContext | ✅ | ❌ | ❌ |
| Auto-dispose | ✅ | Manual | ❌ |
| DevTools | ✅ | ✅ | ✅ |
| Code generation | ✅ | ❌ | ❌ |
| Testability | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Boilerplate | Niski | Wysoki | Niski |

## Koncepcje kluczowe

### Co to jest State?

```dart
// State = dane, które zmieniają UI
class AppState {
  final User? currentUser;        // Auth state
  final List<Task> tasks;         // Domain state
  final bool isLoading;           // UI state
  final ThemeMode themeMode;      // Preference state
}
```

### Rodzaje stanu

| Typ | Przykład | Scope | Persistence |
|-----|----------|-------|-------------|
| **UI State** | isLoading, selectedTab | Widget/Page | ❌ |
| **Domain State** | user, tasks, orders | Feature/App | Opcjonalnie |
| **App State** | theme, locale, auth | Global | ✅ |
| **Form State** | input values, errors | Widget | ❌ |

### Gdzie przechowywać stan?

```
Local Widget State (setState)
    └── Prosta animacja, form input

Scoped State (Riverpod w feature)
    └── Stan ekranu/feature

Global State (Riverpod global)
    └── Auth, settings, theme

Persistent State (Hive, SharedPrefs)
    └── Cache, preferences
```

## Quick Start z Riverpod

### 1. Setup

```yaml
dependencies:
  flutter_riverpod: ^2.5.0
  riverpod_annotation: ^2.3.0

dev_dependencies:
  riverpod_generator: ^2.4.0
  build_runner: ^2.4.9
```

### 2. ProviderScope

```dart
// lib/main.dart
void main() {
  runApp(
    const ProviderScope(
      child: MyApp(),
    ),
  );
}
```

### 3. Definiowanie Providera

```dart
// Z generatorem (rekomendowane)
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;

  void increment() => state++;
  void decrement() => state--;
}

// Ręcznie
final counterProvider = StateNotifierProvider<CounterNotifier, int>((ref) {
  return CounterNotifier();
});
```

### 4. Konsumowanie

```dart
class CounterPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);

    return Text('Count: $count');
  }
}
```

## Podstawowe typy providerów

| Typ | Kiedy używać | Przykład |
|-----|--------------|----------|
| `Provider` | Wartość tylko do odczytu | Config, computed values |
| `StateProvider` | Prosty mutable state | Counter, toggle |
| `FutureProvider` | Async data (one-time) | Fetch config |
| `StreamProvider` | Reactive data stream | Realtime updates |
| `NotifierProvider` | Complex state + actions | ViewModel |
| `AsyncNotifierProvider` | Async state + actions | API operations |

## Przepływ danych

```
┌─────────────────────────────────────────────────────────┐
│                        UI Layer                          │
│  ┌─────────────┐     ┌─────────────┐                    │
│  │   Widget    │────▶│   Widget    │                    │
│  │  (watch)    │     │  (listen)   │                    │
│  └─────────────┘     └─────────────┘                    │
│         │                   │                           │
│         ▼                   ▼                           │
├─────────────────────────────────────────────────────────┤
│                     Provider Layer                       │
│  ┌─────────────┐     ┌─────────────┐                    │
│  │  Notifier   │◄───▶│  Notifier   │                    │
│  │ (state)     │     │ (derived)   │                    │
│  └─────────────┘     └─────────────┘                    │
│         │                   │                           │
│         ▼                   ▼                           │
├─────────────────────────────────────────────────────────┤
│                   Repository Layer                       │
│  ┌─────────────────────────────────────┐                │
│  │           Repository                 │                │
│  │    (API + Cache + Business Logic)   │                │
│  └─────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────┘
```

## Najczęstsze błędy

### 1. Używanie ref.read w build

```dart
// ❌ Źle - nie będzie się odświeżać
@override
Widget build(BuildContext context, WidgetRef ref) {
  final count = ref.read(counterProvider);  // NIE REAGUJE NA ZMIANY
  return Text('$count');
}

// ✅ Dobrze
@override
Widget build(BuildContext context, WidgetRef ref) {
  final count = ref.watch(counterProvider);  // REAGUJE
  return Text('$count');
}
```

### 2. Nadmierne watch

```dart
// ❌ Źle - rebuild na każdą zmianę całego state
final state = ref.watch(userProvider);
return Text(state.name);

// ✅ Dobrze - rebuild tylko gdy zmienia się name
final name = ref.watch(userProvider.select((s) => s.name));
return Text(name);
```

### 3. Side effects w build

```dart
// ❌ Źle - side effect w build
@override
Widget build(BuildContext context, WidgetRef ref) {
  final user = ref.watch(authProvider);
  if (user == null) {
    Navigator.pushReplacement(...);  // ZŁEEE!
  }
}

// ✅ Dobrze - listen dla side effects
@override
Widget build(BuildContext context, WidgetRef ref) {
  ref.listen(authProvider, (prev, next) {
    if (next == null) {
      Navigator.pushReplacement(...);
    }
  });
}
```

## Następne kroki

1. → [Riverpod](./riverpod.md) - szczegółowy przewodnik
2. → [Provider Patterns](./provider-patterns.md) - wzorce
3. → [Architecture](../01-architecture/README.md) - integracja z architekturą
