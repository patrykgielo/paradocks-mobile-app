# 08 - CI/CD & DevOps

> Continuous Integration, Deployment i infrastruktura

## Zawartość

1. [GitHub Actions](./github-actions.md) - Pipeline CI/CD
2. [Fastlane](./fastlane.md) - Automatyzacja buildów
3. [Codemagic](./codemagic.md) - Alternatywna platforma
4. [Code Signing](./code-signing.md) - Podpisywanie aplikacji
5. [Release Process](./release-process.md) - Proces wydawania

## TL;DR - Wybrany stack

```
GitHub Actions + Fastlane
```

| Platforma | Koszt | Zalety |
|-----------|-------|--------|
| **GitHub Actions** | Free tier | Integracja z repo, elastyczność |
| **Codemagic** | Free tier | GUI, dedykowane dla Flutter |
| **Bitrise** | Płatne | Zaawansowane workflows |

## Pipeline Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        GIT PUSH                              │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                      CI PIPELINE                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │ Analyze │─▶│  Test   │─▶│  Build  │─▶│ Deploy  │        │
│  │ & Lint  │  │         │  │         │  │ (CD)    │        │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## GitHub Actions Workflows

### CI - Pull Request

```yaml
# .github/workflows/ci.yml

name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

env:
  FLUTTER_VERSION: '3.19.0'

jobs:
  analyze:
    name: Analyze & Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          cache: true

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code
        run: flutter pub run build_runner build --delete-conflicting-outputs

      - name: Analyze
        run: flutter analyze --fatal-infos

      - name: Format check
        run: dart format --set-exit-if-changed lib/

  test:
    name: Test
    runs-on: ubuntu-latest
    needs: analyze
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          cache: true

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code
        run: flutter pub run build_runner build --delete-conflicting-outputs

      - name: Run tests
        run: flutter test --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: coverage/lcov.info
          fail_ci_if_error: true

  build-android:
    name: Build Android
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          cache: true

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code
        run: flutter pub run build_runner build --delete-conflicting-outputs

      - name: Build APK
        run: flutter build apk --release

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: app-release.apk
          path: build/app/outputs/flutter-apk/app-release.apk

  build-ios:
    name: Build iOS
    runs-on: macos-latest
    needs: test
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          cache: true

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code
        run: flutter pub run build_runner build --delete-conflicting-outputs

      - name: Build iOS (no codesign)
        run: flutter build ios --release --no-codesign
```

### CD - Deploy to Stores

```yaml
# .github/workflows/deploy.yml

name: Deploy

on:
  push:
    tags:
      - 'v*'

env:
  FLUTTER_VERSION: '3.19.0'

jobs:
  deploy-android:
    name: Deploy to Play Store
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Decode Keystore
        run: |
          echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > android/app/keystore.jks

      - name: Create key.properties
        run: |
          echo "storePassword=${{ secrets.KEYSTORE_PASSWORD }}" > android/key.properties
          echo "keyPassword=${{ secrets.KEY_PASSWORD }}" >> android/key.properties
          echo "keyAlias=${{ secrets.KEY_ALIAS }}" >> android/key.properties
          echo "storeFile=keystore.jks" >> android/key.properties

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code
        run: flutter pub run build_runner build --delete-conflicting-outputs

      - name: Build App Bundle
        run: flutter build appbundle --release

      - name: Deploy to Play Store
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
          packageName: com.paradocks.app
          releaseFiles: build/app/outputs/bundle/release/app-release.aab
          track: internal

  deploy-ios:
    name: Deploy to TestFlight
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}

      - name: Install Apple certificate
        uses: apple-actions/import-codesign-certs@v2
        with:
          p12-file-base64: ${{ secrets.APPLE_CERTIFICATE_BASE64 }}
          p12-password: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}

      - name: Install provisioning profile
        uses: apple-actions/download-provisioning-profiles@v1
        with:
          bundle-id: com.paradocks.app
          issuer-id: ${{ secrets.APPLE_ISSUER_ID }}
          api-key-id: ${{ secrets.APPLE_KEY_ID }}
          api-private-key: ${{ secrets.APPLE_PRIVATE_KEY }}

      - name: Install dependencies
        run: flutter pub get

      - name: Generate code
        run: flutter pub run build_runner build --delete-conflicting-outputs

      - name: Build IPA
        run: flutter build ipa --release --export-options-plist=ios/ExportOptions.plist

      - name: Upload to TestFlight
        uses: apple-actions/upload-testflight-build@v1
        with:
          app-path: build/ios/ipa/*.ipa
          issuer-id: ${{ secrets.APPLE_ISSUER_ID }}
          api-key-id: ${{ secrets.APPLE_KEY_ID }}
          api-private-key: ${{ secrets.APPLE_PRIVATE_KEY }}
```

