---
title: Служба подписания и HTTP API
tags: [server, api, aspnetcore, mtls]
---

# Служба подписания и HTTP API

## Назначение
Служба подписания — ASP.NET Core приложение на .NET 10, размещаемое как Windows Service. Она предоставляет HTTPS API, проверяет клиентскую идентичность, применяет роли и вызывает Native Bridge. Имя Windows-службы: Medialog CryptoPro Signing Service.

## Сетевой контур
- HTTPS обязателен для удалённого доступа.
- Kestrel использует TLS 1.2 и TLS 1.3.
- Клиентский сертификат запрашивается на TLS handshake.
- Публичные health и enrollment endpoints имеют отдельные правила.
- Защищённые операции требуют клиентский сертификат и авторизацию.
- Enrollment ограничен пятью запросами в минуту на IP.

## Карта маршрутов

| Метод | Маршрут | Назначение | Доступ |
|---|---|---|---|
| GET | /api/v1/health | Проверка доступности и PKI-сводка | Публичный |
| POST | /api/v1/enrollment/complete | Завершение регистрации по приглашению и CSR | HTTPS + одноразовый токен |
| GET | /api/v1/pki/revocations | Информация о revocations, если опубликована | Публичный |
| POST | /api/v1/signatures/detached | Detached-подпись | SigningOperator / Admin |
| POST | /api/v1/signatures/attached | Attached-подпись | SigningOperator / Admin |
| POST | /api/v1/signatures/verify/detached | Проверка detached | SigningOperator / Admin |
| POST | /api/v1/signatures/verify/attached | Проверка attached | SigningOperator / Admin |
| POST | /api/v1/certificates/renew | Обновление клиентского сертификата | Активный клиент |
| GET/POST/PUT | /api/v1/admin/clients... | Клиенты, роли, статусы, приглашения | Admin |
| GET/POST | /api/v1/admin/registry... | Аудит и резервирование реестра | Admin |
| GET/POST | /api/v1/admin/pki... | Диагностика и операции PKI | Admin |
| GET/PUT | /api/v1/admin/logging... | Настройки и чтение журналов | Admin |

Это обзор групп маршрутов, не замена контрактному справочнику. Точные DTO, поля и коды ошибок сверять с docs/API_REFERENCE.md исходного репозитория и актуальными endpoint mappings.

## Подписание: multipart/form-data
Signing endpoints принимают документ в поле document, сертификат подписанта в thumbprint, профиль в profile и необязательный tspUrl.

Ограничения реализации:
- документ: от 1 байта до 32 MiB;
- thumbprint: не более 128 символов;
- profile: не более 64 символов;
- tspUrl: не более 2048 символов;
- размер multipart запроса ограничен с учётом двух файлов и служебных полей;
- если профиль не указан, используется CAdES-BES.

### Ответ signing
Detached:
- MIME application/pkcs7-signature;
- имя signature.p7s;
- заголовки X-Medialog-Operation-Id, X-Medialog-Signature-Format и X-Medialog-Detached: true.

Attached:
- MIME application/pkcs7-mime;
- имя signed.p7m;
- X-Medialog-Detached: false.

## Проверка подписи
Detached verify получает document и signature. Attached verify получает контейнер в поле signature.

Ответ содержит operationId, detached, valid, apiSucceeded, requestedProfile, statusCode, status, signerSubject, signingTime и signatureTimeStampTime, если эти сведения доступны.

> [!important] HTTP 200 и valid=false
> Проверка может штатно завершиться на уровне HTTP, но сообщить, что подпись недействительна. Всегда проверять valid.

## Роли и состояния
Роли: Client, SigningOperator, Admin.
Статусы:
- Active — доступ разрешён при действительном сертификате и подходящей роли.
- Suspended — временно отключён.
- Revoked — отозван, повторная активация той же записи не допускается.

Система защищает от операции, после которой не останется активного Admin.

## Health endpoint
GET /api/v1/health возвращает статус службы, версию и сведения о PKI: отпечатки Root CA, Issuing CA и TLS-сертификата, срок TLS-сертификата и флаг автоматического продления.

Health не проверяет наличие доступного ключа подписанта и не выполняет тестовую подпись.

## Enrollment
1. Admin создаёт клиентскую запись.
2. Admin выпускает одноразовое приглашение.
3. Клиент локально создаёт ключевую пару и CSR.
4. Клиент передаёт invitation token и CSR в enrollment/complete.
5. Сервер проверяет CSR, сам задаёт subject и extensions, выпускает сертификат и регистрирует его.
6. Клиент сверяет Root CA fingerprint по независимому каналу.
7. Клиент использует сертификат для mTLS.

Сырой invitation token возвращается только один раз; SQLite хранит SHA-256 hash. Новое приглашение аннулирует предыдущее неиспользованное.

## Ограничения текущей реализации
- CRL/OCSP публикация и полноценная проверка отзыва PKI не завершены.
- TLS chain revocation check выключен для внутренней PKI; статус клиента проверяется через SQLite.
- Нет подтверждённого промышленного message-level CMS signing/encryption.
- Постоянная очередь операций не подтверждена.
- Сквозной бизнес-процесс Medialog/НетрИка требует отдельного контракта.

См. [[02-Архитектура]], [[10-PKI-и-жизненный-цикл-сертификатов]], [[03-КриптоПро-Bridge]] и [[13-Модель-безопасности]].
