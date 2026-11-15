# C4 Level 2: Container Diagram для Shop Service

Диаграмма показывает внутреннюю структуру Shop Service как
микросервиса и его взаимодействие с Identity Service (JWKS)
и фронтендом.

```mermaid
flowchart TB
    frontend["Frontend<br/>(карточки товаров)"]
    identity["Identity Service<br/>(OIDC, JWT, JWKS)"]

    subgraph shop["Shop Service"]
        direction TB
        django["Shop API (Django App)<br/>store: models, views, services<br/>Payment Domain — файл services.py"]
        mysql[("MySQL Database<br/>Products, Categories,<br/>Payments, Wallets")]
    end

    frontend -- "HTTP: каталог, оплата, баланс" --> django
    django -. "HTTP: GET /.well-known/jwks.json<br/>(кэш публичных ключей)" .-> identity
    django -- "Чтение/Запись (SQL)" --> mysql
```

## Пояснения

- **Shop Service** — независимый микросервис (отдельный процесс,
  своя БД MySQL). Развёрнут в монорепозитории вместе с Identity Service.
- **Payment Domain** реализован как файл `services.py` внутри
  Django-приложения `store`, а не как отдельное Django-приложение.
  Это модульный монолит внутри микросервиса.
- **Фронтенд** обращается только к Shop Service. Identity Service
  недоступен для фронтенда напрямую — это архитектурное решение
  (Shop Service выступает как BFF / API Gateway для клиента).
- **Пунктирная стрелка** к Identity Service — асинхронный/редкий
  запрос: Shop Service забирает JWKS только при промахе кэша.
- Shop Service **не проверяет пароль пользователя** — он доверяет
  подписи JWT, выданной Identity Service.