## Fastlane Setup

### Android Fastfile

```ruby
# android/fastlane/Fastfile

default_platform(:android)

platform :android do
  desc "Build and deploy to internal track"
  lane :deploy_internal do
    # Build App Bundle
    sh("cd ../.. && flutter build appbundle --release")

    # Upload to Play Store
    upload_to_play_store(
      track: 'internal',
      aab: '../build/app/outputs/bundle/release/app-release.aab',
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end

  desc "Promote internal to beta"
  lane :promote_to_beta do
    upload_to_play_store(
      track: 'internal',
      track_promote_to: 'beta',
      skip_upload_aab: true,
      skip_upload_metadata: true
    )
  end

  desc "Promote beta to production"
  lane :promote_to_production do
    upload_to_play_store(
      track: 'beta',
      track_promote_to: 'production',
      skip_upload_aab: true,
      skip_upload_metadata: true
    )
  end
end
```

### iOS Fastfile

```ruby
# ios/fastlane/Fastfile

default_platform(:ios)

platform :ios do
  desc "Build and deploy to TestFlight"
  lane :deploy_testflight do
    # Ensure we have certificates
    match(type: "appstore", readonly: true)

    # Build Flutter app
    sh("cd ../.. && flutter build ipa --release --export-options-plist=ios/ExportOptions.plist")

    # Upload to TestFlight
    upload_to_testflight(
      ipa: "../build/ios/ipa/Paradocks.ipa",
      skip_waiting_for_build_processing: true
    )
  end

  desc "Submit to App Store Review"
  lane :submit_for_review do
    deliver(
      submit_for_review: true,
      automatic_release: false,
      force: true,
      skip_binary_upload: true,
      skip_screenshots: true,
      skip_metadata: true
    )
  end
end
```

## Secrets Management

### Required Secrets

```yaml
# Android
KEYSTORE_BASE64            # base64 encoded keystore.jks
KEYSTORE_PASSWORD          # Keystore password
KEY_PASSWORD               # Key password
KEY_ALIAS                  # Key alias
GOOGLE_PLAY_SERVICE_ACCOUNT # Google Play API JSON

# iOS
APPLE_CERTIFICATE_BASE64   # P12 certificate
APPLE_CERTIFICATE_PASSWORD # Certificate password
APPLE_ISSUER_ID           # App Store Connect API
APPLE_KEY_ID              # App Store Connect API
APPLE_PRIVATE_KEY         # App Store Connect API (.p8)

# General
FIREBASE_TOKEN            # Firebase CLI token (optional)
```

### Encoding Secrets

```bash
# Encode keystore
base64 -i keystore.jks | pbcopy

# Encode certificate
base64 -i certificate.p12 | pbcopy
```

## Release Process

```
1. Merge to develop     → CI runs, internal build
2. Create release/x.x.x → Beta build
3. QA testing           → Fix bugs in release branch
4. Merge to main        → Production build
5. Tag vX.X.X           → Auto deploy to stores
```

### Version Bumping

```bash
# pubspec.yaml: version: 1.2.3+45
#                        ^^^^^  ^^
#                        name   build number

# Bump patch (1.2.3 → 1.2.4)
# Bump minor (1.2.3 → 1.3.0)
# Bump major (1.2.3 → 2.0.0)
# Always increment build number!
```

## Environment Variables

```yaml
# Flutter build args
flutter build apk --dart-define=FLAVOR=production
flutter build apk --dart-define=API_URL=https://api.paradocks.com
```

## Następne kroki

1. → [GitHub Actions](./github-actions.md) - szczegóły workflows
2. → [Fastlane](./fastlane.md) - konfiguracja Fastlane
3. → [Code Signing](./code-signing.md) - certyfikaty i podpisy
