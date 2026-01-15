# 07 - Testing

> Strategia testowania aplikacji Flutter

## Zawartość

1. [Strategy](./strategy.md) - Strategia testowania
2. [Unit Tests](./unit-tests.md) - Testy jednostkowe
3. [Widget Tests](./widget-tests.md) - Testy widgetów
4. [Integration Tests](./integration-tests.md) - Testy integracyjne
5. [Mocking](./mocking.md) - Mockowanie zależności
6. [Coverage](./coverage.md) - Pokrycie kodu

## TL;DR - Stack testowy

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  mocktail: ^1.0.3           # Mocking (prosty, bez codegen)
  bloc_test: ^9.1.7          # Testowanie BLoC
  fake_async: ^1.3.1         # Kontrola czasu w testach
```

## Piramida testów

```
                    ┌───────────┐
                    │Integration│  ← 10% - E2E, krytyczne flows
                    │   Tests   │
                    ├───────────┤
                    │  Widget   │  ← 30% - Komponenty UI
                    │   Tests   │
                    ├───────────┤
                    │   Unit    │  ← 60% - Business logic
                    │   Tests   │
                    └───────────┘
```

## Cel: 70-80% coverage

```bash
# Uruchomienie testów z coverage
flutter test --coverage

# Generowanie raportu HTML
genhtml coverage/lcov.info -o coverage/html

# Otwórz raport
open coverage/html/index.html
```

## Unit Tests

### Testowanie Use Case

```dart
// test/features/auth/domain/usecases/login_usecase_test.dart

import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:dartz/dartz.dart';

class MockAuthRepository extends Mock implements AuthRepository {}

void main() {
  late LoginUseCase useCase;
  late MockAuthRepository mockRepository;

  setUp(() {
    mockRepository = MockAuthRepository();
    useCase = LoginUseCase(mockRepository);
  });

  group('LoginUseCase', () {
    const testEmail = 'test@test.com';
    const testPassword = 'password123';
    final testUser = User(
      id: '1',
      email: testEmail,
      name: 'Test User',
      createdAt: DateTime.now(),
    );

    test('should return User when login is successful', () async {
      // Arrange
      when(() => mockRepository.login(
            email: any(named: 'email'),
            password: any(named: 'password'),
          )).thenAnswer((_) async => Right(testUser));

      // Act
      final result = await useCase(
        email: testEmail,
        password: testPassword,
      );

      // Assert
      expect(result, Right(testUser));
      verify(() => mockRepository.login(
            email: testEmail,
            password: testPassword,
          )).called(1);
    });

    test('should return Failure when login fails', () async {
      // Arrange
      when(() => mockRepository.login(
            email: any(named: 'email'),
            password: any(named: 'password'),
          )).thenAnswer(
        (_) async => const Left(Failure.invalidCredentials()),
      );

      // Act
      final result = await useCase(
        email: testEmail,
        password: 'wrong',
      );

      // Assert
      expect(result, const Left(Failure.invalidCredentials()));
    });

    test('should return validation error for empty email', () async {
      // Act
      final result = await useCase(
        email: '',
        password: testPassword,
      );

      // Assert
      expect(result.isLeft(), true);
      verifyNever(() => mockRepository.login(
            email: any(named: 'email'),
            password: any(named: 'password'),
          ));
    });
  });
}
```

### Testowanie Repository

```dart
// test/features/tasks/data/repositories/task_repository_impl_test.dart

class MockTasksApi extends Mock implements TasksApi {}
class MockAppDatabase extends Mock implements AppDatabase {}
class MockNetworkInfo extends Mock implements NetworkInfo {}

void main() {
  late TaskRepositoryImpl repository;
  late MockTasksApi mockApi;
  late MockAppDatabase mockDatabase;
  late MockNetworkInfo mockNetworkInfo;

  setUp(() {
    mockApi = MockTasksApi();
    mockDatabase = MockAppDatabase();
    mockNetworkInfo = MockNetworkInfo();
    repository = TaskRepositoryImpl(mockApi, mockDatabase, mockNetworkInfo);
  });

  group('getAllTasks', () {
    final testTasks = [
      TaskModel(id: '1', title: 'Task 1', createdAt: DateTime.now()),
      TaskModel(id: '2', title: 'Task 2', createdAt: DateTime.now()),
    ];

    test('should return tasks from local DB first', () async {
      // Arrange
      when(() => mockDatabase.getAllTasks())
          .thenAnswer((_) async => testTasks);
      when(() => mockNetworkInfo.isConnected)
          .thenAnswer((_) async => false);

      // Act
      final result = await repository.getAllTasks();

      // Assert
      expect(result.length, 2);
      verify(() => mockDatabase.getAllTasks()).called(1);
      verifyNever(() => mockApi.getTasks());
    });

    test('should sync with server when online', () async {
      // Arrange
      when(() => mockDatabase.getAllTasks())
          .thenAnswer((_) async => testTasks);
      when(() => mockNetworkInfo.isConnected)
          .thenAnswer((_) async => true);
      when(() => mockApi.getTasks())
          .thenAnswer((_) async => testTasks);

      // Act
      await repository.getAllTasks();

      // Assert - background sync triggered
      // (może wymagać opóźnienia lub użycia FakeAsync)
    });
  });
}
```

## Widget Tests

```dart
// test/features/auth/presentation/pages/login_page_test.dart

