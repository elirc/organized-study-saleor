# Boundaries And Layers

## Layers

| Layer | Example files | Owns | Must not own |
| --- | --- | --- | --- |
| Transport | [saleor/urls.py](../../saleor/urls.py#L17-L53), [saleor/graphql/views.py](../../saleor/graphql/views.py#L85-L170) | request parsing, HTTP response shape | core business rules |
| GraphQL contract | [saleor/graphql/api.py](../../saleor/graphql/api.py#L92-L145), `schema.py`, `types.py` | public API contract | low-level DB concurrency details |
| Mutation/resolver orchestration | [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560) | input cleaning, permission checks, orchestration | unrelated persistence hacks |
| Domain/persistence | [saleor/product/models.py](../../saleor/product/models.py#L174-L245), [saleor/checkout/utils.py](../../saleor/checkout/utils.py#L179-L280) | consistency, query behavior | HTTP response formatting |
| Async/integration | [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63), [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147) | retries, delivery, external calls | synchronous request UX |

## Good Boundary Examples

- PermissionsField keeps field-level authorization close to GraphQL contract in [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65).
- `install_app_task` moves network-heavy app installation out of the mutation path in [saleor/app/tasks.py](../../saleor/app/tasks.py#L21-L63).

## Boundary Leak To Watch

Checkout mutation directly orchestrates several concerns at once in [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L341-L560). That is understandable, but also a spot where new logic can sprawl quickly.

