---
aliases: [Admin API, Client enrollment]
tags: [api, admin, mtls, enrollment, pki]
---
# Администрирование и enrollment

> Источник: `service/Program.cs`, `ClientCertificateIssuer.cs`, `ClientRegistryStore.cs`, Flutter API Console и Windows runner. Сверяйте маршрут с актуальным кодом перед интеграцией.

## Границы доступа

- Административные маршруты требуют клиентский TLS-сертификат и роль `Admin`.
- Подписывающие маршруты требуют роль `SigningOperator` либо `Admin`.
- Первичная регистрация обычного клиента допускает запрос без уже выданного client certificate, но защищена одноразовым enrollment invitation.
- Health endpoint допускает подключение без клиентского сертификата.
- Kestrel запрашивает клиентский сертификат, но не требует его на TLS handshake для публичных сценариев health/enrollment.

## Основные маршруты

| Метод | Маршрут | Назначение |
|---|---|---|
| GET | `/api/v1/health` | Health и публичные отпечатки PKI |
| GET | `/api/v1/admin/status` | Identity процесса и состояние Bridge |
| GET/POST | `/api/v1/admin/clients` | Список/создание клиентских записей |
| PUT | `/api/v1/admin/clients/{clientId}/status` | Изменение статуса |
| PUT | `/api/v1/admin/clients/{clientId}/roles` | Изменение ролей |
| GET | `/api/v1/admin/clients/{clientId}/certificates` | Сертификаты клиента |
| POST | `/api/v1/admin/clients/{clientId}/enrollment-invitations` | Создать invitation |
| POST | `/api/v1/enrollment/complete` | Обычная регистрация по invitation: CSR или server-generated PFX |
| POST | `/api/v1/enrollment/first-admin` | Отдельный bootstrap первого администратора |
| POST | `/api/v1/certificates/renew` | Продление через новый CSR действующего клиента |

## Enrollment invitation

Invitation создаётся администратором и предназначен для первичного enrollment.

- Срок действия: 5–60 минут, default 15.
- Токен содержит 256 бит случайности.
- Raw token возвращается только один раз.
- SQLite хранит SHA-256 hash токена.
- Новое приглашение отзывает предыдущее неиспользованное.
- Enrollment ограничен 5 запросами в минуту на IP.
- Максимальный размер HTTP request body: 128 KiB.

Токен передаётся целевому пользователю по доверенному каналу. Не помещать его в обычные логи, тикеты или репозиторий.

## POST /api/v1/enrollment/complete

Анонимный HTTPS endpoint. `invitationToken` обязателен в обоих режимах.

### Режим A: CSR передан

Запрос:

```json
{
  "invitationToken": "<ONE_TIME_TOKEN>",
  "csrPem": "-----BEGIN CERTIFICATE REQUEST-----\n...\n-----END CERTIFICATE REQUEST-----"
}
```

Сервер проверяет PKCS#10 proof-of-possession, принимает RSA 3072–4096 (по политике issuer), не копирует subject/extensions CSR, формирует сертификат clientAuth и атомарно регистрирует сертификат с потреблением invitation. Закрытый ключ остаётся на клиенте. Отдельное поле `pfxPassword` не требуется и не принимается контрактом запроса.

Ответ содержит `keyMode=client-generated`, `certificatePem`, `issuingCaCertificatePem`, `rootCaCertificatePem`, `rootCaThumbprint`, `thumbprint`, `notBeforeUtc`, `notAfterUtc`.

### Режим B: CSR отсутствует

Запрос:

```json
{
  "invitationToken": "<ONE_TIME_TOKEN>"
}
```

Сервер использует invitation token как пароль PKCS#12; клиент использует тот же токен для импорта PFX. Это 256-битный случайный секрет, поэтому он позволяет повторить запрос без сохранения дополнительного пароля. Пароль не является вторым фактором и не передаётся отдельно от invitation.

Сервер создаёт RSA-3072 ключевую пару, выпускает clientAuth сертификат, экспортирует PFX и сохраняет recovery artifact. PFX шифруется AES-256-GCM; AES-ключ оборачивается открытым ключом Issuing CA через RSA-OAEP-SHA256. SQLite транзакционно регистрирует сертификат, artifact и consumption приглашения.

Ответ содержит:
- `keyMode=server-generated`;
- `pfxBase64` с password-protected PKCS#12;
- публичные сертификат и цепочку;
- thumbprint, serial и validity;
- `pfxPasswordRequired=true`.

Flutter передаёт PFX нативному Windows runner. Он вызывает `PFXImportCertStore` без флага `CRYPT_EXPORTABLE`, использует user keyset и CNG KSP, затем помещает сертификат в `CurrentUser\\MY`. Клиент сверяет thumbprint, проверяет private key и выполняет mTLS health probe.

### Восстановление после потери HTTP-ответа

Для server-generated режима повтор с тем же invitation token возвращает тот же сохранённый PFX, если пароль совпадает и сертификат/клиент активны. Неверный пароль даёт 409. Recovery artifact хранится 30 дней; очистка выполняется при следующем recovery-запросе. Для восстановления нужен прежний закрытый ключ Issuing CA, которым был обёрнут AES-ключ. Backup/rotation PKI обязаны учитывать это требование.

CSR-режим не сохраняет recovery artifact и не поддерживает восстановление ответа после consumption приглашения.

### Ошибки

- 400: некорректный invitation, CSR или пароль PFX.
- 409: приглашение уже использовано/недействительно либо пароль повтора не совпадает.
- 429: превышен rate limit.
- 503: недоступен issuer, повреждён/не расшифровывается recovery artifact или упаковка PFX не выполнена.

## Первый администратор

Первый администратор создаётся отдельно через `POST /api/v1/enrollment/first-admin`. Этот endpoint принимает bootstrap token, requestId, displayName и CSR. Он не использует dual-mode enrollment обычных пользователей. Первый администраторский private key остаётся локальным.

## Renewal и revocation

Renewal требует действующий зарегистрированный mTLS сертификат и CSR нового ключа. Выпуск новой записи и отзыв предыдущего сертификата фиксируются одной SQLite-транзакцией.

`GET /api/v1/pki/revocations` публикует подписанный Issuing CA манифест. Это прикладной signed feed, не стандартный DER CRL и не OCSP responder.

## Роли и состояния

Роли: `Client`, `SigningOperator`, `Admin`. Состояния клиента: `Active`, `Suspended`, `Revoked`. Состояния сертификата: `Active`, `Revoked`.

При registry mode доступ зависит от действительности цепочки, срока, записи сертификата и активного статуса клиента/сертификата.

## Различие ключей

TLS client certificate для mTLS не является сертификатом электронной подписи CryptoPro. Enrollment не создаёт CryptoPro CSP container, не задаёт PIN и не меняет профиль ключей CAdES.

Связано: [[../PKI/Регистрация клиента]], [[../PKI/Жизненный цикл сертификата]], [[../PKI/Отзыв сертификатов и revocation feed]], [[../Данные/SQLite Registry]], [[../Безопасность/Защита ключей]]
