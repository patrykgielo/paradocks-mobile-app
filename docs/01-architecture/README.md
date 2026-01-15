# 01 - Architecture

> Wzorce architektoniczne i organizacja kodu

## Zawartość

1. [Decision Guide](./decision-guide.md) - Jak wybrać architekturę
2. [Clean Architecture](./clean-architecture.md) - Zasady Clean Architecture
3. [MVVM Pattern](./mvvm-pattern.md) - Model-View-ViewModel
4. [BLoC Pattern](./bloc-pattern.md) - Business Logic Component
5. [Dependency Injection](./dependency-injection.md) - Wstrzykiwanie zależności
6. [Error Handling](./error-handling.md) - Obsługa błędów

## TL;DR - Wybrana architektura

Dla projektu Paradocks wybieramy:

```
Clean Architecture (Light) + MVVM + Riverpod
```

### Dlaczego?

| Cecha | Korzyść |
|-------|---------|
| **Separacja warstw** | Łatwe testowanie, wymienność komponentów |
| **Feature-first** | Skalowalna praca zespołowa |
| **Riverpod** | Type-safe state management bez BuildContext |
| **MVVM** | Czysta separacja UI od logiki |

## Warstwy aplikacji

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │    Pages    │  │   Widgets   │  │  Providers  │          │
│  │  (Screens)  │  │ (Components)│  │ (ViewModels)│          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
├─────────────────────────────────────────────────────────────┤
│                      DOMAIN LAYER                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  Entities   │  │  Use Cases  │  │ Repository  │          │
│  │  (Models)   │  │  (Interactors)│ │ (Abstract) │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
├─────────────────────────────────────────────────────────────┤
│                       DATA LAYER                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Models    │  │ DataSources │  │ Repository  │          │
│  │   (DTOs)    │  │(Remote/Local)│ │   (Impl)    │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

## Zasada zależności (Dependency Rule)

```
Presentation ──depends on──▶ Domain ◀──depends on── Data
                                │
                         (Domain is PURE)
```

**Kluczowa zasada:** Warstwa domenowa NIE zależy od żadnej innej warstwy.

## Quick Reference

### Która warstwa za co odpowiada?

| Warstwa | Odpowiedzialność | Przykłady klas |
|---------|------------------|----------------|
| **Presentation** | UI, user interaction | `LoginPage`, `LoginProvider`, `LoginButton` |
| **Domain** | Business logic, rules | `User`, `LoginUseCase`, `AuthRepository` (abstract) |
| **Data** | Data access, API, DB | `UserModel`, `AuthApiClient`, `AuthRepositoryImpl` |

### Przepływ danych

```
User Action → Provider → UseCase → Repository → DataSource → API/DB
                                                              │
User sees ← Provider ← UseCase ← Repository ← DataSource ←───┘
```

## Anti-patterns do unikania

### 1. Fat Widgets
```dart
// ❌ Źle - logika w widgecie
class LoginPage extends StatelessWidget {
  Future<void> _login() async {
    final response = await http.post('/api/login', ...);  // ❌
    final user = User.fromJson(response.body);            // ❌
    await SecureStorage.write('token', user.token);       // ❌
  }
}

// ✅ Dobrze - widget tylko wywołuje provider
class LoginPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return ElevatedButton(
      onPressed: () => ref.read(authProvider.notifier).login(email, password),
      child: Text('Login'),
    );
  }
}
```

### 2. God Classes
```dart
// ❌ Źle - jedna klasa robi wszystko
class UserService {
  void login() {}
  void logout() {}
  void fetchProfile() {}
  void updateProfile() {}
  void uploadAvatar() {}
  void sendNotification() {}
  void trackAnalytics() {}
}

// ✅ Dobrze - osobne klasy per odpowiedzialność
class LoginUseCase {}
class LogoutUseCase {}
class GetProfileUseCase {}
class UpdateProfileUseCase {}
```

### 3. Anemic Domain
```dart
// ❌ Źle - entity to tylko data holder
class User {
  final String name;
  final String email;
}

// ✅ Dobrze - entity może mieć logikę domenową
class User {
  final String name;
  final String email;
  final DateTime subscriptionEnds;

  bool get isSubscriptionActive => subscriptionEnds.isAfter(DateTime.now());
  bool get canAccessPremium => isSubscriptionActive;
}
```

## Następne kroki

1. → [Decision Guide](./decision-guide.md) - jeśli nie wiesz co wybrać
2. → [Clean Architecture](./clean-architecture.md) - szczegóły implementacji
3. → [MVVM Pattern](./mvvm-pattern.md) - wzorzec MVVM z Riverpod
