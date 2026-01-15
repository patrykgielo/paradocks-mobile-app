# 06 - Database & Offline-First

> Lokalne bazy danych i architektura offline-first

## Zawartość

1. [Database Comparison](./database-comparison.md) - Porównanie rozwiązań
2. [Drift Setup](./drift-setup.md) - Konfiguracja Drift (SQLite)
3. [Offline First](./offline-first.md) - Architektura offline-first
4. [Data Sync](./data-sync.md) - Synchronizacja z serwerem
5. [Migrations](./migrations.md) - Migracje schematu

## TL;DR - Wybrany stack

```yaml
dependencies:
  drift: ^2.18.0                    # SQLite wrapper
  sqlite3_flutter_libs: ^0.5.21     # SQLite binaries
  path_provider: ^2.1.3             # File paths
  shared_preferences: ^2.2.3        # Simple KV store
  hive_flutter: ^1.1.0              # Fast KV (opcjonalnie)
  connectivity_plus: ^6.0.3         # Network status

dev_dependencies:
  drift_dev: ^2.18.0
  build_runner: ^2.4.9
```

## Porównanie baz danych

| Cecha | Drift | Hive | Isar | SharedPrefs |
|-------|-------|------|------|-------------|
| Typ | SQL | NoSQL KV | NoSQL | KV |
| Relacje | ✅ | ❌ | ✅ | ❌ |
| Queries | ✅ SQL | ❌ | ✅ Basic | ❌ |
| Migracje | ✅ | ❌ | ❌ | ❌ |
| Maintenance | ✅ Active | ⚠️ Abandoned | ⚠️ Abandoned | ✅ Active |
| Performance | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Use Case | Main DB | Cache, prefs | Large datasets | Settings |

## Drift Setup

### 1. Definicja tabel

```dart
// lib/core/database/tables.dart

import 'package:drift/drift.dart';

class Tasks extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get serverId => text().nullable()();
  TextColumn get title => text().withLength(min: 1, max: 200)();
  TextColumn get description => text().nullable()();
  BoolColumn get isCompleted => boolean().withDefault(const Constant(false))();
  DateTimeColumn get createdAt => dateTime()();
  DateTimeColumn get updatedAt => dateTime().nullable()();
  DateTimeColumn get syncedAt => dateTime().nullable()();
  IntColumn get syncStatus => intEnum<SyncStatus>()();
}

enum SyncStatus {
  synced,      // W pełni zsynchronizowany
  pending,     // Czeka na synchronizację
  conflict,    // Konflikt do rozwiązania
}

class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get serverId => text()();
  TextColumn get email => text()();
  TextColumn get name => text()();
  DateTimeColumn get createdAt => dateTime()();
}
```

### 2. Definicja bazy danych

```dart
// lib/core/database/app_database.dart

import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'package:path_provider/path_provider.dart';
import 'package:path/path.dart' as p;
import 'dart:io';

part 'app_database.g.dart';

@DriftDatabase(tables: [Tasks, Users])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  @override
  MigrationStrategy get migration => MigrationStrategy(
        onCreate: (Migrator m) async {
          await m.createAll();
        },
        onUpgrade: (Migrator m, int from, int to) async {
          // Migracje między wersjami
          if (from < 2) {
            // await m.addColumn(tasks, tasks.newColumn);
          }
        },
      );

  // === TASK QUERIES ===

  Future<List<Task>> getAllTasks() => select(tasks).get();

  Stream<List<Task>> watchAllTasks() => select(tasks).watch();

  Stream<List<Task>> watchPendingTasks() {
    return (select(tasks)
          ..where((t) => t.syncStatus.equals(SyncStatus.pending.index)))
        .watch();
  }

  Future<Task> getTaskById(int id) {
    return (select(tasks)..where((t) => t.id.equals(id))).getSingle();
  }

  Future<int> insertTask(TasksCompanion task) {
    return into(tasks).insert(task);
  }

  Future<bool> updateTask(TasksCompanion task) {
    return update(tasks).replace(task);
  }

  Future<int> deleteTask(int id) {
    return (delete(tasks)..where((t) => t.id.equals(id))).go();
  }

  Future<void> markTaskAsSynced(int id, String serverId) {
    return (update(tasks)..where((t) => t.id.equals(id))).write(
      TasksCompanion(
        serverId: Value(serverId),
        syncStatus: const Value(SyncStatus.synced),
        syncedAt: Value(DateTime.now()),
      ),
    );
  }
}

LazyDatabase _openConnection() {
  return LazyDatabase(() async {
    final dbFolder = await getApplicationDocumentsDirectory();
    final file = File(p.join(dbFolder.path, 'paradocks.sqlite'));
    return NativeDatabase.createInBackground(file);
  });
}
```

