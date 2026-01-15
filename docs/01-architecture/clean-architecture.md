# Clean Architecture

> Implementacja Clean Architecture w Flutter

## Przegląd

Clean Architecture to wzorzec architektoniczny stworzony przez Roberta C. Martina ("Uncle Bob"), który skupia się na:

1. **Niezależności od frameworków** - architektura nie zależy od bibliotek
2. **Testowalności** - logika biznesowa testowalna bez UI, DB, serwera
3. **Niezależności od UI** - UI może się zmieniać bez zmiany logiki
4. **Niezależności od bazy danych** - łatwa wymiana storage
5. **Niezależności od zewnętrznych agentów** - logika nie wie o świecie zewnętrznym

## Warstwy w Flutter

```
┌────────────────────────────────────────────────────┐
│                  PRESENTATION                       │
│         (UI, Widgets, Providers, Pages)            │
├────────────────────────────────────────────────────┤
│                     DOMAIN                          │
│       (Entities, UseCases, Repository Contracts)   │
├────────────────────────────────────────────────────┤
│                      DATA                           │
│    (Repository Impl, Models, DataSources, API)     │
└────────────────────────────────────────────────────┘
                        │
                        ▼
              External (Firebase, APIs, DB)
```

## Warstwa Domain

**Najważniejsza warstwa** - zawiera czystą logikę biznesową.

### Entities

Czyste obiekty biznesowe bez zależności od frameworków.

```dart
// lib/features/auth/domain/entities/user.dart

class User {
  final String id;
  final String email;
  final String name;
  final UserRole role;
  final DateTime createdAt;
  final SubscriptionPlan? subscription;

  const User({
    required this.id,
    required this.email,
    required this.name,
    required this.role,
    required this.createdAt,
    this.subscription,
  });

  // Logika domenowa może być w entity
  bool get isPremium => subscription?.isActive ?? false;

  bool get canAccessFeature => isPremium || role == UserRole.admin;

  User copyWith({
    String? name,
    SubscriptionPlan? subscription,
  }) {
    return User(
      id: id,
      email: email,
      name: name ?? this.name,
      role: role,
      createdAt: createdAt,
      subscription: subscription ?? this.subscription,
    );
  }
}

enum UserRole { user, moderator, admin }
```

### Repository Contracts (Abstractions)

Definiują **CO** robimy, nie **JAK**.

```dart
// lib/features/auth/domain/repositories/auth_repository.dart

abstract class AuthRepository {
  /// Returns current authenticated user or null
  Future<User?> getCurrentUser();

  /// Attempts login with email and password
  /// Returns [User] on success
  /// Throws [AuthException] on failure
  Future<User> login({
    required String email,
    required String password,
  });

  /// Registers a new user
  Future<User> register({
    required String email,
    required String password,
    required String name,
  });

  /// Logs out current user
  Future<void> logout();

  /// Stream of auth state changes
  Stream<User?> get authStateChanges;
}
```

### Use Cases

Pojedyncza akcja biznesowa - jeden use case = jedna operacja.

```dart
// lib/features/auth/domain/usecases/login_usecase.dart

class LoginUseCase {
  final AuthRepository _repository;

  LoginUseCase(this._repository);

  Future<User> call({
    required String email,
    required String password,
  }) async {
    // Walidacja biznesowa
    if (email.isEmpty || password.isEmpty) {
      throw const AuthException.invalidCredentials();
    }

    // Delegacja do repository
    return _repository.login(email: email, password: password);
  }
}

// Użycie
final loginUseCase = LoginUseCase(authRepository);
final user = await loginUseCase(email: 'test@test.com', password: '123456');
```

#### Pattern: Callable Class

```dart
// Use case jako callable class
class GetUserProfileUseCase {
  final UserRepository _repository;

  GetUserProfileUseCase(this._repository);

  // `call` pozwala wywoływać obiekt jak funkcję
  Future<User> call(String userId) {
    return _repository.getUserById(userId);
  }
}

// Użycie
final user = await getUserProfileUseCase('user_123');
// zamiast
final user = await getUserProfileUseCase.execute('user_123');
```

---

## Warstwa Data

Implementacja dostępu do danych.

### Models (DTOs)

Reprezentacja danych z API/DB z serializacją.

