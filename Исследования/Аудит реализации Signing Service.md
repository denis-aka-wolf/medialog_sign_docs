---
aliases: [Code audit, Реализация Signing Service]
tags: [research, implementation, architecture, security]
status: source-inspected
source-repository: denis-aka-wolf/medialog_sign_cryptopro
source-commit: 9f523fffd5578d646147e5d43d9fae778fe0b177
---

# Исследование реализации Signing Service

Дата среза: 2026-12-12. Это статический анализ исходного кода основного репозитория `denis-aka-wolf/medialog_sign_cryptopro`, а не результат сборки или эксплуатационного теста. Все выводы ниже относятся к указанному commit и должны перепроверяться при изменении исходников.

## 1. Карта исполнения

Основной поток разделён на три процесса/уровня:

1. Flutter Windows Client формирует HTTPS-запрос и предъявляет клиентский TLS-сертификат.
2. ASP.NET Core Signing Service на .NET 10 принимает запрос, аутентифицирует сертификат, применяет policy авторизации, обращается к SQLite Registry, обрабатывает multipart-файлы и создаёт временную рабочую область.
3. `BridgeProcessClient` запускает отдельный Native Bridge EXE, передаёт одну JSON-команду через stdin и читает JSON-ответ из stdout. Native Bridge x64 вызывает CryptoPro CSP/CAdES Runtime.

Flutter не должен напрямую вызывать CryptoPro API. Bridge не является внутрипроцессной библиотекой службы: граница реализована отдельным процессом ОС.

## 2. TLS и авторизация

В `Program.cs` подтверждены следующие механизмы:

- Kestrel принимает TLS 1.2 и TLS 1.3.
- Клиентский сертификат запрашивается в режиме `AllowCertificate`; защищённые маршруты дополнительно требуют certificate authentication и authorization policy.
- Сертификат проверяется через custom root trust: Root CA задаётся как trust anchor, Issuing CA добавляется как intermediate.
- Проверяются назначение сертификата и срок действия.
- В режиме `CertificateAndRegistry` thumbprint сопоставляется с записью в SQLite Registry; неактивная запись или сертификат отклоняются, роли превращаются в claims.
- Временный bootstrap-путь допускает заранее доверенный thumbprint из конфигурации.
- В режиме `CertificateOnly` registry не требуется, роль Admin может назначаться через список thumbprints конфигурации.
- Политики Admin и SigningOperator разделены; signing policy принимает SigningOperator или Admin.
- Для enrollment настроен fixed-window rate limit: 5 запросов в минуту на IP, без очереди.

Критическое ограничение: online certificate revocation отключён (`NoCheck` и `CheckCertificateRevocation = false`). Комментарии в коде объясняют это отсутствием стандартной CRL/OCSP публикации для внутренних сертификатов. Проверка статуса в registry не эквивалентна проверке отзыва сертификата внешним relying party.

## 3. Контракт операций

Группа `/api/v1/signatures` требует policy `SigningOperator`.

| Маршрут | Вход | Результат |
|---|---|---|
| POST /detached | multipart: document, thumbprint; profile и tspUrl опциональны | бинарный .p7s |
| POST /attached | multipart: document, thumbprint; profile и tspUrl опциональны | бинарный .p7m |
| POST /verify/detached | multipart: document и signature | JSON с valid, apiSucceeded, status и данными signer |
| POST /verify/attached | multipart: signature | JSON с результатом проверки |

Пустой profile нормализуется в CAdES-BES. Для sign endpoint задаётся размер одного файла до 32 MiB; thumbprint ограничен 128 символами, profile — 64, tspUrl — 2048. Временный файл создаётся с FileMode.CreateNew, после операции каталог удаляется в finally.

HTTP 200 при verify означает успешную обработку запроса, но не положительный криптографический результат. Интегратор обязан анализировать как минимум `valid`, `apiSucceeded` и `status`.

## 4. Важное расхождение лимитов HTTP

В `SigningApiEndpoints.cs` задано endpoint metadata `RequestSizeLimit(MaxRequestBytes)`, где MaxRequestBytes = 2 × 32 MiB + 1 MiB. В `Program.cs` глобальный `KestrelServerOptions.Limits.MaxRequestBodySize` установлен в 128 KiB.

Это потенциальное расхождение конфигурации, но статического чтения недостаточно, чтобы объявить его доказанным runtime-дефектом: необходимо подтвердить, что конкретная metadata применяется в используемом pipeline и меняет `IHttpMaxRequestBodySizeFeature` до чтения multipart body. Документация Microsoft описывает per-request override через metadata/attribute в соответствующих endpoint/action сценариях и прямую настройку `IHttpMaxRequestBodySizeFeature`; окончательный ответ для данного Minimal API host даёт интеграционный тест на реальном Kestrel. До такого теста 32 MiB на файл следует считать заявленным лимитом endpoint, но не подтверждённым фактическим лимитом транспорта.

## 5. Жизненный цикл Native Bridge

`BridgeProcessClient`:

- разрешает относительный путь EXE относительно AppContext.BaseDirectory;
- проверяет существование файла;
- запускает процесс без shell, с перенаправлением stdin/stdout/stderr;
- отправляет JSON одной строкой в stdin и закрывает поток;
- читает stdout с ограничением 8 MiB и stderr с ограничением 256 KiB;
- использует timeout по умолчанию 90 секунд, конфигурационный диапазон ограничен 1–600 секундами;
- при отмене или завершении операции принудительно завершает процесс вместе с деревом процессов;
- интерпретирует `ok=false` как BridgeOperationException.

