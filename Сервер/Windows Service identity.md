---
aliases: [Service account, Session 0]
tags: [server, windows, identity, security]
---
# Windows Service identity

Доступ к CurrentUser\My, профилю, CryptoPro providers и key containers зависит от Windows identity службы.

## Текущая service identity

Server Setup 2.0 регистрирует службу с внутренним именем MedialogSign и запускает её от встроенной виртуальной учётной записи Windows NT SERVICE\MedialogSign.

Это виртуальная service identity:
- Windows предоставляет её автоматически для службы MedialogSign;
- отдельный локальный пользователь не создаётся и в оснастке «Локальные пользователи и группы» не отображается;
- пароль не задаётся и не хранится;
- Windows автоматически обеспечивает право входа в качестве службы, поэтому установщик не назначает SeServiceLogonRight вручную;
- ServiceProvisioner включает Service SID типа UNRESTRICTED и назначает этому SID ACL на Program Files и ProgramData.

LocalSystem не используется. При обновлении старая служба с внутренним именем MedialogSigningService останавливается; её регистрация удаляется только после успешного запуска новой службы MedialogSign и прохождения HTTPS health check.

## CryptoPro и профиль

Виртуальная учётная запись имеет собственный контекст Windows. Сам факт успешного запуска службы не доказывает, что в её CurrentUser\My доступны сертификаты или что CryptoPro CSP может открыть соответствующий закрытый ключ.

Для production необходимо отдельно проверить:
- загрузку профиля виртуальной service identity;
- доступ к CryptoPro providers и CAdES Runtime из процесса службы;
- видимость сертификата в CurrentUser\My;
- доступ к private key container и разрешение на операцию подписи;
- поведение в Session 0 и после перезагрузки Windows.

Не переносите закрытые ключи в каталог приложения и не сохраняйте PIN/пароли в конфигурации или логах.

## Приёмочный тест

1. Установить службу и проверить StartName: NT SERVICE\MedialogSign.
2. Проверить Service SID и ACL Program Files/ProgramData.
3. Проверить providers и store в контексте процесса службы.
4. Выполнить реальную detached и attached подпись.
5. Перезапустить Windows и повторить тест.

Связано: [[Диагностика службы]], [[../Безопасность/Защита ключей]], [[../Система/Критерии готовности]].
