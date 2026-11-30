---
aliases: [Client registry database, SQLite]
tags: [data, sqlite, registry, audit]
---
# SQLite Registry

## Назначение и размещение

Signing Service использует локальную SQLite базу через `Microsoft.Data.Sqlite`. Отдельный SQLite Server не нужен. По умолчанию:

```text
%ProgramData%\Medialog\SigningService\data\client-registry.db
```

Путь настраивается через `SigningService:Registry:DatabasePath`. Переменные окружения раскрываются, путь нормализуется до абсолютного, родительский каталог создаётся при инициализации.

## Схема

```mermaid
erDiagram
    Clients ||--o{ ClientCertificates : owns
    Clients {
        string ClientId PK
        string DisplayName
        string Status
        json Roles
        datetime CreatedAtUtc
        datetime UpdatedAtUtc
    }
    ClientCertificates {
        string Thumbprint PK
        string ClientId FK
        string SerialNumber
        string Subject
        string Issuer
        datetime NotBeforeUtc
        datetime NotAfterUtc
        string Status
        datetime RevokedAtUtc
    }
    RegistryAudit {
        integer Id PK
        datetime TimestampUtc
        string Actor
        string Action
        string EntityType
        string EntityId
        json Details
    }
```

Схема показывает логическую модель. Фактический набор колонок следует сверять с текущим DDL в `ClientRegistryStore`.

## Транзакционность и режим

- SQLite WAL.
- `foreign_keys=ON`.
- `synchronous=FULL`.
- Изменение клиента/ролей/статуса и соответствующая запись RegistryAudit выполняются в одной транзакции.
- Временные метки сохраняются в UTC в ISO 8601 round-trip.
- Audit query ограничивает выдачу диапазоном 1–500 записей.

## Авторизация

При registry trust mode сервис после проверки цепочки ищет thumbprint client certificate в `ClientCertificates`, связывает его с `Clients` и допускает только активную запись и активный, неистёкший сертификат. Роли берутся из client record.

Legacy `TrustedClientThumbprints` / `AdminClientThumbprints` остаются fallback для миграции/аварийного восстановления. Если сертификат уже присутствует в registry как неактивный, legacy allowlist не должен возвращать ему доступ.

## Ограничения

- SQLite файл не зашифрован приложением на диске.
- Конфиденциальность и целостность зависят от NTFS ACL, защиты диска и security identity процесса.
- WAL использует соседние `-wal` и `-shm` файлы; ACL только на основной .db недостаточен.
- Не размещать активную БД на SMB/network share и не подключать её одновременно к нескольким хостам без отдельного архитектурного решения.
- RegistryAudit не является tamper-proof: локальный администратор или субъект с правом изменения файла может изменить журнал.
- Копирование только .db во время активной WAL-сессии не является достаточным backup.

## Backup и restore

Предпочтительно использовать SQLite Backup API либо согласованный snapshot после корректной остановки службы. Перед production зафиксировать:
1. периодичность и retention backup;
2. расположение и ACL копий;
3. шифрование backup at rest;
4. процедуру восстановления в изолированной среде;
5. восстановление соответствия сертификатов, CA keys и registry;
6. тест восстановления после аварийного завершения;
7. RPO/RTO и ответственную роль.

## Подтверждённые проверки

В документации исходного проекта зафиксированы локальная проверка `PRAGMA integrity_check = ok`, базовый registry harness 20/20 и расширенный issuer/registry harness 34/34 на 29.11.2026. Эти результаты не доказывают backup/restore, production ACL, нагрузку, multi-host или отказоустойчивость.

Связано: [[Хранилища данных]], [[../PKI/Регистрация клиента]], [[../PKI/Отзыв сертификатов и revocation feed]], [[../Эксплуатация/Резервирование и восстановление]].
