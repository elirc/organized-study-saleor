# Data Model And Persistence

## Key Entities

- User and address: [saleor/account/models.py](../../saleor/account/models.py#L58-L124), [saleor/account/models.py](../../saleor/account/models.py#L139-L205)
- Product hierarchy: [saleor/product/models.py](../../saleor/product/models.py#L52-L80), [saleor/product/models.py](../../saleor/product/models.py#L122-L166), [saleor/product/models.py](../../saleor/product/models.py#L174-L245)
- Checkout: mutation flow anchored in [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L468-L520)

## Persistence Patterns

- Search vectors and GIN indexes on searchable entities, for example [saleor/product/models.py](../../saleor/product/models.py#L225-L244)
- Explicit transaction wrapper: [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16)
- Row locking for checkout edits: [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216)

## Safely Changing Schema

1. Inspect existing model indexes and constraints.
2. Add migration carefully.
3. If indexing logic changes, mark existing rows dirty through a data migration pattern like [saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py](../../saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py#L10-L26).
4. Add targeted tests.

## Junior Trap

Do not read a Django model field list as "just storage." Those fields often imply permissions, indexing strategy, search behavior, and API shape.

