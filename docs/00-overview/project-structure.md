# Project Structure

> Zalecana struktura katalogów dla skalowalnych aplikacji Flutter

## Podejścia do organizacji kodu

### Feature-First (Rekomendowane)

Grupowanie kodu według funkcjonalności. **Najlepsze dla średnich i dużych projektów.**

```
lib/
├── core/                          # Współdzielone elementy
│   ├── constants/
│   │   ├── app_constants.dart
│   │   └── api_constants.dart
│   ├── errors/
│   │   ├── exceptions.dart
│   │   └── failures.dart
│   ├── extensions/
│   │   ├── string_extensions.dart
│   │   └── context_extensions.dart
│   ├── network/
│   │   ├── api_client.dart
│   │   └── network_info.dart
│   ├── theme/
│   │   ├── app_theme.dart
│   │   ├── app_colors.dart
│   │   └── app_typography.dart
│   ├── utils/
│   │   ├── validators.dart
│   │   └── formatters.dart
│   └── widgets/
│       ├── buttons/
│       ├── inputs/
│       └── loaders/
│
├── features/                      # Funkcjonalności
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── auth_local_datasource.dart
│   │   │   │   └── auth_remote_datasource.dart
│   │   │   ├── models/
│   │   │   │   └── user_model.dart
│   │   │   └── repositories/
│   │   │       └── auth_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── user.dart
│   │   │   ├── repositories/
│   │   │   │   └── auth_repository.dart
│   │   │   └── usecases/
│   │   │       ├── login.dart
│   │   │       └── logout.dart
│   │   └── presentation/
│   │       ├── bloc/              # lub providers/
│   │       │   ├── auth_bloc.dart
│   │       │   ├── auth_event.dart
│   │       │   └── auth_state.dart
│   │       ├── pages/
│   │       │   ├── login_page.dart
│   │       │   └── register_page.dart
│   │       └── widgets/
│   │           └── login_form.dart
│   │
│   ├── home/
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   │
│   └── settings/
│       ├── data/
│       ├── domain/
│       └── presentation/
│
├── l10n/                          # Lokalizacja
│   ├── app_en.arb
│   └── app_pl.arb
│
├── routing/                       # Nawigacja
│   ├── app_router.dart
│   └── routes.dart
│
├── di/                            # Dependency Injection
│   └── injection.dart
│
├── app.dart                       # Root widget
└── main.dart                      # Entry point
```

### Layer-First (Alternatywa)

Grupowanie kodu według warstw architektury. **Lepsze dla małych projektów.**

```
lib/
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
├── presentation/
│   ├── bloc/
│   ├── pages/
│   └── widgets/
└── main.dart
```

## Porównanie podejść

| Aspekt | Feature-First | Layer-First |
|--------|---------------|-------------|
| Skalowalność | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Praca zespołowa | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| Prostota | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Izolacja feature'ów | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| Reużywalność kodu | ⭐⭐⭐ | ⭐⭐⭐⭐ |

## Konwencje nazewnicze

### Pliki i katalogi
```
snake_case/
  snake_case.dart
```

### Klasy i enumy
```dart
class UserRepository {}           // UpperCamelCase
enum AuthStatus { authenticated } // UpperCamelCase
```

### Zmienne i funkcje
```dart
final userName = 'John';          // lowerCamelCase
void fetchUserData() {}           // lowerCamelCase
```

### Stałe
```dart
const MAX_RETRY_COUNT = 3;        // SCREAMING_SNAKE_CASE
// lub
const maxRetryCount = 3;          // lowerCamelCase (też akceptowane)
```

### Pliki testowe
```
test/
└── features/
    └── auth/
        └── presentation/
            └── bloc/
                └── auth_bloc_test.dart  # [name]_test.dart
```

## Struktura pojedynczego feature'a

```
features/auth/
├── data/                     # WARSTWA DANYCH
│   ├── datasources/          # Źródła danych
│   │   ├── auth_local_datasource.dart    # Cache, SecureStorage
│   │   └── auth_remote_datasource.dart   # API calls
│   ├── models/               # DTOs - Data Transfer Objects
│   │   ├── user_model.dart
│   │   └── login_request_model.dart
│   └── repositories/         # Implementacje repozytoriów
│       └── auth_repository_impl.dart
│
├── domain/                   # WARSTWA DOMENOWA (business logic)
│   ├── entities/             # Czyste obiekty biznesowe
│   │   └── user.dart
│   ├── repositories/         # Kontrakty (abstrakcje)
│   │   └── auth_repository.dart
│   └── usecases/            # Przypadki użycia
│       ├── login_usecase.dart
│       ├── logout_usecase.dart
│       └── get_current_user_usecase.dart
│
└── presentation/            # WARSTWA PREZENTACJI
    ├── bloc/                # State management
    │   ├── auth_bloc.dart
    │   ├── auth_event.dart
    │   └── auth_state.dart
    ├── pages/               # Ekrany (Screens)
    │   ├── login_page.dart
    │   ├── register_page.dart
    │   └── forgot_password_page.dart
    └── widgets/             # Komponenty UI specyficzne dla feature'a
        ├── login_form.dart
        └── social_login_buttons.dart
```

## Przykład: User Entity vs Model

```dart
// domain/entities/user.dart - CZYSTA encja biznesowa
class User {
  final String id;
  final String email;
  final String name;
  final DateTime createdAt;

  const User({
    required this.id,
    required this.email,
    required this.name,
    required this.createdAt,
  });
}

// data/models/user_model.dart - DTO z serializacją
@freezed
class UserModel with _$UserModel {
  const factory UserModel({
    required String id,
    required String email,
    required String name,
    @JsonKey(name: 'created_at') required DateTime createdAt,
  }) = _UserModel;

  factory UserModel.fromJson(Map<String, dynamic> json) =>
      _$UserModelFromJson(json);
}

// Konwersja Model → Entity
extension UserModelX on UserModel {
  User toEntity() => User(
        id: id,
        email: email,
        name: name,
        createdAt: createdAt,
      );
}
```

## Import conventions

### Relatywne vs absolutne importy

```dart
// ✅ Preferuj absolutne importy dla czytelności
import 'package:paradocks_app/features/auth/domain/entities/user.dart';
import 'package:paradocks_app/core/utils/validators.dart';

// ✅ Relatywne OK w obrębie tego samego feature'a
import '../domain/entities/user.dart';

// ❌ Unikaj głęboko zagnieżdżonych relatywnych
import '../../../../core/utils/validators.dart';
```

### Barrel files (index exports)

```dart
// features/auth/auth.dart - barrel file
export 'domain/entities/user.dart';
export 'domain/repositories/auth_repository.dart';
export 'presentation/bloc/auth_bloc.dart';

// Użycie
import 'package:paradocks_app/features/auth/auth.dart';
```

> ⚠️ **Warning:** Barrel files mogą spowalniać build i zwiększać rozmiar bundle. Używaj ostrożnie.

## Następne kroki

1. → [Tech Stack](./tech-stack.md) - wybrany stack
2. → [Architecture](../01-architecture/README.md) - szczegóły architektury
