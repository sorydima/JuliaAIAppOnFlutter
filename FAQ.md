# Frequently Asked Questions

### Q: What is Julia AI (JuliaAIAppOnFlutter)?
A: A cross-platform Flutter application that provides access to AI tools through
an embedded MagicAI web panel. It includes onboarding, bottom navigation, a
floating tools menu, ads, and push notifications.

### Q: What version is the current release?
A: `1.0.2+3`. See [`CHANGELOG.md`](CHANGELOG.md) for the full history.

### Q: What do I need to run the app?
A: Flutter SDK (stable), plus Android Studio for Android or Xcode for iOS/macOS.
Google Chrome is needed for the web build. Julia and Node.js are **not**
required for this version.

### Q: How do I run the app?
A: Clone the repository, run `flutter pub get`, then `flutter run`. See
[`INSTALL.md`](INSTALL.md) for details.

### Q: Which platforms are supported?
A: Android, iOS, macOS, and Web. Google Mobile Ads are available only on Android
and iOS.

### Q: How do I change the sections or their URLs?
A: Edit the menu URLs in [`lib/utils/constants.dart`](lib/utils/constants.dart).
See [`docs/INTEGRATION.md`](docs/INTEGRATION.md).

### Q: How do I hide a menu item?
A: Set the corresponding flag (for example `firstMenuOpt` or `ffirstMenuOpt`) to
`false` in [`lib/utils/constants.dart`](lib/utils/constants.dart).

### Q: How do I disable the onboarding screen?
A: Set `introScreenOnOff` to `false` in [`lib/utils/constants.dart`](lib/utils/constants.dart).

### Q: Why do I see test ads?
A: The default AdMob unit IDs are Google's test IDs. Replace them with your own
production IDs before publishing. See [`docs/INTEGRATION.md`](docs/INTEGRATION.md).

### Q: How do I configure push notifications?
A: Set your OneSignal App ID via `oneSignalAppId` in `constants.dart` and configure
the native projects. See [`docs/INTEGRATION.md`](docs/INTEGRATION.md).

### Q: Can I use my own AI model?
A: Not natively in `1.0.2+3`. AI features run in the embedded web panel. Native
model customization is planned — see [`docs/ROADMAP.md`](docs/ROADMAP.md).

### Q: The WebView shows no content. What should I do?
A: Check your internet connection, tap **Retry** on the offline screen, and
verify the URLs in `constants.dart`.

### Q: How do I contribute?
A: Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

### Q: Where do I report a security issue?
A: Follow [`SECURITY.md`](SECURITY.md). Please do not open public issues for
vulnerabilities.
