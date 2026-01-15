# Dependency Injection

> Wstrzykiwanie zależności z get_it i injectable

## Przegląd

Dependency Injection (DI) to wzorzec, w którym obiekt otrzymuje swoje zależności z zewnątrz, zamiast tworzyć je samodzielnie.

### Dlaczego DI?

| Bez DI | Z DI |
|--------|------|
| Tight coupling | Loose coupling |
| Trudne testowanie | Łatwe mockowanie |
| Ukryte zależności | Jawne zależności |
| Trudna wymiana implementacji | Łatwa wymiana |

## Setup: get_it + injectable

### 1. Instalacja

```yaml
dependencies:
  get_it: ^7.7.0
  injectable: ^2.4.1

dev_dependencies:
  injectable_generator: ^2.6.1
  build_runner: ^2.4.9
```

### 2. Konfiguracja

```dart
// lib/di/injection.dart

import 'package:get_it/get_it.dart';
import 'package:injectable/injectable.dart';

import 'injection.config.dart';

final getIt = GetIt.instance;

@InjectableInit(
  initializerName: 'init',
  preferRelativeImports: true,
  asExtension: true,
)
Future<void> configureDependencies() async => getIt.init();
```

### 3. Inicjalizacja w main.dart

```dart
// lib/main.dart

import 'di/injection.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Inicjalizacja DI
  await configureDependencies();

  runApp(const MyApp());
}
```

### 4. Generowanie kodu

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

## Rejestracja zależności

### @injectable - Factory (nowa instancja za każdym razem)

```dart
@injectable
class TasksViewModel {
  final TaskRepository _repository;

  TasksViewModel(this._repository);
}
```

### @singleton - Jedna instancja na cały czas życia

```dart
@singleton
class AppConfig {
  final String apiUrl;
  final String appName;

  AppConfig({
    required this.apiUrl,
    required this.appName,
  });
}
```

### @lazySingleton - Singleton tworzony przy pierwszym użyciu

```dart
@lazySingleton
class AuthRepository implements IAuthRepository {
  final Dio _dio;
  final SecureStorage _storage;

  AuthRepository(this._dio, this._storage);
}
```

### @preResolve - Async singleton

```dart
@module
abstract class AppModule {
  @preResolve
  Future<SharedPreferences> get prefs => SharedPreferences.getInstance();

  @preResolve
  Future<FirebaseApp> get firebase => Firebase.initializeApp();
}
```

## Abstrakcje i implementacje

### Rejestracja implementacji

```dart
// Abstrakcja
abstract class AuthRepository {
  Future<User?> getCurrentUser();
  Future<User> login(String email, String password);
}

// Implementacja z @Injectable
@LazySingleton(as: AuthRepository)
class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource _remoteDataSource;
  final AuthLocalDataSource _localDataSource;

  AuthRepositoryImpl(this._remoteDataSource, this._localDataSource);

  @override
  Future<User?> getCurrentUser() async {
    // implementacja
  }

  @override
  Future<User> login(String email, String password) async {
    // implementacja
  }
}
```

## Moduły

Moduły grupują powiązane zależności i pozwalają rejestrować third-party klasy.

```dart
// lib/di/modules/network_module.dart

@module
abstract class NetworkModule {
  @lazySingleton
  Dio get dio => Dio(BaseOptions(
        baseUrl: 'https://api.paradocks.com/v1',
        connectTimeout: const Duration(seconds: 30),
        receiveTimeout: const Duration(seconds: 30),
      ))
        ..interceptors.addAll([
          LogInterceptor(requestBody: true, responseBody: true),
          AuthInterceptor(getIt<AuthLocalDataSource>()),
        ]);

  @lazySingleton
  NetworkInfo get networkInfo => NetworkInfoImpl(Connectivity());
}

// lib/di/modules/storage_module.dart

@module
abstract class StorageModule {
  @preResolve
  Future<SharedPreferences> get sharedPreferences =>
      SharedPreferences.getInstance();

  @lazySingleton
  FlutterSecureStorage get secureStorage => const FlutterSecureStorage(
        aOptions: AndroidOptions(encryptedSharedPreferences: true),
        iOptions: IOSOptions(accessibility: KeychainAccessibility.first_unlock),
      );
}

// lib/di/modules/firebase_module.dart

@module
abstract class FirebaseModule {
  @preResolve
  Future<FirebaseApp> get firebaseApp => Firebase.initializeApp();

  @lazySingleton
  FirebaseAuth get firebaseAuth => FirebaseAuth.instance;

  @lazySingleton
  FirebaseFirestore get firestore => FirebaseFirestore.instance;
}
```

