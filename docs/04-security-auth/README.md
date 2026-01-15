# 04 - Security & Authentication

> Bezpieczeństwo i autoryzacja w aplikacji Flutter

## Zawartość

1. [Authentication Flow](./authentication-flow.md) - Przepływ autoryzacji
2. [Token Management](./token-management.md) - JWT, refresh tokens
3. [Secure Storage](./secure-storage.md) - Bezpieczne przechowywanie
4. [Firebase Auth](./firebase-auth.md) - Integracja z Firebase
5. [Biometrics](./biometrics.md) - Face ID, Fingerprint
6. [Security Checklist](./security-checklist.md) - Lista kontrolna

## TL;DR - Wybrany stack

```yaml
dependencies:
  firebase_auth: ^5.0.0           # lub custom JWT
  flutter_secure_storage: ^9.2.0  # Bezpieczne przechowywanie
  local_auth: ^2.2.0              # Biometria
```

## Authentication Flow

```
┌──────────────────────────────────────────────────────────────┐
│                        LOGIN FLOW                             │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐│
│  │  Login  │────▶│  API    │────▶│ Receive │────▶│  Store  ││
│  │  Form   │     │ Request │     │ Tokens  │     │ Secure  ││
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘│
│       │                                               │      │
│       │              HTTPS ONLY                       ▼      │
│       │                                         ┌─────────┐  │
│       │                                         │ Update  │  │
│       │                                         │  Auth   │  │
│       │                                         │  State  │  │
│       │                                         └─────────┘  │
│       │                                               │      │
│       ▼                                               ▼      │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    AUTHENTICATED                         ││
│  └─────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────┘
```

## Token Management

### JWT Structure

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.   <- Header
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6...  <- Payload
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV...    <- Signature
```

### Token Storage

```dart
// lib/features/auth/data/datasources/auth_local_datasource.dart

class AuthLocalDataSourceImpl implements AuthLocalDataSource {
  final FlutterSecureStorage _secureStorage;

  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';
  static const _tokenExpiryKey = 'token_expiry';

  AuthLocalDataSourceImpl(this._secureStorage);

  @override
  Future<void> saveTokens({
    required String accessToken,
    required String refreshToken,
    required DateTime expiry,
  }) async {
    await Future.wait([
      _secureStorage.write(key: _accessTokenKey, value: accessToken),
      _secureStorage.write(key: _refreshTokenKey, value: refreshToken),
      _secureStorage.write(
        key: _tokenExpiryKey,
        value: expiry.toIso8601String(),
      ),
    ]);
  }

  @override
  Future<String?> getAccessToken() async {
    final expiry = await _getTokenExpiry();
    if (expiry != null && expiry.isBefore(DateTime.now())) {
      // Token expired
      return null;
    }
    return _secureStorage.read(key: _accessTokenKey);
  }

  @override
  Future<String?> getRefreshToken() {
    return _secureStorage.read(key: _refreshTokenKey);
  }

  @override
  Future<void> clearTokens() async {
    await Future.wait([
      _secureStorage.delete(key: _accessTokenKey),
      _secureStorage.delete(key: _refreshTokenKey),
      _secureStorage.delete(key: _tokenExpiryKey),
    ]);
  }

  Future<DateTime?> _getTokenExpiry() async {
    final expiryStr = await _secureStorage.read(key: _tokenExpiryKey);
    return expiryStr != null ? DateTime.parse(expiryStr) : null;
  }
}
```

### Token Refresh Flow

```dart
class AuthInterceptor extends Interceptor {
  final AuthLocalDataSource _authStorage;
  final Dio _dio;
  bool _isRefreshing = false;

  @override
  Future<void> onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    final token = await _authStorage.getAccessToken();
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  Future<void> onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) async {
    if (err.response?.statusCode == 401 && !_isRefreshing) {
      _isRefreshing = true;

      try {
        final refreshed = await _refreshToken();
        if (refreshed) {
          // Retry original request
          final response = await _retry(err.requestOptions);
          handler.resolve(response);
          return;
        }
      } finally {
        _isRefreshing = false;
      }
    }

    handler.next(err);
  }

  Future<bool> _refreshToken() async {
    final refreshToken = await _authStorage.getRefreshToken();
    if (refreshToken == null) return false;

    try {
      final response = await _dio.post(
        '/auth/refresh',
        data: {'refresh_token': refreshToken},
      );

      await _authStorage.saveTokens(
        accessToken: response.data['access_token'],
        refreshToken: response.data['refresh_token'],
        expiry: DateTime.parse(response.data['expires_at']),
      );

      return true;
    } catch (_) {
      await _authStorage.clearTokens();
      return false;
    }
  }

  Future<Response> _retry(RequestOptions options) async {
    final token = await _authStorage.getAccessToken();
    options.headers['Authorization'] = 'Bearer $token';
    return _dio.fetch(options);
  }
}
```

## Secure Storage Configuration

```dart
// iOS - Keychain
// Android - EncryptedSharedPreferences (API 23+)

FlutterSecureStorage _createSecureStorage() {
  return const FlutterSecureStorage(
    aOptions: AndroidOptions(
      encryptedSharedPreferences: true,
      sharedPreferencesName: 'paradocks_secure_prefs',
      preferencesKeyPrefix: 'paradocks_',
    ),
    iOptions: IOSOptions(
      accessibility: KeychainAccessibility.first_unlock_this_device,
      accountName: 'paradocks_keychain',
    ),
  );
}
```

## Firebase Auth Integration

```dart
// lib/features/auth/data/datasources/firebase_auth_datasource.dart

