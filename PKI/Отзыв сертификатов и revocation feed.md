---
aliases: [Certificate revocation, Revocation feed]
tags: [pki, revocation, crl, ocsp, registry]
---
# Отзыв сертификатов и revocation feed

## Что реализовано

Сервис поддерживает состояния клиентской записи и сертификата в SQLite registry. При renewal новая запись и отзыв предыдущего сертификата фиксируются одной транзакцией. Отдельный endpoint `GET /api/v1/pki/revocations` публикует подписанный Issuing CA манифест отозванных сертификатов.

Подписанный JSON feed является прикладным механизмом Medialog. Клиент должен проверить подпись манифеста заранее доверенным Issuing CA и применить полученные статусы.

## Чего это не означает

Feed не является:
- стандартным DER-encoded X.509 CRL;
- OCSP responder;
- включённым online revocation check в TLS handshake;
- универсальной поддержкой отзыва внешними TLS-клиентами без специальной интеграции.

В `Program.cs` certificate revocation checking отключён (`NoCheck` / `CheckCertificateRevocation = false`) для внутреннего PKI-потока. Внутренние клиентские сертификаты проверяются через цепочку, срок и registry authorization. Это осознанное текущее ограничение, а не эквивалент полноценной PKI revocation.

## Состояния

| Объект | Состояния | Смысл |
|---|---|---|
| Client | Active / Suspended / Revoked | Разрешение клиентской identity |
| Client certificate | Active / Revoked | Разрешение конкретного сертификата |
| Renewal | Новый cert + revoke старого | Переход на новую ключевую пару |

`Revoked` для client record терминален. Не восстанавливать ту же identity простым переключением статуса; создать новую запись и выполнить новый enrollment.

## Обязательные дальнейшие работы

- Определить формат, versioning и срок актуальности feed.
- Подтвердить canonical serialization и проверку подписи клиентом.
- Добавить защиту от rollback/replay старого подписанного manifest (monotonic sequence/issuedAt + persisted highest accepted version).
- Определить поведение при недоступности feed: fail-open/fail-closed по типам операций и политике организации.
- Реализовать и проверить стандартный CRL и/или OCSP, если этого требуют внешние TLS/PKI consumers.
- Проверить renewal, отзыв, истечение, компрометацию ключа и повторное подключение в интеграционных сценариях.
- Установить мониторинг срока действия CA/server/client cert и процедуры key rotation.

## Безопасность

Нельзя трактовать HTTP 200 от revocation feed как доказательство валидности сертификата. Клиент обязан проверить подпись feed и freshness. Нельзя считать запись `Revoked` в БД доступной для внешнего relying party, пока он не получил и не проверил feed.

Связано: [[Жизненный цикл сертификата]], [[Регистрация клиента]], [[../API/Администрирование и enrollment]], [[../Данные/SQLite Registry]].
