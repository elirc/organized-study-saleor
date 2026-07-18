# Observability And Operations

## What Exists In Repo

- request/GraphQL tracing and metrics in [saleor/graphql/views.py](../../saleor/graphql/views.py#L221-L283)
- traced transactions in [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16)
- webhook observability package under `saleor/webhook/observability/`
- Sentry and telemetry config in [saleor/settings.py](../../saleor/settings.py#L839-L889)

## How Would I Know This Broke?

- GraphQL request path: elevated 4xx/5xx, slow spans, failing GraphQL tests
- checkout creation: failing mutation tests, missing checkout-created webhooks
- app installation: job rows stuck failed or pending
- search indexing: dirty flags accumulate, search tests regress

