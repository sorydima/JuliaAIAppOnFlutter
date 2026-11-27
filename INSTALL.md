# Installation Guide

**App version:** `1.0.2+3` · **Platforms:** Android, iOS, macOS, Web

## Prerequisites

| Requirement | Notes |
| --- | --- |
| [Flutter SDK](https://flutter.dev/docs/get-started/install) | Stable channel |
| Dart | Bundled with Flutter (`>=2.12.0 <3.0.0` per `pubspec.yaml`) |
| Android Studio + Android SDK | For Android builds |
| Xcode + CocoaPods | For iOS/macOS builds (macOS host required) |
| Google Chrome | For running the web build |

> Julia and Node.js are **not required** for version `1.0.2+3`. AI features are
> delivered through the embedded MagicAI web panel. Native Julia integration is
> planned — see [`docs/ROADMAP.md`](docs/ROADMAP.md).

Verify your environment:

```bash
flutter doctor
```

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/sorydima/JuliaAIAppOnFlutter.git
   cd JuliaAIAppOnFlutter
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Configure the app** (optional)

   Edit [`lib/utils/constants.dart`](lib/utils/constants.dart) to set your own
   menu URLs, AdMob unit IDs, and OneSignal App ID. See
   [`docs/INTEGRATION.md`](docs/INTEGRATION.md) for details.

4. **Run the app**

   ```bash
   flutter run
   ```

## Platform-specific setup

### Android

- Ensure the Android SDK is configured (`flutter doctor --android-licenses`).
- Add your AdMob App ID to `android/app/src/main/AndroidManifest.xml`.
- Storage permission is requested when downloading files.

### iOS

- Run `cd ios && pod install && cd ..` if CocoaPods dependencies are not
  resolved automatically.
- Add your AdMob App ID (`GADApplicationIdentifier`) to `ios/Runner/Info.plist`.
- Configure push notifications for OneSignal in the Apple Developer console.

### macOS

- Enable network access in the macOS entitlements if you customize them.
- Build with `flutter build macos`.

### Web

- Run with a Chrome device: `flutter run -d chrome`.
- Google Mobile Ads and some native permissions are not available on web.

## Build

```bash
flutter build apk          # Android APK
flutter build appbundle    # Android App Bundle
flutter build ios          # iOS (macOS + Xcode)
flutter build macos        # macOS
flutter build web          # Web
```

Or use the provided shortcuts:

```bash
make install   # flutter pub get
make run       # flutter run
make build     # flutter build apk
make test      # flutter test
```

### Docker

```bash
docker compose up --build
```

The `Dockerfile` uses the `cirrusci/flutter:stable` image and runs
`flutter run`.

## Tests

```bash
flutter test
```

The GitHub Actions workflow [`.github/workflows/flutter_ci.yml`](.github/workflows/flutter_ci.yml)
runs `flutter pub get` and `flutter test` on every push and pull request to
`main`.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| `flutter: command not found` | Add Flutter to your `PATH` and reopen the terminal. |
| CocoaPods errors on iOS | Run `cd ios && pod install --repo-update`. |
| Blank WebView / no content | Check your internet connection and the URLs in `constants.dart`. |
| Ads not showing | Verify AdMob IDs, app IDs in native manifests, and that you are on Android/iOS. |
| Push notifications not received | Check the OneSignal App ID and iOS push certificates. |
| Build fails after dependency changes | Run `flutter clean && flutter pub get`. |
