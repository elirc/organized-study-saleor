# Pattern Catalog

## Pattern: Permission-Aware GraphQL Field
**Problem it solves:** keep field visibility aligned with authorization.
**General shape:** a custom field wrapper adds both documentation text and resolver enforcement.
**Real example:** [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65)
**Second example:** [saleor/graphql/app/types.py](../../saleor/graphql/app/types.py#L550-L612)
**Why this implementation works:** the public schema description and runtime enforcement stay near each other.
**Failure modes:**
- forgetting to use `PermissionsField`
- documenting permissions but not enforcing them
**Use it when:**
- a GraphQL field is conditionally visible
**Avoid it when:**
- the whole object or mutation already owns the permission boundary
**Drill:** find another field with permission-aware visibility in `saleor/graphql/account/types.py`.

## Pattern: Permission Decorator On Resolver Or Mutation
**Problem it solves:** reusable authorization checks.
**General shape:** decorator raises `PermissionDenied` before real logic.
**Real example:** [saleor/graphql/decorators.py](../../saleor/graphql/decorators.py#L70-L114)
**Second example:** [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L78-L81)
**Why this implementation works:** small, explicit, reusable.
**Failure modes:** stacking decorators without understanding auth filter semantics.
**Use it when:** the action has a clear permission gate.
**Avoid it when:** authorization depends on per-object ownership and must inspect loaded data.
**Drill:** contrast `staff_member_required` with `one_of_permissions_required`.

## Pattern: Mutation Base Class With Standard Error Shape
**Problem it solves:** consistent GraphQL mutation behavior.
**General shape:** framework class handles descriptions, permissions, and error list fields.
**Real example:** [saleor/graphql/core/mutations.py](../../saleor/graphql/core/mutations.py#L142-L223)
**Second example:** [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L123-L138)
**Why this implementation works:** every mutation gets a predictable contract.
**Failure modes:** bypassing the base flow and forgetting error mapping.
**Use it when:** building new mutations.
**Avoid it when:** writing low-level helper code.
**Drill:** list which responsibilities `ProductCreate` inherits instead of reimplementing.

## Pattern: Cleaned Input Dictionary
**Problem it solves:** normalize public input before persistence.
**General shape:** GraphQL input -> `clean_input` -> transformed dict -> save.
**Real example:** [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L341-L466)
**Second example:** [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L139-L150)
**Why this implementation works:** transformation stays centralized.
**Failure modes:** mutating raw input in too many places.
**Use it when:** public shape differs from storage or domain shape.
**Avoid it when:** the transform is trivial and only obscures flow.
**Drill:** identify one field that is popped and repackaged during checkout creation.

## Pattern: Traced Atomic Transaction
**Problem it solves:** atomic writes plus trace visibility.
**General shape:** wrap `transaction.atomic()` with a tracing context manager.
**Real example:** [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16)
**Second example:** [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L170-L177)
**Why this implementation works:** consistency and observability travel together.
**Failure modes:** doing side effects inside the transaction without considering rollback semantics.
**Use it when:** one logical write spans multiple ORM operations.
**Avoid it when:** work is read-only.
**Drill:** list every write inside checkout creation’s transaction block.

## Pattern: Lock Parent Then Children
**Problem it solves:** deadlock avoidance in concurrent write paths.
**General shape:** acquire checkout lock before checkout line locks.
**Real example:** [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L200-L216)
**Second example:** lock helper guidance in `AGENTS.md`
**Why this implementation works:** consistent lock ordering prevents circular waits.
**Failure modes:** new code locking the same tables in a different order.
**Use it when:** multiple rows/models can be mutated concurrently.
**Avoid it when:** you can use a single atomic update instead.
**Drill:** explain the comment at [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L201-L204).

## Pattern: Dirty Flag For Deferred Reindex
**Problem it solves:** keep write path cheap while allowing async consistency.
**General shape:** mutation marks `search_index_dirty=True`; background job recomputes vectors later.
**Real example:** [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L170-L177)
**Second example:** [saleor/product/search.py](../../saleor/product/search.py#L37-L49)
**Why this implementation works:** faster writes, bulk-friendly indexing.
**Failure modes:** forgetting to mark dirty or never running the updater.
**Use it when:** recomputation is expensive and eventual consistency is acceptable.
**Avoid it when:** freshness must be immediate.
**Drill:** find one other model that uses `search_index_dirty`.

## Pattern: Batch Rebuild With Bulk Update
**Problem it solves:** efficient reindexing of many rows.
**General shape:** fetch in batches, prefetch dependencies, compute vectors, `bulk_update`.
**Real example:** [saleor/product/search.py](../../saleor/product/search.py#L52-L75)
**Second example:** [saleor/product/tasks.py](../../saleor/product/tasks.py#L64-L75)
**Why this implementation works:** controls memory and query count.
**Failure modes:** huge batches causing memory spikes.
**Use it when:** recomputing derived data at scale.
**Avoid it when:** per-row side effects are required.
**Drill:** explain why `PRODUCTS_BATCH_SIZE` exists.

## Pattern: Async Job Row + Worker
**Problem it solves:** move slow external work out of request path while preserving status.
**General shape:** create installation row, enqueue task, update job on success/failure.
**Real example:** [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L44-L86)
**Second example:** [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)
**Why this implementation works:** user gets a durable job object instead of waiting on an HTTP request.
**Failure modes:** task retries that are not idempotent.
**Use it when:** work is slow, external, or failure-prone.
**Avoid it when:** the caller requires immediate synchronous result.
**Drill:** map which exceptions become installation messages.

## Pattern: Event Dispatch Through `call_event`
**Problem it solves:** standardize plugin/webhook event invocation.
**General shape:** domain action resolves webhooks and calls plugin manager method through shared helper.
**Real example:** [saleor/checkout/actions.py](../../saleor/checkout/actions.py#L41-L74)
**Second example:** [saleor/app/actions.py](../../saleor/app/actions.py#L19-L38)
**Why this implementation works:** central helper keeps event dispatch semantics uniform.
**Failure modes:** calling manager methods directly and bypassing expected behavior.
**Use it when:** triggering plugin-managed lifecycle events.
**Avoid it when:** no event contract exists.
**Drill:** find a third `call_event` usage.

## Pattern: Shared Dataloader Cache Per Request
**Problem it solves:** N+1 queries in GraphQL or webhook payload generation.
**General shape:** instantiate loaders once per request/context and batch downstream loads.
**Real example:** [saleor/graphql/product/dataloaders/products.py](../../saleor/graphql/product/dataloaders/products.py#L99-L138)
**Second example:** [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L139)
**Why this implementation works:** repeated lookups collapse into fewer DB queries.
**Failure modes:** hidden stale cache if context lifetime is too long.
**Use it when:** many resolvers read overlapping records.
**Avoid it when:** simple direct query is clearer and not repeated.
**Drill:** explain the comment at [transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L126).

## Pattern: Multi-DB Read Routing
**Problem it solves:** separate primary writes from replica reads.
**General shape:** use configured default and replica DB names.
**Real example:** [saleor/settings.py](../../saleor/settings.py#L123-L153)
**Second example:** [saleor/product/search.py](../../saleor/product/search.py#L53-L55)
**Why this implementation works:** scaling read-heavy workloads.
**Failure modes:** reading stale replica data immediately after writes.
**Use it when:** eventual consistency on reads is acceptable.
**Avoid it when:** the code must immediately observe its own writes.
**Drill:** identify a write path that intentionally disables replica reads.

## Pattern: HTTP-Only Refresh Token Cookie
**Problem it solves:** reduce token exposure to client-side scripts.
**General shape:** set refresh token cookie with `httponly`, `secure`, and `samesite`.
**Real example:** [saleor/core/middleware.py](../../saleor/core/middleware.py#L31-L38)
**Second example:** token creation flow in account auth mutations
**Why this implementation works:** browsers handle refresh token transport with stronger defaults.
**Failure modes:** wrong `samesite`/`secure` settings breaking auth or weakening protection.
**Use it when:** token refresh is browser-mediated.
**Avoid it when:** non-browser clients need different flows.
**Drill:** explain why `secure` changes with `DEBUG`.

## Pattern: Test Fixture Registry In Root `conftest.py`
**Problem it solves:** large repo needs shared test setup without giant import boilerplate.
**General shape:** root pytest plugin list loads per-app fixtures.
**Real example:** [conftest.py](../../conftest.py#L25-L50)
**Second example:** checkout/product fixture packages under `saleor/*/tests/fixtures`
**Why this implementation works:** app-local fixtures stay discoverable, root config stays centralized.
**Failure modes:** hard-to-find fixture origins for beginners.
**Use it when:** tests span many Django apps.
**Avoid it when:** a fixture is only relevant to one tiny file.
**Drill:** locate where the `stock` fixture used in checkout tests likely comes from.

## Pattern: Persist Failure State For Operators
**Problem it solves:** async jobs and integrations need inspectable failure status.
**General shape:** catch exceptions, map them to stored `message` and `status`.
**Real example:** [saleor/app/tasks.py](../../saleor/app/tasks.py#L37-L63)
**Second example:** webhook delivery attempts and statuses in webhook modules
**Why this implementation works:** operators can inspect state after the request is gone.
**Failure modes:** swallowing exception detail entirely.
**Use it when:** background jobs have user-visible or maintainer-visible lifecycle.
**Avoid it when:** retry should bubble and remain noisy without status persistence.
**Drill:** which error messages are safe to show broadly, and which need sanitization?

