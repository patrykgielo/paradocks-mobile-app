# Riverpod

> Kompletny przewodnik po Riverpod 2.x

## Podstawy

### Instalacja

```yaml
dependencies:
  flutter_riverpod: ^2.5.0
  riverpod_annotation: ^2.3.0

dev_dependencies:
  riverpod_generator: ^2.4.0
  build_runner: ^2.4.9
  custom_lint: ^0.6.4
  riverpod_lint: ^2.3.10
```

### ProviderScope

```dart
void main() {
  runApp(
    ProviderScope(
      observers: [
        // Opcjonalnie: logging
        if (kDebugMode) ProviderLogger(),
      ],
      overrides: [
        // Opcjonalnie: overrides dla testów/dev
      ],
      child: const MyApp(),
    ),
  );
}

// Observer do logowania
class ProviderLogger extends ProviderObserver {
  @override
  void didUpdateProvider(
    ProviderBase<Object?> provider,
    Object? previousValue,
    Object? newValue,
    ProviderContainer container,
  ) {
    debugPrint('''
Provider: ${provider.name ?? provider.runtimeType}
Previous: $previousValue
New: $newValue
''');
  }
}
```

## Typy Providerów

### Provider (Read-only)

```dart
// Z generatorem
@riverpod
String greeting(GreetingRef ref) {
  return 'Hello, World!';
}

// Ręcznie
final greetingProvider = Provider<String>((ref) {
  return 'Hello, World!';
});

// Użycie
final greeting = ref.watch(greetingProvider);
```

### Provider z zależnościami

```dart
@riverpod
String personalGreeting(PersonalGreetingRef ref) {
  final user = ref.watch(currentUserProvider);
  return 'Hello, ${user?.name ?? 'Guest'}!';
}
```

### FutureProvider

```dart
@riverpod
Future<List<Task>> tasks(TasksRef ref) async {
  final repository = ref.watch(taskRepositoryProvider);
  return repository.getAllTasks();
}

// Użycie z AsyncValue
class TasksPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tasksAsync = ref.watch(tasksProvider);

    return tasksAsync.when(
      data: (tasks) => TasksList(tasks: tasks),
      loading: () => const CircularProgressIndicator(),
      error: (error, stack) => ErrorWidget(error: error),
    );
  }
}
```

### StreamProvider

```dart
@riverpod
Stream<User?> authState(AuthStateRef ref) {
  final auth = ref.watch(firebaseAuthProvider);
  return auth.authStateChanges().map((fbUser) {
    return fbUser != null ? User.fromFirebase(fbUser) : null;
  });
}

// Użycie
final userAsync = ref.watch(authStateProvider);
```

### Notifier (State + Actions)

```dart
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;  // Initial state

  void increment() => state++;
  void decrement() => state--;
  void reset() => state = 0;
  void set(int value) => state = value;
}

// Użycie
class CounterPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    final notifier = ref.read(counterProvider.notifier);

    return Column(
      children: [
        Text('Count: $count'),
        ElevatedButton(
          onPressed: notifier.increment,
          child: const Text('+'),
        ),
      ],
    );
  }
}
```

### AsyncNotifier (Async State + Actions)

```dart
@riverpod
class Tasks extends _$Tasks {
  @override
  FutureOr<List<Task>> build() async {
    return _fetchTasks();
  }

  Future<List<Task>> _fetchTasks() async {
    final repository = ref.read(taskRepositoryProvider);
    return repository.getAllTasks();
  }

  Future<void> addTask(String title) async {
    final repository = ref.read(taskRepositoryProvider);

    // Optimistic update
    final previousState = state.valueOrNull ?? [];
    state = AsyncData([
      ...previousState,
      Task(id: 'temp', title: title, createdAt: DateTime.now()),
    ]);

    try {
      final newTask = await repository.createTask(title: title);
      state = AsyncData([
        ...previousState,
        newTask,
      ]);
    } catch (e, st) {
      state = AsyncData(previousState);
      state = AsyncError(e, st);
    }
  }

  Future<void> refresh() async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(_fetchTasks);
  }

  Future<void> toggleTask(String id) async {
    final tasks = state.valueOrNull;
    if (tasks == null) return;

    final index = tasks.indexWhere((t) => t.id == id);
    if (index == -1) return;

    final task = tasks[index];
    final updatedTask = task.copyWith(isCompleted: !task.isCompleted);

    // Optimistic update
    final updatedTasks = [...tasks];
    updatedTasks[index] = updatedTask;
    state = AsyncData(updatedTasks);

    try {
      await ref.read(taskRepositoryProvider).updateTask(updatedTask);
    } catch (e) {
      // Rollback
      state = AsyncData(tasks);
      rethrow;
    }
  }
}
```

## Modifiers

### .family - Parametryzowane providery

```dart
@riverpod
Future<Task> taskById(TaskByIdRef ref, String id) async {
  final repository = ref.watch(taskRepositoryProvider);
  return repository.getTaskById(id);
}

// Użycie
final task = ref.watch(taskByIdProvider('task_123'));
```

### .autoDispose - Automatyczne czyszczenie

```dart
@riverpod  // autoDispose jest domyślne z generatorem
Future<UserProfile> userProfile(UserProfileRef ref) async {
  // Dispose gdy nikt nie słucha
  ref.onDispose(() {
    print('UserProfile disposed');
  });

  // Utrzymaj przy życiu przez 5 sekund po ostatnim listenerze
  ref.keepAlive();
  // lub z timerem
  final link = ref.keepAlive();
  Timer(const Duration(seconds: 30), link.close);

  return ref.read(userRepositoryProvider).getProfile();
}

// Ręcznie bez auto dispose
@Riverpod(keepAlive: true)
Future<AppConfig> appConfig(AppConfigRef ref) async {
  // Ten provider nie będzie automatycznie disposed
  return fetchConfig();
}
```

