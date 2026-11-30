---
aliases: [HTTP request lifecycle, Signing request pipeline]
tags: [architecture, api, sequence, security]
---
# Жизненный цикл HTTP-запроса

## Контекст

Signing Service реализован как ASP.NET Core host на Kestrel. HTTP endpoint для операций подписи находится в `SigningApiEndpoints`; криптографические действия делегируются отдельному процессу Native Bridge через `BridgeProcessClient`.

## Последовательность detached signing

```mermaid
sequenceDiagram
    autonumber
    participant M as Medialog Client
    participant K as Kestrel / TLS
    participant A as Certificate Auth + Authorization
    participant E as SigningApiEndpoints
    participant F as Temp Workspace
    participant B as BridgeProcessClient
    participant N as Native Bridge EXE
    participant C as CryptoPro CSP / CAdES
    participant L as DailyJsonLog

    M->>K: HTTPS + client certificate + multipart
    K->>A: Validate certificate chain / identity
    A->>A: Resolve registry identity and role
    A-->>K: Authorized SigningOperator/Admin
    K->>E: POST /signatures/detached
    E->>E: Parse multipart and validate fields
    E->>F: Create unique work directory
    E->>F: Copy document to document.bin
    E->>B: JSON action + file paths + thumbprint + profile
    B->>N: Start process, stdin JSON
    N->>C: CryptoPro signing
    C-->>N: CAdES artifact
    N-->>B: JSON response
    B-->>E: Bridge result
    E->>F: Read signature.p7s
    E->>L: SIGNATURE_CREATED metadata
    E-->>M: Binary .p7s + response headers
    E->>F: Delete workspace in finally
```

## Последовательность verification

1. Kestrel принимает HTTPS request и middleware выполняет TLS certificate authentication.
2. Authorization policy проверяет роль для `/api/v1/signatures`.
3. Endpoint читает multipart и проверяет обязательные поля, длины и размеры файлов.
4. Создаётся уникальный временный каталог операции.
5. Upload копируется в файл. Для detached verification копируются и document, и signature; для attached нужен только контейнер.
6. Endpoint передаёт Bridge action, input path, signature path и profile.
7. Bridge запускает CryptoPro verification и возвращает структурированный JSON.
8. Сервис пишет событие и возвращает JSON result. Временный каталог удаляется в `finally`.

## Где проходят границы доверия

- TLS и client certificate authentication устанавливают криптографическую идентичность клиента.
- SQLite registry и роли определяют, разрешено ли этому клиенту выполнять конкретный endpoint.
- Signing thumbprint выбирает сертификат, которым Signing Service будет подписывать. Он не должен путаться с thumbprint mTLS сертификата вызывающей системы.
- Native Bridge получает пути к временным файлам и параметры операции. HTTP клиент не управляет произвольными серверными путями.
- CryptoPro CSP/CAdES выполняет закрытоключевую операцию в контексте процесса Bridge, запущенного Signing Service.

## Идентификаторы и аудит

Текущий `operationId` берётся из `HttpContext.TraceIdentifier`. Он возвращается в response header/JSON и используется в событиях журнала. Это корреляционный идентификатор HTTP запроса, а не durable ID с отдельным хранилищем состояния операции.

Для sign event фиксируются detached flag, profile/format, signing certificate thumbprint, размер входа и выхода. Не логируется содержимое документа. Для verification фиксируются detached flag, valid, status и profile.

## Ошибки и отмена

Bridge operation exception преобразуется в HTTP 422 Problem Details. Непредвиденная ошибка возвращает HTTP 500 Problem Details. Отмена запроса логируется и пробрасывается. Временный каталог удаляется в блоке `finally` при штатном завершении обработчика.

## Отсутствующие слои

Следующие элементы описаны в целевой архитектуре, но не должны считаться реализованными только на основании текущего pipeline:
- durable Operation Manager и state machine;
- очередь/фоновые операции, polling и retry;
- idempotency store и replay protection для application request;
- распределённое ограничение параллелизма и back-pressure;
- гарантированная очистка временных файлов после аварийного завершения процесса/машины;
- неизменяемый внешний audit sink.

Связано: [[Общая архитектура]], [[../API/Контракты операций подписи]], [[../Сервер/Ограничения Signing API]], [[../Безопасность/Модель угроз]].