## Environments

Różne konfiguracje dla dev/staging/prod.

### Definicja environments

```dart
// lib/di/injection.dart

const dev = Environment('dev');
const staging = Environment('staging');
const prod = Environment('prod');

@InjectableInit(
  initializerName: 'init',
  preferRelativeImports: true,
  asExtension: true,
)
Future<void> configureDependencies(String environment) async =>
    getIt.init(environment: environment);
```

### Rejestracja per environment

```dart
// Dev API
@dev
@LazySingleton(as: ApiConfig)
class DevApiConfig implements ApiConfig {
  @override
  String get baseUrl => 'https://dev-api.paradocks.com';

  @override
  bool get enableLogging => true;
}

// Prod API
@prod
@LazySingleton(as: ApiConfig)
class ProdApiConfig implements ApiConfig {
  @override
  String get baseUrl => 'https://api.paradocks.com';

  @override
  bool get enableLogging => false;
}
```

### Użycie w main.dart

```dart
// lib/main_development.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await configureDependencies('dev');
  runApp(const MyApp());
}

// lib/main_production.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await configureDependencies('prod');
  runApp(const MyApp());
}
```

## Integracja z Riverpod

### Provider dla get_it

```dart
// Pobieranie z get_it w Riverpod provider
@riverpod
AuthRepository authRepository(AuthRepositoryRef ref) {
  return getIt<AuthRepository>();
}

@riverpod
class Auth extends _$Auth {
  @override
  FutureOr<User?> build() {
    return ref.watch(authRepositoryProvider).getCurrentUser();
  }
}
```

### Alternatywa: Riverpod jako DI

Riverpod sam może służyć jako kontener DI:

```dart
// Bez get_it - tylko Riverpod
@riverpod
Dio dio(DioRef ref) {
  return Dio(BaseOptions(baseUrl: 'https://api.paradocks.com'));
}

@riverpod
AuthRemoteDataSource authRemoteDataSource(AuthRemoteDataSourceRef ref) {
  return AuthRemoteDataSourceImpl(ref.watch(dioProvider));
}

@riverpod
AuthRepository authRepository(AuthRepositoryRef ref) {
  return AuthRepositoryImpl(
    remoteDataSource: ref.watch(authRemoteDataSourceProvider),
    localDataSource: ref.watch(authLocalDataSourceProvider),
    networkInfo: ref.watch(networkInfoProvider),
  );
}
```

### Kiedy get_it vs Riverpod?

| get_it + injectable | Tylko Riverpod |
|---------------------|----------------|
| Znany pattern (service locator) | Mniej zależności |
| Łatwe użycie poza widgetami | Spójna architektura |
| Eager initialization | Lazy by default |
| Environment support | Override dla testów |

## Testowanie z DI

### Mock z get_it

```dart
void main() {
  late MockAuthRepository mockAuthRepository;

  setUp(() {
    mockAuthRepository = MockAuthRepository();

    // Resetuj i zarejestruj mocki
    getIt.reset();
    getIt.registerSingleton<AuthRepository>(mockAuthRepository);
  });

  test('should login user', () async {
    when(() => mockAuthRepository.login(any(), any()))
        .thenAnswer((_) async => testUser);

    final viewModel = getIt<LoginViewModel>();
    await viewModel.login('test@test.com', 'password');

    expect(viewModel.state.user, equals(testUser));
  });
}
```

### Override z Riverpod

```dart
void main() {
  test('should login user', () async {
    final container = ProviderContainer(
      overrides: [
        authRepositoryProvider.overrideWithValue(MockAuthRepository()),
      ],
    );

    when(() => container.read(authRepositoryProvider).login(any(), any()))
        .thenAnswer((_) async => testUser);

    await container.read(authProvider.notifier).login('test@test.com', 'pass');

    expect(container.read(authProvider).value, equals(testUser));
  });
}
```

## Struktura plików DI

```
lib/
├── di/
│   ├── injection.dart           # Główna konfiguracja
│   ├── injection.config.dart    # Wygenerowany plik
│   └── modules/
│       ├── network_module.dart
│       ├── storage_module.dart
│       ├── firebase_module.dart
│       └── datasource_module.dart
```

## Następne kroki

1. → [Error Handling](./error-handling.md) - obsługa błędów
2. → [State Management](../02-state-management/README.md) - Riverpod
3. → [Testing](../07-testing/README.md) - testowanie z mockami
