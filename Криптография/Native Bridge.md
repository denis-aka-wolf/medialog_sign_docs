---
aliases: [CryptoPro Bridge, Native Bridge]
tags: [cryptography, cryptopro, native-bridge, cpp]
---
# Native Bridge

Отдельный Windows x64 процесс на C++17 изолирует CryptoPro CAdES API от .NET и Flutter. Служба запускает его без shell, передаёт одну JSON-команду через stdin и получает JSON через stdout.

Исходный каталог основного репозитория: native/. Локальный исполняемый файл: native/build-x64/Release/cryptopro_native_bridge.exe.

## Действия
| Action | Назначение |
|---|---|
| status | Архитектура, CAdES DLL, CSP providers |
| list-certificates | CurrentUser\My |
| sign-detached / sign-attached | Создание подписи |
| verify-detached / verify-attached | Проверка |
| upgrade-signature | Повышение профиля |

Таймаут SigningService:Bridge:TimeoutSeconds по умолчанию 90 секунд, диапазон 1–600. CAdES-T и CAdES-X Long Type 1 есть в контракте, но не подтверждены интеграционными тестами.

Связано: [[CryptoPro CSP]], [[CAdES]], [[Форматы подписи]], [[../Сервер/Windows Service identity]].
