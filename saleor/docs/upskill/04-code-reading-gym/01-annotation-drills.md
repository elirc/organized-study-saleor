# Annotation Drills

For each excerpt, annotate:

- inputs
- outputs
- dependencies
- invariants
- side effects
- failure modes

## Drill 1

Excerpt: [saleor/graphql/views.py](../../saleor/graphql/views.py#L172-L219)

Prompt: mark where malformed input becomes a user-visible error response.

## Drill 2

Excerpt: [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L139-L150)

Prompt: which fields are transformed, and which validations are delegated elsewhere?

## Drill 3

Excerpt: [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L170-L189)

Prompt: list persisted effects and post-persist side effects separately.

## Drill 4

Excerpt: [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L353-L367)

Prompt: what is the exact permission boundary for private metadata?

## Drill 5

Excerpt: [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216)

Prompt: identify the concurrency invariant and the deadlock prevention rule.

## Drill 6

Excerpt: [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L133-L170)

Prompt: list every reason a token can be rejected after it has already been decoded.

## Drill 7

Excerpt: [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)

Prompt: separate transient external failures from permanent validation failures.

## Drill 8

Excerpt: [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L147)

Prompt: why is request context cached per app?

## Drill 9

Excerpt: [saleor/product/search.py](../../saleor/product/search.py#L52-L75)

Prompt: what data must be prefetched to avoid a query explosion?

## Drill 10

Excerpt: [conftest.py](../../conftest.py#L13-L50)

Prompt: how does the root test harness reduce per-file boilerplate?

## Self-Grading Rubric

- Weak: names functions only.
- Solid: identifies inputs, outputs, and one invariant.
- Strong: also identifies blast radius, missing test angle, and one alternative design.

