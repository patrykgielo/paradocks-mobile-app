# 03 - API & Networking

> Komunikacja z backendem - REST, GraphQL, WebSocket

## Zawartość

1. [Dio Setup](./dio-setup.md) - Konfiguracja HTTP client
2. [Retrofit](./retrofit.md) - Type-safe API z code generation
3. [Interceptors](./interceptors.md) - Auth, logging, error handling
4. [Error Handling](./error-handling.md) - Obsługa błędów HTTP
5. [Caching](./caching.md) - Cachowanie responses
6. [GraphQL](./graphql.md) - Alternatywa dla REST

## TL;DR - Wybrany stack

```yaml
dependencies:
  dio: ^5.4.0
  retrofit: ^4.1.0
  json_annotation: ^4.9.0
  connectivity_plus: ^6.0.3

dev_dependencies:
  retrofit_generator: ^8.1.0
  json_serializable: ^6.8.0
  build_runner: ^2.4.9
```

## Quick Start

### 1. Dio Setup

```dart
// lib/core/network/dio_client.dart

@module
abstract class NetworkModule {
  @lazySingleton
  Dio provideDio(AuthLocalDataSource authStorage) {
    final dio = Dio(BaseOptions(
      baseUrl: const String.fromEnvironment(
        'API_URL',
        defaultValue: 'https://api.paradocks.com/v1',
      ),
      connectTimeout: const Duration(seconds: 30),
      receiveTimeout: const Duration(seconds: 30),
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
    ));

    dio.interceptors.addAll([
      AuthInterceptor(authStorage),
      LogInterceptor(
        requestBody: true,
        responseBody: true,
        logPrint: (log) => debugPrint(log.toString()),
      ),
      RetryInterceptor(dio: dio),
    ]);

    return dio;
  }
}
```

### 2. API Client z Retrofit

```dart
// lib/features/tasks/data/datasources/tasks_api.dart

import 'package:retrofit/retrofit.dart';
import 'package:dio/dio.dart';

part 'tasks_api.g.dart';

@RestApi()
abstract class TasksApi {
  factory TasksApi(Dio dio, {String baseUrl}) = _TasksApi;

  @GET('/tasks')
  Future<List<TaskModel>> getTasks();

  @GET('/tasks/{id}')
  Future<TaskModel> getTask(@Path('id') String id);

  @POST('/tasks')
  Future<TaskModel> createTask(@Body() CreateTaskRequest request);

  @PUT('/tasks/{id}')
  Future<TaskModel> updateTask(
    @Path('id') String id,
    @Body() UpdateTaskRequest request,
  );

  @DELETE('/tasks/{id}')
  Future<void> deleteTask(@Path('id') String id);

  @GET('/tasks')
  Future<PaginatedResponse<TaskModel>> getTasksPaginated(
    @Query('page') int page,
    @Query('limit') int limit,
    @Query('status') String? status,
  );
}
```

### 3. Modele z Freezed

```dart
// lib/features/tasks/data/models/task_model.dart

@freezed
class TaskModel with _$TaskModel {
  const TaskModel._();

  const factory TaskModel({
    required String id,
    required String title,
    String? description,
    @JsonKey(name: 'is_completed') @Default(false) bool isCompleted,
    @JsonKey(name: 'created_at') required DateTime createdAt,
    @JsonKey(name: 'updated_at') DateTime? updatedAt,
  }) = _TaskModel;

  factory TaskModel.fromJson(Map<String, dynamic> json) =>
      _$TaskModelFromJson(json);

  Task toEntity() => Task(
        id: id,
        title: title,
        description: description,
        isCompleted: isCompleted,
        createdAt: createdAt,
      );
}

@freezed
class CreateTaskRequest with _$CreateTaskRequest {
  const factory CreateTaskRequest({
    required String title,
    String? description,
  }) = _CreateTaskRequest;

  factory CreateTaskRequest.fromJson(Map<String, dynamic> json) =>
      _$CreateTaskRequestFromJson(json);
}
```

### 4. Repository

```dart
// lib/features/tasks/data/repositories/task_repository_impl.dart

@LazySingleton(as: TaskRepository)
class TaskRepositoryImpl implements TaskRepository {
  final TasksApi _api;
  final NetworkInfo _networkInfo;

  TaskRepositoryImpl(this._api, this._networkInfo);

  @override
  Future<List<Task>> getAllTasks() async {
    if (!await _networkInfo.isConnected) {
      throw const NoInternetException();
    }

    try {
      final models = await _api.getTasks();
      return models.map((m) => m.toEntity()).toList();
    } on DioException catch (e) {
      throw _mapDioError(e);
    }
  }

  @override
  Future<Task> createTask({required String title, String? description}) async {
    if (!await _networkInfo.isConnected) {
      throw const NoInternetException();
    }

    try {
      final model = await _api.createTask(
        CreateTaskRequest(title: title, description: description),
      );
      return model.toEntity();
    } on DioException catch (e) {
      throw _mapDioError(e);
    }
  }

  Exception _mapDioError(DioException e) {
    switch (e.type) {
      case DioExceptionType.connectionTimeout:
      case DioExceptionType.sendTimeout:
      case DioExceptionType.receiveTimeout:
        return const TimeoutException();
      case DioExceptionType.badResponse:
        return ApiException(
          message: e.response?.data?['message'] ?? 'Unknown error',
          statusCode: e.response?.statusCode,
          data: e.response?.data,
        );
      default:
        return ApiException(message: e.message ?? 'Unknown error');
    }
  }
}
```

