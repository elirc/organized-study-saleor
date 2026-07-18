# Framework Mental Models

## Django Mental Model

Django is doing four big jobs here:

1. Bootstrapping configuration in [saleor/settings.py](../../saleor/settings.py#L86-L153)
2. Routing HTTP in [saleor/urls.py](../../saleor/urls.py#L17-L53)
3. Mapping Python classes to database tables in files like [saleor/product/models.py](../../saleor/product/models.py#L174-L245)
4. Managing transactions and ORM queries

Beginner note: Django models are not just passive records. They carry query APIs, metadata, constraints, and framework conventions.

## GraphQL / Graphene Mental Model

Real code:

- Schema composition: [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145)
- Permission-aware fields: [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65)
- Mutation framework: [saleor/graphql/core/mutations.py](../../saleor/graphql/core/mutations.py#L142-L223)

Useful mental model:

- `schema.py` exposes public contracts.
- `types.py` shapes public response objects.
- `mutations/` defines write actions.
- `dataloaders.py` solves batching/N+1 issues.

## Celery Mental Model

Real code:

- Worker setup: [saleor/celeryconf.py](../../saleor/celeryconf.py#L32-L70)
- App install async work: [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)
- Product background work: [saleor/product/tasks.py](../../saleor/product/tasks.py#L105-L123)

Think of Celery as "slow or external work moved off the request thread." That improves latency and resilience, but introduces retries, idempotency questions, and observability needs.

## Beginner Pitfalls

- Treating Django ORM objects as if they were plain in-memory objects only.
- Forgetting that GraphQL field descriptions and permissions are part of a public contract.
- Assuming queued work happens immediately or exactly once.

