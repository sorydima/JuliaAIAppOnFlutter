# Интеграция и конфигурация

**Версия:** `1.0.2+3`

## Как устроена интеграция

В текущей версии Julia AI **не использует нативные platform channels** и не
содержит встроенного Julia-движка. Приложение открывает веб-панель MagicAI во
встроенном `InAppWebView`, а все AI-функции выполняются на стороне этой
веб-платформы.

```text
Flutter App  ──►  InAppWebView  ──HTTPS──►  Веб-панель MagicAI
   UI, меню,        загрузка URL            AI-генерация, чат,
   реклама,         и навигация             код, vision, SEO
   уведомления
```

Чтобы подключить собственный экземпляр платформы, достаточно изменить URL в
конфигурации — код WebView трогать не нужно.

## Настройка URL разделов

Все адреса находятся в [`lib/utils/constants.dart`](../lib/utils/constants.dart).

### Нижняя навигация

```dart
// Первый раздел
const String firstMenu = "DashBoard";
const bool firstMenuOpt = true;
const String firstURL = "https://demo.magicai.si/dashboard/user";

// Второй раздел
const String secondMenu = "Voice with AI";
const bool secondMenuOpt = true;
const String secondURL = "https://demo.magicai.si/dashboard/user/openai/chat/ai-chat/ai_realtime_voice_chat";

// Третий раздел
const String thirdMenu = "CODER";
const bool thirdMenuOpt = true;
const String thirdURL = "https://demo.magicai.si/dashboard/user/openai/generator/ai_code_generator/workbook";

// Четвёртый раздел
const String fourthMenu = "AI Vision";
const bool fourthMenuOpt = true;
const String forthURL = "https://demo.magicai.si/dashboard/user/openai/generator/ai_vision/workbook";
```

> Обратите внимание: переменная четвёртого раздела называется `forthURL`
> (историческое написание), а не `fourthURL`.

### Плавающее меню

```dart
const String ffirstMenu = "AI Plagiarism";
const String ffirstURL = "https://demo.magicai.si/dashboard/user/openai/plagiarism";

const String fsecondMenu = "AI Detector";
const String fsecondURL = "https://demo.magicai.si/dashboard/user/openai/detectaicontent";

const String fthirdMenu = "SEO Tools";
const String fthirdURL = "https://demo.magicai.si/dashboard/user/seo";

const String ffourthMenu = "Brand Voice";
const String fforthURL = "https://demo.magicai.si/dashboard/user/brand";
```

Чтобы скрыть пункт, установите соответствующий флаг (`firstMenuOpt`,
`ffirstMenuOpt` и т. д.) в `false` — он не попадёт в список меню.

### Стартовый URL WebView

Начальный адрес задаётся в [`lib/provider/webview.dart`](../lib/provider/webview.dart):

```dart
String currentUrl = "https://demo.magicai.si/dashboard/user";
```

## Настройка внешнего вида

```dart
const String appName = "Julia AI";
const bool appBarHideShow = true;
const bool bottomMenuHideShow = true;
const bool floatingMenuHideShow = true;
const bool introScreenOnOff = true;
```

Цвета задаются в [`lib/utils/colors.dart`](../lib/utils/colors.dart):

```dart
const colorPrimary = Color(0xff02182d); // тёмно-синий фон
const colorAccent  = Color(0xFF11C4ff); // голубой акцент
```

## Google Mobile Ads

Идентификаторы блоков находятся в [`lib/utils/constants.dart`](../lib/utils/constants.dart).
Значения по умолчанию — **тестовые** блоки Google. Перед публикацией замените их
на собственные.

```dart
// Android
const bool bannerAdIs = true;
String bannerAdId = "ca-app-pub-3940256099942544/6300978111";

const bool interstialAdIs = true;
String interstialAdId = "ca-app-pub-3940256099942544/1033173712";
int? maxInterstitialAdclick = 2;

const bool rewardAdIs = true;
String rewardAdId = "ca-app-pub-3940256099942544/5224354917";
int maxRewardAdclick = 2;

// iOS
const bool iosBannerAdIs = true;
String iosBannerAdId = "ca-app-pub-3940256099942544/2934735716";

const bool iosinterstialAdIs = true;
String iosinterstialAdId = "ca-app-pub-3940256099942544/4411468910";

const bool iosrewardAdIs = true;
String iosrewardAdId = "ca-app-pub-3940256099942544/1712485313";
```

Дополнительно укажите свой **AdMob App ID** в нативных манифестах:

- Android — `android/app/src/main/AndroidManifest.xml` (`com.google.android.gms.ads.APPLICATION_ID`);
- iOS — `ios/Runner/Info.plist` (`GADApplicationIdentifier`).

Реклама поддерживается только на Android и iOS.

## OneSignal (push-уведомления)

```dart
String oneSignalAppId = "0a4a70fe-c922-4b2a-979d-21188ae1e916";
```

Замените значение на App ID из вашего проекта OneSignal. Для iOS убедитесь, что
в `ios/Runner/` присутствует корректный `GoogleService-Info.plist` и настроены
push-сертификаты.

## Разрешения

- **Android**: разрешение на хранение запрашивается при скачивании файлов
  (`permission_handler`). Проверьте `AndroidManifest.xml`.
- **iOS**: при первом запуске запрашивается разрешение на push-уведомления.

## Интеграция с Julia (планируется)

Нативная интеграция с Julia (platform channels, локальный движок) в версии
`1.0.2+3` **не реализована**. Она указана в плане развития — см.
[`ROADMAP.md`](ROADMAP.md). До её появления для работы AI-функций требуется
доступ к веб-панели по HTTPS.