## Architektura API Layer

```
┌─────────────────────────────────────────────────────────┐
│                     PRESENTATION                         │
│                    (ViewModels/Providers)                │
├─────────────────────────────────────────────────────────┤
│                       DOMAIN                             │
│              (Repository Contracts)                      │
├─────────────────────────────────────────────────────────┤
│                        DATA                              │
│  ┌─────────────┐    ┌─────────────┐                     │
│  │ Repository  │───▶│   API       │                     │
│  │   Impl      │    │  (Retrofit) │                     │
│  └─────────────┘    └─────────────┘                     │
│         │                  │                            │
│         ▼                  ▼                            │
│  ┌─────────────┐    ┌─────────────┐                     │
│  │   Models    │    │    Dio      │                     │
│  │  (Freezed)  │    │  (HTTP)     │                     │
│  └─────────────┘    └─────────────┘                     │
└─────────────────────────────────────────────────────────┘
```

## Interceptors

### Auth Interceptor

```dart
class AuthInterceptor extends Interceptor {
  final AuthLocalDataSource _authStorage;

  AuthInterceptor(this._authStorage);

  @override
  Future<void> onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    final token = await _authStorage.getToken();
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    if (err.response?.statusCode == 401) {
      // Token expired - trigger logout
      _authStorage.deleteToken();
      // Można też emitować event do global state
    }
    handler.next(err);
  }
}
```

### Retry Interceptor

```dart
class RetryInterceptor extends Interceptor {
  final Dio dio;
  final int maxRetries;

  RetryInterceptor({required this.dio, this.maxRetries = 3});

  @override
  Future<void> onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) async {
    final retryCount = err.requestOptions.extra['retryCount'] ?? 0;

    if (_shouldRetry(err) && retryCount < maxRetries) {
      await Future.delayed(Duration(seconds: pow(2, retryCount).toInt()));

      try {
        final options = err.requestOptions;
        options.extra['retryCount'] = retryCount + 1;

        final response = await dio.fetch(options);
        handler.resolve(response);
        return;
      } catch (e) {
        // Continue to next retry or fail
      }
    }

    handler.next(err);
  }

  bool _shouldRetry(DioException err) {
    return err.type == DioExceptionType.connectionTimeout ||
        err.type == DioExceptionType.receiveTimeout ||
        (err.response?.statusCode ?? 0) >= 500;
  }
}
```

## Error Handling

```dart
// Mapowanie błędów HTTP na Failures
Failure mapHttpError(DioException e) {
  final statusCode = e.response?.statusCode;
  final data = e.response?.data;

  return switch (statusCode) {
    400 => Failure.validation(errors: _parseValidationErrors(data)),
    401 => const Failure.unauthorized(),
    403 => const Failure.forbidden(),
    404 => Failure.notFound(resource: data?['resource']),
    422 => Failure.validation(errors: _parseValidationErrors(data)),
    429 => const Failure.tooManyRequests(),
    >= 500 => Failure.serverError(
        message: data?['message'] ?? 'Server error',
        statusCode: statusCode,
      ),
    _ => Failure.network(
        message: e.message ?? 'Network error',
        statusCode: statusCode,
      ),
  };
}
```

## Pagination

```dart
@freezed
class PaginatedResponse<T> with _$PaginatedResponse<T> {
  const factory PaginatedResponse({
    required List<T> data,
    required int page,
    required int totalPages,
    required int totalItems,
    required bool hasMore,
  }) = _PaginatedResponse<T>;

  factory PaginatedResponse.fromJson(
    Map<String, dynamic> json,
    T Function(Object? json) fromJsonT,
  ) {
    return PaginatedResponse(
      data: (json['data'] as List).map((e) => fromJsonT(e)).toList(),
      page: json['page'] as int,
      totalPages: json['total_pages'] as int,
      totalItems: json['total_items'] as int,
      hasMore: json['has_more'] as bool,
    );
  }
}
```

## Następne kroki

1. → [Dio Setup](./dio-setup.md) - szczegółowa konfiguracja
2. → [Interceptors](./interceptors.md) - middleware
3. → [Security](../04-security-auth/README.md) - autoryzacja
