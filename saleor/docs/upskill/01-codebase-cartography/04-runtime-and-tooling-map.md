# Runtime And Tooling Map

## Main Tooling

| Tool | Evidence | Purpose |
| --- | --- | --- |
| `uv` | [pyproject.toml](../../pyproject.toml#L99-L112), [CONTRIBUTING.md](../../CONTRIBUTING.md#L76-L90) | dependency and environment management |
| `poe` | [pyproject.toml](../../pyproject.toml#L113-L161) | task runner for start, worker, scheduler, migrate, test |
| `pytest` | [pyproject.toml](../../pyproject.toml#L68-L96), [CONTRIBUTING.md](../../CONTRIBUTING.md#L153-L229) | tests |
| `ruff` and pre-commit | [pyproject.toml](../../pyproject.toml#L163-L261), [CONTRIBUTING.md](../../CONTRIBUTING.md#L230-L275) | lint and formatting |
| GitHub Actions | [.github/workflows/tests-and-linters.yml](../../.github/workflows/tests-and-linters.yml#L1-L109), [.github/workflows/e2e.yml](../../.github/workflows/e2e.yml#L1-L72) | CI |

## Runtime Surfaces

- Django HTTP app: [saleor/urls.py](../../saleor/urls.py#L17-L53)
- GraphQL execution: [saleor/graphql/views.py](../../saleor/graphql/views.py#L221-L473)
- Celery worker: [saleor/celeryconf.py](../../saleor/celeryconf.py#L32-L70)
- PostgreSQL primary and replica routing: [saleor/settings.py](../../saleor/settings.py#L123-L153)
- Cache: [saleor/settings.py](../../saleor/settings.py#L948-L949)

## Environment Variables At A High Level

- DB and cache: `DATABASE_URL`, `DATABASE_URL_REPLICA`, `CACHE_URL`
- Security/runtime: `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`
- GraphQL controls: `GRAPHQL_BATCH_MAX_COUNT`, `GRAPHQL_QUERY_MAX_COMPLEXITY`
- Celery: `CELERY_BROKER_URL`, queue-related variables
- Observability: `SENTRY_DSN`, telemetry thresholds

See [saleor/settings.py](../../saleor/settings.py#L86-L153) and [saleor/settings.py](../../saleor/settings.py#L624-L649).

## Beginner-Friendly Django Note

Django settings are plain Python executed at import time. That means order matters, environment variables matter, and reading settings is often the fastest way to understand how the app boots.

