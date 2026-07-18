# Fast Track

This is the weekend path: enough to run the repo thoughtfully, trace one important request path, and make your first safe reading-oriented contribution.

## What You’ll Get

- A concrete map of the GraphQL entrypoint.
- One product mutation flow and one checkout flow.
- A first pass at Python, Django, and pytest vocabulary in context.

## Install, Run, Test

These commands come from [CONTRIBUTING.md](../../CONTRIBUTING.md#L21-L76) and [pyproject.toml](../../pyproject.toml#L113-L161). In this shell, `uv` was not installed, so they are **inferred from repo config**, not fully executed here.

```bash
cd .devcontainer
docker compose up db dashboard cache mailpit
cd ..
uv sync
cp .env.example .env
uv run poe migrate
uv run poe start
uv run poe worker
uv run poe scheduler
```

Run one targeted test:

```bash
uv run pytest --reuse-db saleor/graphql/checkout/tests/mutations/test_checkout_create.py -n0
```

## Two End-to-End Flows To Trace

1. GraphQL request lifecycle:
   [saleor/urls.py](../../saleor/urls.py#L17-L23) -> [saleor/graphql/views.py](../../saleor/graphql/views.py#L142-L170) -> [saleor/graphql/views.py](../../saleor/graphql/views.py#L339-L473) -> [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145)
2. Checkout creation:
   [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560) -> [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L179-L280) -> [saleor/checkout/actions.py](../../saleor/checkout/actions.py#L41-L74)

## First 10 Files To Open

1. [README.md](../../README.md) - product identity and repo boundaries.
2. [CONTRIBUTING.md](../../CONTRIBUTING.md#L21-L76) - local setup and testing expectations.
3. [pyproject.toml](../../pyproject.toml#L1-L161) - dependencies and `poe` commands.
4. [saleor/settings.py](../../saleor/settings.py#L86-L153) - runtime defaults and DB setup.
5. [saleor/urls.py](../../saleor/urls.py#L17-L23) - main public endpoint.
6. [saleor/graphql/views.py](../../saleor/graphql/views.py#L85-L170) - request handling.
7. [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145) - schema composition.
8. [saleor/graphql/core/mutations.py](../../saleor/graphql/core/mutations.py#L142-L223) - mutation framework.
9. [conftest.py](../../conftest.py#L13-L50) - global test fixture loading.
10. [saleor/celeryconf.py](../../saleor/celeryconf.py#L32-L70) - worker and task discovery.

## One Small Safe Change To Attempt

Documentation-only contribution: improve one docstring or one field description where the current code is correct but terse. Good candidates live in [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L30-L80) or [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L102-L205).

Why this is safe:

- You learn the GraphQL description style.
- You do not change runtime behavior.
- You can verify with schema generation later.

## One Check To Run

If `uv` is available in your environment:

```bash
uv run pytest --reuse-db saleor/graphql/checkout/tests/mutations/test_checkout_create.py::test_checkout_create_with_zero_quantity -n0
```

That test is anchored in [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L162-L184).

## Teach-Back Exercise

Explain, in your own words:

1. Why does Saleor wrap checkout creation in `traced_atomic_transaction()` in [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L468-L520)?
2. Why does `add_variants_to_checkout` lock checkout rows before editing lines in [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216)?

Strong answer:

- Names transaction and locking as consistency tools.
- Mentions race conditions and deadlocks.
- Connects the explanation to carts being mutated concurrently.

## What This Fast Path Does Not Cover

- Deep Django ORM internals.
- Search indexing jobs and migration tasks.
- Payment and webhook complexity.
- Performance, observability, and security review habits.

