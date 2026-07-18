# Architecture Critique

## Strong Design Choices

1. Public contract discipline around GraphQL descriptions, permissions, and modular schema composition: [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145), [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65).
2. Concurrency-aware checkout path with deliberate locking order: [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216).
3. Async extension model that keeps slow integration work off request path: [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63), [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147).
4. Search indexing strategy that acknowledges scale: [saleor/product/models.py](../../saleor/product/models.py#L182-L185), [saleor/product/search.py](../../saleor/product/search.py#L52-L75).

## Confirmed Risks

1. Some orchestration-heavy mutations are large and can become change magnets, especially checkout creation: [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L341-L560).
2. Multi-DB read routing introduces freshness complexity that contributors can easily misunderstand: [saleor/settings.py](../../saleor/settings.py#L123-L153).

## Hypotheses / Investigate

1. The gift card data migration task is simpler than the stricter locking/batching guidance in repository instructions. Evidence: [saleor/giftcard/migrations/tasks/saleor3_22.py](../../saleor/giftcard/migrations/tasks/saleor3_22.py#L8-L10). Hypothesis: this may be acceptable due to low complexity, but it should not become a copied pattern without review.
2. Some deprecated/legacy code paths may still influence mutation complexity and review burden. Evidence: deprecation language in product and checkout files.

## If I Owned The Repo For 3 Months

1. Break down the largest mutations into smaller orchestration helpers with explicit invariants.
2. Add a short contributor-facing "replica read hazards" guide near DB router usage.
3. Standardize migration-task examples so the safest pattern is easiest to copy.

## Migration/Test Strategy For Improvements

- For mutation decomposition: preserve behavior with focused mutation tests and trace-based regression tests.
- For DB consistency guides: add docs first, then targeted tests where stale-read hazards are known.
- For migration-task standardization: update a reference task and link it from contributing docs.

