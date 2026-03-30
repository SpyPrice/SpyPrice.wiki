# Структура проекта (рекомендуемое дерево)

Ниже — читаемое дерево директорий проекта и краткое пояснение “что где лежит”.

```text
SpyPrice/
├── README.md
├── ТЗ.md
├── .env.example
├── .gitignore
├── docker-compose.yml
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── README.md
│   ├── main.py                 # (сейчас заглушка/черновик)
│   ├── models.py               # SQLAlchemy модели (users, sources, tracking_items, tags, snapshots)
│   └── app/
│       └── schemas.py          # Pydantic DTO (User/Item/Tag/PriceSnapshot/Source)
│
└── etl/
    ├── Dockerfile
    ├── requirements.txt
    ├── README.md
    ├── main.py                 # runner (заготовка)
    ├── dns_page.html           # пример страницы для отладки парсинга
    └── app/
        └── parsers/
            └── dns.py          # Playwright+BS4 прототип парсинга DNS 
```

## Пояснения и замечания

- `docker-compose.yml` поднимает базовые сервисы и задаёт переменные окружения через `.env`.
- Backend сейчас содержит и “каркас”, и “черновые” части (например, `backend/main.py`). Фактическую доступность эндпоинтов лучше проверять по Swagger `/docs` после запуска.
- ETL — прототип: для DNS парсинг может требовать первого запуска с UI браузера для прогрева профиля/cookie (см. `etl/README.md`).
- Документацию планируется держать в **GitHub Wiki**, а `docs_adaptive_for_wiki/` — это удобная стартовая “заготовка” страниц.
