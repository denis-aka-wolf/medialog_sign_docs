---
title: Практика Native Bridge
tags: [native-bridge, powershell, cades, integration-test]
---

# Практика Native Bridge: сертификаты, подписание и проверка

Эта инструкция описывает проверенный сценарий работы с нативным Windows x64 Bridge из PowerShell. Команды рассчитаны на запуск из корня репозитория \`medialog_sign_cryptopro\`.

> [!important] Как передавать команды Bridge
> \`list-certificates\` и \`sign-detached\` не являются командами PowerShell. Это значения поля \`action\` внутри JSON-запроса. JSON передаётся запущенному EXE через stdin:
>
> \`\`\`powershell
> '{"action":"list-certificates"}' | & $Bridge
> \`\`\`
>
> Одна строка JSON — один запуск Bridge. Не запускайте имя действия отдельно в консоли.

## 1. Подготовка

Сначала соберите Native Bridge согласно [[05-Сборка-и-запуск]] и убедитесь, что установлен CryptoPro CAdES Runtime x64.

Из корня репозитория задайте путь к исполняемому файлу:

\`\`\`powershell
$Bridge = ".\native\build-x64\Release\cryptopro_native_bridge.exe"
\`\`\`

Проверить наличие файла:

\`\`\`powershell
Test-Path $Bridge
\`\`\`

Проверить состояние Bridge:

\`\`\`powershell
'{"action":"status"}' | & $Bridge
\`\`\`

В ответе ожидается JSON с \`ok: true\`, \`architecture: "x64"\`, \`cadesDllLoaded: true\` и списком CryptoPro CSP providers.

## 2. Получение списка сертификатов

Выполните:

\`\`\`powershell
'{"action":"list-certificates"}' | & $Bridge
\`\`\`

Bridge читает хранилище сертификатов текущего Windows-пользователя \`CurrentUser\My\`.

Пример структуры ответа:

\`\`\`json
{
  "ok": true,
  "action": "list-certificates",
  "data": {
    "certificates": [
      {
        "thumbprint": "55A229B307443FD3250F06A3E75A0A1AC5D5EDD6",
        "subjectName": "Дикало Екатерина Максимовна",
        "issuerName": "ООО \"Компания \"Тензор\"",
        "serialNumber": "10C293EFF5C1DE104B349DDA89101A7758",
        "validFrom": "2026-10-26T09:23:32Z",
        "validTo": "2027-10-26T09:23:32Z",
        "hasPrivateKey": true,
        "dateRangeValid": true,
        "isReadyForSigning": true
      }
    ]
  }
}
\`\`\`

Фактические значения будут зависеть от хранилища и текущего Windows-профиля.

### Значение полей сертификата

| Поле | Значение |
|---|---|
| \`thumbprint\` | SHA-1 thumbprint сертификата, используется в запросе подписания |
| \`subjectName\` | Владелец сертификата |
| \`issuerName\` | Издатель сертификата |
| \`serialNumber\` | Серийный номер |
| \`validFrom\`, \`validTo\` | Границы срока действия в UTC |
| \`hasPrivateKey\` | В сертификате есть ссылка на закрытый ключ |
| \`dateRangeValid\` | Текущая дата попадает в срок действия сертификата |
| \`isReadyForSigning\` | Одновременно присутствует ссылка на закрытый ключ и сертификат действителен по датам |

> [!warning] Важное ограничение
> \`isReadyForSigning: true\` не является проверкой доверия к цепочке сертификатов, отзыва сертификата или фактической доступности токена. Это предварительный признак по наличию связи с ключом и сроку действия. Возможность реального подписания подтверждается только операцией подписания.

### Проверка сертификата средствами Windows

Подставьте thumbprint нужного сертификата:

\`\`\`powershell
$Thumbprint = "55A229B307443FD3250F06A3E75A0A1AC5D5EDD6"
Get-Item "Cert:\CurrentUser\My\$Thumbprint" | Format-List Subject,Issuer,Thumbprint,NotBefore,NotAfter,HasPrivateKey
\`\`\`

Для отдельной диагностики цепочки можно экспортировать только открытый сертификат и запустить проверку Windows:

\`\`\`powershell
Export-Certificate -Cert (Get-Item "Cert:\CurrentUser\My\$Thumbprint") -FilePath .\test-data\signer.cer -Force | Out-Null
certutil -verify -urlfetch .\test-data\signer.cer
\`\`\`

Если цепочка не строится, изучите конкретный сертификат, отмеченный ошибкой. Устанавливайте недостающие корневые или промежуточные сертификаты только из доверенного официального источника. После изменения хранилища повторите проверку подписи через Bridge.

## 3. Создание тестового документа

Создайте каталог и небольшой UTF-8 документ без BOM:

\`\`\`powershell
New-Item -ItemType Directory -Force .\test-data | Out-Null; [IO.File]::WriteAllText((Join-Path (Resolve-Path .\test-data).Path 'test-document.txt'), "Medialog Sign CryptoPro integration test\`r\`nDate: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')", [Text.UTF8Encoding]::new($false))
\`\`\`

Проверьте, что файл появился:

\`\`\`powershell
Get-Item .\test-data\test-document.txt
\`\`\`

## 4. Подписание файла CAdES-BES detached

Укажите thumbprint сертификата из списка. Пример ниже использует тестовый сертификат Дикало Екатерины Максимовны:

\`\`\`powershell
@{action='sign-detached';inputPath=(Resolve-Path .\test-data\test-document.txt).Path;outputPath=(Join-Path (Resolve-Path .\test-data).Path 'test-document.p7s');thumbprint='55A229B307443FD3250F06A3E75A0A1AC5D5EDD6';profile='CAdES-BES'} | ConvertTo-Json -Compress | & $Bridge
\`\`\`

Поля запроса:

| Поле | Назначение |
|---|---|
| \`action\` | \`sign-detached\` для отсоединённой подписи |
| \`inputPath\` | Полный путь к исходному файлу |
| \`outputPath\` | Полный путь создаваемого файла подписи |
| \`thumbprint\` | Thumbprint сертификата из \`CurrentUser\My\` |
| \`profile\` | Профиль CAdES, в этом примере \`CAdES-BES\` |

Ожидаемая структура успешного ответа:

\`\`\`json
{
  "ok": true,
  "action": "sign-detached",
  "data": {
    "outputPath": "...\test-document.p7s",
    "signatureFormat": "CAdES-BES",
    "requestedProfile": "CAdES-BES",
    "detached": true,
    "bytesWritten": 1218
  }
}
\`\`\`

Файл \`.p7s\` содержит подпись, а исходный документ остаётся отдельным файлом. Для проверки обязательно нужны оба файла.

## 5. Проверка detached-подписи

Проверьте подпись, передав исходный документ и файл подписи:

\`\`\`powershell
@{action='verify-detached';inputPath=(Resolve-Path .\test-data\test-document.txt).Path;signaturePath=(Resolve-Path .\test-data\test-document.p7s).Path;profile='CAdES-BES'} | ConvertTo-Json -Compress | & $Bridge
\`\`\`

Успешная проверка должна вернуть:

- \`ok: true\`;
- \`data.valid: true\`;
- \`data.apiSucceeded: true\`;
- \`data.statusCode: 0\`;
- \`data.status: "success"\`.

Пример фактически полученного успешного результата:

\`\`\`json
{
  "ok": true,
  "action": "verify-detached",
  "data": {
    "valid": true,
    "apiSucceeded": true,
    "requestedProfile": "CAdES-BES",
    "statusCode": 0,
    "status": "success",
    "signerSubject": "Дикало Екатерина Максимовна",
    "signingTime": "2026-11-29T04:53:08Z",
    "signatureTimeStampTime": ""
  }
}
\`\`\`

\`valid\` — итоговый результат проверки. \`apiSucceeded\` показывает, что вызов API проверки завершился успешно. Для положительного результата важны оба значения и \`status: "success"\`.

## 6. Изменение документа после подписания

Чтобы убедиться, что подпись защищает исходное содержимое, добавьте данные в документ после подписания:

\`\`\`powershell
[IO.File]::AppendAllText((Resolve-Path .\test-data\test-document.txt).Path, "\`r\`nMODIFIED AFTER SIGNING", [Text.UTF8Encoding]::new($false))
\`\`\`

Повторите ту же проверку, не пересоздавая файл подписи:

\`\`\`powershell
@{action='verify-detached';inputPath=(Resolve-Path .\test-data\test-document.txt).Path;signaturePath=(Resolve-Path .\test-data\test-document.p7s).Path;profile='CAdES-BES'} | ConvertTo-Json -Compress | & $Bridge
\`\`\`

Ожидаемый результат для изменённого документа:

\`\`\`json
{
  "ok": true,
  "action": "verify-detached",
  "data": {
    "valid": false,
    "apiSucceeded": false,
    "requestedProfile": "CAdES-BES",
    "statusCode": 8,
    "status": "bad_signature",
    "signerSubject": "Дикало Екатерина Максимовна",
    "signingTime": "2026-11-29T04:53:08Z",
    "signatureTimeStampTime": "",
    "win32Error": "0x80091007"
  }
}
\`\`\`

Это ожидаемое отрицательное поведение: исходные данные больше не соответствуют данным, на которых была сформирована подпись. Не трактуйте \`bad_signature\` после изменения документа как сбой подписания.

## 7. Диагностика результата проверки

Наиболее важные статусы:

| Статус | Значение |
|---|---|
| \`success\` | Подпись проверена успешно |
| \`no_chain\` | Не удалось построить доверенную цепочку сертификата |
| \`bad_signature\` | Подпись или подписанные данные не прошли криптографическую проверку |
| \`end_cert_revocation\` | Проблема проверки отзыва конечного сертификата |
| \`chain_cert_revocation\` | Проблема проверки отзыва сертификата в цепочке |

### Ошибка no_chain и код 0x800B010A

В интеграционном тесте подпись была создана успешно, но первая проверка вернула \`no_chain\` и \`0x800B010A\`. В Windows в цепочке сертификата красным был отмечен корневой сертификат Минцифры России. После установки недостающего корневого сертификата повторная проверка той же подписи вернула \`valid: true\` и \`status: success\`.

Это пример проблемы доверия к цепочке, а не доказательство того, что файл не был подписан. Сначала диагностируйте цепочку сертификатов Windows, затем повторяйте проверку Bridge.

## 8. Подтверждённый результат интеграционного теста

На Windows x64 с CryptoPro CSP 5.0.13003, установленным CryptoPro CAdES Runtime x64 и USB-носителем с сертификатом ГОСТ Р 34.10-2012 успешно выполнены:

1. Получение списка сертификатов через \`list-certificates\`.
2. Обнаружение сертификата Дикало Екатерины Максимовны с \`hasPrivateKey: true\` и \`isReadyForSigning: true\`.
3. Создание detached-подписи CAdES-BES.
4. Успешная проверка неизменённого исходного документа.
5. Получение \`no_chain\` до установки недостающего корневого сертификата.
6. Успешная проверка той же подписи после установки корневого сертификата.
7. Получение \`bad_signature\` после изменения исходного документа.

Подтверждён именно базовый цикл CAdES-BES detached. Наличие этого результата не означает, что уже проверены CAdES-T, CAdES-X Long Type 1, upgrade подписи, все типы токенов или промышленная эксплуатация.

## 9. Важные замечания

- Bridge работает с хранилищем \`CurrentUser\My\` того пользователя Windows, от имени которого запущен процесс.
- Не публикуйте закрытые ключи, PIN-коды и реальные персональные данные в репозитории или логах.
- Для повторного положительного теста создайте новый исходный документ и новую подпись. Не используйте уже изменённый \`test-document.txt\` как исходник.
- Не подменяйте проверку подписи одной лишь проверкой срока действия сертификата.
- Не устанавливайте произвольные корневые сертификаты: доверенная цепочка является частью модели безопасности.
