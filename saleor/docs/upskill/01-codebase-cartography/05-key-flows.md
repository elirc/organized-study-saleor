# Key Flows

## Flow: GraphQL Request Lifecycle
**Why this flow matters:** Almost every product, checkout, and admin action reaches the system through this pipeline.
**Open these files first:**
- [saleor/urls.py](../../saleor/urls.py#L17-L23) - binds `/graphql/`.
- [saleor/graphql/views.py](../../saleor/graphql/views.py#L142-L170) - request dispatch.
- [saleor/graphql/views.py](../../saleor/graphql/views.py#L339-L473) - parse, validate, cost-check, execute.
- [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145) - schema assembly.
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Django router | `saleor/urls.py` | route `/graphql/` to `GraphQLView` | HTTP request | CSRF exempt on this endpoint |
| 2 | GraphQL view | `saleor/graphql/views.py` | allow playground GET, handle POST | JSON or batch JSON | oversized body, invalid JSON |
| 3 | Parser/validator | `saleor/graphql/views.py` | parse query and complexity-check | GraphQL document | abusive queries |
| 4 | Schema | `saleor/graphql/api.py` | combine domain query/mutation classes | GraphQL schema | accidental contract changes |
| 5 | Resolver/mutation | domain modules | run business logic | typed input/output | auth, consistency, side effects |
**Validation and authorization:** Query validity and cost are checked in [saleor/graphql/views.py](../../saleor/graphql/views.py#L429-L451). Field and mutation permissions are attached through [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65) and [saleor/graphql/core/mutations.py](../../saleor/graphql/core/mutations.py#L199-L205).
**Persistence and side effects:** Depends on selected operation.
**Tests that cover it:** The repo has GraphQL query and mutation tests across modules; checkout examples in [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L72-L184).
**What juniors usually miss:**
- The schema is assembled from many modules, not one giant file.
- Query cost limits are part of request validation.
**What seniors notice:**
- Instrumentation is first-class in the view.
- Complexity limits and batch limits are abuse controls, not just performance niceties.
**Drill:** Trace where a malformed GraphQL body becomes a `400`.
**Self-grade:**
- Basic: names `urls.py` and `GraphQLView`.
- Solid: explains parse -> validate -> execute.
- Strong: includes cost limiting, error translation, and why `/graphql/` is a security boundary.

## Flow: Product Creation Mutation
**Why this flow matters:** It shows the standard GraphQL mutation lifecycle in Saleor.
**Open these files first:**
- [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L123-L201) - mutation logic.
- [saleor/product/models.py](../../saleor/product/models.py#L174-L245) - product schema.
- [saleor/core/tracing.py](../../saleor/core/tracing.py#L10-L16) - transaction wrapper.
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | GraphQL mutation | `product_create.py` | declares inputs and permission | GraphQL input | contract drift |
| 2 | Cleaning | `product_create.py` | normalizes slug, weight, SEO, attrs | Python dict | hidden validation coupling |
| 3 | Save | `product_create.py` | saves inside traced transaction | `Product` row | partial writes |
| 4 | Flag search | `product_create.py` | marks `search_index_dirty=True` | boolean state | stale search if skipped |
| 5 | Event | `product_create.py` | emits `manager.product_created` | webhook/plugin event | side effects after commit assumptions |
**Validation and authorization:** `permissions = (ProductPermissions.MANAGE_PRODUCTS,)` in [product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L129-L138).
**Persistence and side effects:** Product row is saved inside [traced_atomic_transaction](../../saleor/core/tracing.py#L10-L16); search dirtiness is set in [product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L170-L177).
**Tests that cover it:** Search and product tests exist in `saleor/product/tests/` and `saleor/graphql/product/tests/`.
**What juniors usually miss:**
- Input attributes are transformed into storage shape before save.
- Search indexing is deferred via a dirty flag, not recomputed inline.
**What seniors notice:**
- Post-save plugin event means extensions observe product creation.
- Dirty-flag indexing trades freshness for write-path latency.
**Drill:** Find one other mutation that marks search state dirty instead of rebuilding synchronously.
**Self-grade:**
- Basic: can describe `clean_input`, `save`, `post_save_action`.
- Solid: explains why indexing is deferred.
- Strong: names blast radius if event dispatch or dirty-flag update is broken.

## Flow: Checkout Creation
**Why this flow matters:** This is the best flow for learning validation, authorization, transactions, row locking, and event dispatch together.
**Open these files first:**
- [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560) - mutation entry.
- [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L179-L280) - line locking and reservation logic.
- [saleor/checkout/actions.py](../../saleor/checkout/actions.py#L41-L74) - checkout events.
- [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L72-L184) - tests.
**Trace:**
| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Mutation | `checkout_create.py` | clean channel, addresses, metadata, lines | GraphQL input dict | invalid mixed state |
| 2 | Availability checks | `checkout_create.py` | validate purchasability and quantities | variants + quantities | overselling |
| 3 | Save | `checkout_create.py` | save checkout and addresses in transaction | `Checkout` + lines | partial persistence |
| 4 | Row locks | `checkout/utils.py` | lock checkout then checkout lines | DB rows | deadlocks if order changes |
| 5 | Event | `checkout_create.py` and `checkout/actions.py` | emit `CHECKOUT_CREATED` | webhook/plugin event | duplicate or missing side effects |
**Validation and authorization:** Private metadata requires explicit permissions in [checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L353-L367). Custom line pricing is guarded earlier in the flow via `check_permissions_for_custom_prices`.
**Persistence and side effects:** Main save happens in [checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L468-L520); line mutation locking happens in [checkout/utils.py](../../saleor/checkout/utils.py#L200-L216).
**Tests that cover it:** Examples include webhook triggering, inactive channel rejection, and zero quantity rejection in [test_checkout_create.py](../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L72-L184).
**What juniors usually miss:**
- Address validation rules are configurable per request.
- Checkout and lines are locked in a deliberate order.
**What seniors notice:**
- This code is heavily concurrency-shaped.
- Metadata permissions are checked separately from object creation.
**Drill:** Explain why [checkout/utils.py](../../saleor/checkout/utils.py#L200-L204) locks checkout before lines.
**Self-grade:**
- Basic: can trace input to checkout row creation.
- Solid: can explain custom price permissions and line validation.
- Strong: can explain deadlock avoidance and event blast radius.

## Flow: JWT Authentication
**Why this flow matters:** Every privileged request depends on it.
**Open these files first:**
- [saleor/core/auth_backend.py](../../saleor/core/auth_backend.py#L125-L170) - token-to-user resolution.
- [saleor/core/middleware.py](../../saleor/core/middleware.py#L18-L39) - refresh token cookie handling.
- [saleor/account/models.py](../../saleor/account/models.py#L139-L205) - user model and `jwt_token_key`.
**Trace:** token extracted -> decoded -> type checked -> user loaded -> token key compared -> permissions optionally attached.
**Validation and authorization:** Invalid token type or mismatched `jwt_token_key` becomes a hard failure in [auth_backend.py](../../saleor/core/auth_backend.py#L133-L153).
**Persistence and side effects:** Refresh token may be written as an HTTP-only cookie in [middleware.py](../../saleor/core/middleware.py#L31-L38).
**Tests that cover it:** account GraphQL auth tests in `saleor/graphql/account/tests/`.
**What juniors usually miss:** `jwt_token_key` enables global invalidation of previously issued tokens.
**What seniors notice:** cookie `httponly`, `secure`, and `samesite` behavior changes with debug mode.
**Drill:** Why is comparing `user.jwt_token_key` to the token payload stronger than checking only the signature?
**Self-grade:** Strong answer mentions revocation semantics.

## Flow: App Installation
**Why this flow matters:** It shows user-triggered async workflow and extension boundaries.
**Open these files first:**
- [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L44-L86)
- [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63)
**Trace:** validate input -> enforce staff/app permissions -> create installation job -> enqueue Celery task -> perform external install -> update status.
**Validation and authorization:** Input manifest URL is cleaned in [app_install.py](../../saleor/graphql/app/mutations/app_install.py#L63-L76); mutation is staff-only via [saleor/graphql/decorators.py](../../saleor/graphql/decorators.py#L92-L114).
**Persistence and side effects:** External network work is deferred to `install_app_task` in [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63).
**Tests that cover it:** `saleor/graphql/app/tests/mutations/`.
**What juniors usually miss:** the mutation is not the install; it is just the job creation trigger.
**What seniors notice:** external failure modes are mapped into persisted job status.
**Drill:** Identify which exceptions become user-visible job messages.
**Self-grade:** Strong answer differentiates synchronous validation from asynchronous execution.

## Flow: Subscription Webhook Delivery
**Why this flow matters:** Saleor’s extensibility story depends on reliable event fanout.
**Open these files first:**
- [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147)
- [saleor/checkout/actions.py](../../saleor/checkout/actions.py#L41-L74)
- [saleor/app/actions.py](../../saleor/app/actions.py#L19-L75)
**Trace:** domain event -> `call_event(...)` -> delivery creation -> payload generation with shared dataloaders -> async send task.
**Validation and authorization:** Webhook subscription type must be known in [transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L109-L116).
**Persistence and side effects:** deliveries and payloads are persisted before network send.
**Tests that cover it:** `saleor/webhook/tests/` and `saleor/webhook/transport/asynchronous/tests/`.
**What juniors usually miss:** webhook payloads are shaped by subscription queries, not fixed JSON blobs.
**What seniors notice:** dataloaders are reused across payload generation to avoid query explosion.
**Drill:** Explain why shared dataloaders in [transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L123-L139) matter.
**Self-grade:** Strong answer mentions N+1 avoidance during event fanout.

## Flow: Search Index Dirtiness And Rebuild
**Why this flow matters:** It shows async consistency and migration patterns.
**Open these files first:**
- [saleor/product/models.py](../../saleor/product/models.py#L182-L185)
- [saleor/product/search.py](../../saleor/product/search.py#L32-L75)
- [saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py](../../saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py#L10-L26)
- [saleor/giftcard/migrations/tasks/saleor3_22.py](../../saleor/giftcard/migrations/tasks/saleor3_22.py#L8-L10)
**Trace:** write path marks dirty -> scheduled or task-driven reindex updates vectors -> migrations can mark existing rows dirty after indexing logic changes.
**Validation and authorization:** mostly internal.
**Persistence and side effects:** search vectors are bulk-updated in [product/search.py](../../saleor/product/search.py#L47-L49).
**Tests that cover it:** search-related tests in `saleor/product/tests/`, `saleor/page/tests/`, `saleor/giftcard/tests/`.
**What juniors usually miss:** reindexing existing rows after logic changes is a data migration concern, not just code.
**What seniors notice:** current gift card migration task is simpler than the stricter locking pattern described in this repo’s AGENTS instructions and merits investigation before copying.
**Drill:** Compare product dirty-flag flow with gift card migration flow.
**Self-grade:** Strong answer names freshness vs write latency tradeoff.