### Kombinacja family + autoDispose

```dart
@riverpod
Future<Post> postById(PostByIdRef ref, int id) async {
  // Auto dispose + parametryzowany
  return ref.read(postRepositoryProvider).getById(id);
}
```

## ref API

### ref.watch - Reaktywne nasłuchiwanie

```dart
@override
Widget build(BuildContext context, WidgetRef ref) {
  // Rebuild gdy counter się zmieni
  final count = ref.watch(counterProvider);

  // Rebuild tylko gdy name się zmieni (select)
  final name = ref.watch(userProvider.select((u) => u.name));

  return Text('$name: $count');
}
```

### ref.read - Jednorazowy odczyt

```dart
// W callbacks, event handlers
ElevatedButton(
  onPressed: () {
    ref.read(counterProvider.notifier).increment();
  },
  child: const Text('Increment'),
)
```

### ref.listen - Side effects

```dart
@override
Widget build(BuildContext context, WidgetRef ref) {
  ref.listen(authProvider, (previous, next) {
    if (previous != null && next == null) {
      // User logged out
      context.go('/login');
    }
  });

  // ...
}
```

### ref.invalidate - Wymuszenie odświeżenia

```dart
// Refresh data
ElevatedButton(
  onPressed: () {
    ref.invalidate(tasksProvider);
  },
  child: const Text('Refresh'),
)
```

### ref.refresh - Invalidate + wait

```dart
// Refresh i poczekaj na nowe dane
final newTasks = await ref.refresh(tasksProvider.future);
```

## AsyncValue

```dart
// AsyncValue states
sealed class AsyncValue<T> {
  AsyncData(T value)     // Success
  AsyncLoading()         // Loading
  AsyncError(error, st)  // Error
}

// Pattern matching
tasksAsync.when(
  data: (tasks) => TasksList(tasks: tasks),
  loading: () => const CircularProgressIndicator(),
  error: (e, st) => ErrorWidget(error: e),
);

// Lub switch
switch (tasksAsync) {
  case AsyncData(:final value):
    return TasksList(tasks: value);
  case AsyncLoading():
    return const CircularProgressIndicator();
  case AsyncError(:final error):
    return ErrorWidget(error: error);
}

// Dostęp do wartości
tasksAsync.value          // T? (null if loading/error)
tasksAsync.valueOrNull    // T? (null if loading/error)
tasksAsync.requireValue   // T (throws if loading/error)
tasksAsync.hasValue       // bool
tasksAsync.hasError       // bool
tasksAsync.isLoading      // bool
tasksAsync.isRefreshing   // bool (loading but has previous value)
```

## Testowanie

```dart
void main() {
  test('Counter increments', () {
    final container = ProviderContainer();
    addTearDown(container.dispose);

    expect(container.read(counterProvider), 0);

    container.read(counterProvider.notifier).increment();

    expect(container.read(counterProvider), 1);
  });

  test('Tasks loads from repository', () async {
    final container = ProviderContainer(
      overrides: [
        taskRepositoryProvider.overrideWithValue(MockTaskRepository()),
      ],
    );
    addTearDown(container.dispose);

    // Setup mock
    when(() => container.read(taskRepositoryProvider).getAllTasks())
        .thenAnswer((_) async => [testTask]);

    // Trigger load
    await container.read(tasksProvider.future);

    // Verify
    expect(container.read(tasksProvider).value, [testTask]);
  });
}
```

### Widget testing

```dart
testWidgets('CounterPage shows count', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        counterProvider.overrideWith(() => MockCounter()),
      ],
      child: const MaterialApp(home: CounterPage()),
    ),
  );

  expect(find.text('0'), findsOneWidget);

  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();

  expect(find.text('1'), findsOneWidget);
});
```

## Best Practices

### 1. Nazwij swoje providery

```dart
@Riverpod(keepAlive: true)
// Generator automatycznie nazywa provider
```

### 2. Używaj select dla optymalizacji

```dart
// ❌ Rebuild na każdą zmianę
final user = ref.watch(userProvider);
return Text(user.name);

// ✅ Rebuild tylko gdy name się zmieni
final name = ref.watch(userProvider.select((u) => u.name));
return Text(name);
```

### 3. Jeden provider per odpowiedzialność

```dart
// ❌ God provider
@riverpod
class AppState extends _$AppState {
  // user, tasks, settings, theme...
}

// ✅ Granularne providery
@riverpod
class Auth extends _$Auth { ... }

@riverpod
class Tasks extends _$Tasks { ... }

@riverpod
class Settings extends _$Settings { ... }
```

### 4. Derived state jako osobny provider

```dart
@riverpod
List<Task> activeTasks(ActiveTasksRef ref) {
  final tasks = ref.watch(tasksProvider).valueOrNull ?? [];
  return tasks.where((t) => !t.isCompleted).toList();
}

@riverpod
int activeTasksCount(ActiveTasksCountRef ref) {
  return ref.watch(activeTasksProvider).length;
}
```

## Następne kroki

1. → [Provider Patterns](./provider-patterns.md) - zaawansowane wzorce
2. → [State Patterns](./state-patterns.md) - wzorce stanów
3. → [Testing](../07-testing/README.md) - testowanie Riverpod
