# FURY MOBILE — iOS project with the supplied iOS client

В этот проект уже положен настоящий `blackrussia-client` Mach-O arm64,
который был загружен отдельно от Android `libblackrussia-client.so`.

## Что готово
- SwiftUI launcher
- Xcode project
- `Frameworks/blackrussia-client.framework/blackrussia-client`
- Embed + CodeSignOnCopy
- iOS deployment target 13.0
- `@rpath` настроен

## Что ещё обязательно
Предоставленный клиент имеет `@rpath` зависимости:
- `bass.framework`
- `update-manager.framework`

Их нужно положить в `Frameworks/` и добавить в target/Embed Frameworks.
Без них приложение может не собраться или не запуститься.

Также этот пакет не является готовым IPA: подпись и финальная сборка выполняются
Xcode на macOS.

Я намеренно не угадываю сигнатуры `initApple/stepApple/resizeApple`: их ABI нужно
подтвердить по заголовкам/SDK, иначе можно получить падение приложения.

Использовать библиотеку следует только если у тебя есть право на её использование.
