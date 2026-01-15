# Error Handling

> Strategia obsługi błędów w aplikacji Flutter

## Przegląd

Dobrze zaprojektowana obsługa błędów to:
- **Graceful degradation** - aplikacja nie crashuje
- **User-friendly messages** - zrozumiałe komunikaty
- **Developer insights** - szczegóły do debugowania
- **Recoverability** - możliwość retry

## Architektura błędów

```
┌─────────────────────────────────────────────────────────────┐
│                       PRESENTATION                           │
│  ┌─────────────┐                                            │
│  │   Show UI   │ ◄─── User-friendly message                 │
│  │   Error     │                                            │
│  └─────────────┘                                            │
├─────────────────────────────────────────────────────────────┤
│                         DOMAIN                               │
│  ┌─────────────┐                                            │
│  │   Failure   │ ◄─── Abstract failure types                │
│  │   Types     │                                            │
│  └─────────────┘                                            │
├─────────────────────────────────────────────────────────────┤
│                          DATA                                │
│  ┌─────────────┐     ┌─────────────┐                        │
│  │  Exception  │ ──▶ │   Failure   │ Transform              │
│  │  (thrown)   │     │  (returned) │                        │
│  └─────────────┘     └─────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

## Failure Classes (Domain Layer)

### Bazowa klasa Failure

```dart
// lib/core/errors/failures.dart

import 'package:freezed_annotation/freezed_annotation.dart';

part 'failures.freezed.dart';

/// Base failure class for domain layer
@freezed
sealed class Failure with _$Failure {
  const Failure._();

  // Network failures
  const factory Failure.network({
    required String message,
    int? statusCode,
  }) = NetworkFailure;

  const factory Failure.noInternet() = NoInternetFailure;

  const factory Failure.timeout() = TimeoutFailure;

  // Auth failures
  const factory Failure.unauthorized() = UnauthorizedFailure;

  const factory Failure.invalidCredentials() = InvalidCredentialsFailure;

  const factory Failure.sessionExpired() = SessionExpiredFailure;

  // Server failures
  const factory Failure.serverError({
    required String message,
    int? statusCode,
  }) = ServerFailure;

  const factory Failure.notFound({String? resource}) = NotFoundFailure;

  // Client failures
  const factory Failure.validation({
    required Map<String, List<String>> errors,
  }) = ValidationFailure;

  const factory Failure.unknown({
    required String message,
    Object? originalError,
  }) = UnknownFailure;

  // Cache failures
  const factory Failure.cache({String? message}) = CacheFailure;

  /// User-friendly message for UI
  String get userMessage => switch (this) {
        NetworkFailure(:final message) => message,
        NoInternetFailure() => 'No internet connection. Please check your network.',
        TimeoutFailure() => 'Request timed out. Please try again.',
        UnauthorizedFailure() => 'You are not authorized to perform this action.',
        InvalidCredentialsFailure() => 'Invalid email or password.',
        SessionExpiredFailure() => 'Your session has expired. Please login again.',
        ServerFailure(:final message) => message,
        NotFoundFailure(:final resource) => '${resource ?? 'Resource'} not found.',
        ValidationFailure() => 'Please check your input and try again.',
        UnknownFailure(:final message) => message,
        CacheFailure() => 'Failed to load cached data.',
      };

  /// Whether this failure is recoverable (can retry)
  bool get isRecoverable => switch (this) {
        NoInternetFailure() => true,
        TimeoutFailure() => true,
        ServerFailure(statusCode: final code) => code != null && code >= 500,
        _ => false,
      };
}
```

### Feature-specific failures

```dart
// lib/features/auth/domain/failures/auth_failure.dart

@freezed
sealed class AuthFailure with _$AuthFailure {
  const AuthFailure._();

  const factory AuthFailure.invalidCredentials() = _InvalidCredentials;
  const factory AuthFailure.emailAlreadyInUse() = _EmailAlreadyInUse;
  const factory AuthFailure.weakPassword() = _WeakPassword;
  const factory AuthFailure.userDisabled() = _UserDisabled;
  const factory AuthFailure.tooManyRequests() = _TooManyRequests;
  const factory AuthFailure.unknown(String message) = _Unknown;

  String get message => switch (this) {
        _InvalidCredentials() => 'Invalid email or password',
        _EmailAlreadyInUse() => 'This email is already registered',
        _WeakPassword() => 'Password is too weak',
        _UserDisabled() => 'This account has been disabled',
        _TooManyRequests() => 'Too many attempts. Please try again later',
        _Unknown(:final message) => message,
      };
}
```

## Exceptions (Data Layer)

### Custom Exceptions

```dart
// lib/core/errors/exceptions.dart

