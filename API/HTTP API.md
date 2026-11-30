---
aliases: [Signing API, REST API]
tags: [api, http, server]
---
# HTTP API

Базовый префикс: /api/v1.

| Маршрут | Назначение |
|---|---|
| GET /api/v1/health | Доступность HTTP-службы |
| POST /api/v1/signatures/detached | Detached подпись |
| POST /api/v1/signatures/attached | Attached подпись |
| POST /api/v1/signatures/verify/detached | Проверка detached |
| POST /api/v1/signatures/verify/attached | Проверка attached |
| GET /api/v1/admin/diagnostics | Административная диагностика |

Sign/verify используют multipart загрузки. Detached возвращает application/pkcs7-signature (.p7s), attached — application/pkcs7-mime (.p7m).

HTTP status описывает обработку запроса. Для проверки отдельно анализируются valid, apiSucceeded, statusCode и status.

Связано: [[Аутентификация и авторизация]], [[../Криптография/Форматы подписи]], [[../Криптография/Проверка подписи]].
