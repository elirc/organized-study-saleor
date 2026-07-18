# System Map

## Repo Shape

This is a single Python backend application with many Django apps, not a polyrepo and not a frontend monorepo. The main package is `saleor/`. Runtime configuration lives in [saleor/settings.py](../../saleor/settings.py#L86-L153). Public HTTP routing lives in [saleor/urls.py](../../saleor/urls.py#L17-L53).

```text
saleor/
  graphql/        GraphQL schema, types, resolvers, mutations, dataloaders
  account/        users, addresses, auth-adjacent domain models
  product/        catalog models, search indexing, media, tasks
  checkout/       cart lifecycle, lines, pricing invalidation, events
  order/          completed commerce records
  payment/        payment flows, gateways, transaction logic
  webhook/        delivery creation, transport, payloads, observability
  core/           shared infrastructure: auth, tracing, tasks, utils
  */tests/        pytest tests and fixtures near each app
```

## Ownership Map

| Area | Primary location | What it owns | Public or private |
| --- | --- | --- | --- |
| HTTP entrypoints | [saleor/urls.py](../../saleor/urls.py#L17-L53) | URL routing | Public |
| GraphQL schema | [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145) | Query and mutation composition | Public |
| GraphQL request lifecycle | [saleor/graphql/views.py](../../saleor/graphql/views.py#L85-L170) | parse, validate, execute, instrument | Public boundary + internal orchestration |
| Domain models | e.g. [saleor/product/models.py](../../saleor/product/models.py#L174-L245), [saleor/account/models.py](../../saleor/account/models.py#L139-L205) | business data and DB schema | Internal with public effects |
| Async runtime | [saleor/celeryconf.py](../../saleor/celeryconf.py#L32-L70) | task discovery and worker setup | Internal |
| Webhook transport | [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147) | event delivery fanout | Public integration contract |
| Test harness | [conftest.py](../../conftest.py#L13-L50) | fixtures, DB config, pytest hooks | Internal |

## Architectural Boundaries

- Client/API boundary: GraphQL over `/graphql/` in [saleor/urls.py](../../saleor/urls.py#L17-L23).
- Auth boundary: JWT decoding and user resolution in [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L125-L170).
- Persistence boundary: Django ORM models and query helpers.
- Async boundary: Celery tasks and webhook delivery.
- Extension boundary: plugins, apps, and webhooks.

## Important Observation

This repo does **not** include the main dashboard frontend. The README explicitly points to external dashboard/storefront repos in [README.md](../../README.md#L126-L134). So when these docs refer to "client flow," they usually mean a GraphQL consumer such as a dashboard or storefront calling this backend.

## Verification Notes

- Inspected: `README.md`, `CONTRIBUTING.md`, `pyproject.toml`, `saleor/settings.py`, `saleor/urls.py`, `saleor/graphql/api.py`, `saleor/graphql/views.py`, `saleor/celeryconf.py`.
- Uncertainty: deployment topology beyond repo config is only partially visible here.

