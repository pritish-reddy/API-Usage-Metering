# API Usage Metering

A real-time API usage-metering backend built with **FastAPI**, **PostgreSQL**, and **Redis**. Designed to authenticate API keys, prevent duplicate charges on network retries, and eliminate concurrent overdrafts using double-entry accounting.

## Tech Stack & Environment

- **Runtime & Package Manager:** Python `3.14` managed with [`uv`](https://docs.astral.sh/uv/) (`src/` layout)
- **Web & Validation:** FastAPI `0.165+`, Pydantic v2, `pydantic-settings`, `structlog`
- **Data & Caching:** SQLAlchemy `2.0` (async), `asyncpg`, Alembic, `redis.asyncio`
- **Quality & Testing:** `Ruff` (lint + format), `ty` (type checker), `pytest` + `pytest-asyncio` + `httpx`
- **Local Infrastructure:** Docker Compose (PostgreSQL 17 + Redis 8)