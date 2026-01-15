# BLoC Pattern

> Business Logic Component - alternatywa dla MVVM

## Przegląd

BLoC (Business Logic Component) to wzorzec architektoniczny stworzony przez Google, który separuje logikę biznesową od UI używając Streams.

```
┌─────────┐   Events    ┌─────────┐   States   ┌─────────┐
│   UI    │ ─────────▶ │   BLoC  │ ─────────▶│   UI    │
│ (View)  │            │ (Logic) │            │ (View)  │
└─────────┘            └─────────┘            └─────────┘
```

## Kiedy BLoC zamiast Riverpod?

| Scenariusz | BLoC | Riverpod |
|------------|------|----------|
| Duży zespół z wieloma juniorami | ✅ | |
| Skomplikowane flows event-driven | ✅ | |
| Potrzeba DevTools debugging | ✅ | |
| Mniejszy boilerplate | | ✅ |
| Compile-time safety | | ✅ |
| Prostsze testowanie | | ✅ |

## Setup

```yaml
dependencies:
  flutter_bloc: ^8.1.5
  equatable: ^2.0.5

dev_dependencies:
  bloc_test: ^9.1.7
```

## Implementacja

### Events

```dart
// lib/features/auth/presentation/bloc/auth_event.dart

import 'package:equatable/equatable.dart';

sealed class AuthEvent extends Equatable {
  const AuthEvent();

  @override
  List<Object?> get props => [];
}

final class AuthLoginRequested extends AuthEvent {
  final String email;
  final String password;

  const AuthLoginRequested({
    required this.email,
    required this.password,
  });

  @override
  List<Object?> get props => [email, password];
}

final class AuthLogoutRequested extends AuthEvent {
  const AuthLogoutRequested();
}

final class AuthCheckRequested extends AuthEvent {
  const AuthCheckRequested();
}
```

### States

```dart
// lib/features/auth/presentation/bloc/auth_state.dart

import 'package:equatable/equatable.dart';

sealed class AuthState extends Equatable {
  const AuthState();

  @override
  List<Object?> get props => [];
}

final class AuthInitial extends AuthState {
  const AuthInitial();
}

final class AuthLoading extends AuthState {
  const AuthLoading();
}

final class AuthAuthenticated extends AuthState {
  final User user;

  const AuthAuthenticated(this.user);

  @override
  List<Object?> get props => [user];
}

final class AuthUnauthenticated extends AuthState {
  const AuthUnauthenticated();
}

final class AuthFailure extends AuthState {
  final String message;

  const AuthFailure(this.message);

  @override
  List<Object?> get props => [message];
}
```

### BLoC

```dart
// lib/features/auth/presentation/bloc/auth_bloc.dart

import 'package:flutter_bloc/flutter_bloc.dart';

class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final LoginUseCase _loginUseCase;
  final LogoutUseCase _logoutUseCase;
  final GetCurrentUserUseCase _getCurrentUserUseCase;

  AuthBloc({
    required LoginUseCase loginUseCase,
    required LogoutUseCase logoutUseCase,
    required GetCurrentUserUseCase getCurrentUserUseCase,
  })  : _loginUseCase = loginUseCase,
        _logoutUseCase = logoutUseCase,
        _getCurrentUserUseCase = getCurrentUserUseCase,
        super(const AuthInitial()) {
    on<AuthCheckRequested>(_onCheckRequested);
    on<AuthLoginRequested>(_onLoginRequested);
    on<AuthLogoutRequested>(_onLogoutRequested);
  }

  Future<void> _onCheckRequested(
    AuthCheckRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(const AuthLoading());

    final result = await _getCurrentUserUseCase();

    result.fold(
      (failure) => emit(const AuthUnauthenticated()),
      (user) => user != null
          ? emit(AuthAuthenticated(user))
          : emit(const AuthUnauthenticated()),
    );
  }

  Future<void> _onLoginRequested(
    AuthLoginRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(const AuthLoading());

    final result = await _loginUseCase(
      email: event.email,
      password: event.password,
    );

    result.fold(
      (failure) => emit(AuthFailure(failure.userMessage)),
      (user) => emit(AuthAuthenticated(user)),
    );
  }

  Future<void> _onLogoutRequested(
    AuthLogoutRequested event,
    Emitter<AuthState> emit,
  ) async {
    await _logoutUseCase();
    emit(const AuthUnauthenticated());
  }
}
```

## Użycie w UI

### Provider

```dart
// lib/main.dart lub feature-level

BlocProvider(
  create: (context) => AuthBloc(
    loginUseCase: getIt<LoginUseCase>(),
    logoutUseCase: getIt<LogoutUseCase>(),
    getCurrentUserUseCase: getIt<GetCurrentUserUseCase>(),
  )..add(const AuthCheckRequested()),
  child: const MyApp(),
)
```

### Consumer Widget