```dart
// lib/features/auth/data/models/user_model.dart

import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_model.freezed.dart';
part 'user_model.g.dart';

@freezed
class UserModel with _$UserModel {
  const UserModel._();

  const factory UserModel({
    required String id,
    required String email,
    required String name,
    required String role,
    @JsonKey(name: 'created_at') required DateTime createdAt,
    @JsonKey(name: 'subscription') SubscriptionModel? subscription,
  }) = _UserModel;

  factory UserModel.fromJson(Map<String, dynamic> json) =>
      _$UserModelFromJson(json);

  // Konwersja do Entity
  User toEntity() => User(
        id: id,
        email: email,
        name: name,
        role: UserRole.values.firstWhere(
          (r) => r.name == role,
          orElse: () => UserRole.user,
        ),
        createdAt: createdAt,
        subscription: subscription?.toEntity(),
      );
}

// Factory z Entity (do wysyłki na API)
extension UserModelFactory on UserModel {
  static UserModel fromEntity(User user) => UserModel(
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role.name,
        createdAt: user.createdAt,
        subscription: user.subscription != null
            ? SubscriptionModel.fromEntity(user.subscription!)
            : null,
      );
}
```

### DataSources

Źródła danych - API, lokalna baza, cache.

```dart
// lib/features/auth/data/datasources/auth_remote_datasource.dart

abstract class AuthRemoteDataSource {
  Future<UserModel> login(String email, String password);
  Future<UserModel> register(String email, String password, String name);
  Future<void> logout();
  Future<UserModel?> getCurrentUser();
}

class AuthRemoteDataSourceImpl implements AuthRemoteDataSource {
  final Dio _dio;

  AuthRemoteDataSourceImpl(this._dio);

  @override
  Future<UserModel> login(String email, String password) async {
    try {
      final response = await _dio.post(
        '/auth/login',
        data: {'email': email, 'password': password},
      );
      return UserModel.fromJson(response.data['user']);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  @override
  Future<UserModel> register(String email, String password, String name) async {
    try {
      final response = await _dio.post(
        '/auth/register',
        data: {'email': email, 'password': password, 'name': name},
      );
      return UserModel.fromJson(response.data['user']);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  @override
  Future<void> logout() async {
    await _dio.post('/auth/logout');
  }

  @override
  Future<UserModel?> getCurrentUser() async {
    try {
      final response = await _dio.get('/auth/me');
      return UserModel.fromJson(response.data['user']);
    } on DioException catch (e) {
      if (e.response?.statusCode == 401) return null;
      throw _handleError(e);
    }
  }

  Exception _handleError(DioException e) {
    if (e.response?.statusCode == 401) {
      return const AuthException.invalidCredentials();
    }
    if (e.response?.statusCode == 409) {
      return const AuthException.emailAlreadyInUse();
    }
    return AuthException.serverError(e.message ?? 'Unknown error');
  }
}
```

```dart
// lib/features/auth/data/datasources/auth_local_datasource.dart

abstract class AuthLocalDataSource {
  Future<void> saveToken(String token);
  Future<String?> getToken();
  Future<void> deleteToken();
  Future<void> cacheUser(UserModel user);
  Future<UserModel?> getCachedUser();
}

class AuthLocalDataSourceImpl implements AuthLocalDataSource {
  final FlutterSecureStorage _secureStorage;
  final SharedPreferences _prefs;

  AuthLocalDataSourceImpl(this._secureStorage, this._prefs);

  static const _tokenKey = 'auth_token';
  static const _userKey = 'cached_user';

  @override
  Future<void> saveToken(String token) =>
      _secureStorage.write(key: _tokenKey, value: token);

  @override
  Future<String?> getToken() => _secureStorage.read(key: _tokenKey);

  @override
  Future<void> deleteToken() => _secureStorage.delete(key: _tokenKey);

  @override
  Future<void> cacheUser(UserModel user) =>
      _prefs.setString(_userKey, jsonEncode(user.toJson()));

  @override
  Future<UserModel?> getCachedUser() {
    final json = _prefs.getString(_userKey);
    if (json == null) return Future.value(null);
    return Future.value(UserModel.fromJson(jsonDecode(json)));
  }
}
```

### Repository Implementation

Łączy różne źródła danych i implementuje kontrakt z Domain.

