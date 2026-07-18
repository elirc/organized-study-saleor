# File Reading Order

Use this as a path, not a mandate. The goal is to build context in layers.

## Junior Path

| File | Why it matters | Look for | Ignore for now |
| --- | --- | --- | --- |
| [README.md](../../README.md) | Product identity | Headless/API-first posture | Marketing links |
| [CONTRIBUTING.md](../../CONTRIBUTING.md#L21-L186) | Real local workflow | `uv`, `poe`, pytest conventions | Release guidance |
| [pyproject.toml](../../pyproject.toml#L1-L161) | Tooling source of truth | dependencies, `poe` tasks | long Ruff list details |
| [saleor/settings.py](../../saleor/settings.py#L86-L153) | Django settings mental model | DBs, debug, allowed hosts | most email/storage knobs |
| [saleor/urls.py](../../saleor/urls.py#L17-L53) | top-level routes | `/graphql/`, plugins, thumbnails | debug-only static serving |
| [saleor/graphql/views.py](../../saleor/graphql/views.py#L85-L170) | request lifecycle | GET vs POST, playground, body parsing | tracing details at first |
| [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145) | schema composition | module-per-domain pattern | directives initially |
| [saleor/graphql/core/mutations.py](../../saleor/graphql/core/mutations.py#L142-L223) | mutation base class | permission wiring, error shape | generics overloads |
| [conftest.py](../../conftest.py#L13-L50) | pytest setup | global fixtures, multi-DB test config | custom teardown fallback |
| [saleor/celeryconf.py](../../saleor/celeryconf.py#L32-L70) | async runtime | task autodiscovery | plugin discovery details |

## Mid-Level Path

Continue with:

1. [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L125-L170)
2. [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65)
3. [saleor/account/models.py](../../saleor/account/models.py#L139-L205)
4. [saleor/product/models.py](../../saleor/product/models.py#L174-L245)
5. [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L123-L201)
6. [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560)
7. [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L179-L280)
8. [saleor/checkout/actions.py](../../saleor/checkout/actions.py#L41-L74)
9. [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)
10. [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147)

## Senior Path

Then inspect:

1. [saleor/product/search.py](../../saleor/product/search.py#L32-L75)
2. [saleor/product/tasks.py](../../saleor/product/tasks.py#L55-L119)
3. [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16)
4. [saleor/graphql/product/dataloaders/products.py](../../saleor/graphql/product/dataloaders/products.py#L99-L138)
5. [saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py](../../saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py#L10-L26)
6. [saleor/giftcard/migrations/tasks/saleor3_22.py](../../saleor/giftcard/migrations/tasks/saleor3_22.py#L8-L10)
7. [.github/workflows/tests-and-linters.yml](../../.github/workflows/tests-and-linters.yml#L1-L109)
8. [.github/workflows/e2e.yml](../../.github/workflows/e2e.yml#L1-L72)

## What Not To Get Distracted By Yet

- Very old migrations unless you are doing schema work.
- Deprecated GraphQL tests unless you are investigating compatibility behavior.
- Payment gateway vendor-specific details unless your task touches that integration.