/// Base exception for API errors
class ApiException implements Exception {
  final String message;
  final int? statusCode;
  final dynamic data;

  const ApiException({
    required this.message,
    this.statusCode,
    this.data,
  });

  @override
  String toString() => 'ApiException: $message (code: $statusCode)';
}

/// No internet connection
class NoInternetException implements Exception {
  const NoInternetException();

  @override
  String toString() => 'NoInternetException: No internet connection';
}

/// Request timeout
class TimeoutException implements Exception {
  const TimeoutException();

  @override
  String toString() => 'TimeoutException: Request timed out';
}

/// Cache related exceptions
class CacheException implements Exception {
  final String? message;

  const CacheException([this.message]);

  @override
  String toString() => 'CacheException: ${message ?? 'Cache error'}';
}
```

## Exception to Failure Mapping

### W Repository

```dart
// lib/features/auth/data/repositories/auth_repository_impl.dart

class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource _remoteDataSource;

  @override
  Future<Either<Failure, User>> login({
    required String email,
    required String password,
  }) async {
    try {
      final userModel = await _remoteDataSource.login(email, password);
      return Right(userModel.toEntity());
    } on ApiException catch (e) {
      return Left(_mapApiException(e));
    } on NoInternetException {
      return const Left(Failure.noInternet());
    } on TimeoutException {
      return const Left(Failure.timeout());
    } catch (e) {
      return Left(Failure.unknown(
        message: 'An unexpected error occurred',
        originalError: e,
      ));
    }
  }

  Failure _mapApiException(ApiException e) {
    return switch (e.statusCode) {
      401 => const Failure.invalidCredentials(),
      403 => const Failure.unauthorized(),
      404 => const Failure.notFound(),
      422 => Failure.validation(errors: _parseValidationErrors(e.data)),
      >= 500 => Failure.serverError(
          message: e.message,
          statusCode: e.statusCode,
        ),
      _ => Failure.network(
          message: e.message,
          statusCode: e.statusCode,
        ),
    };
  }

  Map<String, List<String>> _parseValidationErrors(dynamic data) {
    if (data is Map<String, dynamic>) {
      final errors = data['errors'];
      if (errors is Map<String, dynamic>) {
        return errors.map((key, value) => MapEntry(
              key,
              (value as List).cast<String>(),
            ));
      }
    }
    return {};
  }
}
```

## Either Pattern (Functional Error Handling)

### Użycie dartz

```dart
import 'package:dartz/dartz.dart';

// Repository zwraca Either<Failure, Success>
abstract class AuthRepository {
  Future<Either<Failure, User>> login({
    required String email,
    required String password,
  });
}

// Użycie w UseCase
class LoginUseCase {
  final AuthRepository _repository;

  LoginUseCase(this._repository);

  Future<Either<Failure, User>> call({
    required String email,
    required String password,
  }) async {
    // Walidacja
    if (email.isEmpty) {
      return const Left(Failure.validation(
        errors: {'email': ['Email is required']},
      ));
    }

    return _repository.login(email: email, password: password);
  }
}

// Użycie w Presentation
@riverpod
class Auth extends _$Auth {
  @override
  FutureOr<User?> build() async {
    final result = await ref.read(getCurrentUserUseCaseProvider).call();
    return result.fold(
      (failure) => null,
      (user) => user,
    );
  }

  Future<void> login(String email, String password) async {
    state = const AsyncLoading();

    final result = await ref.read(loginUseCaseProvider).call(
          email: email,
          password: password,
        );

    state = result.fold(
      (failure) => AsyncError(failure, StackTrace.current),
      (user) => AsyncData(user),
    );
  }
}
```

### Bez dartz (prostsze podejście)

```dart
// Sealed class Result
sealed class Result<T> {
  const Result();
}

class Success<T> extends Result<T> {
  final T data;
  const Success(this.data);
}

class Error<T> extends Result<T> {
  final Failure failure;
  const Error(this.failure);
}

// Użycie
Future<Result<User>> login(String email, String password) async {
  try {
    final user = await _remoteDataSource.login(email, password);
    return Success(user.toEntity());
  } catch (e) {
    return Error(_mapException(e));
  }
}

// Pattern matching
final result = await authRepository.login(email, password);

switch (result) {
  case Success(:final data):
    // Handle success
    print('Logged in as ${data.name}');
  case Error(:final failure):
    // Handle error
    showError(failure.userMessage);
}
```

## Global Error Handling

### Flutter Error Boundary

```dart
// lib/main.dart