### 3. Rejestracja w DI

```dart
@module
abstract class DatabaseModule {
  @lazySingleton
  AppDatabase get database => AppDatabase();
}
```

## Offline-First Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      UI LAYER                                │
│                    (ViewModels)                              │
├─────────────────────────────────────────────────────────────┤
│                   REPOSITORY                                 │
│         ┌─────────────────────────────────┐                 │
│         │    Offline-First Logic           │                 │
│         │  1. Read from local first        │                 │
│         │  2. Sync in background           │                 │
│         │  3. Handle conflicts             │                 │
│         └─────────────────────────────────┘                 │
├─────────────────────────────────────────────────────────────┤
│    LOCAL DATA                    │    REMOTE DATA           │
│  ┌─────────────┐                │  ┌─────────────┐         │
│  │    Drift    │                │  │    API      │         │
│  │  (SQLite)   │                │  │  (Retrofit) │         │
│  └─────────────┘                │  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

### Repository Pattern (Offline-First)

```dart
// lib/features/tasks/data/repositories/task_repository_impl.dart

@LazySingleton(as: TaskRepository)
class TaskRepositoryImpl implements TaskRepository {
  final AppDatabase _database;
  final TasksApi _api;
  final NetworkInfo _networkInfo;
  final SyncService _syncService;

  TaskRepositoryImpl(
    this._database,
    this._api,
    this._networkInfo,
    this._syncService,
  );

  @override
  Stream<List<Task>> watchTasks() {
    // Zawsze zwracaj lokalne dane jako Stream
    return _database.watchAllTasks().map(
          (dbTasks) => dbTasks.map((t) => t.toEntity()).toList(),
        );
  }

  @override
  Future<List<Task>> getAllTasks({bool forceRefresh = false}) async {
    // 1. Zawsze zwróć lokalne dane najpierw
    final localTasks = await _database.getAllTasks();

    // 2. Synchronizuj w tle jeśli jest sieć
    if (await _networkInfo.isConnected) {
      _syncInBackground();
    }

    return localTasks.map((t) => t.toEntity()).toList();
  }

  @override
  Future<Task> createTask({required String title, String? description}) async {
    // 1. Zapisz lokalnie
    final id = await _database.insertTask(
      TasksCompanion(
        title: Value(title),
        description: Value(description),
        createdAt: Value(DateTime.now()),
        syncStatus: const Value(SyncStatus.pending),
      ),
    );

    // 2. Spróbuj zsynchronizować
    if (await _networkInfo.isConnected) {
      try {
        final serverTask = await _api.createTask(
          CreateTaskRequest(title: title, description: description),
        );
        await _database.markTaskAsSynced(id, serverTask.id);
      } catch (_) {
        // Zostaw jako pending - zsynchronizuje się później
      }
    }

    return (await _database.getTaskById(id)).toEntity();
  }

  @override
  Future<void> syncPendingChanges() async {
    if (!await _networkInfo.isConnected) return;

    final pendingTasks = await _database.watchPendingTasks().first;

    for (final task in pendingTasks) {
      try {
        if (task.serverId == null) {
          // Nowy task - utwórz na serwerze
          final serverTask = await _api.createTask(
            CreateTaskRequest(
              title: task.title,
              description: task.description,
            ),
          );
          await _database.markTaskAsSynced(task.id, serverTask.id);
        } else {
          // Istniejący task - zaktualizuj
          await _api.updateTask(
            task.serverId!,
            UpdateTaskRequest(
              title: task.title,
              description: task.description,
              isCompleted: task.isCompleted,
            ),
          );
          await _database.markTaskAsSynced(task.id, task.serverId!);
        }
      } catch (e) {
        // Log error, retry later
        debugPrint('Sync failed for task ${task.id}: $e');
      }
    }
  }

  Future<void> _syncInBackground() async {
    try {
      // Pull changes from server
      final serverTasks = await _api.getTasks();

      // Merge with local (conflict resolution)
      for (final serverTask in serverTasks) {
        await _mergeServerTask(serverTask);
      }

      // Push pending local changes
      await syncPendingChanges();
    } catch (e) {
      debugPrint('Background sync failed: $e');
    }
  }

  Future<void> _mergeServerTask(TaskModel serverTask) async {
    // Implementacja strategii rozwiązywania konfliktów
    // Najprostsza: server wins
    // Lepsza: last-write-wins
    // Najlepsza: manual conflict resolution
  }
}
```

