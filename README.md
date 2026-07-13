# AI-Астростилист — Backend

  

Backend-сервис на Go, связывающий Telegram-бота с AI-движком и каталогом товаров: пользователь вводит дату рождения → сервис строит астрологический профиль → Rule Engine подбирает подходящие товары → YandexGPT генерирует персональный текст-рекомендацию.

  

## Возможности

  

- **Астропрофиль** — расчёт натальных данных пользователя через внешний Astro API с учётом согласия на обработку персональных данных (consent).

- **AI-рекомендации** — генерация персонализированного текста (сценарии `personal_style`, `perfect_gift`) через AlisaAI/YandexGPT в синхронном (с таймаутом) или асинхронном (NATS JetStream + polling) режиме.

- **Rule Engine** — маппинг астрологических параметров на теги товаров, CRUD правил через admin API.

- **Каталог товаров** — импорт и синхронизация с RetailCRM.

- **Admin panel API** — JWT-аутентификация суперадмина, управление товарами, правилами, логами, просмотр Dead Letter Queue.

- **Client API** — защищённые статическим ключом (`BOT_API_KEY`) эндпоинты для Telegram-бота.

- **Права на забвение** — удаление всех персональных данных пользователя по запросу (users, consents, результаты генерации, feedback).

- **Наблюдаемость** — структурированные логи (zap), метрики Prometheus, трейсинг OpenTelemetry/Jaeger.

  

## Архитектура

  

```

┌────────────────┐ ┌──────────────┐ ┌──────────────────┐

│ Telegram Bot │──▶│ HTTP API │◀──│ Admin (Web UI) │

│ (заказчик) │ │ (chi) │ │ │

└────────────────┘ └──────┬───────┘ └──────────────────┘

│

┌──────────────┼──────────────────┐

▼ ▼ ▼

┌────────────┐ ┌─────────────┐ ┌──────────────┐

│ Rule Engine │ │ NATS JetStream│ │ PostgreSQL │

│ (маппинг) │ │ (async jobs) │ │ + Memcached │

└─────┬──────┘ └──────┬───────┘ └──────────────┘

│ │

▼ ▼

┌──────────────┐ ┌──────────────┐

│ Astro API │ │ AlisaAI / │

│ (натальные │ │ YandexGPT │

│ данные) │ │ (генерация) │

└──────────────┘ └──────────────┘

```

  

Подробные диаграммы — в [docs/architecture-diagrams.md](docs/architecture-diagrams.md) и [docs/sequnce_diagram.md](docs/sequnce_diagram.md), OpenAPI-спецификация — в [docs/openapi.yaml](docs/openapi.yaml).

  

## Стек

  

| Слой | Технологии |

|---|---|

| Язык | Go 1.25 |

| HTTP | [chi](https://github.com/go-chi/chi) |

| БД | PostgreSQL ([pgx](https://github.com/jackc/pgx)), миграции — [goose](https://github.com/pressly/goose) |

| Очереди | NATS JetStream |

| Кэш | Memcached |

| AI | YandexGPT (AlisaAI) |

| Auth | JWT ([golang-jwt](https://github.com/golang-jwt/jwt)) |

| Наблюдаемость | zap, Prometheus, OpenTelemetry + Jaeger |

| Тесты | testify, gomock, testcontainers-go |

| Инфраструктура | Docker / docker-compose, Caddy (reverse proxy + TLS) |

| CI | GitHub Actions (lint → test → build) |

  

## Структура проекта

  

```

cmd/ точки входа: сервер (main.go), CLI-бутстрап суперадмина (superadmin/)

internal/

handlers/ HTTP-хендлеры и middleware

usecases/ бизнес-логика (сценарии использования)

repositories/ доступ к данным (Postgres)

astro/ клиент внешнего Astro API

alisa/ клиент AlisaAI/YandexGPT, промпты

ruleengine/ маппинг астро-параметров → теги товаров

products/ каталог товаров

admin/, adminlogs/ admin-функциональность

user/ модель пользователя, согласия

infrastructure/ подключение к Postgres/NATS/Memcached, конфигурация

middleware/ auth, логирование, recovery и т.д.

crypto/ шифрование персональных данных

resilience/ circuit breaker / retry

metrics/ метрики Prometheus

migrations/ SQL-миграции (goose)

docs/ PRD, диаграммы, OpenAPI, ADR

```

  

## Быстрый старт

  

Требуется Docker и Go 1.25+.

  

```bash

cp .env.template .env

make generate-key # сгенерировать ENCRYPTION_KEY

make dev-up # поднять Postgres/NATS/Memcached/Jaeger + приложение с hot-reload (air)

make migrate-up # применить миграции

make init-superadmin # создать первого суперадмина

```

  

Приложение будет доступно на `http://localhost:8080`.

  

Полезные команды (см. `make help` для полного списка):

  

```bash

make test # unit-тесты

make test-race # unit-тесты с race detector

make test-integration # интеграционные тесты (нужен Docker, testcontainers)

make cover # тесты + отчёт по покрытию

make lint # golangci-lint

make dev-down # остановить локальное окружение

```

  

## Пример: получение AI-рекомендации

  

```bash

curl -X POST http://localhost:8080/api/v1/astro/recommend \

-H 'Content-Type: application/json' \

-H 'Authorization: Bearer <bot_api_key>' \

-d '{"user_id":"<uuid>","scenario":"personal_style","mode":"sync"}'

```

  

- `mode: async` (по умолчанию) — сервер сразу отвечает `202 Accepted` с `request_id`, результат нужно опросить отдельно.

- `mode: sync` — сервер ждёт ответ от нейросети и возвращает `200 OK`; при таймауте 5с — `504 Gateway Timeout`.

  

## Аутентификация

  

Два независимых контура:

  

**Admin (JWT)** — суперадмин создаётся один раз через CLI и логинится через `/api/v1/auth/login`, получая `access_token` для защищённых `/api/v1/admin/*` маршрутов.

  

```bash

make init-superadmin # или: go run ./cmd/superadmin

  

curl -X POST http://localhost:8080/api/v1/auth/login \

-H 'Content-Type: application/json' \

-d '{"email":"admin@example.com","password":"<password>"}'

# → { "data": { "access_token": "...", "token_type": "Bearer", "expires_in": 86400 } }

  

curl http://localhost:8080/api/v1/admin/rules/ -H "Authorization: Bearer <access_token>"

```

  

**Client API (статический ключ)** — эндпоинты для Telegram-бота (`/api/v1/astro/profile`, `/api/v1/astro/recommend`, `/api/v1/feedback`) защищены заголовком `Authorization: Bearer <BOT_API_KEY>`; без него или с неверным ключом сервер возвращает `401 Unauthorized`.

  

## Обработка персональных данных

  

Обработка данных пользователя учитывает явное согласие (`consent_given`):

  

- `consent_given = true` → данные сохраняются в PostgreSQL.

- `consent_given = false` → данные сохраняются только во временном кэше (Memcached), без персистентного хранения.

  

`DELETE /api/v1/user/{user_id}` реализует «право на забвение» — удаляет запись пользователя из `users`, `user_consents`, `generation_results` и `feedback`.

  

## CI

  

GitHub Actions прогоняет `golangci-lint` → тесты → сборку на каждый PR в `main`/`dev` (см. [.github/workflows/ci.yml](.github/workflows/ci.yml)).