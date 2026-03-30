# Database (контракт)

СУБД: PostgreSQL.

Цель: единое понимание модели домена между [[Database]] ↔ [[API]] ↔ [[ETL-Parsers]].

## Сущности

![ERD-схема](images/Actual-data-diagram.png)

### `User`

- `id` (UUID, PK)
- `email` (unique, not null)
- `hashed_password` (not null)
- `registered_at` (timestamptz, not null)
- `is_deleted` (boolean, default false)

### `Source`

- `id` (UUID, PK)
- `name` (not null)
- `base_url` (not null)
- `parser_type` (not null) — ключ адаптера (например `ozon_html`)
- `created_at` (timestamptz, not null)

### `Product`

- `id` (UUID, PK)
- `user_id` (FK → `User.id`, not null)
- `source_id` (FK → `Source.id`, not null)
- `url` (not null)
- `name` (not null)
- `tags` (jsonb массив строк **или** `varchar[]`)
- `created_at`, `updated_at` (timestamptz)
- `is_deleted` (boolean, default false)

### `PriceSnapshot`

Срез цены “в момент времени”.

- `id` (UUID, PK)
- `product_id` (FK → `Product.id`, not null)
- `price` (DECIMAL(12,2), not null)
- `currency` (char(3), not null, например `RUB`)
- `fetched_at` (timestamptz, not null)
- `status` (`success|error`, not null)
- `error_message` (text, null)
- `availability` (`in_stock|out_of_stock|unknown`, default `unknown`)
- `raw_data` (jsonb, null)

## Связи

- `User (1)` → `Product (many)`
- `Source (1)` → `Product (many)`
- `Product (1)` → `PriceSnapshot (many)`

## Индексы (MVP)

- `PriceSnapshot`: индекс `(product_id, fetched_at desc)`
- `Product`: индекс `(user_id, created_at desc)`

## Идемпотентность ETL

Рекомендуемая защита от дублей при ретраях ETL:

- уникальность по `(product_id, fetched_at)` **или**
- серверная дедупликация по близким временным меткам + одинаковой цене
