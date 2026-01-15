# 11 - Recipes

> Gotowe rozwiązania typowych problemów

## Zawartość

1. [Authentication Flow](./authentication-flow.md)
2. [Infinite Scroll List](./infinite-scroll.md)
3. [Form Validation](./form-validation.md)
4. [Pull to Refresh](./pull-to-refresh.md)
5. [Search with Debounce](./search-debounce.md)
6. [Theme Switching](./theme-switching.md)
7. [Deep Linking](./deep-linking.md)
8. [Push Notifications](./push-notifications.md)

## Quick Recipes

### 1. Infinite Scroll List

```dart
@riverpod
class TasksList extends _$TasksList {
  int _page = 1;
  bool _hasMore = true;

  @override
  FutureOr<List<Task>> build() async {
    return _fetchPage(1);
  }

  Future<List<Task>> _fetchPage(int page) async {
    final response = await ref
        .read(taskRepositoryProvider)
        .getTasks(page: page, limit: 20);

    _hasMore = response.hasMore;
    return response.data;
  }

  Future<void> loadMore() async {
    if (!_hasMore || state.isLoading) return;

    _page++;
    final newTasks = await _fetchPage(_page);
    final currentTasks = state.valueOrNull ?? [];

    state = AsyncData([...currentTasks, ...newTasks]);
  }

  Future<void> refresh() async {
    _page = 1;
    _hasMore = true;
    state = const AsyncLoading();
    state = AsyncData(await _fetchPage(1));
  }
}

// Widget
class TasksListView extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tasksAsync = ref.watch(tasksListProvider);
    final notifier = ref.read(tasksListProvider.notifier);

    return tasksAsync.when(
      data: (tasks) => NotificationListener<ScrollNotification>(
        onNotification: (notification) {
          if (notification is ScrollEndNotification &&
              notification.metrics.extentAfter < 200) {
            notifier.loadMore();
          }
          return false;
        },
        child: RefreshIndicator(
          onRefresh: notifier.refresh,
          child: ListView.builder(
            itemCount: tasks.length,
            itemBuilder: (_, i) => TaskTile(task: tasks[i]),
          ),
        ),
      ),
      loading: () => const LoadingIndicator(),
      error: (e, _) => ErrorWidget(error: e),
    );
  }
}
```

### 2. Search with Debounce

```dart
@riverpod
class SearchQuery extends _$SearchQuery {
  Timer? _debounceTimer;

  @override
  String build() => '';

  void updateQuery(String query) {
    _debounceTimer?.cancel();
    _debounceTimer = Timer(const Duration(milliseconds: 300), () {
      state = query;
    });
  }
}

@riverpod
Future<List<Task>> searchResults(SearchResultsRef ref) async {
  final query = ref.watch(searchQueryProvider);
  if (query.isEmpty) return [];

  return ref.read(taskRepositoryProvider).searchTasks(query);
}

// Widget
class SearchPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final resultsAsync = ref.watch(searchResultsProvider);

    return Column(
      children: [
        TextField(
          onChanged: ref.read(searchQueryProvider.notifier).updateQuery,
          decoration: const InputDecoration(
            hintText: 'Search tasks...',
            prefixIcon: Icon(Icons.search),
          ),
        ),
        Expanded(
          child: resultsAsync.when(
            data: (results) => ListView.builder(
              itemCount: results.length,
              itemBuilder: (_, i) => TaskTile(task: results[i]),
            ),
            loading: () => const LoadingIndicator(),
            error: (e, _) => ErrorWidget(error: e),
          ),
        ),
      ],
    );
  }
}
```

### 3. Theme Switching

```dart
@riverpod
class ThemeMode extends _$ThemeMode {
  @override
  ThemeMode build() {
    final prefs = ref.watch(appPreferencesProvider);
    return prefs.themeMode;
  }

  Future<void> setTheme(ThemeMode mode) async {
    await ref.read(appPreferencesProvider).setThemeMode(mode);
    state = mode;
  }

  void toggleTheme() {
    final newMode = state == ThemeMode.light
        ? ThemeMode.dark
        : ThemeMode.light;
    setTheme(newMode);
  }
}

// App
class MyApp extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final themeMode = ref.watch(themeModeProvider);

    return MaterialApp(
      theme: AppTheme.light,
      darkTheme: AppTheme.dark,
      themeMode: themeMode,
      // ...
    );
  }
}
```

### 4. Form with Validation

