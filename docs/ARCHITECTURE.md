# Архитектура приложения

**Версия:** `1.0.2+3` · **Платформы:** Android, iOS, macOS, Web

## Обзор

Julia AI — клиентское Flutter-приложение, которое инкапсулирует веб-панель
MagicAI в нативном WebView. Приложение отвечает за навигацию, онбординг,
монетизацию, push-уведомления и обработку платформенных возможностей, тогда как
сами AI-функции выполняются на стороне веб-платформы.

```text
┌──────────────────────────────────────────────────────────────┐
│                        Flutter (UI)                           │
│                                                               │
│  main.dart ──► MaterialApp ──► OnBoardingPage / HomePage      │
│                                    │                          │
│        ┌───────────────────────────┼───────────────────────┐  │
│        │                           │                       │  │
│   AppBar (CustomText)      BottomNavigation        Floating │  │
│   (SalomonBottomBar)        (4 раздела)            Menu (4) │  │
│        │                           │                       │  │
│        └───────────────┬───────────┴───────────────────────┘  │
│                        │                                      │
│                 InAppWebView                                  │
│                        │                                      │
└────────────────────────┼──────────────────────────────────────┘
                         │ HTTPS
                         ▼
              ┌───────────────────────┐
              │  Веб-панель MagicAI    │
              │  (AI-генерация, чат,   │
              │  код, vision, SEO)     │
              └───────────────────────┘
```

## Слои приложения

### 1. Точка входа — [`lib/main.dart`](../lib/main.dart)

- Инициализирует `WidgetsFlutterBinding`, Google Mobile Ads и OneSignal.
- Включает отладку WebView для Android
  (`AndroidInAppWebViewController.setWebContentsDebuggingEnabled`).
- Загружает флаг онбординга из `SharedPreferences`.
- Проверяет интернет-соединение.
- Регистрирует провайдеры `HomePageProvider` и `WebViewProvider` через
  `MultiProvider`.
- Определяет стартовый маршрут: `/onBoardingPage` или `/homePage`.

### 2. Презентация — [`lib/pages`](../lib/pages)

| Файл | Назначение |
| --- | --- |
| [`onboarding.dart`](../lib/pages/onboarding.dart) | Три вводных экрана (`PageView` + `DotsIndicator`), кнопки **Done** и **Skip**, сохранение флага `intro`. |
| [`homepage.dart`](../lib/pages/homepage.dart) | Основной экран: `InAppWebView`, `AppBar`, нижняя навигация, плавающее меню, баннерная реклама, экран отсутствия сети, обработка кнопки «Назад». |

### 3. Состояние — [`lib/provider`](../lib/provider)

Приложение использует паттерн **Provider** (`ChangeNotifier`).

| Провайдер | Состояние |
| --- | --- |
| [`HomePageProvider`](../lib/provider/homepageprovider.dart) | `currentIndex` — активный раздел нижнего меню; `floatingValueCurrent` — открыто ли плавающее меню. |
| [`WebViewProvider`](../lib/provider/webview.dart) | `currentUrl` — текущий URL WebView; метод `changeUrl` уведомляет слушателей. |

### 4. Конфигурация — [`lib/utils/constants.dart`](../lib/utils/constants.dart)

Единая точка настройки приложения:

- тексты и изображения онбординга;
- пункты и URL нижнего меню (4 раздела);
- пункты и URL плавающего меню (4 инструмента);
- идентификаторы рекламных блоков Android/iOS;
- OneSignal App ID;
- флаги видимости AppBar, нижнего и плавающего меню.

### 5. Сервисы и утилиты — [`lib/utils`](../lib/utils)

| Модуль | Роль |
| --- | --- |
| [`adhelper.dart`](../lib/utils/adhelper.dart) | Создание и показ баннерной, межстраничной и вознаграждаемой рекламы с учётом платформы и счётчиков показов. |
| [`global_fuction.dart`](../lib/utils/global_fuction.dart) | Проверка соединения через `InternetAddress.lookup('google.com')` и глобальный флаг `activeConnection`. |
| [`sharedpref.dart`](../lib/utils/sharedpref.dart) | Обёртка над `SharedPreferences`. |
| [`responsible_file.dart`](../lib/utils/responsible_file.dart) | `SizeConfig` — адаптивные множители ширины/высоты и определение мобильной ориентации. |
| [`colors.dart`](../lib/utils/colors.dart) | Фирменная палитра: `colorPrimary` `#02182D`, `colorAccent` `#11C4FF`. |

### 6. Виджеты — [`lib/widget`](../lib/widget)

| Виджет | Роль |
| --- | --- |
| [`custom_text.dart`](../lib/widget/custom_text.dart) | Унифицированный текст с настраиваемым размером, цветом и весом. |
| [`checkinternet.dart`](../lib/widget/checkinternet.dart) | Определение типа подключения через `connectivity`. |

### 7. Модели — [`lib/model/menu.dart`](../lib/model/menu.dart)

Класс `Menu` описывает пункт навигации: `title`, `icon`, `visible`, `url`.

## Потоки данных

### Навигация по разделам

1. Пользователь нажимает элемент `SalomonBottomBar`.
2. `HomePageProvider.changeBottomMenu` обновляет `currentIndex`.
3. В зависимости от индекса показывается межстраничная (`i % 2 == 0`) или
   вознаграждаемая реклама.
4. `WebViewProvider.changeUrl` устанавливает новый URL.
5. `InAppWebView.loadUrl` загружает выбранный раздел.

### Плавающее меню

1. Нажатие на главную FAB открывает радиальное меню
   (`HomePageProvider.floatingValueCurrent`).
2. Выбор инструмента обновляет URL и закрывает меню.
3. После загрузки состояние обновляется через `setState`.

### Проверка соединения

- `checkInternetConnection()` устанавливает глобальный флаг `activeConnection`.
- При `false` поверх WebView отображается экран «Нет интернета» с кнопкой
  **Retry**.

### Обработка «Назад»

- Если WebView может вернуться назад — выполняется `goBack()`.
- Иначе показывается диалог подтверждения выхода с `SystemNavigator.pop()`.

## Монетизация

- **Баннер** — `AdWidget` в нижней части экрана и на онбординге.
- **Межстраничная реклама** — показывается при переключении на чётные разделы
  (порог задаётся `maxInterstitialAdclick`).
- **Вознаграждаемая реклама** — при переключении на нечётные разделы
  (порог `maxRewardAdclick`).

Реклама работает только на Android и iOS; для остальных платформ используются
заглушки-идентификаторы и проверки `Platform.isAndroid` / `Platform.isIOS`.

## Уведомления

OneSignal инициализируется в `main.dart`, запрашивает разрешение на iOS и
использует `oneSignalAppId` из конфигурации.

## Ограничения текущей версии

- AI-логика выполняется веб-панелью; нативный Julia-бэкенд в этой версии
  отсутствует (см. [`ROADMAP.md`](ROADMAP.md)).
- Веб-версия не поддерживает Google Mobile Ads и часть платформенных
  разрешений.
- Тестовые рекламные идентификаторы необходимо заменить перед публикацией.