```dart
// lib/features/auth/data/repositories/auth_repository_impl.dart

class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource _remoteDataSource;
  final AuthLocalDataSource _localDataSource;
  final NetworkInfo _networkInfo;

  final _authStateController = StreamController<User?>.broadcast();

  AuthRepositoryImpl({
    required AuthRemoteDataSource remoteDataSource,
    required AuthLocalDataSource localDataSource,
    required NetworkInfo networkInfo,
  })  : _remoteDataSource = remoteDataSource,
        _localDataSource = localDataSource,
        _networkInfo = networkInfo;

  @override
  Stream<User?> get authStateChanges => _authStateController.stream;

  @override
  Future<User?> getCurrentUser() async {
    // Sprawdź cache najpierw
    final cachedUser = await _localDataSource.getCachedUser();

    if (await _networkInfo.isConnected) {
      try {
        final remoteUser = await _remoteDataSource.getCurrentUser();
        if (remoteUser != null) {
          await _localDataSource.cacheUser(remoteUser);
          final entity = remoteUser.toEntity();
          _authStateController.add(entity);
          return entity;
        }
      } catch (_) {
        // Fallback to cache if remote fails
      }
    }

    final entity = cachedUser?.toEntity();
    _authStateController.add(entity);
    return entity;
  }

  @override
  Future<User> login({
    required String email,
    required String password,
  }) async {
    if (!await _networkInfo.isConnected) {
      throw const AuthException.noInternet();
    }

    final userModel = await _remoteDataSource.login(email, password);
    await _localDataSource.cacheUser(userModel);

    final entity = userModel.toEntity();
    _authStateController.add(entity);
    return entity;
  }

  @override
  Future<User> register({
    required String email,
    required String password,
    required String name,
  }) async {
    if (!await _networkInfo.isConnected) {
      throw const AuthException.noInternet();
    }

    final userModel = await _remoteDataSource.register(email, password, name);
    await _localDataSource.cacheUser(userModel);

    final entity = userModel.toEntity();
    _authStateController.add(entity);
    return entity;
  }

  @override
  Future<void> logout() async {
    await _remoteDataSource.logout();
    await _localDataSource.deleteToken();
    _authStateController.add(null);
  }
}
```

---

## Warstwa Presentation

UI i state management.

```dart
// lib/features/auth/presentation/providers/auth_provider.dart

// Szczegóły w sekcji State Management
@riverpod
class Auth extends _$Auth {
  @override
  FutureOr<User?> build() {
    return ref.watch(getCurrentUserUseCaseProvider).call();
  }

  Future<void> login(String email, String password) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(
      () => ref.read(loginUseCaseProvider).call(
            email: email,
            password: password,
          ),
    );
  }

  Future<void> logout() async {
    await ref.read(logoutUseCaseProvider).call();
    state = const AsyncData(null);
  }
}
```

---

## Przepływ danych - przykład Login

```
┌──────────────────────────────────────────────────────────────────┐
│  1. User taps "Login" button                                     │
│     └──▶ LoginPage calls authProvider.login(email, password)     │
├──────────────────────────────────────────────────────────────────┤
│  2. AuthProvider (Presentation)                                  │
│     └──▶ Calls LoginUseCase(email, password)                     │
├──────────────────────────────────────────────────────────────────┤
│  3. LoginUseCase (Domain)                                        │
│     └──▶ Validates input                                         │
│     └──▶ Calls authRepository.login(email, password)             │
├──────────────────────────────────────────────────────────────────┤
│  4. AuthRepositoryImpl (Data)                                    │
│     └──▶ Checks network connectivity                             │
│     └──▶ Calls remoteDataSource.login(email, password)           │
├──────────────────────────────────────────────────────────────────┤
│  5. AuthRemoteDataSource (Data)                                  │
│     └──▶ Makes HTTP POST to /auth/login                          │
│     └──▶ Returns UserModel                                       │
├──────────────────────────────────────────────────────────────────┤
│  6. AuthRepositoryImpl (Data)                                    │
│     └──▶ Caches UserModel locally                                │
│     └──▶ Converts UserModel to User Entity                       │
│     └──▶ Returns User                                            │
├──────────────────────────────────────────────────────────────────┤
│  7. AuthProvider (Presentation)                                  │
│     └──▶ Updates state with User                                 │
│     └──▶ UI rebuilds showing logged-in state                     │
└──────────────────────────────────────────────────────────────────┘
```

## Kiedy uprościć?

Clean Architecture w pełnej formie może być przesadą. Uprość gdy:

- **Prosty CRUD** - pomiń Use Cases, idź Repository → Provider
- **Mała aplikacja** - jedna warstwa data/presentation wystarczy
- **Prototyp** - nie potrzebujesz abstrakcji

### Light Clean Architecture

```dart
// Bez Use Cases - bezpośrednio Repository → Provider
@riverpod
class Auth extends _$Auth {
  @override
  FutureOr<User?> build() {
    return ref.watch(authRepositoryProvider).getCurrentUser();
  }

  Future<void> login(String email, String password) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(
      () => ref.read(authRepositoryProvider).login(
            email: email,
            password: password,
          ),
    );
  }
}
```

## Następne kroki

1. → [MVVM Pattern](./mvvm-pattern.md) - implementacja z Riverpod
2. → [Dependency Injection](./dependency-injection.md) - wiring dependencies
3. → [Error Handling](./error-handling.md) - obsługa błędów
