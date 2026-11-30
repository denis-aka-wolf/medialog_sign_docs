---
title: Установщики Windows
tags: [installer, windows, deployment]
---

# Установщики Windows

## Назначение
Пакет Windows содержит отдельные Server Setup и Client Setup. Цель — передать администратору комплект, который разворачивает службу и клиент с предсказуемыми путями и настройками.

Текущая реализация — .NET 10 WinForms self-contained EXE со встроенным ZIP payload. Это базовый установочный механизм, не полноценный enterprise installer.

## Состав пакета

~~~text
Medialog-Sign-CryptoPro-Release/
├── Server/
│   ├── Medialog-Server-Setup.exe
│   └── prerequisites/
├── Client/
│   └── Medialog-Client-Setup.exe
├── Documentation/
│   ├── Administrator-Guide.pdf
│   └── Client-Guide.pdf
└── release-manifest.json
~~~

Фактическое содержимое определяется release packaging script. PDF не считать включённым, пока он не присутствует в артефактах.

## Сценарий установки сервера

~~~mermaid
flowchart TD
    A["Запуск Server Setup с повышением"] --> B["Проверка параметров"]
    B --> C["Проверка порта"]
    C --> D["Распаковка payload"]
    D --> E["Создание каталогов ProgramData"]
    E --> F["Настройка appsettings"]
    F --> G["Базовые ACL"]
    G --> H["Регистрация Windows Service"]
    H --> I["Настройка Firewall"]
    I --> J["Запуск службы"]
    J --> K["Проверка health и диагностики"]
~~~

Последний этап — целевой критерий приемки. Текущая реализация запускает службу, но полноценный health polling и диагностика после запуска не завершены.

## Параметры Server Setup

| Параметр | Назначение | Значение по умолчанию |
|---|---|---|
| Bind address | IP, на котором слушает Kestrel | 0.0.0.0 |
| Advertised DNS/IP | Имя/IP в TLS SAN и клиентском endpoint | Имя компьютера |
| HTTPS port | Порт HTTPS | 8443 |
| Service account | Windows identity службы | .\MedialogSvc |
| Password | Пароль учётной записи | Ввод администратором |

0.0.0.0 означает прослушивание на всех IPv4 интерфейсах. Это не адрес для клиентов и не значение SAN. Advertised DNS/IP задаётся отдельно.

## Учетная запись службы
LocalSystem, SYSTEM и NT AUTHORITY\SYSTEM запрещены. Установщик не должен предлагать этот вариант и не должен переключаться на него при ошибке.

Требования: отдельная локальная или доменная учётная запись; Log on as a service; загруженный профиль; доступ к ProgramData и key containers; CryptoPro CSP/CAdES Runtime; реальная подпись под этой identity.

Пароль должен проходить через безопасный UI и SCM API, не попадать в командную строку, appsettings, response-файлы и журналы.

## Текущая реализация Server Setup
- Self-contained .NET 10 WinForms EXE.
- Встроенный ZIP опубликованной службы и Native Bridge.
- Файлы службы в %ProgramFiles%\Medialog\SigningService.
- Постоянные каталоги в %ProgramData%\Medialog\SigningService.
- Настройка BindAddress, Port, ServerDnsNames, DatabasePath, BackupDirectoryPath и Logging RootPath.
- Базовые ACL.
- Создание Windows Service под введённой identity.
- Firewall rule с LocalSubnet и профилями Domain/Private.
- Запрет перезаписи уже зарегистрированной службы.

## Ограничения Server Setup
- Не завершена проверка существования учётной записи и пароля до начала изменений.
- Не подтверждена выдача Log on as a service.
- Не проверяется загруженный профиль.
- Не обнаруживаются все CryptoPro prerequisites.
- Не проверяется доступ к private key containers под service identity.
- Не выполняется тестовая подпись под service identity.
- Нет полного health polling и admin diagnostics.
- Не завершён TLS SAN/trust acceptance.
- Не реализован запуск Client Setup unelevated в исходной сессии.
- Нет upgrade, repair, uninstall и надёжного rollback.
- Возможны остатки файлов после частичного сбоя.

## Client Setup
Текущий Client Setup:
- self-contained .NET 10 WinForms;
- встраивает ZIP Flutter Release;
- per-user: %LOCALAPPDATA%\Programs\Medialog\SigningClient;
- per-machine: Program Files;
- создаёт ярлык меню «Пуск» и запись удаления;
- удаляет только файлы из собственного manifest.

Не реализованы в мастере: server endpoint, Root CA trust после проверки fingerprint, CNG key pair, CSR enrollment, выбор mTLS сертификата и автоматическое продление.

## Сохранность данных
Удаление и обновление не должны удалять SQLite registry, Root/Issuing CA, private key containers, серверные сертификаты, журналы и резервные копии. Текущий Server Setup не предоставляет полноценный uninstaller.

## Проверки перед выпуском
- [ ] Чистая установка Windows Server.
- [ ] Service account, Log on as a service и профиль.
- [ ] CryptoPro prerequisites.
- [ ] Подпись и verify из Windows Service.
- [ ] SAN и удалённый mTLS.
- [ ] Firewall scope.
- [ ] Rollback после сбоя на каждом этапе.
- [ ] Повторная установка и обновление без потери ProgramData.
- [ ] Удаление без удаления PKI и базы.
- [ ] Client Setup в исходной пользовательской сессии.
- [ ] Подпись EXE кодовым сертификатом.

См. [[14-Эксплуатация-и-резервирование]].
