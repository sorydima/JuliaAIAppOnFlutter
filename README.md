# Julia AI

**Julia AI** is a cross-platform Flutter application that provides access to AI
tools through an embedded MagicAI web panel inside a native WebView. It brings
text generation, coding assistance, image understanding, SEO tools, and other AI
features together in a single mobile interface.

**Current version:** `1.0.2+3` · **Platforms:** Android, iOS, macOS, Web

https://api.codemagic.io/apps/6b0970cbcf6be3e302086674/6b0970cbcf6be3e302086673/status_badge.svg
[![Codemagic build status](https://api.codemagic.io/apps/6b0970cbcf6be3e302086674/6b0970cbcf6be3e302086673/status_badge.svg)](https://codemagic.io/app/6b0970cbcf6be3e302086674/6b0970cbcf6be3e302086673/latest_build)
[![Flutter CI](https://github.com/sorydima/JuliaAIAppOnFlutter/actions/workflows/flutter_ci.yml/badge.svg)](https://github.com/sorydima/JuliaAIAppOnFlutter/actions/workflows/flutter_ci.yml)

## ✨ Features

- **Embedded AI panel**: a full MagicAI web interface inside a native WebView
  with JavaScript, caching, and cookies enabled.
- **Onboarding**: three intro screens on first launch with saved progress.
- **Bottom navigation**: quick access to **DashBoard**, **Voice with AI**,
  **CODER**, and **AI Vision**.
- **Floating menu**: tools for **AI Plagiarism**, **AI Detector**, **SEO Tools**,
  and **Brand Voice**.
- **Pull-to-refresh**: reload the current page with a swipe.
- **File downloads**: download handling with storage permission requests and
  external app launching.
- **Offline mode**: a "No internet connection" screen with a **Retry** button.
- **Monetization**: banner, interstitial, and rewarded Google Mobile Ads.
- **Push notifications**: OneSignal integration.
- **Responsive UI**: sizes scale to screen dimensions and orientation.
- **Centralized configuration**: all keys and URLs in
  [`lib/utils/constants.dart`](lib/utils/constants.dart).

## 🧱 Tech stack

| Category | Package / technology |
| --- | --- |
| UI | Flutter, Material Design |
| State management | [`provider`](https://pub.dev/packages/provider) |
| WebView | [`flutter_inappwebview`](https://pub.dev/packages/flutter_inappwebview) |
| Ads | [`google_mobile_ads`](https://pub.dev/packages/google_mobile_ads) |
| Push notifications | [`onesignal_flutter`](https://pub.dev/packages/onesignal_flutter) |
| Preferences | [`shared_preferences`](https://pub.dev/packages/shared_preferences) |
| Navigation | [`salomon_bottom_bar`](https://pub.dev/packages/salomon_bottom_bar) |
| Floating menu | [`flutter_arc_speed_dial`](https://pub.dev/packages/flutter_arc_speed_dial) |
| Icons | [`flutter_svg`](https://pub.dev/packages/flutter_svg) |
| Networking | [`connectivity`](https://pub.dev/packages/connectivity), [`url_launcher`](https://pub.dev/packages/url_launcher) |
| Permissions & files | [`permission_handler`](https://pub.dev/packages/permission_handler), [`path_provider`](https://pub.dev/packages/path_provider), [`flutter_downloader`](https://pub.dev/packages/flutter_downloader) |

## 🚀 Getting started

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install) (stable channel)
- Android Studio and the Android SDK — for Android builds
- Xcode and CocoaPods — for iOS and macOS builds
- Google Chrome — for the web build

> Julia and Node.js are **not required** for version `1.0.2+3`. AI features are
> served by the embedded web panel. Native Julia integration is planned — see
> [`docs/ROADMAP.md`](docs/ROADMAP.md).

### Install and run

```bash
# 1. Clone the repository
git clone https://github.com/sorydima/JuliaAIAppOnFlutter.git
cd JuliaAIAppOnFlutter

# 2. Install dependencies
flutter pub get

# 3. Verify your environment
flutter doctor

# 4. Run the app
flutter run
```

For a detailed guide, see [`INSTALL.md`](INSTALL.md).

## ⚙️ Configuration

All settings live in [`lib/utils/constants.dart`](lib/utils/constants.dart):

| Parameter | Purpose |
| --- | --- |
| `appName` | App title in the AppBar |
| `introScreenOnOff` | Enable or disable the onboarding screen |
| `firstIntro*`, `secondIntro*`, `thirdIntro*` | Onboarding texts and images |
| `firstMenu` … `fourthMenu`, `firstURL` … `forthURL` | Bottom navigation sections |
| `ffirstMenu` … `ffourthMenu`, `ffirstURL` … `fforthURL` | Floating menu tools |
| `bannerAdId`, `interstialAdId`, `rewardAdId` | Android ad unit IDs |
| `iosBannerAdId`, `iosinterstialAdId`, `iosrewardAdId` | iOS ad unit IDs |
| `oneSignalAppId` | OneSignal App ID |
| `appBarHideShow`, `bottomMenuHideShow`, `floatingMenuHideShow` | UI visibility flags |

Replace the test Google Mobile Ads IDs and the OneSignal App ID with your own
before publishing. See [`docs/INTEGRATION.md`](docs/INTEGRATION.md).

## 📁 Project structure

```text
lib/
├── main.dart                  # Entry point, providers, service initialization
├── ads/
│   └── banner_ad.dart         # Banner ad
├── model/
│   └── menu.dart              # Menu item model
├── pages/
│   ├── homepage.dart          # Main screen with WebView, menus, and ads
│   └── onboarding.dart        # Onboarding screen
├── provider/
│   ├── homepageprovider.dart  # Bottom and floating menu state
│   └── webview.dart           # Current WebView URL
├── utils/
│   ├── adhelper.dart          # Interstitial and rewarded ad logic
│   ├── colors.dart            # Color palette
│   ├── constants.dart         # App configuration
│   ├── global_fuction.dart    # Internet connectivity check
│   ├── responsible_file.dart  # Responsive sizing (SizeConfig)
│   └── sharedpref.dart        # SharedPreferences helper
└── widget/
    ├── checkinternet.dart     # Connection type detection
    └── custom_text.dart       # Custom text widget
```

## 🏗️ Building

```bash
flutter build apk            # Android APK
flutter build appbundle      # Android App Bundle
flutter build ios            # iOS (requires macOS + Xcode)
flutter build macos          # macOS
flutter build web            # Web
```

Shortcuts are also available: `make install`, `make run`, `make build`,
`make test` (see [`Makefile`](Makefile)), and Docker via
[`docker-compose.yml`](docker-compose.yml).

## 📚 Documentation

- [Installation guide](INSTALL.md)
- [User guide](docs/USAGE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Integration and configuration](docs/INTEGRATION.md)
- [Roadmap](docs/ROADMAP.md)
- [FAQ](FAQ.md)
- [Changelog](CHANGELOG.md)

## 🤝 Contributing

Contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) and
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## 🔒 Security

Report security issues as described in [`SECURITY.md`](SECURITY.md).

## 📄 License

Licensed under the **BSD-3-Clause** license. See [`LICENSE`](LICENSE) for details.

## 📫 Contact and support

- Questions and suggestions: [Issues](https://github.com/sorydima/JuliaAIAppOnFlutter/issues)
- Support: [`SUPPORT.md`](SUPPORT.md)