void main() {
  // Catch Flutter framework errors
  FlutterError.onError = (details) {
    FlutterError.presentError(details);
    // Log to Crashlytics/Sentry
    FirebaseCrashlytics.instance.recordFlutterFatalError(details);
  };

  // Catch async errors
  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };

  runApp(const MyApp());
}
```

### Error Boundary Widget

```dart
class ErrorBoundary extends StatefulWidget {
  final Widget child;
  final Widget Function(Object error, StackTrace? stack)? errorBuilder;

  const ErrorBoundary({
    super.key,
    required this.child,
    this.errorBuilder,
  });

  @override
  State<ErrorBoundary> createState() => _ErrorBoundaryState();
}

class _ErrorBoundaryState extends State<ErrorBoundary> {
  Object? _error;
  StackTrace? _stackTrace;

  @override
  void initState() {
    super.initState();
    // Override error handler for this subtree
    FlutterError.onError = _handleError;
  }

  void _handleError(FlutterErrorDetails details) {
    setState(() {
      _error = details.exception;
      _stackTrace = details.stack;
    });
    // Log error
    FirebaseCrashlytics.instance.recordFlutterError(details);
  }

  @override
  Widget build(BuildContext context) {
    if (_error != null) {
      return widget.errorBuilder?.call(_error!, _stackTrace) ??
          ErrorScreen(
            error: _error!,
            onRetry: () => setState(() {
              _error = null;
              _stackTrace = null;
            }),
          );
    }
    return widget.child;
  }
}
```

## UI Error Handling

### Error states w UI

```dart
class TasksPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tasksAsync = ref.watch(tasksProvider);

    return tasksAsync.when(
      data: (tasks) => TasksList(tasks: tasks),
      loading: () => const LoadingIndicator(),
      error: (error, stack) => ErrorView(
        error: error,
        onRetry: () => ref.invalidate(tasksProvider),
      ),
    );
  }
}

class ErrorView extends StatelessWidget {
  final Object error;
  final VoidCallback? onRetry;

  const ErrorView({
    super.key,
    required this.error,
    this.onRetry,
  });

  @override
  Widget build(BuildContext context) {
    final failure = error is Failure ? error : null;

    return Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(
            _getIcon(failure),
            size: 64,
            color: Theme.of(context).colorScheme.error,
          ),
          const SizedBox(height: 16),
          Text(
            failure?.userMessage ?? 'Something went wrong',
            textAlign: TextAlign.center,
            style: Theme.of(context).textTheme.titleMedium,
          ),
          if (failure?.isRecoverable ?? false) ...[
            const SizedBox(height: 24),
            ElevatedButton.icon(
              onPressed: onRetry,
              icon: const Icon(Icons.refresh),
              label: const Text('Try Again'),
            ),
          ],
        ],
      ),
    );
  }

  IconData _getIcon(Failure? failure) {
    return switch (failure) {
      NoInternetFailure() => Icons.wifi_off,
      TimeoutFailure() => Icons.timer_off,
      UnauthorizedFailure() => Icons.lock,
      NotFoundFailure() => Icons.search_off,
      _ => Icons.error_outline,
    };
  }
}
```

### Snackbar errors

```dart
extension BuildContextX on BuildContext {
  void showErrorSnackBar(Failure failure) {
    ScaffoldMessenger.of(this).showSnackBar(
      SnackBar(
        content: Text(failure.userMessage),
        backgroundColor: Theme.of(this).colorScheme.error,
        action: failure.isRecoverable
            ? SnackBarAction(
                label: 'Retry',
                textColor: Colors.white,
                onPressed: () {
                  // Trigger retry
                },
              )
            : null,
      ),
    );
  }
}
```

## Logging

```dart
// lib/core/utils/logger.dart

import 'package:logger/logger.dart';

final logger = Logger(
  printer: PrettyPrinter(
    methodCount: 2,
    errorMethodCount: 8,
    lineLength: 120,
    colors: true,
    printEmojis: true,
  ),
);

// Użycie
logger.d('Debug message');
logger.i('Info message');
logger.w('Warning message');
logger.e('Error message', error: exception, stackTrace: stackTrace);
```

## Następne kroki

1. → [State Management](../02-state-management/README.md) - obsługa błędów w providerach
2. → [API Networking](../03-api-networking/README.md) - HTTP error handling
3. → [Testing](../07-testing/README.md) - testowanie error paths
