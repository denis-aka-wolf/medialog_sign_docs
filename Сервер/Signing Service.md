---
aliases: [Signing Service, Сервер подписания]
tags: [server, dotnet, windows-service]
---
# Signing Service

Сервер построен на ASP.NET Core / .NET 10 и предназначен для работы как Windows Service.

## Ответственность
- HTTPS endpoint и HTTP API.
- mTLS и проверка клиентских сертификатов.
- Авторизация через SQLite registry и роли.
- Enrollment и административные операции PKI.
- Вызов Native Bridge.
- Временные файлы и JSONL журналы.
- Health и admin diagnostics.

Health endpoint подтверждает доступность HTTP-приложения, но не доступ к CryptoPro private key. Окончательный критерий — реальная подпись в контексте службы.

Связано: [[../API/HTTP API]], [[../API/Аутентификация и авторизация]], [[Windows Service identity]], [[Диагностика службы]].
