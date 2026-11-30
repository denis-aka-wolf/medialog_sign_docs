---
title: CryptoPro Native Bridge
tags: [cryptopro, native-bridge, cades, windows]
---

# CryptoPro Native Bridge

## Назначение

Native Bridge — отдельный Windows x64 процесс на C++17, изолирующий вызовы CryptoPro CAdES SDK от Flutter и HTTP слоя. Он принимает JSON через stdin, выполняет одну операцию и возвращает JSON через stdout.

Исходный каталог: native/. Исполняемый файл: native/build-x64/Release/cryptopro_native_bridge.exe.

> [!important] История реализации
> В раннем прототипе существовал C#/.NET Framework 4.8 каркас CAdESCOM. Текущий серверный путь использует Native Bridge C++ x64. Это разные реализации.

## Контракт процесса

- Один запуск обрабатывает один JSON-запрос.
- Запрос передаётся одной строкой в stdin.
- stdout содержит только JSON-конверт.
- Bridge запускается без shell.
- Путь задаётся SigningService:Bridge:ExecutablePath.
- Таймаут задаётся SigningService:Bridge:TimeoutSeconds, по умолчанию 90 секунд, допустимый диапазон 1–600.

Успех:

~~~json
{"ok":true,"action":"status","data":{}}
~~~

Ошибка:

~~~json
{"ok":false,"action":"status","error":{"code":"ERROR_CODE","message":"Описание ошибки"}}
~~~

## Действия

| action | Назначение |
|---|---|
| status | Архитектура, загрузка CAdES DLL, CSP providers |
| list-certificates | Сертификаты CurrentUser\My |
| sign-detached | Создание отсоединённой подписи |
| sign-attached | Создание присоединённой подписи |
| verify-detached | Проверка detached |
| verify-attached | Проверка attached |
| upgrade-signature | Повышение подписи до расширенного профиля |

Профили, присутствующие в контракте: CAdES-BES, CAdES-T, CAdES-X Long Type 1. Наличие профиля в коде не доказывает успешный интеграционный тест.

## Сертификаты

Bridge читает CurrentUser\My Windows-пользователя, от имени которого запущен процесс. Возвращаются thumbprint, subjectName, issuerName, serialNumber, validFrom, validTo, hasPrivateKey, dateRangeValid и isReadyForSigning.

isReadyForSigning — предварительный фильтр по наличию связи с ключом и сроку действия. Это не доказывает доверие к цепочке, отсутствие отзыва, доступность токена, PIN UI или возможность реальной подписи.

## Подписание

Detached signing использует action, inputPath, outputPath, thumbprint и profile. Для timestamp-сценариев может передаваться tspUrl. Attached использует отдельное действие и создаёт контейнер с включёнными данными.

## Проверка

Detached verify использует исходный документ и отдельный файл подписи. Attached verify получает контейнер с данными. Результат включает valid, apiSucceeded, statusCode, status и доступные сведения о подписанте и времени.

Различайте:
1. Успешный вызов API.
2. Математическую корректность подписи.
3. Доверие к цепочке, отзыв, timestamp и политику организации.

## Статусы

| Статус | Интерпретация |
|---|---|
| success | Проверка успешна |
| bad_signature | Подпись не соответствует данным или контейнер повреждён |
| no_chain | Не построена доверенная цепочка |
| UNSUPPORTED_KEY_ALGORITHM | Не поддерживается сопоставление алгоритма ключа |

Изменение исходного документа после подписания должно приводить к bad_signature.

## Безопасность

- Закрытый ключ не экспортируется.
- PIN не передаётся в JSON и не записывается в журналы.
- stdout зарезервирован для JSON.
- Сервер передаёт Bridge только собственные временные пути.
- HTTP API не принимает произвольный путь к файлу на сервере.

## Подтверждённое и неподтверждённое

Подтверждены на одной Windows x64 конфигурации: обнаружение сертификата, наличие связи с закрытым ключом, detached CAdES-BES, успешная проверка исходного файла и отказ после изменения документа. Attached CAdES-BES подтверждён через HTTP API.

Не подтверждены отдельными тестами: CAdES-T, CAdES-X Long Type 1, upgrade, отмена PIN, RDP, несколько Windows-профилей, большие файлы и работа под выделенной service identity.

См. [[11-Практика-Native-Bridge]] и [[06-Тестирование]].
