# Quickstart (Docker)

Эта страница описывает локальный запуск через `docker-compose.yml` из корня репозитория.

## Требования

- Docker + Docker Compose

## Доп. документация внутри кода

- Backend: `backend/README.md`
- ETL: `etl/README.md` (важно для DNS/Playwright и первого запуска профиля)

## 1) Подготовить `.env`

Скопируйте пример:

```bash
cp .env.example .env
```

Минимально поменяйте:

- `JWT_SECRET` — секрет для подписи JWT
- `ETL_API_KEY` — секретный ключ для internal ingest (ETL → Backend)

## 2) Поднять PostgreSQL + Backend

```bash
docker compose up --build -d db backend
```

Проверка:

- Swagger UI: `http://localhost:8000/docs`

## 3) ETL (ручной прогон)

В текущем репозитории ETL может быть прототипным/ручным. Если используется Compose‑профиль `manual`, запуск выглядит так:

```bash
docker compose --profile manual run --rm etl
```

Параметр `DEMO_ITEMS` (если используется) задаётся в `.env`:

```bash
DEMO_ITEMS=<product_id>|dns_html|https://www.dns-shop.ru/...;<product_id>|ozon_html|https://www.ozon.ru/...
```

## 4) CORS для фронтенда

Backend читает `CORS_ORIGINS` (через запятую), например:

```bash
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

