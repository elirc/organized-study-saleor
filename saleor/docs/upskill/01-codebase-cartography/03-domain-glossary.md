# Domain Glossary

| Term | Meaning here | Code anchors | Common confusion |
| --- | --- | --- | --- |
| Product | Core sellable catalog item | [saleor/product/models.py](../../saleor/product/models.py#L174-L245) | Distinct from `ProductVariant` |
| Product Variant | Specific SKU/configuration of a product | [saleor/product/models.py](../../saleor/product/models.py#L201-L207) and nearby model references | Variant often carries stock and channel listing |
| Product Type | Template-like category for product behavior/attributes | [saleor/product/models.py](../../saleor/product/models.py#L122-L166) | Not the same as category |
| Category | Tree node for catalog hierarchy | [saleor/product/models.py](../../saleor/product/models.py#L52-L80) | Taxonomy, not type |
| Channel | Commerce slice with currency/settings | [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L132-L144), [saleor/channel/models.py](../../saleor/channel/models.py) | Multi-channel is central in Saleor |
| Checkout | Mutable cart-like purchase-in-progress | [saleor/graphql/checkout/mutations/checkout_create.py](../../saleor/graphql/checkout/mutations/checkout_create.py#L211-L560) | Not yet an order |
| Order | Completed or more durable purchase record | [saleor/graphql/api.py](../../saleor/graphql/api.py#L38-L45) | Separate lifecycle from checkout |
| App | External extension entity with permissions and lifecycle | [saleor/graphql/app/mutations/app_install.py](../../saleor/graphql/app/mutations/app_install.py#L44-L86) | Not the same as a Django app |
| Webhook | Event delivery configuration | [saleor/webhook/transport/asynchronous/transport.py](../../saleor/webhook/transport/asynchronous/transport.py#L85-L147) | Sync vs async matters |
| Permission | Authorization capability enum and DB object | [saleor/graphql/core/fields.py](../../saleor/graphql/core/fields.py#L43-L65), [saleor/graphql/decorators.py](../../saleor/graphql/decorators.py#L70-L114) | GraphQL field permission messaging is part of the contract |
| Metadata | Extensible key/value data on models | [saleor/graphql/product/mutations/product/product_create.py](../../saleor/graphql/product/mutations/product/product_create.py#L67-L80) | Public vs private metadata is important |
| Search index dirty | Flag meaning search vector must be refreshed | [saleor/product/models.py](../../saleor/product/models.py#L182-L185) | Not the same as user-facing search immediately breaking |

## Beginner-Friendly Python/Django Note

In Django, a "model" is both a Python class and a description of a database table. So when you read `class Product(models.Model)`-style code, you are looking at the boundary between Python objects and persisted rows.

