---
aliases: [PKI, Certificate Authority]
tags: [pki, certificates, ca]
---
# Инфраструктура PKI

PKI обеспечивает выпуск и проверку сертификатов. Архитектура предусматривает Root CA и Issuing CA. Последний выпускает конечные сертификаты сервера TLS и клиентов clientAuth.

~~~mermaid
flowchart TD
  ROOT[Root CA] --> ISS[Issuing CA]
  ISS --> TLS[Server TLS certificate]
  ISS --> CLIENT[Client clientAuth certificate]
~~~

Ключи CA требуют отдельной защиты и резервирования. Root fingerprint сверяется по независимому каналу. CRL/OCSP в текущем срезе не завершены.

Связано: [[Root CA и Issuing CA]], [[Регистрация клиента]], [[Жизненный цикл сертификата]], [[TLS и mTLS]].
