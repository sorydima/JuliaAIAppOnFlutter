# Вклад в проект

Спасибо за интерес к **Julia AI** (JuliaAIAppOnFlutter)! Мы рады любому вкладу:
исправлениям ошибок, новым возможностям, улучшению документации и тестов.

**Текущая версия:** `1.0.2+3`

## Перед началом

1. Ознакомьтесь с [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
2. Проверьте существующие [Issues](https://github.com/sorydima/JuliaAIAppOnFlutter/issues),
   чтобы не дублировать работу.
3. Для крупных изменений сначала создайте Issue и опишите предлагаемое решение.

## Требования к окружению

- Flutter SDK (stable)
- Android Studio / Android SDK — для Android
- Xcode + CocoaPods — для iOS/macOS
- Google Chrome — для веб-версии

Подробности — в [`INSTALL.md`](INSTALL.md).

## Как внести изменения

1. Сделайте форк репозитория.
2. Создайте ветку от `main`:

   ```bash
   git checkout -b feature/my-feature
   ```

3. Установите зависимости:

   ```bash
   flutter pub get
   ```

4. Внесите изменения.
5. Проверьте форматирование, статический анализ и тесты:

   ```bash
   dart format lib test
   flutter analyze
   flutter test
   ```

6. Закоммитьте изменения:

   ```bash
   git commit -am "feat: add my feature"
   ```

7. Отправьте ветку и создайте Pull Request:

   ```bash
   git push origin feature/my-feature
   ```

## Стиль кода

- Следуйте правилам [`flutter_lints`](https://pub.dev/packages/flutter_lints),
  подключённым в проекте.
- Используйте `dart format` перед коммитом.
- Названия классов — `UpperCamelCase`, переменных и методов — `lowerCamelCase`,
  констант — `lowerCamelCase` (как в существующем `constants.dart`).
- Новые настраиваемые параметры выносите в [`lib/utils/constants.dart`](lib/utils/constants.dart).
- Для состояния используйте `Provider`/`ChangeNotifier`, как в существующих
  провайдерах.
- Не коммитьте секреты и продакшн-ключи; тестовые идентификаторы рекламы
  оставляйте только в примерах.

## Коммиты и Pull Request

Рекомендуется [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — новая функциональность;
- `fix:` — исправление ошибки;
- `docs:` — документация;
- `refactor:` — рефакторинг без изменения поведения;
- `test:` — тесты;
- `chore:` — служебные изменения.

В описании PR укажите:

- что изменено и зачем;
- связанные Issues (`Closes #123`);
- как проверяли изменения (устройства/платформы, шаги).

## Документация

При изменении поведения приложения обновляйте соответствующие файлы:

- [`README.md`](README.md) — обзор и быстрый старт;
- [`CHANGELOG.md`](CHANGELOG.md) — журнал изменений;
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — архитектура;
- [`docs/INTEGRATION.md`](docs/INTEGRATION.md) — конфигурация;
- [`docs/USAGE.md`](docs/USAGE.md) — руководство пользователя;
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — план развития.

## Сообщения об ошибках

Создавая Issue, укажите:

- версию приложения (`1.0.2+3`) и платформу;
- версию Flutter (`flutter --version`);
- шаги воспроизведения, ожидаемое и фактическое поведение;
- логи/скриншоты, если применимо.

## Безопасность

Не публикуйте уязвимости в открытых Issues — следуйте [`SECURITY.md`](SECURITY.md).