```dart
class LoginPage extends StatelessWidget {
  const LoginPage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocConsumer<AuthBloc, AuthState>(
      listener: (context, state) {
        // Side effects
        if (state is AuthFailure) {
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(content: Text(state.message)),
          );
        }
        if (state is AuthAuthenticated) {
          context.go('/home');
        }
      },
      builder: (context, state) {
        return Scaffold(
          body: switch (state) {
            AuthLoading() => const Center(
                child: CircularProgressIndicator(),
              ),
            _ => LoginForm(
                onSubmit: (email, password) {
                  context.read<AuthBloc>().add(
                        AuthLoginRequested(
                          email: email,
                          password: password,
                        ),
                      );
                },
              ),
          },
        );
      },
    );
  }
}
```

### BlocBuilder vs BlocListener vs BlocConsumer

| Widget | Rebuild UI | Side Effects | Use Case |
|--------|-----------|--------------|----------|
| `BlocBuilder` | ✅ | ❌ | Display state |
| `BlocListener` | ❌ | ✅ | Navigation, snackbars |
| `BlocConsumer` | ✅ | ✅ | Both |
| `BlocSelector` | ✅ (partial) | ❌ | Optimized rebuilds |

## Testowanie BLoC

```dart
// test/features/auth/presentation/bloc/auth_bloc_test.dart

import 'package:bloc_test/bloc_test.dart';
import 'package:mocktail/mocktail.dart';

class MockLoginUseCase extends Mock implements LoginUseCase {}
class MockLogoutUseCase extends Mock implements LogoutUseCase {}
class MockGetCurrentUserUseCase extends Mock implements GetCurrentUserUseCase {}

void main() {
  late AuthBloc authBloc;
  late MockLoginUseCase mockLoginUseCase;

  setUp(() {
    mockLoginUseCase = MockLoginUseCase();
    // ... other mocks

    authBloc = AuthBloc(
      loginUseCase: mockLoginUseCase,
      logoutUseCase: MockLogoutUseCase(),
      getCurrentUserUseCase: MockGetCurrentUserUseCase(),
    );
  });

  tearDown(() {
    authBloc.close();
  });

  group('AuthBloc', () {
    test('initial state is AuthInitial', () {
      expect(authBloc.state, const AuthInitial());
    });

    blocTest<AuthBloc, AuthState>(
      'emits [AuthLoading, AuthAuthenticated] when login succeeds',
      build: () {
        when(() => mockLoginUseCase(
              email: any(named: 'email'),
              password: any(named: 'password'),
            )).thenAnswer((_) async => Right(testUser));
        return authBloc;
      },
      act: (bloc) => bloc.add(
        const AuthLoginRequested(
          email: 'test@test.com',
          password: 'password',
        ),
      ),
      expect: () => [
        const AuthLoading(),
        AuthAuthenticated(testUser),
      ],
    );

    blocTest<AuthBloc, AuthState>(
      'emits [AuthLoading, AuthFailure] when login fails',
      build: () {
        when(() => mockLoginUseCase(
              email: any(named: 'email'),
              password: any(named: 'password'),
            )).thenAnswer(
          (_) async => const Left(Failure.invalidCredentials()),
        );
        return authBloc;
      },
      act: (bloc) => bloc.add(
        const AuthLoginRequested(
          email: 'test@test.com',
          password: 'wrong',
        ),
      ),
      expect: () => [
        const AuthLoading(),
        const AuthFailure('Invalid email or password'),
      ],
    );
  });
}
```

## BLoC z Freezed

Mniej boilerplate'u z Freezed:

```dart
// Events
@freezed
class AuthEvent with _$AuthEvent {
  const factory AuthEvent.loginRequested({
    required String email,
    required String password,
  }) = _LoginRequested;

  const factory AuthEvent.logoutRequested() = _LogoutRequested;

  const factory AuthEvent.checkRequested() = _CheckRequested;
}

// States
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated(User user) = _Authenticated;
  const factory AuthState.unauthenticated() = _Unauthenticated;
  const factory AuthState.failure(String message) = _Failure;
}

// BLoC handler
on<AuthEvent>((event, emit) async {
  await event.map(
    loginRequested: (e) async {
      emit(const AuthState.loading());
      // ...
    },
    logoutRequested: (e) async {
      // ...
    },
    checkRequested: (e) async {
      // ...
    },
  );
});
```

## Hydrated BLoC (Persistence)

```yaml
dependencies:
  hydrated_bloc: ^9.1.5
```

```dart
class SettingsBloc extends HydratedBloc<SettingsEvent, SettingsState> {
  SettingsBloc() : super(const SettingsState());

  @override
  SettingsState? fromJson(Map<String, dynamic> json) {
    return SettingsState.fromJson(json);
  }

  @override
  Map<String, dynamic>? toJson(SettingsState state) {
    return state.toJson();
  }
}
```

## Następne kroki

1. → [State Management](../02-state-management/README.md) - porównanie z Riverpod
2. → [Testing](../07-testing/README.md) - testowanie BLoC