```dart
class LoginForm extends ConsumerStatefulWidget {
  @override
  ConsumerState<LoginForm> createState() => _LoginFormState();
}

class _LoginFormState extends ConsumerState<LoginForm> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  String? _validateEmail(String? value) {
    if (value == null || value.isEmpty) {
      return 'Email is required';
    }
    if (!RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$').hasMatch(value)) {
      return 'Invalid email format';
    }
    return null;
  }

  String? _validatePassword(String? value) {
    if (value == null || value.isEmpty) {
      return 'Password is required';
    }
    if (value.length < 8) {
      return 'Password must be at least 8 characters';
    }
    return null;
  }

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;

    await ref.read(authProvider.notifier).login(
          _emailController.text,
          _passwordController.text,
        );
  }

  @override
  Widget build(BuildContext context) {
    final authState = ref.watch(authProvider);
    final isLoading = authState.isLoading;

    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            controller: _emailController,
            validator: _validateEmail,
            keyboardType: TextInputType.emailAddress,
            decoration: const InputDecoration(
              labelText: 'Email',
              prefixIcon: Icon(Icons.email),
            ),
          ),
          const SizedBox(height: 16),
          TextFormField(
            controller: _passwordController,
            validator: _validatePassword,
            obscureText: true,
            decoration: const InputDecoration(
              labelText: 'Password',
              prefixIcon: Icon(Icons.lock),
            ),
          ),
          const SizedBox(height: 24),
          SizedBox(
            width: double.infinity,
            child: ElevatedButton(
              onPressed: isLoading ? null : _submit,
              child: isLoading
                  ? const CircularProgressIndicator()
                  : const Text('Login'),
            ),
          ),
        ],
      ),
    );
  }
}
```

### 5. Pull to Refresh with Cache

```dart
@riverpod
class Tasks extends _$Tasks {
  @override
  FutureOr<List<Task>> build() async {
    // Load from cache first, then refresh
    final cached = await ref.read(taskCacheProvider).getTasks();
    if (cached.isNotEmpty) {
      // Trigger background refresh
      Future.microtask(refresh);
      return cached;
    }
    return _fetchFromApi();
  }

  Future<List<Task>> _fetchFromApi() async {
    final tasks = await ref.read(taskRepositoryProvider).getAllTasks();
    await ref.read(taskCacheProvider).saveTasks(tasks);
    return tasks;
  }

  Future<void> refresh() async {
    // Don't show loading state, keep old data visible
    final newTasks = await _fetchFromApi();
    state = AsyncData(newTasks);
  }
}
```

### 6. Optimistic Updates

```dart
Future<void> toggleFavorite(String taskId) async {
  final tasks = state.valueOrNull;
  if (tasks == null) return;

  // Find and update task optimistically
  final index = tasks.indexWhere((t) => t.id == taskId);
  if (index == -1) return;

  final task = tasks[index];
  final updatedTask = task.copyWith(isFavorite: !task.isFavorite);

  // Optimistic update
  final updatedTasks = [...tasks];
  updatedTasks[index] = updatedTask;
  state = AsyncData(updatedTasks);

  try {
    // Sync with server
    await ref.read(taskRepositoryProvider).updateTask(updatedTask);
  } catch (e) {
    // Rollback on failure
    state = AsyncData(tasks);
    // Show error
    ref.read(snackbarProvider.notifier).showError('Failed to update');
  }
}
```

### 7. Navigation Guard (Auth)

```dart
// go_router configuration
final routerProvider = Provider<GoRouter>((ref) {
  final authState = ref.watch(authProvider);

  return GoRouter(
    refreshListenable: GoRouterRefreshStream(
      ref.watch(authProvider.notifier).stream,
    ),
    redirect: (context, state) {
      final isLoggedIn = authState.valueOrNull != null;
      final isLoggingIn = state.matchedLocation == '/login';
      final isOnboarding = state.matchedLocation == '/onboarding';

      // If not logged in and not on login/onboarding, redirect to login
      if (!isLoggedIn && !isLoggingIn && !isOnboarding) {
        return '/login';
      }

      // If logged in and on login page, redirect to home
      if (isLoggedIn && isLoggingIn) {
        return '/home';
      }

      return null;
    },
    routes: [
      GoRoute(path: '/login', builder: (_, __) => const LoginPage()),
      GoRoute(path: '/home', builder: (_, __) => const HomePage()),
      // ...
    ],
  );
});
```

## Następne kroki

Wybierz recipe odpowiedni do Twojego use case i dostosuj do potrzeb projektu.
