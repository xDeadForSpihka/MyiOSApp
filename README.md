# MyiOSApp

Простое iOS приложение с интерактивным интерфейсом.

## Возможности

- ✨ Красивый UI с анимациями
- 🔢 Счетчик нажатий
- 🌓 Поддержка светлой и темной темы
- 📱 Адаптивная верстка для iPhone и iPad

## Автоматическая сборка IPA

Проект настроен для автоматической сборки через GitHub Actions на macOS runner.

### Как получить IPA файл:

#### Вариант 1: Автоматическая сборка (рекомендуется)

1. **Создайте репозиторий на GitHub:**
   ```bash
   cd MyiOSApp
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/ВАШ_USERNAME/MyiOSApp.git
   git push -u origin main
   ```

2. **Запустите сборку:**
   - Перейдите на GitHub в раздел "Actions"
   - Выберите workflow "Build iOS IPA"
   - Нажмите "Run workflow"
   - Дождитесь завершения (3-5 минут)

3. **Скачайте IPA:**
   - После завершения сборки перейдите в раздел "Artifacts"
   - Скачайте `MyiOSApp-IPA.zip`
   - Распакуйте и получите `MyiOSApp-unsigned.ipa`

#### Вариант 2: Ручная сборка на macOS

Если у вас есть доступ к Mac:

```bash
cd MyiOSApp
xcodebuild clean build \
  -project MyiOSApp.xcodeproj \
  -scheme MyiOSApp \
  -sdk iphonesimulator \
  -configuration Release \
  -derivedDataPath build \
  CODE_SIGN_IDENTITY="" \
  CODE_SIGNING_REQUIRED=NO

mkdir Payload
cp -r build/Build/Products/Release-iphonesimulator/MyiOSApp.app Payload/
zip -r MyiOSApp.ipa Payload
```

## Важные замечания

⚠️ **Неподписанный IPA:**
- Созданный IPA файл **не подписан** и предназначен только для симулятора
- Для установки на реальное устройство нужен Apple Developer аккаунт ($99/год)

### Для подписи и установки на реальное устройство:

1. **Получите Apple Developer аккаунт** на https://developer.apple.com

2. **Добавьте секреты в GitHub:**
   - `CERTIFICATE_P12` — сертификат разработчика (base64)
   - `CERTIFICATE_PASSWORD` — пароль сертификата
   - `PROVISIONING_PROFILE` — профиль provisioning (base64)
   - `KEYCHAIN_PASSWORD` — пароль для временного keychain

3. **Обновите workflow** для подписи (закомментированная секция в `build-ipa.yml`)

## Структура проекта

```
MyiOSApp/
├── MyiOSApp.xcodeproj/          # Конфигурация Xcode
├── MyiOSApp/
│   ├── AppDelegate.swift        # Точка входа
│   ├── SceneDelegate.swift      # Управление UI сценами
│   ├── ViewController.swift     # Главный экран
│   ├── Info.plist              # Конфигурация приложения
│   ├── Assets.xcassets/        # Ресурсы (иконки, цвета)
│   └── Base.lproj/
│       └── LaunchScreen.storyboard  # Экран запуска
└── .github/
    └── workflows/
        └── build-ipa.yml       # CI/CD pipeline
```

## Требования

- **Для сборки:** macOS с Xcode 15.0+ (или GitHub Actions)
- **Для запуска:** iOS 15.0+
- **Для установки на устройство:** Apple Developer аккаунт

## Альтернативные способы тестирования

Если нет Apple Developer аккаунта:

1. **Xcode Simulator** (бесплатно, только macOS)
2. **TestFlight** (требует Developer аккаунт)
3. **Appetize.io** (онлайн симулятор, платно)

## Лицензия

MIT License - используйте свободно для любых целей.
