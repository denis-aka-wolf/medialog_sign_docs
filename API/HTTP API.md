---
aliases: [Signing API, REST API]
tags: [api, http, server]
---
# HTTP API

Базовый префикс: `/api/v1`. Текущие маршруты и формы запросов сверены с `service/README.md` и `SigningApiEndpoints.cs` основного репозитория.

## Health и signing

| Метод | Маршрут | Назначение | Доступ |
|---|---|---|---|
| GET | `/api/v1/health` | Health и публичные отпечатки PKI | Без обязательного client cert |
| POST | `/api/v1/signatures/detached` | Detached подпись | mTLS + SigningOperator/Admin |
| POST | `/api/v1/signatures/attached` | Attached подпись | mTLS + SigningOperator/Admin |
| POST | `/api/v1/signatures/verify/detached` | Проверка detached | mTLS + SigningOperator/Admin |
| POST | `/api/v1/signatures/verify/attached` | Проверка attached | mTLS + SigningOperator/Admin |

Sign/verify используют `multipart/form-data`. Detached возвращает `application/pkcs7-signature` (`.p7s`), attached — `application/pkcs7-mime` (`.p7m`). Подробные поля, ограничения и примеры: [[Контракты операций подписи]].

## Администрирование и PKI

Основные документированные маршруты:
- `GET /api/v1/admin/status` — identity процесса, HTTPS port, Bridge status.
- `GET /api/v1/admin/certificates` — сертификаты CurrentUser\MY процесса службы.
- `GET/PUT /api/v1/admin/logging` — состояние/переключение interaction logging.
- `GET /api/v1/admin/logs/{category}/{yyyy-MM-dd}` — дневной журнал.
- `GET/POST /api/v1/admin/clients` — клиентские записи.
- `PUT /api/v1/admin/clients/{clientId}/status` и `/roles` — статус и роли.
- `GET /api/v1/admin/clients/{clientId}/certificates` — сертификаты клиента.
- `GET /api/v1/admin/registry/audit` — административный аудит.
- `POST /api/v1/admin/clients/{clientId}/enrollment-invitations` — одноразовое приглашение.
- `POST /api/v1/enrollment/complete` — первичный CSR enrollment.
- `POST /api/v1/certificates/renew` — renewal по новому CSR действующего клиента.
- `GET /api/v1/pki/revocations` — подписанный прикладной revocation feed.

Административные маршруты требуют mTLS и роль Admin. Enrollment completion не требует ранее выданного client certificate, но защищён одноразовым invitation token. Детали: [[Администрирование и enrollment]].

## Семантика проверки подписи

HTTP status описывает обработку запроса. Для криптографического результата отдельно анализируются `valid`, `apiSucceeded`, `statusCode` и `status`. HTTP 200 не означает, что подпись валидна: ожидаемый негативный результат может быть возвращён как JSON с `valid=false`.

## Лимиты и caveats

Signing endpoint задаёт 32 MiB на файл и request size metadata до `2 × 32 MiB + 1 MiB`. При этом глобальная настройка Kestrel в `Program.cs` задаёт 128 KiB. Фактический эффективный лимит требует end-to-end теста на реальном host. См. [[../Сервер/Ограничения Signing API]].

Публичный OpenAPI/Swagger contract в репозитории не подтверждён. Эта заметка не должна восприниматься как автоматически генерируемая спецификация.

Связано: [[Аутентификация и авторизация]], [[Контракты операций подписи]], [[Администрирование и enrollment]], [[../Криптография/Форматы подписи]], [[../Криптография/Проверка подписи]].