Это обеспечивает изоляцию нативного кода от процесса ASP.NET Core, но означает запуск отдельного процесса на каждую операцию. В просмотренном коде не обнаружен общий semaphore/очередь для ограничения параллельных запусков Bridge. Производительность, resource exhaustion и поведение под конкурентной нагрузкой требуют нагрузочных испытаний.

## 6. SQLite Registry

`ClientRegistryStore` создаёт SQLite-базу и включает WAL. По исходной схеме присутствуют таблицы:

- `Clients`: идентификатор, отображаемое имя, статус Active/Suspended/Revoked, роли, даты и автор;
- `ClientCertificates`: thumbprint, связь с клиентом, серийный номер, subject/issuer, срок действия, статус и данные отзыва;
- `RegistryAudit`: актор, действие, цель и JSON-детали;
- `EnrollmentInvitations`: hash приглашения, срок действия, использование и отзыв;
- `FirstAdminBootstrap`: одноразовая запись первичного bootstrap, hash токена, request ID, hash CSR и DER сертификат.

Для соединений включены foreign_keys и synchronous=FULL. Для создания backup используется SQLite BackupDatabase, затем выполняется PRAGMA integrity_check; backup с неуспешной проверкой удаляется. Это подтверждает наличие механизма резервного копирования реестра, но не доказывает полноценное восстановление всего состояния PKI/службы.

Код также предотвращает некоторые операции, которые оставили бы систему без активного администратора. Роли ограничены Client, SigningOperator и Admin.

## 7. Нативный криптографический слой

В `native/src/main.cpp` подтверждена компиляционная ориентация на x64 и статические проверки ABI-структур CryptoPro SDK. Код использует Windows CryptoAPI/CNG и CAdES API. Определение signer store зависит от Windows identity процесса: обычная пользовательская identity использует CurrentUser\\MY; виртуальные service accounts NT SERVICE\\* и системные identity переключаются на LocalMachine\\MY.

Это делает фактическую identity службы частью криптографической конфигурации. Успешная подпись из интерактивной консоли не доказывает, что служба увидит тот же сертификат и сможет открыть соответствующий private key container. Необходим отдельный тест под реальной service identity после reboot.

В документации исходного проекта описаны CAdES-BES и повышение профиля через `CadesEnhanceMessage` до CAdES-T/CAdES-X Long Type 1. Сам факт наличия вызовов/спецификации не заменяет тестов timestamp, цепочки доверия, revocation и проверки конечного профиля.

## 8. Сводка рисков и следующих проверок

| Приоритет | Наблюдение | Что требуется |
|---|---|---|
| Критический | 128 KiB Kestrel limit конфликтует с заявленными 32 MiB на файл | End-to-end тесты размеров через Kestrel; согласовать единый лимит |
| Высокий | Bridge выбирает хранилище сертификатов по identity процесса | Подпись/verify под NT SERVICE identity после reboot |
| Высокий | CRL/OCSP online revocation отключён | Утвердить revocation architecture и fail-open/fail-closed |
| Высокий | Нет подтверждения ограничения параллельных Bridge process | Проверить нагрузку, memory/CPU, лимиты процессов и back-pressure |
| Высокий | finally cleanup не покрывает kill/reboot/аварию процесса службы | Stale-temp scavenger, ACL и аварийные тесты |
| Высокий | Backup Registry не доказывает восстановление PKI | Полный backup/restore drill с CA, конфигурацией, сертификатами и данными |
| Средний | Каждый запрос создаёт отдельный Bridge process | Измерить latency и стоимость старта; сравнить с worker/queue архитектурой |
| Средний | Revocation feed прикладной, а не X.509 CRL/OCSP | Проверить canonical serialization, freshness, rollback/replay и клиентское применение |

## 9. Внешние технические источники

- Microsoft, Kestrel request body limits: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/options?view=aspnetcore-10.0
- Microsoft, ASP.NET Core file upload limits and per-request override: https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads
- CryptoPro, CAdES SDK reference: https://docs.cryptopro.ru/cades/reference
- Microsoft, Windows key storage locations and identities: https://learn.microsoft.com/en-us/windows/desktop/SecCNG/key-storage-and-retrieval

Эти материалы подтверждают общие механизмы платформ, но не заменяют проверку конкретной версии CryptoPro Runtime, настроек Windows и сборки Medialog Sign.

## 10. Источники и воспроизводимость

Основной исходный репозиторий: https://github.com/denis-aka-wolf/medialog_sign_cryptopro

Проверенные файлы:
- `service/Medialog.SigningService/Program.cs`
- `service/Medialog.SigningService/SigningApiEndpoints.cs`
- `service/Medialog.SigningService/BridgeProcessClient.cs`
- `service/Medialog.SigningService/ClientRegistryStore.cs`
- `native/src/main.cpp`
- `docs/CADES_API.md`
- `docs/CADES_IMPLEMENTATION_SPEC.md`
- `docs/SDK_INVENTORY.md`

Исходный срез: commit `9f523fffd5578d646147e5d43d9fae778fe0b177`. Перед использованием как актуальной спецификации повторить анализ на HEAD и выполнить воспроизводимые тесты.
