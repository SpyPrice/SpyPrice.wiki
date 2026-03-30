# API (контракт)

Базовые принципы:

- Префикс: `/api/v1`
- Формат: JSON
- Auth: `Authorization: Bearer <access_token>` (JWT)

Важно: в репозитории есть как “контрактная” документация, так и частично реализованный код. Если контракт расходится с кодом — в качестве факта ориентируйтесь на Swagger `/docs` запущенного backend.

## Auth

### POST `/api/v1/auth/register`

Request:

```json
{ "email": "user@example.com", "password": "plain_password" }
```

Response:

```json
{ "user_id": "uuid", "email": "user@example.com" }
```

### POST `/api/v1/auth/login`

Request:

```json
{ "email": "user@example.com", "password": "plain_password" }
```

Response:

```json
{
  "access_token": "jwt_token",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### GET `/api/v1/auth/me`

Response:

```json
{ "user_id": "uuid", "email": "user@example.com", "registered_at": "2026-03-20T10:10:10Z" }
```

## Sources

### GET `/api/v1/sources`

Response:

```json
{
  "items": [
    { "id": "uuid", "name": "Ozon", "base_url": "https://...", "parser_type": "ozon_html" }
  ]
}
```

## Products

### GET `/api/v1/products`

Query:

- `limit` (default 20)
- `offset` (default 0)
- `tags` (повторяемый параметр, опционально)
- `source_id` (UUID, опционально)

Response:

```json
{
  "items": [
    {
      "id": "uuid",
      "url": "https://...",
      "name": "Название товара",
      "source": { "id": "uuid", "name": "Ozon" },
      "tags": ["..."]
    }
  ],
  "total": 123
}
```

### POST `/api/v1/products`

Request:

```json
{
  "url": "https://...",
  "name": "Опционально (если пусто — можно заполнять из ETL/страницы позже).",
  "source_id": "uuid",
  "tags": ["..."]
}
```

Response:

```json
{ "id": "uuid", "url": "https://...", "name": "..." }
```

### PATCH `/api/v1/products/{product_id}`

Request (все поля опциональны):

```json
{ "name": "Новое имя", "tags": ["тег1", "тег2"] }
```

### DELETE `/api/v1/products/{product_id}`

Response:

```json
{ "ok": true }
```

## Price history & metrics

### GET `/api/v1/products/{product_id}/history`

Query:

- `from` (ISO-8601, опционально)
- `to` (ISO-8601, опционально)
- `limit` (default 200)
- `offset` (default 0)

Response:

```json
{
  "items": [
    {
      "id": "uuid",
      "price": "1999.99",
      "currency": "RUB",
      "fetched_at": "2026-03-20T10:10:10Z",
      "status": "success",
      "error_message": null,
      "availability": "unknown"
    }
  ]
}
```

### GET `/api/v1/products/{product_id}/metrics`

Query:

- `from` / `to` (ISO-8601) **или**
- `preset`: `7d` | `30d`

Response:

```json
{
  "currency": "RUB",
  "min": "1800.00",
  "max": "2400.00",
  "avg": "2050.50",
  "delta": "200.00",
  "delta_percent": "11.11",
  "period": { "from": "2026-03-01T00:00:00Z", "to": "2026-03-20T23:59:59Z" }
}
```

## Internal ingest (ETL → Backend)

### POST `/api/v1/price-snapshots/internal`

Security:

- `X-ETL-API-Key: <secret>`

Request:

```json
{
  "product_id": "uuid",
  "price": "1999.99",
  "currency": "RUB",
  "fetched_at": "2026-03-20T10:10:10Z",
  "status": "success",
  "error_message": null,
  "availability": "in_stock",
  "raw_data": { "provider": "...", "html_snippet": "..." }
}
```

Response:

```json
{ "ok": true }
```

