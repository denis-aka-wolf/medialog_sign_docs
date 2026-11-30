---
title: Практика Native Bridge
tags: [native-bridge, powershell, cades, integration-test]
---

# Практика Native Bridge: сертификаты, подписание и проверка

Инструкция рассчитана на Windows x64 и запуск из корня репозитория medialog_sign_cryptopro.

> [!important] Конфиденциальность
> Не публикуйте ФИО владельца сертификата, thumbprint, серийный номер, закрытые ключи, PIN и реальные документы. Используйте локальные тестовые сертификаты.

## 1. Подготовка

~~~powershell
$Bridge = ".\native\build-x64\Release\cryptopro_native_bridge.exe"
Test-Path $Bridge
'{ "action": "status" }' | & $Bridge
~~~

## 2. Список сертификатов

~~~powershell
'{ "action": "list-certificates" }' | & $Bridge
Get-ChildItem Cert:\CurrentUser\My |
  Select-Object Subject, Issuer, Thumbprint, NotBefore, NotAfter, HasPrivateKey
~~~

Bridge читает CurrentUser\My текущего Windows-пользователя.

## 3. Синтетический файл

~~~powershell
New-Item -ItemType Directory -Force .\test-data | Out-Null
$File = Join-Path (Resolve-Path .\test-data).Path 'test-document.txt'
[IO.File]::WriteAllText($File, "Medialog Sign CryptoPro test", [Text.UTF8Encoding]::new($false))
~~~

## 4. Detached CAdES-BES

~~~powershell
$Thumbprint = Read-Host "Thumbprint тестового сертификата"
$InputPath = (Resolve-Path .\test-data\test-document.txt).Path
$OutputPath = Join-Path (Resolve-Path .\test-data).Path 'test-document.p7s'
@{
  action = 'sign-detached'
  inputPath = $InputPath
  outputPath = $OutputPath
  thumbprint = $Thumbprint
  profile = 'CAdES-BES'
} | ConvertTo-Json -Compress | & $Bridge
Get-Item $OutputPath | Select-Object Name, Length
~~~

## 5. Проверка detached

~~~powershell
@{
  action = 'verify-detached'
  inputPath = $InputPath
  signaturePath = $OutputPath
  profile = 'CAdES-BES'
} | ConvertTo-Json -Compress | & $Bridge
~~~

## 6. Проверка изменения документа

~~~powershell
Copy-Item $InputPath "$InputPath.original" -Force
Add-Content -Path $InputPath -Value "Изменение после подписания"
@{
  action = 'verify-detached'
  inputPath = $InputPath
  signaturePath = $OutputPath
  profile = 'CAdES-BES'
} | ConvertTo-Json -Compress | & $Bridge
Move-Item "$InputPath.original" $InputPath -Force
~~~

Ожидаемый отрицательный результат — valid=false и bad_signature. После восстановления исходного файла проверка должна снова пройти.

## 7. Проверка цепочки
При no_chain / 0x800B010A проверьте Root и промежуточные сертификаты. Получайте их из доверенного источника и сверяйте fingerprint независимо. Не устанавливайте неизвестный корневой сертификат только потому, что он пришёл вместе с файлом.

## 8. Фактический результат 29.11.2026
В одной Windows x64 среде с CryptoPro CSP 5.0.13003 и CAdES Runtime x64 подтверждены обнаружение сертификата, наличие связи с закрытым ключом, detached CAdES-BES, успешная проверка исходного файла и отказ после изменения документа. Attached CAdES-BES также подтверждён через HTTP API.

Персональные данные тестового сертификата намеренно не публикуются.

См. [[03-КриптоПро-Bridge]] и [[06-Тестирование]].
