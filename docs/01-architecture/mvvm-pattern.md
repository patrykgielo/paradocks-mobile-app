# MVVM Pattern

> Model-View-ViewModel w Flutter z Riverpod

## Przegląd

MVVM (Model-View-ViewModel) to wzorzec architektoniczny idealnie pasujący do Flutter ze względu na jego reaktywny charakter.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    VIEW     │◄────│  VIEWMODEL  │◄────│    MODEL    │
│  (Widget)   │     │  (Provider) │     │  (Entity)   │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       │  rebuilds on      │  notifies         │
       │  state change     │  state change     │
       ▼                   ▼                   ▼
    User sees          Processes           Data from
    updated UI         business logic      Repository
```

## Komponenty

### Model (Entity)

```dart
// Domain Entity - czyste dane biznesowe
class Task {
  final String id;
  final String title;
  final String? description;
  final bool isCompleted;
  final DateTime createdAt;
  final DateTime? completedAt;

  const Task({
    required this.id,
    required this.title,
    this.description,
    this.isCompleted = false,
    required this.createdAt,
    this.completedAt,
  });

  Task copyWith({
    String? title,
    String? description,
    bool? isCompleted,
    DateTime? completedAt,
  }) {
    return Task(
      id: id,
      title: title ?? this.title,
      description: description ?? this.description,
      isCompleted: isCompleted ?? this.isCompleted,
      createdAt: createdAt,
      completedAt: completedAt ?? this.completedAt,
    );
  }
}
```

### ViewModel (Provider/Notifier)

ViewModel w Riverpod to `Notifier` lub `AsyncNotifier`.

```dart
// lib/features/tasks/presentation/providers/tasks_provider.dart

import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'tasks_provider.g.dart';

// State class dla złożonych stanów
@freezed
class TasksState with _$TasksState {
  const factory TasksState({
    @Default([]) List<Task> tasks,
    @Default(TaskFilter.all) TaskFilter filter,
    @Default(false) bool isLoading,
    String? errorMessage,
  }) = _TasksState;
}

enum TaskFilter { all, active, completed }

// ViewModel jako Notifier
@riverpod
class TasksViewModel extends _$TasksViewModel {
  @override
  TasksState build() {
    // Initial state
    _loadTasks();
    return const TasksState(isLoading: true);
  }

  TaskRepository get _repository => ref.read(taskRepositoryProvider);

  // === QUERIES ===

  List<Task> get filteredTasks {
    final tasks = state.tasks;
    switch (state.filter) {
      case TaskFilter.all:
        return tasks;
      case TaskFilter.active:
        return tasks.where((t) => !t.isCompleted).toList();
      case TaskFilter.completed:
        return tasks.where((t) => t.isCompleted).toList();
    }
  }

  int get activeCount => state.tasks.where((t) => !t.isCompleted).length;
  int get completedCount => state.tasks.where((t) => t.isCompleted).length;

  // === COMMANDS ===

  Future<void> _loadTasks() async {
    try {
      final tasks = await _repository.getAllTasks();
      state = state.copyWith(tasks: tasks, isLoading: false);
    } catch (e) {
      state = state.copyWith(
        isLoading: false,
        errorMessage: e.toString(),
      );
    }
  }

  Future<void> refresh() async {
    state = state.copyWith(isLoading: true, errorMessage: null);
    await _loadTasks();
  }

  Future<void> addTask(String title, {String? description}) async {
    try {
      final newTask = await _repository.createTask(
        title: title,
        description: description,
      );
      state = state.copyWith(
        tasks: [...state.tasks, newTask],
      );
    } catch (e) {
      state = state.copyWith(errorMessage: e.toString());
    }
  }

  Future<void> toggleTask(String taskId) async {
    // Optimistic update
    final taskIndex = state.tasks.indexWhere((t) => t.id == taskId);
    if (taskIndex == -1) return;

    final task = state.tasks[taskIndex];
    final updatedTask = task.copyWith(
      isCompleted: !task.isCompleted,
      completedAt: !task.isCompleted ? DateTime.now() : null,
    );

    final updatedTasks = [...state.tasks];
    updatedTasks[taskIndex] = updatedTask;
    state = state.copyWith(tasks: updatedTasks);

    try {
      await _repository.updateTask(updatedTask);
    } catch (e) {
      // Rollback on error
      updatedTasks[taskIndex] = task;
      state = state.copyWith(
        tasks: updatedTasks,
        errorMessage: e.toString(),
      );
    }
  }

