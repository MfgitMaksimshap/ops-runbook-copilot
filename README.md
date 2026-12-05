# OpsRunbook & Incident Copilot

Production-ready асинхронный AI-ассистент для дежурных инженеров (SRE / SysAdmin / SecOps). Помогает расследовать инциденты, опираясь на базу знаний runbook'ов (`pgvector` RAG), безопасные read-only диагностические инструменты (MCP / Tool Calling) и строгую защиту от prompt-injection.

## Ключевые инженерные решения

- **Async FastAPI + SQLAlchemy 2.0 + Alembic:** полностью асинхронный стек на Python 3.12+.
- **Semantic RAG (`pgvector`):** чанкинг регламентов, эмбеддинги через LiteLLM и HNSW-индекс (`vector_cosine_ops`) с фильтрацией по сервису и строгим цитированием `[runbook_id:chunk_id]`.
- **Безопасный Tool Calling (MCP):** белый список read-only инструментов (`check_service_status`, `read_service_logs`) с валидацией аргументов против path traversal и shell-инъекций.
- **Anti-Injection & AuditLog:** санитизация сырых логов, изоляция в `<untrusted_data>` и логирование попыток инъекций, вызовов инструментов и фоллбэков в `audit_logs`.
- **Resilience & Concurrency:**
  - `Idempotency-Key` для `POST /api/v1/runbooks` через Redis (`SET NX` lock + кэш ответа, защита от гонок `409 Conflict`).
  - Rate-limiting на API-ключ через Redis (`429 Too Many Requests` + `Retry-After`).
  - Ретраи (`tenacity`) и автоматический фоллбэк на резервную LLM-модель при таймаутах.
  - Стриминг ответов через **SSE (Server-Sent Events)**.

## Архитектура

```mermaid
flowchart LR
    User[On-Call Engineer] -->|HTTP / SSE + X-API-Key| API[FastAPI App]
    API -->|Rate Limit & Idempotency| Redis[(Redis 7)]
    API -->|Sanitize Logs| Sec[Anti-Injection & Audit]
    API -->|Vector Search| PG[(PostgreSQL 16 + pgvector)]
    API -->|Tool Calling| MCP[Read-Only MCP Executor]
    API -->|Retries + Fallback| LLM[LiteLLM / OpenAI API]
```

## Быстрый старт (Docker Compose)

1. Скопируйте `.env.example` в `.env` и укажите ваш `OPENAI_API_KEY`:
   ```bash
   cp .env.example .env
   ```

2. Поднимите стек (PostgreSQL + `pgvector`, Redis, FastAPI):
   ```bash
   make up
   ```

3. Примените миграции БД:
   ```bash
   docker compose exec app alembic upgrade head
   ```

4. Проверьте готовность сервиса:
   ```bash
   curl http://localhost:8000/api/v1/readyz
   ```

## Локальный запуск тестов и линтера

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

make lint
make test
```

## Примеры запросов

### 1. Загрузка Runbook'а (с идемпотентностью)
```bash
curl -X POST http://localhost:8000/api/v1/runbooks \
  -H "X-API-Key: dev-secret-key-change-in-prod" \
  -H "Idempotency-Key: runbook-nginx-502-v1" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Nginx 502 Bad Gateway",
    "service_name": "nginx-ingress",
    "severity": "sev1",
    "content": "Check upstream pods for OOMKilled. Verify keepalive_timeout."
  }'
```

### 2. Создание сессии расследования инцидента
```bash
curl -X POST http://localhost:8000/api/v1/incidents \
  -H "X-API-Key: dev-secret-key-change-in-prod" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "502 spike on prod ingress",
    "service_name": "nginx-ingress"
  }'
```

### 3. Диалог с копайлотом (SSE-стриминг)
```bash
curl -N -X POST http://localhost:8000/api/v1/incidents/<SESSION_ID>/chat \
  -H "X-API-Key: dev-secret-key-change-in-prod" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Nginx returns 502 on /api/v1/orders. Check service status and suggest steps.",
    "stream": true
  }'
```