class FirebaseAuthDataSource {
  final FirebaseAuth _auth;

  FirebaseAuthDataSource(this._auth);

  Stream<User?> get authStateChanges => _auth.authStateChanges().map((fbUser) {
        if (fbUser == null) return null;
        return User(
          id: fbUser.uid,
          email: fbUser.email!,
          name: fbUser.displayName ?? '',
        );
      });

  Future<User> signInWithEmail(String email, String password) async {
    try {
      final credential = await _auth.signInWithEmailAndPassword(
        email: email,
        password: password,
      );
      return _mapFirebaseUser(credential.user!);
    } on FirebaseAuthException catch (e) {
      throw _mapFirebaseError(e);
    }
  }

  Future<User> signInWithGoogle() async {
    final googleUser = await GoogleSignIn().signIn();
    if (googleUser == null) throw const AuthException.cancelled();

    final googleAuth = await googleUser.authentication;
    final credential = GoogleAuthProvider.credential(
      accessToken: googleAuth.accessToken,
      idToken: googleAuth.idToken,
    );

    final userCredential = await _auth.signInWithCredential(credential);
    return _mapFirebaseUser(userCredential.user!);
  }

  Future<void> signOut() async {
    await Future.wait([
      _auth.signOut(),
      GoogleSignIn().signOut(),
    ]);
  }

  AuthException _mapFirebaseError(FirebaseAuthException e) {
    return switch (e.code) {
      'user-not-found' => const AuthException.userNotFound(),
      'wrong-password' => const AuthException.invalidCredentials(),
      'email-already-in-use' => const AuthException.emailAlreadyInUse(),
      'weak-password' => const AuthException.weakPassword(),
      'user-disabled' => const AuthException.userDisabled(),
      'too-many-requests' => const AuthException.tooManyRequests(),
      _ => AuthException.unknown(e.message ?? 'Unknown error'),
    };
  }
}
```

## Biometric Authentication

```dart
// lib/features/auth/presentation/providers/biometric_auth.dart

@riverpod
class BiometricAuth extends _$BiometricAuth {
  final LocalAuthentication _localAuth = LocalAuthentication();

  @override
  FutureOr<bool> build() async {
    return _localAuth.canCheckBiometrics;
  }

  Future<bool> authenticate() async {
    try {
      return await _localAuth.authenticate(
        localizedReason: 'Authenticate to access Paradocks',
        options: const AuthenticationOptions(
          stickyAuth: true,
          biometricOnly: true,
        ),
      );
    } catch (e) {
      return false;
    }
  }

  Future<List<BiometricType>> getAvailableBiometrics() async {
    return _localAuth.getAvailableBiometrics();
  }
}
```

## Security Best Practices

### 1. HTTPS Only

```dart
// Wymuszaj HTTPS w Dio
dio.options.baseUrl = 'https://api.paradocks.com';

// Certificate pinning (dla krytycznych aplikacji)
(dio.httpClientAdapter as IOHttpClientAdapter).createHttpClient = () {
  final client = HttpClient();
  client.badCertificateCallback = (cert, host, port) {
    // Verify certificate fingerprint
    return cert.sha256.toString() == expectedFingerprint;
  };
  return client;
};
```

### 2. Nigdy nie loguj wrażliwych danych

```dart
// ❌ Źle
logger.d('Login: email=$email, password=$password');

// ✅ Dobrze
logger.d('Login attempt for: ${email.substring(0, 3)}***');
```

### 3. Walidacja na kliencie I serwerze

```dart
// Walidacja client-side (UX)
String? validateEmail(String? value) {
  if (value == null || value.isEmpty) return 'Email is required';
  if (!RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$').hasMatch(value)) {
    return 'Invalid email format';
  }
  return null;
}

// Ale zawsze waliduj też na serwerze!
```

### 4. Secure random dla tokenów

```dart
import 'dart:math';

String generateSecureToken([int length = 32]) {
  final random = Random.secure();
  const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
  return List.generate(length, (_) => chars[random.nextInt(chars.length)]).join();
}
```

## Security Checklist

- [ ] **Transport Security**
  - [ ] HTTPS only
  - [ ] Certificate pinning (opcjonalnie)
  - [ ] No sensitive data in URLs

- [ ] **Token Security**
  - [ ] Tokens w SecureStorage (nie SharedPrefs)
  - [ ] Short-lived access tokens
  - [ ] Refresh token rotation
  - [ ] Clear tokens on logout

- [ ] **Input Validation**
  - [ ] Client-side validation
  - [ ] Server-side validation
  - [ ] Sanitize user input

- [ ] **Data Protection**
  - [ ] No sensitive data w logs
  - [ ] No secrets w code (use env vars)
  - [ ] Encrypt sensitive local data

- [ ] **Authentication**
  - [ ] Strong password requirements
  - [ ] Rate limiting
  - [ ] 2FA support (opcjonalnie)
  - [ ] Session timeout

## Następne kroki

1. → [Token Management](./token-management.md) - szczegóły JWT
2. → [Firebase Auth](./firebase-auth.md) - pełna integracja
3. → [API Networking](../03-api-networking/README.md) - secure API calls