  Future<void> deleteTask(String taskId) async {
    final taskIndex = state.tasks.indexWhere((t) => t.id == taskId);
    if (taskIndex == -1) return;

    final removedTask = state.tasks[taskIndex];
    final updatedTasks = [...state.tasks]..removeAt(taskIndex);
    state = state.copyWith(tasks: updatedTasks);

    try {
      await _repository.deleteTask(taskId);
    } catch (e) {
      // Rollback
      state = state.copyWith(
        tasks: [...state.tasks]..insert(taskIndex, removedTask),
        errorMessage: e.toString(),
      );
    }
  }

  void setFilter(TaskFilter filter) {
    state = state.copyWith(filter: filter);
  }

  void clearError() {
    state = state.copyWith(errorMessage: null);
  }
}
```

### View (Widget/Page)

```dart
// lib/features/tasks/presentation/pages/tasks_page.dart

class TasksPage extends ConsumerWidget {
  const TasksPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final viewModel = ref.watch(tasksViewModelProvider);
    final notifier = ref.read(tasksViewModelProvider.notifier);

    // Obsługa błędów
    ref.listen(
      tasksViewModelProvider.select((s) => s.errorMessage),
      (previous, next) {
        if (next != null) {
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(
              content: Text(next),
              action: SnackBarAction(
                label: 'Dismiss',
                onPressed: notifier.clearError,
              ),
            ),
          );
        }
      },
    );

    return Scaffold(
      appBar: AppBar(
        title: const Text('Tasks'),
        actions: [
          _FilterButton(
            currentFilter: viewModel.filter,
            onChanged: notifier.setFilter,
          ),
        ],
      ),
      body: viewModel.isLoading
          ? const Center(child: CircularProgressIndicator())
          : RefreshIndicator(
              onRefresh: notifier.refresh,
              child: TaskList(
                tasks: notifier.filteredTasks,
                onToggle: notifier.toggleTask,
                onDelete: notifier.deleteTask,
              ),
            ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showAddTaskDialog(context, notifier),
        child: const Icon(Icons.add),
      ),
      bottomNavigationBar: _TasksStats(
        activeCount: notifier.activeCount,
        completedCount: notifier.completedCount,
      ),
    );
  }

  Future<void> _showAddTaskDialog(
    BuildContext context,
    TasksViewModel notifier,
  ) async {
    final titleController = TextEditingController();

    final result = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Add Task'),
        content: TextField(
          controller: titleController,
          autofocus: true,
          decoration: const InputDecoration(
            hintText: 'Task title',
          ),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context, false),
            child: const Text('Cancel'),
          ),
          TextButton(
            onPressed: () => Navigator.pop(context, true),
            child: const Text('Add'),
          ),
        ],
      ),
    );

    if (result == true && titleController.text.isNotEmpty) {
      await notifier.addTask(titleController.text);
    }
  }
}

// Extracted widgets dla czytelności
class TaskList extends StatelessWidget {
  final List<Task> tasks;
  final ValueChanged<String> onToggle;
  final ValueChanged<String> onDelete;

  const TaskList({
    super.key,
    required this.tasks,
    required this.onToggle,
    required this.onDelete,
  });

  @override
  Widget build(BuildContext context) {
    if (tasks.isEmpty) {
      return const Center(child: Text('No tasks'));
    }

    return ListView.builder(
      itemCount: tasks.length,
      itemBuilder: (context, index) {
        final task = tasks[index];
        return TaskTile(
          task: task,
          onToggle: () => onToggle(task.id),
          onDelete: () => onDelete(task.id),
        );
      },
    );
  }
}

class TaskTile extends StatelessWidget {
  final Task task;
  final VoidCallback onToggle;
  final VoidCallback onDelete;

