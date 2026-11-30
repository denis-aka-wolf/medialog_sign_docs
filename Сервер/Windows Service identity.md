---
aliases: [Service account, Session 0]
tags: [server, windows, identity, security]
---
# Windows Service identity

Доступ к CurrentUser\My, профилю, CryptoPro providers и key containers зависит от Windows identity службы.

## Требования
- Выделенная локальная или доменная учётная запись.
- Log on as a service.
- Загруженный профиль, если требуется CryptoPro.
- Доступ к нужным сертификатам и контейнерам ключей.
- ACL на ProgramData, logs и temp.
- LocalSystem не допускается.

Bridge работал в интерактивной сессии пользователя. Это не доказывает доступность ключа в Session 0.

## Приёмочный тест
1. Установить службу с выделенной identity.
2. Проверить StartName и профиль.
3. Проверить providers и store в том же контексте.
4. Выполнить реальную detached и attached подпись.
5. Перезапустить Windows и повторить тест.

Связано: [[Диагностика службы]], [[../Безопасность/Защита ключей]], [[../Система/Критерии готовности]].
