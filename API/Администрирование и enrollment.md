---
aliases: [Admin API, Client enrollment]
tags: [api, admin, mtls, enrollment, pki]
---
# Администрирование и enrollment

> Источник: `service/README.md`, `Program.cs`, endpoint groups и SQLite registry в основном репозитории. Сверяйте маршрут с актуальным кодом перед написанием интеграционного клиента.

## Границы доступа

- Административные маршруты требуют клиентский TLS-сертификат и роль `Admin`.
- Подписывающие маршруты требуют роль `SigningOperator` либо `Admin`.
- Первичная регистрация специально допускает запрос без уже выданного client certificate, но защищена одноразовым enrollment invitation.
- Health endpoint допускает подключение без клиентского сертификата.
- Kestrel запрашивает клиентский сертификат, но не требует его на TLS handshake для публичных сценариев health/enrollment. Защита применяется на уровне endpoint authorization.

## Основные группы маршрутов

| Метод | Маршрут | Назначение |
|---|---|---|
| GET | `/api/v1/health` | Health и публичные отпечатки PKI |
| GET | `/api/v1/admin/status` | Identity процесса, HTTPS port, Bridge status |
| GET | `/api/v1/admin/certificates` | Сертификаты `CurrentUser\MY` процесса службы |
| GET/PUT | `/api/v1/admin/logging` | Чтение/переключение interaction logging |
| GET | `/api/v1/admin/logs/{category}/{yyyy-MM-dd}` | Чтение дневного журнала |
| GET/POST | `/api/v1/admin/clients` | Список/создание клиентских записей |
| PUT | `/api/v1/admin/clients/{clientId}/status` | Изменение статуса |
| PUT | `/api/v1/admin/clients/{clientId}/roles` | Изменение ролей |
| GET | `/api/v1/admin/clients/{clientId}/certificates` | Сертификаты клиента |
| GET | `/api/v1/admin/registry/audit` | Административный audit |
| POST | `/api/v1/admin/clients/{clientId}/enrollment-invitations` | Создать invitation |
| POST | `/api/v1/enrollment/complete` | Первичная регистрация по invitation и CSR |
| POST | `/api/v1/certificates/renew` | Продление через новый CSR действующего клиента |
| GET | `/api/v1/pki/revocations` | Подписанный прикладной feed отзыва |

Таблица отражает документированный набор service host. Не использовать её вместо OpenAPI: отдельная опубликованная OpenAPI specification здесь не подтверждена.

## Enrollment invitation

Invitation создаётся администратором и предназначен для первичного enrollment. Текущие свойства реализации:
- срок действия задаётся в диапазоне 5–60 минут;
- токен 256-bit;
- raw token возвращается только один раз;
- в SQLite сохраняется SHA-256 hash токена;
- новое приглашение отзывает предыдущее неиспользованное;
- enrollment ограничен 5 запросами в минуту на IP;
- размер enrollment request ограничен 128 KiB.

Не помещать токен в тикеты, обычные логи, историю shell или общедоступные чаты. Передавать по согласованному защищённому каналу и использовать один раз.

## CSR enrollment

Клиент создаёт ключевую пару локально и передаёт CSR. Сервер проверяет invitation и CSR, выпускает clientAuth сертификат и возвращает публичный сертификат/цепочку. Закрытый ключ клиента не передаётся серверу.

Первичный Admin создаётся отдельно локальной утилитой `Medialog.SigningService.AdminBootstrap`: CSR создаётся на машине администратора через Windows CNG, bootstrap допускает регистрацию первой Admin identity только при пустом реестре.

## Renewal и revocation

Renewal требует действующий зарегистрированный mTLS сертификат и CSR нового ключа. Выпуск новой записи и отзыв предыдущего сертификата фиксируются одной SQLite-транзакцией.

`GET /api/v1/pki/revocations` публикует подписанный Issuing CA манифест. Это прикладной signed feed, не стандартный DER CRL и не OCSP responder. Клиент обязан проверять подпись манифеста по заранее доверенному Issuing CA.

## Роли и состояния

Роли: `Client`, `SigningOperator`, `Admin`. Состояния клиента: `Active`, `Suspended`, `Revoked`. Состояния сертификата: `Active`, `Revoked`.

При registry mode доступ зависит от действительности цепочки, срока, записи сертификата и активного статуса клиента/сертификата. Отозванная клиентская запись терминальна.

## Важное различие

Отключение/отзыв записи в SQLite влияет на авторизацию после проверки сертификата. Это не эквивалент публикации и проверки стандартного CRL/OCSP внешними PKI-клиентами. В коде TLS certificate revocation checking отключён; статус внутреннего client certificate проверяется приложением через registry. Не описывать это как полноценную PKI revocation инфраструктуру.

Связано: [[../PKI/Регистрация клиента]], [[../PKI/Жизненный цикл сертификата]], [[../PKI/Отзыв сертификатов и revocation feed]], [[../Данные/SQLite Registry]].
