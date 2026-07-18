# Systematic Debugging

## General Method

1. Reproduce.
2. Narrow the layer.
3. Form a cheap hypothesis.
4. Inspect the smallest relevant boundary.
5. Fix root cause.
6. Add regression coverage.

## Scenario: Checkout Create Returns Channel Error
**Reproduction:** use an inactive channel.
**First question:** Is the bug in channel lookup or checkout save?
**Narrowing path:**
1. Inspect [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L531-L539).
2. Compare with test [test_checkout_create_with_inactive_channel](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L134-L160).
**Useful probes:**
- breakpoint before `clean_channel`
**Likely root causes:**
- wrong channel slug
- channel deactivation not reflected in query
**Regression test to add:**
- inactive-channel failure with exact error code
**Senior lesson:** validate boundary assumptions before touching checkout internals.

## Scenario: Product Shows Stale Search Data
**Reproduction:** create/update product, then search misses it.
**First question:** Was `search_index_dirty` set and was rebuild run?
**Narrowing path:** inspect [product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L170-L177) and [product/search.py](../../saleor/product/search.py#L52-L75).
**Senior lesson:** separate write-path correctness from async freshness pipeline.

## Scenario: App Installation Fails Silently
**Reproduction:** invalid manifest URL or network error.
**Narrowing path:** mutation validation in [app_install.py](../../saleor/graphql/app/mutations/app_install.py#L63-L76), worker failure mapping in [app/tasks.py](../../saleor/app/tasks.py#L37-L63).
**Senior lesson:** async systems need persisted operator-facing errors.

## Scenario: JWT Works Then Suddenly Stops
**Reproduction:** token valid yesterday, invalid today.
**Narrowing path:** inspect `jwt_token_key` in [account/models.py](../../saleor/account/models.py#L163-L165) and comparison in [auth_backend.py](../../saleor/core/auth_backend.py#L150-L153).
**Senior lesson:** revocation state is part of auth design.

## Scenario: GraphQL Query Suddenly Gets Rejected
**Reproduction:** valid syntax, but request returns validation error on complexity.
**Narrowing path:** inspect [saleor/graphql/views.py](../../saleor/graphql/views.py#L429-L451).
**Senior lesson:** performance controls are part of correctness.