## Sync Service

```dart
// lib/core/services/sync_service.dart

@lazySingleton
class SyncService {
  final TaskRepository _taskRepository;
  final NetworkInfo _networkInfo;

  Timer? _syncTimer;

  SyncService(this._taskRepository, this._networkInfo);

  void startPeriodicSync({Duration interval = const Duration(minutes: 5)}) {
    _syncTimer?.cancel();
    _syncTimer = Timer.periodic(interval, (_) => sync());
  }

  void stopPeriodicSync() {
    _syncTimer?.cancel();
    _syncTimer = null;
  }

  Future<void> sync() async {
    if (!await _networkInfo.isConnected) return;

    try {
      await _taskRepository.syncPendingChanges();
    } catch (e) {
      debugPrint('Sync failed: $e');
    }
  }

  // Wywołaj przy powrocie do foreground
  void onAppResumed() {
    sync();
  }
}
```

## Network Info

```dart
// lib/core/network/network_info.dart

abstract class NetworkInfo {
  Future<bool> get isConnected;
  Stream<bool> get onConnectivityChanged;
}

@LazySingleton(as: NetworkInfo)
class NetworkInfoImpl implements NetworkInfo {
  final Connectivity _connectivity;

  NetworkInfoImpl(this._connectivity);

  @override
  Future<bool> get isConnected async {
    final result = await _connectivity.checkConnectivity();
    return !result.contains(ConnectivityResult.none);
  }

  @override
  Stream<bool> get onConnectivityChanged {
    return _connectivity.onConnectivityChanged.map(
      (results) => !results.contains(ConnectivityResult.none),
    );
  }
}
```

## Simple KV Storage

```dart
// lib/core/storage/app_preferences.dart

@lazySingleton
class AppPreferences {
  final SharedPreferences _prefs;

  AppPreferences(this._prefs);

  // Theme
  ThemeMode get themeMode {
    final value = _prefs.getString('theme_mode');
    return ThemeMode.values.firstWhere(
      (e) => e.name == value,
      orElse: () => ThemeMode.system,
    );
  }

  Future<void> setThemeMode(ThemeMode mode) =>
      _prefs.setString('theme_mode', mode.name);

  // Locale
  String? get locale => _prefs.getString('locale');
  Future<void> setLocale(String locale) => _prefs.setString('locale', locale);

  // Onboarding
  bool get hasSeenOnboarding => _prefs.getBool('has_seen_onboarding') ?? false;
  Future<void> setHasSeenOnboarding(bool value) =>
      _prefs.setBool('has_seen_onboarding', value);

  // Last sync
  DateTime? get lastSyncTime {
    final value = _prefs.getString('last_sync_time');
    return value != null ? DateTime.parse(value) : null;
  }

  Future<void> setLastSyncTime(DateTime time) =>
      _prefs.setString('last_sync_time', time.toIso8601String());
}
```

## Następne kroki

1. → [Drift Setup](./drift-setup.md) - szczegółowa konfiguracja
2. → [Offline First](./offline-first.md) - strategie synchronizacji
3. → [API Networking](../03-api-networking/README.md) - integracja z API