  const TaskTile({
    super.key,
    required this.task,
    required this.onToggle,
    required this.onDelete,
  });

  @override
  Widget build(BuildContext context) {
    return Dismissible(
      key: ValueKey(task.id),
      direction: DismissDirection.endToStart,
      onDismissed: (_) => onDelete(),
      background: Container(
        color: Colors.red,
        alignment: Alignment.centerRight,
        padding: const EdgeInsets.only(right: 16),
        child: const Icon(Icons.delete, color: Colors.white),
      ),
      child: ListTile(
        leading: Checkbox(
          value: task.isCompleted,
          onChanged: (_) => onToggle(),
        ),
        title: Text(
          task.title,
          style: TextStyle(
            decoration: task.isCompleted
                ? TextDecoration.lineThrough
                : TextDecoration.none,
          ),
        ),
        subtitle: task.description != null ? Text(task.description!) : null,
      ),
    );
  }
}
```

## Alternatywa: AsyncNotifier

Dla prostszych przypadków (głównie CRUD) użyj `AsyncNotifier`:

```dart
@riverpod
class Tasks extends _$Tasks {
  @override
  FutureOr<List<Task>> build() async {
    return ref.read(taskRepositoryProvider).getAllTasks();
  }

  Future<void> addTask(String title) async {
    final repository = ref.read(taskRepositoryProvider);

    // Optimistic update
    final currentTasks = state.valueOrNull ?? [];
    final tempTask = Task(
      id: 'temp_${DateTime.now().millisecondsSinceEpoch}',
      title: title,
      createdAt: DateTime.now(),
    );

    state = AsyncData([...currentTasks, tempTask]);

    try {
      final newTask = await repository.createTask(title: title);
      state = AsyncData([
        ...currentTasks,
        newTask,
      ]);
    } catch (e, st) {
      state = AsyncData(currentTasks); // Rollback
      state = AsyncError(e, st);
    }
  }
}

// Użycie w View
class TasksPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final tasksAsync = ref.watch(tasksProvider);

    return tasksAsync.when(
      data: (tasks) => TaskList(tasks: tasks),
      loading: () => const CircularProgressIndicator(),
      error: (e, st) => ErrorWidget(error: e),
    );
  }
}
```

## Best Practices

### 1. Granularne providers

```dart
// ❌ Jeden wielki provider
@riverpod
class AppState extends _$AppState {
  // user, tasks, settings, notifications... wszystko
}

// ✅ Osobne providery per feature
@riverpod
class AuthViewModel extends _$AuthViewModel { ... }

@riverpod
class TasksViewModel extends _$TasksViewModel { ... }

@riverpod
class SettingsViewModel extends _$SettingsViewModel { ... }
```

### 2. Select dla optymalizacji

```dart
// ❌ Rebuild na każdą zmianę state
final state = ref.watch(tasksViewModelProvider);

// ✅ Rebuild tylko gdy zmienia się filter
final filter = ref.watch(
  tasksViewModelProvider.select((s) => s.filter),
);
```

### 3. Listen dla side effects

```dart
// ✅ Nasłuchuj błędów, pokazuj snackbar
ref.listen(
  tasksViewModelProvider.select((s) => s.errorMessage),
  (prev, next) {
    if (next != null) showErrorSnackBar(context, next);
  },
);
```

### 4. Oddziel logikę od UI

```dart
// ❌ Logika w widgecie
ElevatedButton(
  onPressed: () async {
    if (title.isEmpty) {
      showError('Title required');
      return;
    }
    await repository.create(title);
    // ...
  },
)

// ✅ Logika w ViewModel
// Widget
ElevatedButton(
  onPressed: () => notifier.addTask(title),
)

// ViewModel
Future<void> addTask(String title) async {
  if (title.isEmpty) {
    state = state.copyWith(errorMessage: 'Title required');
    return;
  }
  // ...
}
```

## Następne kroki

1. → [State Management](../02-state-management/README.md) - szczegóły Riverpod
2. → [Dependency Injection](./dependency-injection.md) - wiring
3. → [Error Handling](./error-handling.md) - obsługa błędów
