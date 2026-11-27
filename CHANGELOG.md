# Журнал изменений

Все значимые изменения в проекте **Julia AI** документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии следуют [Semantic Versioning](https://semver.org/lang/ru/).
Текущая версия приложения: **1.0.2+3** (`version` в [`pubspec.yaml`](pubspec.yaml)).

## [1.0.2+3] - 2026-11-27

### Добавлено

- Экран онбординга из трёх страниц (`intro_1.png`–`intro_3.png`) с сохранением
  флага `intro` в `SharedPreferences` и возможностью пропустить знакомство.
- Нижняя навигация из четырёх разделов: **DashBoard**, **Voice with AI**,
  **CODER**, **AI Vision** (библиотека `salomon_bottom_bar`).
- Плавающее радиальное меню из четырёх инструментов: **AI Plagiarism**,
  **AI Detector**, **SEO Tools**, **Brand Voice**
  (библиотека `flutter_arc_speed_dial`).
- Встроенный WebView (`flutter_inappwebview`) с JavaScript, кэшем, поддержкой
  сторонних cookie и пользовательским User-Agent.
- Жест «потянуть для обновления» (`PullToRefreshController`).
- Обработка скачиваний файлов: запрос разрешения на хранилище и открытие ссылки
  через `url_launcher`.
- Экран «Нет интернета» с кнопкой **Retry** и проверкой соединения
  (`connectivity` + `InternetAddress.lookup`).
- Интеграция Google Mobile Ads: баннер, межстраничная и вознаграждаемая реклама
  (`google_mobile_ads`).
- Push-уведомления через OneSignal с запросом разрешения на iOS.
- Адаптивные размеры интерфейса на основе `SizeConfig`
  (`lib/utils/responsible_file.dart`).
- Централизованная конфигурация приложения в `lib/utils/constants.dart`:
  тексты онбординга, пункты меню и URL, идентификаторы рекламы, OneSignal App ID.
- Тёмная фирменная тема (тёмно-синий `#02182D` и голубой `#11C4FF`).

### Изменено

- Документация проекта обновлена под актуальную архитектуру и версию `1.0.2+3`.
- Описание приложения и инструкции по установке приведены в соответствие с
  реальным поведением приложения (встроенная веб-панель MagicAI).

### Технические детали

- Версия приложения: `1.0.2+3` (сборка 3).
- Dart SDK: `>=2.12.0 <3.0.0`, Flutter (stable).
- Управление состоянием: `provider` (`HomePageProvider`, `WebViewProvider`).
- Целевые платформы: Android, iOS, macOS и Web.
- CI: GitHub Actions (`.github/workflows/flutter_ci.yml`) — `flutter pub get`
  и `flutter test`.

## [1.0.0] - 2025-01-01

### Добавлено

- Первая публичная версия приложения на Flutter.
- Базовая оболочка приложения и точка входа `lib/main.dart`.
- Основа для интеграции ИИ-функций через веб-панель.
- Базовые файлы сообщества: `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `SECURITY.md`, `SUPPORT.md`.
