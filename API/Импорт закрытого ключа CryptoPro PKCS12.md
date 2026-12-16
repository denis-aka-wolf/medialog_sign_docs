---
aliases: [PKCS#12 signing key import, PFX import, P12 import, CryptoPro private key import]
tags: [api, certificates, private-key, pkcs12, pfx, cryptopro, windows, security]
status: implemented-not-runtime-verified
---

# Импорт закрытого ключа CryptoPro и сертификата из PKCS#12

## Назначение

Операция передаёт с клиентского компьютера на Signing Service один PKCS#12 контейнер `.pfx` или `.p12`, содержащий конечный сертификат подписанта и соответствующий закрытый ключ.

В отличие от PKCS#7/P7B, PKCS#12 может содержать закрытый ключ. Сервер не просто сохраняет сертификат: он импортирует ключевой материал в контексте Windows identity процесса Signing Service, устанавливает сертификат в профиль службы и проверяет возможность выполнить настоящую CAdES-подпись через Native Bridge.

**Endpoint**

```http
POST /api/v1/admin/certificates/import-pkcs12
Content-Type: multipart/form-data
```

Multipart-поля:

| Поле | Тип | Обязательность | Ограничение |
|---|---|---:|---|
| `certificateBundle` | file | да | `.pfx` или `.p12`, 1 байт – 32 MiB |
| `password` | text | да | до 16 KiB в UTF-8 |

Требуются mTLS и серверная роль `Admin`. Повышение прав Flutter-клиента на клиентском компьютере не требуется и не предоставляет дополнительных прав серверной службе.

## Почему используется PKCS#12

Формат P7B/PKCS#7 в существующей операции `/api/v1/admin/certificates/import-p7b` переносит публичные сертификаты и цепочку. Он не содержит закрытый ключ. Установка P7B не создаёт CryptoPro key container и не делает сертификат пригодным для подписания.

PKCS#12/PFX предназначен для переноса сертификата вместе с закрытым ключом. Файл должен быть экспортирован из исходного CryptoPro CSP с включением закрытого ключа и защищён паролем. Исходный контейнер/ключ должен допускать экспорт закрытого ключа: если ключ был создан как non-exportable, сформировать PFX с ним нельзя. Не следует обходить это ограничение изменением ACL или копированием файлов контейнера. Расширение файла само по себе не доказывает его формат: сервер проверяет содержимое PKCS#12 криптографическим загрузчиком Windows/.NET.

## Связь с CryptoPro SDK

В приложенном SDK 5.0.13840 изучены следующие официальные примеры:

- `sdk_5.0.13840/samples/CSP/DecryptKey/DecryptKey.c`: импорт закрытого ключа через `CryptImportKey` в созданный CryptoPro CSP container. Пример использует `CryptAcquireContext`, PBKDF2 через `CALG_PBKDF2_2012_512`, алгоритм экспорта `CALG_PRO12_EXPORT` и импорт `PRIVATEKEYBLOB`.
- `sdk_5.0.13840/samples/CSP/EncryptKey/EncryptKey.c`: парный экспорт закрытого ключа в защищённый CryptoPro blob. Для обратного импорта нужны blob, соль и вектор инициализации.
- `sdk_5.0.13840/samples/CSP/KeyCopy/KeyCopy.c`: перенос ключей между CSP-контейнерами. В комментарии SDK отдельно указано, что перенос `AT_SIGNATURE` выполняется аналогично `AT_KEYEXCHANGE`, при этом требуется перенос соответствующего сертификата.
- `sdk_5.0.13840/samples/CSP/InstallCert/InstallCert.cpp`: обработка PKCS#7-ответа УЦ через PKI Enrollment API `UnixEnroll::acceptPKCS7`.

В текущем HTTP-контракте выбран стандартный перенос PKCS#12. Сервер не принимает отдельные `EncryptedKeyBlob.enc`, `salt.bin` и `vector.bin`: это другой SDK-протокол, который требует парного экспортёра на клиенте и отдельного контракта передачи всех параметров. Не следует переименовывать такие blob-файлы в PFX.

## Алгоритм серверного импорта

1. Сервер проверяет Content-Type, multipart boundary, имена полей и расширение файла.
2. Multipart разбирается потоково через `MultipartReader`. Байты файла читаются в ограниченный буфер памяти; endpoint не использует `ReadFormAsync` и не сохраняет PFX во временный файл приложения.
3. Размер файла ограничен 32 MiB, длина пароля — 4096 символами.
4. `X509CertificateLoader.LoadPkcs12Collection` получает байты и пароль, используя:
   - `X509KeyStorageFlags.MachineKeySet`;
   - `X509KeyStorageFlags.PersistKeySet`;
   - без `Exportable`.
5. Импорт выполняется непосредственно процессом Signing Service. Закрытый ключ сохраняется в машинном keyset в Windows-контексте службы. Это важно: ключ не должен оставаться ephemeral и не должен создаваться в интерактивном профиле администратора, который отправил файл.
6. В коллекции должен быть ровно один сертификат с закрытым ключом. Этот сертификат должен быть конечным сертификатом, а не CA. Сертификат должен быть действителен на текущую дату, разрешать DigitalSignature (если Key Usage задан) и использовать поддерживаемый Native Bridge ГОСТ OID: ГОСТ 2001, ГОСТ 2012-256 или ГОСТ 2012-512.
7. Конечный сертификат устанавливается в `CurrentUser\\MY` профиля службы. Это тот же профиль, где существующая PKI-подсистема создаёт и открывает TLS-сертификаты службы. `LocalMachine\\MY` остаётся read-only fallback для сертификатов, установленных предыдущими версиями.
8. Промежуточные CA из PFX устанавливаются в `CurrentUser\\CA` профиля службы. Самоподписанный root из PFX автоматически не добавляется в доверенные корни. Если цепочка сертификата ещё не доверена службой, администратор должен отдельно проверить fingerprint CA и установить публичную цепочку через [[Импорт сертификатов PKCS7 P7B]].
9. Native Bridge получает сертификат по thumbprint и выполняет CAdES-BES detached signing.
10. Native Bridge проверяет только что созданную подпись. Endpoint возвращает успех только при `valid=true`.
11. Временный диагностический каталог удаляется. Буферы PFX и парольный массив очищаются. Пароль не записывается в аудит и не включается в ответ.

## Почему сертификат хранится в CurrentUser профиля службы

В проекте TLS/PKI уже использует `CurrentUser\\MY` фактической Windows identity Signing Service: это реализовано в `CertificateStore.LoadServerCertificate` и `PkiBootstrapService.EnsureInitialized`.

Использование профиля службы для сертификата подписанта позволяет не выдавать виртуальной service identity административные права на системные хранилища и не менять ACL всего `LocalMachine\\MY`. Закрытый ключ при этом импортируется с `MachineKeySet`, то есть хранится в машинном CryptoAPI keyset, но сертификатная запись находится в профиле службы.

Native Bridge использует `CurrentUser\\MY` как основной signer store и читает `LocalMachine\\MY` как legacy fallback. Список сертификатов объединяет оба источника и сообщает `storeLocation` для каждой записи.

## Проверка результата

Успешный HTTP 200 означает, что выполнены все проверки:

- PKCS#12 расшифрован и разобран;
- найден ровно один конечный сертификат с private key;
- сертификат установлен в `CurrentUser\\MY` профиля службы;
- Native Bridge открыл сертификат и связанный закрытый ключ;
- CryptoPro CAdES создал detached подпись;
- Native Bridge успешно проверил эту подпись.

После импорта дополнительно можно вызвать:

```http
GET /api/v1/admin/certificates
```

Ожидаемые свойства записи: `hasPrivateKey=true`, `isReadyForSigning=true`, `storeLocation=CurrentUser\\MY`.

## Ответ API

Успех:

| Поле | Значение |
|---|---|
| `success` | `true` |
| `thumbprint` | SHA-1 thumbprint сертификата |
| `subject`, `issuer` | DN сертификата |
| `store` | `CurrentUser\\MY` |
| `hasPrivateKey` | `true` |
| `cadesSigningTest` | `true` |
| `cadesVerificationTest` | `true` |
| `intermediateCertificatesInstalled` | число добавленных промежуточных CA |
| `rootCertificatesInstalled` | всегда `0` для этого endpoint |

Основные ошибки:

| HTTP | Код | Значение |
|---|---|---|
| 400 | `MULTIPART_REQUIRED` | запрос не multipart |
| 400 | `INVALID_FILE_EXTENSION` | расширение не .pfx/.p12 |
| 400 | `INVALID_FILE_SIZE` | файл пуст или превышает лимит |
| 400 | `PFX_PASSWORD_REQUIRED` | отсутствует пароль |
| 400 | `PASSWORD_TOO_LONG` | парольное поле превышает 16 KiB |
| 400 | `INVALID_PASSWORD_ENCODING` | пароль не является корректным UTF-8 |
| 400 | `DUPLICATE_PASSWORD_FIELD` | поле password передано несколько раз |
| 400 | `UNEXPECTED_MULTIPART_FIELD` | передано неизвестное multipart-поле |
| 400 | `INVALID_PKCS12_OR_PASSWORD` | неверный пароль или файл не PKCS#12 |
| 400 | `PKCS12_SIGNER_CERTIFICATE_COUNT` | не ровно один конечный сертификат с закрытым ключом |
| `SIGNER_CERTIFICATE_OUTSIDE_VALIDITY` | сертификат не действует на текущую дату |
| `SIGNER_CERTIFICATE_KEY_USAGE_INVALID` | Key Usage запрещает цифровую подпись |
| `UNSUPPORTED_SIGNING_KEY_ALGORITHM` | алгоритм сертификата не поддержан Native Bridge |
| 403 | — | Windows identity не может записать сертификат в профиль службы |
| 503 | — | импорт выполнен, но Native Bridge не смог создать/проверить CAdES или CryptoPro недоступен |

## Безопасность

- Пароль передаётся только в multipart body по HTTPS/mTLS.
- Клиентское поле пароля маскируется и очищается после запроса.
- Клиент очищает сформированный multipart byte buffer после отправки.
- Сервер не пишет пароль, PFX bytes или закрытый ключ в журналы.
- PFX не сохраняется в постоянном каталоге приложения; multipart обрабатывается потоково в памяти.
- Временный файл диагностической подписи удаляется после проверки.
- Импортированный закрытый ключ не помечается экспортируемым.
- Root CA из PFX не становится доверенным автоматически.
- Роль Admin разрешает вызвать API, но не меняет Windows ACL и не превращает процесс службы в администратора.

Операция создаёт постоянный закрытый ключевой контейнер. Удаление сертификата из `CurrentUser\\MY` само по себе не гарантирует удаление CSP key container. Удаление/ротация ключей должны быть отдельной контролируемой операцией с учётом provider/container metadata.

## Ограничения текущей реализации

- Поддерживается PKCS#12/PFX. Набор CryptoPro `EncryptedKeyBlob.enc` + `salt.bin` + `vector.bin` этим endpoint не принимается.
- PFX должен содержать один конечный сертификат подписанта с закрытым ключом.
- Проверка CAdES выполняется под Windows identity Signing Service. Успех на рабочей станции клиента не доказывает, что PFX импортируется на сервере.
- Для полноценной runtime-приёмки нужны Windows integration tests с установленным CryptoPro CSP x64, CAdES Runtime x64 и фактической service identity.
- Если конкретный PFX не сохраняет CryptoPro provider/container metadata или CSP не поддерживает такой импорт, CAdES-тест завершится ошибкой. Такой случай нельзя объявлять успешной установкой только по факту наличия сертификата.

## Проверочный сценарий на Windows

1. Экспортировать сертификат подписанта вместе с закрытым ключом в PKCS#12/PFX из CryptoPro CSP. Задать пароль экспорта.
2. Убедиться, что файл содержит один сертификат подписанта с private key и, при необходимости, публичные сертификаты цепочки. Если корневой CA ещё не доверен профилю службы, заранее импортировать проверенный P7B с его цепочкой.
3. В API Console выбрать **Install signing key from PKCS#12 (.pfx/.p12)**.
4. Выбрать файл и ввести пароль.
5. Отправить запрос с Admin mTLS-сертификатом.
6. Убедиться, что ответ HTTP 200 содержит `hasPrivateKey=true`, `cadesSigningTest=true` и `cadesVerificationTest=true`.
7. Обновить список CryptoPro certificates и проверить `hasPrivateKey=true` и `isReadyForSigning=true`.
8. Выполнить штатную подпись реального документа через Signing Service.
9. Проверить, что после перезапуска службы сертификат и ключ остаются доступными.

До выполнения этого сценария на целевой Windows-машине реализация имеет статус `implemented-not-runtime-verified`.

Связано: [[Импорт сертификатов PKCS7 P7B]], [[../Сервер/Windows Service identity]], [[../Безопасность/Защита ключей]], [[../Разработка/Карта исходного кода]].