import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:mocktail/mocktail.dart';

class MockAuthNotifier extends Mock implements Auth {}

void main() {
  late MockAuthNotifier mockAuthNotifier;

  setUp(() {
    mockAuthNotifier = MockAuthNotifier();
  });

  Widget createWidget() {
    return ProviderScope(
      overrides: [
        authProvider.overrideWith(() => mockAuthNotifier),
      ],
      child: const MaterialApp(
        home: LoginPage(),
      ),
    );
  }

  group('LoginPage', () {
    testWidgets('should display email and password fields',
        (WidgetTester tester) async {
      // Arrange
      when(() => mockAuthNotifier.state)
          .thenReturn(const AsyncData(null));

      // Act
      await tester.pumpWidget(createWidget());

      // Assert
      expect(find.byType(TextField), findsNWidgets(2));
      expect(find.text('Email'), findsOneWidget);
      expect(find.text('Password'), findsOneWidget);
    });

    testWidgets('should show loading indicator when logging in',
        (WidgetTester tester) async {
      // Arrange
      when(() => mockAuthNotifier.state)
          .thenReturn(const AsyncLoading());

      // Act
      await tester.pumpWidget(createWidget());

      // Assert
      expect(find.byType(CircularProgressIndicator), findsOneWidget);
    });

    testWidgets('should call login when button pressed',
        (WidgetTester tester) async {
      // Arrange
      when(() => mockAuthNotifier.state)
          .thenReturn(const AsyncData(null));
      when(() => mockAuthNotifier.login(any(), any()))
          .thenAnswer((_) async {});

      // Act
      await tester.pumpWidget(createWidget());

      await tester.enterText(
        find.byKey(const Key('email_field')),
        'test@test.com',
      );
      await tester.enterText(
        find.byKey(const Key('password_field')),
        'password123',
      );
      await tester.tap(find.byType(ElevatedButton));
      await tester.pump();

      // Assert
      verify(() => mockAuthNotifier.login('test@test.com', 'password123'))
          .called(1);
    });

    testWidgets('should show error snackbar on failure',
        (WidgetTester tester) async {
      // Arrange
      when(() => mockAuthNotifier.state).thenReturn(
        AsyncError(
          const Failure.invalidCredentials(),
          StackTrace.current,
        ),
      );

      // Act
      await tester.pumpWidget(createWidget());
      await tester.pump(); // Trigger listener

      // Assert
      expect(find.byType(SnackBar), findsOneWidget);
      expect(find.text('Invalid email or password'), findsOneWidget);
    });
  });
}
```

## Integration Tests

```dart
// integration_test/app_test.dart

import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:paradocks_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('end-to-end test', () {
    testWidgets('full login flow', (tester) async {
      app.main();
      await tester.pumpAndSettle();

      // Verify we're on login page
      expect(find.text('Login'), findsOneWidget);

      // Enter credentials
      await tester.enterText(
        find.byKey(const Key('email_field')),
        'test@test.com',
      );
      await tester.enterText(
        find.byKey(const Key('password_field')),
        'password123',
      );

      // Tap login button
      await tester.tap(find.byKey(const Key('login_button')));
      await tester.pumpAndSettle();

      // Verify we're on home page
      expect(find.text('Home'), findsOneWidget);
    });
  });
}
```

Uruchomienie:
```bash
flutter test integration_test/app_test.dart
```

## Mocking Best Practices

### Mocktail vs Mockito

| Cecha | Mocktail | Mockito |
|-------|----------|---------|
| Code generation | ❌ | ✅ |
| Null safety | ✅ Native | ✅ |
| Setup | Prostszy | Więcej boilerplate |
| Rekomendacja | ✅ | Starsze projekty |

### Register Fallback Values

```dart
// test/helpers/test_helpers.dart

void setUpAll() {
  // Rejestruj fallback dla typów używanych w any()
  registerFallbackValue(const CreateTaskRequest(title: ''));
  registerFallbackValue(Uri.parse('https://example.com'));
}
```

## Golden Tests (Visual Regression)

```dart
testWidgets('Button renders correctly', (tester) async {
  await tester.pumpWidget(
    MaterialApp(
      home: PrimaryButton(
        label: 'Click me',
        onPressed: () {},
      ),
    ),
  );

  await expectLater(
    find.byType(PrimaryButton),
    matchesGoldenFile('goldens/primary_button.png'),
  );
});

// Aktualizacja golden files
// flutter test --update-goldens
```

## Test Organization

```
test/
├── helpers/
│   ├── test_helpers.dart       # Setup, mocks
│   └── pump_app.dart           # Widget test helpers
├── fixtures/
│   └── task_fixtures.dart      # Test data
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   └── repositories/
│   │   │       └── auth_repository_impl_test.dart
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       └── login_usecase_test.dart
│   │   └── presentation/
│   │       ├── bloc/
│   │       │   └── auth_bloc_test.dart
│   │       └── pages/
│   │           └── login_page_test.dart
│   └── tasks/
│       └── ...
└── core/
    └── ...
```

## CI Integration

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.19.0'

      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: coverage/lcov.info
```

## Następne kroki

1. → [Unit Tests](./unit-tests.md) - szczegóły unit testów
2. → [Widget Tests](./widget-tests.md) - testowanie UI
3. → [Mocking](./mocking.md) - strategie mockowania
